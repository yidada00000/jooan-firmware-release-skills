---
name: 发布-杂项拷贝
description: Use when copying misc files (nostrip binary, scripts, tools) to release directory. Triggers on 杂项拷贝, 脚本工具拷贝, nostrip拷贝, 4-脚本-工具-杂项.
---

# 发布-杂项拷贝

将 nostrip 调试二进制、升级脚本、低功耗工具等杂项文件拷贝到 `release/4-脚本-工具-杂项/`。

## 流程

```
Step1: 拷贝 jooanipc*_nostrip 文件
        │
        ▼
Step2: 拷贝 bk/4-脚本-工具-杂项 中的指定目录和文件
        │
        ▼
验证
```

## Step 1: 拷贝 nostrip 调试二进制

从 `filesys/output/` 拷贝 `jooanipc*_nostrip` 文件至 `release/4-脚本-工具-杂项/`：

```bash
cp filesys/output/jooanipc*_nostrip release/4-脚本-工具-杂项/
```

**说明**：nostrip 文件是未裁剪符号表的调试版本，用于 crash 分析和 addr2line 定位，命名格式为 `jooanipc_<版本号>_nostrip`，如 `jooanipc_05.02.10.16_nostrip`。

**前置检查**：若 `filesys/output/` 下无 `jooanipc*_nostrip` 文件，提示用户先执行 `make` 构建。

## Step 2: 拷贝脚本工具和低功耗文件

从 `bk/4-脚本-工具-杂项/` 目录下拷贝以下内容至 `release/4-脚本-工具-杂项/`：

1. **TF卡升级-MCU升级-脚本\*** 目录（整个目录拷贝）
2. **低功耗\*** 文件（所有以"低功耗"开头的文件）

```bash
# 拷贝 TF卡升级-MCU升级-脚本 目录
cp -r bk/4-脚本-工具-杂项/TF卡升级-MCU升级-脚本* release/4-脚本-工具-杂项/

# 拷贝 低功耗 文件
cp bk/4-脚本-工具-杂项/低功耗* release/4-脚本-工具-杂项/
```

**参考示例**：
- `TF卡升级-MCU升级-脚本-V20260110A/` — TF卡和MCU升级脚本目录
- `低功耗_4G设备_国内_厂测生产使用脚本V1.2.zip` — 低功耗生产测试脚本压缩包

## 验证

拷贝完成后，列出目录内容确认：

```bash
find release/4-脚本-工具-杂项/ -type f | sort
```

预期包含：
- `jooanipc_*_nostrip` — 调试二进制
- `TF卡升级-MCU升级-脚本-*/` 下的脚本文件
- `低功耗*` 文件

## 关键文件

| 路径 | 用途 |
|------|------|
| `filesys/output/jooanipc*_nostrip` | 未裁剪符号的调试二进制 |
| `bk/4-脚本-工具-杂项/` | 参考目录，存放升级脚本和低功耗工具 |
| `release/4-脚本-工具-杂项/` | 发布目标目录 |

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| 忘记拷贝 nostrip 文件 | 必须拷贝，用于线上 crash 定位 |
| 只拷贝 TF卡升级 目录内容而非整个目录 | 必须用 `cp -r` 拷贝整个目录 |
| 遗漏低功耗文件 | 必须用通配符 `低功耗*` 拷贝所有匹配文件 |
| 构建未完成就执行 | 必须先确认 `filesys/output/` 下存在 nostrip 文件 |
