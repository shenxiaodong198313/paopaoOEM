# 泡泡输入法 OEM 九宫格单键回显修复

把本文交给 AI IDE，并在需要修复的 Android OEM 工程根目录执行。按下列步骤判断工程的接入方式，修改实际运行的输入法模块或升级 SDK，最后在客户宿主的测试输入框验收。

## 要修复的行为

清空中文九宫格的组合后，轻点一次 WXYZ（9）。旧版左上角可能直接显示 `yan`、`wang` 或 `xiao`。Rime 实际只收到数字 `9`，就能用简拼预测汉字。旧界面把首候选的完整读音拿来显示，关闭「中文联想」也会复现。

当原始组合仅包含一个未锁定的 `2` 至 `9` 时，左上角显示首候选读音中属于该键组的**一个首字母**。例如首候选是「眼」「王」「小」，9 的回显分别是 `y`、`w`、`x`。读音缺失、读音与键组不符、原生回显与当前键码不一致时，使用现有键组的首字母。候选可以随词库、排序和使用习惯变化，回显据此计算。

修复范围限键盘左上角的预编辑文案。沿用现有键表、Rime schema、词库、候选顺序和索引、拼音侧栏、分词、选音、部分选词及手写找字。宿主编辑器仍使用原有的预编辑与选词提交逻辑。范围以外的组合沿用原显示规则，包括连续输入、已锁定读音、26 键、英文和数字模式。

## 第一步 · 确认当前使用的运行时

在宿主检查 `settings.gradle[.kts]`、Gradle 依赖和版本目录。通过依赖解析确认最终加载的 `oem-ime-host-bridge` 和 `org.fcitx.fcitx5.android:app`。可先运行以下命令。Windows 用 `gradlew.bat`，宿主模块或渠道有自定义名称时替换 `:app` 或 `releaseRuntimeClasspath`。

```sh
./gradlew :app:dependencyInsight --dependency org.fcitx.fcitx5.android:app --configuration releaseRuntimeClasspath
```

