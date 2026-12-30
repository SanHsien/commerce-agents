# 維護決策

## 2026-09-05：Windows 的測試落差用「加一支 fork 自有的 requirements」與「deselect」處理，不改上游檔

> ⚠️ **本決策已被下方「2026-09-05：依賴與測試條件政策轉向」取代。** 保留原文於此作為歷史
> 記錄，不刪除；本 fork 現在的實際做法是把 `tzdata` 直接併入 `requirements-dev.txt`、把
> POSIX 權限斷言改成平台條件式測試，不再維護 `requirements-dev-windows.txt`、不再用
> `--deselect`。見下方新決策與 [`docs/DIVERGENCE.md`](DIVERGENCE.md)。

**背景**：在 Windows 11 上跑 `pytest -q`，1145 筆裡有 5 筆紅，全部落在上游測試檔：

- 4 筆（`tests/test_turn_loop.py` 三筆、`merchant-agent/runtime-messages-api/tests/test_scheduled_digest.py`
  一筆）是 `ValidationError: unknown IANA timezone: 'Europe/Lisbon'`。Windows 版 CPython
  不隨附系統 IANA 時區資料庫，`zoneinfo.ZoneInfo` 因此對每個具名時區都失敗；上游 CI 跑
  Ubuntu，系統有 `/usr/share/zoneinfo`，所以上游從來看不到這件事。
- 1 筆（`commerce-common/tests/test_memory_stores.py::test_the_file_store_is_owner_only_and_keeps_purge_generations_across_instances`）
  斷言 `stat.S_IMODE(...) == 0o600`，實得 `0o666`。Windows 沒有 POSIX 的 owner/group/other
  權限位，這是平台語意差異，不是程式錯誤。

**決定**：

1. 時區那 4 筆：新增 fork 自有的 `requirements-dev-windows.txt`（`-r requirements-dev.txt`
   ＋ `tzdata==2026.3`）。實測裝上後 4 筆全綠（1144 passed / 1 failed）。
2. 權限那 1 筆：由 `tools/dev_check.ps1` 用 `--deselect` 排除，並在 `AGENTS.md`、`README.md`
   寫明它是平台限制而非回歸，以上游 Ubuntu CI 的結果為準。

**理由**：兩個做法的共同點是**上游檔案零 diff**。改 `requirements-dev.txt` 加一行
`tzdata`、或在上游測試檔加 `@pytest.mark.skipif(sys.platform == "win32")`，都會在每次
上游同步時變成衝突點，而且是那種「衝突內容看起來無害、於是被隨手解掉」的高風險型。
`tzdata` 是測試環境依賴（由標準函式庫載入，repo 裡沒有任何套件 import 它），本來就不該
進 `requirements.txt`。deselect 寫在 fork 自有的 gate 腳本裡，上游怎麼改那支測試都不影響。

**代價與防呆**：多一支 pin 檔就多一個會靜默老化的宣告，所以
`tools/check_dependency_freshness.py` 的 `REQUIREMENT_FILES` 同步收錄它，
`tests/test_fork_dependency_freshness.py::test_every_fork_owned_requirements_file_is_checked`
把「檔案存在 × 有被檢查 × `tzdata` 確實來自這支檔」釘成契約——把該檔從
`REQUIREMENT_FILES` 拿掉，這筆測試就紅。

## 2026-09-05：建立 Windows-first 維護型 fork

**決定**：fork `anthropics/commerce-agents`，保留 Apache License 2.0 與完整 Git 歷史，預設分支
維持 `main` 以降低與上游同步摩擦。本線聚焦繁中公開入口、Windows 開發 gate，以及逐筆審查的上游
追蹤。

**理由**：上游是一份設計完整的商務 agent 參考實作（購物／商家兩個角色、三條跑法、四個垂直
範例、一個 Claude Code plugin），符合維護者用 Claude Code 落地商務 agent 架構的需求。缺的是
Windows 11 上可重現的開發／驗收骨架，以及繁中入口。授權是 Apache License 2.0，fork 修改同樣
走 Apache 2.0（見 `NOTICE.md`）。

**限制**：

- 不把 fork 包裝成原創專案，不移除 Anthropic 的著作權與 Apache 2.0 標示。
- `commerce-common/`、`shopping-agent/`、`merchant-agent/`、`examples/`、`plugins/`、
  `.claude-plugin/`、`docs/{safety,backends,deployment}.md`、`scripts/` 保持產品內容，不用
  維護索引覆寫。
- 上游更新必須逐筆審查（commit／PR／issue 三軸都要看，見下方「上游同步基準」一節）。
- 不回貢，除非維護者在當次對話明確同意；上游本身聲明「這是參考實作，不維護、不接受貢獻」，
  門檻因此更高。

## 2026-09-05：維護線直接推 main，不開分支不開 PR

**決定**：fork 維護不開功能分支。改完在本機跑 `tools/dev_check.ps1`，通過後直接推
`origin/main`。遠端只留 `main`；`upstream/main` 只追蹤、不推送。

**理由**：這是單人維護 fork，分支與 PR 沒有第二審查者，只增加同步成本。

**限制**：Dependabot 仍可能對 `github-actions` 生態開 PR，讀 diff 後再合併，不自動合併；不推
`upstream`，不 force-push `main`，不刪 `upstream` remote。

## 2026-09-05：`CLAUDE.md` 只在最上方加一段薄補丁，不整檔重寫

**決定**：`CLAUDE.md` 只在檔案最上方插入一個 5～10 行的 fork 邊界區塊（指向 `AGENTS.md`
為單一真相源、聲明不對上游開 PR、聲明繁中回覆），原本上游的內容原封不動保留在補丁下方。

**理由**：`CLAUDE.md` 是上游持有的產品文件，內容是給任何 clone 這個 repo 的 agent 看的設計
規則（layout、design rules、conventions、verify 指令），這些規則本身跟「這是不是 fork」無關，
上游改版時會直接覆蓋——如果本 fork 把整份 `CLAUDE.md` 改寫成維護索引，等於每次上游更新
`CLAUDE.md` 都要手動重新合併兩份完全不同結構的文件，衝突成本高。改成單一真相源
（`AGENTS.md`，本 fork 自己的檔案，上游不會動）＋`CLAUDE.md` 只加薄補丁，上游更新
`CLAUDE.md` 時可以幾乎無腦地在補丁下方重新貼上新內容，衝突面只剩一個固定的插入點。

## 2026-09-05：`pip` 與 `npm` 也開放 Dependabot，用分組與 pin-bounds 檢查取代「關掉」

**決定**：三個生態系全部正常開 PR（上限 5）。`pip` 與 `npm` 從 `open-pull-requests-limit: 0`
改為 `5`，並加上三道防護：

1. **`groups`**：一次跑一個 PR，不是一個 pin 一個 PR。42 個 exact pin 若不分組會產生最多
   42 個 PR，每個看起來都合理、合起來沒人審得動。`pip` 分成 `python-dev-tools`
   （pytest／ruff／tzdata）與 `python-runtime`（其餘）兩組，因為升 lint 工具與升 runtime
   套件是兩種不同的審查：一個賭閘門，一個賭產品。`npm` 依 `dependency-type` 分 dev／production。
2. **`ignore` 七個 in-repo 套件**：它們從本地路徑 `-e ./...` 安裝、彼此 exact pin，
   `scripts/check.py` 已經在管，而且 `ci.yml` 的 `no-pypi-fallback` job 專門斷言這七個名字
   **沒有註冊在公開索引上**——所以任何針對這七個名字的升級提案只可能來自搶註者，一律不接。
3. **`tools/check_pin_bounds.py`**：比對兩份 requirements 的 exact pin 與所有
   `pyproject.toml` 宣告的範圍，pin 掉出範圍就紅。跑在 `.github/workflows/pin-bounds.yml`
   的**每一個 PR**上，以及本機 `tools/dev_check.ps1`。

Dependabot 的 PR 一律人工讀 diff 後合併，不開 auto-merge。

**訂正一筆先前的錯誤判斷**：本檔原先寫「Dependabot 例行 PR 會把某個 sibling pin 動出鎖定
範圍，製造 CI 必炸的假 PR」——**這是錯的**。實際查證：`scripts/check.py` 從頭到尾沒有讀
`requirements.txt`（`grep -n requirements scripts/check.py` 零命中），`check_package_versions`
只讀七個 `pyproject.toml`；而那七個套件在 requirements 裡是 `-e ./path` 形式，Dependabot
不會、也無法對它們提出版本升級。當時的「必炸」是憑檔案結構推測、沒有實際讀那支檢查程式就
下的結論。真正存在的風險只有三個（PR 數量、pin 掉出 pyproject 宣告範圍、搶註者對七個名字
提案），上面三道防護各對應一個。

**保留的舊決定與理由**（作為歷史）：原本 `pip`／`npm` 設 `0`，理由是「鎖檔鎖的是上游實測過的
組合，版本要不要動是上游的決定」。政策轉向後這個理由不成立——本 fork 現在自己決定版本，
測試紅就修，差異登記在 [`DIVERGENCE.md`](DIVERGENCE.md)。

**限制**：

- `tools/check_pin_bounds.py` 只比對**宣告與 pin 的一致性**，不保證新版本行為相容——那是
  `pytest`、`scripts/check.py` 與 `ci.yml` 的 `web` build 的工作。三者都綠才算可合併。
- 它的版本比較只涵蓋這個 repo 實際用到的運算子（`>=`／`>`／`<=`／`<`／`==`／`!=`／`~=`）
  的數值 release 段，不是完整的 PEP 440 實作（那要 `packaging` 依賴，本工具堅持只用標準
  函式庫）。**看不懂的宣告回報 `unparsable` 而不是放行**——靜默略過看不懂的東西，等於在最
  可能出事的那一類上報綠。
- Dependabot 的安全性更新與 `open-pull-requests-limit` 無關，本來就會開 PR；照樣要讀 diff。
- pin 掉出宣告範圍時，正確做法是**同一個變更裡把 pyproject 的範圍一起提高**，並在
  [`DIVERGENCE.md`](DIVERGENCE.md) 補一列（那會多動一個上游檔案），不是把檢查關掉。

## 2026-09-05：依賴新鮮度檢查涵蓋 `requirements-dev.txt` 與 GitHub Actions，`examples/package-lock.json` 排除在外

**決定**：`tools/check_dependency_freshness.py` 查兩個來源——`requirements-dev.txt` 裡
`pytest`／`ruff` 的下限對 PyPI，以及 `.github/workflows/*.yml` 裡每一個
`uses: owner/repo@<sha> # vX.Y.Z` 對 GitHub Releases API。`requirements.txt`（上游的七個套件
互相釘死的 exact pin）與 `examples/package-lock.json`（npm workspace lockfile）都不查。

**理由**：這支腳本回答的問題是「這條維護線自己宣告的下限，落後最新版本多少？」——`>=` 下限
才有「落後多少」這個概念；`requirements.txt` 裡每一條都是 `==` 精確釘選，是上游測試過的組合，
不是本 fork 宣告的相容性承諾，拿它跟 PyPI 最新版比較沒有意義，只會製造噪音。
`examples/package-lock.json` 同理是上游的 npm 鎖定檔，而且是完全不同的生態系（Node，不是
Python）；讓一支只吃 `requirements-dev.txt` 與 workflow YAML 的 stdlib 腳本去解析
`package-lock.json` 是拿一個問題硬套另一個工具，而不是延伸腳本的自然範圍。npm 那一側的漂移
交給 `.github/dependabot.yml` 的 `npm` 生態系與 GitHub 安全性更新獨立處理（見上一項決策）。

**限制**：不查 Action 執行時安裝的間接依賴（例如 `actions/setup-node` 內部拉的 Node 版本）；
只查工作流程檔裡明文釘選的 Action 本身。

## 2026-09-05：上游關閉 Issues；`tools/check_upstream_updates.py` 用第三種狀態區分「關閉」與「查不到」

**決定**：`collect_new_tickets` 在 `gh` 回報「repository has disabled issues」（或
disabled pull requests）時回傳一個獨立的 `DISABLED` 標記，不是既有的 `None`。報告上仍然顯示
「未檢查」，但 `main()` 不會把 `DISABLED` 當成檢查失敗——只有真正的 `None`（缺 token、網路
問題、baseline 的 repo URL 解析不出來）才會讓 `upstream-check.yml` 回報失敗並要求人工介入。

**理由**：`anthropics/commerce-agents` 這個上游本身關閉了 GitHub Issues
（`gh issue list --repo anthropics/commerce-agents` 回報
`the 'anthropics/commerce-agents' repository has disabled issues`）。這是上游倉庫一個**永久、
結構性**的事實，不是一次性的檢查故障。範本原本的設計（`gh` 失敗一律回傳 `None`，`main()` 對
任何 `None` 都 fail closed）在這個上游上會讓每週排程的 `upstream-check.yml` **永遠**回報失敗，
訓練維護者把紅燈當雜訊直接忽略——這正是 fail-closed 設計想避免的結果。加一個第三態讓「這個
上游本來就沒有這個功能」與「這次檢查不了，可能是真的問題」分開處理，紅燈才會保留它原本的
訊號價值。

