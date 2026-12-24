# N3 公开文献主张审计试点 · 千界花园（N 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-audit-live/commits/main) · **千界花园 N3 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

回答「J1/J4 协议对真实文献主张是否有效」——选一篇已发表文献，跑完整审计流程。

---

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 公开文献主张审计试点 |
| 所属体系 | 千界花园 N3 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 28 次提交 / 2026-12-15 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `SECURITY.md` `docs/` `ledger/` `outreach/` `patents/` `records/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

**花园运营层**：[状态登记](https://github.com/YIMENGLAOSHI/garden-registry) · [证据链（已归档→registry）](https://github.com/YIMENGLAOSHI/garden-registry) · [自我审计（已归档→registry）](https://github.com/YIMENGLAOSHI/garden-registry) · [总索引](https://github.com/YIMENGLAOSHI/garden-index)

## 状态与许可

- **状态**：🟢 活跃 —— GitHub `archived=false`，默认分支 `main`。上表「提交 / 最近推送」是 2026-12-15 的快照，之后每次提交都会改变它。
- **许可**：双许可，以 [LICENSE](LICENSE) 为准 —— 文档与模板（README、`docs/`、`templates/` 等）**CC BY 4.0**；源代码、脚本与测试（`tools/*.py`）**MIT**。GitHub 许可证识别结果为 Other（自定义双许可文本），不是单一 SPDX 许可证。
- **归属与安全**：体系归属与署名见 [NOTICE.md](NOTICE.md)；漏洞请按 [SECURITY.md](SECURITY.md) 私下报告，不要开公开 issue。

## 目录说明

| 目录 | 用途 |
|---|---|
| `docs/` | 立项说明书、审计试点协议 v1、数据纪律、复用矩阵、结项前置清单 |
| `records/` | VO2 太赫兹超表面审计记录：v1（6 篇）、v2（16 篇 + Wilson 95% CI）、全文抽查（3 篇） |
| `outreach/` | 作者核验信草案索引（状态：DRAFT，未发送） |
| `tools/` | `vo2_audit.py` / `vo2_audit_v2.py` 两个确定性审计脚本 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写（当前仅表头，无判定行） |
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

**已知限制（已在 Linux 复现）**：
- 两个脚本把报告写到硬编码的 Windows 路径 `D:\Synthesis\garden_data\`。在 Linux 上运行会在当前目录生成文件名含反斜杠的 4 个文件（`D:\Synthesis\garden_data\vo2_audit.md` 等），判定输出本身正常；本仓不改代码，需要落盘时请自行改路径。

CI 另有 structure 与 ledger validation 两步，见 `.github/workflows/ci.yml`。

## 🔗 关联项目

`docs/复用矩阵.md` 列出的复用对象（编号→仓库映射取自 [garden-index](https://github.com/YIMENGLAOSHI/garden-index)）：

| 项目 | 关系 |
|---|---|
| [garden-stage-gate](https://github.com/YIMENGLAOSHI/garden-stage-gate) | G0 模板 |
| [garden-benchmark](https://github.com/YIMENGLAOSHI/garden-benchmark) | H2 schema |
| [garden-null-registry](https://github.com/YIMENGLAOSHI/garden-null-registry) | H9 登记 |
| [garden-medfalsify](https://github.com/YIMENGLAOSHI/garden-medfalsify) | J1 协议 |
| [garden-baserate](https://github.com/YIMENGLAOSHI/garden-baserate) | J4 协议 |
| [garden-meta-audit](https://github.com/YIMENGLAOSHI/garden-meta-audit) | K4 审计 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
