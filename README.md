<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>個人小說分集閱讀器</title>
  <!-- 載入 Google Fonts 提升中文字體閱讀體驗，離線時自動回退至系統字體 -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;600;700&family=Noto+Serif+TC:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    /* =====================================================================
       色彩主題與設計變數（溫潤書卷風格）
       ===================================================================== */
    :root {
      --bg-page: #FAF9F6;
      --bg-surface: #FFFFFF;
      --bg-surface-alt: #F2EFE9;
      --bg-hover: #EAE5DC;
      --text-primary: #2C2A29;
      --text-secondary: #68635E;
      --text-muted: #938C85;
      --border-color: #E3DDD3;
      --accent: #4A647D;
      --accent-hover: #3B5268;
      --accent-soft: rgba(74, 100, 125, 0.12);
      --danger: #B84A4A;
      --danger-hover: #9C3A3A;
      --success: #3E7B5A;
      --warning: #B57A2D;
      --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.06);
      --shadow-md: 0 4px 14px rgba(0, 0, 0, 0.09);
      --shadow-lg: 0 12px 32px rgba(0, 0, 0, 0.16);
      --radius-sm: 6px;
      --radius-md: 10px;
      --radius-lg: 14px;
      --font-sans: "Noto Sans TC", -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang TC", "Microsoft JhengHei", sans-serif;
      --font-serif: "Noto Serif TC", "Songti TC", "PMingLiU", Georgia, serif;
      --reader-font-size: 18px;
      --reader-line-height: 1.9;
      --reader-font-family: var(--font-serif);
    }

    body[data-theme="sepia"] {
      --bg-page: #F4ECD8;
      --bg-surface: #FAF4E6;
      --bg-surface-alt: #EAE0C8;
      --bg-hover: #DFD3B6;
      --text-primary: #3D3326;
      --text-secondary: #6B5D4A;
      --text-muted: #92826C;
      --border-color: #D8CBB0;
      --accent: #7A5C3E;
      --accent-hover: #63482E;
      --accent-soft: rgba(122, 92, 62, 0.14);
    }

    body[data-theme="dark"] {
      --bg-page: #1E1E1E;
      --bg-surface: #272727;
      --bg-surface-alt: #303030;
      --bg-hover: #3B3B3B;
      --text-primary: #E0DDD7;
      --text-secondary: #A6A199;
      --text-muted: #7C7770;
      --border-color: #3D3B38;
      --accent: #7A9EB8;
      --accent-hover: #90B2CB;
      --accent-soft: rgba(122, 158, 184, 0.18);
      --danger: #D96B6B;
      --danger-hover: #E58181;
      --success: #5EA67F;
      --warning: #D89B49;
      --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.3);
      --shadow-md: 0 4px 14px rgba(0, 0, 0, 0.4);
      --shadow-lg: 0 12px 32px rgba(0, 0, 0, 0.55);
    }

    /* =====================================================================
       基礎重置與佈局
       ===================================================================== */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      height: 100%;
      background-color: var(--bg-page);
      color: var(--text-primary);
      font-family: var(--font-sans);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    button, input, textarea, select {
      font-family: inherit;
      font-size: inherit;
      color: inherit;
    }

    button {
      cursor: pointer;
      border: none;
      background: none;
    }

    .hidden {
      display: none !important;
    }

    /* 按鈕元件 */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 8px 14px;
      border-radius: var(--radius-sm);
      font-size: 14px;
      font-weight: 500;
      transition: background-color 0.15s, color 0.15s, border-color 0.15s, transform 0.08s;
      border: 1px solid transparent;
      white-space: nowrap;
      user-select: none;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background-color: var(--accent);
      color: #FFFFFF;
    }

    .btn-primary:hover {
      background-color: var(--accent-hover);
    }

    .btn-secondary {
      background-color: var(--bg-surface);
      border-color: var(--border-color);
      color: var(--text-primary);
    }

    .btn-secondary:hover {
      background-color: var(--bg-hover);
    }

    .btn-ghost {
      background-color: transparent;
      color: var(--text-secondary);
    }

    .btn-ghost:hover {
      background-color: var(--bg-hover);
      color: var(--text-primary);
    }

    .btn-danger {
      background-color: var(--danger);
      color: #FFFFFF;
    }

    .btn-danger:hover {
      background-color: var(--danger-hover);
    }

    .btn-danger-outline {
      background-color: transparent;
      border-color: var(--danger);
      color: var(--danger);
    }

    .btn-danger-outline:hover {
      background-color: rgba(184, 74, 74, 0.1);
    }

    .btn-sm {
      padding: 5px 10px;
      font-size: 13px;
    }

    .btn-icon {
      padding: 6px 8px;
      border-radius: var(--radius-sm);
      color: var(--text-secondary);
      transition: background-color 0.15s, color 0.15s;
    }

    .btn-icon:hover {
      background-color: var(--bg-hover);
      color: var(--text-primary);
    }

    /* =====================================================================
       視圖一：書櫃（Bookshelf View）
       ===================================================================== */
    #bookshelfView {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    .shelf-header {
      position: sticky;
      top: 0;
      z-index: 20;
      background-color: var(--bg-surface);
      border-bottom: 1px solid var(--border-color);
      padding: 14px 20px;
      box-shadow: var(--shadow-sm);
    }

    .shelf-header-inner {
      max-width: 1180px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-icon {
      width: 34px;
      height: 34px;
      border-radius: var(--radius-sm);
      background-color: var(--accent);
      color: #FFFFFF;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: var(--font-serif);
      font-weight: 700;
      font-size: 18px;
    }

    .brand-title {
      font-size: 18px;
      font-weight: 700;
      letter-spacing: 0.5px;
    }

    .shelf-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    /* 儲存狀態列 */
    .storage-status-bar {
      background-color: var(--bg-surface-alt);
      border-bottom: 1px solid var(--border-color);
      padding: 8px 20px;
      font-size: 12.5px;
      color: var(--text-secondary);
    }

    .storage-status-inner {
      max-width: 1180px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .status-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .status-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background-color: var(--success);
      flex-shrink: 0;
    }

    .status-dot.syncing {
      background-color: var(--warning);
    }

    .status-dot.error {
      background-color: var(--danger);
    }

    .shelf-main {
      flex: 1;
      max-width: 1180px;
      width: 100%;
      margin: 0 auto;
      padding: 24px 20px 48px;
    }

    .shelf-toolbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 20px;
    }

    .search-box {
      position: relative;
      flex: 1;
      max-width: 340px;
      min-width: 200px;
    }

    .search-input {
      width: 100%;
      padding: 8px 12px 8px 34px;
      background-color: var(--bg-surface);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-sm);
      font-size: 14px;
      outline: none;
      transition: border-color 0.15s;
    }

    .search-input:focus {
      border-color: var(--accent);
    }

    .search-icon {
      position: absolute;
      left: 11px;
      top: 50%;
      transform: translateY(-50%);
      color: var(--text-muted);
      font-size: 14px;
      pointer-events: none;
    }

    .book-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 18px;
    }

    .book-card {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      box-shadow: var(--shadow-sm);
      transition: transform 0.15s, box-shadow 0.15s;
      cursor: pointer;
    }

    .book-card:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-md);
    }

    .book-cover {
      height: 112px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      color: #FFFFFF;
      position: relative;
    }

    .book-cover::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, rgba(0, 0, 0, 0.45), rgba(0, 0, 0, 0.05));
      pointer-events: none;
    }

    .book-cover-title {
      position: relative;
      z-index: 1;
      font-family: var(--font-serif);
      font-size: 19px;
      font-weight: 700;
      line-height: 1.3;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    .book-cover-author {
      position: relative;
      z-index: 1;
      font-size: 12.5px;
      opacity: 0.9;
      margin-top: 4px;
    }

    .book-body {
      padding: 14px 16px 12px;
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .book-meta-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px 14px;
      font-size: 12.5px;
      color: var(--text-secondary);
    }

    .progress-wrap {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .progress-label {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      color: var(--text-secondary);
    }

    .progress-track {
      height: 6px;
      background-color: var(--bg-surface-alt);
      border-radius: 99px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      background-color: var(--accent);
      border-radius: 99px;
      transition: width 0.25s ease;
    }

    .book-last-read {
      font-size: 11.5px;
      color: var(--text-muted);
    }

    .book-footer {
      border-top: 1px solid var(--border-color);
      padding: 8px 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      background-color: var(--bg-surface-alt);
    }

    .empty-state {
      text-align: center;
      padding: 64px 20px;
      background-color: var(--bg-surface);
      border: 1px dashed var(--border-color);
      border-radius: var(--radius-lg);
      color: var(--text-secondary);
    }

    .empty-state h3 {
      font-size: 18px;
      color: var(--text-primary);
      margin-bottom: 8px;
    }

    .empty-state p {
      font-size: 14px;
      margin-bottom: 18px;
    }

    /* =====================================================================
       視圖二：分集閱讀器（Reader View）
       ===================================================================== */
    #readerView {
      height: 100vh;
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }

    .reader-topbar {
      height: 54px;
      flex-shrink: 0;
      background-color: var(--bg-surface);
      border-bottom: 1px solid var(--border-color);
      padding: 0 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      z-index: 30;
    }

    .reader-topbar-left, .reader-topbar-right {
      display: flex;
      align-items: center;
      gap: 6px;
      min-width: 0;
    }

    .reader-book-title {
      font-size: 15px;
      font-weight: 600;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      max-width: 220px;
    }

    .reader-workspace {
      flex: 1;
      display: flex;
      min-height: 0;
      position: relative;
    }

    /* 左側可收合目錄欄 */
    .sidebar {
      width: 290px;
      flex-shrink: 0;
      background-color: var(--bg-surface);
      border-right: 1px solid var(--border-color);
      display: flex;
      flex-direction: column;
      transition: width 0.2s ease, transform 0.2s ease;
      overflow: hidden;
      z-index: 25;
    }

    .sidebar.right {
      border-right: none;
      border-left: 1px solid var(--border-color);
      width: 320px;
    }

    .sidebar.collapsed {
      width: 0;
      border: none;
    }

    .sidebar-header {
      padding: 12px 14px;
      border-bottom: 1px solid var(--border-color);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-shrink: 0;
    }

    .sidebar-title {
      font-size: 14px;
      font-weight: 700;
    }

    .sidebar-controls {
      padding: 10px 12px;
      border-bottom: 1px solid var(--border-color);
      display: flex;
      flex-direction: column;
      gap: 8px;
      flex-shrink: 0;
    }

    .sidebar-btn-row {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
    }

    .sidebar-list {
      flex: 1;
      overflow-y: auto;
      padding: 8px;
    }

    .chapter-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      padding: 9px 10px;
      border-radius: var(--radius-sm);
      cursor: pointer;
      transition: background-color 0.12s;
      margin-bottom: 2px;
    }

    .chapter-item:hover {
      background-color: var(--bg-hover);
    }

    .chapter-item.active {
      background-color: var(--accent-soft);
      color: var(--accent);
      font-weight: 600;
    }

    .chapter-item-main {
      flex: 1;
      min-width: 0;
      display: flex;
      align-items: center;
      gap: 7px;
    }

    .chapter-read-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background-color: var(--border-color);
      flex-shrink: 0;
    }

    .chapter-read-dot.is-read {
      background-color: var(--success);
    }

    .chapter-item-title {
      font-size: 13.5px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .chapter-item-actions {
      display: flex;
      gap: 2px;
      opacity: 0.25;
      transition: opacity 0.15s;
    }

    .chapter-item:hover .chapter-item-actions,
    .chapter-item.active .chapter-item-actions {
      opacity: 1;
    }

    /* 中央閱讀區域 */
    .reader-scroll-area {
      flex: 1;
      overflow-y: auto;
      padding: 36px 24px 96px;
      scroll-behavior: auto;
    }

    .reader-article {
      max-width: 720px;
      margin: 0 auto;
    }

    .reader-chapter-title {
      font-family: var(--font-serif);
      font-size: 26px;
      font-weight: 700;
      margin-bottom: 12px;
      line-height: 1.35;
    }

    .reader-chapter-meta {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 12px;
      font-size: 13px;
      color: var(--text-muted);
      padding-bottom: 20px;
      margin-bottom: 28px;
      border-bottom: 1px solid var(--border-color);
    }

    .reader-content {
      font-family: var(--reader-font-family);
      font-size: var(--reader-font-size);
      line-height: var(--reader-line-height);
      color: var(--text-primary);
      letter-spacing: 0.02em;
    }

    .reader-content p {
      margin-bottom: 1.15em;
      text-align: justify;
    }

    .reader-nav-footer {
      max-width: 720px;
      margin: 48px auto 0;
      padding-top: 24px;
      border-top: 1px solid var(--border-color);
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    /* 右側筆記區 */
    .tabs {
      display: flex;
      border-bottom: 1px solid var(--border-color);
      flex-shrink: 0;
    }

    .tab-btn {
      flex: 1;
      padding: 10px 8px;
      font-size: 13px;
      font-weight: 500;
      color: var(--text-secondary);
      border-bottom: 2px solid transparent;
      transition: color 0.15s, border-color 0.15s;
    }

    .tab-btn.active {
      color: var(--accent);
      border-bottom-color: var(--accent);
      font-weight: 600;
    }

    .note-card {
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-sm);
      padding: 10px 12px;
      margin-bottom: 10px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .note-card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
      font-size: 11.5px;
      color: var(--text-muted);
    }

    .note-tag {
      display: inline-block;
      padding: 2px 7px;
      border-radius: 99px;
      background-color: var(--accent-soft);
      color: var(--accent);
      font-size: 11px;
      font-weight: 600;
    }

    .note-text {
      font-size: 13.5px;
      line-height: 1.55;
      white-space: pre-wrap;
      word-break: break-word;
    }

    .note-card-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
      margin-top: 2px;
    }

    /* 閱讀設定彈出面板 */
    .settings-popover {
      position: fixed;
      top: 60px;
      right: 16px;
      width: 280px;
      background-color: var(--bg-surface);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      box-shadow: var(--shadow-lg);
      padding: 16px;
      z-index: 60;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .setting-group label {
      display: block;
      font-size: 12.5px;
      font-weight: 600;
      color: var(--text-secondary);
      margin-bottom: 8px;
    }

    .theme-swatches {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .theme-swatch {
      padding: 8px 6px;
      border-radius: var(--radius-sm);
      border: 2px solid var(--border-color);
      font-size: 12.5px;
      font-weight: 600;
      text-align: center;
      cursor: pointer;
    }

    .theme-swatch.active {
      border-color: var(--accent);
    }

    .stepper-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background-color: var(--bg-surface-alt);
      border-radius: var(--radius-sm);
      padding: 4px;
    }

    /* =====================================================================
       Modal 與 Toast 元件
       ===================================================================== */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background-color: rgba(0, 0, 0, 0.45);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }

    .modal {
      width: 100%;
      max-width: 560px;
      max-height: 88vh;
      background-color: var(--bg-surface);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-lg);
      box-shadow: var(--shadow-lg);
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }

    .modal-header {
      padding: 16px 20px;
      border-bottom: 1px solid var(--border-color);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .modal-title {
      font-size: 16.5px;
      font-weight: 700;
    }

    .modal-body {
      padding: 18px 20px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .modal-footer {
      padding: 14px 20px;
      border-top: 1px solid var(--border-color);
      background-color: var(--bg-surface-alt);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: flex-end;
      gap: 8px;
    }

    .modal-footer.space-between {
      justify-content: space-between;
    }

    .form-field {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .form-field label {
      font-size: 13px;
      font-weight: 600;
      color: var(--text-secondary);
    }

    .form-input, .form-textarea, .form-select {
      width: 100%;
      padding: 9px 12px;
      background-color: var(--bg-page);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-sm);
      outline: none;
      font-size: 14px;
    }

    .form-input:focus, .form-textarea:focus, .form-select:focus {
      border-color: var(--accent);
    }

    .form-textarea {
      resize: vertical;
      min-height: 120px;
      line-height: 1.6;
    }

    .color-palette {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .color-dot {
      width: 28px;
      height: 28px;
      border-radius: 50%;
      border: 2px solid transparent;
      cursor: pointer;
    }

    .color-dot.active {
      border-color: var(--text-primary);
      box-shadow: 0 0 0 2px var(--bg-surface) inset;
    }

    /* 匯出與匯入預覽清單 */
    .checklist-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 10px 12px;
      border: 1px solid var(--border-color);
      border-radius: var(--radius-sm);
      background-color: var(--bg-page);
    }

    .checklist-item label {
      display: flex;
      align-items: center;
      gap: 10px;
      flex: 1;
      cursor: pointer;
      min-width: 0;
    }

    .import-item {
      padding: 12px;
      border: 1px solid var(--border-color);
      border-radius: var(--radius-sm);
      background-color: var(--bg-page);
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .import-item-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 8px;
    }

    .pill {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 99px;
      font-size: 11.5px;
      font-weight: 600;
      white-space: nowrap;
    }

    .pill-new {
      background-color: rgba(62, 123, 90, 0.14);
      color: var(--success);
    }

    .pill-exist {
      background-color: rgba(181, 122, 45, 0.16);
      color: var(--warning);
    }

    /* Toast 通知 */
    #toastContainer {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 200;
      display: flex;
      flex-direction: column;
      gap: 8px;
      pointer-events: none;
      max-width: 92vw;
    }

    .toast {
      pointer-events: auto;
      padding: 10px 18px;
      border-radius: 99px;
      background-color: #2C2A29;
      color: #FFFFFF;
      font-size: 13.5px;
      box-shadow: var(--shadow-md);
      text-align: center;
      animation: toastIn 0.2s ease;
    }

    .toast.success {
      background-color: var(--success);
    }

    .toast.error {
      background-color: var(--danger);
    }

    .toast.warning {
      background-color: var(--warning);
    }

    @keyframes toastIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* 行動裝置適配 */
    @media (max-width: 820px) {
      .sidebar {
        position: fixed;
        top: 54px;
        bottom: 0;
        left: 0;
        box-shadow: var(--shadow-lg);
      }

      .sidebar.right {
        left: auto;
        right: 0;
      }

      .sidebar.collapsed {
        width: 290px;
        transform: translateX(-100%);
      }

      .sidebar.right.collapsed {
        width: 320px;
        transform: translateX(100%);
      }

      .reader-scroll-area {
        padding: 24px 16px 80px;
      }

      .reader-book-title {
        max-width: 120px;
      }
    }
  </style>
</head>
<body data-theme="light">

  <!-- 隱藏的檔案輸入器 -->
  <input type="file" id="jsonImportInput" accept=".json,application/json" class="hidden">
  <input type="file" id="txtImportInput" accept=".txt,text/plain" multiple class="hidden">

  <!-- ===================================================================
       視圖一：書櫃（Bookshelf View）
       =================================================================== -->
  <div id="bookshelfView">
    <header class="shelf-header">
      <div class="shelf-header-inner">
        <div class="brand">
          <div class="brand-icon">書</div>
          <div class="brand-title">個人小說分集閱讀器</div>
        </div>
        <div class="shelf-actions">
          <button type="button" class="btn btn-primary" id="btnNewBook">＋ 新增小說</button>
          <button type="button" class="btn btn-secondary" id="btnTriggerImport">匯入 JSON</button>
          <button type="button" class="btn btn-secondary" id="btnOpenMultiExport">匯出指定小說</button>
          <button type="button" class="btn btn-ghost" id="btnShelfTheme">切換主題</button>
        </div>
      </div>
    </header>

    <!-- 低調的儲存引擎與容量狀態列 -->
    <div class="storage-status-bar">
      <div class="storage-status-inner">
        <div class="status-badge">
          <span class="status-dot" id="dbStatusDot"></span>
          <span id="dbEngineLabel">IndexedDB 大容量本機儲存</span>
          <span>・</span>
          <span id="dbSaveState">初始化中…</span>
        </div>
        <div id="dbStatsLabel">0 本書 ・ 0 章節</div>
      </div>
    </div>

    <main class="shelf-main">
      <div class="shelf-toolbar">
        <div class="search-box">
          <span class="search-icon">⌕</span>
          <input type="text" id="shelfSearchInput" class="search-input" placeholder="搜尋書名、作者或簡介…">
        </div>
      </div>

      <div id="bookGrid" class="book-grid"></div>
      <div id="shelfEmptyState" class="empty-state hidden">
        <h3>書櫃目前是空的</h3>
        <p>你可以點擊「新增小說」建立第一本書，或點擊「匯入 JSON」還原小說合輯備份檔。</p>
        <button type="button" class="btn btn-primary" id="btnEmptyImport">匯入 JSON 備份檔</button>
      </div>
    </main>
  </div>

  <!-- ===================================================================
       視圖二：分集閱讀器（Reader View）
       =================================================================== -->
  <div id="readerView" class="hidden">
    <header class="reader-topbar">
      <div class="reader-topbar-left">
        <button type="button" class="btn btn-ghost btn-sm" id="btnBackToShelf">← 書櫃</button>
        <button type="button" class="btn-icon" id="btnToggleToc" title="收合／展開章節目錄">☰</button>
        <div class="reader-book-title" id="readerBookTitle">未選擇書籍</div>
      </div>
      <div class="reader-topbar-right">
        <button type="button" class="btn btn-ghost btn-sm" id="btnExportCurrentBook">匯出本書</button>
        <button type="button" class="btn btn-ghost btn-sm" id="btnToggleSettings">Aa</button>
        <button type="button" class="btn btn-secondary btn-sm" id="btnToggleNotes">筆記</button>
      </div>
    </header>

    <div class="reader-workspace">
      <!-- 左側可收合章節目錄 -->
      <aside id="tocSidebar" class="sidebar">
        <div class="sidebar-header">
          <span class="sidebar-title">章節目錄</span>
          <button type="button" class="btn-icon" id="btnCloseToc" title="收合目錄">✕</button>
        </div>
        <div class="sidebar-controls">
          <input type="text" id="tocSearchInput" class="form-input" placeholder="搜尋章節標題…">
          <div class="sidebar-btn-row">
            <button type="button" class="btn btn-secondary btn-sm" id="btnAddChapter">＋ 貼上新增</button>
            <button type="button" class="btn btn-secondary btn-sm" id="btnBatchTxt">批次 .txt</button>
          </div>
        </div>
        <div id="tocList" class="sidebar-list"></div>
      </aside>

      <!-- 中央閱讀區 -->
      <main id="readerScrollArea" class="reader-scroll-area">
        <article class="reader-article">
          <h1 id="readerChapterTitle" class="reader-chapter-title"></h1>
          <div id="readerChapterMeta" class="reader-chapter-meta"></div>
          <div id="readerContent" class="reader-content"></div>
        </article>
        <div class="reader-nav-footer">
          <button type="button" class="btn btn-secondary" id="btnPrevChapter">← 上一章</button>
          <button type="button" class="btn btn-ghost btn-sm" id="btnToggleReadStatus">標示為已讀</button>
          <button type="button" class="btn btn-primary" id="btnNextChapter">下一章 →</button>
        </div>
      </main>

      <!-- 右側可收合書籤筆記區 -->
      <aside id="notesSidebar" class="sidebar right collapsed">
        <div class="sidebar-header">
          <span class="sidebar-title">書籤與筆記</span>
          <button type="button" class="btn-icon" id="btnCloseNotes" title="收合筆記區">✕</button>
        </div>
        <div class="tabs">
          <button type="button" class="tab-btn active" id="tabChapterNotes">本章筆記</button>
          <button type="button" class="tab-btn" id="tabAllNotes">全書總覽</button>
        </div>
        <div id="chapterNotesPanel" style="display:flex; flex-direction:column; flex:1; min-height:0;">
          <div class="sidebar-controls">
            <div class="sidebar-btn-row">
              <button type="button" class="btn btn-primary btn-sm" id="btnQuickBookmark">＋ 記錄目前位置</button>
            </div>
            <select id="noteTagInput" class="form-select">
              <option value="書籤">書籤</option>
              <option value="心得">心得</option>
              <option value="伏筆">伏筆</option>
              <option value="名句">名句</option>
              <option value="疑問">疑問</option>
            </select>
            <textarea id="noteContentInput" class="form-textarea" style="min-height:74px;" placeholder="輸入筆記內容…"></textarea>
            <button type="button" class="btn btn-secondary btn-sm" id="btnSaveNote">新增筆記</button>
          </div>
          <div id="chapterNotesList" class="sidebar-list"></div>
        </div>
        <div id="allNotesPanel" class="hidden" style="display:flex; flex-direction:column; flex:1; min-height:0;">
          <div class="sidebar-controls">
            <input type="text" id="allNotesSearch" class="form-input" placeholder="搜尋筆記關鍵字…">
            <select id="allNotesTagFilter" class="form-select">
              <option value="ALL">全部標籤</option>
              <option value="書籤">書籤</option>
              <option value="心得">心得</option>
              <option value="伏筆">伏筆</option>
              <option value="名句">名句</option>
              <option value="疑問">疑問</option>
            </select>
          </div>
          <div id="allNotesList" class="sidebar-list"></div>
        </div>
      </aside>
    </div>
  </div>

  <!-- 閱讀設定彈出面板 -->
  <div id="settingsPopover" class="settings-popover hidden">
    <div class="setting-group">
      <label>閱讀主題</label>
      <div class="theme-swatches">
        <button type="button" class="theme-swatch" data-theme-choice="light" style="background:#FAF9F6; color:#2C2A29;">日間白</button>
        <button type="button" class="theme-swatch" data-theme-choice="sepia" style="background:#F4ECD8; color:#3D3326;">米黃</button>
        <button type="button" class="theme-swatch" data-theme-choice="dark" style="background:#1E1E1E; color:#E0DDD7;">夜間灰</button>
      </div>
    </div>
    <div class="setting-group">
      <label>字體大小（<span id="fontSizeVal">18</span>px）</label>
      <div class="stepper-row">
        <button type="button" class="btn btn-ghost btn-sm" id="btnFontDec">A-</button>
        <span style="font-size:13px; color:var(--text-secondary);">字級</span>
        <button type="button" class="btn btn-ghost btn-sm" id="btnFontInc">A+</button>
      </div>
    </div>
    <div class="setting-group">
      <label>行距（<span id="lineHeightVal">1.9</span>）</label>
      <div class="stepper-row">
        <button type="button" class="btn btn-ghost btn-sm" id="btnLineDec">窄</button>
        <span style="font-size:13px; color:var(--text-secondary);">行高</span>
        <button type="button" class="btn btn-ghost btn-sm" id="btnLineInc">寬</button>
      </div>
    </div>
    <div class="setting-group">
      <label>字體風格</label>
      <div class="theme-swatches" style="grid-template-columns:1fr 1fr;">
        <button type="button" class="btn btn-secondary btn-sm" id="btnFontSerif">明體</button>
        <button type="button" class="btn btn-secondary btn-sm" id="btnFontSans">黑體</button>
      </div>
    </div>
  </div>

  <!-- 通用 Modal 容器 -->
  <div id="modalRoot"></div>

  <!-- Toast 通知容器 -->
  <div id="toastContainer"></div>

  <script>
    (function () {
      "use strict";

      /* =================================================================
         常數與全域狀態
         ================================================================= */
      const DB_NAME = "NovelReaderDB";
      const DB_VERSION = 1;
      const STORE_BOOKS = "books";
      const STORE_META = "meta";
      const LEGACY_STORAGE_KEYS = [
        "novel_reader_books",
        "novelReaderBooks",
        "novel_reader_data",
        "books"
      ];

      const COVER_COLORS = [
        "#4A5568", "#2C3E50", "#5B6D5B", "#7B4F54",
        "#3B4A6B", "#6B4E3D", "#5E4352", "#4A3F55", "#6D5A7B"
      ];

      const DEFAULT_PREFS = {
        theme: "light",
        fontSize: 18,
        lineHeight: 1.9,
        fontFamily: "serif"
      };

      const state = {
        db: null,
        books: [],
        prefs: { ...DEFAULT_PREFS },
        currentBookId: null,
        currentChapterId: null,
        notesTab: "chapter",
        isRestoringScroll: false,
        scrollSaveTimer: null,
        pendingImportData: null
      };

      /* =================================================================
         工具函式
         ================================================================= */
      function generateId(prefix) {
        return prefix + "_" + Date.now() + "_" + Math.random().toString(36).slice(2, 8);
      }

      function countWords(book) {
        if (!book || !Array.isArray(book.chapters)) return 0;
        let total = 0;
        for (let i = 0; i < book.chapters.length; i++) {
          const c = book.chapters[i].content || "";
          total += c.replace(/\s+/g, "").length;
        }
        return total;
      }

      function formatNumber(n) {
        return n.toLocaleString("zh-Hant");
      }

      function formatDate(ts) {
        if (!ts) return "尚未閱讀";
        const d = new Date(ts);
        if (isNaN(d.getTime())) return "尚未閱讀";
        const y = d.getFullYear();
        const m = String(d.getMonth() + 1).padStart(2, "0");
        const day = String(d.getDate()).padStart(2, "0");
        const hh = String(d.getHours()).padStart(2, "0");
        const mm = String(d.getMinutes()).padStart(2, "0");
        return y + "/" + m + "/" + day + " " + hh + ":" + mm;
      }

      function safeFilename(name) {
        return (name || "novel").replace(/[\\/:*?"<>|]/g, "_").trim() || "novel";
      }

      function downloadJson(dataObj, filename) {
        const jsonStr = JSON.stringify(dataObj, null, 2);
        const blob = new Blob([jsonStr], { type: "application/json;charset=utf-8" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        setTimeout(function () {
          URL.revokeObjectURL(url);
        }, 1500);
      }

      function showToast(message, type) {
        const container = document.getElementById("toastContainer");
        const el = document.createElement("div");
        el.className = "toast" + (type ? " " + type : "");
        el.textContent = message;
        container.appendChild(el);
        setTimeout(function () {
          el.style.opacity = "0";
          el.style.transition = "opacity 0.25s";
          setTimeout(function () {
            if (el.parentNode) el.parentNode.removeChild(el);
          }, 260);
        }, 2800);
      }

      function updateDbStatus(mode, text) {
        const dot = document.getElementById("dbStatusDot");
        const saveState = document.getElementById("dbSaveState");
        const statsLabel = document.getElementById("dbStatsLabel");
        if (dot) {
          dot.className = "status-dot" + (mode === "syncing" ? " syncing" : mode === "error" ? " error" : "");
        }
        if (saveState && text) {
          saveState.textContent = text;
        }
        if (statsLabel) {
          let totalChapters = 0;
          for (let i = 0; i < state.books.length; i++) {
            totalChapters += Array.isArray(state.books[i].chapters) ? state.books[i].chapters.length : 0;
          }
          statsLabel.textContent = state.books.length + " 本書 ・ " + formatNumber(totalChapters) + " 章節";
        }
      }

      /* =================================================================
         IndexedDB 封裝層（NovelReaderDB v1）
         ================================================================= */
      function openDatabase() {
        return new Promise(function (resolve, reject) {
          if (!window.indexedDB) {
            reject(new Error("此瀏覽器不支援 IndexedDB，請更新瀏覽器或改用其他瀏覽器。"));
            return;
          }
          const req = window.indexedDB.open(DB_NAME, DB_VERSION);
          req.onupgradeneeded = function (event) {
            const db = event.target.result;
            if (!db.objectStoreNames.contains(STORE_BOOKS)) {
              db.createObjectStore(STORE_BOOKS, { keyPath: "id" });
            }
            if (!db.objectStoreNames.contains(STORE_META)) {
              db.createObjectStore(STORE_META, { keyPath: "key" });
            }
          };
          req.onsuccess = function (event) {
            resolve(event.target.result);
          };
          req.onerror = function () {
            reject(req.error || new Error("無法開啟 IndexedDB 資料庫。"));
          };
        });
      }

      function idbGetAllBooks() {
        return new Promise(function (resolve, reject) {
          const tx = state.db.transaction([STORE_BOOKS], "readonly");
          const store = tx.objectStore(STORE_BOOKS);
          const req = store.getAll();
          req.onsuccess = function () {
            resolve(req.result || []);
          };
          req.onerror = function () {
            reject(req.error || new Error("讀取書籍資料失敗。"));
          };
        });
      }

      function idbPutBook(book) {
        updateDbStatus("syncing", "儲存中…");
        return new Promise(function (resolve, reject) {
          const tx = state.db.transaction([STORE_BOOKS], "readwrite");
          const store = tx.objectStore(STORE_BOOKS);
          const req = store.put(book);
          req.onsuccess = function () {
            updateDbStatus("ok", "已自動儲存於瀏覽器");
            resolve();
          };
          req.onerror = function () {
            const errMsg = (req.error && req.error.message) ? req.error.message : "寫入 IndexedDB 失敗";
            updateDbStatus("error", "儲存失敗");
            showToast("儲存失敗：" + errMsg, "error");
            reject(req.error);
          };
        });
      }

      function idbPutBooksBulk(booksArray) {
        updateDbStatus("syncing", "批次儲存中…");
        return new Promise(function (resolve, reject) {
          const tx = state.db.transaction([STORE_BOOKS], "readwrite");
          const store = tx.objectStore(STORE_BOOKS);
          for (let i = 0; i < booksArray.length; i++) {
            store.put(booksArray[i]);
          }
          tx.oncomplete = function () {
            updateDbStatus("ok", "已自動儲存於瀏覽器");
            resolve();
          };
          tx.onerror = function () {
            const errMsg = (tx.error && tx.error.message) ? tx.error.message : "批次寫入失敗";
            updateDbStatus("error", "儲存失敗");
            showToast("批次儲存失敗：" + errMsg, "error");
            reject(tx.error);
          };
        });
      }

      function idbClearAndPutBooks(booksArray) {
        updateDbStatus("syncing", "覆蓋儲存中…");
        return new Promise(function (resolve, reject) {
          const tx = state.db.transaction([STORE_BOOKS], "readwrite");
          const store = tx.objectStore(STORE_BOOKS);
          store.clear();
          for (let i = 0; i < booksArray.length; i++) {
            store.put(booksArray[i]);
          }
          tx.oncomplete = function () {
            updateDbStatus("ok", "已自動儲存於瀏覽器");
            resolve();
          };
          tx.onerror = function () {
            const errMsg = (tx.error && tx.error.message) ? tx.error.message : "覆蓋書櫃失敗";
            updateDbStatus("error", "儲存失敗");
            showToast("覆蓋書櫃失敗：" + errMsg, "error");
            reject(tx.error);
          };
        });
      }

      function idbDeleteBook(bookId) {
        updateDbStatus("syncing", "刪除中…");
        return new Promise(function (resolve, reject) {
          const tx = state.db.transaction([STORE_BOOKS], "readwrite");
          const store = tx.objectStore(STORE_BOOKS);
          const req = store.delete(bookId);
          req.onsuccess = function () {
            updateDbStatus("ok", "已自動儲存於瀏覽器");
            resolve();
          };
          req.onerror = function () {
            const errMsg = (req.error && req.error.message) ? req.error.message : "刪除書籍失敗";
            updateDbStatus("error", "刪除失敗");
            showToast("刪除失敗：" + errMsg, "error");
            reject(req.error);
          };
        });
      }

      function idbGetMeta(key) {
        return new Promise(function (resolve, reject) {
          const tx = state.db.transaction([STORE_META], "readonly");
          const store = tx.objectStore(STORE_META);
          const req = store.get(key);
          req.onsuccess = function () {
            resolve(req.result ? req.result.value : null);
          };
          req.onerror = function () {
            reject(req.error);
          };
        });
      }

      function idbSetMeta(key, value) {
        return new Promise(function (resolve, reject) {
          const tx = state.db.transaction([STORE_META], "readwrite");
          const store = tx.objectStore(STORE_META);
          const req = store.put({ key: key, value: value });
          req.onsuccess = function () {
            resolve();
          };
          req.onerror = function () {
            showToast("儲存設定失敗", "error");
            reject(req.error);
          };
        });
      }

      /* 自動遷移舊版 localStorage 資料 */
      async function migrateLegacyLocalStorage() {
        try {
          let foundBooks = null;
          for (let i = 0; i < LEGACY_STORAGE_KEYS.length; i++) {
            const raw = window.localStorage.getItem(LEGACY_STORAGE_KEYS[i]);
            if (!raw) continue;
            const parsed = JSON.parse(raw);
            if (Array.isArray(parsed) && parsed.length > 0) {
              foundBooks = parsed;
              break;
            }
            if (parsed && Array.isArray(parsed.books) && parsed.books.length > 0) {
              foundBooks = parsed.books;
              break;
            }
          }
          if (foundBooks && foundBooks.length > 0) {
            const normalized = foundBooks.map(normalizeBook);
            await idbPutBooksBulk(normalized);
            state.books = normalized;
            showToast("已自動將舊版資料（" + normalized.length + " 本書）遷移至 IndexedDB", "success");
          }
        } catch (err) {
          showToast("遷移舊資料時發生錯誤：" + err.message, "warning");
        }
      }

      function normalizeBook(rawBook) {
        const now = Date.now();
        const chapters = Array.isArray(rawBook.chapters)
          ? rawBook.chapters.map(function (ch, idx) {
              return {
                id: ch.id || generateId("ch_" + idx),
                title: ch.title || ("第 " + (idx + 1) + " 章"),
                content: typeof ch.content === "string" ? ch.content : "",
                read: Boolean(ch.read)
              };
            })
          : [];
        const notes = Array.isArray(rawBook.notes)
          ? rawBook.notes.map(function (n) {
              return {
                id: n.id || generateId("note"),
                chapterId: n.chapterId || (chapters[0] ? chapters[0].id : ""),
                scrollY: typeof n.scrollY === "number" ? n.scrollY : 0,
                tag: n.tag || "書籤",
                content: typeof n.content === "string" ? n.content : "",
                createdAt: n.createdAt || now
              };
            })
          : [];
        return {
          id: rawBook.id || generateId("book"),
          title: rawBook.title || "未命名小說",
          author: rawBook.author || "佚名",
          coverColor: rawBook.coverColor || COVER_COLORS[0],
          description: typeof rawBook.description === "string" ? rawBook.description : "",
          createdAt: rawBook.createdAt || now,
          updatedAt: rawBook.updatedAt || now,
          lastReadChapterId: rawBook.lastReadChapterId || (chapters[0] ? chapters[0].id : null),
          lastReadScroll: typeof rawBook.lastReadScroll === "number" ? rawBook.lastReadScroll : 0,
          chapters: chapters,
          notes: notes
        };
      }

      /* =================================================================
         自製 Modal 輔助函式（取代 alert / confirm / prompt）
         ================================================================= */
      function closeModal() {
        const root = document.getElementById("modalRoot");
        root.innerHTML = "";
      }

      function createModalShell(titleText, bodyElement, footerButtons, options) {
        closeModal();
        const root = document.getElementById("modalRoot");
        const backdrop = document.createElement("div");
        backdrop.className = "modal-backdrop";

        const modal = document.createElement("div");
        modal.className = "modal";
        if (options && options.maxWidth) {
          modal.style.maxWidth = options.maxWidth;
        }

        const header = document.createElement("div");
        header.className = "modal-header";
        const titleEl = document.createElement("div");
        titleEl.className = "modal-title";
        titleEl.textContent = titleText;
        const closeBtn = document.createElement("button");
        closeBtn.type = "button";
        closeBtn.className = "btn-icon";
        closeBtn.textContent = "✕";
        closeBtn.addEventListener("click", closeModal);
        header.appendChild(titleEl);
        header.appendChild(closeBtn);

        const body = document.createElement("div");
        body.className = "modal-body";
        body.appendChild(bodyElement);

        const footer = document.createElement("div");
        footer.className = "modal-footer" + (options && options.spaceBetween ? " space-between" : "");
        for (let i = 0; i < footerButtons.length; i++) {
          footer.appendChild(footerButtons[i]);
        }

        modal.appendChild(header);
        modal.appendChild(body);
        modal.appendChild(footer);
        backdrop.appendChild(modal);

        backdrop.addEventListener("click", function (e) {
          if (e.target === backdrop) closeModal();
        });

        root.appendChild(backdrop);
      }

      function openConfirmModal(title, message, confirmLabel, isDanger, onConfirm) {
        const body = document.createElement("div");
        const p = document.createElement("p");
        p.style.fontSize = "14.5px";
        p.style.lineHeight = "1.6";
        p.textContent = message;
        body.appendChild(p);

        const cancelBtn = document.createElement("button");
        cancelBtn.type = "button";
        cancelBtn.className = "btn btn-secondary";
        cancelBtn.textContent = "取消";
        cancelBtn.addEventListener("click", closeModal);

        const okBtn = document.createElement("button");
        okBtn.type = "button";
        okBtn.className = "btn " + (isDanger ? "btn-danger" : "btn-primary");
        okBtn.textContent = confirmLabel || "確認";
        okBtn.addEventListener("click", function () {
          closeModal();
          onConfirm();
        });

        createModalShell(title, body, [cancelBtn, okBtn], { maxWidth: "420px" });
      }

      /* =================================================================
         偏好設定（主題、字級、行距、字體）
         ================================================================= */
      function applyPrefs() {
        document.body.setAttribute("data-theme", state.prefs.theme || "light");
        document.documentElement.style.setProperty("--reader-font-size", state.prefs.fontSize + "px");
        document.documentElement.style.setProperty("--reader-line-height", String(state.prefs.lineHeight));
        document.documentElement.style.setProperty(
          "--reader-font-family",
          state.prefs.fontFamily === "sans" ? "var(--font-sans)" : "var(--font-serif)"
        );
        const fsVal = document.getElementById("fontSizeVal");
        if (fsVal) fsVal.textContent = String(state.prefs.fontSize);
        const lhVal = document.getElementById("lineHeightVal");
        if (lhVal) lhVal.textContent = state.prefs.lineHeight.toFixed(1);

        const swatches = document.querySelectorAll(".theme-swatch");
        for (let i = 0; i < swatches.length; i++) {
          const el = swatches[i];
          if (el.getAttribute("data-theme-choice") === state.prefs.theme) {
            el.classList.add("active");
          } else {
            el.classList.remove("active");
          }
        }
      }

      function savePrefs() {
        idbSetMeta("prefs", state.prefs).catch(function () {});
      }

      /* =================================================================
         書櫃渲染與互動
         ================================================================= */
      function getCurrentBook() {
        for (let i = 0; i < state.books.length; i++) {
          if (state.books[i].id === state.currentBookId) return state.books[i];
        }
        return null;
      }

      function renderBookshelf() {
        const grid = document.getElementById("bookGrid");
        const emptyState = document.getElementById("shelfEmptyState");
        const keyword = (document.getElementById("shelfSearchInput").value || "").trim().toLowerCase();

        grid.innerHTML = "";
        const sorted = state.books.slice().sort(function (a, b) {
          return (b.updatedAt || 0) - (a.updatedAt || 0);
        });

        const filtered = sorted.filter(function (b) {
          if (!keyword) return true;
          return (
            (b.title || "").toLowerCase().indexOf(keyword) !== -1 ||
            (b.author || "").toLowerCase().indexOf(keyword) !== -1 ||
            (b.description || "").toLowerCase().indexOf(keyword) !== -1
          );
        });

        if (state.books.length === 0) {
          emptyState.classList.remove("hidden");
        } else {
          emptyState.classList.add("hidden");
        }

        for (let i = 0; i < filtered.length; i++) {
          const book = filtered[i];
          const chCount = book.chapters.length;
          let readCount = 0;
          for (let j = 0; j < chCount; j++) {
            if (book.chapters[j].read) readCount++;
          }
          const pct = chCount > 0 ? Math.round((readCount / chCount) * 100) : 0;
          const words = countWords(book);
          const notesCount = book.notes.length;

          const card = document.createElement("div");
          card.className = "book-card";

          const cover = document.createElement("div");
          cover.className = "book-cover";
          cover.style.backgroundColor = book.coverColor || COVER_COLORS[0];
          const coverTitle = document.createElement("div");
          coverTitle.className = "book-cover-title";
          coverTitle.textContent = book.title;
          const coverAuthor = document.createElement("div");
          coverAuthor.className = "book-cover-author";
          coverAuthor.textContent = book.author || "佚名";
          cover.appendChild(coverTitle);
          cover.appendChild(coverAuthor);

          const body = document.createElement("div");
          body.className = "book-body";

          const metaRow = document.createElement("div");
          metaRow.className = "book-meta-row";
          const spCh = document.createElement("span");
          spCh.textContent = chCount + " 章";
          const spWords = document.createElement("span");
          spWords.textContent = formatNumber(words) + " 字";
          const spNotes = document.createElement("span");
          spNotes.textContent = notesCount + " 筆記";
          metaRow.appendChild(spCh);
          metaRow.appendChild(spWords);
          metaRow.appendChild(spNotes);

          const progWrap = document.createElement("div");
          progWrap.className = "progress-wrap";
          const progLabel = document.createElement("div");
          progLabel.className = "progress-label";
          const plLeft = document.createElement("span");
          plLeft.textContent = "閱讀進度";
          const plRight = document.createElement("span");
          plRight.textContent = readCount + " / " + chCount + "（" + pct + "%）";
          progLabel.appendChild(plLeft);
          progLabel.appendChild(plRight);
          const track = document.createElement("div");
          track.className = "progress-track";
          const fill = document.createElement("div");
          fill.className = "progress-fill";
          fill.style.width = pct + "%";
          track.appendChild(fill);
          progWrap.appendChild(progLabel);
          progWrap.appendChild(track);

          const lastRead = document.createElement("div");
          lastRead.className = "book-last-read";
          lastRead.textContent = "最後更新：" + formatDate(book.updatedAt);

          body.appendChild(metaRow);
          body.appendChild(progWrap);
          body.appendChild(lastRead);

          const footer = document.createElement("div");
          footer.className = "book-footer";

          const btnExport = document.createElement("button");
          btnExport.type = "button";
          btnExport.className = "btn btn-ghost btn-sm";
          btnExport.textContent = "下載 JSON";
          btnExport.addEventListener("click", function (e) {
            e.stopPropagation();
            exportSingleBook(book);
          });

          const rightBtns = document.createElement("div");
          rightBtns.style.display = "flex";
          rightBtns.style.gap = "4px";

          const btnEdit = document.createElement("button");
          btnEdit.type = "button";
          btnEdit.className = "btn btn-ghost btn-sm";
          btnEdit.textContent = "編輯";
          btnEdit.addEventListener("click", function (e) {
            e.stopPropagation();
            openBookEditorModal(book);
          });

          const btnDel = document.createElement("button");
          btnDel.type = "button";
          btnDel.className = "btn btn-ghost btn-sm";
          btnDel.style.color = "var(--danger)";
          btnDel.textContent = "刪除";
          btnDel.addEventListener("click", function (e) {
            e.stopPropagation();
            openConfirmModal(
              "刪除小說",
              "確定要從書櫃中永久刪除《" + book.title + "》及所有章節與筆記嗎？",
              "確認刪除",
              true,
              function () {
                deleteBook(book.id);
              }
            );
          });

          rightBtns.appendChild(btnEdit);
          rightBtns.appendChild(btnDel);
          footer.appendChild(btnExport);
          footer.appendChild(rightBtns);

          card.appendChild(cover);
          card.appendChild(body);
          card.appendChild(footer);

          card.addEventListener("click", function () {
            openBookReader(book.id);
          });

          grid.appendChild(card);
        }

        updateDbStatus("ok", "已自動儲存於瀏覽器");
      }

      async function deleteBook(bookId) {
        try {
          await idbDeleteBook(bookId);
          state.books = state.books.filter(function (b) { return b.id !== bookId; });
          renderBookshelf();
          showToast("已刪除書籍", "success");
        } catch (err) {
          /* 已於 idbDeleteBook 顯示錯誤 Toast */
        }
      }

      function openBookEditorModal(existingBook) {
        const isEdit = Boolean(existingBook);
        const body = document.createElement("div");
        body.style.display = "flex";
        body.style.flexDirection = "column";
        body.style.gap = "12px";

        const titleField = document.createElement("div");
        titleField.className = "form-field";
        const tLabel = document.createElement("label");
        tLabel.textContent = "書名";
        const tInput = document.createElement("input");
        tInput.className = "form-input";
        tInput.value = isEdit ? existingBook.title : "";
        tInput.placeholder = "請輸入書名";
        titleField.appendChild(tLabel);
        titleField.appendChild(tInput);

        const authorField = document.createElement("div");
        authorField.className = "form-field";
        const aLabel = document.createElement("label");
        aLabel.textContent = "作者";
        const aInput = document.createElement("input");
        aInput.className = "form-input";
        aInput.value = isEdit ? existingBook.author : "";
        aInput.placeholder = "請輸入作者";
        authorField.appendChild(aLabel);
        authorField.appendChild(aInput);

        const descField = document.createElement("div");
        descField.className = "form-field";
        const dLabel = document.createElement("label");
        dLabel.textContent = "簡介";
        const dInput = document.createElement("textarea");
        dInput.className = "form-textarea";
        dInput.style.minHeight = "80px";
        dInput.value = isEdit ? existingBook.description : "";
        dInput.placeholder = "選填";
        descField.appendChild(dLabel);
        descField.appendChild(dInput);

        let selectedColor = isEdit ? existingBook.coverColor : COVER_COLORS[Math.floor(Math.random() * COVER_COLORS.length)];
        const colorField = document.createElement("div");
        colorField.className = "form-field";
        const cLabel = document.createElement("label");
        cLabel.textContent = "封面底色";
        const palette = document.createElement("div");
        palette.className = "color-palette";
        for (let i = 0; i < COVER_COLORS.length; i++) {
          const hex = COVER_COLORS[i];
          const dot = document.createElement("button");
          dot.type = "button";
          dot.className = "color-dot" + (hex === selectedColor ? " active" : "");
          dot.style.backgroundColor = hex;
          dot.addEventListener("click", function () {
            selectedColor = hex;
            const allDots = palette.querySelectorAll(".color-dot");
            for (let k = 0; k < allDots.length; k++) allDots[k].classList.remove("active");
            dot.classList.add("active");
          });
          palette.appendChild(dot);
        }
        colorField.appendChild(cLabel);
        colorField.appendChild(palette);

        body.appendChild(titleField);
        body.appendChild(authorField);
        body.appendChild(descField);
        body.appendChild(colorField);

        const cancelBtn = document.createElement("button");
        cancelBtn.type = "button";
        cancelBtn.className = "btn btn-secondary";
        cancelBtn.textContent = "取消";
        cancelBtn.addEventListener("click", closeModal);

        const saveBtn = document.createElement("button");
        saveBtn.type = "button";
        saveBtn.className = "btn btn-primary";
        saveBtn.textContent = isEdit ? "儲存變更" : "建立小說";
        saveBtn.addEventListener("click", async function () {
          const title = tInput.value.trim();
          if (!title) {
            showToast("請輸入書名", "warning");
            return;
          }
          const now = Date.now();
          let bookObj;
          if (isEdit) {
            existingBook.title = title;
            existingBook.author = aInput.value.trim() || "佚名";
            existingBook.description = dInput.value.trim();
            existingBook.coverColor = selectedColor;
            existingBook.updatedAt = now;
            bookObj = existingBook;
          } else {
            bookObj = normalizeBook({
              id: generateId("book"),
              title: title,
              author: aInput.value.trim() || "佚名",
              description: dInput.value.trim(),
              coverColor: selectedColor,
              createdAt: now,
              updatedAt: now,
              chapters: [],
              notes: []
            });
            state.books.push(bookObj);
          }
          try {
            await idbPutBook(bookObj);
            closeModal();
            renderBookshelf();
            showToast(isEdit ? "已更新書籍資訊" : "已新增小說《" + title + "》", "success");
          } catch (err) {
            /* 已於 idbPutBook 顯示錯誤 */
          }
        });

        createModalShell(isEdit ? "編輯小說資訊" : "新增小說", body, [cancelBtn, saveBtn]);
      }

      /* =================================================================
         匯出功能（單本獨立匯出、多選匯出）
         ================================================================= */
      function buildExportBook(book, includeProgressAndNotes) {
        const chapters = book.chapters.map(function (ch) {
          return {
            id: ch.id,
            title: ch.title,
            content: ch.content,
            read: includeProgressAndNotes ? Boolean(ch.read) : false
          };
        });
        return {
          id: book.id,
          title: book.title,
          author: book.author,
          coverColor: book.coverColor,
          description: book.description,
          createdAt: book.createdAt,
          updatedAt: book.updatedAt,
          lastReadChapterId: includeProgressAndNotes ? book.lastReadChapterId : (chapters[0] ? chapters[0].id : null),
          lastReadScroll: includeProgressAndNotes ? book.lastReadScroll : 0,
          chapters: chapters,
          notes: includeProgressAndNotes ? (book.notes || []).slice() : []
        };
      }

      function exportSingleBook(book) {
        const payload = {
          version: 2,
          exportedAt: Date.now(),
          books: [buildExportBook(book, true)]
        };
        downloadJson(payload, safeFilename(book.title) + "_備份.json");
        showToast("已匯出《" + book.title + "》", "success");
      }

      function openMultiExportModal() {
        if (state.books.length === 0) {
          showToast("書櫃目前沒有可匯出的書籍", "warning");
          return;
        }
        const body = document.createElement("div");
        body.style.display = "flex";
        body.style.flexDirection = "column";
        body.style.gap = "10px";

        const topRow = document.createElement("div");
        topRow.style.display = "flex";
        topRow.style.justifyContent = "space-between";
        topRow.style.alignItems = "center";
        topRow.style.flexWrap = "wrap";
        topRow.style.gap = "8px";

        const selBtns = document.createElement("div");
        selBtns.style.display = "flex";
        selBtns.style.gap = "6px";
        const btnAll = document.createElement("button");
        btnAll.type = "button";
        btnAll.className = "btn btn-secondary btn-sm";
        btnAll.textContent = "全選";
        const btnNone = document.createElement("button");
        btnNone.type = "button";
        btnNone.className = "btn btn-secondary btn-sm";
        btnNone.textContent = "全不選";
        selBtns.appendChild(btnAll);
        selBtns.appendChild(btnNone);

        const optLabel = document.createElement("label");
        optLabel.style.display = "flex";
        optLabel.style.alignItems = "center";
        optLabel.style.gap = "6px";
        optLabel.style.fontSize = "13px";
        optLabel.style.cursor = "pointer";
        const optCheck = document.createElement("input");
        optCheck.type = "checkbox";
        optCheck.checked = true;
        const optText = document.createElement("span");
        optText.textContent = "包含筆記與已讀進度";
        optLabel.appendChild(optCheck);
        optLabel.appendChild(optText);

        topRow.appendChild(selBtns);
        topRow.appendChild(optLabel);
        body.appendChild(topRow);

        const checkboxes = [];
        const listWrap = document.createElement("div");
        listWrap.style.display = "flex";
        listWrap.style.flexDirection = "column";
        listWrap.style.gap = "6px";

        for (let i = 0; i < state.books.length; i++) {
          const b = state.books[i];
          const item = document.createElement("div");
          item.className = "checklist-item";
          const lbl = document.createElement("label");
          const cb = document.createElement("input");
          cb.type = "checkbox";
          cb.checked = true;
          cb.setAttribute("data-book-id", b.id);
          checkboxes.push(cb);
          const span = document.createElement("span");
          span.textContent = b.title + "（" + b.chapters.length + " 章 / " + b.notes.length + " 筆記）";
          lbl.appendChild(cb);
          lbl.appendChild(span);
          item.appendChild(lbl);
          listWrap.appendChild(item);
        }
        body.appendChild(listWrap);

        btnAll.addEventListener("click", function () {
          for (let i = 0; i < checkboxes.length; i++) checkboxes[i].checked = true;
        });
        btnNone.addEventListener("click", function () {
          for (let i = 0; i < checkboxes.length; i++) checkboxes[i].checked = false;
        });

        const cancelBtn = document.createElement("button");
        cancelBtn.type = "button";
        cancelBtn.className = "btn btn-secondary";
        cancelBtn.textContent = "取消";
        cancelBtn.addEventListener("click", closeModal);

        const exportBtn = document.createElement("button");
        exportBtn.type = "button";
        exportBtn.className = "btn btn-primary";
        exportBtn.textContent = "確認匯出 JSON";
        exportBtn.addEventListener("click", function () {
          const selected = [];
          for (let i = 0; i < checkboxes.length; i++) {
            if (checkboxes[i].checked) {
              const id = checkboxes[i].getAttribute("data-book-id");
              const found = state.books.find(function (x) { return x.id === id; });
              if (found) selected.push(buildExportBook(found, optCheck.checked));
            }
          }
          if (selected.length === 0) {
            showToast("請至少勾選一本小說", "warning");
            return;
          }
          const payload = {
            version: 2,
            exportedAt: Date.now(),
            books: selected
          };
          const fname = selected.length === 1
            ? safeFilename(selected[0].title) + "_備份.json"
            : "小說合輯_" + selected.length + "本_備份.json";
          downloadJson(payload, fname);
          closeModal();
          showToast("已匯出 " + selected.length + " 本小說", "success");
        });

        createModalShell("匯出指定小說", body, [cancelBtn, exportBtn]);
      }

      /* =================================================================
         智慧合併匯入 JSON
         ================================================================= */
      function handleJsonFileSelected(file) {
        if (!file) return;
        const reader = new FileReader();
        reader.onload = function () {
          try {
            const parsed = JSON.parse(String(reader.result || ""));
            let incomingBooks = [];
            if (parsed && Array.isArray(parsed.books)) {
              incomingBooks = parsed.books;
            } else if (Array.isArray(parsed)) {
              incomingBooks = parsed;
            } else if (parsed && parsed.title && Array.isArray(parsed.chapters)) {
              incomingBooks = [parsed];
            } else {
              throw new Error("不支援的 JSON 結構，缺少 books 陣列。");
            }
            const normalized = incomingBooks.map(normalizeBook);
            if (normalized.length === 0) {
              showToast("此檔案中沒有包含任何書籍", "warning");
              return;
            }
            openImportPreviewModal(normalized);
          } catch (err) {
            showToast("解析 JSON 失敗：" + err.message, "error");
          }
        };
        reader.onerror = function () {
          showToast("讀取檔案失敗", "error");
        };
        reader.readAsText(file, "utf-8");
      }

      function mergeSingleBook(existing, incoming) {
        const chapterMap = {};
        const mergedChapters = [];
        for (let i = 0; i < existing.chapters.length; i++) {
          const ch = existing.chapters[i];
          chapterMap[ch.id] = { ...ch };
          mergedChapters.push(chapterMap[ch.id]);
        }
        for (let i = 0; i < incoming.chapters.length; i++) {
          const inc = incoming.chapters[i];
          if (chapterMap[inc.id]) {
            chapterMap[inc.id].title = inc.title;
            chapterMap[inc.id].content = inc.content;
            chapterMap[inc.id].read = Boolean(chapterMap[inc.id].read || inc.read);
          } else {
            mergedChapters.push({ ...inc });
          }
        }
        const noteIdSet = {};
        const mergedNotes = [];
        for (let i = 0; i < existing.notes.length; i++) {
          const n = existing.notes[i];
          noteIdSet[n.id] = true;
          mergedNotes.push({ ...n });
        }
        for (let i = 0; i < incoming.notes.length; i++) {
          const n = incoming.notes[i];
          if (!noteIdSet[n.id]) {
            mergedNotes.push({ ...n });
          }
        }
        return {
          ...existing,
          title: incoming.title || existing.title,
          author: incoming.author || existing.author,
          coverColor: incoming.coverColor || existing.coverColor,
          description: incoming.description || existing.description,
          updatedAt: Date.now(),
          lastReadChapterId: existing.lastReadChapterId || incoming.lastReadChapterId,
          lastReadScroll: existing.lastReadScroll || incoming.lastReadScroll,
          chapters: mergedChapters,
          notes: mergedNotes
        };
      }

      function openImportPreviewModal(incomingBooks) {
        const body = document.createElement("div");
        body.style.display = "flex";
        body.style.flexDirection = "column";
        body.style.gap = "10px";

        const summary = document.createElement("div");
        summary.style.fontSize = "13.5px";
        summary.style.color = "var(--text-secondary)";
        summary.textContent = "共偵測到 " + incomingBooks.length + " 本書。請確認每本書的匯入方式：";
        body.appendChild(summary);

        const strategies = {};

        for (let i = 0; i < incomingBooks.length; i++) {
          const inc = incomingBooks[i];
          const existing = state.books.find(function (b) { return b.id === inc.id; });
          const item = document.createElement("div");
          item.className = "import-item";

          const top = document.createElement("div");
          top.className = "import-item-top";

          const info = document.createElement("div");
          const titleEl = document.createElement("div");
          titleEl.style.fontWeight = "600";
          titleEl.style.fontSize = "14.5px";
          titleEl.textContent = inc.title;
          const subEl = document.createElement("div");
          subEl.style.fontSize = "12.5px";
          subEl.style.color = "var(--text-secondary)";
          subEl.textContent = inc.chapters.length + " 章節 ・ " + inc.notes.length + " 筆記";
          info.appendChild(titleEl);
          info.appendChild(subEl);

          const pill = document.createElement("span");
          pill.className = "pill " + (existing ? "pill-exist" : "pill-new");
          pill.textContent = existing ? "書櫃已存在" : "將新增至書櫃";
          top.appendChild(info);
          top.appendChild(pill);
          item.appendChild(top);

          if (existing) {
            strategies[inc.id] = "merge";
            const sel = document.createElement("select");
            sel.className = "form-select";
            const optMerge = document.createElement("option");
            optMerge.value = "merge";
            optMerge.textContent = "智慧合併（保留已讀進度與筆記）";
            const optCopy = document.createElement("option");
            optCopy.value = "copy";
            optCopy.textContent = "另存為新書";
            const optOverwrite = document.createElement("option");
            optOverwrite.value = "overwrite";
            optOverwrite.textContent = "覆蓋此書";
            sel.appendChild(optMerge);
            sel.appendChild(optCopy);
            sel.appendChild(optOverwrite);
            sel.addEventListener("change", function () {
              strategies[inc.id] = sel.value;
            });
            item.appendChild(sel);
          } else {
            strategies[inc.id] = "add";
          }

          body.appendChild(item);
        }

        const btnOverwriteAll = document.createElement("button");
        btnOverwriteAll.type = "button";
        btnOverwriteAll.className = "btn btn-danger-outline btn-sm";
        btnOverwriteAll.textContent = "覆蓋全部書櫃";
        btnOverwriteAll.addEventListener("click", function () {
          openConfirmModal(
            "二次確認：覆蓋全部書櫃",
            "這將清空目前書櫃中的所有書籍與筆記，並完全以此次匯入的 " + incomingBooks.length + " 本書取代。確定要繼續嗎？",
            "確定覆蓋全部",
            true,
            async function () {
              try {
                await idbClearAndPutBooks(incomingBooks);
                state.books = incomingBooks.slice();
                renderBookshelf();
                showToast("已覆蓋書櫃，共匯入 " + incomingBooks.length + " 本書", "success");
              } catch (err) {
                /* 已於 idbClearAndPutBooks 顯示錯誤 */
              }
            }
          );
        });

        const rightGroup = document.createElement("div");
        rightGroup.style.display = "flex";
        rightGroup.style.gap = "8px";

        const cancelBtn = document.createElement("button");
        cancelBtn.type = "button";
        cancelBtn.className = "btn btn-secondary";
        cancelBtn.textContent = "取消";
        cancelBtn.addEventListener("click", closeModal);

        const confirmBtn = document.createElement("button");
        confirmBtn.type = "button";
        confirmBtn.className = "btn btn-primary";
        confirmBtn.textContent = "確認匯入";
        confirmBtn.addEventListener("click", async function () {
          const toSave = [];
          const nextBooks = state.books.slice();

          for (let i = 0; i < incomingBooks.length; i++) {
            const inc = incomingBooks[i];
            const strat = strategies[inc.id] || "add";
            const idx = nextBooks.findIndex(function (b) { return b.id === inc.id; });

            if (strat === "merge" && idx !== -1) {
              const merged = mergeSingleBook(nextBooks[idx], inc);
              nextBooks[idx] = merged;
              toSave.push(merged);
            } else if (strat === "overwrite" && idx !== -1) {
              inc.updatedAt = Date.now();
              nextBooks[idx] = inc;
              toSave.push(inc);
            } else if (strat === "copy") {
              const copyBook = normalizeBook({
                ...inc,
                id: generateId("book"),
                title: inc.title + "（匯入副本）",
                updatedAt: Date.now()
              });
              nextBooks.push(copyBook);
              toSave.push(copyBook);
            } else {
              inc.updatedAt = Date.now();
              nextBooks.push(inc);
              toSave.push(inc);
            }
          }

          try {
            await idbPutBooksBulk(toSave);
            state.books = nextBooks;
            closeModal();
            renderBookshelf();
            showToast("已成功匯入並永久儲存 " + toSave.length + " 本書至 IndexedDB", "success");
          } catch (err) {
            /* 已於 idbPutBooksBulk 顯示錯誤 */
          }
        });

        rightGroup.appendChild(cancelBtn);
        rightGroup.appendChild(confirmBtn);

        createModalShell("匯入 JSON 預覽", body, [btnOverwriteAll, rightGroup], { spaceBetween: true });
      }

      /* =================================================================
         分集閱讀器渲染與互動
         ================================================================= */
      function openBookReader(bookId) {
        state.currentBookId = bookId;
        const book = getCurrentBook();
        if (!book) return;

        if (!book.lastReadChapterId && book.chapters.length > 0) {
          book.lastReadChapterId = book.chapters[0].id;
        }
        state.currentChapterId = book.lastReadChapterId;

        document.getElementById("bookshelfView").classList.add("hidden");
        document.getElementById("readerView").classList.remove("hidden");
        document.getElementById("readerBookTitle").textContent = book.title;

        renderToc();
        renderCurrentChapter(true);
        renderNotesPanel();
      }

      function backToShelf() {
        document.getElementById("settingsPopover").classList.add("hidden");
        document.getElementById("readerView").classList.add("hidden");
        document.getElementById("bookshelfView").classList.remove("hidden");
        renderBookshelf();
      }

      function renderToc() {
        const book = getCurrentBook();
        const tocList = document.getElementById("tocList");
        const keyword = (document.getElementById("tocSearchInput").value || "").trim().toLowerCase();
        tocList.innerHTML = "";
        if (!book) return;

        const filtered = book.chapters.filter(function (ch) {
          if (!keyword) return true;
          return (ch.title || "").toLowerCase().indexOf(keyword) !== -1;
        });

        for (let i = 0; i < filtered.length; i++) {
          const ch = filtered[i];
          const item = document.createElement("div");
          item.className = "chapter-item" + (ch.id === state.currentChapterId ? " active" : "");

          const main = document.createElement("div");
          main.className = "chapter-item-main";
          const dot = document.createElement("span");
          dot.className = "chapter-read-dot" + (ch.read ? " is-read" : "");
          const title = document.createElement("span");
          title.className = "chapter-item-title";
          title.textContent = ch.title;
          main.appendChild(dot);
          main.appendChild(title);
          main.addEventListener("click", function () {
            selectChapter(ch.id, 0);
          });

          const actions = document.createElement("div");
          actions.className = "chapter-item-actions";
          const btnEdit = document.createElement("button");
          btnEdit.type = "button";
          btnEdit.className = "btn-icon";
          btnEdit.textContent = "✎";
          btnEdit.title = "編輯章節";
          btnEdit.addEventListener("click", function (e) {
            e.stopPropagation();
            openChapterEditorModal(ch);
          });
          const btnDel = document.createElement("button");
          btnDel.type = "button";
          btnDel.className = "btn-icon";
          btnDel.textContent = "✕";
          btnDel.title = "刪除章節";
          btnDel.style.color = "var(--danger)";
          btnDel.addEventListener("click", function (e) {
            e.stopPropagation();
            openConfirmModal(
              "刪除章節",
              "確定要刪除「" + ch.title + "」嗎？",
              "確認刪除",
              true,
              async function () {
                book.chapters = book.chapters.filter(function (x) { return x.id !== ch.id; });
                if (state.currentChapterId === ch.id) {
                  state.currentChapterId = book.chapters[0] ? book.chapters[0].id : null;
                  book.lastReadChapterId = state.currentChapterId;
                  book.lastReadScroll = 0;
                }
                book.updatedAt = Date.now();
                await idbPutBook(book);
                renderToc();
                renderCurrentChapter(false);
                showToast("已刪除章節", "success");
              }
            );
          });
          actions.appendChild(btnEdit);
          actions.appendChild(btnDel);

          item.appendChild(main);
          item.appendChild(actions);
          tocList.appendChild(item);
        }
      }

      function selectChapter(chapterId, scrollTop) {
        const book = getCurrentBook();
        if (!book) return;
        state.currentChapterId = chapterId;
        book.lastReadChapterId = chapterId;
        book.lastReadScroll = typeof scrollTop === "number" ? scrollTop : 0;
        book.updatedAt = Date.now();
        idbPutBook(book).catch(function () {});

        renderToc();
        renderCurrentChapter(false, book.lastReadScroll);
        renderNotesPanel();
      }

      function renderCurrentChapter(restoreLastScroll, explicitScroll) {
        const book = getCurrentBook();
        const titleEl = document.getElementById("readerChapterTitle");
        const metaEl = document.getElementById("readerChapterMeta");
        const contentEl = document.getElementById("readerContent");
        const scrollArea = document.getElementById("readerScrollArea");
        const btnPrev = document.getElementById("btnPrevChapter");
        const btnNext = document.getElementById("btnNextChapter");
        const btnRead = document.getElementById("btnToggleReadStatus");

        if (!book || book.chapters.length === 0) {
          titleEl.textContent = "目前尚無章節";
          metaEl.textContent = "";
          contentEl.innerHTML = "<p style=\"color:var(--text-muted);\">請從左側目錄點擊「＋ 貼上新增」或「批次 .txt」加入章節。</p>";
          btnPrev.disabled = true;
          btnNext.disabled = true;
          return;
        }

        let idx = book.chapters.findIndex(function (c) { return c.id === state.currentChapterId; });
        if (idx === -1) {
          idx = 0;
          state.currentChapterId = book.chapters[0].id;
        }
        const ch = book.chapters[idx];
        titleEl.textContent = ch.title;

        const chWords = (ch.content || "").replace(/\s+/g, "").length;
        metaEl.textContent = "第 " + (idx + 1) + " / " + book.chapters.length + " 章 ・ " + formatNumber(chWords) + " 字 ・ " + (ch.read ? "已讀" : "未讀");

        contentEl.innerHTML = "";
        const paragraphs = (ch.content || "").split(/\r?\n+/);
        for (let i = 0; i < paragraphs.length; i++) {
          const text = paragraphs[i].trim();
          if (!text) continue;
          const p = document.createElement("p");
          p.textContent = text;
          contentEl.appendChild(p);
        }

        btnPrev.disabled = idx <= 0;
        btnNext.disabled = idx >= book.chapters.length - 1;
        btnRead.textContent = ch.read ? "標示為未讀" : "標示為已讀";

        state.isRestoringScroll = true;
        const targetScroll = restoreLastScroll
          ? (book.lastReadScroll || 0)
          : (typeof explicitScroll === "number" ? explicitScroll : 0);

        requestAnimationFrame(function () {
          scrollArea.scrollTop = targetScroll;
          setTimeout(function () {
            state.isRestoringScroll = false;
          }, 80);
        });
      }

      function openChapterEditorModal(existingChapter) {
        const book = getCurrentBook();
        if (!book) return;
        const isEdit = Boolean(existingChapter);

        const body = document.createElement("div");
        body.style.display = "flex";
        body.style.flexDirection = "column";
        body.style.gap = "12px";

        const titleField = document.createElement("div");
        titleField.className = "form-field";
        const tLbl = document.createElement("label");
        tLbl.textContent = "章節標題";
        const tInp = document.createElement("input");
        tInp.className = "form-input";
        tInp.value = isEdit ? existingChapter.title : ("第 " + (book.chapters.length + 1) + " 章");
        titleField.appendChild(tLbl);
        titleField.appendChild(tInp);

        const contentField = document.createElement("div");
        contentField.className = "form-field";
        const cLbl = document.createElement("label");
        cLbl.textContent = "內文";
        const cInp = document.createElement("textarea");
        cInp.className = "form-textarea";
        cInp.style.minHeight = "260px";
        cInp.value = isEdit ? existingChapter.content : "";
        cInp.placeholder = "在此貼上章節內容…";
        contentField.appendChild(cLbl);
        contentField.appendChild(cInp);

        body.appendChild(titleField);
        body.appendChild(contentField);

        const cancelBtn = document.createElement("button");
        cancelBtn.type = "button";
        cancelBtn.className = "btn btn-secondary";
        cancelBtn.textContent = "取消";
        cancelBtn.addEventListener("click", closeModal);

        const saveBtn = document.createElement("button");
        saveBtn.type = "button";
        saveBtn.className = "btn btn-primary";
        saveBtn.textContent = isEdit ? "儲存章節" : "新增章節";
        saveBtn.addEventListener("click", async function () {
          const t = tInp.value.trim();
          if (!t) {
            showToast("請輸入章節標題", "warning");
            return;
          }
          if (isEdit) {
            existingChapter.title = t;
            existingChapter.content = cInp.value;
          } else {
            const newCh = {
              id: generateId("ch"),
              title: t,
              content: cInp.value,
              read: false
            };
            book.chapters.push(newCh);
            state.currentChapterId = newCh.id;
            book.lastReadChapterId = newCh.id;
            book.lastReadScroll = 0;
          }
          book.updatedAt = Date.now();
          await idbPutBook(book);
          closeModal();
          renderToc();
          renderCurrentChapter(false);
          showToast(isEdit ? "已更新章節" : "已新增章節", "success");
        });

        createModalShell(isEdit ? "編輯章節" : "新增章節", body, [cancelBtn, saveBtn], { maxWidth: "680px" });
      }

      async function handleBatchTxtImport(fileList) {
        const book = getCurrentBook();
        if (!book || !fileList || fileList.length === 0) return;

        const files = Array.prototype.slice.call(fileList).sort(function (a, b) {
          return a.name.localeCompare(b.name, "zh-Hant");
        });

        const added = [];
        for (let i = 0; i < files.length; i++) {
          const f = files[i];
          const text = await f.text();
          const title = f.name.replace(/\.txt$/i, "").trim() || ("章節 " + (book.chapters.length + added.length + 1));
          added.push({
            id: generateId("ch_" + i),
            title: title,
            content: text,
            read: false
          });
        }
        book.chapters = book.chapters.concat(added);
        book.updatedAt = Date.now();
        await idbPutBook(book);
        renderToc();
        if (!state.currentChapterId && added[0]) {
          selectChapter(added[0].id, 0);
        }
        showToast("已批次匯入 " + added.length + " 個 .txt 章節", "success");
      }

      /* =================================================================
         右側書籤與筆記區
         ================================================================= */
      function renderNotesPanel() {
        const book = getCurrentBook();
        if (!book) return;

        const chapterList = document.getElementById("chapterNotesList");
        const allList = document.getElementById("allNotesList");
        chapterList.innerHTML = "";
        allList.innerHTML = "";

        const chNotes = book.notes
          .filter(function (n) { return n.chapterId === state.currentChapterId; })
          .sort(function (a, b) { return (b.createdAt || 0) - (a.createdAt || 0); });

        if (chNotes.length === 0) {
          chapterList.innerHTML = "<div style=\"text-align:center;color:var(--text-muted);font-size:13px;padding:24px 8px;\">本章尚無筆記或書籤</div>";
        } else {
          for (let i = 0; i < chNotes.length; i++) {
            chapterList.appendChild(buildNoteCard(book, chNotes[i], false));
          }
        }

        const kw = (document.getElementById("allNotesSearch").value || "").trim().toLowerCase();
        const tagFilter = document.getElementById("allNotesTagFilter").value;
        const filteredAll = book.notes
          .filter(function (n) {
            if (tagFilter !== "ALL" && n.tag !== tagFilter) return false;
            if (kw && (n.content || "").toLowerCase().indexOf(kw) === -1) return false;
            return true;
          })
          .sort(function (a, b) { return (b.createdAt || 0) - (a.createdAt || 0); });

        if (filteredAll.length === 0) {
          allList.innerHTML = "<div style=\"text-align:center;color:var(--text-muted);font-size:13px;padding:24px 8px;\">找不到符合的筆記</div>";
        } else {
          for (let i = 0; i < filteredAll.length; i++) {
            allList.appendChild(buildNoteCard(book, filteredAll[i], true));
          }
        }
      }

      function buildNoteCard(book, note, showChapterName) {
        const card = document.createElement("div");
        card.className = "note-card";

        const header = document.createElement("div");
        header.className = "note-card-header";
        const tag = document.createElement("span");
        tag.className = "note-tag";
        tag.textContent = note.tag || "書籤";
        const date = document.createElement("span");
        date.textContent = formatDate(note.createdAt);
        header.appendChild(tag);
        header.appendChild(date);

        const text = document.createElement("div");
        text.className = "note-text";
        text.textContent = note.content || "（位置書籤）";

        const footer = document.createElement("div");
        footer.className = "note-card-footer";

        const btnJump = document.createElement("button");
        btnJump.type = "button";
        btnJump.className = "btn btn-ghost btn-sm";
        if (showChapterName) {
          const ch = book.chapters.find(function (c) { return c.id === note.chapterId; });
          btnJump.textContent = "前往：" + (ch ? ch.title.slice(0, 12) : "章節");
        } else {
          btnJump.textContent = "跳轉位置";
        }
        btnJump.addEventListener("click", function () {
          selectChapter(note.chapterId, note.scrollY || 0);
        });

        const btnDel = document.createElement("button");
        btnDel.type = "button";
        btnDel.className = "btn btn-ghost btn-sm";
        btnDel.style.color = "var(--danger)";
        btnDel.textContent = "刪除";
        btnDel.addEventListener("click", async function () {
          book.notes = book.notes.filter(function (x) { return x.id !== note.id; });
          book.updatedAt = Date.now();
          await idbPutBook(book);
          renderNotesPanel();
          showToast("已刪除筆記", "success");
        });

        footer.appendChild(btnJump);
        footer.appendChild(btnDel);

        card.appendChild(header);
        card.appendChild(text);
        card.appendChild(footer);
        return card;
      }

      /* =================================================================
         事件綁定（嚴禁使用 inline onclick / onchange）
         ================================================================= */
      function bindEvents() {
        /* 書櫃 */
        document.getElementById("btnNewBook").addEventListener("click", function () {
          openBookEditorModal(null);
        });
        document.getElementById("btnTriggerImport").addEventListener("click", function () {
          document.getElementById("jsonImportInput").click();
        });
        document.getElementById("btnEmptyImport").addEventListener("click", function () {
          document.getElementById("jsonImportInput").click();
        });
        document.getElementById("jsonImportInput").addEventListener("change", function (e) {
          const file = e.target.files && e.target.files[0];
          if (file) handleJsonFileSelected(file);
          e.target.value = "";
        });
        document.getElementById("btnOpenMultiExport").addEventListener("click", openMultiExportModal);
        document.getElementById("btnShelfTheme").addEventListener("click", function () {
          const order = ["light", "sepia", "dark"];
          const next = order[(order.indexOf(state.prefs.theme) + 1) % order.length];
          state.prefs.theme = next;
          applyPrefs();
          savePrefs();
        });
        document.getElementById("shelfSearchInput").addEventListener("input", renderBookshelf);

        /* 閱讀器頂部 */
        document.getElementById("btnBackToShelf").addEventListener("click", backToShelf);
        document.getElementById("btnToggleToc").addEventListener("click", function () {
          document.getElementById("tocSidebar").classList.toggle("collapsed");
        });
        document.getElementById("btnCloseToc").addEventListener("click", function () {
          document.getElementById("tocSidebar").classList.add("collapsed");
        });
        document.getElementById("btnToggleNotes").addEventListener("click", function () {
          document.getElementById("notesSidebar").classList.toggle("collapsed");
        });
        document.getElementById("btnCloseNotes").addEventListener("click", function () {
          document.getElementById("notesSidebar").classList.add("collapsed");
        });
        document.getElementById("btnExportCurrentBook").addEventListener("click", function () {
          const b = getCurrentBook();
          if (b) exportSingleBook(b);
        });
        document.getElementById("btnToggleSettings").addEventListener("click", function () {
          document.getElementById("settingsPopover").classList.toggle("hidden");
        });

        /* 目錄區 */
        document.getElementById("tocSearchInput").addEventListener("input", renderToc);
        document.getElementById("btnAddChapter").addEventListener("click", function () {
          openChapterEditorModal(null);
        });
        document.getElementById("btnBatchTxt").addEventListener("click", function () {
          document.getElementById("txtImportInput").click();
        });
        document.getElementById("txtImportInput").addEventListener("change", function (e) {
          handleBatchTxtImport(e.target.files);
          e.target.value = "";
        });

        /* 閱讀區導覽與滾動記憶 */
        document.getElementById("btnPrevChapter").addEventListener("click", function () {
          const b = getCurrentBook();
          if (!b) return;
          const idx = b.chapters.findIndex(function (c) { return c.id === state.currentChapterId; });
          if (idx > 0) selectChapter(b.chapters[idx - 1].id, 0);
        });
        document.getElementById("btnNextChapter").addEventListener("click", function () {
          const b = getCurrentBook();
          if (!b) return;
          const idx = b.chapters.findIndex(function (c) { return c.id === state.currentChapterId; });
          if (idx >= 0 && idx < b.chapters.length - 1) {
            b.chapters[idx].read = true;
            selectChapter(b.chapters[idx + 1].id, 0);
          }
        });
        document.getElementById("btnToggleReadStatus").addEventListener("click", async function () {
          const b = getCurrentBook();
          if (!b) return;
          const ch = b.chapters.find(function (c) { return c.id === state.currentChapterId; });
          if (!ch) return;
          ch.read = !ch.read;
          b.updatedAt = Date.now();
          await idbPutBook(b);
          renderToc();
          renderCurrentChapter(true);
        });
        document.getElementById("readerScrollArea").addEventListener("scroll", function (e) {
          if (state.isRestoringScroll) return;
          const scrollY = Math.round(e.target.scrollTop);
          clearTimeout(state.scrollSaveTimer);
          state.scrollSaveTimer = setTimeout(function () {
            const b = getCurrentBook();
            if (!b) return;
            b.lastReadScroll = scrollY;
            idbPutBook(b).catch(function () {});
          }, 350);
        });

        /* 閱讀設定 */
        const swatches = document.querySelectorAll(".theme-swatch");
        for (let i = 0; i < swatches.length; i++) {
          swatches[i].addEventListener("click", function () {
            state.prefs.theme = this.getAttribute("data-theme-choice");
            applyPrefs();
            savePrefs();
          });
        }
        document.getElementById("btnFontDec").addEventListener("click", function () {
          state.prefs.fontSize = Math.max(13, state.prefs.fontSize - 1);
          applyPrefs();
          savePrefs();
        });
        document.getElementById("btnFontInc").addEventListener("click", function () {
          state.prefs.fontSize = Math.min(30, state.prefs.fontSize + 1);
          applyPrefs();
          savePrefs();
        });
        document.getElementById("btnLineDec").addEventListener("click", function () {
          state.prefs.lineHeight = Math.max(1.4, Number((state.prefs.lineHeight - 0.1).toFixed(1)));
          applyPrefs();
          savePrefs();
        });
        document.getElementById("btnLineInc").addEventListener("click", function () {
          state.prefs.lineHeight = Math.min(2.6, Number((state.prefs.lineHeight + 0.1).toFixed(1)));
          applyPrefs();
          savePrefs();
        });
        document.getElementById("btnFontSerif").addEventListener("click", function () {
          state.prefs.fontFamily = "serif";
          applyPrefs();
          savePrefs();
        });
        document.getElementById("btnFontSans").addEventListener("click", function () {
          state.prefs.fontFamily = "sans";
          applyPrefs();
          savePrefs();
        });

        /* 右側筆記 */
        document.getElementById("tabChapterNotes").addEventListener("click", function () {
          state.notesTab = "chapter";
          this.classList.add("active");
          document.getElementById("tabAllNotes").classList.remove("active");
          document.getElementById("chapterNotesPanel").classList.remove("hidden");
          document.getElementById("allNotesPanel").classList.add("hidden");
        });
        document.getElementById("tabAllNotes").addEventListener("click", function () {
          state.notesTab = "all";
          this.classList.add("active");
          document.getElementById("tabChapterNotes").classList.remove("active");
          document.getElementById("allNotesPanel").classList.remove("hidden");
          document.getElementById("chapterNotesPanel").classList.add("hidden");
          renderNotesPanel();
        });
        document.getElementById("btnQuickBookmark").addEventListener("click", async function () {
          const b = getCurrentBook();
          if (!b || !state.currentChapterId) return;
          const scrollY = Math.round(document.getElementById("readerScrollArea").scrollTop);
          const note = {
            id: generateId("note"),
            chapterId: state.currentChapterId,
            scrollY: scrollY,
            tag: "書籤",
            content: "位置記錄（捲動位置 " + scrollY + "px）",
            createdAt: Date.now()
          };
          b.notes.push(note);
          b.updatedAt = Date.now();
          await idbPutBook(b);
          renderNotesPanel();
          showToast("已記錄目前閱讀位置", "success");
        });
        document.getElementById("btnSaveNote").addEventListener("click", async function () {
          const b = getCurrentBook();
          if (!b || !state.currentChapterId) return;
          const content = document.getElementById("noteContentInput").value.trim();
          if (!content) {
            showToast("請輸入筆記內容", "warning");
            return;
          }
          const scrollY = Math.round(document.getElementById("readerScrollArea").scrollTop);
          const note = {
            id: generateId("note"),
            chapterId: state.currentChapterId,
            scrollY: scrollY,
            tag: document.getElementById("noteTagInput").value,
            content: content,
            createdAt: Date.now()
          };
          b.notes.push(note);
          b.updatedAt = Date.now();
          await idbPutBook(b);
          document.getElementById("noteContentInput").value = "";
          renderNotesPanel();
          showToast("已新增筆記", "success");
        });
        document.getElementById("allNotesSearch").addEventListener("input", renderNotesPanel);
        document.getElementById("allNotesTagFilter").addEventListener("change", renderNotesPanel);
      }

      /* =================================================================
         應用程式啟動
         ================================================================= */
      async function init() {
        bindEvents();
        try {
          state.db = await openDatabase();
          const savedPrefs = await idbGetMeta("prefs");
          if (savedPrefs && typeof savedPrefs === "object") {
            state.prefs = { ...DEFAULT_PREFS, ...savedPrefs };
          }
          applyPrefs();

          state.books = (await idbGetAllBooks()).map(normalizeBook);
          if (state.books.length === 0) {
            await migrateLegacyLocalStorage();
          }
          renderBookshelf();
          updateDbStatus("ok", "已自動儲存於瀏覽器");
        } catch (err) {
          updateDbStatus("error", "資料庫初始化失敗");
          showToast("IndexedDB 初始化失敗：" + err.message, "error");
        }
      }

      if (document.readyState === "loading") {
        document.addEventListener("DOMContentLoaded", init);
      } else {
        init();
      }
    })();
  </script>
</body>
</html>
