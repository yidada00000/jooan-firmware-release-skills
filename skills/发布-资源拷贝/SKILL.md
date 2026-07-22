---
name: 发布-资源拷贝
description: Use when copying firmware build artifacts to release directory. Triggers on 发布拷贝, 固件打包, 拷贝bin到release, 拷贝img到release, md5校验, 发布资源整理.
---

# 发布-资源拷贝

将构建产物从 `filesys/output/` 拷贝到 `release/` 对应目录，并生成 MD5 校验标记文件。

**前提**：已在 `trunk_T33` 项目根目录下执行，`release/` 目录已由 `发布-目录创建` skill 创建。

## 流程

```
Step1: 拷贝 JD2*.bin → release/1-主控全分区烧录固件
        │
        ▼
Step2: 拷贝 JD2*.img → release/2-OTA升级固件
        │
        ▼
Step3: 对 1-主控全分区烧录固件 中的 bin 文件生成 MD5 标记
        │
        ▼
Step4: 对 2-OTA升级固件 中的 img 文件生成 MD5 标记
        │
        ▼
Step5: 创建 root 密码标记文件
        │
        ▼
Step6: 拷贝冒烟测试表格
```

## Step 1: 拷贝全分区烧录固件

```bash
cp filesys/output/JD2*.bin release/1-主控全分区烧录固件/
```

## Step 2: 拷贝 OTA 升级固件

```bash
cp filesys/output/JD2*.img release/2-OTA升级固件/
```

## Step 3: 生成 bin 文件 MD5 标记

进入 `release/1-主控全分区烧录固件/`，对每个 `.bin` 文件：

1. 运行 `md5sum` 获取校验值
2. 用 `touch` 创建名为 `MD5--<md5值>` 的标记文件

```bash
cd release/1-主控全分区烧录固件/
for f in *.bin; do
    md5=$(md5sum "$f" | awk '{print $1}')
    touch "MD5--${md5}"
done
cd -
```

## Step 4: 生成 img 文件 MD5 标记

进入 `release/2-OTA升级固件/`，对每个 `.img` 文件执行相同操作：

```bash
cd release/2-OTA升级固件/
for f in *.img; do
    md5=$(md5sum "$f" | awk '{print $1}')
    touch "MD5--${md5}"
done
cd -
```

## Step 5: 创建 root 密码标记文件

在 `release/1-主控全分区烧录固件/` 目录下创建以 `root密码--` 开头的标记文件，用于记录固件的 root 登录密码：

```bash
touch "release/1-主控全分区烧录固件/root密码--${JOOAN_ROOT_PASSWORD}"
```

**密码值**：`${JOOAN_ROOT_PASSWORD}`。格式与 MD5 标记一致，文件名本身即携带信息。

## Step 6: 拷贝冒烟测试表格

从 `bk/` 目录拷贝冒烟测试 Excel 文件到 `release/` 目录，并重命名为当前版本号：

```bash
# 读取当前版本号
VER=$(grep -E '^(major_ver|minor_ver|fixbug_ver)' product_list_conf | sed 's/.*:=\? //' | tr -d ' ' | paste -sd '.')
BUILD=$(sed -n '/ifeq.*PRODUCTNAME.*JD2/,/^[[:space:]]*endif/p' product_list_conf | grep 'build_ver' | sed 's/.*=//')
FULL_VER="${VER}.${BUILD}"

# 拷贝并重命名
cp bk/JD2_*_冒烟测试.xlsx "release/JD2_${FULL_VER}_冒烟测试.xlsx"
```

**重命名规则**：将源文件名中的版本号替换为当前发布的 JD2 版本号（从 `product_list_conf` 读取）。

**示例**：
- 源文件：`bk/JD2_05.02.10.15_冒烟测试.xlsx`
- 目标文件：`release/JD2_05.02.10.16_冒烟测试.xlsx`

**前置检查**：若 `bk/` 下无 `JD2_*_冒烟测试.xlsx` 文件，提示用户确认文件是否存在。

## 验证

拷贝和标记完成后，列出 release 目录结构确认：

```bash
find release/ -type f | sort
```

## 关键文件

| 源文件 | 目标目录 |
|--------|----------|
| `filesys/output/JD2*.bin` | `release/1-主控全分区烧录固件/` |
| `filesys/output/JD2*.img` | `release/2-OTA升级固件/` |
| `bk/JD2_*_冒烟测试.xlsx` | `release/JD2_<版本号>_冒烟测试.xlsx` |

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| MD5 标记文件命名不含 MD5 前缀 | 必须以 `MD5--` 开头，如 `MD5--d41d8cd98f00b204e9800998ecf8427e` |
| 只对部分文件生成 MD5 | 目录内所有 bin/img 文件都必须生成 MD5 标记 |
| 拷贝前未构建 | 必须先确认 `filesys/output/` 下存在 JD2 构建产物 |
| 忘记创建 root 密码标记文件 | 必须在 1-主控全分区烧录固件 目录下创建 `root密码--${JOOAN_ROOT_PASSWORD}` 文件 |
| 拷贝冒烟测试文件未重命名版本号 | 必须将文件名中的版本号替换为当前发布版本号，如 `JD2_05.02.10.16_冒烟测试.xlsx` |
| 忘记拷贝冒烟测试表格 | 必须拷贝到 release 目录，用于测试确认 |
| 使用绝对路径 trunk_T33/release/ | 已在 trunk_T33 根目录下，使用相对路径 `release/` |
| cd 后忘记切回 | for 循环中 cd 进目录后，执行完必须 `cd -` 切回项目根目录 |
