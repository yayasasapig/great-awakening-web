# Great Awakening 互動百科網頁 — 設計規範 (SPEC.md)

**版本：** 1.0  
**更新日期：** 2026-04-25  
**負責角色：** Design Manager  
**目的：** 為「陰謀論思維導圖」互動百科網頁建立統一的視覺與互動設計標準，供 Developer 直接採用。

---

## 1. 概述與設計理念

### 1.1 項目定位
- **類型：** 互動式百科網頁（探索型工具）
- **核心功能：** 以高清思維導圖為中心，用戶可 zoom/pan 探索，並點擊節點查看客觀解釋
- **目標受眾：** 研究者（需要深度）+ 普通大眾（需要易讀）
- **設計口吻：** 好奇但中立 — 探索而不擁護，陳述而不說服

### 1.2 設計原則
1. **地圖優先** — 思維導圖是絕對核心，所有 UI 只做支援不搶眼
2. **資訊純淨** — 避免裝飾性設計干擾資訊獲取
3. **中立表達** — 色彩/標籤系統需精確反映內容狀態
4. **多層次深度** — Hover 窺豹、點擊詳解、連結深究
5. **快速負載** — 大圖配懒加載 + 適度壓缩

---

## 2. 色彩系統

### 2.1 主色調
| 用途 | 色值 | 備註 |
|------|------|------|
| 地圖背景 | `#F4A5A5` / `#E8918A` | 保留原圖 salmon/pink 風格 |
| 頁面背景 | `#1A1A2E` | 深色襯托地圖突出 |
| 頁面背景（_light mode） | `#FAF7F5` | 可選淺色模式 |
| 次要背景 | `#16213E` | 側邊欄、卡片背景 |
| 強調背景 | `#0F3460` | 高亮區域 |

### 2.2 文字色彩
| 用途 | 色值 |
|------|------|
| 主要文字 | `#FFFFFF`（深色模式下）/ `#1A1A2E`（淺色） |
| 次要文字 | `#B0B0B0` |
| 連結文字 | `#5DA9E9` |
| 禁用/失效 | `#666666` |

### 2.3 事實狀態標籤色（非常重要！）
| 狀態 | 標籤背景色 | 標籤文字色 | 建議使用場景 |
|------|-----------|-----------|-------------|
| 🟢 **已確認 / Verified** | `#2ECC71` | `#FFFFFF` | 歷史事件、已驗證公開資料 |
| 🟡 **部分屬實 / Partially True** | `#F1C40F` | `#1A1A2E` | 有爭議但有部分證據 |
| 🟠 **未經證實 / Unverified** | `#E67E22` | `#FFFFFF` | 陰謀論、未獲獨立證實 |
| 🔴 **虛假資訊 / Disproven** | `#E74C3C` | `#FFFFFF` | 已被事實核查否定 |
| ⚪ **爭議中 / Disputed** | `#95A5A6` | `#FFFFFF` | 學術界有分歧 |

### 2.4 地圖視覺元素色彩（保留原圖特色）
| 元素 | 原圖色彩 | 用途 |
|------|---------|------|
| 正面實體 | `#4A90D9` (藍) | Blue Avians, Light Beings, Solar Warden |
| 負面實體 | `#C0392B` (紅) | Dark Fleet, Reptilians, Draco |
| 太陽/覺醒主題 | `#F39C12` (黃/金) | Great Solar Flash, Enlightenment |
| 核心樞紐 | `#E74C3C` / `#E67E22` (橙紅) | Central nodes |
| 地理/陰謀 | `#8E44AD` (紫) | Cabal, Deep State |

### 2.5 系統狀態色
| 用途 | 色值 |
|------|------|
| 成功 | `#2ECC71` |
| 警告 | `#F39C12` |
| 錯誤 | `#E74C3C` |
| 資訊 | `#3498DB` |

---

## 3. 字體系統

