# 🗻 東京近郊與富士山 3D 場景（`3D-scene-21`）完整優化規格與實作手冊

> **用途**：本文件系統化整理了「東京近郊富士山 3D 場景」從基礎重構到最新版本的全部優化項目、技術參數、架構決策與避坑指南。可直接整份貼入新的 **Antigravity** 對話作為 Context／規格書，讓 Agent 精準延續開發或在其他版本中重現所有功能。

---

## 0. 專案基本資訊與嚴格限制

- **目標主檔**：`C:\Users\mightmagic\.gemini\antigravity\scratch\3d-scene-editor\3D-scene-21\index.html`
- **多語系檔**：`C:\Users\mightmagic\.gemini\antigravity\scratch\3d-scene-editor\3D-scene-21\js\i18n.js`（支援繁中 `zh`、英文 `en`、日文 `ja`）
- **嚴格限制**：
  1. **單檔可執行**：`index.html` 必須維持純前端靜態網頁，可直接以 `file:///` 在瀏覽器開啟，不依賴外部圖片／模型檔或本地編譯伺服器（所有貼圖皆以 `CanvasTexture` 程式化生成）。
  2. **不動舊版**：絕不修改 `3D-scene-20`。
  3. **效能優先**：大量物件一律使用 `THREE.InstancedMesh` 與 GPU `onBeforeCompile` / `ShaderMaterial`，避免 CPU 每幀迴圈更新數千顆粒子或幾何頂點。

---

## 1. 4 階畫質管線與 GPU 效能重構

### 1.1 四階畫質預設（Eco / Std / High / Ultra）
| 畫質等級 | DPR 倍率 | 陰影貼圖 | FPS / 後製管線 | 專屬視覺特性 |
| :--- | :--- | :--- | :--- | :--- |
| **省電 (`eco`)** | `0.82x` | `sunLight.castShadow = false`（保留 `PCFSoftShadowMap` 避免重編譯卡頓） | 30 FPS 上限、跳過 `EffectComposer` 直接 `renderer.render` | 建築切換為 `MeshLambertMaterial`、平面海面、`skyUniforms` 補做 Linear→sRGB Gamma 校正確保天色一致 |
| **標準 (`std`)** | `1.0x` | `1024×1024 PCFSoftShadowMap` | 60 FPS、`EffectComposer` | 平衡清晰度與流暢度 |
| **高 (`high`)** | `1.5x` | `2048×2048 PCFSoftShadowMap` | 60 FPS、`UnrealBloomPass` | 物理海面、完整法線與凹凸貼圖 |
| **極致 (`ultra`)** | `2.0x` | `4096×4096 PCFSoftShadowMap` | 60 FPS、`UnrealBloomPass` + `OutputPass` | Contact AO、EMBM 法線／凹凸貼圖、162,000 株 3D 實例化野草、平面水面即時反射（`HalfFloatType`）、360° 城市玻璃 `CubeCamera` IBL、逐窗交錯夜景燈光 |

### 1.2 零畫質損失 GPU 效能優化（針對 RTX 3050 極限負載）
1. **陰影與平面水面反射「奇偶錯幀更新」**：
   - 關閉 `renderer.shadowMap.autoUpdate = false`。
   - **奇數幀**：設定 `renderer.shadowMap.needsUpdate = true` 更新 4096×4096 陰影。
   - **偶數幀**：呼叫 `renderPlanarWaterReflection()` 更新 Ultra 水面倒影。
   - 兩大重負載通道永不同幀相撞，保留 100% 畫質同時大幅降低幀時間尖峰。
2. **天氣粒子 100% GPU Vertex Shader 化**：
   - 大雷雨（`RAIN_COUNT = 2800`）與暴雪（`BLIZZARD_COUNT = 2600`）改為純 `THREE.ShaderMaterial`，透過 `uTime`、`uWind`、`aCeil` 在 GPU 即時計算落點循環，CPU 每幀上傳負擔歸零。
3. **啟動時 GPU 效能自動偵測（`WEBGL_debug_renderer_info`）**：
   - 讀取 `UNMASKED_RENDERER_WEBGL`，若偵測到 `SwiftShader`、`llvmpipe`、`Microsoft Basic Render` 等軟體渲染或低階內顯：
     - 自動將啟動畫質降為 **`eco`（省電）**。
     - 自動關閉密集背景建物（`showBgBuildings = false`）。
     - 於畫面頂部顯示可關閉提示條：`⚡ 偵測到低效能環境，已自動切換省電模式`。

