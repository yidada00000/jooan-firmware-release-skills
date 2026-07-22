---
name: 发布-4g资源拷贝
description: Use when copying 4G module MCU firmware to release directory. Triggers on 4G模块拷贝, 利尔达固件拷贝, MCU固件发布, CN/EU固件, LierdaEC71X.
---

# 发布-4g资源拷贝

从 MCU 构建产物中拷贝 4G 模块固件到 `release/3-4G_Module/`。

**前提**：已在 `trunk_T33` 项目根目录下执行，`release/` 目录已由 `发布-目录创建` skill 创建。

## 流程

```
Step1: 创建 release/3-4G_Module 目录结构
        │
        ▼
Step2: 从 ../trunk_MCU/LierdaEC71X_504/out 拷贝文件至 CN 目录
        │
        ▼
Step3: 从 ../trunk_MCU/LierdaEC71X_Eu/out 拷贝文件至 EU 目录
        │
        ▼
Step4: 生成 ja_ver.txt
```

## 目录结构

直接按以下固定结构创建 `release/3-4G_Module/`：

```
release/3-4G_Module/
├── ja_ver.txt
└── Lierda/
    ├── CN/
    │   ├── 000-国内利尔达固件          （touch 创建的空文件，占位）
    │   ├── <版本号>.binpkg             （从 504/out/ 同名文件拷贝，如 0.0.0.180.binpkg）
    │   ├── ap_lierda_app.bin
    │   ├── ap_lierda_app.elf
    │   ├── ap_lierda_app.map
    │   ├── comdb.txt
    │   ├── mem_map.txt
    │   └── OTA_MCU_*.bin               （如 OTA_MCU_0.0.0.180.bin）
    └── EU/
        ├── 000-欧版利尔达固件            （touch 创建的空文件，占位）
        ├── <EU版本号>-LD02B<日期>.binpkg （从 Eu/out/lierda_app.binpkg 重命名拷贝，如 165-LD02B20260707.binpkg）
        ├── ap_lierda_app.bin
        ├── ap_lierda_app.elf
        ├── ap_lierda_app.map
        ├── comdb.txt
        ├── imagedata.json               （从 Eu/out/ 同名拷贝）
        ├── mem_map.txt
        └── OTA_MCU_LD02B_V<EU版本号>.bin （如 OTA_MCU_LD02B_V165.bin）
```

## 产品与目录映射

| MCU 工程目录 | release 目录 | 说明 |
|-------------|-------------|------|
| `../trunk_MCU/LierdaEC71X_504/out/` | `release/3-4G_Module/Lierda/CN/` | 国内版 |
| `../trunk_MCU/LierdaEC71X_Eu/out/` | `release/3-4G_Module/Lierda/EU/` | 欧版 |

## Step 1: 创建目录结构

```bash
mkdir -p release/3-4G_Module/Lierda/CN
mkdir -p release/3-4G_Module/Lierda/EU
touch release/3-4G_Module/Lierda/CN/000-国内利尔达固件
touch release/3-4G_Module/Lierda/EU/000-欧版利尔达固件
```

## Step 2: 拷贝 CN 文件（LierdaEC71X_504）

从 `../trunk_MCU/LierdaEC71X_504/out/` 拷贝以下文件至 `release/3-4G_Module/Lierda/CN/`：

| 源文件（504/out/） | 目标 | 说明 |
|-------------------|------|------|
| `<版本号>.binpkg` | 同名拷贝 | 如 `0.0.0.180.binpkg` |
| `ap_lierda_app.bin` | 同名拷贝 | |
| `ap_lierda_app.elf` | 同名拷贝 | |
| `ap_lierda_app.map` | 同名拷贝 | |
| `comdb.txt` | 同名拷贝 | |
| `mem_map.txt` | 同名拷贝 | |
| `OTA_MCU_*.bin` | 同名拷贝 | OTA 升级文件，如 `OTA_MCU_0.0.0.180.bin` |

```bash
CN_SRC=../trunk_MCU/LierdaEC71X_504/out
CN_DST=release/3-4G_Module/Lierda/CN

cp ${CN_SRC}/*.binpkg ${CN_DST}/
cp ${CN_SRC}/ap_lierda_app.bin ${CN_DST}/
cp ${CN_SRC}/ap_lierda_app.elf ${CN_DST}/
cp ${CN_SRC}/ap_lierda_app.map ${CN_DST}/
cp ${CN_SRC}/comdb.txt ${CN_DST}/
cp ${CN_SRC}/mem_map.txt ${CN_DST}/
cp ${CN_SRC}/OTA_MCU_*.bin ${CN_DST}/
```

## Step 3: 拷贝 EU 文件（LierdaEC71X_Eu）

从 `../trunk_MCU/LierdaEC71X_Eu/out/` 拷贝至 `release/3-4G_Module/Lierda/EU/`。

**注意 EU 的 binpkg 文件需要重命名**：源文件名为 `lierda_app.binpkg`，需重命名为 `<EU版本号>-LD02B<当天日期>.binpkg` 格式。

EU 版本号从 `OTA_MCU_LD02B_V<EU版本号>.bin` 文件名中提取（去掉 V 前缀），如 `OTA_MCU_LD02B_V165.bin` → EU 版本号为 `165`。