### 3.1 英文主字體
| 用途 | 字體 | 備註 |
|------|------|------|
| 標題 H1 | `Inter`, 700 weight | 清晰無襯線，現代理性 |
| 標題 H2-H4 | `Inter`, 600 weight | |
| 內文 | `Inter`, 400 weight | |
| 標籤/Tag | `Inter`, 500 weight, 小寫 | |
| 強調/關鍵字 | `Inter`, 600 weight, italic | |

### 3.2 中文字體建議
| 用途 | 字體 | 備註 |
|------|------|------|
| 標題 | `Noto Sans TC`, 700 weight | Google Fonts 開源 |
| 內文 | `Noto Sans TC`, 400 weight | 支援正體/簡體 |
| 備用 | `PingFang TC`, `Microsoft JhengHei` | 系統原生 |

### 3.3 大小層級
| 元素 | 尺寸 | 行高 |
|------|------|------|
| H1 頁面標題 | 28px / 1.75rem | 1.3 |
| H2 區塊標題 | 22px / 1.375rem | 1.4 |
| H3 卡片標題 | 18px / 1.125rem | 1.4 |
| H4 小標題 | 16px / 1rem | 1.4 |
| 內文 | 15px / 0.9375rem | 1.6 |
| 標籤文字 | 12px / 0.75rem | 1.4 |
| 註腳/版權 | 12px / 0.75rem | 1.5 |

### 3.4 字重使用規範
- 700 — 主要標題、數據大字
- 600 — 副標題、強調
- 500 — 標籤、按鈕
- 400 — 內文（正常）
- 300 — 裝飾性文字

---

## 4. 版面設計

### 4.1 整體佈局（桌面版）
```
┌─────────────────────────────────────────────────────────────┐
│  Header: Logo + 搜尋框 + 主題切換 + 關於                      │
├───────────┬─────────────────────────────────────────────────┤
│           │                                                  │
│  Left     │                                                  │
│  Sidebar  │              地圖展示區                          │
│  (280px)  │              (flex: 1)                          │
│           │                                                  │
│  9大      │         Leaflet.js 地圖容器                      │
│  類別     │         (可 zoom/pan)                            │
│  導航     │                                                  │
│           │                                                  │
│  摺疊/    │                                                  │
│  展開     │                                                  │
│           │                                                  │
├───────────┴─────────────────────────────────────────────────┤
│  Footer: 版權 + 資料來源說明 + 免責聲明                        │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 地圖展示區（核心區域）
- **比例：** 16:9 區域（最小 1280x720 視圖）
- **最大尺寸：** 佔據剩餘全部空間 (`flex: 1`)
- **地圖來源：** 單一高解析圖片作為 `L.imageOverlay`
- **預設縮放：** Fit-to-container，允許 1x - 5x zoom
- **支援操作：** 拖拽平移、滾輪縮放、雙擊縮放、觸控捏合

### 4.3 左側導航列（9大類別）
每個類別為可摺疊區塊，預設全部展開：

| 編號 | 類別名稱 | 圖標 | 預設顏色 |
|------|---------|------|---------|
| 1 | Core Themes（核心主題） | ☀️ | `#F39C12` |
| 2 | Secret Space Program（秘密太空計劃） | 🚀 | `#4A90D9` |
| 3 | Alien Civilizations（外星文明） | 👽 | `#8E44AD` |
| 4 | Political Organizations（政治組織） | 🏛️ | `#C0392B` |
| 5 | Geographic Secrets（地理秘密） | 🌍 | `#27AE60` |
| 6 | Spiritual & Religious（靈性與宗教） | 🔮 | `#E67E22` |
| 7 | Technology & Theories（科技與理論） | ⚙️ | `#3498DB` |
| 8 | Key People & Groups（關鍵人物與團體） | 👤 | `#1ABC9C` |
| 9 | Interconnections（相互連結） | 🔗 | `#9B59B6` |

