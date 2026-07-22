---
name: 发布-注意事项.txt
description: Use when preparing firmware release notes. Triggers on 发布注意事项, 更新release_notes, 版本发布, 发布日志, SVN提交整理, release notes更新, 固件发布, 版本提测.
---

# 发布-注意事项.txt

从 SVN 提交日志自动生成符合历史规范的发布注意事项，追加到 `release_notes.txt`。

## 流程

```
Step0: 切换到 trunk_T33 目录
        │
        ▼
Step1: 询问参数（起始版本号 + 利尔达版本号）
        │
        ▼
Step2: 获取 SVN 日志 → 追加到 release_notes.txt
        │
        ▼
Step3: 参考历史规范 → 分类整理 → 替换为规范化内容
        │
        ▼
Step4: 将 release_notes.txt 拷贝到 release 目录
```

## Step 0: 切换到项目目录

切换到 `trunk_T33` 项目根目录，确保后续所有 SVN 命令和文件操作在正确的目录下执行：

```bash
cd /home/yidada/yidada.com/share/code/trunk_T33
```

**重要**：后续所有 SVN 命令（`svn info`、`svn log` 等）必须在项目根目录或其 SVN 跟踪的子目录/文件上执行。由于 `release/` 目录含中文名子目录且不在 SVN 版本控制中，直接在根目录执行裸 `svn info` 会因扫描到未版本控制目录而报错（`W155010`）。应指定 SVN 跟踪的文件/目录执行，如：

```bash
svn info Makefile              # 指定已跟踪的文件
svn log -r 8368:HEAD source/   # 指定已跟踪的子目录
```

## Step 1: 询问参数

1. 获取当前最新 SVN 版本号：
```bash
svn info --show-item revision Makefile
```

2. 读取当前固件版本号。注意 `product_list_conf` 中有多个 `build_ver` 定义，需读取 **JD2 产品段** 中的值：
```bash
# 读取通用部分（major_ver/minor_ver/fixbug_ver）
grep -E '^(major_ver|minor_ver|fixbug_ver)' product_list_conf

# 读取 JD2 产品段的 build_ver（在 ifeq ($(PRODUCTNAME),JD2) 块内）
sed -n '/ifeq.*PRODUCTNAME.*JD2/,/^[[:space:]]*endif/p' product_list_conf | grep 'build_ver'
```
版本号拼接：`major_ver.minor_ver.fixbug_ver.build_ver`（其中 build_ver 取 JD2 段的值）

3. 使用 AskUserQuestion 询问用户以下信息：

| 参数 | 说明 | 示例 |
|------|------|------|
| SVN 起始版本号 | 从哪个 SVN 版本开始检索 | <SVN_START_REV> |
| 利尔达 CN 版本号 | 国内版本号 | 181 |
| 利尔达 EU 版本号 | 欧版版本号 | 166 |
| 遗留问题 | 已知未解决问题（可选） | 自由输入 |

提示中应显示当前最新 SVN 版本号，方便用户确认范围。

## Step 2: 获取 SVN 日志并追加

1. 获取指定范围的 SVN 日志：
```bash
svn log -r <起始版本号>:HEAD source/
```

2. 将原始日志追加到 `release_notes.txt` 末尾，作为后续整理的参考。

## Step 3: 规范化日志说明

### 3.1 参考历史格式

从 `release_notes.txt` 中已有版本条目学习分类规范。目标格式：

```
/****************************************************/
05.02.10.XX版本（利尔达版本号:CN "XXX"/EU "XXX"）
JD2修改：
01、T33 ...（<developer>）
02、JD2 ...（<developer>）

共性修改：
01、T33 ...（<developer>）
02、T33 source ...（<developer>）

非关键修改：
01、T33 ...（<developer>）

遗留问题：
01、...
```

### 3.2 过滤规则

按以下两条规则过滤，命中的日志一律跳过，不写入 release_notes.txt：

1. **产品型号白名单**：日志文本中必须包含 `JD2` 或 `T33`（含 `T33 source`）关键字才保留，其他产品型号（如 J42、J6B、J6R 等）的日志一律过滤跳过。
2. **门铃关键字过滤**：日志文本中包含"门铃"关键字的条目一律过滤跳过（即使含 JD2/T33 关键字也跳过），JD2 产品无门铃功能，门铃相关修改无需记录。

### 3.3 分类规则

| 分类 | 判定条件 | 示例 |
|------|----------|------|
| **JD2修改** | 日志明确提到 JD2 产品专属修改 | `JD2 修复强制休眠3s无效的问题` |
| **共性修改** | 以 `T33` 或 `T33 source` 开头的通用功能修改 | `T33 修复云存start8RecMs字段值更新错误` |
| **非关键修改** | 日志打印、编译修复、头文件、工具更名等不影响核心功能的修改 | `增加获取ipc绑定状态接口内部打印` |
| **遗留问题** | 用户在 Step 1 中提供的已知问题 | 用户手动输入 |

