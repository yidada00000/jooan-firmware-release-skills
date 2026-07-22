---
name: 发布-提测修改点
description: Use when pushing release modification records to WeChat Work smartsheet via webhook. Triggers on 提测修改点, 推送修改点, 发送修改点, webhook推送, 智能表格推送.
---

# 发布-提测修改点

从 `release_notes.txt` 读取最新版本的修改条目，按规范格式填充到 `rule.txt`，然后执行 curl 推送到企业微信智能表格。

## 流程

```
Step1: 读取 note.txt 获取字段定义
        │
        ▼
Step2: 读取 release_notes.txt + SVN日志 → 获取修改内容和开发人员
        │
        ▼
Step3: 询问用户确认参数（版本号、提测时间、是否过滤）
        │
        ▼
Step4: 逐条映射字段 → 生成 rule.txt
        │
        ▼
Step5: 执行 rule.txt 推送数据
```

## Step 1: 读取字段定义

读取 `note.txt`，获取企业微信智能表格的字段 ID、列名、类型定义。

关键字段映射（从 note.txt 的 schema 中提取）：

| FIELD_ID | 列名 | 类型 | 填写格式 |
|----------|------|------|----------|
| `fgGTzZ` | 版本号 | text | 直接传字符串，如 `"05.02.10.16"` |
| `fhMpKX` | 提测时间 | date_time | 传毫秒时间戳字符串，如 `"1783353600000"` |
| `fVFHhF` | 开发人员 | user | `[{"user_id": "xxx"}]`，从 SVN 作者映射获取 |
| `fUhIqq` | 修改内容 | text | 直接传字符串 |
| `fnkDiG` | 影响范围 | multiple_select | 传数组 `[{"text": "xxx"}, ...]` |
| `fyPpZd` | 解决问题点 | text | 直接传字符串 |
| `f1Bclj` | 关注程度 | single_select | 传数组 `[{"text": "xxx"}]`，可选值：重点关注、挂机关注、常规关注 |
| `fhrqy3` | 生效方式 | single_select | 传数组 `[{"text": "xxx"}]`，可选值：升级生效、升级不生效、恢复出厂有效 |
| `fTdrAB` | 开发小组长确认 | user | 传空数组 `[]`（或用户指定 user_id） |

**可选影响范围**（从 note.txt 的 enum 提取）：SD卡录像、智能录像、4G配网、WiFi配网、音频、对讲、视频编码、云存储、算法报警功能、弱网与断网、产测工具、图像、夜视功能、云台功能、P2P协议、MQTT协议、OSD、稳定性内存、VMS、深立产测、OTA升级、SD卡升级、指示灯

## Step 2: 读取最新版本修改内容和开发人员

### 2.1 解析 release_notes.txt

1. 读取 `release_notes.txt`，定位最新版本条目（最后一个 `/****************************************************/` 分隔符之后的内容）
2. 解析四个分类：JD2修改、共性修改、非关键修改、遗留问题
3. 提取每条修改的文本内容

### 2.2 获取 SVN 日志中的作者信息

每条修改记录需要关联开发人员。获取方式：

1. 从发布-注意事项.txt 步骤中使用的 SVN 起始版本号获取范围（若上下文中无此信息，询问用户）
2. 执行 `svn log -r <起始版本号>:HEAD source/` 获取完整日志
3. 将 SVN 日志中的作者（如 `svn_user_a`、`svn_user_b`）与 release_notes.txt 中的修改条目进行匹配

**匹配规则**：SVN 日志的说明文字与 release_notes.txt 中的修改条目文本进行模糊匹配，取最佳匹配的作者作为该条修改的开发人员。若多条 SVN 提交对应同一条修改记录（如"修复字符串末尾无\0导致崩溃问题"有 r8340、r8341、r8342 三次提交），取首次提交的作者。

### 2.3 作者映射

读取项目根目录的 `author_map.json`，将 SVN 用户名映射为企业微信 user_id：

```json
{
    "svn_user_1": "",
    "svn_user_2": "",
    "svn_user_3": "",
    "svn_user_4": "",
    "svn_user_5": "",
    "svn_user_6": "",
    "svn_user_7": "",
    "svn_user_8": "",
    "svn_user_9": ""
}
```

**user_id 获取方式**：企业微信管理后台 → 通讯录 → 成员账号。当前所有 user_id 为空，`fVFHhF` 字段传 `[]`。后续获取到有效 user_id 后填入即可。

**注意**：`author_map.json` 中的 user_id 值需要用户填写有效的企业微信 user_id，空字符串表示未配置。未配置的作者，`fVFHhF` 字段传空数组 `[]`。

**映射文件不存在**：若 `author_map.json` 不存在，`fVFHhF` 字段全部传空数组 `[]`，并向用户提示可创建映射文件。

## Step 3: 询问用户确认

使用 AskUserQuestion 询问以下信息：

| 参数 | 说明 | 默认值 |
|------|------|--------|
| 版本号 | 从 product_list_conf 读取 | 自动获取 |
| 提测时间 | 毫秒时间戳 | 当天 00:00 UTC+8 |
| 发送范围 | 发送哪些分类 | 全部（JD2修改+共性修改+非关键修改） |
| 开发人员 | author_map.json 中未配置的作者列表 | 提示用户补充 |

提示中应展示：
- 当前版本号
- 各分类条目数量
- 预计总发送条数

## Step 4: 字段映射规则

### 4.1 修改内容 → 影响范围映射

根据修改内容的关键字自动匹配影响范围标签：

