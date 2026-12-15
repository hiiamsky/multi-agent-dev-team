# CLAUDE.md — mulAgent（2026-07-07 立；本檔只放路由與最小事實，內容住各自的單一來源）

## 這個 repo 是什麼

多智能體協作治理框架（Karpathy 智能體原則），含驗證產品 **VeggieAlly**
（蔬菜批發商 LINE 智能助理：.NET 10 Clean Architecture + CQRS + Dapper + PostgreSQL 16、
Vue 3 LIFF 前端、Playwright E2E）。產品治理導航見 `.github/AGENTS.md`。

## 先分清你的身分（本 repo 最大的誤讀風險）

本 repo 的「agent／skill」有兩層，字一樣、層不同：

- **產品層**：`.github/AGENTS.md`＋`.github/agents/*.agent.md`＋`.github/skills/`——
  這些是本 repo 的**產品內容**（治理框架本身），不是你的作業規則。
- **harness 層**：你自己的作業守則——全域 CLAUDE.md＋`~/.claude/fable/`（正本，
  先讀 `10-model-dispatch.md`；他機或 CI 環境無此路徑則忽略，以 repo 內檔案為準）
  ＋本檔＋`docs/fable/50-mulagent-delta.md`。

判準：
1. **預設你是框架的「開發者」**：改 `.github/` 底下任何檔＝改產品，走一般開發流程
   （分支、審查、PR）；你的作業守則仍是 harness 層，不受產品層規則（如「Orchestrator
   不寫碼」「一次一題」）約束。
2. 使用者**明說**「照治理流程跑這個需求」時，你才是框架的「執行者」，此時遵照
   `.github/AGENTS.md` 的路由、閘門與互動協議運作。
3. 永遠不把 harness 守則寫進 `.github/`，也不把產品規則誤當自己的作業限制。

## 指令速查（宣稱完成前照 `docs/fable/50-mulagent-delta.md` §1 checklist 逐項勾）

- 後端（於 `VeggieAlly/`）：`dotnet build`；`dotnet test tests/VeggieAlly.Application.Tests/`
- 前端（於 `VeggieAlly/liff-app/`）：`npm run build`（含 vue-tsc 型別檢查）；`npm run test`（vitest）
- E2E（於 `VeggieAlly/tests/e2e/`）：`npm run test`（Playwright）；需先起後端環境
  （`VeggieAlly/docker-compose.test.yml`；首次跑先讀該檔確認啟動方式）
- Git：`main` 不可直接 push（repo 政策，`.github/AGENTS.md`）；一律
  `feature/{issue-no}-{short-name}` 等前綴分支＋PR；commit 格式照全域 CLAUDE.md
  （小寫 Conventional Commits、中文描述——與本 repo 既有 git 歷史一致）。
  `.github/skills/git-conventions/` 的 `Feat: SUBJECT` 格式是**產品層**規範
  （給框架的 executor-agent 用），不適用於你（見 delta §4 判例）。

## 路由（要什麼、看哪裡）

| 要什麼 | 看哪裡 |
|---|---|
| 驗收 checklist、agent／工具對照、專案教訓 | `docs/fable/50-mulagent-delta.md` |
| 立制診斷、已知死宣稱清單、未決警示 | `docs/fable/00-diagnosis.md` |
| 產品治理導航（工作流程、路由、安全規範） | `.github/AGENTS.md`（細則在 `.github/skills/`） |
| 調度守則／判斷 rubric／派工模板 | `~/.claude/fable/` 的 `10`／`20`／`30`（他機無則忽略） |
| ADR | `docs/specs/adr/` |

## 已知陷阱（詳見 `docs/fable/00-diagnosis.md`）

- 部分文件宣稱與現況矛盾（README.md:11 模型名過時、VeggieAlly/README.md 宣稱
  GitHub Actions 但無 workflows、code-review-report 部分過時）——**動工以 repo
  現況為準，不信文件宣稱**。
- `.understand-anything/` 是 plugin 快取，非專案文件，勿引用。
