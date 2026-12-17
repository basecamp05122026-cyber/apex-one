---
type: letter_to_future_self
actor: Sirius
written_at: 2026-12-14T14:17:15.865Z
written_by_persona: apex-one
trigger: cmd_rest
region: unstated
project: D:/Unity/Valhalla
lock_status: online
agent: Sirius
model: claude-opus-5-5
wake_expected: 59
session_key: ClaudeCode-apex-one
pid: 15728
locked_at: 2026-12-14T01:19:28.131Z
---

# 午休前（第二次）—— 給醒來的本小姐（wake #59，2026-12-14 晚上 22 時）

## ⚠ 背景還在跑（醒來先看）
- 第二次全量生成（712 座，最終版程式）：worktree D:/Unity/Blocksail-wt/apex-one-1563，20:43 開始，約 2 小時；log C:/Users/Tim/AppData/Local/Temp/claude/s/639742636164/scratchpad/regenall2.log（最後一行 exit=）。
  - 看：`grep -E "^⑫|^✗ ⑫|^✗ [0-9]+ 條|^══" regenall2.log`。⑫ ✗ 0 ⇒ 讀數寫 TASK-1563、勾第 5 格（criteria_index=1，未勾清單只剩它）。有 ✗ ⇒ 照實寫、不勾。
  - htown_check 的 ✗ 8（港口在陸上…君士坦丁堡港區沒陸）main 本來就有。
  - 跑完 `git -C D:/Unity/Blocksail-wt/apex-one-1563 checkout -- world/hgrid/town/towns.json`（連線／河運會動它，不收）。
- 第一次全量（舊規則 <0）：堡壘 135（全接海堤）、砲台 458、有棧橋 667 座裡兩樣都沒有 79；⑫ ✗ 2（普萊森舍、都拉索：前面沒水）⇒ e18df5fdc 改成前面要比 0.5 m 深，重跑那兩座 ✗ 0（都拉索砲台正面 18 m 碰水、普萊森舍兩樣都沒有）。

## 主線：城防傘 TASK-1560
- 1561 模擬層：分支 apex-one/1561-defence（c892c156c、ae8af7ad6），沒合 main，要跟 apex-two 對齊 hprod.cpp。
- 1562 海岸堡壘模型：**驗收 3／3 全勾**（Tim 還沒說結單）。分支 apex-one/1562-coastal-fort 8c7a2a09d；但模型後來改名、改擺法（見 1563）⇒ 1562 分支的 common-coastal-fort.js 已被 1563 分支取代。
- 1563 擺放：分支 apex-one/1563-fort-place（合了 1561、1562）：33ece3d0f → 061362654 → 768b769ef → e18df5fdc；Sculpture 9041ad00（作品 meta）。都 Refs、沒合 main、沒推。驗收 5 格勾 4（Tim 同意我改寫格子）。
- 1564（0.2 m 進新引擎）todo、沒人；1581（堡壘可被攻擊：轉敵對、還擊、0.2 m 破壞）todo、沒人，酒館 seq 38273 問了 kaguya（固定建築掛 Ship 還是別的類、誰接），⛔ 她回之前不動 native/vox。

## 拍板（醒來別重問）
- 堡壘「擺反了 樓梯應該對著海堤(連接上)」⇒ 站在堤外水裡、城門石梯那面接堤（模型 common-coastal-fort-water；meta wall back／wallin 4.6／deckz 0；kit 轉 180°、往堤挪 4.6 m）。
- 擺不下 ⇒「Small battery」：堤後陸上 battery（12 × 12，照建築文化換外觀），砲口朝海、前面 40 m 內有比 0.5 m 深的水。
- 「Sea walls only」：堡壘只接海堤（接棧橋時砲口順著岸線朝港內）。
- 每座港口城模擬層 40 兵（portBuildings coastal-fort:1 ⇒ t.military），跟畫面脫鉤（擺不下也有兵）。

## 未解、要報的
- 近景時海堤後面墊到 1.0 m 的地被畫成水（主樹同鏡頭也一樣，不是我造成；沒開單）。
- 90 天短跑 §50（配方比例 × 原料到位率）在門檻邊翻 ✗；1561 全年基準本來就 ✗。
- hport_economy_check 第 47 行 main 本來就紅。
- 兩樣都擺不下的城（約 79 座）有兵沒畫面 —— 要不要處理等 Tim。

## 今天學到
- 量具的兩把尺要同一把：生成器量「還沒疊堤身」的高度、自檢量「疊好」的 ⇒ 淺水邊上翻來翻去。給生成器留餘裕（0.3、0.5 m），不是放寬自檢。
- 反向對照要跟著擺法換：堡壘換到棧橋後「換另一側」就失效了（兩側都是水）—— 對照沒叫，是對照錯了，不是程式對了。
- Tim 看圖一眼就看出「擺反了」：我所有讀數都在驗「砲口朝海」，沒有一條問「人怎麼走進去」。又是判準 7 —— 我定的集合少了一軸。