**限制**：這個判斷是字串比對 `gh` 的錯誤訊息（`"disabled issues"` / `"disabled pull requests"`），
如果 `gh` 未來改變錯誤訊息文字，這裡會退化回「查不到」而 fail closed——退化方向是安全的（多報
一次錯誤，不是漏報一次真正的停用）。

## 2026-09-05：`.github/dependency-deferrals.json` 覆蓋四筆「本 fork 不能直接改」的落後宣告

**決定**：初次跑 `tools/check_dependency_freshness.py` 就對四個項目加上 deferral，而不是修檔
案讓它們變綠：

- `ruff`（`requirements-dev.txt` 釘的是 `0.16.3`，PyPI 當時最新是 `0.16.6`）；
- `actions/checkout`、`actions/setup-python`、`actions/setup-node`（都只出現在上游自有的
  `.github/workflows/ci.yml`，分別釘浮動的 `@v4`／`@v5`／`@v4`，GitHub Releases 當時最新是
  `7.0.1`／`7.0.0`／`7.0.0`）。

**理由**：`requirements*.txt` 與 `.github/workflows/ci.yml` 兩者都在本次任務規格的「不要動」
清單裡，本 fork 不能為了讓檢查變綠去動這兩個檔案；但它們宣告的版本確實落後，直接放著不管會讓
`dependency-freshness.yml` 從第一次跑就紅、而且永遠紅，因為沒有人會去動一個「不該動」的檔案。
Deferral 而不是 hold：因為這不是「我們review過決定就是要這個版本」的政策宣告，而是「這是上游的
檔案，版本落後是上游的決定，不是本線要做的決定」——`deferredLatest` 設成觀測到的當下最新版，
上游哪天自己升版超過這個數字，deferral 就自動失效，檢查會再次要求覆核，不會變成永久靜音。
本線自己新增的三支 workflow（`codeql.yml`／`dependency-freshness.yml`／`upstream-check.yml`）
已經釘選各自 Action 的最新 SHA，不受影響。

**限制**：`ruff` 的 deferral 只延後「要不要跟上 PyPI 最新版」的問題，不代表本機開發環境
（`.venv`）裝的就是舊版——`pip install -r requirements-dev.txt` 裝的是 `requirements-dev.txt`
釘的版本，deferral 只影響這支檢查腳本的報告，不影響實際安裝。

## 2026-09-05：上游同步基準（`tools/upstream_baseline.json`）

**基準**：建立時 `upstream/main` 與 `origin/main` 同一個 commit
`fd4d59224ab96b43c6dc6888207c67b3bd5a24cf`（"building commerce agents using claude"，
2026-08-31）；`reviewed_date` 記為 `2026-09-05`（本次 fork 落地日）。`gh api
repos/anthropics/commerce-agents/branches` 確認上游只有 `main` 一個分支。上游當時有四個
open 的 pull request（`#1`–`#4`），依循範本的慣例（見「建立 Windows-first 維護型 fork」一項
決策的精神），基準只記錄「以此為起點」，不追溯要求逐一 triage 建立前就存在的既有 PR，只有
之後新開的才算「未審查」；因此 `reviewed_pr_through` 設為 `4`。上游沒有 Issues 可查，
`reviewed_issue_through` 設為 `0` 且不具意義（見上一項決策）。

**下一次同步時要做的事**：`git fetch upstream`，跑 `tools/check_upstream_updates.py --strict`
或讀 `upstream-check.yml` 開的 issue，對每一筆新 commit／PR 決定引用或不引用並記錄在本檔，
驗證通過後才推進 `reviewed_through` / `reviewed_pr_through`。

## 2026-09-05：依賴與測試條件政策轉向——不再為了與上游零 diff 而保留落後版本或繞道

**決定**：維護者推翻了本檔最上面那則「Windows 的測試落差用『加一支 fork 自有的
requirements』與『deselect』處理，不改上游檔」的決策。新政策四點：

1. 依賴直接跟上游最新版走，不因為「宣告檔是上游持有的」就保留落後版本或另開繞道檔。
2. 測試因此變紅就改測試條件，不用 deselect／skip 繞過。
3. 每一處與上游的差異都在 repo 裡登記清楚，登記到「日後跟進上游時不必重新評估判斷」的
   程度——見新建的 [`docs/DIVERGENCE.md`](DIVERGENCE.md)。
4. 接受這個 fork 終究會與上游分岔，這是預期結果不是風險。

**落地內容**：

- `requirements-dev.txt`（上游持有，現在直接改）：`ruff` 從 `0.16.3` 跟到 PyPI 當時最新的
  `0.16.6`（已實測 `ruff check .` 與 `ruff format --check .` 在全部 219 個檔案上零差異）；
  新增一行帶 `sys_platform == "win32"` 環境標記的 `tzdata==2026.3`，取代原本獨立的
  `requirements-dev-windows.txt`（已刪除，連同 `tools/check_dependency_freshness.py` 的
  `REQUIREMENT_FILES`、`tests/test_fork_dependency_freshness.py`、
  `.github/workflows/dependency-freshness.yml` 的 `paths:` 都一併改回只認
  `requirements-dev.txt`）。
- `.github/workflows/ci.yml`（上游持有，現在直接改）：三個 Action（`actions/checkout`
  ×3、`actions/setup-python` ×2、`actions/setup-node` ×1）從浮動 tag 改成釘 commit SHA +
  `# vX.Y.Z` 註解，對齊本 fork 自有 workflow 的釘選風格。
- `commerce-common/tests/test_memory_stores.py`（上游持有，現在直接改）：
  `test_the_file_store_is_owner_only_and_keeps_purge_generations_across_instances` 那筆
  `0o600` 斷言包進 `if os.name != "nt":`，Windows 上跳過這一行、其餘斷言（purge
  generations 跨實例存續）照常驗證；`tools/dev_check.ps1` 的 `pytest -q` 移除
  `--deselect`。
- `.github/dependency-deferrals.json` 的四筆 deferral（ruff、三個 Action）清空：那些
  deferral 記錄的理由是「等上游先升」，新政策下這個理由不再成立——本線直接自己升版，不再
  等上游。
- 新增 [`docs/DIVERGENCE.md`](DIVERGENCE.md)：逐檔登記本 fork 對上游持有檔案的修改，並由
  新增的 [`tools/check_divergence.py`](../tools/check_divergence.py) 機器比對「上游基準
  commit 到現在，上游持有檔案實際被改過的清單」與這張表登記的清單，兩邊對不上就非 0 退出；
  接進 `tools/dev_check.ps1` 與 `.github/workflows/upstream-check.yml`（該 job 的 checkout
  已經是 `fetch-depth: 0`，不用額外調整）。

**理由**：舊政策把「上游檔案零 diff」當成目標本身，代價是依賴版本落後、Windows 測試用
deselect 繞過而不是修好、每次同步都要重新判斷哪些繞道還有效。維護者判斷這個代價已經大於
「零 diff 帶來的同步簡單」——本 fork 是單人維護、不回貢的 Windows-first 分支，跟上游分岔
本來就是長期會發生的事，與其假裝零 diff、不如把每一處分岔寫清楚，讓分岔本身可審查、可機器
驗證。

**代價與防呆**：分岔清單會隨時間變長，只靠人工記憶容易漏登記或忘記刪除已經作廢的列；
`tools/check_divergence.py` 把這個防呆變成機器檢查，而不是仰賴下一個維護者的記性。

## 2026-09-11：逐筆審查上游 PR #5–#31，`reviewed_pr_through` 推進到 31

**背景**：`upstream-check.yml` 在 2026-09-07 紅燈，因為上游 `anthropics/commerce-agents` 在基準
（#4）之後新開了 27 筆 PR（`gh pr list --repo anthropics/commerce-agents --state all` 確認全數
仍是 `OPEN`，非 draft 者皆未被上游合併——這個上游本身聲明不維護、不接受貢獻，PR 停在 open 是
預期狀態，不是本 fork 需要等待的訊號）。以下逐筆記錄實際讀過 diff（`gh pr diff <n> --repo
anthropics/commerce-agents`）後的判斷；**本輪判決全部只是紀錄，沒有搬移任何程式碼到本 fork**，
真正移植需要各自的 bounded change、回歸測試與 `docs/DIVERGENCE.md` 登記。

**判決一覽**（判決詞：採納候選／延後／拒絕／觀察）：