**設計細節：**
- 寬度：280px（桌面）/ 100% 漢堡式（移動）
- 高度：100vh，內部滾動
- Hover 效果：背景淡化 + 文字高亮
- 點擊類別：地圖自動平移至該類別區域

### 4.4 響應式 Breakpoint

| 斷點 | 寬度 | 佈局變化 |
|------|------|---------|
| Mobile | < 768px | 左側欄隱藏，改為漢堡選單；地圖全屏；底部固定類別快捷鍵 |
| Tablet | 768px - 1024px | 左側欄縮至 200px，可摺疊；地圖優先 |
| Desktop | 1024px - 1440px | 完整左側欄 280px；標準地圖 |
| Large | > 1440px | 左側欄 320px；地圖更大；可容納更多細節 |

### 4.5 移動端特別設計
- **漢堡選單：** 點擊展開側邊欄覆蓋層
- **底部快捷欄：** 9個類別圓形快捷鍵（60px 直徑），點擊快速跳轉
- **手勢支援：** 雙指縮放、雙擊放大、長按標記位置

---

## 5. 組件設計

### 5.1 導航卡片（左側欄類別卡片）
```css
/* Default State */
.card {
  background: #16213E;
  border-radius: 8px;
  padding: 12px 16px;
  margin-bottom: 8px;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  gap: 12px;
}

/* Hover State */
.card:hover {
  background: #0F3460;
  transform: translateX(4px);
  box-shadow: 0 2px 8px rgba(0,0,0,0.3);
}

/* Active/Selected State */
.card.active {
  background: #0F3460;
  border-left: 3px solid var(--category-color);
}
```

### 5.2 Popup / Modal（節點詳情彈窗）
**觸發條件：** 點擊地圖節點

**結構：**
```
┌────────────────────────────────────┐
│ [狀態標籤]          [關閉 X]        │
├────────────────────────────────────┤
│ 節點標題（主標題）                   │
│ 英文副標題（如有）                  │
├────────────────────────────────────┤
│ [圖片（如有）]                      │
├────────────────────────────────────┤
│ 內容正文                            │
│                                    │
├────────────────────────────────────┤
│ 相關節點標籤（可點擊）               │
├────────────────────────────────────┤
│ 資料來源（external links）          │
├────────────────────────────────────┤
│ 事實核查連結                        │
└────────────────────────────────────┘
```

**樣式：**
- 寬度：480px（桌面）/ 90vw（移動）
- 最大高度：80vh，內部滾動
- 背景：`#1A1A2E`，圓角 12px
- 遮罩：`rgba(0,0,0,0.7)`
- 動畫：見第6節

### 5.3 事實狀態標籤
```css
.badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 4px 10px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 500;
}

/* 狀態變化 */
.badge.verified   { background: #2ECC71; color: #fff; }
.badge.partial   { background: #F1C40F; color: #1A1A2E; }
.badge.unverified { background: #E67E22; color: #fff; }
.badge.disproven  { background: #E74C3C; color: #fff; }
.badge.disputed   { background: #95A5A6; color: #fff; }
```

### 5.4 搜尋框
```css
.search-container {
  position: relative;
  width: 100%;
  max-width: 400px;
}

.search-input {
  width: 100%;
  padding: 10px 16px 10px 40px;
  border-radius: 24px;
  border: 1px solid #0F3460;
  background: #16213E;
  color: #fff;
  font-size: 14px;
  transition: border-color 0.2s;
}

.search-input:focus {
  outline: none;
  border-color: #5DA9E9;
  box-shadow: 0 0 0 3px rgba(93,169,233,0.2);
}

.search-icon {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  color: #B0B0B0;
}

/* 搜尋建議下拉 */
.search-results {
  position: absolute;
  top: calc(100% + 8px);
  left: 0;
  right: 0;
  background: #1A1A2E;
  border-radius: 12px;
  box-shadow: 0 8px 24px rgba(0,0,0,0.4);
  max-height: 320px;
  overflow-y: auto;
  z-index: 1000;
}
```