| 关键字 | 影响范围 |
|--------|----------|
| 云存、云存储 | 云存储 |
| P2P、tutk、TUTK | P2P协议 |
| MQTT | MQTT协议 |
| 音频、AGC、AO、扬声 | 音频 |
| 对讲、双向语音 | 对讲 |
| 产测、工厂、厂测 | 产测工具 |
| 深立产测 | 深立产测 |
| OTA、升级 | OTA升级 |
| SD卡、卡回放、卡录、断录 | SD卡录像 |
| SD卡升级 | SD卡升级 |
| RTSP、rtsp、编码、帧率 | 视频编码 |
| 算法、人形、侦测、检测 | 算法报警功能 |
| 智能录像 | 智能录像 |
| ntp、时间同步 | 弱网与断网 |
| 省电、休眠、唤醒 | 弱网与断网 |
| sensor、曝光、图像 | 图像 |
| 夜视、IR-cut、ircut | 夜视功能 |
| 云台、PTZ | 云台功能 |
| OSD、水印 | OSD |
| VMS | VMS |
| 指示灯、LED | 指示灯 |
| logcat、workstate | 稳定性内存 |
| 崩溃、内存、\0 | 稳定性内存 |
| 编译报错 | 稳定性内存 |
| WiFi、wifi | WiFi配网 |
| 4G、vsim | 4G配网 |

**多标签**：一条修改可匹配多个影响范围（如"产测+音频"、"OTA+WiFi"）

**默认**：无法匹配的归为"稳定性内存"

### 4.2 关注程度映射

| 条件 | 关注程度 |
|------|----------|
| 包含"崩溃"、"死机"、"变砖" | 重点关注 |
| 包含"断录"、"断流" | 重点关注 |
| 包含"排查"、"挂测"、"定位" | 挂机关注 |
| 其余 | 常规关注 |

### 4.3 生效方式映射

| 条件 | 生效方式 |
|------|----------|
| 包含"OTA"、"升级"且未提及"恢复出厂" | 升级生效 |
| 明确标注"恢复出厂才生效" | 恢复出厂有效 |
| 明确标注"升级后不生效" | 升级不生效 |
| 默认 | 升级生效 |

### 4.4 解决问题点

去掉修改内容中的产品前缀（如"T33 "、"T33 source "、"JD2 "），保留核心问题描述。

### 4.5 生成 rule.txt

使用 Python 生成 JSON 格式的 curl 命令，写入 `rule.txt`：

```python
import json

payload = {"add_records": add_records}
json_str = json.dumps(payload, ensure_ascii=False, indent=4)

curl_cmd = """curl 'https://qyapi.weixin.qq.com/cgi-bin/wedoc/smartsheet/webhook?key=<webhook_key>' \
   -H 'Content-Type: application/json' \
   -d '""" + json_str + "'"

with open('rule.txt', 'w') as f:
    f.write(curl_cmd)
```

**重要**：必须用 `json.dumps` 生成 JSON，确保特殊字符（如 `\0`）正确转义。不要用 bash heredoc。

**webhook key**：从 `note.txt` 或上次成功执行的 `rule.txt` 中读取。不要在 skill 中硬编码。

## Step 5: 执行推送

```bash
bash rule.txt
```

检查返回结果：
- `errcode: 0` → 推送成功，展示写入条数
- `errcode: 40058` → 字段格式错误，检查字段 ID 和值格式
- `errcode: 2022034` → 字段值校验失败，通常是 date_time 格式问题

### 格式踩坑记录

| 字段类型 | 正确格式 | 错误格式 |
|----------|----------|----------|
| text | `"字符串"` | `[{"type":"text","text":"字符串"}]` |
| date_time | `"1783353600000"` | `1783353600000` 或 `[1783353600000]` |
| single_select | `[{"text":"xxx"}]` | `"xxx"` |
| multiple_select | `[{"text":"a"},{"text":"b"}]` | `["a","b"]` |
| user | `[]` 或 `[{"user_id":"xxx"}]` | `""` |

## 关键文件

| 文件 | 用途 |
|------|------|
| `note.txt` | 智能表格字段定义（schema） |
| `release_notes.txt` | 版本修改记录，数据来源 |
| `rule.txt` | 生成的 curl 命令，执行后推送数据 |
| `product_list_conf` | 读取固件版本号 |
| `author_map.json` | SVN 作者 → 企业微信 user_id 映射表 |

## Common Mistakes

| 错误 | 正确做法 |
|------|----------|
| text 字段用数组包裹 | text 类型直接传字符串，如 `"fUhIqq": "修改内容"` |
| date_time 用数字类型 | 必须传字符串 `"1783353600000"`，不能传数字 |
| 用 bash heredoc 生成 rule.txt | 必须用 Python json.dumps 生成，避免特殊字符转义问题 |
| 影响范围标签名不匹配 | 标签名必须与 note.txt 中 enum 定义完全一致 |
| 所有条目都标为"常规关注" | 崩溃/断录类问题应标为"重点关注"，排查中问题应标为"挂机关注" |
| 忘记执行 rule.txt | 生成后必须执行推送 |
| 开发人员字段填 SVN 用户名 | `fVFHhF` 必须填企业微信 user_id，不是 SVN 用户名。需通过 `author_map.json` 映射 |
| author_map.json 中 user_id 为空 | 未配置映射的作者应传 `[]`，不能传 `[{"user_id": ""}]` |
| 忘记获取 SVN 作者 | 必须在 Step 2 获取 SVN 日志，将作者与修改条目匹配 |
| SVN 日志命令未指定已跟踪目录 | 必须指定 `source/` 子目录，如 `svn log -r X:HEAD source/`，避免 W155010 错误 |
| 生效方式只有"升级生效"一个选项 | note.txt 中有三个选项：升级生效、升级不生效、恢复出厂有效，需根据修改内容判断 |