- **自维护输入法源码**。如果实际运行时由本地 `ai-ime`、Gradle 复合构建或客户自己的源码分支编译，按下节修改生产源码。确认宿主组装时确实使用修订后的本地运行时。
- **仅使用 SDK/AAR**。本修复对应公开 SDK `1.0.0.20261127` 和 Fcitx 运行时 `org.fcitx.fcitx5.android:app:1.15`。从官网「SDK 下载」或已交付的正式 Maven 仓库取得该版本整套 SDK。将宿主实际使用的所有 `com.paopaoime.oem` 模块切到该版本，按该交付的 POM 或清单解析匹配的依赖。检查项目固定版本、版本目录、锁文件或本地 Maven 是否还选中了旧的 `app`。保留客户配置和签名，重新构建 Release 并复查依赖解析。AAR 内部实现通过升级制品更新。[泡泡输入法 OEM 官网](https://www.paopaoime.com/oem/)

## 第二步 · 源码修复

标准源码布局中，从 `android/ai-ime/app/src/main/java/org/fcitx/fcitx5/android/input/` 查找下列文件。旧分支或客户定制分支可按类名、回调名和调用关系定位。

```sh
rg -n 'onCandidateUpdate|onInputPanelUpdate|onClientPreeditUpdate|updatePreedit|candidateReading' -g '*.kt'
rg -n 'isT9KeyboardChineseMode|t9CompositionTracker|t9ResolvedSegments|digitToGroup|pinyinMap' -g '*.kt'
```

1. 在 `FcitxInputMethodService.kt` 使用现有九键状态判断是否只有一个待定数字。OEM 基线可用 `t9CompositionTracker.getFullComposition()` 和 `t9ResolvedSegments.isEmpty()`。组合串必须**恰好**是一个 `2–9`。已有分词符、已确认的拼音或已选片段时，继续走原显示路径。单独读 `getCurrentSegment()` 会误把「已选前段 + 一个数字」当作首键。
2. 在 `T9PinyinUtils.kt` 提供一个仅供界面调用的纯函数。复用项目已有的数字到键组映射和该组可用字母。只有原生键码与当前原始组合一致时，才取首候选读音的 ASCII 首字母，转成小写后验证它属于当前键组。匹配时输出该字母。无法取到合法首字母时输出键组首字母。其他组合返回空值，让调用方保留原回显。下面与标准 OEM 的 `digitToGroupChar` 及 `pinyinMap` 对应。

```kotlin
internal fun singleKeyReading(
    rawComposition: String,
    engineDigit: Char?,
    candidateReading: String
): String? {
    val digit = rawComposition.singleOrNull()?.takeIf { it in '2'..'9' } ?: return null
    val group = digitToGroupChar(digit)
    if (digit == engineDigit) {
        val initial = candidateReading.firstOrNull()?.lowercaseChar()
        if (initial != null && initial in 'a'..'z' &&
            pinyinMap[group.toString()]?.contains(initial) == true
        ) {
            return initial.toString()
        }
    }
    return group.lowercase()
}
```

3. 在 `bar/KawaiiBarComponent.kt` 的实际候选刷新路径接线。用 `t9/T9CandidateText.kt` 或分支既有解析器取得完整首候选读音，兼容候选独立注释和文字尾部附注两种格式。保留完整读音供 `candidateReading` 的业务调用，例如展开面板手写找字时消费原拼音段。仅传给键盘候选栏 `updatePreedit` 的字符串走上面的首键转换。空候选也要更新显示，避免上一帧残留。没有组合且候选为空时清空回显。
4. 候选读音跟随原生候选帧。若客户分支有带序号或输入会话的统一候选快照，直接用同一快照的原始键码和读音，并继续沿用该分支的过期结果门禁。OEM 的 Fcitx 事件链路可在 `onClientPreeditUpdate` 记客户端原生预编辑数字，在 `onInputPanelUpdate` 取面板预编辑中的单个数字，面板预编辑为空时采用客户端数字。在 `onCandidateUpdate` 中比较这个原生数字与现有九键状态，只在它们匹配时采用注释首字母。新编辑器会话应清掉上个会话保留的数字。原生上报缺失、不匹配或无法对应时按当前键组回退，其他布局仍走原回显。
5. 编译运行时和实际宿主。在标准源码工程的 `android/` 执行 `./gradlew -p ai-ime :host-bridge:compileReleaseKotlin`。若宿主通过 Maven 集成自编版本，按项目的 SDK 发布流程先发布包含 `ai-ime/host-bridge` 的新 Fcitx 运行时，再发布指向它的公开 SDK，避免同坐标覆盖。用宿主现有 Release/R8 任务重新打包，并从依赖报告确认所加载的运行时。

## 第三步 · 验收

在实际客户宿主的空白测试框里切换到中文九宫格，每次从清空组合开始。客户可以保持自己的词库。具体字母以当时的首候选读音或回退规则为准。

| 场景 | 通过标准 |
| --- | --- |
| 分别单点 2 至 9 | 左上角各出现一个属于本键组的小写字母，汉字候选仍可选择 |
| 单点 9，首候选附注分别为 `yan`、`wang`、`xiao` | 显示 `y`、`w`、`x`。如词库无法固定产生这些首选，用纯函数测试固定注释 |
| 首候选注释为空、注释首字母不在本键组或收到异键的旧候选帧 | 回退到当前键组首字母。单点 9 的回退结果为 `w` |
| `9 → 4 → 退格`，再退格一次 | 第一次退格恢复 9 的单字母规则，第二次回到空组合。快速输入时旧帧不会覆盖当前键码对应的回显 |
| 连续输入 `64426` | 保留整段 `ni'hao` 的回显，点选「你好」只上屏一次 |
| 使用拼音侧栏锁音、分词、部分选词，随后继续输入或退格 | 原完整读音、剩余数字及释放锁定行为与修复前一致 |
| 展开候选、手写找字以及切换到另一个编辑框 | 候选索引、选字提交及原输入会话隔离保持正常 |
| 切到 26 键拼音、英文和数字模式。前后切换中文联想 | 其他布局沿用原显示。中文联想开关两种状态下，九宫格首键均只显示一个字母 |

交付结果请记录修订的文件、宿主实际解析到的 SDK/运行时版本、Release 构建结果和设备上通过的各项。纯函数测试与实际键盘截图分别记账。若设备尚未验收，保留待验状态。