### 5.5 按鈕
```css
.btn-primary {
  background: #5DA9E9;
  color: #fff;
  border: none;
  border-radius: 8px;
  padding: 10px 20px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-primary:hover { background: #4A90D9; }

.btn-secondary {
  background: transparent;
  color: #B0B0B0;
  border: 1px solid #B0B0B0;
  border-radius: 8px;
  padding: 10px 20px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-secondary:hover {
  color: #fff;
  border-color: #fff;
}
```

---

## 6. 動效設計

### 6.1 地圖 Zoom/Pan 效果
| 參數 | 值 | 說明 |
|------|---|------|
| `maxZoom` | 5 | 最大5倍zoom |
| `minZoom` | 1 | 原始尺寸 |
| `zoomControl` | true（右上角） | 桌面顯示 |
| `scrollWheelZoom` | true | 支援 |
| `doubleClickZoom` | true | 雙擊放大 |
| 動畫時長 | 300ms | 縮放/平移過渡 |
| 動畫緩動 | `cubic-bezier(0.25, 0.46, 0.45, 0.94)` | |

```javascript
// Leaflet 地圖初始化建議
const map = L.map('map-container', {
  center: [0, 0],
  zoom: 1,
  maxZoom: 5,
  minZoom: 1,
  zoomControl: true,
  scrollWheelZoom: true,
  doubleClickZoom: true,
  inertia: true,
  inertiaDeceleration: 2000,
  easeLinearity: 0.5
});
```

### 6.2 Popup 進入/退出動畫
**進入動畫（fade + scale）：**
```css
.modal-enter {
  opacity: 0;
  transform: scale(0.9) translateY(20px);
}

.modal-enter-active {
  opacity: 1;
  transform: scale(1) translateY(0);
  transition: opacity 250ms ease-out, transform 250ms ease-out;
}
```

**退出動畫（fade + scale down）：**
```css
.modal-exit {
  opacity: 1;
  transform: scale(1) translateY(0);
}

.modal-exit-active {
  opacity: 0;
  transform: scale(0.95) translateY(10px);
  transition: opacity 200ms ease-in, transform 200ms ease-in;
}
```

### 6.3 導航 Hover 效果
```css
.sidebar-item {
  transition: all 0.2s ease;
}

/* Hover: 輕微右移 + 背景變亮 */
.sidebar-item:hover {
  background: rgba(15, 52, 96, 0.6);
  transform: translateX(4px);
}

/* Active: 左側邊框高亮 */
.sidebar-item.active {
  border-left: 3px solid var(--accent-color);
  background: rgba(15, 52, 96, 0.8);
}

/* 圖標動效 */
.sidebar-item:hover .icon {
  transform: scale(1.1);
  transition: transform 0.2s;
}
```

### 6.4 其他微互動
| 觸發 | 效果 | 時長 |
|------|------|------|
| 按鈕點擊 | scale(0.95) → scale(1) | 150ms |
| 標籤 Hover | 輕微上浮 shadow | 200ms |
| 連結 Hover | 下劃線動畫（width 0→100%） | 250ms |
| 載入中 | 骨架屏 pulse 動畫 | 1.5s loop |
| 滾動 Reveal | fadeInUp（內容區塊） | 400ms |

---

## 7. 技術實現考慮

### 7.1 Leaflet.js 地圖設定
```javascript
// 圖層設定
const imgBounds = [[-height/2, -width/2], [height/2, width/2]];

// 單一高解析圖片疊加層（推薦）
L.imageOverlay('assets/great_awakening_map_hires.jpg', imgBounds, {
  maxZoom: 5,
  minZoom: 1,
  noWrap: true,
  attribution: '© Great Awakening Map'
}).addTo(map);

// 自定義 Marker 點位
// 為每個主要節點添加可點擊區域（熱區）
L.polygon(nodes.coordinates, {
  color: 'transparent',
  fillColor: 'transparent',
  fillOpacity: 0
}).bindPopup(content);
```