### 3.4 条目规范化规则

1. **编号格式**: `01、`、`02、`（两位数字 + 中文顿号）
2. **前缀规范**:
   - 通用平台修改以 `T33` 开头
   - 应用层源码修改以 `T33 source` 开头
   - 产品专属修改以型号名（JD2/J42/J6B/J6R）开头
3. **去冗余**: 去掉 SVN 日志中的时间戳、版本号等元数据，**保留开发人员名称**
4. **标注开发人员**: 每条日志说明末尾用中文括号标注开发人员名称，格式为 `（<作者名>）`，如 `01、T33 source 修复P2P_CmdWorker_Init会重复申请cycThrHdl的问题（<developer>）`。若同一功能由多人提交，合并后标注所有开发人员，用逗号分隔，如 `（zhangsan,lisi）`。遗留问题不需要标注开发人员。
5. **去重复**: 合并同一功能的多条提交（如"修复字符串末尾无\0导致崩溃问题"的多次提交），合并时保留所有开发人员名称
6. **排序**: 同一分类内按功能模块或逻辑顺序排列，不按 SVN 版本号排列
7. **JD2修改编号**: 使用 `1、`、`2、` 格式（与历史版本一致）
8. **分隔符**: 新版本条目前加 `/****************************************************/`

### 3.5 写入流程

1. 读取 `product_list_conf` 拼接版本号：`major_ver.minor_ver.fixbug_ver.build_ver`，其中 `build_ver` 必须取 JD2 产品段的值（不是文件顶部的通用值）
2. 将 Step 2 追加的原始日志部分替换为规范化后的内容
3. 规范化内容格式：

```
/****************************************************/
<版本号>版本（利尔达版本号:CN "<CN号>"/EU "<EU号>"）
JD2修改：
1、无。（若有内容则列出，格式：1、JD2 修复xxx问题（<developer>））

共性修改：
01、无。（若有内容则列出，格式：01、T33 source 修复xxx问题（<developer>））
02、...

非关键修改：
01、无。（若有内容则列出）

遗留问题：
01、无。（若有内容则列出）
```

**空节规则**：JD2修改、共性修改、非关键修改、遗留问题四个分类必须全部保留标题行，不得省略任何一节。若某分类无内容，在该节下写 `1、无。`（JD2修改）或 `01、无。`（其余分类），不得整节删除。

4. 确认写入成功后，向用户展示最终追加的内容摘要

## Step 4: 拷贝 release_notes.txt

将 `release_notes.txt` 拷贝到 release 目录中：

```bash
cp release_notes.txt release/
```

**注意**：此操作会将 `release_notes.txt` 拷贝到 release 目录，项目根目录保留原件，后续版本发布时仍可从根目录继续追加。

## 关键文件

| 文件 | 用途 |
|------|------|
| `release_notes.txt` | 发布注意事项，最终拷贝到 release 目录 |
| `product_list_conf` | 读取固件版本号 |
| `release/` | 发布目录，由发布主流程创建 |

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| 直接写入 SVN 原始日志不整理 | 必须按分类规范重新整理后再写入 |
| 编号用 `1.` / `1)` 格式 | 用中文 `01、` 格式（共性/非关键/遗留），JD2 用 `1、` 格式 |
| 忘记加分隔符 | 每个新版本条目前必须加 `/****************************************************/` |
| 不读取 product_list_conf 就猜版本号 | 必须从配置文件读取实际版本号，build_ver 取 JD2 产品段的值 |
| 读取文件顶部的 build_ver（值为01） | product_list_conf 中有多个 build_ver，JD2产品的 build_ver 在 `ifeq PRODUCTNAME JD2` 块内，必须用 sed 提取该段的值 |
| 去重时遗漏 | 同一功能多次提交应合并为一条 |
| 将所有日志都归为"共性修改" | 必须区分 JD2专属/共性/非关键 三个类别 |
| 某分类无内容时整节删除 | 四个分类标题必须全部保留，无内容时写"无"，不得省略整节 |
| 发布目录命名格式错误 | 发布目录统一为 `release/`，由发布主流程创建，本 skill 不负责创建 |
| 忘记转移 release_notes.txt | Step 4 必须将 release_notes.txt 拷贝到 release 目录 |
| 将非 JD2/T33 产品（如 J42、J6B、J6R）日志写入 release_notes | 只保留含 JD2 或 T33 关键字的日志，其他产品型号一律过滤跳过 |
| 将门铃相关日志写入 release_notes | 含"门铃"关键字的日志一律跳过，即使含 JD2/T33 关键字也跳过 |
| 日志条目未标注开发人员 | 每条日志说明末尾必须用中文括号标注开发人员名称，如 `（<developer>）`，遗留问题除外 |
| 根目录执行裸 svn info 报 W155010 | 必须指定已跟踪的文件/目录执行，如 `svn info Makefile` 或 `svn log -r X:HEAD source/` |
