# 脱敏说明 / Desensitization Notes

本仓库是 Jooan 固件发布流程 skill 的**公开脱敏版**。以下信息已从原始 skill 中移除或替换为占位符,使用前需自行配置。

## 必须自填的配置项

### 1. 企业微信智能表格 Webhook Key

- **用途**:`发布-提测修改点` skill 通过此 key 向企业微信智能表格推送修改记录
- **位置**:不在 skill 里硬编码,运行时从 `note.txt` 或环境变量读取
- **获取方式**:企业微信管理后台 → 文档 → 智能表格 → webhook 集成
- **配置方式**(二选一):
  - 写入本地 `note.txt`(已被 `.gitignore` 排除,不会上传)
  - 导出环境变量:`export WECOM_WEBHOOK_KEY=<你的key>`
- **格式**:`https://qyapi.weixin.qq.com/cgi-bin/wedoc/smartsheet/webhook?key=<64位字符>`

### 2. root 密码

- **用途**:`发布` / `发布-资源拷贝` skill 创建 `root密码--<密码>` 标记文件
- **位置**:skill 中以 `${JOOAN_ROOT_PASSWORD}` 占位
- **配置方式**:使用前 `export JOOAN_ROOT_PASSWORD=<固件root密码>`
- **⚠️ 不要把真实密码写进 skill 文本或提交到仓库**

### 3. 开发人员映射 (author_map.json)

- **用途**:`发布-提测修改点` 把 SVN 作者映射到企业微信 user_id
- **位置**:仓库提供 `config/author_map.json.example` 占位模板
- **配置方式**:
  1. 复制 `config/author_map.json.example` 为项目根目录的 `author_map.json`
  2. 把 `svn_user_N` 替换为你的 SVN 账号
  3. 填入对应的企业微信 user_id(企业微信管理后台 → 通讯录 → 成员账号)
- **⚠️ `author_map.json` 已被 `.gitignore` 排除,不会上传**

## 已脱敏的内容

| 原始信息 | 脱敏后 | 涉及文件 |
|---------|--------|---------|
| root 密码明文 | `${JOOAN_ROOT_PASSWORD}` | 发布, 发布-资源拷贝 |
| webhook key(64位) | 不含,从运行时配置读取 | 发布-提测修改点 |
| 9 个真实 SVN 账号 | `svn_user_1..9` / `svn_user_a,b` | 发布-提测修改点, 发布-注意事项.txt |
| SVN 起始版本号 r<NNNN> | `<SVN_START_REV>` | 发布-注意事项.txt |
| 示例开发人员姓名 | `<developer>` | 发布-注意事项.txt |

## 不会上传的本地文件

`.gitignore` 排除以下文件(含真实敏感数据):

- `rule.txt` — 含真实 webhook key 的 curl 命令
- `note.txt` — 本地实际字段配置(用 `config/note.txt.example` 替代)
- `author_map.json` — 本地实际人员映射(用 `.example` 替代)
- `release_notes.txt` — 内部修改记录
- `release/` — 发布产物
- `*.bin/*.img/*.binpkg/*.elf/*.xlsx` — 固件二进制和测试表格
