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

## A second real project

[ir-sim](https://github.com/hanruihua/ir-sim) is an open-source robot navigation simulator. I wrote 31 driving scenarios before reading what any of its updates changed, then scanned 484 commits in about 2.5 minutes.

One April 2026 update stood out. After it, robots that can move in any direction never reached their goals when swapping places, and six of them collided. The project fixed it four months later.

| Step | Faultline's result |
|---|---|
| Find the commit | [`a993bad`](https://github.com/hanruihua/ir-sim/commit/a993bad), after running 6 of 83 |
| Find the place | 3 of 23 changed files, which only work as a group |
| Prove the [official fix](https://github.com/hanruihua/ir-sim/commit/7b06c2d) | 4 problems before, 0 after |

The project's fix note describes the same cause. My first version found this commit but could not name the files, so I added a step that finds the smallest group of changes to blame. Only this one real bug has needed that step so far.

## Planted bugs in a simulated hospital delivery robot

19 different bugs, each hidden in 10 random project histories:

| Check | Result |
|---|---|
| Bad updates blocked | 180 of 190 |
| False alarms on harmless updates | 0 of 160 |
| Right commit, of those blocked | 180 of 180 |
| Right layer, of those blocked | 172 of 180 |

## Robots that never behave the same way twice

Judging by one run each would have blocked *identical* software 183 times out of 200. So Faultline can also run each version many times, test anything suspicious again on fresh runs, and double-check the commit it blames. If the evidence is not clear, it says "not sure".

Simulated delivery robot with random starting positions, walking speeds, sensor noise and braking. 20 different bugs, each hidden in 10 project histories not used for tuning, 20 runs per version:

| Check | Result |
|---|---|
| Bad updates blocked | 187 of 200 |
| False alarms on harmless updates | 0 of 160 |
| Right commit, when it named one | 186 of 186 |
| Right layer, when it named one | 176 of 186 |
| Bad code accepted as a fix | 0 of 186 |

Rare failures need more runs. How often it blocked a bug that only appears on some trips:

| Robot fails on | 20 runs | 60 runs |
|---|---|---|
| 1 trip in 4 | 10 of 10 | 10 of 10 |
| 1 trip in 10 | 2 of 10 | 10 of 10 |
| 1 trip in 20 | 0 of 10 | 9 of 10 |
| 1 trip in 50 | 0 of 10 | 0 of 10 |

With varied starting conditions, it also found the same commits in HighwayEnv and ir-sim again, and proved both official fixes.

## Limits

- **The HighwayEnv bug was already known.** I chose it by reading the issue first. The tool was not given the answer, but the scenarios were written knowing it. The ir-sim bug was found by scanning, but the project had already fixed it.
- **Simulators only.** Nothing here has run on a real robot or vehicle.
- **Robots that vary need hundreds of runs per search.** ir-sim took 23 minutes in simulation. On real hardware this would be slow, so simulators and test rigs come first.
- **I designed the random variation.** A real robot's will be different, and may drift over a day, which Faultline does not handle.
- **Very rare failures are missed**, as the table above shows.
- **It cannot tell a mistake from a deliberate change.** A person decides that.
- **It only sees what its scenarios test.** One planted bug was never caught because no scenario covered it.
- **Bugs split across two layers** are usually blamed on only one.
- **The planted bugs, scenarios and tool have the same author.** The 190 trials repeat 19 bugs.
- **Each new project needs its own test adapter.**

**Built with:** Rust and Git, with Claude Code. Small Python scripts run the software being tested.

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

### 第二個真實專案

[ir-sim](https://github.com/hanruihua/ir-sim) 是開源的機器人導航模擬器。我在閱讀它的任何更新內容之前，先寫好 31 個行駛情境，再用大約 2.5 分鐘掃描 484 個 commit。

2026 年 4 月的一個更新特別突出：更新之後，能朝任意方向移動的機器人在互換位置時永遠到不了目標，六台同時移動時還會相撞。專案在四個月後修正了這個問題。

| 步驟 | Faultline 的結果 |
|---|---|
| 找出 commit | [`a993bad`](https://github.com/hanruihua/ir-sim/commit/a993bad)，83 個中只跑了 6 個 |
| 找出位置 | 23 個更動檔案中的 3 個，這些更動必須一起才能運作 |
| 證明[官方修正](https://github.com/hanruihua/ir-sim/commit/7b06c2d)有效 | 修正前 4 個問題，修正後 0 個 |

專案的修正說明描述了相同的原因。我的第一版找到了這個 commit，卻無法指出是哪些檔案，所以我加了一個步驟，找出應該負責的最小一組更動。到目前為止，只有這一個真實錯誤用到這個步驟。

### 在模擬的醫院送貨機器人中植入錯誤

19 種錯誤，每種藏進 10 份隨機產生的專案歷史：

| 檢查項目 | 結果 |
|---|---|
| 攔下有問題的更新 | 190 次中 180 次 |
| 對無害更新的誤報 | 160 次中 0 次 |
| 攔下後找對 commit | 180 次中 180 次 |
| 攔下後找對軟體層 | 180 次中 172 次 |

### 每次行為都不同的機器人

如果每個版本只跑一次就下判斷，*完全相同*的軟體在 200 次中會被錯誤攔下 183 次。因此 Faultline 也可以讓每個版本跑很多次，對可疑的結果用全新的執行再測一次，並再次確認它指出的 commit。證據不夠清楚時，它會回答「不確定」。

模擬的送貨機器人，起始位置、行人速度、感測器雜訊和煞車力道都會隨機變化。20 種錯誤，每種藏進 10 份未用於調整的專案歷史，每個版本跑 20 次：

| 檢查項目 | 結果 |
|---|---|
| 攔下有問題的更新 | 200 次中 187 次 |
| 對無害更新的誤報 | 160 次中 0 次 |
| 指出 commit 時，找對的次數 | 186 次中 186 次 |
| 指出 commit 時，找對軟體層的次數 | 186 次中 176 次 |
| 把有問題的程式誤認為已修正 | 186 次中 0 次 |

罕見的故障需要更多次執行。對於只在部分行程出現的錯誤，攔下的次數如下：

| 機器人故障頻率 | 跑 20 次 | 跑 60 次 |
|---|---|---|
| 每 4 趟 1 次 | 10 次中 10 次 | 10 次中 10 次 |
| 每 10 趟 1 次 | 10 次中 2 次 | 10 次中 10 次 |
| 每 20 趟 1 次 | 10 次中 0 次 | 10 次中 9 次 |
| 每 50 趟 1 次 | 10 次中 0 次 | 10 次中 0 次 |

在起始條件隨機變化的情況下，它也再次找到 HighwayEnv 和 ir-sim 的相同 commit，並證明兩個官方修正都有效。

### 限制

- **HighwayEnv 的錯誤是已知的。** 我先讀了 issue 才選它。工具沒有拿到答案，但撰寫情境時我已經知道答案。ir-sim 的錯誤是掃描找到的，但專案早已修正。
- **只在模擬器中測試過**，沒有在真實的機器人或車輛上執行。
- **行為會變化的機器人，每次搜尋需要數百次執行。** ir-sim 在模擬中花了 23 分鐘。在真實硬體上會很慢，所以較適合先用於模擬器和測試台。
- **隨機變化是我自己設計的。** 真實機器人的變化會不同，也可能在一天之中逐漸偏移，Faultline 無法處理這種情況。
- **非常罕見的故障會漏掉**，如上表所示。
- **無法分辨錯誤和刻意的改變**，這要由人來判斷。
- **只能發現情境有測到的問題。** 有一種植入的錯誤從未被抓到，因為沒有情境涵蓋它。
- **橫跨兩個軟體層的錯誤**，通常只會指出其中一層。
- **植入的錯誤、情境和工具都出自同一位作者。** 190 次測試是 19 種錯誤的重複。
- **每個新專案都需要專屬的測試轉接程式。**

**使用技術：** Rust 與 Git，並使用 Claude Code 開發。受測軟體由小型 Python 腳本執行。
