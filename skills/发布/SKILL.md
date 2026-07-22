---
name: 发布
description: Use when performing a complete firmware release workflow. Triggers on 发布, 固件发布, 版本发布, 打包发布, release发布, 完整发布流程.
---

# 发布

一键执行完整的固件发布流程，按顺序调用各发布子 skill。

**前提**：已在 `trunk_T33` 项目根目录下执行，且已成功构建（`filesys/output/` 下存在 JD2 构建产物）。

## 流程总览

```
Step1: SVN 更新            svn update 更新代码至最新
        │
        ▼
Step2: 清理 release/        删除当前目录下的 release 目录
        │
        ▼
Step3: 清理旧发布目录        删除 JA-JD2_V* 目录
        │
        ▼
Step4: 发布-目录创建        创建 release/ 目录结构
        │
        ▼
Step5: 发布-资源拷贝        拷贝主控固件 + MD5 标记 + root密码 + 冒烟测试
        │
        ▼
Step6: 发布-4g资源拷贝      拷贝 4G 模块 MCU 固件 + ja_ver.txt
        │
        ▼
Step7: 发布-杂项拷贝        拷贝 nostrip + 脚本工具 + 低功耗文件
        │
        ▼
Step8: 发布-注意事项.txt   更新 release_notes.txt
        │
        ▼
Step9: 发布-提测修改点      推送修改点到企业微信智能表格
        │
        ▼
Step10: 验证                 检查 release/ 目录完整性
        │
        ▼
Step11: 重命名发布目录       release/ → JA-JD2_V<版本号>_<年月日>
```

## 执行顺序说明

| 顺序 | Skill | 原因 |
|------|-------|------|
| 1 | SVN 更新 | 先更新代码至最新，确保发布内容与仓库一致 |
| 2 | 清理 release/ | 删除旧的 release 目录，确保干净的发布环境（release_notes.txt 在根目录，不受影响） |
| 3 | 清理旧发布目录 | 删除上次发布留下的 JA-JD2_V* 目录，避免残留 |
| 4 | 发布-目录创建 | 创建 release/ 目录结构，后续所有步骤依赖此目录 |
| 5 | 发布-资源拷贝 | 拷贝主控固件到 release/1-主控全分区烧录固件 和 release/2-OTA升级固件 |
| 6 | 发布-4g资源拷贝 | 拷贝 MCU 固件到 release/3-4G_Module，依赖 release 目录已存在 |
| 7 | 发布-杂项拷贝 | 拷贝 nostrip 调试二进制、升级脚本、低功耗工具到 release/4-脚本-工具-杂项 |
| 8 | 发布-注意事项.txt | 最后整理日志写入 release_notes.txt，需用户交互输入参数 |
| 9 | 发布-提测修改点 | 将修改记录推送到企业微信智能表格，需用户交互确认 |
| 10 | 验证 | 检查 release/ 目录完整性 |
| 11 | 重命名发布目录 | 将 release/ 重命名为最终发布目录名 |

**优化点**：先更新代码、清理环境，再将纯操作步骤（目录创建、资源拷贝、4G拷贝、杂项拷贝）执行完毕，最后再做需要用户交互的注意事项步骤。这样用户只需在最后一步集中交互，减少中间等待。

## Step 1: SVN 更新

执行 SVN 更新，将代码同步至最新版本：

```bash
svn update source/
```

**注意**：指定 `source/` 子目录更新，避免因 `release/` 等未跟踪目录导致 W155010 错误。如果需要更新全部，也可执行 `svn update`（根目录有未跟踪的中文名目录时可能报警告，但不会影响更新结果）。

更新完成后，显示更新摘要（更新的文件列表和最新版本号），确保代码与仓库一致。

## Step 2: 清理 release 目录

删除当前项目目录下的 `release/` 目录，确保发布环境干净：

```bash
rm -rf release/
```

无需确认，直接删除。每次发布都从干净状态开始，避免残留旧文件。`release_notes.txt` 始终保留在项目根目录（Step 8 拷贝到 release 目录而非移动），无需额外备份。

## Step 3: 清理旧发布目录

删除当前项目目录下上次发布留下的 `JA-JD2_V*` 目录：

```bash
rm -rf JA-JD2_V*
```

无需确认，直接删除。避免旧发布目录残留干扰。

## Step 4: 发布-目录创建

调用 `发布-目录创建` skill，创建目录结构：

```
release/
├── 1-主控全分区烧录固件/
├── 2-OTA升级固件/
├── 3-4G_Module/
└── 4-脚本-工具-杂项/
```

## Step 5: 发布-资源拷贝

调用 `发布-资源拷贝` skill，执行：
1. 拷贝 `filesys/output/JD2*.bin` → `release/1-主控全分区烧录固件/`
2. 拷贝 `filesys/output/JD2*.img` → `release/2-OTA升级固件/`
3. 对 bin 文件生成 MD5 标记文件
4. 对 img 文件生成 MD5 标记文件
5. 创建 `root密码--${JOOAN_ROOT_PASSWORD}` 标记文件到 `release/1-主控全分区烧录固件/`
6. 拷贝 `bk/JD2_*_冒烟测试.xlsx` → `release/JD2_<版本号>_冒烟测试.xlsx`（重命名为当前版本号）

**前置检查**：若 `filesys/output/` 下无 JD2 构建产物，提示用户先执行 `make` 构建。

