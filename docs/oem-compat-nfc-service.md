# OEM 兼容性说明：NfcService / TagEndpoint 的平台差异

> 本文说明 onHit 在部分 OEM 的 NFC 协议栈上初始化失败的两类原因，以及对应的兼容写法。
> 主要针对 **使用 ST/NXP 方案、把 `NfcService` 派生为 `StNfcService` 的 ROM（例如华为 EMUI）**，
> 对 AOSP 行为无影响。

English summary: on some OEM ROMs the NFC stack differs from AOSP in two ways — (1) `NfcApplication`
holds a **subclass** of `NfcService`, so superclass fields such as `mHandler` are invisible to
`getDeclaredField`-based lookups; (2) `NfcServiceHandler.dispatchTagEndpoint` takes a **vendor-specific**
`TagEndpoint` interface that is unrelated to `DeviceHost$TagEndpoint`. Both make the hook abort during
init, so the module appears to do nothing at all.

---

## 1. 症状

- 点击数据卡片完全无反应，没有任何 toast / 崩溃 / 目标 App 响应。
- 模块日志为空。

注意：**release 构建下日志本来就是空的**（`LogUtils.printLog` 开头是 `if (!BuildConfig.DEBUG) return`），
所以排查时请先换成官方发布的 debug 包，否则"没日志"无法区分"没生效"和"没打日志"。

判断 hook 是否真的注入了，看框架侧日志（LSPosed/Vector 的 `verbose` 日志）里是否有：

```
loadModule(<module>) = true
module <...>.MainHook handleLoadPackage pkg=com.android.nfc
```

另一个不依赖日志的判据：模块初始化成功会注册 4 个动态广播接收器，可以直接查

```bash
dumpsys activity broadcasts | grep -c TAG_EMULATOR_REQUEST     # 0 = 初始化没走完
```

> 顺便提醒：模块初始化挂在 `NfcApplication.onCreate`，所以**装好/更新模块后必须重启 `com.android.nfc` 进程**才会重新注入。
> 该进程是 `PERSISTENT`，用 `kill <pid>` 即可（AMS 会自动拉起）；`am force-stop` 在很多 ROM 上杀不掉它。

---

## 2. 差异一：`NfcService` 被派生为子类，父类字段取不到

部分 ROM 的 `NfcApplication.onCreate` 会按芯片类型分支创建实例：

```java
if (NfcService.IS_ST) mNfcService = new StNfcService(this);   // 例如 nfc.node == /dev/st21nfc
else                  mNfcService = new NfcService(this);
```

此时 `mNfcService` 的**运行时类是子类**，而 `mHandler`、`mReaderModeParams` 等字段仍声明在父类
`NfcService` 中。若用 `Class#getDeclaredField` 取字段（EzXHelper 的 `getObjectOrNull` 就是这样实现的），
只会查运行时类自身声明的字段、不向父类遍历，于是抛 `NoSuchFieldException`：

```
[ NfcServiceHook ] [E] Cannot get NFC Service Handler, Hook Failed.
```

而 `init()` 里这一步失败后会直接 `return`，后面的 `registerReceiver` 全部跳过 —— 表现就是"点了没反应"。

**兼容写法**：父类字段一律用 `getObjectOrNullUntilSuperclass`（或显式传入声明类）。

```kotlin
nfcServiceHandler = nfcService.objectHelper()
    .getObjectOrNullUntilSuperclass("mHandler") as? Handler
val readerModeParams = nfcService.objectHelper()
    .getObjectOrNullUntilSuperclass("mReaderModeParams")
```

---

## 3. 差异二：`dispatchTagEndpoint` 使用厂商自己的 `TagEndpoint` 接口

AOSP 的签名是 `dispatchTagEndpoint(DeviceHost.TagEndpoint, ReaderModeParams)`，
而厂商实现可能是另一个**独立接口**（互不继承）：

```
NfcService$NfcServiceHandler.dispatchTagEndpoint(
    Lcom/android/nfc/HwDeviceHost$TagEndpoint;
    Lcom/android/nfc/NfcService$ReaderModeParams;)V
```

两个接口的方法集合基本一致，但类型上毫无关系（各自 `super: Object`、`implements: []`）。
用 `Proxy.newProxyInstance` 硬编码 AOSP 的接口去代理，`Method.invoke` 会抛
`IllegalArgumentException: argument type mismatch`；同时厂商标注实现里还有
`(HwDeviceHost.TagEndpoint) findObject(handle)` 这类强转，所以**必须实现平台实际使用的那一个**。

**兼容写法**：不要硬编码接口名，直接用方法签名里的形参类型。

```kotlin
val endpointType = dispatchTagEndpoint.parameterTypes.firstOrNull { it != null && it.isInterface }
val tag = fakeTag.makeEndpoint(endpointType!!.classLoader, arrayOf(endpointType))
```

`BaseFakeTag.makeEndpoint()` 相应改为接收接口数组；`FakeTagEndpointHandler` 按方法名分发，
厂商接口多出来的方法按需补齐即可，本次补的是：

| 方法 | 建议返回值 |
|---|---|
| `checkNdef(int[] out)` | `out[0] = NDEF 容量`，返回容量；无 NDEF 返回 -1 |
| `writeNdef(byte[])` / `formatNdef(byte[])` | 有 NDEF 时 true |
| `isNdefFormatable` | false |
| `makeReadOnly` / `presenceCheck` / `reconnect` | true |
| `startPresenceChecking` / `stopPresenceChecking` / `removeTechnology` | 默认值即可 |

---

## 4. 分发链路上的其它已知行为（供对照）

以厂商实现为例，`dispatchTagEndpoint` 内部大致是：

```
isNeedDisapatchTag(readerParams) → new Tag(uid, techList, techExtras, handle, mNfcTagService)
  → registerTagObject(endpoint)      // 按 handle 存入 mObjectMap，之后 TagService 的调用会打到代理上
  → mNfcDispatcher.dispatchTag(tag)  // 常规分发：前台 dispatch / NDEF / tech
```

- `isNeedDisapatchTag(null)` 通常返回 `true`，所以传 `null` 的 `readerModeParams` 也能正常分发；
  但个别 ROM 会在某些前台包（例如投屏类应用）时短路返回 `false`。
- `NfcDispatcher.dispatchTag()` 里锁屏相关的特判只在屏幕未解锁时生效，**亮屏解锁状态下走常规分发**。
- `Tag` 的构造依赖 `getUid()` / `getTechList()` / `getTechExtras()` / `getHandle()`，
  NDEF 场景下 techExtras 需含 `ndefmsg`（NDEF 消息）、`ndefmaxlength`、`ndefcardstate`、`ndeftype`。

---

## 5. 自检清单

模块在 OEM ROM 上不生效时，建议按顺序排除：

1. `NfcApplication.onCreate` 被 hook 到（框架 verbose 日志有 `handleLoadPackage pkg=com.android.nfc`）；
2. 模块初始化走完（debug 包有 `initialized successfully.`，或 `dumpsys activity broadcasts` 能看到 `TAG_EMULATOR_REQUEST`）；
3. 若卡在 `Cannot get NFC Service Handler` ⇒ 见 §2；
4. 若卡在 `dispatchTagEndpoint invoke failed: argument type mismatch` ⇒ 见 §3；
5. 若都正常但卡片无反应，再查厂商 `NfcDispatcher.dispatchTag()` 的前置开关（见 §4）。