| PR | 標題 | 實際狀態 / head | 判決 | 理由（附證據） |
|---|---|---|---|---|
| #5 | scaffold-commerce-agent.md 文法：「write the backend as X is written」→「the way X is written」 | open, `b808b55` | 已採納（本輪） | 原句 `write the backend as MockRetail... is written` 語意不通順（`as X is written` 不成立的比較結構）；新句可讀。本 fork 該行現狀與上游基準相同（`sed -n '179p'` 確認），未分岔。 |
| #6 | docs/backends.md 文法：刪掉贅字 `stays` | open, `f1043f4` | 拒絕（審查誤判） | 原句「prices stays this way」主謂不一致且贅字；新句「prices this way」正確。本 fork 該行未分岔（現狀與上游基準相同）。 |
| #7 | Add WebMCP support | closed 未合併（2026-10-15）, `c877d2a`（原 `5649221`；2026-10-25 重讀，見該日段落） | 觀察（2026-09-29 安全審查已定案：**暫不採納**；2026-10-25 起改為**拒絕、永不移植**（新 head 夾帶惡意 payload），見該日段落；`monitored` 已釘此 head） | 跨 4 個垂直（retail/travel/telecom/entertainment）× storefront/merchant 共 26 個檔案（2026-10-25 新 head 起為 34 個，多出的 8 個 `postcss.config.mjs` 含惡意 payload，見該日段落）、新增 `web-shared` 的 `useWebMcpTools`/`createStorefrontWebMcpTools`/`createMerchantWebMcpTools`，是全新能力（瀏覽器端暴露唯讀 MCP 工具），不是缺陷修正。雖然標了 `"risk":"read-only"`／`"untrustedContent":true` 顯示作者有意識到信任邊界，但範圍與安全影響（瀏覽器暴露的工具端點如何綁定 session、是否可被同頁面其他腳本呼叫）需要獨立、有邊界的審查，不適合塞進本輪 PR 分類判決。 |
| #8 | shopping executor：cart quantity 驗成 argument error 而非 outage | open, `0a11006` | **已採納（`4dc206d`）** | 已重現缺陷：`shopping-agent/core/shopping_agent/executor.py:165,175` 現狀是 `int(tool_input.get("quantity") or 1)`，`quantity="abc"` 觸發原生 `ValueError`（不是 `commerce_common.execution.InvalidArguments`），落進 `BaseToolExecutor.execute` 的 `except Exception` 泛用分支（`commerce-common/commerce_common/execution.py:219-223`），回報成「unavailable」而非具名的 argument 錯誤。PR 改用既有的 `parse_argument()`（同檔案已用於 `SearchFilters`，`executor.py:135`），做法與現有慣例一致。 |
| #9 | shopping cards：model-authored `reason` 文字進 host 前先過 fence sanitizer | open, `61bad1c` | **已採納（`489286d`）** | 已重現缺陷：`shopping-agent/core/shopping_agent/enrichment.py:92,213` 現狀直接把 `pick.reason`／`pick["reason"]`（模型產生的文字）塞進 UI payload，未過 `STOREFRONT_FENCE.sanitize_text`。`commerce-common/commerce_common/fencing.py` 已有 `Fence.sanitize_text`，本專案設計規則（`AGENTS.md`「第三方內容一律圈在 fence 裡」）與既有的 ReDoS 修補案例（`docs/DIVERGENCE.md` 的 `orders.tsx` 一列）都是同一類「model/third-party 文字進 host 渲染層前要清洗」的原則，這裡是一個遺漏點：模型可在 `reason` 裡塞入 fence 標記或不可見字元。 |
| #10 | merchant guardrails：價格超過兩位小數視為違規 | open, `f184ed9` | **已採納（`4dc206d`）** | 已重現缺陷：`merchant-agent/core/merchant_agent/changes.py` 的 `check_guardrails`（約 70 行起）目前沒有小數位檢查，`79.795` 這類價格可以通過寫入閘門。與既有的 `check_pin_bounds.py`／guardrails 精神一致（寫入操作要在程式碼裡有上限與檢查）。 |
| #11 | config：`thinking_effort=None` 時省略 `thinking` 欄位而非送 `{"type":"disabled"}` | open, `0d599b2` | **已採納（`f814ef9`）** | 已重現：`commerce-common/commerce_common/config.py:89-91` 現狀在 `thinking_effort is None` 時回傳 `{"thinking": {"type": "disabled"}}`。PR 的理由（「一律思考」的模型會對顯式 `disabled` 回 400）是可信的一類已知 Anthropic API 相容性問題，但本次審查無法直接連線 Anthropic API 文件逐一核對哪些現行模型型號會拒絕 `disabled`；這是行為變更（省略欄位＝聽模型預設，不是「明確關閉」），建議採納前用實際模型呼叫核對一次，而不是照單全收。 |
| #12 | demo host：缺憑證只印一行警告而非整條 traceback | open, `f269261` | **已採納（`f814ef9`）** | `examples/demo_common/host.py` 目前每次缺憑證的請求都 `logger.exception`（含完整 traceback）；PR 抽出 `credential_problem()` 判斷式並改用 `logger.warning`。純日誌品質改善，風險低。 |
| #13 | retail merchant mock：4 項修正（未知 metric/segment 誠實回覆、restock 數量必須>0、跨商家 session 隔離） | open, `ac105c1` | **已隨 #25 採納（`489286d`）** | diff 逐行比對（`diff pr13.diff pr25.diff`）確認 #25 是 #13 的嚴格超集：#13 的每一處改動 #25 都有，#25 多了促銷價格地板 guardrail。2026-09-11 移植時只套用 #25 的 diff，未另外處理 #13——`examples/retail/api/mock_merchant.py` 現狀已含 #13 全部 4 項修正。 |
| #14 | retail cart：以契約的 `Unavailable` 拒絕，數量<1 移除該行 | open, `4c85880` | **已採納（`4dc206d`）** | 已重現兩個缺陷：① `examples/retail/api/mock_retail.py:301-304` 對「product 不存在」與「family 有 options」丟原生 `KeyError`，繞過 `shopping-agent/core/shopping_agent/executor.py` 的 `domain_error()`（只認 `Unavailable`/`NotOffered`，`executor.py:106-113`），錯誤訊息因此變成泛用的「unavailable」而非具名的變體建議清單。② `examples/demo_common/storefront_fixtures.py:447-451` 的 `set_quantity` 在 `quantity=0` 時只會把該行的 quantity 欄位設成 0，不會移除，購物車因此可能殘留數量為零的品項。 |
| #15 | merchant fixtures：`stage_campaign` 對不存在的 `campaign_id` 該拒絕 | open, `38c576b` | **已採納（`4dc206d`）** | 已重現：`examples/demo_common/merchant_fixtures.py` 現狀對一個不存在的 `campaign_id` 會落進 `existing is None` 分支、被當成「新增」處理，而不是回報「沒有這個 campaign 可改」。PR 改成優先檢查並拋 `ChangeNotApplicable`（既有例外類別，`merchant-agent/core/merchant_agent/changes.py:26`）。 |
| #16 | travel mock：售完或不存在的 stay 不可加入購物車 | open, `f91d857` | **已採納（`4dc206d`）** | 已重現缺陷：`examples/travel/api/mock_travel.py:319` 現狀 `product = self.products[product_id]`（原生 dict 索引），未知 id 丟 `KeyError`，且**完全沒有 `in_stock` 檢查**——售完的 stay 目前可以被加進購物車，這是業務規則層級的正確性缺口，不只是錯誤訊息品質問題。 |
| #17 | ticketing：`SoldOutError` 應是契約的 `Unavailable` | open, `035ca1b` | **已採納（`4dc206d`）** | 已重現：`examples/entertainment/api/ticketing.py:29` 現狀 `class SoldOutError(TicketingError)`，只繼承 `ValueError`，不是 `shopping_agent.backend.Unavailable`；售完因此被 executor 的 `domain_error()` 判斷為「不是 Unavailable」而走泛用 outage 分支，而非具名的售罄訊息。 |
| #18 | `MerchantBackend` 文件字串：明講「changes 只作用在 session 的 merchant」 | open, `6639dfc` | **已採納（`489286d`）** | 純 docstring 補充（`merchant-agent/core/merchant_agent/backend.py:39-45` 現狀沒有這句），是 #13/#25 所修正之跨商家隔離缺陷的抽象基底類別契約說明；若採納 #25，#18 應一併採納以讓文件與實作一致。 |
| #19 | 提案：backend 一致性測試套件 | open (draft), `e49a738` | 觀察 | 純文件提案（新增 `docs/proposals/backend-conformance-suite.md`），作者自陳「code follows once the shape is agreed」，尚無程式碼可審。 |
| #20 | 提案：checkout 二次驗證與 handoff 拒絕 | open (draft), `8b7f9b9`（2026-09-29 更新：上游把 head 從 `b3cfe06` 推進到此，本 repo 當時沒察覺——這就是 `monitored` 軸存在的理由） | 觀察（2026-09-29 重讀：**第 2 項已採納**、第 1／3 項不跟，見本檔 2026-09-29 段落） | 純文件提案。其中一句技術主張（「`Unavailable` 不是 `run_presentation` 會 relay 的 `ValueError`，所以會回報成 outage」）經查證**與本 repo 現狀不符**：`commerce-common/commerce_common/presentation.py:120-144` 的 `run_presentation` 確實只窄窄地接 `PresentationRefused`/`ValueError`，但呼叫鏈外層的 `BaseToolExecutor.execute`（`commerce-common/commerce_common/execution.py:214-223`）有更寬的 `except Exception` 分支且會先呼叫 `domain_error()`——`shopping-agent/core/shopping_agent/executor.py:106-113` 的 `domain_error()` 已經會正確辨識 `Unavailable` 並回覆具名訊息。也就是說，若 `checkout_handoff` 真的丟出 `Unavailable`，今天的行為就已經是「具名拒絕」而不是「outage」。這不影響提案其餘部分（re-validate at checkout、price staleness）的價值，但引用的既有缺陷描述不準確，列為觀察並註記此點，供日後評估提案時用。 |
| #21 | 提案：ledger claim 與跨程序/當機的 idempotent apply | open (draft), `7adc54c`（2026-09-29 更正：原記 `7adc548` 是抄寫錯誤，上游沒有這個 commit，這個 pin 從來對不上任何東西） | 觀察 | 純文件提案，無程式碼。 |
| #22 | 提案：shopper 端訂單動作（取消/退貨/回報問題） | open (draft), `ddf43ac` | 觀察 | 純文件提案，無程式碼。 |
| #23 | 提案：staged change 衝突標記與 apply 時的過時檢查 | open (draft), `2860826` | 觀察 | 純文件提案，無程式碼。 |
| #24 | 提案：undo 與排程 apply | open (draft), `14b569a` | 觀察 | 純文件提案，無程式碼。 |
| #25 | retail merchant mock：促銷價格不可低於地板（另含 #13 全部 4 項修正） | open, `6c2c237` | **已採納（`489286d`）** | 見上方 #13 一列的重複關係。額外新增：`stage_promotion` 對「折扣在 `max_promotion_discount_pct` 上限之內、但促銷後價格仍低於 `unit_cost*1.15` 地板」的案例目前**沒有檢查**（本 fork 現狀 `examples/retail/api/mock_merchant.py` 的 `stage_promotion` 只用折扣上限把關，未讀地板），會讓促銷把商品打到低於地板卻不觸發任何 guardrail；PR 補上 `GuardrailViolation`。跨商家隔離部分理由同 #13。 |
| #26 | scaffold-commerce-agent.md 文法：「Step 2, only the role's...」補上動詞 `read` | open, `59d49e5` | 已採納（本輪） | 已重現：原句「on the prototype lane (Step 2), only the role's `backend.py`...」缺主要動詞，`read these` 只管到前半句。新句補上 `read only the role's...`，並把其中一個 `and` 換成 `plus` 消歧巢狀列舉。本 fork 該行未分岔。 |
| #27 | scaffold-commerce-agent.md 文法：「Both means」→「Both mean」 | open, `f8c5ea4` | 拒絕（審查誤判） | 與 #26/#28 同一份檔案的不同行、非重複送件（各自改不同段落，`diff` 逐一核對過起始行號不同）。這一筆本身文法判斷有爭議：`Both` 在此處指稱「選 both 這個選項」時，英語慣用法對其單複數呼應本就分歧（`Both is/means` vs `Both are/mean` 兩種用法皆有母語者使用），不像 #5/#6/#26/#28 那樣是明確語病。建議採納前讓人工再讀一次判斷語感，不必照單全收。 |
| #28 | scaffold-commerce-agent.md 文法：補上缺漏的關係代名詞 `that` | open, `4598279` | 已採納（本輪） | 已重現：原句「the path of the clone the hosted path's `managed-agents/` directory ... are read from」缺 `that` 引導的關係子句連接詞，讀起來像兩個獨立子句黏在一起。新句補上 `that` 後可讀。 |
| #29 | demo hosts：`build_storefront_host`／`build_merchant_router` 可注入自己的 `SessionStore` | open, `393a7ec` | **已採納（`f814ef9`）** | 現狀 `examples/demo_common/storefront.py`／`merchant.py` 的 `sessions` 一律寫死 `SessionStore(...)`（記憶體型），部署到正式環境無法接自己的資料庫、行程重啟就掉光 session。PR 加一個可選參數、預設值不變，向後相容，是產品化（而非 bug）缺口。 |
| #30 | Bump `sharp` 0.35.3 → 0.35.4（`/examples`） | open, `e888259` | **已採納（`c85b697`）** | **GHSA-rgj7-g3m4-5g8c**（HIGH，2026-09-08 發布，`sharp: Vulnerabilities in libheif`）影響版本範圍 `< 0.35.4`，修補版本正是 `0.35.4`。已核對本 fork 現狀鎖定的正是 `sharp@0.35.3`（`examples/package-lock.json:1632` `"version": "0.35.3"`），落在受影響範圍內。查證指令：`gh api graphql -f query='{securityVulnerabilities(package:"sharp",first:20,ecosystem:NPM){nodes{advisory{ghsaId summary severity publishedAt} vulnerableVersionRange firstPatchedVersion{identifier}}}}'`。 |
| #31 | Bump `next` 16.3.0 → 16.3.4（`/examples`） | open, `2751cfa` | **已採納（`c85b697`）** | 本 fork 現狀鎖定 `next@16.3.0`（`examples/package-lock.json:1476` `"version": "16.3.0"`；八個 `package.json` 皆宣告 `^16.3.0`），落在兩個 CRITICAL 漏洞的受影響範圍：**GHSA-2xp9-vwfh-vxw4**（Unauthenticated RCE in Image Optimization API using AVIF files，範圍 `>=16.0.0,<16.3.3`，修補版 `16.3.3`）與 **GHSA-p293-qw3h-jr36**（Unauthenticated RCE on **Windows-hosted servers**，範圍同上，修補版同上）——後者對這條 Windows-first 維護線尤其相關。PR 升到 `16.3.4`，高於兩者的修補版本，兩個 CVE 都會被涵蓋。查證指令同上，`package: "next"`。 |

**重複／互相取代的 PR 關係**：

- **#13 與 #25**：#25 是 #13 的嚴格超集（`diff` 逐行核對，見上表）。若日後採納，只處理 #25；#13 標記延後。
- **#5／#26／#27／#28**：標題完全相同（都寫「docs: fix grammar issue in
  plugins/commerce-builder/commands/scaffold-commerce-agent.md」），**但不是同一筆修正的重送**——
  四筆改的是檔案裡四個不同段落（第 17、41、122、177 行附近），彼此互不重疊，應各自獨立判斷；
  唯一需要留意的是 #27 的文法判斷本身有爭議（見上表）。
- **#6** 是同一位／同類貢獻者對另一份檔案（`docs/backends.md`）的同型態文法修正，與上述四筆不衝突。

**Adopt 候選優先序**（給主 session 決定是否要各自開 bounded change）：

1. **#31**（next 16.3.0→16.3.4，CRITICAL RCE ×2，含 Windows-hosted 那個）
2. **#30**（sharp 0.35.3→0.35.4，HIGH，libheif）
3. **#25**（含 #13 全部修正＋促銷地板 guardrail；跨商家隔離是資料完整性/授權缺口）
4. **#9**（model-authored 文字進 UI 前缺 sanitize，安全相關但影響面小於上面三筆）
5. **#16**（售完商品可被加入購物車，業務規則缺口）
6. **#14**（cart 契約錯誤類型＋殘留零數量行）
7. **#8**、**#17**、**#10**、**#15**、**#18**、**#29**、**#11**（依序：executor 錯誤分類、售罄錯誤分類、guardrail 補洞、fixture 正確性、docstring 補充、production-readiness、API 相容性但需先核對文件）
8. **#12**、**#5**、**#6**、**#26**、**#27**、**#28**（品質/文件類，低優先）
9. **#7**、**#19**–**#24**：不進這份 adopt 優先序——#7 需要獨立的安全與範圍審查；#19–#24 是無程式碼的設計提案。