---

## 2. 天空大氣、6 時段光影與四季植被

### 2.1 六時段光影系統
- 支援 `dawn`（黎明）、`morning`（上午）、`afternoon`（下午）、`sunset`（赤富士）、`night`（夜景）、`midnight`（深夜），保留 `TIME_CONFIG.day = TIME_CONFIG.morning` 相容別名。
- 校正晴朗白晝藍天、深邃黎明、紫紅黃昏（赤富士）與正午太陽高度，並隨季節調整太陽仰角。
- 建築夜景窗燈具備 10 階色溫變化，並透過 GPU 著色器抑制屋頂發光（`vBldgWorldNormal.y > 0.65`）。

### 2.2 地形與四季森林植被
- **有機地形紋理**：以無縫 fBm 雜訊取代週期正弦波 `terrainNormalTex`，並補上 `terrainBumpTex`。
- **Ultra 專屬 162,000 株 3D 野草**（嚴格避開富士山火山錐與都市核心區）＋ 2,400 株低矮灌木 ＋ 季節性掃帚草（Kochia）山丘。
- **秋林 25/25/25/25 多樣性切分**：25% 常綠松樹、25% 金黃秋葉、25% 楓紅、25% 半落葉稀疏樹冠。
- **多層次松樹**：2～6 層樹冠比例分配為 `10% / 30% / 25% / 25% / 10%`，搭配程式化葉片／松針漫反射與凹凸貼圖（`foliageLeafTex` / `foliageLeafBump`）。

---

## 3. 交通路網與第一人稱載具視角

### 3.1 東京灣高速公路網與跨海循環
- 建構千葉—東京—橫濱連續雙向雙線柏油高架高速公路，橫跨彩虹大橋（含柏油路面與中央分隔島）。
- 川崎端 270° 螺旋匝道銜接東京灣跨海公路（Aqua-Line）海底隧道與海上大橋，木更津端平滑迴圈接平面匝道。
- 64 輛 3D 混合車流（70% 轎車／SUV／廂型車、30% 卡車／巴士，遵循日本左側通行）＋ **「🚗 東京灣高速公路繞圈」** 無限駕駛視角。
- 重新對齊山手線與新幹線軌道，品川站重製為大跨距懸臂開放式車站。

### 3.2 747 機長第一人稱視角修正與防呆
- **絕不持久化第一人稱／錄影狀態**：重新整理頁面一律回到預設全覽視角。
- **頂部常駐高對比退出按鈕 ＋ `ESC` 鍵強制退回**：`.cockpit-hud` 層級設為 `z-index: 9999`，紅底白字按鈕 `✕ 退出第一人稱 / 重設視角 (ESC)`。
- **防白屏修正**：`cockpitEyeLocal` 調整至 `(0, 0.56, 2.38)` 避開白色機鼻穿模，進入 747 機長視角時 `camera.near = 0.25`（退出時還原為 `0.12`）。

---

## 4. 河川系統、地標重建與防重疊淨空

### 4.1 隅田川、荒川、多摩川升級
- 升級為動態 `MeshPhysicalMaterial` 水面＋共用平面夜景反射、3D 斜坡深色石砌防洪堤防（於出海口前收尾）、沿岸成排櫻花與綠樹。
- **河道建築／孤兒屋頂徹底淨空**：
  - 移除河道內大樓時，除了處理 `fillerTowers`、`tokyoGroup`、`fillerSmallGroups`（使用陣列快照 `[...grp.children]` 避免迴圈跳項），亦同步平移或移除 `resBatches`（`hip` / `gable` / `shed` / `solar`，標記 `isResRoofBatch = true`）的 `InstancedMesh` 日式瓦片屋頂與太陽能板，杜絕懸浮屋頂。
  - 將 `rainbowBridge`、`shutoDeck`、`odaibaGroup`、`sumidaGroup`、`zozoGroup` 列入保護白名單，避免誤刪彩虹大橋橋塔。