### 7.2 效能優化（大圖片處理）
| 技術 | 說明 |
|------|------|
| **圖片金字塔** | 製作多解析度版本 (1x, 2x, 4x)，按需加載 |
| **懒加載** | 可視範圍內的熱區才加載互動資訊 |
| **WebP 格式** | 轉換為 WebP（可獲 30% 檔案縮小） |
| **交錯式載入** | 先顯示低解析版本，再置換高解析 |
| **記憶體管理** | 限制最大同時渲染 marker 數量（<100） |
| **Canvas 渲染** | 考慮用 Canvas 替代 DOM 渲染大量節點 |

### 7.3 響應式 Breakpoint（CSS）
```css
/* Mobile first */
.sidebar { display: none; }
.map-container { width: 100%; }

/* Tablet */
@media (min-width: 768px) {
  .sidebar { width: 200px; display: block; }
  .map-container { width: calc(100% - 200px); }
}

/* Desktop */
@media (min-width: 1024px) {
  .sidebar { width: 280px; }
  .map-container { width: calc(100% - 280px); }
}

/* Large */
@media (min-width: 1440px) {
  .sidebar { width: 320px; }
}
```

### 7.4 瀏覽器支援
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- 移動端 Safari / Chrome

### 7.5 無障礙考量
- 所有互動元素需 `:focus` 可見
- Modal 需支援 `Escape` 關閉
- 色彩對比度 WCAG AA 等級
- 圖像需有 `alt` 文字說明
- 鍵盤導航支援

---

## 8. 頁面結構總覽

```
index.html
├── Header
│   ├── Logo (左)
│   ├── Search Bar (中)
│   └── Controls (右: 主題切換 / 關於)
├── Main Container
│   ├── Sidebar (左)
│   │   ├── 9 Category Blocks (可摺疊)
│   │   └── Category Items
│   └── Map Area (右)
│       └── Leaflet Container
├── Node Detail Modal (覆蓋層)
└── Footer
    ├── 免責聲明
    └── 版權信息
```

---

## 9. 顏色速查表

```
Primary Background:    #1A1A2E  (深藍黑)
Secondary Background:  #16213E  (深藍)
Accent Background:     #0F3460  (中藍)

Text Primary:          #FFFFFF
Text Secondary:        #B0B0B0
Link:                  #5DA9E9

Map Background (原圖): #F4A5A5  (salmon)
Map Highlight:         #E67E22  (橙)
Positive Entities:     #4A90D9  (藍)
Negative Entities:     #C0392B  (紅)
Enlightenment:         #F39C12  (金)

Badge Verified:        #2ECC71  (綠)
Badge Partial:         #F1C40F  (黃)
Badge Unverified:      #E67E22  (橙)
Badge Disproven:       #E74C3C  (紅)
Badge Disputed:        #95A5A6  (灰)
```

---

## 10. 測試檢查清單

- [ ] 桌面視圖下地圖正常顯示（1280px+）
- [ ] 平板視圖下地圖 + 側邊欄正常
- [ ] 移動端漢堡選單正常
- [ ] Zoom in/out 功能正常（1x-5x）
- [ ] Pan/拖拽功能正常
- [ ] 點擊節點彈出 Popup
- [ ] 關閉 Popup 功能正常（X / 點擊遮罩 / ESC）
- [ ] 搜尋框可正常搜尋
- [ ] 狀態標籤色彩正確顯示
- [ ] 深色模式切換正常
- [ ] 動畫流暢無卡頓
- [ ] Lighthouse Performance > 80

---

*本規範為設計經理出品，供 Developer 直接引用。如有疑問請與 Design Manager 確認。*