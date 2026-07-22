# Jooan 固件发布 Skills

一组 [Claude Code](https://claude.ai/code) 的 Skill,用于自动化 Jooan(巨安)IPC 摄像头固件的发布流程。覆盖从 SVN 更新、构建产物拷贝、MD5 标记、4G 模块固件整理、发布日志生成,到企业微信智能表格推送的完整链路。

> 本仓库为**公开脱敏版**:root 密码、webhook key、开发人员名单等敏感信息已移除,使用前需自行配置。详见 [docs/densitization.md](docs/desensitization.md)。

## Skill 清单

| Skill | 作用 | 触发词 |
|-------|------|--------|
| `发布` | 主流程,按顺序串联下面 6 个子 skill | 发布 / 固件发布 / 版本发布 |
| `发布-目录创建` | 创建 `release/` 4 级目录结构 | 发布目录 / 创建发布目录 |
| `发布-资源拷贝` | 拷贝主控 .bin/.img + MD5 标记 + root 密码标记 + 冒烟测试表 | 发布拷贝 / 固件打包 |
| `发布-4g资源拷贝` | 拷贝 4G 模块 MCU 固件(国内 504 + 欧版 Eu)+ 生成 ja_ver.txt | 4G模块拷贝 / 利尔达固件拷贝 |
| `发布-杂项拷贝` | 拷贝 nostrip 调试二进制 + 升级脚本 + 低功耗工具 | 杂项拷贝 / nostrip拷贝 |
| `发布-注意事项.txt` | 从 SVN 日志生成规范化的 release_notes.txt | 发布注意事项 / release notes更新 |
| `发布-提测修改点` | 把修改记录通过 webhook 推送到企业微信智能表格 | 提测修改点 / webhook推送 |

## 目录结构

```
jooan-firmware-release-skills/
├── README.md
├── LICENSE
├── .gitignore
├── skills/                  # 7 个 skill(脱敏后)
│   ├── 发布/SKILL.md
│   ├── 发布-目录创建/SKILL.md
│   ├── 发布-资源拷贝/SKILL.md
│   ├── 发布-4g资源拷贝/SKILL.md
│   ├── 发布-杂项拷贝/SKILL.md
│   ├── 发布-注意事项.txt/SKILL.md
│   └── 发布-提测修改点/SKILL.md
├── config/                   # 配置示例
│   ├── note.txt.example          # 企业微信智能表格字段 schema
│   └── author_map.json.example  # SVN账号→企业微信user_id 映射模板
└── docs/
    └── desensitization.md       # 脱敏说明 + 必填配置项
```

## 安装方法

### 前置条件

- 已安装 Claude Code(CLI)
- 已安装依赖工具(见下方"依赖工具")
- 在 Jooan 固件工程目录下使用(`trunk_T33` 及同级的 `trunk_MCU`)

### 步骤

1. **克隆仓库**

   ```bash
   git clone https://github.com/yidada00000/jooan-firmware-release-skills.git
   cd jooan-firmware-release-skills
   ```

2. **安装 skill**(复制到 Claude 全局 skill 目录)

   ```bash
   # 方式 A:复制(独立副本)
   cp -r skills/* ~/.claude/skills/

   # 方式 B:软链接(改一处全生效,推荐)
   for s in skills/*/; do
     ln -s "$(pwd)/$s" ~/.claude/skills/"$(basename "$s")"
   done
   ```

3. **配置敏感信息**(详见 [docs/desensitization.md](docs/desensitization.md))

   ```bash
   # a. webhook key —— 写入工程根目录的 note.txt 或导出环境变量
   export WECOM_WEBHOOK_KEY=<你的企业微信webhook_key>

   # b. root 密码 —— 使用前导出
   export JOOAN_ROOT_PASSWORD=<固件root密码>

   # c. 人员映射 —— 复制示例并填入你的 SVN 账号和企业微信 user_id
   cp config/author_map.json.example <工程根目录>/author_map.json
   # 然后编辑 author_map.json,把 svn_user_N 换成真实 SVN 账号,填 user_id
   ```

4. **验证安装**:在 Claude Code 里输入 `/发布-目录创建`,能看到 skill 被识别即成功。

## 使用示例

### 完整发布流程(一键)

在 `trunk_T33` 工程根目录下,确保已 `make` 构建出 `filesys/output/` 产物,然后在 Claude Code 里:

```
/发布
```

主 skill 会按顺序执行:SVN 更新 → 清理 release → 创建目录 → 拷贝主控固件 → 拷贝 4G 模块 → 拷贝杂项 → 生成 release_notes → 推送企业微信 → 验证 → 重命名为 `JA-JD2_V<版本号>_<日期>`。

其中 Step 8(发布注意事项)和 Step 9(提测修改点)需要你交互确认参数(SVN 起始版本号、利尔达版本号、提测时间等)。

### 单独调用子 skill

```
/发布-资源拷贝      # 只拷贝主控固件并打 MD5
/发布-4g资源拷贝    # 只整理 4G 模块固件
/发布-提测修改点     # 只推送修改点到企业微信智能表格
```

### 预期产物

```
JA-JD2_V05.02.10.XX_20260722/
├── 1-主控全分区烧录固件/
│   ├── JD2_*.bin
│   └── MD5--<md5值>
│   └── root密码--<密码>
├── 2-OTA升级固件/
│   ├── JD2_*.img
│   └── MD5--<md5值>
├── 3-4G_Module/
│   ├── ja_ver.txt
│   └── Lierda/{CN,EU}/...
├── 4-脚本-工具-杂项/
└── release_notes.txt
```

## 依赖工具

| 工具 | 用途 | 必需 | 检查命令 |
|------|------|------|---------|
| `svn` | 更新代码、获取提交日志、生成 release_notes | 是 | `svn --version` |
| `md5sum` | 生成固件校验标记 | 是 | `md5sum --version` |
| `curl` | 推送企业微信智能表格 | 是(提测修改点) | `curl --version` |
| `python3` | 生成 rule.txt 的 JSON(转义特殊字符) | 是(提测修改点) | `python3 --version` |
| `make` + `mips-linux-uclibc-gnu-gcc` | 交叉编译固件产物 | 是(构建阶段) | `make --version` |
| `jq` | 可选,解析配置 | 否 | `jq --version` |
| `date` | 生成发布目录日期、提测时间戳 | 是 | `date --version` |

快速检查全部依赖:

```bash
for t in svn md5sum curl python3 make date; do command -v $t >/dev/null && echo "✓ $t" || echo "✗ $t 缺失"; done
```

## 测试方法

### 1. Skill frontmatter 校验

确认每个 SKILL.md 的 YAML 头能被解析(name/description 齐全):

```bash
for f in skills/*/SKILL.md; do
  name=$(awk '/^name:/{print $2; exit}' "$f")
  [ -n "$name" ] && echo "✓ $f → name=$name" || echo "✗ $f 缺 name"
done
```

### 2. 目录创建干跑

不依赖构建产物,可直接验证:

```bash
cd /tmp && rm -rf release && mkdir -p release/1-主控全分区烧录固件 release/2-OTA升级固件 release/3-4G_Module release/4-脚本-工具-杂项
ls release/   # 应看到 4 个子目录
```

### 3. MD5 标记干跑

造一个假固件,验证 MD5 标记生成逻辑:

```bash
cd /tmp/release/1-主控全分区烧录固件
echo "fake firmware" > JD2_test.bin
md5=$(md5sum JD2_test.bin | awk '{print $1}')
touch "MD5--${md5}"
ls   # 应看到 JD2_test.bin 和 MD5--<32位md5>
```

### 4. 企业微信 webhook 连通性

用 `config/note.txt.example` 里的"测试文本"字段推一条,验证 key 有效:

```bash
export WECOM_WEBHOOK_KEY=<你的key>
curl "https://qyapi.weixin.qq.com/cgi-bin/wedoc/smartsheet/webhook?key=$WECOM_WEBHOOK_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"add_records":[{"values":{"fgGTzZ":"测试文本","fhMpKX":"1735660800000","fUhIqq":"连通性测试"}}]}'
# 返回 errcode:0 即成功
```

### 5. 字段映射逻辑验证

给一段示例修改文本,验证 `发布-提测修改点` 的影响范围/关注程度映射:

| 输入修改内容 | 预期影响范围 | 预期关注程度 |
|------------|------------|------------|
| "修复云存上传断流问题" | 云存储 | 重点关注(含"断流") |
| "MQTT 心跳超时优化" | MQTT协议 | 常规关注 |
| "产测音频 AGC 校准" | 产测工具+音频 | 常规关注 |
| "修复内存泄漏导致崩溃" | 稳定性内存 | 重点关注(含"崩溃") |

映射规则全文见 [skills/发布-提测修改点/SKILL.md](skills/发布-提测修改点/SKILL.md) 的 Step 4。

## 适配其他项目

本 skill 针对性地引用了 Jooan 特定的路径和命名(`trunk_T33`、`trunk_MCU`、`JD2`、`LierdaEC71X`、`product_list_conf` 等)。移植到其他固件项目时需调整:

- `发布/SKILL.md` 里的产品型号(JD2 → 你的型号)和发布目录命名规则
- `发布-4g资源拷贝/SKILL.md` 里的 MCU 工程路径和文件名格式
- `发布-注意事项.txt/SKILL.md` 里的产品型号白名单(JD2/T33 → 你的型号)和门铃过滤等业务规则

## License

[MIT](LICENSE)