## Step 6: 发布-4g资源拷贝

调用 `发布-4g资源拷贝` skill，执行：
1. 创建 `release/3-4G_Module/` 子目录和占位文件
2. 从 `../trunk_MCU/LierdaEC71X_504/out/` 拷贝 CN 文件
3. 从 `../trunk_MCU/LierdaEC71X_Eu/out/` 拷贝 EU 文件（binpkg 需重命名为 `<EU版本号>-LD02B<日期>.binpkg`）
4. 生成 `ja_ver.txt`

**前置检查**：若 `../trunk_MCU/` 目录不存在，提示路径错误，跳过此步骤。

## Step 7: 发布-杂项拷贝

调用 `发布-杂项拷贝` skill，执行：
1. 拷贝 `filesys/output/jooanipc*_nostrip` → `release/4-脚本-工具-杂项/`
2. 拷贝 `bk/4-脚本-工具-杂项/TF卡升级-MCU升级-脚本*` 目录 → `release/4-脚本-工具-杂项/`
3. 拷贝 `bk/4-脚本-工具-杂项/低功耗*` 文件 → `release/4-脚本-工具-杂项/`

**前置检查**：若 `filesys/output/` 下无 nostrip 文件，提示用户先执行 `make` 构建。

## Step 8: 发布-注意事项.txt

调用 `发布-注意事项.txt` skill，完成以下操作：
1. 询问 SVN 起始版本号、利尔达 CN/EU 版本号、遗留问题
2. 获取 SVN 日志并整理
3. 按规范写入 release_notes.txt
4. 将 release_notes.txt 拷贝到 release 目录

**此步骤需要用户交互**，完成后自动进入下一步。

## Step 9: 发布-提测修改点

调用 `发布-提测修改点` skill，完成以下操作：
1. 读取 `note.txt` 获取智能表格字段定义
2. 读取 `release_notes.txt` 获取最新版本修改内容
3. 询问用户确认版本号、提测时间等参数
4. 逐条映射字段（修改内容→影响范围、关注程度等），生成 `rule.txt`
5. 执行 `rule.txt` 推送数据到企业微信智能表格

**此步骤需要用户交互**，完成后自动进入下一步。

## Step 10: 验证

发布完成后，执行完整性检查：

```bash
# 检查 release 目录结构
find release/ -type f | sort

# 检查 release_notes.txt 最新版本条目
tail -30 release/release_notes.txt

# 检查 MD5 标记文件
ls release/1-主控全分区烧录固件/MD5--*
ls release/2-OTA升级固件/MD5--*

# 检查 root 密码标记
ls release/1-主控全分区烧录固件/root密码--*

# 检查冒烟测试表格
ls release/JD2_*_冒烟测试.xlsx

# 检查 4G 模块文件
cat release/3-4G_Module/ja_ver.txt

# 检查杂项目录
ls release/4-脚本-工具-杂项/
```

向用户展示检查结果摘要，标记缺失项（如有）。

## Step 11: 重命名发布目录

验证通过后，将 `release/` 重命名为最终发布目录名。

命名规则：`JA-JD2_V<固件版本号>_<年月日>`

1. 从 `product_list_conf` 读取 JD2 固件版本号（`major_ver.minor_ver.fixbug_ver.build_ver`，其中 `build_ver` 取 JD2 产品段的值）
2. 获取当前日期
3. 重命名目录：

```bash
mv release/ JA-JD2_V<版本号>_$(date +%Y%m%d)
```

**命名示例**：
- `JA-JD2_V05.02.10.15_20260703`
- `JA-JD2_V05.02.10.16_20260707`

## 错误处理

| 错误场景 | 处理方式 |
|---------|---------|
| svn update 失败 | 提示网络或冲突问题，终止发布 |
| filesys/output/ 无构建产物 | 提示先执行 `make`，终止 Step5/6/7 |
| ../trunk_MCU/ 目录不存在 | 提示路径错误，跳过 Step6 |
| bk/4-脚本-工具-杂项/ 不存在 | 提示路径错误，跳过 Step7 的脚本拷贝 |
| 某子 skill 执行失败 | 报告错误，询问是否继续下一步 |

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| 未更新 SVN 就发布 | 必须先 svn update，确保代码为最新 |
| 构建未完成就执行发布 | 必须先确认 filesys/output/ 下有构建产物 |
| 保留旧 release 目录直接覆盖 | 必须先删除旧 release 目录，确保干净发布 |
| 保留旧 JA-JD2_V* 发布目录 | 必须先删除旧发布目录，避免残留 |
| 发布目录命名格式错误 | 必须为 `JA-JD2_V<版本号>_<年月日>` 格式，版本号取 JD2 的 build_ver |
| 忘记重命名 release 目录 | 验证通过后必须将 release/ 重命名为最终发布目录名 |
| 忘记拷贝 nostrip 文件 | 必须拷贝，用于线上 crash 定位 |
| 根目录执行裸 svn 命令报 W155010 | 必须指定已跟踪的文件/目录执行 SVN 命令 |
| root 密码在 skill 里硬编码 | 密码值应从环境变量 `${JOOAN_ROOT_PASSWORD}` 读取，标记文件名为 `root密码--${JOOAN_ROOT_PASSWORD}`，不要在 skill 文本里出现真实密码 |
| 忘记拷贝冒烟测试表格 | 必须从 bk/ 拷贝并重命名为当前版本号 |
