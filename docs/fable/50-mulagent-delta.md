# 50 — mulAgent delta（環境對照與專案特有判準）

> 讀者：本 repo 每個 session 的主模型（Sonnet 等級可執行）。制度核心（原則、rubric、
> 模板）在 `~/.claude/fable/`（他機或 CI 無此路徑則忽略，本檔自足可用）；與核心檔
> 重複的原則以核心檔為準，本檔只放**本 repo 的環境對照與特有判準**。
> 維護規則照核心檔 `40-maintenance-protocol.md`：改前備份、教訓寫回 §5、>200 行精簡。
> 本檔隨 repo 入庫，**不得寫入其他專案的路徑或內容**。

## 1. 驗收指令 checklist（宣稱「完成」前逐項勾選；Fail Loud——沒跑的明說原因）

**動到後端（`VeggieAlly/src/`）**：
- [ ] `dotnet build` 0 error 0 warning（於 `VeggieAlly/`）。
- [ ] `dotnet test tests/VeggieAlly.Application.Tests/` 全綠（目前唯一的 .NET 測試專案；
      新增測試專案後更新本行）。

**動到前端（`VeggieAlly/liff-app/`）**：
- [ ] `npm run build` 成功（含 vue-tsc 型別檢查）。
- [ ] `npm run test` 全綠（vitest）。

**動到跨端流程／UI 關鍵路徑**：
- [ ] E2E：`VeggieAlly/tests/e2e/` 的 `npm run test`（Playwright）。後端環境需先起
      （`VeggieAlly/docker-compose.test.yml`）；E2E 失敗先懷疑環境（後端起了嗎、
      seed 資料在嗎）再懷疑程式。

**動到治理檔（`.github/AGENTS.md`／`agents/`／`skills/`）——沒有測試套件可驗，改用：**
- [ ] 一致性檢查：AGENTS.md 導航表引用的每個 skill／agent 檔**確實存在**
      （曾有 revert/reapply 歷史，斷鏈風險真實存在）。
- [ ] 交叉引用不互相矛盾（例：AGENTS.md 的摘要 vs skill 細則——衝突時以 skill 為準，
      這是產品層自己的規則，修摘要不修權威）。
- [ ] fresh-context agent read-back：引述修改後的關鍵段落，回答「照這段做第一步是什麼」。

**所有變更共通**：
- [ ] 驗收方式符合核心檔 `10` §6 風險分級（微小改動靠工具回饋即可，勿儀式化）。
- [ ] push 前把關：碰端點／認證／授權／輸入處理／SQL／機密 → 三 auditor
      （api-security-auditor／code-reviewer／owasp-top10-auditor）無未處置 critical/high；
      純文件／設定可略（全域規則）。
- [ ] `main` 不直接 push；分支＋PR，merge 由人類做（全域鐵則）。

## 2. Agent／工具對照（核心檔 `10` §2 表格的本 repo 版）

| 核心檔說的 | 本 repo 實際 |
|---|---|
| 專案領域 reviewer | 無專屬 reviewer agent——後端/SQL/安全審查用三 auditor＋`code-review` skill；SQL 另可參照產品層 `.github/skills/sql-code-review/`（它是產品內容，但 checklist 本身可借用） |
| 文件查詢 MCP | .NET／Vue／Playwright 用 `context7` MCP；查不到再 WebFetch 官方文件 |
| 完整測試指令 | 見 §1（後端＋前端＋E2E 三段，動到哪段跑哪段；跨段變更全跑） |
| 實跑驗證 | 後端：`dotnet run` 打端點；前端：`run`／`verify` skill 或 playwright MCP |

**注意**：`.github/skills/` 底下約 33 個目錄是**產品層 skill**（給治理框架的 agent 用），
不是你的 harness skill——你的可用 skill 以當下 session 的 available-skills 清單為準，
兩者不可混用（撞名風險見 `00-diagnosis.md` 問題 2）。

## 3. 本 repo 特有「方向錯了」訊號（補充核心檔 `20` R4，命中即停）

- 想直接 push `main` 或自行 merge PR——repo 政策＋全域鐵則雙重禁止，一律分支＋PR＋人類 merge。
- 以為自己要遵守「Orchestrator 不寫碼」「一次一題上限 10 題」等產品層規則而綁手——
  先回 CLAUDE.md「先分清你的身分」：你預設是開發者，不是治理框架裡的角色。
- 引用 README／docs 的宣稱當事實依據（模型名、CI、測試覆蓋）——先對 repo 現況查證
  （死宣稱清單見 `00-diagnosis.md` 問題 3）。
- 改 `.github/agents/*.agent.md` 的 model 欄時不查證 API id 是否存在——行銷名↔API id
  的對應要有依據（官方文件或 `claude-api` skill），不憑印象寫。

## 4. 產品層與 harness 層的邊界案例（判例，遇到新案例補在此）

- 「幫我改 qa-qc 的審查清單」→ **開發者身分**：改 `.github/skills/blueprint-review-gate/`
  或 `qa-qc.agent.md`，走分支＋PR，驗收照 §1 治理檔段。
- 「照治理流程實作這個需求」→ **執行者身分**：照 `.github/AGENTS.md` 路由（Orchestrator
  淨化 → SA/SD 藍圖 → 閘門 → 實作 → QA/QC）。對人類提問**先開
  `.github/skills/human-decision-protocol/SKILL.md` 讀完五規則再問**；執行者身分下
  該協議優先於 harness 層的提問批次紀律（`20` R3）——只有這個身分例外。
- 「這個 repo 的 skill 跟我的 skill 哪個優先」→ 不同層沒有優先序問題：作業方式看 harness
  層，產品內容看產品層。**實測判例（2026-07-07）**：commit 格式——全域 CLAUDE.md 的小寫
  Conventional Commits 與 repo 既有 git 歷史一致；`git-conventions` skill 的 `Feat: SUBJECT`
  格式只規範框架的 executor-agent。你以開發者身分 commit 照全域格式。若日後 repo 歷史
  改採 skill 格式（合流），更新本條與 CLAUDE.md 指令速查。

## 5. 教訓紀錄（格式照核心檔 `40` §4；同坑第二次出現升級為上面的正式條目）

（2026-07-07 立 delta——尚無新增）
