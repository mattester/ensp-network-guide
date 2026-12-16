# 华为 eNSP 网络学习资料

**在线打开：<https://mattester.github.io/ensp-network-guide/>**

三份配套资料，按「先学路线 → 卡住查英文 → 背命令贴桌边」的顺序用；网页版打开即看，Word / PDF 可下载打印。

| # | 资料 | 在线版 | 下载 |
|---|---|---|---|
| 01 | **网络学习指南**：理论 + 实验分阶段教程（8 章 + 3 附录，29 个命令块） | [在线阅读](https://mattester.github.io/ensp-network-guide/guide/) | [Word](downloads/华为eNSP网络学习指南：理论+实验分阶段教程.docx) |
| 02 | **交换机英文速查手册**：命令、回显、报错逐句对照（10 章 55 表，175 词条，带搜索 / 朗读） | [在线阅读](https://mattester.github.io/ensp-network-guide/english/) | [Word](downloads/华为eNSP交换机英文速查手册：命令、回显与报错逐句对照.docx) |
| 03 | **命令记忆卡**：视图阶梯 + 五张表 + 五件套（单页 A4） | [打开页面](https://mattester.github.io/ensp-network-guide/card/) | [Word](downloads/华为eNSP命令记忆卡：视图·五张表·五件套.docx) · [PDF](downloads/华为eNSP命令记忆卡：视图·五张表·五件套.pdf) |

## 建议使用顺序

1. **先跑通环境**：按《学习指南》阶段 0 装好 VirtualBox 5.2 → WinPcap → eNSP，做完实验 0（两台 PC 跨网段互通）。
2. **每阶段三件事**：用三句话讲清原理 → 只做一个必做实验 → 故意破坏一处配置。看不懂回显和报错时，去《英文速查》按原句查。
3. **背命令只背固定词**：`display` 看、`undo` 撤，其余交给 `?` 和 `Tab`；记住视图阶梯就不会再遇到 `Unrecognized command`。

## 目录结构

```
.
├── index.html        资料库首页
├── guide/            网络学习指南（网页版）
├── english/          交换机英文速查手册（网页版，交互）
├── card/             命令记忆卡（网页版）
└── downloads/        Word / PDF 原文件
```

> 命令基于 eNSP 的 AR2220 / S5700、VRP 命令体系整理；不同 eNSP 或 VRP 版本在回显格式、默认值与个别提示语上可能略有差异，以设备实际输出为准。