**再審觸發條件**：本輪只推進 `reviewed_pr_through`，不移植程式碼。下一次同步時（`git fetch upstream`
或 `upstream-check.yml` 排程觸發）：新開的 PR 編號高於 31 才算未審查；已審過的 #5–#31 若在上游
被關閉、合併或改動 head SHA，視為新事件需要重新讀 diff（尤其 #19–#24 draft 提案若轉成非 draft
並補上程式碼，等於是新內容，要重新審查而不是延用本次的「觀察」判決）。


## 2026-09-11（續）：上游 #32 審查；#30／#31 已由本 fork 的 Dependabot 安全更新採納

**#30／#31 已採納**：同日替本 fork 開啟 Dependabot alerts 與自動安全更新後（GitHub 對 fork 預設關閉），
Dependabot 立即對同樣三筆漏洞開了本 fork 自己的 PR：`SanHsien/commerce-agents#1`（sharp）與
`#2`（next）。讀 diff 後確認 `#2` 的 lockfile 同時把 `next` 解析到 `16.3.4`、`sharp` 解析到 `0.35.4`
（含 `@img/sharp-win32-x64`），是 `#1` 的超集，且兩個 PR 的 8 項必要檢查全過。合併 `#2`
（`c85b697`）、以「由 #2 涵蓋」關閉 `#1`、刪除兩端分支。GitHub 隨即將
GHSA-2xp9-vwfh-vxw4、GHSA-p293-qw3h-jr36（next，CRITICAL）與 GHSA-rgj7-g3m4-5g8c（sharp，HIGH）
標為 fixed，open alerts 歸零。上表 #30／#31 的「採納候選」因此已完成；沒有從上游分支取碼。
這次合併改了 9 個**上游持有**的檔案（8 個 web app 的 `package.json` 與 `examples/package-lock.json`），依本 fork 的維護契約**必須**登記 `docs/DIVERGENCE.md`，已補 9 列並附跟進上游的判準。（初稿曾寫「不另登記」，是錯的，被 `tools/check_divergence.py` 當場擋下——這正是那道機器檢查存在的理由。）

**#32 審查**：

| PR | 標題 | 實際狀態 / head | 判決 | 理由（附證據） |
|---|---|---|---|---|
| #32 | Add Trustabl Agent Scanner to CI | open, non-draft，作者 `trustabl-kathrina`，2026-09-11 開，`f662f8c` | **拒絕** | 只新增 `.github/workflows/trustabl.yml`（+33）。本文開頭即是廠商推銷語（"We came across your repo…"），附帶的 HIGH「發現」是對 `plugins/commerce-builder/skills/*/SKILL.md` 用字的關鍵字啟發式（例如敘述提到 PII 就判 HIGH），不是程式缺陷。該 workflow 在每個 push 與 PR 上執行未經審查的第三方 Action `trustabl/trustabl-action@973f666`，並授予 `security-events: write` 與 `pull-requests: write`，等於把寫入權交給一個本 fork 從未審過的供應商；同時設 `continue-on-error: true`，**永遠不會讓 CI 變紅**——不會失敗的檢查不是閘門，只增加供應鏈攻擊面。本 fork 已在 `.github/workflows/codeql.yml` 對 `python` 與 `javascript-typescript` 跑 `security-extended`。 |

**#32 的再審觸發條件**：維護者決定要引入 agent skill 掃描器時，另開一個有界變更——審查該 Action 的
原始碼與釘選 SHA、把權限縮到只讀或只寫 `security-events`、並讓它成為**會失敗**的必要檢查，而不是
advisory。

## 2026-09-11（再續）：A 批三筆（#9、#25、#18）移植完成

**移植方式**：讀 diff（`gh pr diff <n> --repo anthropics/commerce-agents`），確認缺陷在本 fork
現狀仍存在後，`git apply --3way` 直接套用（三筆診斷全部套用乾淨，未手動調整）；沒有 fetch 上游
分支、沒有 merge、沒有 cherry-pick。#13 未另外處理——診斷已完整涵蓋在 #25 的 diff 裡，套用 #25
即等於採納 #13 的全部 4 項修正。

- **#9**：`shopping-agent/core/shopping_agent/enrichment.py` 新增 `_clean()`，`enrich_products`／
  `partial_products` 改走 `STOREFRONT_FENCE.sanitize_text`。新測試
  `test_model_authored_card_text_is_sanitized`（`shopping-agent/core/tests/test_executor.py`）。
- **#25**（含 #13）：`examples/retail/api/mock_merchant.py` 補齊五項：未知 metric/segment 誠實回覆、
  restock 數量必須 > 0、促銷日期不得倒置、促銷價格不可低於 `unit_cost*1.15` 地板（`GuardrailViolation`）、
  `get_pending_changes`／`apply_change`／`discard_change` 加 `_own()` 跨商家隔離。五支新測試
  （`examples/retail/api/tests/test_retail_merchant_backend.py`）逐一做過突變驗證。
- **#18**：`merchant-agent/core/merchant_agent/backend.py` 的 `MerchantBackend` docstring 補上
  跨商家隔離的契約說明，與 #25 的實作對齊；純文件字串變更，無新增測試。

**驗證**：`pytest -q` 1198 passed、1 skipped（基準 1192 passed／1 skipped ＋ 本輪新增 6 支測試）；
`tools/dev_check.ps1` 全綠（ruff check／format、pytest、`scripts/check.py`、`check_links.py`、
`check_divergence.py`、`check_pin_bounds.py`）；本輪未改動 `examples/` 前端檔案，未另跑
`npm run build`。`docs/DIVERGENCE.md` 新增 5 列登記這五個上游持有檔案的分岔，
`tests/test_fork_divergence.py` 的釘死集合同步更新。程式碼與測試提交於 `489286d`；本節（決策
紀錄的判決欄更新）為後續第二個 commit。

## 2026-09-12：B 批六筆（#8、#10、#14、#15、#16、#17）移植完成

**移植方式**：與 A 批相同——讀 diff（`gh pr diff <n> --repo anthropics/commerce-agents`），逐筆
確認缺陷在本 fork 現狀仍存在後 `git apply --3way` 套用；六筆全部套用乾淨，只有
`shopping-agent/core/tests/test_executor.py` 因為 A 批（#9）已在檔尾新增過一支測試、#8 的 diff
也接在同一個檔尾，`git apply --3way` 對這一個檔案回報 merge conflict（3-way 合併產生
`<<<<<<<`/`=======`/`>>>>>>>` 標記），手動移除標記、保留兩支測試（順序：先 #9 的
`test_model_authored_card_text_is_sanitized`，再 #8 的
`test_cart_quantity_that_is_not_a_whole_number_is_an_argument_error`）。其餘檔案與其餘五筆 PR
均無衝突。沒有 fetch 上游分支、沒有 merge、沒有 cherry-pick。逐筆套用後各自先跑相關套件測試
再套下一筆，未一次套完六筆才驗證。

- **#8**：`shopping-agent/core/shopping_agent/executor.py` 新增 `_quantity()` 靜態方法，改用
  `commerce_common.execution.parse_argument()` 搭配新增的 `CartQuantity`（`types.py`）驗證購物車
  `quantity`；非法值（字串、串列、物件、浮點數）回報具名 `quantity` argument 錯誤而非
  「temporarily unavailable」outage。新測試
  `test_cart_quantity_that_is_not_a_whole_number_is_an_argument_error`。
- **#10**：`merchant-agent/core/merchant_agent/changes.py` 的 `check_guardrails` 新增
  `abs(after - round(after, 2)) > 1e-9` 檢查，超過兩位小數的價格視為違規。新測試
  `test_a_price_with_more_than_two_decimals_is_a_violation`。
- **#14**：`examples/demo_common/storefront_fixtures.py` 的 `set_quantity` 在 `quantity < 1` 時
  改成移除該行而非留著數量 0／負數的行；`examples/retail/api/mock_retail.py` 的 `add_to_cart`
  對未知 id 與有選項的 family 分別改拋具名 `Unavailable`（附可售變體清單），取代原生
  `KeyError`。新測試 `test_a_quantity_under_one_removes_the_line`、
  `test_cart_refuses_unknown_ids_and_families_in_kind`。
- **#15**：`examples/demo_common/merchant_fixtures.py` 的 `stage_campaign` 對不存在的
  `campaign_id` 改拋既有例外類別 `ChangeNotApplicable`，不再落進「當成新增」的分支。新測試
  `test_stage_campaign_refuses_an_unknown_campaign_id`。
- **#16**：`examples/travel/api/mock_travel.py` 的 `add_to_cart` 改用 `.get()` 並對未知 id 與
  售完（`not product.in_stock`）分別拋具名 `Unavailable`，取代原生 `KeyError` 且補上原本完全
  缺失的售完檢查。新測試 `test_a_sold_out_stay_cannot_be_added`。
- **#17**：`examples/entertainment/api/ticketing.py` 的 `SoldOutError` 改成
  `TicketingError, Unavailable` 多重繼承，讓 executor 的 `domain_error()`
  （`shopping-agent/core/shopping_agent/executor.py`，見 #20 一列的既有查證）正確辨識並 relay
  具名售罄訊息，而非走泛用 outage 分支。新測試 `test_sold_out_is_the_contracts_unavailable`。

七支新測試（#8、#10、#14 兩支、#15、#16、#17）都已個別做突變驗證：逐一拿掉對應修正，各自
對應的測試轉紅，改回後全綠；還原一律用編輯工具，未用 `git checkout -- <file>`。

**驗證**：`pytest -q` 1205 passed、1 skipped（基準 1198 passed／1 skipped ＋ 本輪新增 7 支測試）；
`ruff check .`／`ruff format --check .` 全過；`python scripts/check.py`（`PYTHONIOENCODING=utf-8`
避開 Windows 主控台 cp950 編碼問題，屬環境限制非本輪缺陷）乾淨；`tools/dev_check.ps1` 全綠
（ruff check／format、pytest、`scripts/check.py`、`check_links.py`、`check_divergence.py`、
`check_pin_bounds.py`）；本輪未改動 `examples/` 前端檔案，未另跑 `npm run build`。
`docs/DIVERGENCE.md` 新增 13 列登記這批上游持有檔案的分岔，並更新既有的
`shopping-agent/core/tests/test_executor.py` 一列（同時說明 #9 與 #8 兩支測試）；
`tests/test_fork_divergence.py` 的釘死集合同步更新。`git status --short` 乾淨。程式碼、測試與
`docs/DIVERGENCE.md`／`tests/test_fork_divergence.py` 登記提交於 `4dc206d`；本節（決策紀錄的
判決欄更新）為後續第二個 commit。

## 2026-09-12（續）：C 批三筆（#29、#12、#11）移植完成

**移植方式**：與 A、B 批相同——讀 diff（`gh pr diff <n> --repo anthropics/commerce-agents`），
逐筆確認缺陷在本 fork 現狀仍存在後 `git apply --3way` 套用；三筆全部套用乾淨，沒有 3-way
merge conflict。沒有 fetch 上游分支、沒有 merge、沒有 cherry-pick。逐筆套用後各自先跑相關
套件測試再套下一筆。

- **#29**：`examples/demo_common/storefront.py` 的 `StorefrontHost.__init__`／
  `build_storefront_host`、`examples/demo_common/merchant.py` 的 `build_merchant_router`
  都新增可選的 `sessions` 參數，省略時維持原本記憶體型 `SessionStore`，預設值不變、向後相容。
  新測試 `test_a_deployment_supplies_its_own_session_stores`（`examples/demo_common/tests/contract.py`，
  四個垂直的 `test_contract.py` 都會跑到）。
- **#12**：`examples/demo_common/host.py` 新增 `credential_problem(error)` 輔助函式，缺憑證時
  `event_stream` 的例外處理改用 `logger.warning`（只印例外訊息本身，不印憑證值），其餘例外仍
  `logger.exception`。新測試 `test_credential_problems_are_recognised_by_message`。
- **#11**：`commerce-common/commerce_common/config.py` 的 `thinking_request_fields()`
  在 `thinking_effort is None` 時改回傳 `{}`（省略欄位）而非 `{"thinking": {"type": "disabled"}}`。
  新測試 `test_no_thinking_effort_omits_the_thinking_field`；`tests/test_turn_loop.py` 既有的
  `test_thinking_follows_the_configured_effort` 斷言同步改成「省略」而非「`disabled`」。
  **另外訂正了 PR 本身沒有改的 `config.py:32-37` Models 區塊註解**——原文寫「thinking disabled
  when it is None」，改寫成事實：`None` 是「不指定，交由模型預設」，並列出目前效果（Fable 5、
  Fable 5.1、Opus 5、Sonnet 5 省略欄位時 adaptive 思考開啟；Opus 4.8、Opus 4.7 不思考）。
  這是**語意變更**：本 repo 兩個角色的預設模型（shopping 用 `claude-sonnet-5`、merchant 用
  `claude-opus-5`）上，`None` 從「關閉思考」變成「adaptive 思考開啟」，成本與延遲都改變。理由
  三項：① Fable 5／5.1 上明確送 `disabled` 必定 400；② Opus 5 在 effort `xhigh`／`max` 時
  `disabled` 也 400，且強行關閉 thinking 在 Opus 5 上有兩個已知失效模式（工具呼叫偶爾寫進可見
  文字卻不執行、`<thinking>` 標籤外洩）；③ 採「省略」而非按模型 ID 建白名單，因為白名單每出
  新模型就會腐爛。全 repo `grep thinking_effort|disabled`（README、docs、skill、plugin、兩個
  角色的 `config.py`、`tests/test_role_registries.py`）核對過，除了 `config.py:32-37` 這段
  Models 註解，沒有其他地方把 `None` 描述成「關閉思考」，不需要額外修正。`scripts/check.py`
  跑過確認乾淨——這段是 Python 註解不是 prompt 文字／工具描述／skill／fence 提示，不需要重新
  推導 `system.md`。

