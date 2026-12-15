# 00 — mulAgent Harness 診斷（2026-07-07 Fable 立制）

> 讀者：本 repo 未來 session 的主模型（Sonnet 等級可執行）。本檔是立制當日的證據快照，
> **會過時**——與 repo 現況衝突時以現況為準，並更新本檔（事實更新可自行改）。
> 跨專案通用的 harness 診斷在 `~/.claude/fable/00-diagnosis.md`（他機無此路徑則忽略）。
> 三名依「每 session 浪費量 × 出錯機率」排序，各附已執行的修法。

## 問題 1：專案層空白——每 session 重繳盤點稅（最漏 token）

**證據**：2026-07-07 立制前，repo（255 個追蹤檔）無 CLAUDE.md、無專案 memory、無 delta。
每個 session 都得重新回答「這是什麼、怎麼測、規則在哪」——本次光重建基本事實就花掉
一個約 30k token 的 Explore agent；沒有制度化之前，這筆稅每個 session 都要繳一次，
而且各 session 重建出的理解還不一致。

**修法（已執行）**：立專案 `CLAUDE.md`（路由）＋`docs/fable/50-mulagent-delta.md`
（環境對照與驗收 checklist）＋專案 memory 索引。之後開場只載路由，細節按需查。

## 問題 2：三層「agent／skill」撞名——最容易失焦

本 repo 同時存在三層同名概念，字一樣、層完全不同：

1. **harness 層**：Claude Code session 自己的 subagent 與 skill（守則在 `~/.claude/fable/`）。
2. **產品層**：`.github/AGENTS.md`＋`.github/agents/*.agent.md`＋`.github/skills/`（約 33 個）
   ——這是本 repo 的**產品內容**：治理框架本身。
3. **驗證品層**：VeggieAlly 的程式碼與測試。

**失效模式**：把產品層規則（如「Orchestrator 不寫碼」「一次一題上限 10 題」）誤當自己的
作業限制而綁手綁腳；或反向把 harness 守則寫進 `.github/` 汙染產品。

**修法（已執行）**：專案 CLAUDE.md「先分清你的身分」一節——預設是框架的**開發者**
（改 `.github/` ＝改產品，走一般開發流程），使用者明說才切換為框架的**執行者**。

## 問題 3：文件死宣稱——最容易出錯

已查證的「文件宣稱 vs repo 現況」矛盾（2026-07-07 時點）：

| 宣稱 | 現況 | 出處 |
|---|---|---|
| 團隊使用 Claude 3 Opus / 3.5 Sonnet | agent 檔 frontmatter 為 4.x 系列 | README.md:11 |
| 部署採 Docker + GitHub Actions | `.github/workflows/` 不存在 | VeggieAlly/README.md:19 |
| LineTokenService 無測試 | `LineTokenServiceTests.cs` 存在 | docs/code-review-report.md:327 |
| token 消耗量測基線 | 表格多為「待填」，從未量測 | docs/baseline-pilot.md:30,42 |

**殺傷力**：拿死文件當事實行動（例如信了「無測試」就重寫一份），且死宣稱示範
「這裡的文件可以不遵守」。

**修法**：動工前以 repo 現況為準，不信文件宣稱。事實類矛盾（上表前三項）下次觸及該檔
時順手修；方向類（要不要真做 CI、量測表要不要填）問使用者再動。

## 未決警示（接手先看，處理掉就從本節劃掉）

- **未 commit diff（6 個 `.github/agents/*.agent.md`，2026-07-07 時點）**：model 欄由行銷名
  正規化為 API id，其中 `Claude Opus 4.7`→`claude-opus-4.6` 有**降版疑慮**（疑似筆誤），
  且 qa-qc 由 Opus 改為 `gpt-5.4`（唯一跨供應商）。commit 前先與使用者確認對應是否刻意。
- **`.understand-anything/`**（未追蹤）：understand-anything plugin 的掃描快取，非專案內容，
  勿當專案文件引用；未列入 `.gitignore`，建議補上（需使用者同意再改）。
