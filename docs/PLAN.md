# Pinky Jump 獨立計畫（開發事項，2026-11-30）

長期目標：獨立 app、可公開發布、有自己的使用者帳號與成績。**不再掛在 LinFamily（LF）底下**：repo、Cloudflare Pages、Firebase 都獨立。
每次開發前先看這份，確認做的事有朝這個方向走。

## 已確認
- LF Firebase 已發布的 #26 rules：和 main 比只多了「房間/信令可選填 `expireAt`（3 小時內）」。現有程式不寫 expireAt，照樣通過 → **無害，不用改回**。

## 建議路線
| 部分 | 放哪 | 理由 |
|---|---|---|
| 程式 | 新 repo `DX04L/PinkyJump`，**複製檔案、不帶 LF 歷史** | LF 歷史與 `pinky-online.js` 有超級用戶個資，公開前不能帶過去 |
| 網站 + API | 新 Cloudflare Pages 專案 `pinky-jump` + Functions | 沿用 PR #24 的 `functions/api/pinky-jump/scores.js` |
| 排行榜/成績 | D1 `pinky-jump`（綁定 `PINKY_DB`），改綁到新 Pages 專案 | 讀多寫少，D1 便宜、不吃 Firestore 額度 |
| 帳號登入 | **新 Firebase 專案** 的 Firebase Auth（Google 登入 + 訪客匿名） | 免費、穩、公開發布可用；Function 驗 ID token 寫 D1 |
| 手機配對/WebRTC 信令 | 同一個新 Firebase 專案的 Firestore（只放 rooms，開 TTL on `expireAt`） | 現有程式幾乎不用改；Durable Objects 要另開 Worker、重寫，等量大再說 |
| 超級用戶 | Function 環境變數（admin email/uid 清單） | 不再借 LF 的 `isSuper()` 規則，也不寫死在前端 |

## 清單（依順序）
- [x] 1. Henry：建好 repo `DX04L/PinkyJump`（2026-11-30，維持 public，Henry 的規定）
- [x] 2. Claude：（第一版已推上 main；暫時仍連 LF Firebase，等第 3 步換掉）搬程式（不帶歷史）、拿掉寫死的 email、併入 #24（D1 排行榜）與 #26（少寫入 + expireAt）
- [ ] 3. Henry：建 Firebase 專案 `pinky-jump`（開 Auth：Google+匿名；Firestore；`pinky_jump_rooms` 與 `rtc` 開 TTL `expireAt`），把 web config 給 Claude
- [ ] 4. Henry：建 Cloudflare Pages 專案 `pinky-jump` 連新 repo，綁 D1 `PINKY_DB`，設 admin 環境變數
- [ ] 5. Claude：寫新 Firebase rules（只有 rooms）+ 一次性匯入頁：從 LF Firestore 讀兩個榜 → 寫 D1（舊成績標成 legacy，之後可讓玩家認領）
- [ ] 6. 一起測：電腦+手機配對、登記分數、排行榜
- [ ] 7. LF 清理：`games/pinky-jump/` 改成導向新網址、App 格子連結改新站、刪 LF rules 裡 `pinky_jump_*` 段、刪 LF 的 pinky 集合、LF Pages 拿掉 `PINKY_DB`。`functions/api/pinky.js` 是聊天室小幫手，與遊戲無關，**保留**
- [ ] 8. 關閉 LF PR #24、#26（程式已搬到新 repo）
- [ ] 9. 公開前：自有網域、隱私權政策/使用條款、刪除帳號功能、防刷節流

## 注意
- repo 一律 public：任何提交都不能有 email、密鑰、token（Firebase web config 可以放）。
- 資料現在很少，越早搬越省事。
- 搬完前別再在 LF 改 Pinky Jump，改動都進新 repo。