三支新測試（#29、#12、#11 各一支）都已個別做突變驗證：逐一拿掉對應修正，各自對應的測試（含
`test_turn_loop.py` 既有測試）轉紅，改回後全綠；還原一律用編輯工具，未用 `git checkout -- <file>`。

**驗證**：`pytest -q` 1211 passed、1 skipped（基準 1205 passed／1 skipped ＋ 本輪新增 6 個測試
實例——`test_a_deployment_supplies_its_own_session_stores` 因 `contract.py` 被四個垂直各自
import 而跑 4 次，加上 `#12`／`#11` 各 1 支，共 +6）；`ruff check .`／`ruff format --check .`
全過；`python scripts/check.py`（`PYTHONIOENCODING=utf-8` 避開 Windows 主控台 cp950 編碼問題）
乾淨；`tools/dev_check.ps1` 全綠（ruff check／format、pytest、`scripts/check.py`、
`check_links.py`、`check_divergence.py`：47 upstream file(s) diverge、47 registered、
`check_pin_bounds.py`）；本輪未改動 `examples/` 前端檔案，未另跑 `npm run build`。
`docs/DIVERGENCE.md` 新增 8 列登記這批上游持有檔案的分岔，`tests/test_fork_divergence.py` 的
釘死集合同步更新。`git status --short` 乾淨。程式碼、測試與 `docs/DIVERGENCE.md`／
`tests/test_fork_divergence.py` 登記提交於 `f814ef9`；本節（決策紀錄的判決欄更新）為後續
第二個 commit。

## 2026-09-12：D 批文件文法五筆——採納三筆、拒絕兩筆（審查誤判）

**背景**：A–C 批把 #9／#25／#18、#8／#10／#14／#15／#16／#17、#11／#12／#29 全數移植完畢，
剩下五筆被 2026-09-11 審查列為「採納候選（低）」的純文件文法修正。逐句重讀後**只有三筆成立**。

**採納**（都在 `plugins/commerce-builder/commands/scaffold-commerce-agent.md`）：

- **#5**：原句「write the backend as MockRetail or MockRetailMerchant is written」不成句
  （`as ... is written` 沒有可解析的結構）。改為「write the backend the way ... is written」。
- **#26**：prototype lane 的閱讀清單原本是「only the role's backend.py, types.py, and config.py,
  docs/backends.md, ...」，讀者分不出 `docs/backends.md` 是否也屬於「the role's」。
  補上動詞與分隔，改成「read only the role's ... plus docs/backends.md, ...」。
- **#28**：原句「the path of the clone the hosted path's managed-agents/ directory and
  scripts/deploy_managed_agent.sh are read from」是省略關係代名詞的 garden-path 句
  （讀者會先把「the clone the hosted path's ...」當成所有格）。在 clone 後面補一個 that。

**拒絕（原審查判斷有誤，在此訂正）**：

- **#6**：`docs/backends.md` 的 `The travel example prices stays this way.` **原句是對的**——
  `prices` 是動詞、`stays`（住宿）是受詞，整句意思是「旅遊範例就是這樣為住宿定價」。PR 改成
  `The travel example prices this way.` 反而刪掉受詞、語意變模糊。上游若合併它，本 fork 不跟。
- **#27**：`Role: shopping agent, merchant agent, or both. Both means two sibling modules, ...`
  這裡的 `Both` 指稱「both 這個選項」，單數呼應 `means` 才對；改成 `mean` 會被讀成「兩個 agent
  各自代表兩個 sibling 模組」，與原意不符。2026-09-11 的審查自己也標了「語感存疑、建議人工再讀」，
  這次就是那次覆核的結果。

**做法**：三筆都只是一行文字，直接以編輯工具改，沒有 `git apply`；沒有測試可加（純文件，無行為）。
`scripts/check.py` 跑過為 clean——這份是 plugin 的 command 文件，不是 prompt 文字／工具描述／skill／
fence 提示，不觸發 `system.md` 重新推導。分岔登記在 [`DIVERGENCE.md`](DIVERGENCE.md)，該列的
「跟進上游時怎麼處理」同時寫明 **#6 與 #27 上游若合併也不要跟**，避免日後同步時把訂正又倒回去。

**這批的通則**：審查階段標為「低風險、清楚的文法修正」的項目，仍然要在移植時逐句重讀。五筆裡兩筆
是誤判，而且都是「原句用了比較少見但正確的結構」——`prices stays`（動詞＋受詞）與 `Both means`
（指稱選項的單數）。低風險不等於不必判斷。

## 2026-09-28：E 批三筆（#33、#34、#35）移植完成，上游 PR 水位推進至 35

**移植方式**：讀 diff（`gh pr diff <n> --repo anthropics/commerce-agents`），確認缺陷在本 fork 現狀仍存在後，以 `git apply --3way` 乾淨套用。未 fetch 上游分支、未 merge、未 cherry-pick。逐筆完成移植、補充回歸測試並做突變驗證。

- **#33**（head `00200200:codex/commerce-memory-snapshots`）：`InMemoryMemoryStore` 的 `get_facts` 與 `upsert_facts` 回傳及存入 `MemoryFact` 物件時，改以 `fact.model_copy(deep=True)` 製作隔離快照，避免呼叫端就地修改物件污染底層儲存或造成 dictionary key 脫節。新測試 `test_upsert_keeps_a_snapshot_of_input_facts` 與 `test_recalled_facts_can_be_modified_without_rewriting_storage`（`commerce-common/tests/test_memory_stores.py`）。突變驗證：拿掉 deep copy 後兩筆測試轉紅。
- **#34**（head `00200200:codex/commerce-frontmatter-fences`）：`parse_skill_md`（`commerce-common/commerce_common/skills.py`）從裸字串 `text.split("---", 2)` 改為全行正規表達式 `^---[ \t]*\r?$`（`re.MULTILINE`）嚴格匹配 frontmatter 邊界，支援 description 或 body 含有 `---` 的合法 Markdown 內容與 CRLF 換行，並在 YAML 語法錯誤或非 mapping 時拋出具名 `SkillLoadError`。新測試 `test_frontmatter_delimiters_in_yaml_and_body` 與 `test_invalid_frontmatter_raises_skill_load_error`（`commerce-common/tests/test_skills.py`）。突變驗證：改回原本的 split 後 7 筆測試全數轉紅。
- **#35**（head `00200200:codex/commerce-longest-token-match`）：`find_token`（`commerce-common/commerce_common/grounding.py`）改用 `re.finditer` 遍歷所有候選詞，修正原先 `re.search` 只比對第一個 match 導致短詞遮蔽後續長詞的缺陷。新測試 `test_find_token_checks_later_occurrences_of_the_same_pattern`（`commerce-common/tests/test_grounding.py`）。突變驗證：改回 `re.search` 後短詞先出現的 2 筆測試立即轉紅。

**驗證與分岔**：
- `docs/DIVERGENCE.md` 新增 5 列並更新既有 `commerce-common/tests/test_memory_stores.py` 一列，共計登記 53 處上游持有檔案分岔。
- `tests/test_fork_divergence.py` 契約測試同步追加這 5 個路徑。
- `tools/upstream_baseline.json` 的 `reviewed_pr_through` 從 32 推進至 35。
- `tools/dev_check.ps1` 加入環境變數隔離 `Remove-Item Env:\ANTHROPIC_BASE_URL -ErrorAction SilentlyContinue`，排除全域 proxy 影響。


## 2026-09-28（後續）：上游 PR #36 拆半採納，並補上分支軸這個盲點

### #36 `Poc/chewy shopping agent`（head `c9f0958`，作者 `cgoodloe-chwy`，非 draft，19 檔 +1433／−30）

這筆不是單一主題的 PR，判斷必須拆開，不能整包 adopt 或整包 reject。

**採納（通用缺陷修正）**：`enable_checkout` 子開關。原本 `enable_cart=False` 會一次拿掉購物車與
結帳五個工具，`enable_cart=True` 則必定在 prompt 裡承諾「checkout stages a summary…」。中間那個
真實存在的部署形態——**有購物車，但結帳交接沒接上**——無法表達，只能在執行期讓 `checkout` 工具
爆掉，或把整個購物車關掉。移植 `config.py` 的 `enable_checkout`、`prompt.py` 的條件渲染，以及
上游附的測試 `test_checkout_can_be_disabled_while_cart_remains_available`。**沒有用
`git apply`**：PR 本體混著 Chewy POC，整包套不進來，三段都以編輯工具逐段套用後再比對。突變驗證
做了兩次，兩半各自獨立轉紅（詳見 [`DIVERGENCE.md`](DIVERGENCE.md) 該三列）。

**不採納 `examples/chewy/**`（13 檔）**：這是合作夥伴專屬的 proof-of-concept，帶自己的 `ucp_client.py`、
`mcp_client.py`、`backend.py` 與 `agent_config.py`。與本 fork 無關，而且引進一整片未經審查的
第三方整合介面正是 #32 當初被拒的同一個理由（範圍大、無法逐行擔保、對本 fork 沒有對應需求）。

**不採納 `scripts/run_demo.py` 的 chewy vertical**：`web_vertical`／`web_env` 兩個 config 欄位存在的
唯一目的，是讓 chewy 這個 vertical 借用 retail 的 storefront。上面那段不採納，這段就沒有被使用者。
留下一組沒有人用的間接層只會讓下次讀 `run_demo.py` 的人去找不存在的呼叫端。

**不採納 storefront-web 的兩支 `.tsx`**：`Chat.tsx` 新增 `NEXT_PUBLIC_CART_ENABLED`、
`CheckoutSummary.tsx` 新增 `NEXT_PUBLIC_CHECKOUT_POLICY_ENABLED`，兩者都在模組載入時讀
`process.env` 並以 `!== "false"` 當預設。問題不在旗標本身，而在**同一件事變成兩個真相來源**：
後端已經有 `enable_cart`／`enable_checkout`（這輪才剛採納），前端再拿一個獨立的環境變數決定要不要
顯示加入購物車按鈕，兩邊不一致時沒有任何東西會發現。`CheckoutSummary.tsx` 還把
`STORE_POLICY` 的顯示包在旗標裡卻繼續 import 並使用它（`freeShipping` 的門檻計算仍讀 `STORE_POLICY`），
等於旗標關掉後政策常數照樣進 bundle、只是不顯示。另外 `at checkout` → `in checkout` 是與本主題
無關的文案改動。三個理由都指向同一個結論：這是為了讓 retail storefront 兼差當 Chewy 前端而加的
權宜設定，不是通用能力。

### 分支軸：一個宣稱在追蹤、實際從不比對的清單

排查 #36 時發現上游多了兩條分支（`dependabot/npm_and_yarn/examples/next-16.3.4`、
`dependabot/npm_and_yarn/examples/sharp-0.35.4`），而 `tools/check_upstream_updates.py`
**一個字都沒提**。原因：commit 軸只 fetch `baseline["branch"]`（即 `main`）這一個 ref，
而 baseline 從一開始就記了 `"branches": ["main"]`、並在 notes 裡寫明「這是上游當時唯一的分支」
——卻沒有任何程式碼拿這個清單跟上游現況比對過。**能不能失敗，是檢查存在與否的判準**；
這個清單放了三週，實際上只是註解。

修法（`collect_new_branches`／`render_branch_section`）沿用這支檔案原有的三態紀律：
`git ls-remote --heads` 取上游實際 heads，與 baseline 的 `branches` 相減；
`None` 代表 ls-remote 答不出來，新增 `UNDECLARED` 代表 baseline 根本沒宣告清單。
**兩者都 fail closed**（回傳 2）——這一點跟票務軸的 `DISABLED` 不同：`DISABLED` 是上游的永久事實，
容忍它是對的；而「沒宣告清單」正是這個軸要終結的狀態，放它過等於把原來的 bug 重演一遍。
`ls-remote` 回傳 0 但解不出任何 `refs/heads/` 也一律當 `None`——公開 repo 不可能沒有 head，
解不出來表示輸出格式跟這支讀取器的假設不一樣，不是「沒有新分支」。
新增 5 支回歸測試（`tests/test_fork_upstream_check.py`）。突變驗證：把差集改成 `return []` 後
`test_collect_new_branches_reports_branches_missing_from_the_baseline` 轉紅。