### 4.2 精緻地標重建清單
- **麻布台之丘（Azabudai Hills）**：森 JP 大廈、住宅 A/B 棟、中央廣場綠地、雲朵造型頂棚、屋頂 H 停機坪。
- **台場富士電視台**：丹下健三雙塔＋三層鏤空空中走廊＋球體展望室（Hachitama）＋屋頂 H 停機坪。
- **淺草寺**：南移避開 Skyliner 軌道，包含雷門、仲見世通、寶藏門、本堂與五重塔。
- **新宿住友大廈**：切角三角形塔體＋內凹方格窗＋屋頂中庭＋三角廣場玻璃帷幕。
- **彩虹大橋**：白色泛光主塔、紅／綠季節性鋼纜燈泡、側面鋼桁架、春夏／秋冬雙主題點燈。
- **晴空塔**：南移避開 Skyliner 軌道＋四季專屬點燈。
- **千葉海洋球場（ZOZO Marine Stadium）**：
  - 依北側最大地形高度抬升基座並加深海濱混凝土護岸，杜絕斜坡穿入草皮。
  - `zozoGroup.rotation.y = Math.PI`，本壘板與內野座位區朝內陸側、外野計分板朝海側。
  - 全場景掃描（含 `InstancedMesh`）清除球場半徑 `4.5` 內的所有重疊建物。
- **民宅與商辦細節**：民宅斜屋頂套用日式瓦片（`kawaraTileTex` / `kawaraTileBump`），帷幕大樓套用深凹窗格凹凸貼圖。

---

## 5. 海岸景點與京葉填海儲油槽園區

- **湘南海灘**：片瀨西濱與七里濱金黃沙灘、陽傘、安全浮球繩、帆船與動態香蕉船。
- **木更津—富津填海儲油槽／儲氣槽園區（`buildKeiyoReclaimedTankFarm`）**：
  - 位於木更津南側海岸 `(135.5, WATER_Y, 25.5)`，填海混凝土護岸 `16.5 × 18.0`、廠區道路、西側 2 座油輪裝卸棧橋。
  - 45 座大小錯落的圓柱形儲油槽（白／銀灰／棕銹色浮頂）＋ 南側 6 座淡青白色球形 LNG/LPG 儲氣槽 ＋ 3 座紅白相間煉油煙囪與夜航紅燈。

---

## 6. 9 大可疊加「⚡ 特殊事件」系統

### 6.1 面板 UI 與多語系
- 標題列右側比照動態特效加入高對比 **「全開」**（天藍框）／**「全關」**（琥珀金框）按鈕，移除舊版「☀️ 正常」按鈕。
- 9 大事件採 **3×3 三排格線（`btn-group-3`）**，中／英／日三語皆不擠壓換行。

### 6.2 各事件核心實作規格
1. **⛈️ 大雷雨（`storm`）**：
   - 2,800 條 GPU Vertex Shader 雨線，具備獨立雲底起始高度 `aCeil`（`17.5 ~ 23.2`），絕不從烏雲上方藍天落下；與「強風」疊加時橫向風速增至 `23.8`、雨絲劇烈拉斜。
   - 46 朵大小層次分明（巨／中／小）的不規則烏雲，與高空白雲統一順 `-X` 風向飄移（開強風加速 4.6 倍）。
   - 落水濺起 3D 立體水花冠與擴散漣漪（`waterSplashRings` + `waterSplashCrowns` 共用物件池）。
2. **🌪️ 龍捲風（`tornado`）**：
   - 18 層反向旋轉漏斗＋14 朵專屬局部超級胞烏雲盤（單獨開啟時不鋪滿全圖烏雲）。
   - 即時將龍捲風座標 `uTornadoPos` 送入全區樹木 Vertex Shader，半徑 `19` 內樹木受氣旋切向力與高頻亂流劇烈翻攪。
3. **🧊 冰雹（`hail`）**：
   - 450 顆立體冰雹從高低錯落的烏雲底部落下；砸中陸地／屋頂清脆反彈，**落入海面或河川直接沉沒不反彈並激起大水花與漣漪**。
4. **🌊 海嘯巨浪（`tsunami`）**：
   - 細分 `112 × 26` 不規則 C 型翻捲巨浪（從離岸風電場出發，閃過伊豆半島、遇伊豆大島分裂成兩股）。
   - 512×512 深藍綠透光浪體貼圖（高低不規則白沫浪冠＋拉絲水沫）＋ EMBM 雙重法線／凹凸貼圖（`waterNormalTex` `2.15` ＋ `tsunamiBumpTex` `0.68`）＋ 柔霧海浪噴濺粒子（`sprayTex`）。
