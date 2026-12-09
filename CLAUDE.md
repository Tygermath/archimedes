# 測量阿基米德（Archimedes）

依「115-1 Curiosity Sparks G7-05」設計稿製作的互動課堂 app：用水的體積量立方體、長方體與阿基米德公仔。

- 線上：<https://tygermath.github.io/archimedes/>
- repo：`Tygermath/archimedes`（公開，GitHub Pages）
- 結構：單一 `index.html`，無建置；Three.js r128 由 CDN 載入。設計稿 `.docx` 在本資料夾但不進 git。
- 語言：中文（預設）/ English / Français，`?lang=zh|en|fr`，選擇記在 localStorage `archimedes-lang`。
- 進度與數學作文存在 localStorage（只在該裝置）。
- Mission 答對的回饋顯示在任務卡最上方的 `#mDone`（「✓ Mission 1:正確!…」，標出是哪一題），答案欄下的 `#mFb` 只放目前這題的錯誤提示，避免看起來像下一題的回應。
- 抓取物件：放開時物體從放開的高度鉛直掉落（等加速，`y0+60t²`，用 `#ghost` 畫動畫）；在容器上方放開就掉進容器，其他地方落在放開的 x（範圍是舞台 SVG 實際可見的左右邊界，用 `getScreenCTM` 換算；落點會壓到容器或水槽時，推到較近且放得下的一側；寫回 `OBJ[k].x`，重新整理才回到初始位置）。
- Act 2 水流：點水龍頭（`#valve`）或水槽排水閥（`#drain`）是開關：點一次打開並顯示流速滑桿，再點一次關閉（0–100，流量 = 150×(v/100)² cm³/s，滑到 0 也是關閉）；打開期間滑桿一直顯示，兩個可以同時打開；水龍頭開著時，排水閥在沒水時也能開、水排光也不會自動關（只有水龍頭關著時才會）；沒有鑰匙、瓢子工具。
- 三視圖：按工具後滑鼠變成立方體圖示（`#cub`，`body.pick3`），移到待測物或容器上會振動，點一下才開視窗。視窗裡的視角按鈕排法同 `cube-water-app`：兩欄固定 140px（俯視、鳥瞰〔虛線框〕／正視、右視），「回到初始位置」單獨一列，視窗最大化時也不放大，留在左下。容器的 3D 標籤不顯示容器高，改顯示放入物體的高度（`立方體高 6 cm`）。容器的標籤（`callout()`/`place()`）每一幀依畫面上容器的左右邊界擺在容器外，不和容器重疊：水位在左、箭頭指向水面左緣；物體高在右、箭頭指向物體頂面中心；底面積在容器正下方；放不下時標籤最多縮到 55%。「拖曳旋轉」提示放在 3D 畫面左上角，避免擋到底面積標籤。阿基米德公仔頭頂（12 cm）有紅點（`depthFunc:AlwaysDepth`，不被頭髮擋住，但會被前方的水面染色，所以淹過頭頂時紅點會變暗）。水體只畫外壁、水面、底面與物體的空位（`waterMesh()`），內部沒有分層的水平面，水面顏色才會一致；空位的內壁與台階面（`userData.hg`）只在勾選「隱藏放入水中的物體」（`#vHide`）時顯示，該選項只藏物體、不藏容器，水會留下物體形狀的空位。測量限制：皮尺、放大鏡只能在三視圖視窗的正視圖、俯視圖、右視圖使用（狀態 `MV`，`canMeasure()`）；舞台是鳥瞰畫法，已經拿掉舞台上的皮尺和放大鏡。沒開三視圖或在鳥瞰圖時，工具變灰（`.off`），點了會提醒切換視角；拖曳旋轉、勾自動旋轉或關視窗時，工具自動收起（`syncMeasure()`）。3D 物體平時只有淡灰輪廓，紅色邊線（`redM`/`dashM`）只在三視圖視窗裡拖曳皮尺時出現。
- 沒有分頁選單，換頁全靠進度圓點：標題下方（獨立一列，提示框往右展開）有 9 個進度圓點（`#prog`，`renderProg()`，由 `renderMission()` 一起呼叫）：0 Story（故事播完，`S.done.story`）、1–5 為 Mission 1–5（`S.done.m1`…）、6 換浴缸（Act 3 Q2 答對，`S.a3.q2`）、7 Eureka!（Imagination 與 Chanting 都上傳，`S.done.im`，見下方 Eureka 頁）、8 回到原題（獨立頁 `#back`，兩題都對，`S.done.eu`）。灰色為未通過、金色發亮為通過，圓點間短線跟著變色；滑鼠移上或鍵盤聚焦時顯示關卡名稱（`data-tip`，靠右對齊往左展開）。關卡鎖定：只有第一個未通過的關卡與它前面的關卡能打開（`isOpen()`、`firstOpen()`），後面的圓點加 `.lock`（變淡、無 `data-go`、提示「🔒 通過前面的關卡才能打開」）；直接打網址 hash 進鎖住的頁面會被 `show()` 導到第一個未通過的關卡。Mission 圓點帶 `data-m`，點了設 `vM` 回到該 Mission（`curMission()` 先看 `vM`，否則是第一個未完成的）；重答已通過的 Mission 只顯示答對、不再 `conquer`；攻克時 `vM` 歸零。點圓點（或聚焦後按 Enter／空白鍵）會換頁（`data-go`）：Story→故事、Mission 1–5→測量、換浴缸→Act 3、Eureka!→Eureka 頁、回到原題→`#back`；目前所在的關卡圓點有白色外圈（測量頁標在目前的 Mission）。第一個未通過的圓點（`.next`）一直脈動發光。攻克關卡時呼叫 `conquer(k,delay)`：延遲一下（讓學生看到答對回饋，Mission 2.2 秒、換浴缸 3.2 秒等）後回到首頁（故事頁 `act1`），圓點下方顯示「<關卡名> 攻克!」（`#cele`；全部通過時為「全部關卡都攻克了!」），從攻克的圓點放煙火（`fireworks()`，全螢幕 `canvas#fw`，`prefers-reduced-motion` 時不放），下一個節點顯示固定提示「點這裡進入下一關」（`.hint`、`data-hint`）；點任何 `data-go` 換頁就收起提示與字樣。故事頁標題為「Story」（三語都不翻譯），只有「播放」按鈕，沒有前往測量頁的按鈕（要用進度圓點換頁）。
- Eureka 頁（`.app.half`，Imagination 與 Chanting 卡各佔一半）：按鈕只有「Animation」與「Image」（不翻譯）。Animation（`aFrame(t)`，約 17.5 秒，按一次播一個週期，起點與終點都是阿基米德坐在空容器裡）：加水到淹過頭 → 阿基米德像沙雕崩解成沙（900 顆沙粒 `GR`，依原本高度配對到底部高 2.5 的沙圓柱，含橢圓頂面與底面）→ 時光倒轉沙子聚回阿基米德 → 水退去。動畫中不標 H、h，也不顯示任何說明文字，讓學生自己體會（Image 下方的說明文字 `#capI` 已依使用者要求刪除）。容器不畫刻度。Chanting 標題（`h2.ctitle`）與 Imagination 同風格（金色 900 22px）；口訣全黑，在 Eureka 頁時由 `writeMantra()` 模擬寫字一筆一筆寫出（每筆用 `stroke-dashoffset` 動畫，速度依筆畫長度；2026-12-09 依要求加快為 2 倍），寫完停 2.5 秒再從頭重寫（不斷循環，離開頁面就停；`prefers-reduced-motion` 時直接顯示全文）。中文用 hanzi-writer-data（`cdn.jsdelivr.net/npm/hanzi-writer-data@2.0/<字>.json`，Make Me a Hanzi 資料，Arphic Public License）的真實筆順：筆畫外框當 clipPath，中線（medians）粗筆描出；抓不到資料時改顯示純文字。英、法文與「=」「+」用 `GL` 表裡自訂的單線手寫字形（新增文字若有表裡沒有的字母，要補字形）。盡量一行寫完，太寬時縮小，縮到每單位小於 2.6px 才在「+」後換行。Image（`hand()`，viewBox 上方留空避免被 Imagination 標題擋住）在空白紙上用藍色手繪筆畫一筆一畫畫出：先畫左邊水中的阿基米德，再畫右邊兩層的圓柱（標 h、H、b），下方寫「水 = (H − h) · b」「沙 = h · b」，最後才上色。「回到原題」題目卡（容器也不畫刻度）是獨立頁 `#back`。
- Eureka 通關（2026-12-09 起，看完動畫或 Image 不再自動通關）：Imagination 卡下方「通關」卡可「拍照/上傳照片」（`#imFile`）或「開啟繪圖板」（`<dialog id="pad">`：4 色筆、細筆/粗筆/橡皮擦、復原、清除、存檔〔下載 PNG〕、上傳），上傳的圖縮到長邊 1000px 存 JPEG 到 localStorage `archimedes-v1-im`，設 `S.done.imI`。Chanting 卡下方可錄音（MediaRecorder，最長 30 秒、太短〔<1.5 秒〕要重錄），錄好可試聽再上傳（存 `archimedes-v1-chant`，設 `S.done.imC`）；瀏覽器支援 SpeechRecognition 時同步顯示「聽到:」的文字（只顯示，不比對內容）。兩者都完成才 `passIm()` 攻克 Eureka!。Claude 的瀏覽器面板擋麥克風，測錄音要在頁面裡用 AudioContext 假造 `getUserMedia`。
- Act 2 版面：工具箱（`.kit`）放在舞台（`.stage`）內右上角，工具直排；待測物（`#pick`）在舞台左上角，標題與三個按鈕上下直排。舞台的 `.stage svg` 規則會套到工具箱圖示，所以另有 `.stage .tlid svg` 把圖示尺寸固定。Act 3 的工具箱同樣放在舞台內右上角。
- Act 3（換浴缸）：兩個浴缸不畫刻度（`ticks:false`），上方用金色虛線圖例註明「阿基米德頭頂的高度為 12 cm」，右邊浴缸的 12 cm 虛線保留。舞台下方不放說明文字，也沒有答對後的 Eureka 卡片（已依使用者要求刪除）。Q2「所需的水量為何?」下方依序是：沙漏與 5 分鐘倒數（`DUR=300`，離開 Act 3 或分頁隱藏時暫停，到 0 顯示「時間到」）、4 個提示（剩 4、3、2、1 分鐘時亮出，未亮出的顯示虛線框與出現時間）、(1) 答案（含「倒倒看」）、(2) 說明理由或算式 + 「數學文字編輯器」按鈕（切換 `#pEd`，`ed3`；Act 3 時隱藏編輯器自己的上傳列）、(3) 上傳答案與理由（`#q2Chk`：答案與理由都要有，理由存進作文牆 `(1) 答案\n(2) 理由`；答對清空編輯器並倒水，答錯顯示原因、可重新上傳或按「看詳解」顯示 `#q2Sol`）。
- Mission 頁右側不放任務清單（`#mList`）與觀測紀錄（已依使用者要求刪除；`S.log` 仍保留在記憶體中）。
- 匯出與老師檢視（作品只存在學生裝置，沒有伺服器）：標題列「匯出作品」（`#expBtn`）問座號姓名（記在 `archimedes-v1-name`）後下載 `archimedes-<姓名>-<月日>.json`（`myWork()`：`app:'archimedes'`、done、a3、essays、im、chant）。「老師檢視」是獨立頁 `#teacher`（不在進度圓點、不受鎖定）：可一次開多個學生檔，依姓名排序，每人顯示關卡完成標籤、手繪圖、錄音（含「聽到:」文字）、數學作文；「看這台裝置的作品」顯示本機資料。學生交檔的方式（Classroom 等）由老師自訂。
- 預覽：`.claude/launch.json` 的 `archimedes`（port 8791）。

## 維護
- 在本資料夾 commit/push（`main`），GitHub Pages 會自動更新。
- 改完先在瀏覽器實際打開確認，再推送。
- 舞台 SVG（`#sc2`）在水流動時每一幀都由 `renderStage()` 用 `innerHTML` 重建，真人點擊（按下到放開約 0.1 秒）中途元素會被換掉，`click` 不會觸發。舞台上可點的東西（水龍頭、排水閥等）一律用 `pointerdown`，不要用 `click`。
- 測試舞台互動不能只用 `dispatchEvent(click)` 或瞬間點擊（Claude 的瀏覽器面板 rAF 被降到每秒幾幀，測不出來）；要在 `#s2` 加 capture 的 `pointerdown` 掛鉤，按下時先重建 `#sc2`，再用真的滑鼠點擊驗證。
- 三語 app：新增或修改任何顯示文字，中、英、法三種都要一起改。

## 待辦
- （目前沒有）