**這兩條分支登記進 `branches` 的意思是「看過、已決定」，不是「採納」**：兩者對應的 advisory
（next 16.3.4、sharp 0.35.4）本 fork 早在自己的 Dependabot PR #2（`c85b697`）修掉了，
不需要也不應該去取上游的分支。

## 2026-09-29：#7 WebMCP 安全審查定案、#20 重讀（上游採用了本 fork 的訂正）、條件式判決改為機器追蹤

### 先講制度缺口，因為它是這輪其他三件事被發現的原因

`#7` 與 `#19`–`#24` 的判決都是**條件式**的——「暫不採納，等 X 成立再評估」、「純提案、還沒有程式碼」。
這種判決只在「當時讀的那份 diff」成立。但 `reviewed_pr_through` 一旦推過那些編號，票務軸就只報
**大於**水位的項目，於是條件式判決**在沒有人決定的情況下變成永久判決**。實際後果：

- **`#20` 的上游 head 從 `b3cfe06` 動到 `8b7f9b9`**，本 repo 完全沒有察覺。`DECISIONS.md` 早就
  用文字寫了「改動 head SHA 視為新事件需要重新讀 diff」這條規則——**沒有任何程式碼執行它**。
- **`#21` 記的 `7adc548` 是抄寫錯誤**：上游沒有這個 commit（`gh api .../commits/7adc548` 回 422），
  真正的 head 是 `7adc54c`。也就是說這個 pin 從寫下的那天起就對不上任何東西，而且**沒有任何東西會發現**。

修法：baseline 新增 `monitored` 清單，逐項釘 `item`／`head`／`state`；`collect_stale_monitored`
比對上游現況，head 或 state 任一漂移就報出並讓 `--strict` 非 0。設計上刻意讓三種情況都**不能靜默通過**：
pin 太短或缺漏（例如 `7adc548` 這種對不上的）算漂移；上游不再列出該項算漂移（不是「沒變」）；
baseline 沒宣告清單或 `gh` 答不出來一律 fail closed。**清單的形狀在打網路呼叫之前就先驗**，
否則 `gh` 掛掉會把「baseline 寫壞了」這個確定的缺陷蓋成不確定的查不到。
新增 8 支回歸測試；突變驗證：把漂移判斷改成 `if False` 後 3 支測試轉紅。
這與 2026-09-28 的分支軸是同一個病灶，見 `docs/DIVERGENCE.md` 與上一條記錄。

### #7 `Add WebMCP support`（head `5649221`，非 draft，26 檔 +279／−20）→ **暫不採納**，附重啟條件

先說結論的性質：**這不是「上游寫得差」**。範圍也比編號嚇人的「26 檔」小得多——4 個垂直 × storefront／
merchant 的接線幾乎一模一樣，真正要審的只有 `examples/web-shared/webmcp.ts`（208 行）。

**安全面實際查下來是穩的，這部分先講清楚，避免日後把它誤記成有漏洞**：

- 它是把工具**註冊給瀏覽器自己的 model-context 介面**，不是開一個網路端點。沒有新增任何
  外部可達的攻擊面；`execute` 閉包在頁面內以使用者既有 session 執行，權限與該頁本來的 JS 相同。
- 5～7 個工具全部走 `lib/api.ts` 既有的 GET 包裝，沒有寫入路徑，`readOnlyHint: true` **屬實**。
- `untrustedContentHint: true` 設得對——商品／listing 文字是商家撰寫的。
- 輸入驗證是真的防守而非裝飾：`strictObject` 在 JS 裡拒絕未知欄位（不依賴平台去執行
  `additionalProperties: false`）、字串上限 120、`limit` 以 `Number.Integer` 檢查並夾在 1–20、
  `search_catalog` 的輸出是**欄位白名單投影**（只吐 6 個欄位），不會把商品物件其餘欄位一起洩出去。

**不採納的理由是三個實際缺陷加上一個時機問題**：

1. **拼法的優先序是反的。** 程式寫 `navigator.modelContext || document.modelContext`，**先取
   `navigator`**。但 Chrome 官方 imperative API 文件（`developer.chrome.com/docs/ai/webmcp/imperative-api`）
   全篇只用 `document.modelContext.registerTool()`，完全沒有提到 `navigator.modelContext`——
   已實際抓下該頁確認。規格把 getter 從 Navigator 移到 Document 的理由正是**工具屬於某一個頁面、
   不屬於瀏覽器**，也就是這件事的信任邊界本身。所以它真的生效的那天，走的是被平台放棄的那條路。
   （網路上另有「`navigator.modelContext` 在 Chromium 150 標為 deprecated」的說法，只見於部落格、
   Chrome 官方文件沒寫，**這裡不當成事實引用**，只記錄官方文件現在寫的是 `document`。）
2. **只註冊、不註銷。** `ModelContext` 介面只宣告 `registerTool`，沒有任何移除路徑。`get_orders`
   的描述是「the signed-in shopper's orders」，其閉包綁著註冊當時那個 session 的 `fetchOrders`。
   登出、切換 profile（telecom storefront 就有 `onSwitchProfile`，而 `useSession(api, { profile: profile.id })`
   是綁 profile 的）或元件卸載之後，工具都還在。**session 範圍的讀取活得比 session 還久**，
   這是唯一一個真正有安全意涵的缺陷，而且它是「上線前要修掉」而不是「上線後再說」的那一類。
   另外 `tools` 放在 `useEffect` 的依賴陣列裡，呼叫端沒有 memo 化就會每次 render 重複註冊。
3. **e2e 期望是裝飾。** 8 個 `webmcp.e2e.json` 寫了 `expectedAnnotations`、`expectedOutputSubset`，
   甚至具體到 `{"total":1}`——**這個 PR 沒有附任何 runner**，沒有一行程式碼讀它們。再加上
   `useWebMcpTools` 裡的 `.catch(() => {})` 把註冊失敗整個吞掉，「有沒有註冊成功」無從得知。
   這正是本 session 花力氣從這個 repo 清掉的那一類東西，不該反手再引進 9 個。
4. **時機**：今天在本 fork demo 會跑的每一個瀏覽器上，`modelContext` 都是 undefined，整段 279 行
   是**惰性程式碼**；它會在未來某個瀏覽器普及的時點自己活起來，而那個時點不會有人回頭重審。
   在「開始生效」與「重新審查」之間留一個 session 範圍的讀取介面，方向不對。

**重啟條件（三項全滿足才重新評估，屆時以 `monitored` 的 head pin 為準重讀 diff）**：
① 上游把偵測改為以 `document.modelContext` 為主（或本 fork 移植時自行改正並登記分岔）；
② 有明確的註銷／失效路徑，能在登出與切換 profile 時撤掉已註冊工具；
③ 那 8 個 `webmcp.e2e.json` 有真的會執行、會失敗的 runner，且註冊失敗不再被靜默吞掉。

### #20 重讀（head `b3cfe06` → `8b7f9b9`）：上游採納了本 fork 的訂正，並反過來指出一個我們漏掉的缺陷

新 head 只改一個檔（`docs/proposals/checkout-revalidation.md`），加了一段 `## Correction`，
**明文寫著是本 fork 的 review 抓到的**：「an earlier version of this note said the executor reports a
handoff `Unavailable` as an outage. It does not… The review in SanHsien's fork (`docs/DECISIONS.md`
there) caught it.」我們 2026-09-11 那筆查證因此外溢到上游，這是可驗證的結果。

但上游把它修得比我們更準，而**修正後的版本指出一個我們當時沒看到的真缺陷**：`Unavailable` 確實
不會被報成 outage，可是 `domain_error` 用的是 `sold_out_text`——「**Nothing was added**: {detail}。
…and **add** that only once they choose it.」這段文字是為 `add_to_cart` 寫的。結帳被拒時根本沒有
在「加入」任何東西，而且這段話會**叫模型在結帳失敗之後去做一次 add**。已在本 repo 實證：
`enrich_checkout`（`shopping-agent/core/shopping_agent/enrichment.py`）呼叫 `checkout_handoff` 時
沒有攔 `Unavailable`，一路落到執行器的 `domain_error`。

**採納提案的第 2 項**（`enrich_checkout` 攔 `Unavailable` 改拋 `PresentationRefused`，用結帳的措辭
轉述後端訊息，訊息本身照既有慣例走 `STOREFRONT_FENCE` 消毒並截斷）。新測試
`test_checkout_refusal_is_worded_for_a_checkout_not_an_add`。突變驗證把攔截的例外型別換成一個
永不拋出的私有類別後測試轉紅，失敗輸出就是缺陷本身：
`Nothing was added: Cast-iron stove sold out; ... and add that only once they choose it.`

**不採納第 1 項與第 3 項**：第 1 項是改 `docs/backends.md` 的契約文字，要求所有後端在回傳 URL
前重新驗證每一行——那是對下游實作者的產品層要求，不是本 fork 能單方面宣告的；第 3 項（host 端
比對金流實收金額與完成時的購物車總額，不符就留待人工）是新的對帳能力，屬於產品範圍，
且本 repo 的 demo host 沒有金流。兩項都維持觀察，`#20` 的 pin 已更新到 `8b7f9b9`。

### 分岔登記表本身壞了三分之一，而檢查程式只讀第一欄所以從沒發現

補 #20 那兩列的時候撞到的：`docs/DIVERGENCE.md` 56 列裡有 **18 列欄數是錯的**——16 列少了
**「為什麼分岔」**這一欄，另外 2 列被型別聯集裡沒轉義的 `|`（`SessionStore[X] | None`）切開。

`check_divergence.py` 的 `parse_registered_paths` **只讀第一個 cell**（路徑），所以一列就算缺一整欄，
路徑照樣登記、檢查照樣綠。這不是排版小事：少一欄的列，後面每一欄都往左移一格，於是
**表頭自己稱為「這張表的重點」的最後一欄（跟進上游時怎麼處理）渲染出來是空的**，本來該在那裡的
可執行判準跑到「為什麼分岔」底下。日後同步上游時照著讀的人，會在該看到判準的位置看到空白。

修法：`malformed_rows()` 逐列數欄，欄數不是 5 就報出行號、實際欄數與路徑，並讓 `main()` 非 0。
數欄時**用 GFM 的規則切**（`(?<!\)\|`，不切被 `\|` 轉義的管線），否則第 33 列那個本來就正確轉義的
`chmod(... \| S_IWRITE)` 會被誤報——我第一次用天真的 `split("|")` 數就誤報了它，實際查證後才排除。

16 列的「為什麼分岔」是逐列讀該列的上游原狀與 fork 狀態後補寫的，不是套模板：例如非法 quantity
那列寫的是「泛用 outage 會叫模型請顧客稍後再試，但參數錯誤該讓模型當場改正重送，兩者要模型做的事
相反」；售完住宿那列寫的是「顧客要一路走到結帳才發現訂不到」。2 列轉義修好。

另外把 `tests/test_fork_divergence.py` 三個 `main()` 測試的假資料從兩欄改成五欄——原本兩欄能過，
正是因為被測的解析器只讀第一欄；假資料要長得像它代表的那份文件，否則新檢查會讓這些測試為了
錯誤的理由變紅。新增 3 支測試（含一支直接斷言真實的 `docs/DIVERGENCE.md` 零列畸形）。
突變驗證：把欄數比較改成 `if False` 後 2 支測試轉紅。

**這是本 session 同一個病灶的第五例**（前四例：依賴新鮮度的三段式 action 路徑、bundle tag 假綠、
分支清單沒人比對，加上艦隊範本的兩段式 tag 正則）。共通形狀始終一樣：**解析不到或沒人比對就當通過**。

### 同一輪的 fresh review 抓到兩個必修，都在我新寫的檢查程式裡

這批改動走了 audit 路線（自己實作驗證後交一個 fresh context 的 reviewer 看累積 diff）。
reviewer 判 `fix-first`，兩項必修**都不在移植的產品碼上，而在我這輪新增的檢查程式**——正好是
本輪一直在清的那個病灶，寫新檢查的人自己也會犯：

1. **`check_divergence.py --json` 在新的失敗模式下吐出「JSON ＋ 非 JSON 尾巴」**，而且 payload
   裡四個清單全空、`warning: null`，**讀起來是一份乾淨的健康報告**，旁邊卻是 exit code 1。
   原因：`malformed` 沒進 `render_json`，人可讀的那段又印在 `if args.json` 之外。
   已修：payload 加 `malformed_rows`，人可讀區塊移進 `else`，補一支斷言「stdout 整體仍可
   `json.loads`」的測試。