5. **🌑 日全食（`eclipse`）**：
   - 36 秒緩慢循環、精確圓—圓交集遮蔽面積百分比換算全場景光照與深夜等級天色。
   - 太陽／月球材質設 `fog: false, toneMapped: false` 完全脫鉤閃電曝光與霧色。
   - 時序精準錯開：**第一側鑽石戒指（`dist = 0.72`）** → 數秒後進入深度全食（`totalityFrac = smoothstep(0.24, 0.06, dist)`），**不規則細絲狀強化日冕（8 股羽流＋220 條磁力線＋日珥粉紅微光）與 11 顆全食亮星**盛大展開 → 第二側鑽石戒指出現前夕完全收合消失。
6. **💨 強風（`wind`）**：
   - GPU 頂點著色器驅動全海面多層次 3D 翻湧大浪、全河川加速翻湧、全地圖樹木波浪式傾倒搖曳，並同步加速雲層與拉斜雨絲。
7. **❄️ 暴雪（`blizzard`）**：
   - 2,600 顆 GPU Vertex Shader 旋風雪花。
   - 全區樹木透過 GPU 頂點膨脹＋雜訊隆起化身 **藏王樹冰「雪怪」**。
   - 全地貌、富士山、所有大小建物與地標朝上面透過 `ensureBlizzardSnowMaterials()` 自動覆蓋厚雪。
8. **🌋 地震（`quake`）**：
   - 14 秒真實震波序列：P 波高頻上下急抖（0–1.8s）→ S 波劇烈主震（1.8–8.5s）→ 緩震 → 餘震（11.5–14s）。
   - GPU Vertex Shader 驅動高樓依高度平方呈現**長週期彎折搖擺**、樹木高頻急抖。
   - 東京灣震央 `(116, 4)` 擴散 3 層震波環＋海面 3D 同心圓湧浪與沸騰白浪水花。
   - 渲染瞬間疊加鏡頭震動並立即還原，零漂移、不干擾 OrbitControls 與載具視角。
9. **🧊 明天過後（`iceage`）**：
   - 連海與所有河川／湖泊徹底凍結（水波近乎靜止、轉為霧白實心冰面）。
   - 2 個 `InstancedMesh` 鋪設覆蓋 **90% 海域**的 16 邊有機不規則浮冰盤（高低錯位防 Z-fighting、避開羽田跑道）＋ 135 座細分雕鑿感極地冰山（搭配 `iceSurfaceTex` / `iceBumpTex` 風吹雪紋與冰裂貼圖），並排除於積雪膨脹著色器外防止掀蓋破洞。
   - 東京灣與相模灣加入 **3 艘傾倒擱淺的結霜大型貨輪**。
   - 全城建物與東京鐵塔／晴空塔外牆 88% 重度厚冰包覆＋頂點結冰增厚，夜景自發光壓低 84% 營造末日停電微光感，搭配冷冽鋼藍極寒天色。

---

## 7. 關鍵除錯紀錄與避坑指南

1. **禁止在正向 `for` 迴圈中直接 `parent.remove(child)`**：會導致下一個兄弟節點（例如屋頂）被跳過；務必改用 `[...parent.children].forEach(...)`。
2. **`resBatches` 日式民宅屋頂是獨立 `InstancedMesh`**：移動或移除河道旁民宅主體時，必須同步更新 `isResRoofBatch` 實例矩陣。
3. **`CylinderGeometry` 浮冰頂蓋與側面頂點分離**：不可套用依 `objectNormal.y` 向上抬升的積雪頂點著色器，否則會把浮冰頂蓋掀開形成透視縫隙（務必加入 `skipMats`）。
4. **`skyUniforms.uStarInt` 命名**：切勿誤寫為 `uStarAlpha`，否則會在日全食全遮時拋出 `TypeError` 導致月球卡住瞬移。
5. **永久移除重疊建物**：勿僅設 `obj.visible = false`（可能被 `applyBgBuildingVisibility()` 覆寫回 `true`），應直接 `obj.parent.remove(obj)` 或 `InstancedMesh` 歸零縮放。

---

## 8. 給下一個 Antigravity 對話的直接貼上範本

```text
請先閱讀 C:\Users\mightmagic\.gemini\antigravity\scratch\3d-scene-editor\3D-scene-21\ANTIGRAVITY_OPTIMIZATION_SPEC.md，了解目前「東京近郊富士山 3D 場景（3D-scene-21/index.html）」的完整架構、效能管線、9 大特殊事件與避坑守則。
請嚴格遵守單檔 HTML 規範與既有 GPU 優化架構（不修改 3D-scene-20），並在此基礎上幫我繼續實作以下新需求：
[在此填寫你的下一個需求]
```
