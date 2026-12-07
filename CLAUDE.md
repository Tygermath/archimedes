# 測量阿基米德（Archimedes）

依「115-1 Curiosity Sparks G7-05」設計稿製作的互動課堂 app：用水的體積量立方體、長方體與阿基米德公仔。

- 線上：<https://tygermath.github.io/archimedes/>
- repo：`Tygermath/archimedes`（公開，GitHub Pages）
- 結構：單一 `index.html`，無建置；Three.js r128 由 CDN 載入。設計稿 `.docx` 在本資料夾但不進 git。
- 語言：中文（預設）/ English / Français，`?lang=zh|en|fr`，選擇記在 localStorage `archimedes-lang`。
- 進度與數學作文存在 localStorage（只在該裝置）。
- Mission 答對的回饋顯示在任務卡最上方的 `#mDone`（「✓ Mission 1:正確!…」，標出是哪一題），答案欄下的 `#mFb` 只放目前這題的錯誤提示，避免看起來像下一題的回應。
- Act 2 水流：點水龍頭（`#valve`）或水槽排水閥（`#drain`）是開關：點一次打開並顯示流速滑桿，再點一次關閉（0–100，流量 = 150×(v/100)² cm³/s，滑到 0 也是關閉）；打開期間滑桿一直顯示，兩個可以同時打開；水龍頭開著時，排水閥在沒水時也能開、水排光也不會自動關（只有水龍頭關著時才會）；沒有鑰匙、瓢子工具。
- 三視圖：按工具後滑鼠變成立方體圖示（`#cub`，`body.pick3`），移到待測物或容器上會振動，點一下才開視窗。視窗裡的視角按鈕排法同 `cube-water-app`：兩欄固定 140px（俯視、鳥瞰〔虛線框〕／正視、右視），「回到初始位置」單獨一列，視窗最大化時也不放大，留在左下。容器的 3D 標籤不顯示容器高，改顯示放入物體的高度（`立方體高 6 cm`，標在頂面高度）；勾選「隱藏放入水中的物體」（`#vHide`）只藏物體、不藏容器，水會留下物體形狀的空位。測量限制：皮尺、放大鏡只能在三視圖視窗的正視圖、俯視圖、右視圖使用（狀態 `MV`，`canMeasure()`）；舞台是鳥瞰畫法，已經拿掉舞台上的皮尺和放大鏡。沒開三視圖或在鳥瞰圖時，工具變灰（`.off`），點了會提醒切換視角；拖曳旋轉、勾自動旋轉或關視窗時，工具自動收起（`syncMeasure()`）。3D 物體平時只有淡灰輪廓，紅色邊線（`redM`/`dashM`）只在三視圖視窗裡拖曳皮尺時出現。
- 預覽：`.claude/launch.json` 的 `archimedes`（port 8791）。

## 維護
- 在本資料夾 commit/push（`main`），GitHub Pages 會自動更新。
- 改完先在瀏覽器實際打開確認，再推送。
- 舞台 SVG（`#sc2`）在水流動時每一幀都由 `renderStage()` 用 `innerHTML` 重建，真人點擊（按下到放開約 0.1 秒）中途元素會被換掉，`click` 不會觸發。舞台上可點的東西（水龍頭、排水閥等）一律用 `pointerdown`，不要用 `click`。
- 測試舞台互動不能只用 `dispatchEvent(click)` 或瞬間點擊（Claude 的瀏覽器面板 rAF 被降到每秒幾幀，測不出來）；要在 `#s2` 加 capture 的 `pointerdown` 掛鉤，按下時先重建 `#sc2`，再用真的滑鼠點擊驗證。
- 三語 app：新增或修改任何顯示文字，中、英、法三種都要一起改。

## 待辦
- （目前沒有）
