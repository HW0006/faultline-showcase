# Faultline: find the update that silently broke a robot

**English** | [繁體中文](#繁體中文)

Robot software changes every day. Sometimes a harmless-looking update makes the robot less safe, and nobody notices for weeks. Faultline:

1. **Catches** it, by running the old and new versions through the same scenarios
2. **Finds the commit** that caused it
3. **Finds the place**, down to the layer, file or line
4. **Proves the fix**: the failing scenario must pass and nothing else may break
5. **Saves a replay test**, so the same bug can be caught if it returns

This page is a summary. The code is in a private repository. **I'm happy to walk through it live.**

## See how it works

![Animation in four steps: two versions of a simulated car approach a stopped car and only the newer one crashes; a search tests 7 of 164 updates to find the cause; one line in one of 27 files is singled out; the official fix passes all 13 scenarios.](faultline-demo.gif)

The car positions, search steps and results are recorded from real runs on the bug described below. The pauses are added so you can follow along. The two code lines shown are from HighwayEnv, not from Faultline.

## A real bug in a real project

[HighwayEnv](https://github.com/Farama-Foundation/HighwayEnv) is an open-source driving simulator. In April 2020, a cleanup commit called "Drop Python 2.7 support" changed 27 files. One shortened line made simulated cars stop braking for traffic. It was reported 20 days later ([issue 65](https://github.com/Farama-Foundation/HighwayEnv/issues/65)).

| Step | Faultline's result, in about 50 seconds |
|---|---|
| Catch | The car hit the one ahead in 12 of 13 scenarios |
| Find the commit | The same commit the author named, after running 7 of 164 |
| Find the place | 1 of 27 files, line 83, the line the official fix changed |
| Prove the official fix | 12 failures before, 0 after |

## Planted bugs in a simulated hospital delivery robot

19 different bugs, each hidden in 10 random project histories:

| Check | Result |
|---|---|
| Bad updates blocked | 180 of 190 |
| False alarms on harmless updates | 0 of 160 |
| Right commit, of those blocked | 180 of 180 |
| Right layer, of those blocked | 172 of 180 |

## Limits

- **The real bug was already known.** I chose it by reading the issue first. The tool was not given the answer, but the scenarios were written knowing it.
- **Simulators only.** Nothing here has run on a real robot or vehicle.
- **It only sees what its scenarios test.** One planted bug was never caught because no scenario covered it.
- **Bugs split across two layers** are usually blamed on only one.
- **The planted bugs, scenarios and tool have the same author.** The 190 trials repeat 19 bugs.
- **Each new project needs its own test adapter.**

**Built with:** Python and Git, with Claude Code.

---

## 繁體中文

機器人軟體天天更新。有時候，一個看似無害的更新會讓機器人變得比較不安全，卻好幾週都沒有人發現。Faultline 會：

1. **攔下問題**：讓新舊版本跑同一組情境
2. **找出是哪個 commit** 造成的
3. **找出位置**：精確到軟體層、檔案或某一行
4. **證明修正有效**：失敗的情境必須通過，而且不能弄壞其他東西
5. **存成重播測試**：同樣的錯誤再出現時就能抓到

本頁是摘要，程式碼放在私人儲存庫。**我很樂意現場示範說明。**

### 看看它如何運作

![四個步驟的動畫：兩個版本的模擬車輛駛向一輛停住的車，只有新版本撞上；從 164 個更新中測試 7 個，找出原因；在 27 個檔案中指出其中一行；官方修正通過全部 13 個情境。](faultline-demo.gif)

車輛位置、搜尋步驟和結果，都錄自下方這個真實錯誤的實際執行；停頓是為了方便觀看而加上的。畫面中的兩行程式碼來自 HighwayEnv，不是 Faultline 的程式碼。

### 真實專案中的真實錯誤

[HighwayEnv](https://github.com/Farama-Foundation/HighwayEnv) 是開源的駕駛模擬器。2020 年 4 月，一個名為「Drop Python 2.7 support」的整理型 commit 改了 27 個檔案，其中一行被縮短後，模擬車輛不再為前車煞車。20 天後才有人回報（[issue 65](https://github.com/Farama-Foundation/HighwayEnv/issues/65)）。

| 步驟 | Faultline 的結果（約 50 秒） |
|---|---|
| 攔下問題 | 13 個情境中有 12 個撞上前車 |
| 找出 commit | 與作者指出的相同，164 個中只跑了 7 個 |
| 找出位置 | 27 個檔案中的 1 個，第 83 行，正是官方修正的那一行 |
| 證明官方修正有效 | 修正前 12 個失敗，修正後 0 個 |

### 在模擬的醫院送貨機器人中植入錯誤

19 種錯誤，每種藏進 10 份隨機產生的專案歷史：

| 檢查項目 | 結果 |
|---|---|
| 攔下有問題的更新 | 190 次中 180 次 |
| 對無害更新的誤報 | 160 次中 0 次 |
| 攔下後找對 commit | 180 次中 180 次 |
| 攔下後找對軟體層 | 180 次中 172 次 |

### 限制

- **這個真實錯誤是已知的。** 我先讀了 issue 才選它。工具沒有拿到答案，但撰寫情境時我已經知道答案。
- **只在模擬器中測試過**，沒有在真實的機器人或車輛上執行。
- **只能發現情境有測到的問題。** 有一種植入的錯誤從未被抓到，因為沒有情境涵蓋它。
- **橫跨兩個軟體層的錯誤**，通常只會指出其中一層。
- **植入的錯誤、情境和工具都出自同一位作者。** 190 次測試是 19 種錯誤的重複。
- **每個新專案都需要專屬的測試轉接程式。**

**使用技術：** Python 與 Git，並使用 Claude Code 開發。
