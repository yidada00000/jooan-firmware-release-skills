---
name: 发布-目录创建
description: Use when preparing firmware release directory structure. Triggers on 发布目录, 创建发布目录, release目录, 版本发布准备, 固件发布目录, 打包发布.
---

# 发布-目录创建

在项目根目录下创建固件发布所需的目录结构。

## 流程

```
Step1: 创建 release 目录
        │
        ▼
Step2: 创建 1-主控全分区烧录固件
        │
        ▼
Step3: 创建 2-OTA升级固件
        │
        ▼
Step4: 创建 3-4G_Module
        │
        ▼
Step5: 创建 4-脚本-工具-杂项
```

## 目录结构

```
release/
├── 1-主控全分区烧录固件/
├── 2-OTA升级固件/
├── 3-4G_Module/
└── 4-脚本-工具-杂项/
```

## 执行

一次性创建所有目录：

```bash
mkdir -p release/1-主控全分区烧录固件 release/2-OTA升级固件 release/3-4G_Module release/4-脚本-工具-杂项
```

创建完成后，用 `ls release/` 验证目录结构。

## 各目录用途

| 目录 | 用途 |
|------|------|
| `1-主控全分区烧录固件` | 全分区烧录固件镜像（.bin），用于产线整片烧录 |
| `2-OTA升级固件` | OTA 升级包，用于设备在线升级 |
| `3-4G_Module` | 4G 模块相关固件和资源 |
| `4-脚本-工具-杂项` | 升级脚本、工具程序、配置文件等 |