2. **`(?<!\)\|` 不是 GFM 的規則，而我把它寫成是。** GFM 是「反斜線轉義後面那個標點」，所以
   `b\|` 裡第一個反斜線吃掉第二個、**那個 `|` 是真正的分隔符**。lookbehind 兩個方向都錯。
   我實測確認 reviewer 的說法，而且其中一個方向是**假綠**：`| a | b | c\| d | e | f |` 真實是
   6 欄（畸形），舊實作報 5（通過）。已修成先 `re.sub(r"\.", "", ...)` 解掉所有轉義對再數，
   並一併處理 GFM「行尾 `|` 可省略」的情形（舊實作會把合法的省略列誤報成少一欄）。
   新增 `_column_count()` 與一支釘住四種反斜線／行尾情形的測試。

reviewer 另外六項建議也都採納了：`.isdigit()` 對上標數字為真而 `int()` 不吃（改
`isascii() and isdigit()`，否則裸 traceback）；`"monitored": []` 原本會印「每個釘住的項目都還在
原位」——一個都沒釘卻說全部都在，已改成明說「這條軸現在沒有在追蹤任何東西」；把
`test_baseline_pins_every_conditional_verdict_recorded_in_decisions` 從寫死的 `{7,19..24}` 改成
**從 `docs/DECISIONS.md` 判決欄含「觀察」的列推導**（寫死的集合擋得住項目被刪，擋不住未來新增一筆
觀察判決卻忘了釘，那正是同一個病灶上移一層）；`--strict` 的 help 與模組 docstring 補上新增的兩軸；
PR 表第 261／274 列的判決欄補上指回本段的字（`render_monitored_section` 印給維護者的指示就是
「去 `docs/DECISIONS.md` 更新判決」，那張表就是他會看的地方，不能還停在舊結論）。

**第八項建議促成了一個實質改動**：reviewer 指出 `Unavailable` 的 docstring 只寫「Raised by
`add_to_cart`」、`checkout_handoff` 的 docstring 完全沒提可以在此拋出、repo 內四個垂直也沒有任何
實作覆寫 `checkout_handoff`——也就是說**照契約寫的下游實作者永遠走不到那段新攔截，只有測試碰得到**。
那就等於我一邊清掉惰性程式碼、一邊引進一段實務上到不了的攔截。處理方式是補
`checkout_handoff` docstring 的一段**描述性**說明（後端「可以」在此拋 `Unavailable`，executor 會用
結帳措辭轉述、不渲染卡片；是否重新驗證購物車是後端自己的選擇），讓攔截真的可達，並登記第 57 列分岔。
刻意不寫成規範性措辭——「要求所有後端回傳 URL 前重新驗證每一行」是 #20 的第 1 項，本 fork 不跟。

reviewer 獨立驗過而我沒有重複的幾點，記下來免得日後重查：攔截範圍收得對（`get_cart` 與
`cart_payload` 都在 `try` 之外，`try` 內只有 `checkout_handoff` 一行）；`Unavailable` 繼承 `Exception`
不是 `ValueError`，所以 `presentation.py` 的 `except ValueError` 接不到它，確實會落到
`execution.py` 的 ladder 再進 `domain_error`；`NotOffered` 不跟著攔是對的（它的措辭在結帳情境不誤導）；
`agent_sdk.ground` 的 `dispatch` 只會跑有 `prefetch_intro` 的 `get_orders`／`get_product_details`，
不會跑 `checkout`，所以沒有第二條路徑被改到。

## 2026-10-24：修補 Dependabot 警示 #31（`mcp`）並順手升 `certifi`

**決定**：`requirements.txt` 的 `mcp` 由 1.29.0 升到 1.30.0（與 Dependabot PR #5 同版本，該 PR 保持開啟）；`certifi` 由 2026.7.22 升到 2026.10.19。沒有改任何產品程式碼。

**理由**：`mcp` 1.29.0 落在 GHSA-84m7-p3x7-pcfv 的受影響範圍（`>= 1.8.0, < 1.30.0`），修補版 1.30.0。`certifi` 沒有 Dependabot 警示，但 `pip-audit` 對 requirements 釘版回報 PYSEC-2026-4320（bundle 內含被入侵中繼 CA 的 emSign 根憑證，可在中間人位置偽造任何主機名的憑證），修補版 2026.10.19，屬同一份 manifest 內有修補版的 TLS 信任弱點，因此一併處理。

**驗證**：`pip-audit --no-deps` 對 `requirements.txt` 釘版：升級前 2 筆（`mcp`、`certifi`），升級後 0 筆；`requirements-dev.txt` 的釘版 0 筆。`tools/check_pin_bounds.py` 通過；新環境 `pip install -r requirements-dev.txt` 後 `pip check` 無衝突；`tools/dev_check.ps1` 全綠。

**同批處理 `examples/package-lock.json`**：Dependabot 沒有對它發警示，但 `npm audit` 回報 critical（`next` 16.3.8，Image Optimization 與 `use cache` 的遠端程式碼執行、Server Actions DoS）與 high（`sharp`、`source-map-js`），修補版都在 `package.json` 既有範圍內，因此用 `npm audit fix --package-lock-only --ignore-scripts` 重產 lock：`next` 16.4.3、`sharp` 0.35.5、`source-map-js` 1.2.2。lock diff 沒有新增或移除套件、沒有新 install script、`resolved` 皆為官方 registry。`npm ci --ignore-scripts && npm run build`（CI 的 examples job 同一組指令）通過，`npm audit` 為 0。分岔登記見 `docs/DIVERGENCE.md`。

**未涵蓋**：Python 端只掃描 `requirements*.txt` 的直接釘版（`-e` 套件的傳遞依賴已全部在釘版清單內）；上游 remote 的 Dependabot 分支（`next-16.3.4`、`sharp-0.35.4`）不處理，因為本次 lock 已超過那些版本。

## 2026-10-25：上游審查補審 #37–#39、兩條新分支，重讀 #7（`5649221` → `c877d2a`）

上游 `main` 仍只有 `fd4d592` 一個 commit，無新 commit。Upstream check 的紅燈來自 PR 軸三筆新項目、
分支軸兩條新分支、監控軸一筆漂移；逐項查證如下，水位隨本次推進。

| PR | 標題 | 實際狀態 / head | 判決 | 理由（附證據） |
|---|---|---|---|---|
| #37 | Bump `pyjwt` 2.13.0 → 2.15.0 | open, `8c2b1a1` | **已採納（fork PR #3）** | 只動 `requirements.txt` 一行。本 fork `requirements.txt:46` 已是 `pyjwt==2.15.0`（2026-10-02 經 Dependabot PR #3 合併）。 |
| #38 | Document the retailer shopping-agent plan… | closed 未合併（2026-10-15），`9153694` | **不採納** | 新增 `docs/plan/*`（11 份規劃文件）與一份 `CLAUDE.md`、改 `.gitignore`，無任何程式碼。作者 `subhamk123` 關閉時留言「Opened against the wrong repository」——是投錯 repo，不是上游評審後的方案。本 fork 刻意不保留 `CLAUDE.md`（見 `FORK.md`），規劃文件是作者自己的產品方向，與本 fork 的維護範圍無關。 |
| #39 | Bump `mcp` 1.29.0 → 1.30.0 | open, `fa71594` | **已採納（fork PR #6）** | 只動 `requirements.txt` 一行。本 fork `requirements.txt:41` 已是 `mcp==1.30.0`，該版本修補 GHSA-84m7-p3x7-pcfv（見 2026-10-24 段落）。 |

**分支軸**：`dependabot/pip/mcp-1.30.0`（= #39）與 `dependabot/pip/pyjwt-2.15.0`（= #37）兩條都是上游
Dependabot 為上表兩個 PR 開的分支，內容已在本 fork，登記為「看過並決定」。先前報告猜測的「本 fork 自己的
分支被誤算」不成立：`ls-remote` 比對的是上游 remote，本 fork 的 `ci/…`、`security/…` 不在其中。

**#7 重讀（`5649221` → `c877d2a`，state open → closed）**：**新 head 夾帶混淆過的惡意 payload，永不移植。**
作者 `antonvishal` 於 2026-10-13T19:28:20Z 對 PR 推了新 head，2026-10-15T05:17:01Z 自行關閉、未合併、無留言。
與舊 head 相比只有 8 個 `examples/*/*-web/postcss.config.mjs` 不同，且八個 blob 相同
（`30fa0b2951b2862cd01f27439994d5b344a15c82`）：前兩行加了 `createRequire`，第 12 行在
`export default config;` 後接一大串空白（整行 6785 字元），把程式推到編輯器視野之外，內容是以
`String.fromCharCode` 還原字串的混淆程式，並把 `require`、`module`、`__dirname`、`__filename` 掛到
`global`——config 檔供應鏈攻擊的典型手法。（唯讀查證：
`gh api repos/anthropics/commerce-agents/git/blobs/30fa0b2951b2862cd01f27439994d5b344a15c82`，未執行。）
本 fork 的 `examples/*/postcss.config.mjs` 沒有這段（無超過 200 字元的行、不使用 `require`）。
先前同日首版紀錄把這個改動寫成「只加兩行、惰性程式碼」，是只看了 diff 前幾行、沒發現被空白推到
右側的程式碼，已更正。`examples/web-shared/webmcp.ts` 本身未變（208 行；`:37` 仍是
`navigator.modelContext || document.modelContext`、`:39` 仍吞掉註冊失敗、無註銷路徑），
2026-09-29 的三項重啟條件一項都未滿足。判決改為**拒絕且不設重啟條件**：作者已推過惡意程式，
此後同作者或同內容的任何版本都不重新評估；若日後有他人以不同內容重提 WebMCP，另開新判決。
`monitored` 重新釘到 `c877d2a` / `closed`。**審 diff 時一律檢查超長行與行尾空白**
（`git diff | awk 'length>300'`）。

## 2026-10-26：第二輪深度掃描——`tools/` 五個缺陷修正，一個上游測試的時區缺陷列為觀察

掃描範圍是本 fork 自己加的 `tools/*.py`，以及對產品程式的已登記修正。修正（每個都先有會失敗的
重現測試）：

- `check_pin_bounds`：`==1.2.*`／`!=1.2.*` 的萬用字元被換成 `0` 後比對三段，`1.2.5` 被判不符。
- `check_links`：連結語法裡路徑後面的標題文字被當成路徑一部分，回報找不到檔案。
- `check_dependency_freshness`：帶 `# freshness-hold:` 的 workflow Action 因 `minimum` 為空而恆為
  `CHECK FAILED`，每月都讓 `needs_attention` 為真。
- `check_divergence`：git 預設 `diff.renames` 把改名併成 `R` 列，既不是 M／D／A，被改名的上游
  檔案從分岔集合消失；改用 `--no-renames`。
- `check_upstream_updates`：`splitlines()` 在 commit subject 含 U+2028／U+0085／換頁時切壞記錄，
  `main` 以 `ValueError` 崩潰；缺 `gh`／`git` 執行檔時丟 `FileNotFoundError`，而不是文件承諾的
  「未檢查」。

**觀察（未改，上游持有）**：`examples/demo_common/tests/contract.py::test_snapshot_periods_end_before_boot_and_compare_to_the_prior_block`
拿本機 `date.today()` 比對以 UTC 日期重定基準的 fixture（`weeks_since` 用 `datetime.now(UTC)`）。
UTC+8 的每七天有一天 00:00–08:00（本機日期比 UTC 早一天）會讓 telecom 與 entertainment 兩個
同名測試失敗（觀察到 2026-10-26 02:38 本機、UTC 為 10-25）。修法是測試改用 `datetime.now(UTC).date()`；
這是上游持有的測試。**後續（同日，主管-3 決定）：已改**，只改測試不改產品程式，偏離登記在 `docs/DIVERGENCE.md` 的 `contract.py` 列，重現測試是 `tests/test_fork_contract_clock.py`；觸發條件：上游把該處改成 UTC 就回收。

## 2026-11-02：依賴新鮮度紅燈後更新開發工具 pins

**觸發**：唯讀查詢 `SanHsien/commerce-agents` 的 Dependency freshness run
`41294795329`（2026-11-01）為 failure，報告指出 pytest、ruff、tzdata 有新版。
同次重查 open Dependabot 告警與 PR 均為 0，故沒有需要改成 fixed 的告警。
修改前 strict freshness exit 1；更新後 exit 0（needs_review 空、check_failed=false）。

**決定**：路線圖這列明確要求依 fork 政策跟最新版，因此更新 `requirements-dev.txt`
的 exact pins：pytest 9.1.1 → 9.2.0、pytest-asyncio 1.4.1 → 1.4.1.post1、
ruff 0.17.2 → 0.17.3、tzdata 2026.5 → 2026.6。不提高 pyproject 宣告下限，
不新增 hold 或 deferral；ruff 新 pin 仍在既有 `>=0.15,<0.18` 範圍內，
Windows 專用 tzdata 環境標記保留。分岔登記與雙語 Changelog 同步更新。