| 源文件（Eu/out/） | 目标 | 说明 |
|-------------------|------|------|
| `lierda_app.binpkg` | 重命名为 `<EU版本号>-LD02B<YYYYMMDD>.binpkg` | 从 OTA_MCU 文件名提取版本号，日期取当天 |
| `ap_lierda_app.bin` | 同名拷贝 | |
| `ap_lierda_app.elf` | 同名拷贝 | |
| `ap_lierda_app.map` | 同名拷贝 | |
| `comdb.txt` | 同名拷贝 | |
| `imagedata.json` | 同名拷贝 | |
| `mem_map.txt` | 同名拷贝 | |
| `OTA_MCU_LD02B_V*.bin` | 同名拷贝 | OTA 升级文件 |

```bash
EU_SRC=../trunk_MCU/LierdaEC71X_Eu/out
EU_DST=release/3-4G_Module/Lierda/EU

# 提取 EU 版本号（从 OTA_MCU 文件名中提取 V 后面的数字）
EU_VER=$(ls ${EU_SRC}/OTA_MCU_LD02B_V*.bin | sed 's/.*_V//' | sed 's/\.bin//')
TODAY=$(date +%Y%m%d)

# 重命名拷贝 binpkg
cp ${EU_SRC}/lierda_app.binpkg "${EU_DST}/${EU_VER}-LD02B${TODAY}.binpkg"

# 同名拷贝其他文件
cp ${EU_SRC}/ap_lierda_app.bin ${EU_DST}/
cp ${EU_SRC}/ap_lierda_app.elf ${EU_DST}/
cp ${EU_SRC}/ap_lierda_app.map ${EU_DST}/
cp ${EU_SRC}/comdb.txt ${EU_DST}/
cp ${EU_SRC}/imagedata.json ${EU_DST}/
cp ${EU_SRC}/mem_map.txt ${EU_DST}/
cp ${EU_SRC}/OTA_MCU_LD02B_V*.bin ${EU_DST}/
```

## Step 4: 生成 ja_ver.txt

拷贝完成后，生成 `release/3-4G_Module/ja_ver.txt`，内容格式：

```
<固件版本号>
CN：<CN MCU版本号>
EU：V<EU MCU版本号>
```

- 固件版本号从 `product_list_conf` 读取（JD2 产品段），拼接 `major_ver.minor_ver.fixbug_ver.build_ver`
- CN MCU 版本号从 binpkg 文件名提取（如 `0.0.0.180.binpkg` → `0.0.0.180`）
- EU MCU 版本号从 OTA_MCU 文件名提取（如 `OTA_MCU_LD02B_V165.bin` → `V165`，保留 V 前缀）

```bash
# 读取固件版本号
VER=$(grep -E '^(major_ver|minor_ver|fixbug_ver)' product_list_conf | sed 's/.*:=\? //' | tr -d ' ' | paste -sd '.')
BUILD=$(sed -n '/ifeq.*PRODUCTNAME.*JD2/,/^[[:space:]]*endif/p' product_list_conf | grep 'build_ver' | sed 's/.*=//')
FW_VER="${VER}.${BUILD}"

# 读取 MCU 版本号
CN_VER=$(ls release/3-4G_Module/Lierda/CN/*.binpkg | sed 's/.*\///' | sed 's/\.binpkg//')
EU_VER=$(ls release/3-4G_Module/Lierda/EU/OTA_MCU_LD02B_V*.bin | sed 's/.*_V//' | sed 's/\.bin//' | sed 's/^/V/')

# 写入 ja_ver.txt
cat > release/3-4G_Module/ja_ver.txt << EOF
${FW_VER}
CN：${CN_VER}
EU：${EU_VER}
EOF
```

**ja_ver.txt 示例**：
```
05.02.10.16
CN：0.0.0.180
EU：V165
```

## 验证

```bash
find release/3-4G_Module/ -type f | sort
```

确认 release 目录结构与上方固定结构一致。

## 关键文件

| 路径 | 用途 |
|------|------|
| `../trunk_MCU/LierdaEC71X_504/out/` | CN MCU 构建产物 |
| `../trunk_MCU/LierdaEC71X_Eu/out/` | EU MCU 构建产物（含 imagedata.json） |
| `product_list_conf` | 固件版本号 |

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| EU 的 binpkg 直接同名拷贝 | 源文件名是 `lierda_app.binpkg`，必须重命名为 `<EU版本号>-LD02B<YYYYMMDD>.binpkg` 格式，如 `165-LD02B20260707.binpkg` |
| EU 版本号带 V 前缀出现在 binpkg 文件名中 | binpkg 文件名中 EU 版本号不带 V 前缀（`165-LD02B...`），但 ja_ver.txt 中保留 V 前缀（`V165`） |
| 忘记创建 000 占位文件 | `000-国内利尔达固件` 和 `000-欧版利尔达固件` 是 touch 创建的空文件，不是目录，必须用 touch 创建 |
| 忘记生成 ja_ver.txt | 拷贝完成后必须生成版本信息文件 |
| EU 缺少 imagedata.json | EU 目录比 CN 多一个 imagedata.json 文件，从 `../trunk_MCU/LierdaEC71X_Eu/out/` 拷贝 |
| 使用绝对路径 trunk_MCU/ | 已在 trunk_T33 根目录下，MCU 目录使用相对路径 `../trunk_MCU/` |
