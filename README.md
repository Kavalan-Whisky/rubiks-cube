# 魔術方塊 3D Rubik's Cube

CSS 3D 渲染的 3×3 魔術方塊，單一 `index.html`、純前端、零外部相依（無 CDN）。

## 功能

- 完整 cubie 狀態模型：26 個小方塊各記錄三維座標與貼紙朝向，轉動為整數座標旋轉，無浮點誤差
- 轉動 U D L R F B（含 ′ 逆時針與 2 雙轉）＋ x y z 整顆旋轉：按鈕、鍵盤（Shift = ′）、快速滑動手勢（上／下半部左右滑、上下滑）
- 拖曳旋轉視角、重置視角；2D 展開圖同步顯示六面
- 隨機打亂（20 步、避免同面連轉）、復原一步（undo）、重置、步數計數（HTM）、計時器（打亂後第一步開始、復原停表）、復原偵測與慶祝訊息
- 新手層先法教學面板：底層十字 → 底層角塊 → 中層邊塊 → 頂層十字 → OLL（Sune）→ PLL（T-Perm／U-Perm），每步附說明與常用公式，可一鍵套用公式序列
- 「示範自動還原」：倒轉打亂與之後所有已記錄步驟，逐步動畫還原，頁面已明確標示為示範、非通用解法器

## 核心邏輯

`window.__app` 暴露純函式供測試：`createSolved / applyMove / applySequence / parseSequence / invertSequence / faceGrid / isSolved / randomScramble` 與遊戲狀態操作 `cubeScramble / cubeApply / cubeUndo / demoSolveSteps / cubeDemoSolve`。核心性質：任一轉動接其逆操作 = 恆等、右手公式（sexy move）做 6 次 = 恆等、打亂後套用逆序 = 復原。

## 免責聲明

非營利教育／娛樂用途的互動模擬，與 Rubik's® 品牌及任何官方產品無關；公式為魔術方塊社群通用記法，教學內容為簡化整理，競速與正式學習請參考專業教材。成績僅在本頁顯示，不會上傳。