**版本來源與審查**：[pytest 9.2.0 release notes](https://docs.pytest.org/en/stable/changelog.html#pytest-9-2-0-2026-10-27)、
[pytest-asyncio 1.4.1.post1 changelog](https://pytest-asyncio.readthedocs.io/en/stable/reference/changelog.html)、
[ruff 0.17.3 release](https://github.com/astral-sh/ruff/releases/tag/0.17.3)、
[tzdata 2026.6 PyPI](https://pypi.org/project/tzdata/2026.6/)。
pytest-asyncio 的 post release 移除了 pytest 相依上界，隨 pytest 一起升版；
七個 repo 套件仍從本地 editable 安裝，沒有改走公開索引。

**先紅後綠**：系統暫存目錄 `commerce-agents-deps-20261102` 的 Python 3.13.14 venv
安裝新版後，`python -m pytest -q` 為 exit 1：1240 passed、1 skipped、1 failed。
唯一失敗是 `tests/test_fork_dependency_freshness.py::test_every_fork_owned_requirements_file_is_checked`
把 tzdata 讀取結果寫死為 2026.5。測試改為從 `requirements-dev.txt` 解析 tzdata 版本比對，並斷言 marker 已剝除，之後例行升版不會再讓它變紅；
沒有修改 parser 或產品行為，也沒有跳過測試。
同一暫存 venv 的 `ruff check .` 與 `ruff format --check .` 都 exit 0（225 files already formatted）。
Web 共用測試 `node --test examples/web-shared/storefront/*.test.mjs` exit 0（11 passed）。

## 2026-11-09：上游審查補審 #40–#41、一條新分支；#40 移植

上游 `main` 仍只有 `fd4d592` 一個 commit（`git ls-remote upstream` 的 `HEAD` 與 `refs/heads/main`
皆為 `fd4d59224ab96b43c6dc6888207c67b3bd5a24cf`）。Upstream check 的紅燈來自 PR 軸兩筆新項目與分支軸
一條新分支；每筆都用 `gh pr view` 與 `gh pr diff --repo anthropics/commerce-agents` 讀過 diff（唯讀），
並對 diff 掃超長行（`awk 'length>300'`，無輸出）與行尾空白、非 ASCII 字元（只有空白的 context 行，
無其他）。

| PR | 標題 | 實際狀態 / head | 判決 | 理由（附證據） |
|---|---|---|---|---|
| #40 | Use sandboxed Chrome Stable for screenshot tours | open, `1b2141f`，作者 `dave7oaks`，1 檔 +4／−10 | **已採納（`69ffe99`）** | 只動 `scripts/screenshot_tour.py`：`launch_browser` 原本依序嘗試內建 Chromium、`chrome`、`msedge`，且沙箱維持 Playwright 預設（關閉）；改成一次 `chromium.launch(channel="chrome", chromium_sandbox=True)`，失敗就拋出。改動是收緊、無新相依、無隱藏內容。取捨：沒有 Chrome Stable 的機器上截圖工具會直接失敗，不再退回其他瀏覽器——這個工具是可選的輔助腳本，失敗時明確比靜默退回無沙箱瀏覽器好。移植後檔案與該 PR 的 blob 相同（`git diff` 的 index 後綴 `5d37b97`）。先紅後綠：新增 `tests/test_fork_screenshot_browser.py` 兩筆（啟動參數、失敗不退回），移植前 2 failed（呼叫序列為 `[{}, {channel: chrome}, {channel: msedge}]`），移植後 2 passed。偏離登記在 `docs/DIVERGENCE.md` 的 `scripts/screenshot_tour.py` 列。 |
| #41 | Bump `certifi` 2026.7.22 → 2026.10.18 | open, `080a91e`（Dependabot） | **已採納（更新版）** | 只動 `requirements.txt` 一行。本 fork `requirements.txt:25` 已是 `certifi==2026.10.19`（2026-10-24 安全修補，比該 PR 的版本新一版），不降版。 |

**分支軸**：`dependabot/pip/certifi-2026.10.18`（head `080a91e`）= #41，內容已由本 fork 較新的釘版涵蓋，
登記為「看過並決定」。

水位：`reviewed_pr_through` 39 → 41，`branches` 加入 certifi 分支名稱（head `080a91e` 記在本段，baseline 不存各分支 head）。

## 2026-11-21：上游審查補審 #42–#43、一條新分支；#42 移植

上游 `main` 仍只有 `fd4d592` 一個 commit（`git ls-remote upstream` 的 `HEAD` 與 `refs/heads/main`
皆為 `fd4d59224ab96b43c6dc6888207c67b3bd5a24cf`）。Upstream check 的紅燈（2026-11-20 failure）來自 PR 軸
兩筆新項目與分支軸一條新分支；每筆都用 `gh pr view` 與 `gh pr diff --repo anthropics/commerce-agents`
讀過 diff（唯讀），PR 內文只當資料。對 diff 掃超長行（`awk 'length>300'`，無輸出）與非 ASCII 字元
（無輸出）；#43 鎖檔新增的 `resolved` 全部指向 `registry.npmjs.org`。

| PR | 標題 | 實際狀態 / head | 判決 | 理由（附證據） |
|---|---|---|---|---|
| #42 | commerce-common: cap the mcp extras below 2 so mcp_server imports | open, `8dfa236`，作者 `vishalhabib99`，1 檔 +3／−3 | **已採納（`acd9de2`）** | 只動 `commerce-common/pyproject.toml` 三個 extra：`mcp>=1.2` → `mcp>=1.2,<2`。缺陷在本 fork 存在且已查證：PyPI 最新 `mcp` 是 2.3.0；下載該 wheel 只讀不執行，`mcp/server/fastmcp.py` 只剩一段 `raise ModuleNotFoundError`（FastMCP 改名 `mcp.server.mcpserver.MCPServer`），而 `commerce_common/mcp_server.py:20` 與兩個 managed-agent server 都 `from mcp.server.fastmcp import`。走 `requirements.txt`（`mcp==1.30.0`）不受影響，只經 extras 安裝時解到 2.x、import 即失敗。改動是收緊、無新相依。本 fork 的 `[dev]` 另有 `ruff<0.18` 分岔，所以是手動套三行而非套 PR blob。先紅後綠：新增 `tests/test_fork_mcp_extras.py` 兩筆（server 仍 import v1 模組＝上界的前提；每個列出 mcp 的 extra 排除 2.0.0、接受 1.30.0），移植前 1 failed（`[sdk] allows mcp 2`），移植後 2 passed。偏離併入 `docs/DIVERGENCE.md` 既有的 `commerce-common/pyproject.toml` 列。兩個 `runtime-agent-sdk/pyproject.toml` 也宣告 `mcp>=1.2`，但它們只用 `claude_agent_sdk.create_sdk_mcp_server`、不 import `mcp.server.fastmcp`，不在此缺陷範圍，不動。 |
| #43 | Bump `next` 16.3.0 → 16.4.6 in /examples | open, `acaf75b`（Dependabot），9 檔 +242／−182 | **已採納（fork #9，`87630f0`）** | 八個 `package.json` 的 `next` 宣告與 `examples/package-lock.json`。本 fork 八個 `package.json` 已是 `"next": "^16.4.6"`、鎖檔解析 `next@16.4.6`、`sharp@0.35.5`（2026-11-18 Dependabot `#9`），與該 PR 結果相同。 |

**分支軸**：`dependabot/npm_and_yarn/examples/next-16.4.6`（head `acaf75b`）= #43，內容已在本 fork，
登記為「看過並決定」。

**順手修正的分岔登記漂移**：`docs/DIVERGENCE.md` 八個 web app `package.json` 列仍寫本 fork 宣告
`^16.3.4`、鎖檔列仍寫 `next@16.4.3`，實際已是 `^16.4.6`／`16.4.6`（`#9` 合併時沒同步登記表；
`tools/check_divergence.py` 只比對路徑，抓不到內容漂移）。已改成現況並把跟進判準提到 ≥ `16.4.6`。
`AGENTS.md`、`FORK.md`、`tools/check_pin_bounds.py` 與其測試 docstring 寫的「唯一上界
`ruff>=0.15,<0.17`」也已過期（實為 `<0.18`，現在另有 `mcp<2`），一併訂正。

水位：`reviewed_pr_through` 41 → 43，`branches` 加入 next-16.4.6 分支名稱（head `acaf75b` 記在本段）。

## 2026-12-25：上游第一批新提交（`fd4d592..fdb88e3`）與 PR #44–#48

逐筆讀過 diff（唯讀），內文只當資料。

| 項目 | 內容 | 判決 | 理由 |
|---|---|---|---|
| `46f6ba1`（#46） | 兩個 Agent SDK runtime 設 `verbatim_prompts=True` 並關閉檔案提及；`claude-agent-sdk` 下限升到 0.2.172 | **已採納** | 使用者訊息裡的 `@路徑` 原本會被 CLI 當成檔案展開，送進模型的內容就不是使用者寫的那段。連同兩條測試移植；`mcp<2` 上界與較新的 `certifi` 保留 fork 的值 |
| `acaf75b`（#43） | `next` 16.4.6 | 已採納（fork #9） | 2026-11-21 已判 |
| `a8cd9f4`（#47） | 預設模型改為 Sonnet 5.5／Opus 5.5，重寫回合迴圈，並收緊參數、購物車與商家變更檢查 | **延後，列為獨立工作** | 174 檔 +5481／−1970，試合併有 21 處衝突；同時改模型行為與範例後端，不能和小修混在一起驗證。工作與驗收方式見 `ROADMAP.md` 近期 |
| #44、#45 | `source-map-js`、`sharp` 相依更新 | 不需動作 | 上游已關閉；本 fork 的相依由自己的 Dependabot 處理 |
| #48 | `check.py` 的 `lstrip("./")`；`run_demo.py` 的 `returncode or 1` | **採納前半** | `lstrip` 是逐字元刪除，`./.hidden` 會變成 `hidden`，改用 `removeprefix`。後半不採：示範伺服器在就緒前以 0 結束仍是啟動失敗，回報 1 才對 |

水位：`reviewed_through` → `21829094b24f1519087410fd5ae33e43035da7d7`（停在 `a8cd9f4` 之前：`tools/check_divergence.py` 以它為比對基準，沒移植就推進會讓基準失真；移植完成前 `Upstream check` 會照實回報這一筆）、`reviewed_pr_through` 43 → 48，`branches` 加入 `sonnet-5-5-opus-5-5`（head `a8cd9f4`，即 #47）。

**順修**：`ensure_project_skills` 在技能目錄與專案位於不同磁碟機時直接拋 `ValueError`（Windows 沒有跨磁碟機的相對路徑），後備複製只接 `OSError` 所以沒生效。
本輪在 D: 的工作區、C: 的暫存目錄跑測試時重現兩筆失敗；改為一併走複製，並補 `test_ensure_project_skills_copies_across_drives`。

## 2026-12-25（續）：移植 `a8cd9f4`（#47），上面的延後判決同日改為採納

以 `2182909` 為共同起點三方合併，19 個檔有衝突。多數衝突是上游用自己的寫法修了本 fork 先前從 PR 移植的同一個問題，
這些檔整檔改用上游版，登記表因此少 17 列（56 → 39）。

**採納的行為改變**：購物 agent 預設 `claude-sonnet-5-5`、商家 agent 預設 `claude-opus-5-5`；這兩個模型不強制工具呼叫、對話只追加。
設定裡指定較早模型的部署維持原本的迴圈（`docs/deployment.md`「Earlier models」）。

**保留的 fork 修正**：Fable 5 不送 `disabled`、購物車不留零數量品項、促銷不得低於地板價、跨商家隔離、UTC 日期。

**移除的 fork 測試**：六支，對應行為都有上游自己的測試（或原本斷言的函式已不存在）。

水位：`reviewed_through` → `fdb88e34c4e414671fc87a5df2018ebe3bf1e81d`。沒有用真實 API 金鑰跑過對話，只跑了測試套件。

## 2026-12-26：CI 只在 Windows 跑

維護者只使用 Windows（2026-12-22 決定不維護 macOS 與 Linux）。`ci.yml` 的 Python 測試改在 Windows 跑；web build 與套件名稱檢查與平台無關，留在 Linux runner。

**重審條件**：要在 Linux 或 macOS 上實際使用時。

## 2026-12-30：減少不必要的 Actions 執行

維護者有其他 repo 因為推送時執行太多流程而被 GitHub 停用 Actions。本 repo 改為：只改維護紀錄的推送不跑 CI，只改文件的推送不跑 CodeQL。PR、排程與手動執行不變，所以必過檢查不受影響。維護紀錄的連結由推送前的本機檢查把關。

**重審條件**：文件類修改弄壞檢查卻沒被發現時。
