# N3 公开文献主张审计试点 · 千界花园（N 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-11 · 21 次提交 · **千界花园 N3 系**
> 🏠 [账户主页](https://github.com/yimeng2026) ｜ 🗂 [全目录 garden-index](https://github.com/yimeng2026/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/yimeng2026/garden-registry)

回答「J1/J4 协议对真实文献主张是否有效」——选一篇已发表文献，跑完整审计流程。

---

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 公开文献主张审计试点 |
| 所属体系 | 千界花园 N3 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 21 次提交 / 2026-12-11 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `outreach/` `patents/` `records/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

**花园运营层**：[状态登记](https://github.com/yimeng2026/garden-registry) · [证据链（已归档→registry）](https://github.com/yimeng2026/garden-registry) · [自我审计（已归档→registry）](https://github.com/yimeng2026/garden-registry) · [总索引](https://github.com/yimeng2026/garden-index)

## 目录说明

| 目录 | 用途 |
|---|---|
| `docs/` | 立项说明书、审计试点协议 v1、数据纪律、复用矩阵 |
| `records/` | 审计记录：逐篇 VO2 太赫兹超表面论文的判定与原文摘录 |
| `outreach/` | 外联对象索引 |
| `tools/` | `vo2_audit.py` / `vo2_audit_v2.py` 两个确定性审计脚本 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 语法自检（与 CI 一致）
python3 -m compileall -q tools

# 6 篇审计（v1）
python3 tools/vo2_audit.py

# 16 篇审计 + Wilson 95% CI（v2）
python3 tools/vo2_audit_v2.py
```

**未在本机验证**：
- 两个脚本把报告写到硬编码的 Windows 路径 `D:\Synthesis\garden_data\`。在 Linux 上运行会在当前目录生成名字里带反斜杠的文件（判定输出本身正常），落盘路径不可用；本仓不改代码，故只验证了「打印/判定」部分。
