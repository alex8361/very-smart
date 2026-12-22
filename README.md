# 🦊 VerySmart 狐狸骰子

## ▶️ 線上玩：https://alex8361.github.io/very-smart/

在瀏覽器裡玩的彩色骰子劃記桌遊，1–4 人。

## 玩法模式

- **本機開局**：每個座位可選真人（同一台裝置輪流玩）或電腦（簡單／普通／困難），自由混搭。
- **線上真人房間**：房主建立房間，把 5 碼房間代碼或邀請連結給朋友；朋友在不同裝置加入，各自操作自己的計分表。線上座位也可以混搭電腦與房主裝置上的真人。玩家斷線時自動改由電腦接手，遊戲不中斷。
- **單人模式**：1 人時進行 6 輪，輪流當行動玩家與其他玩家（擲 6 顆、最小 3 顆上銀盤），結尾依官方單人評級表給評語。

## 完整規則實作

- 行動玩家擲 6 顆選 1 顆，比所選小的骰子進銀盤，共選 3 顆；其他玩家各從銀盤選 1 顆（銀盤全不能填時可改選行動玩家的骰子）。
- 黃／藍／綠／橘／紫五區劃記規則、白色萬用骰、藍色＝藍＋白總和。
- 所有獎勵位置與連鎖：X 獎勵、橘／紫數字獎勵、狐狸（每隻等於最低分區）、重擲、+1 額外骰、每輪開始獎勵（第 4 輪黑 X／黑 6 二選一）。
- 輪數依人數：4 人 4 輪、3 人 5 輪、1–2 人 6 輪；同分時以單一顏色區最高分決勝。
- 電腦玩家會評估填法價值、獎勵連鎖、銀盤送給對手的價值（困難），並決定重擲與 +1 的使用時機。

## 技術

單一 `index.html`（HTML/CSS/JS），GitHub Pages 靜態託管，無後端。
線上多人用 [PeerJS](https://peerjs.com/) WebRTC P2P：房主瀏覽器是權威端，客人送出操作、房主驗證後廣播完整遊戲狀態。

本機測試：直接用瀏覽器打開 `index.html` 即可（線上房間需要網路載入 PeerJS 與連線）。

## 免責聲明 / Disclaimer

本站為非官方粉絲自製、非營利的免費小遊戲，靈感來自 Wolfgang Warsch 設計的骰子桌遊
《Ganz schön clever》，與 Schmidt Spiele、Stronghold Games、新天鵝堡等原出版商無任何關係，
亦未獲其背書。喜歡這個玩法，請支持正版桌遊與官方 App。

Unofficial, non-commercial fan-made game inspired by Wolfgang Warsch's "Ganz schön clever".
Not affiliated with or endorsed by Schmidt Spiele, Stronghold Games, or any original publisher.
Please support the official board game and app.

## 授權 / License

本 repo 的原創程式碼以 [MIT License](LICENSE) 授權。MIT 授權僅涵蓋本專案的原創程式碼，
不授予原桌遊名稱、美術、計分表設計或其他第三方智慧財產的任何權利。

The original source code in this repository is licensed under the [MIT License](LICENSE).
That license covers only this project's original code; it does not grant any rights to the
original board game's name, artwork, scoresheet design, or other third-party intellectual property.
