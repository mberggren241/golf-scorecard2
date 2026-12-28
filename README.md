# golf-scorecard2
Golf Course App
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
  <title>Golf Scorecard & Stat Tracker v4.6</title> How does this screenshot I have get populated? And should we populate it with any of the data that I had you analyze today? 
  <style>
    :root {
      --bg: #07130e;
      --welcome-bg: #264d1e;
      --card-bg: #0f231b;
      --card-border: #1b3d30;
      --accent: #10b981;
      --accent-dim: #059669;
      --blue-btn: #0284c7;
      --blue-border: #38bdf8;
      --amber-btn: #d97706;
      --amber-border: #fbbf24;
      --purple-btn: #7c3aed;
      --purple-border: #c4b5fd;
      --orange-card-btn: #f97316;
      --orange-card-border: #fdba74;
      --text: #f0fdf4;
      --text-muted: #86efac;
      --text-dim: #9ca3af;
      --pill-bg: #132e23;
      --danger: #dc2626;
    }
- {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }
    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      -webkit-user-select: none;
      user-select: none;
    }
    button, select, input, textarea {
      font-family: inherit;
    }

    /* ================= VIEW CONTAINERS ================= */
    .screen {
      display: none;
      min-height: 100vh;
    }
    .screen.active {
      display: block;
    }

    /* ================= 1. WELCOME SCREEN ================= */
    #welcomeScreen {
      background: linear-gradient(180deg, #2d5a22 0%, #1d3c16 100%);
      padding: 18px 14px 40px 14px;
    }
    .welcome-container {
      max-width: 640px;
      margin: 0 auto;
    }
    .welcome-header {
      text-align: center;
      margin-bottom: 14px;
      position: relative;
    }
    .welcome-title {
      font-size: 25px;
      font-weight: 700;
      font-style: italic;
      color: #ffffff;
      text-shadow: 0 2px 4px rgba(0,0,0,0.4);
    }
    .welcome-sub-row {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      margin-top: 4px;
      flex-wrap: wrap;
    }
    .welcome-ver {
      font-size: 12px;
      font-weight: 700;
      color: #bbf7d0;
      letter-spacing: 0.5px;
    }
    .gh-pill-btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: rgba(6, 24, 15, 0.85);
      border: 1px solid rgba(134, 239, 172, 0.55);
      color: #ecfdf5;
      border-radius: 999px;
      padding: 3px 10px;
      font-size: 11px;
      font-weight: 800;
      cursor: pointer;
      touch-action: manipulation;
    }
    .gh-pill-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #94a3b8;
      display: inline-block;
    }
    .gh-pill-dot.synced { background: #34d399; }
    .gh-pill-dot.syncing { background: #fbbf24; animation: pulseDot 1s infinite; }
    .gh-pill-dot.error { background: #f87171; }
    @keyframes pulseDot {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.35; }
    }

    /* Top 4 Action Buttons */
    .welcome-nav-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 10px;
    }
    @media (min-width: 520px) {
      .welcome-nav-grid {
        grid-template-columns: 1fr 1fr 1fr 1fr;
      }
    }
    .w-nav-btn {
      padding: 11px 6px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 800;
      color: #fff;
      border: 1.5px solid rgba(255,255,255,0.25);
      cursor: pointer;
      box-shadow: 0 3px 8px rgba(0,0,0,0.35);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 4px;
      touch-action: manipulation;
    }
    .w-btn-blue {
      background: linear-gradient(180deg, #0ea5e9 0%, #0369a1 100%);
      border-color: #7dd3fc;
    }
    .w-btn-amber {
      background: linear-gradient(180deg, #f59e0b 0%, #b45309 100%);
      border-color: #fde68a;
    }
    .w-btn-green {
      background: linear-gradient(180deg, #10b981 0%, #047857 100%);
      border-color: #6ee7b7;
    }
    .w-btn-purple {
      background: linear-gradient(180deg, #8b5cf6 0%, #5b21b6 100%);
      border-color: #ddd6fe;
    }

    /* Manage Courses & Sync Bar */
    .sync-launch-btn {
      width: 100%;
      padding: 11px 12px;
      border-radius: 10px;
      background: rgba(6, 24, 15, 0.72);
      border: 1.5px solid #86efac;
      color: #ecfdf5;
      font-size: 14px;
      font-weight: 800;
      cursor: pointer;
      margin-bottom: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      box-shadow: 0 3px 10px rgba(0,0,0,0.3);
      touch-action: manipulation;
    }

    /* Golf Videos Launch Button */
    .videos-launch-btn {
      width: 100%;
      padding: 11px 12px;
      border-radius: 10px;
      background: linear-gradient(180deg, #e11d48 0%, #9f1239 100%);
      border: 1.5px solid #fda4af;
      color: #ffffff;
      font-size: 14px;
      font-weight: 800;
      cursor: pointer;
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      box-shadow: 0 3px 10px rgba(0,0,0,0.35);
      touch-action: manipulation;
    }
    .videos-launch-btn:active {
      transform: scale(0.99);
    }

    .section-heading {
      text-align: center;
      font-size: 22px;
      font-weight: 800;
      color: #ffffff;
      margin-bottom: 12px;
      text-shadow: 0 1px 3px rgba(0,0,0,0.4);
    }

    /* State Section Grouping */
    .state-group {
      margin-bottom: 18px;
    }
    .state-group-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: rgba(6, 24, 15, 0.78);
      border: 1px solid rgba(134, 239, 172, 0.45);
      border-radius: 10px;
      padding: 8px 14px;
      margin-bottom: 10px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.28);
    }
    .state-group-title {
      font-size: 15px;
      font-weight: 800;
      color: #ecfdf5;
      letter-spacing: 0.4px;
    }
    .state-group-count {
      font-size: 11px;
      font-weight: 800;
      color: #042f2e;
      background: #86efac;
      padding: 2px 8px;
      border-radius: 999px;
    }
    .state-course-stack {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    /* Welcome Screen Course Cards */
    .course-list {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }
    .course-card-wrap {
      position: relative;
    }
    .place-card {
      display: flex;
      align-items: stretch;
      background: #f8fafc;
      color: #1f2937;
      border-radius: 16px;
      overflow: hidden;
      height: 112px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.38);
      border: 1.5px solid rgba(255,255,255,0.45);
      cursor: pointer;
      transition: transform 0.12s ease;
    }
    .place-card:active {
      transform: scale(0.985);
    }
    .place-photo-box {
      width: 41%;
      min-width: 132px;
      max-width: 185px;
      position: relative;
      background: linear-gradient(135deg, #14532d 0%, #15803d 55%, #0284c7 100%);
      flex-shrink: 0;
      overflow: hidden;
    }
    .place-photo-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }
    .place-photo-fallback {
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: #ecfdf5;
      padding: 8px;
      text-align: center;
      background: radial-gradient(circle at 30% 25%, #22c55e 0%, #15803d 48%, #064e3b 100%);
    }
    .place-photo-fallback .golf-icon {
      font-size: 28px;
      margin-bottom: 4px;
      filter: drop-shadow(0 2px 3px rgba(0,0,0,0.35));
    }
    .place-photo-fallback .golf-par-tag {
      font-size: 10px;
      font-weight: 800;
      letter-spacing: 0.4px;
      background: rgba(0,0,0,0.35);
      padding: 2px 7px;
      border-radius: 999px;
    }
    .place-info-box {
      flex: 1;
      padding: 12px 14px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      min-width: 0;
    }
    .place-title {
      font-size: 16px;
      font-weight: 700;
      color: #111827;
      line-height: 1.25;
      margin-bottom: 4px;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }
    .place-address {
      font-size: 12.5px;
      font-weight: 500;
      color: #6b7280;
      line-height: 1.35;
      margin-bottom: 5px;
    }
    .place-map-link {
      font-size: 12.5px;
      font-weight: 600;
      color: #0d9488;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 4px;
      width: fit-content;
    }
    .place-map-link:hover {
      text-decoration: underline;
    }
    .cc-custom-badge {
      display: inline-block;
      background: #0284c7;
      color: #fff;
      font-size: 9px;
      font-weight: 800;
      padding: 1px 6px;
      border-radius: 4px;
      margin-left: 6px;
      vertical-align: middle;
    }
    .delete-custom-course-btn {
      position: absolute;
      top: 6px;
      left: 6px;
      background: rgba(220, 38, 38, 0.92);
      color: #fff;
      border: 1px solid rgba(255,255,255,0.65);
      border-radius: 6px;
      padding: 3px 7px;
      font-size: 10px;
      font-weight: 800;
      cursor: pointer;
      z-index: 5;
      touch-action: manipulation;
    }
    .change-photo-btn {
      position: absolute;
      bottom: 6px;
      left: 6px;
      background: rgba(15, 23, 42, 0.85);
      color: #f0fdf4;
      border: 1px solid rgba(255,255,255,0.65);
      border-radius: 6px;
      padding: 3px 7px;
      font-size: 10px;
      font-weight: 800;
      cursor: pointer;
      z-index: 5;
      touch-action: manipulation;
    }
    .change-photo-btn:active {
      background: #0284c7;
    }

    /* ================= GOLF VIDEOS SCREEN ================= */
    #videosScreen {
      background: linear-gradient(180deg, #2d5a22 0%, #1d3c16 100%);
      padding: 16px 14px 44px 14px;
    }
    .videos-container {
      max-width: 640px;
      margin: 0 auto;
    }
    .videos-top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      padding-bottom: 10px;
      margin-bottom: 12px;
      border-bottom: 1px solid rgba(134, 239, 172, 0.35);
    }
    .videos-page-title {
      font-size: 21px;
      font-weight: 800;
      color: #ffffff;
      text-shadow: 0 1px 3px rgba(0,0,0,0.4);
    }
    .video-add-box {
      background: rgba(6, 24, 15, 0.82);
      border: 1.5px solid rgba(134, 239, 172, 0.45);
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 16px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.3);
    }
    .video-add-heading {
      font-size: 13px;
      font-weight: 800;
      color: #86efac;
      margin-bottom: 8px;
      text-transform: uppercase;
      letter-spacing: 0.4px;
    }
    .video-form-row {
      display: grid;
      grid-template-columns: 1fr 130px;
      gap: 8px;
      margin-bottom: 8px;
    }
    .video-input, .video-cat-select {
      width: 100%;
      background: #091a13;
      border: 1px solid #2b5944;
      color: #f0fdf4;
      padding: 9px 10px;
      border-radius: 8px;
      font-size: 13px;
      font-weight: 600;
      outline: none;
    }
    .video-input::placeholder {
      color: #6b7280;
    }
    .video-input:focus, .video-cat-select:focus {
      border-color: #34d399;
    }
    .video-add-submit {
      width: 100%;
      padding: 10px 12px;
      border-radius: 8px;
      background: linear-gradient(180deg, #10b981 0%, #047857 100%);
      border: 1.5px solid #6ee7b7;
      color: #ffffff;
      font-size: 13.5px;
      font-weight: 800;
      cursor: pointer;
      touch-action: manipulation;
    }
    .video-add-submit:active {
      transform: scale(0.99);
    }
    .video-cat-group {
      margin-bottom: 16px;
    }
    .video-cat-stack {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
    .video-tile-wrap {
      position: relative;
    }
    .video-tile {
      display: flex;
      align-items: stretch;
      background: #f8fafc;
      color: #1f2937;
      border-radius: 11px;
      overflow: hidden;
      height: 66px;
      box-shadow: 0 3px 10px rgba(0,0,0,0.34);
      border: 1.5px solid rgba(255,255,255,0.5);
      cursor: pointer;
      transition: transform 0.12s ease;
    }
    .video-tile:active {
      transform: scale(0.985);
    }
    .video-thumb-box {
      width: 112px;
      min-width: 112px;
      position: relative;
      background: #0f172a;
      flex-shrink: 0;
      overflow: hidden;
    }
    .video-thumb-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }
    .video-thumb-fallback {
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: #ffffff;
      font-size: 10px;
      font-weight: 800;
      letter-spacing: 0.3px;
      text-align: center;
      padding: 4px;
    }
    .video-thumb-fallback.fb-bg {
      background: linear-gradient(135deg, #1d4ed8 0%, #1e3a8a 100%);
    }
    .video-thumb-fallback.yt-bg {
      background: linear-gradient(135deg, #dc2626 0%, #7f1d1d 100%);
    }
    .video-thumb-fallback.web-bg {
      background: linear-gradient(135deg, #0f766e 0%, #134e4a 100%);
    }
    .video-play-badge {
      position: absolute;
      right: 5px;
      bottom: 5px;
      background: rgba(0, 0, 0, 0.78);
      color: #ffffff;
      font-size: 9px;
      font-weight: 800;
      padding: 2px 5px;
      border-radius: 4px;
      pointer-events: none;
    }
    .video-info-box {
      flex: 1;
      padding: 7px 54px 7px 10px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      min-width: 0;
    }
    .video-tile-title {
      font-size: 13.5px;
      font-weight: 700;
      color: #111827;
      line-height: 1.25;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }
    .video-tile-source {
      font-size: 11px;
      font-weight: 600;
      color: #0d9488;
      margin-top: 2px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .video-tile-actions {
      position: absolute;
      top: 6px;
      right: 6px;
      display: flex;
      flex-direction: column;
      gap: 4px;
      z-index: 5;
    }
    .video-mini-btn {
      border: none;
      border-radius: 5px;
      padding: 3px 6px;
      font-size: 10px;
      font-weight: 800;
      cursor: pointer;
      touch-action: manipulation;
      line-height: 1.1;
    }
    .video-del-btn {
      background: rgba(220, 38, 38, 0.92);
      color: #ffffff;
    }
    .video-cam-btn {
      background: rgba(15, 23, 42, 0.85);
      color: #f0fdf4;
    }

    /* Full 18-Hole Scorecard Sheet on Tee Selection Screen */
    .scorecard-sheet {
      background: #ffffff;
      color: #111827;
      border-radius: 8px;
      overflow: hidden;
      box-shadow: 0 5px 15px rgba(0,0,0,0.4);
      border: 2px solid #e5e7eb;
    }
    .cc-header {
      background: #f8fafc;
      padding: 8px 10px 6px 10px;
      text-align: center;
      border-bottom: 1px solid #cbd5e1;
    }
    .cc-title {
      font-size: 15px;
      font-weight: 900;
      letter-spacing: 0.4px;
      text-transform: uppercase;
      color: #14532d;
    }
    .cc-sub {
      font-size: 10.5px;
      font-weight: 700;
      color: #475569;
      margin-top: 2px;
    }
    .table-scroll-wrap {
      width: 100%;
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
    }
    .full-scorecard-table {
      width: 100%;
      min-width: 580px;
      border-collapse: collapse;
      font-size: 9.5px;
      text-align: center;
    }
    .full-scorecard-table th, .full-scorecard-table td {
      border: 1px solid #cbd5e1;
      padding: 3px 2px;
      font-weight: 700;
      white-space: nowrap;
    }
    .full-scorecard-table th {
      background: #143626;
      color: #ffffff;
    }
    .full-scorecard-table td.tee-name-col,
    .full-scorecard-table th.tee-name-col {
      position: sticky;
      left: 0;
      z-index: 2;
      padding-left: 5px;
      padding-right: 5px;
      text-align: center;
      font-weight: 800;
    }
    .col-summary-cell {
      font-weight: 900 !important;
      border-left: 1.5px solid #94a3b8 !important;
      border-right: 1.5px solid #94a3b8 !important;
    }
    .row-par { background: #fef9c3; color: #0f172a; }
    .row-par td.tee-name-col { background: #fef08a; color: #0f172a; }
    .row-hcp { background: #f8fafc; color: #334155; }
    .row-hcp td.tee-name-col { background: #e2e8f0; color: #0f172a; }
    .tee-black { background: #18181b; color: #ffffff; }
    .tee-blue { background: #1d4ed8; color: #ffffff; }
    .tee-white { background: #ffffff; color: #111827; }
    .tee-green { background: #15803d; color: #ffffff; }
    .tee-gold { background: #eab308; color: #111827; }
    .tee-orange { background: #ea580c; color: #ffffff; }
    .tee-red { background: #dc2626; color: #ffffff; }

    .generic-card-btn {
      background: #1b3d18;
      border: 2px solid #ffffff;
      color: #ffffff;
      border-radius: 10px;
      padding: 15px;
      text-align: center;
      font-size: 19px;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 4px 12px rgba(0,0,0,0.35);
      margin-top: 6px;
    }

    .load-open-btn {
      display: none;
      width: 100%;
      margin-top: 14px;
      padding: 15px;
      border-radius: 10px;
      background: linear-gradient(180deg, #0ea5e9 0%, #0369a1 100%);
      border: 2px solid #bae6fd;
      color: #ffffff;
      font-size: 17px;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 4px 14px rgba(0,0,0,0.45);
    }

    /* ================= 2. TEE SELECTION SCREEN ================= */
    #teeScreen {
      background: linear-gradient(180deg, #2d5a22 0%, #1d3c16 100%);
      padding: 18px 12px 40px 12px;
    }
    .tee-container {
      max-width: 720px;
      margin: 0 auto;
    }
    .tee-select-heading {
      text-align: center;
      font-size: 22px;
      font-weight: 800;
      color: #fff;
      margin: 16px 0 10px 0;
      text-decoration: underline;
    }
    .date-picker-box {
      background: rgba(7, 19, 14, 0.7);
      border: 1px solid #86efac;
      border-radius: 10px;
      padding: 10px 12px;
      margin-bottom: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .date-picker-box label {
      font-size: 13px;
      font-weight: 700;
      color: #dcfce7;
    }
    .date-picker-box input {
      background: #0f231b;
      border: 1px solid #34d399;
      color: #fff;
      padding: 6px 10px;
      border-radius: 6px;
      font-size: 14px;
      font-weight: 700;
    }
    .tee-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-bottom: 18px;
    }
    .tee-option {
      background: rgba(15, 35, 27, 0.85);
      border: 2px solid rgba(255,255,255,0.25);
      border-radius: 10px;
      padding: 13px 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      cursor: pointer;
      color: #fff;
      font-size: 15px;
      font-weight: 700;
    }
    .tee-option.selected {
      background: #064e3b;
      border-color: #34d399;
      box-shadow: 0 0 0 2px #34d399;
    }
    .tee-dot {
      display: inline-block;
      width: 12px;
      height: 12px;
      border-radius: 50%;
      margin-right: 8px;
      border: 1px solid #fff;
    }
    .tee-action-btn {
      width: 100%;
      padding: 15px;
      border-radius: 10px;
      font-size: 17px;
      font-weight: 800;
      border: 1.5px solid #7dd3fc;
      background: linear-gradient(180deg, #0ea5e9 0%, #0369a1 100%);
      color: #fff;
      cursor: pointer;
      margin-bottom: 10px;
    }
    .tee-action-btn:disabled {
      background: #4b5563;
      border-color: #6b7280;
      color: #9ca3af;
      cursor: not-allowed;
      opacity: 0.7;
    }
    .tee-return-btn {
      width: 100%;
      padding: 14px;
      border-radius: 10px;
      font-size: 16px;
      font-weight: 700;
      border: 1.5px solid rgba(255,255,255,0.35);
      background: rgba(15, 35, 27, 0.9);
      color: #e2e8f0;
      cursor: pointer;
    }

    /* ================= 3. SCORING SCREEN ================= */
    #scoringScreen {
      background: var(--bg);
      padding: 10px 12px calc(105px + env(safe-area-inset-bottom, 20px)) 12px;
    }
    .scoring-top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-bottom: 8px;
      margin-bottom: 8px;
      border-bottom: 1px solid var(--card-border);
      gap: 8px;
    }
    .course-banner-info {
      font-size: 12px;
      font-weight: 700;
      color: #a7f3d0;
      line-height: 1.3;
    }
    .home-mini-btn {
      background: #132e23;
      border: 1px solid var(--card-border);
      color: #a7f3d0;
      padding: 6px 10px;
      border-radius: 7px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
      white-space: nowrap;
    }

    /* Hole Rail */
    .hole-nav {
      display: flex;
      gap: 6px;
      overflow-x: auto;
      padding-bottom: 8px;
      margin-bottom: 10px;
      scrollbar-width: none;
    }
    .hole-nav::-webkit-scrollbar { display: none; }
    .hole-pill {
      min-width: 48px;
      height: 50px;
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 8px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      flex-shrink: 0;
    }
    .hole-pill .h-num { font-size: 11px; color: var(--text-dim); font-weight: 700; }
    .hole-pill .h-par { font-size: 13px; font-weight: 800; color: #34d399; margin-top: 2px; }
    .hole-pill.active {
      background: var(--accent);
      border-color: var(--accent);
    }
    .hole-pill.active .h-num,
    .hole-pill.active .h-par {
      color: #042f2e;
      font-weight: 900;
    }

    .hole-card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 14px;
      padding: 14px;
      max-width: 640px;
      margin: 0 auto;
    }
    .hole-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--card-border);
    }
    .hole-label { font-size: 24px; font-weight: 900; }
    .hcp-tag { font-size: 12px; color: var(--text-dim); font-weight: 700; margin-left: 6px; }
    .total-yards-box {
      display: flex;
      align-items: center;
      gap: 4px;
      background: #091a13;
      padding: 5px 10px;
      border-radius: 8px;
      border: 1px solid var(--card-border);
    }
    .total-yards-box input {
      background: transparent;
      border: none;
      color: #34d399;
      font-size: 19px;
      font-weight: 800;
      width: 56px;
      text-align: right;
      outline: none;
    }

    .field-group { margin-bottom: 13px; }
    .field-label {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: var(--text-muted);
      margin-bottom: 6px;
      display: block;
      font-weight: 700;
    }
    .btn-row { display: flex; gap: 8px; }
    .select-btn {
      flex: 1;
      background: var(--pill-bg);
      border: 1px solid var(--card-border);
      color: #e2e8f0;
      padding: 10px 6px;
      border-radius: 8px;
      font-size: 14px;
      font-weight: 700;
      text-align: center;
      cursor: pointer;
    }
    .select-btn.active {
      background: var(--accent);
      color: #042f2e;
      border-color: var(--accent);
      font-weight: 900;
    }

    .tee-green-bar {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 8px;
      margin-bottom: 10px;
    }
    .tg-btn {
      background: linear-gradient(180deg, #0284c7 0%, #0369a1 100%);
      border: 1.5px solid #38bdf8;
      color: #ffffff;
      padding: 11px 6px;
      border-radius: 9px;
      font-size: 13px;
      font-weight: 800;
      cursor: pointer;
      text-align: center;
      line-height: 1.2;
      touch-action: manipulation;
    }
    .tg-btn.locked {
      background: #065f46;
      border-color: #34d399;
      color: #ecfdf5;
    }
    .tg-btn.locking,
    .calc-dist-btn.locking {
      background: linear-gradient(180deg, #d97706 0%, #b45309 100%);
      border-color: #fbbf24;
      color: #ffffff;
    }
    .tg-distance-box {
      background: #0f172a;
      border: 1.5px solid #1e3a5f;
      border-radius: 9px;
      padding: 8px 6px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
    }
    .tg-distance-label {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.4px;
      color: #64748b;
      font-weight: 700;
    }
    .tg-distance-val {
      font-size: 14px;
      font-weight: 800;
      color: #38bdf8;
      margin-top: 2px;
    }

    .gps-lock-banner {
      display: none;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      background: #1c1917;
      border: 1.5px solid #f59e0b;
      border-radius: 9px;
      padding: 9px 11px;
      margin-bottom: 12px;
      font-size: 12px;
      font-weight: 700;
      color: #fef3c7;
    }
    .gps-lock-banner.visible {
      display: flex;
    }
    .gps-override-btn {
      background: #f59e0b;
      color: #1c1917;
      border: none;
      border-radius: 6px;
      padding: 6px 9px;
      font-size: 11px;
      font-weight: 900;
      cursor: pointer;
      white-space: nowrap;
      flex-shrink: 0;
    }

    .shot-grid-row {
      display: grid;
      grid-template-columns: 1.35fr 0.75fr 0.9fr;
      gap: 6px;
      align-items: center;
    }
    .club-select {
      width: 100%;
      background: #091a13;
      border: 1px solid var(--card-border);
      color: #fff;
      padding: 10px 6px;
      border-radius: 8px;
      font-size: 13px;
      font-weight: 600;
      outline: none;
    }
    .hit-display {
      background: #091a13;
      border: 1px solid var(--card-border);
      border-radius: 8px;
      padding: 10px 4px;
      text-align: center;
      font-size: 13px;
      font-weight: 800;
      color: #9ca3af;
      white-space: nowrap;
    }
    .hit-display.has-val {
      border-color: #34d399;
      color: #34d399;
      background: #06281e;
    }
    .hit-err {
      display: block;
      font-size: 10px;
      font-weight: 700;
      color: #6ee7b7;
      margin-top: 1px;
    }
    .btn-acc {
      display: block;
      font-size: 10px;
      font-weight: 700;
      opacity: 0.9;
    }
    .calc-dist-btn {
      background: linear-gradient(180deg, #0284c7 0%, #0369a1 100%);
      border: 1px solid #38bdf8;
      color: #fff;
      padding: 10px 6px;
      border-radius: 8px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
      text-align: center;
      line-height: 1.15;
    }
    .calc-dist-btn.measured {
      background: #065f46;
      border-color: #34d399;
    }

    .played-toggle {
      width: 100%;
      margin-bottom: 12px;
      padding: 7px 8px;
      border-radius: 8px;
      border: 1px dashed #4b5563;
      background: transparent;
      color: #9ca3af;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
      touch-action: manipulation;
    }
    .played-toggle.counted {
      border: 1px solid #34d399;
      background: rgba(16, 185, 129, 0.12);
      color: #34d399;
    }
    .hole-pill.played .h-num::after { content: " ✓"; color: #34d399; }
    .hole-pill.active.played .h-num::after { color: #042f2e; }

    .hole-footer-grid {
      display: grid;
      grid-template-columns: 1fr 1fr 1.15fr;
      gap: 8px;
      margin-top: 8px;
      align-items: end;
    }
    .counter-row { display: flex; align-items: center; justify-content: center; gap: 6px; }
    .counter-btn {
      width: 38px;
      height: 44px;
      background: var(--pill-bg);
      border: 1px solid var(--card-border);
      border-radius: 8px;
      color: #fff;
      font-size: 20px;
      font-weight: 800;
      cursor: pointer;
      touch-action: manipulation;
    }
    .counter-val {
      min-width: 28px;
      font-size: 21px;
      font-weight: 900;
      text-align: center;
      color: #34d399;
    }
    .view-scorecard-card-btn {
      width: 100%;
      height: 44px;
      background: linear-gradient(180deg, #fb923c 0%, #ea580c 100%);
      border: 1.5px solid #fed7aa;
      border-radius: 9px;
      color: #ffffff;
      font-size: 13px;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 3px 10px rgba(234, 88, 12, 0.35);
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 0 6px;
      line-height: 1.15;
      touch-action: manipulation;
    }
    .view-scorecard-card-btn:active {
      transform: scale(0.98);
    }

    /* Bottom Bar */
    .bottom-bar {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      background: #06110c;
      border-top: 1px solid var(--card-border);
      padding: 10px 12px calc(14px + env(safe-area-inset-bottom, 16px)) 12px;
      display: flex;
      gap: 8px;
      z-index: 1000;
    }
    .nav-action-btn {
      flex: 1;
      padding: 13px 8px;
      border-radius: 8px;
      border: 1px solid var(--card-border);
      background: #0f231b;
      color: #fff;
      font-size: 14px;
      font-weight: 800;
      cursor: pointer;
      text-align: center;
    }
    .done-btn {
      background: var(--accent);
      color: #042f2e;
      border-color: var(--accent);
    }

    /* ================= 4. PRACTICE GUIDES SCREEN ================= */
    #guidesScreen {
      background: var(--bg);
      padding: 14px 12px 44px 12px;
    }
    .guides-container {
      max-width: 680px;
      margin: 0 auto;
    }
    .guides-top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      padding-bottom: 10px;
      margin-bottom: 12px;
      border-bottom: 1px solid var(--card-border);
    }
    .guides-page-title {
      font-size: 20px;
      font-weight: 900;
      color: #c4b5fd;
    }
    .guide-selector-row {
      display: flex;
      gap: 8px;
      margin-bottom: 12px;
      align-items: center;
    }
    .guide-select-dropdown {
      flex: 1;
      background: #0f231b;
      border: 1.5px solid #8b5cf6;
      color: #fff;
      padding: 11px 10px;
      border-radius: 10px;
      font-size: 14px;
      font-weight: 800;
      outline: none;
    }
    .guide-add-btn {
      background: linear-gradient(180deg, #8b5cf6 0%, #5b21b6 100%);
      border: 1.5px solid #ddd6fe;
      color: #fff;
      padding: 11px 12px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 800;
      cursor: pointer;
      white-space: nowrap;
    }
    .guide-card-shell {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 14px;
    }
    .guide-header-block {
      margin-bottom: 12px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--card-border);
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 8px;
    }
    .guide-main-title {
      font-size: 18px;
      font-weight: 900;
      color: #34d399;
      line-height: 1.25;
    }
    .guide-sub-meta {
      font-size: 12px;
      color: var(--text-dim);
      margin-top: 3px;
    }
    .guide-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
      margin-bottom: 12px;
    }
    .guide-table th {
      background: #07150f;
      color: #86efac;
      padding: 8px 6px;
      border: 1px solid var(--card-border);
      text-align: center;
      font-size: 11px;
      font-weight: 800;
    }
    .guide-table th:first-child {
      text-align: left;
      padding-left: 8px;
    }
    .guide-table td {
      padding: 8px 6px;
      border: 1px solid var(--card-border);
      text-align: center;
      font-weight: 700;
    }
    .guide-table td:first-child {
      text-align: left;
      padding-left: 8px;
      font-weight: 800;
      color: #f0fdf4;
    }
    .guide-table td.carry-cell {
      color: #34d399;
      font-weight: 900;
      background: rgba(16, 185, 129, 0.12);
    }
    .guide-table td.smash-cell {
      color: #38bdf8;
      font-weight: 800;
    }
    .guide-note-item {
      background: #07150f;
      border: 1px solid var(--card-border);
      border-radius: 9px;
      margin-bottom: 8px;
      overflow: hidden;
    }
    .guide-note-summary {
      padding: 10px 12px;
      font-size: 13px;
      font-weight: 800;
      color: #ecfdf5;
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
      list-style: none;
    }
    .guide-note-summary::-webkit-details-marker {
      display: none;
    }
    .guide-note-body {
      padding: 0 12px 11px 12px;
      font-size: 12.5px;
      line-height: 1.45;
      color: #cbd5e1;
      border-top: 1px solid rgba(27, 61, 48, 0.6);
      padding-top: 8px;
    }
    .guide-callout-box {
      background: rgba(217, 119, 6, 0.16);
      border: 1px solid #f59e0b;
      border-radius: 10px;
      padding: 11px 12px;
      font-size: 12.5px;
      line-height: 1.45;
      color: #fef3c7;
      margin-top: 10px;
    }

    /* ================= MODALS ================= */
    .overlay-modal {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.94);
      z-index: 9999;
      display: none;
      padding: 16px 12px 40px 12px;
      overflow-y: auto;
    }
    .modal-card {
      background: #0f231b;
      border: 1px solid var(--card-border);
      border-radius: 14px;
      padding: 16px;
      max-width: 680px;
      margin: 0 auto 30px auto;
    }
    .modal-title {
      font-size: 20px;
      font-weight: 900;
      color: #34d399;
      text-align: center;
      margin-bottom: 14px;
    }
    .sum-grid {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 8px;
      margin-bottom: 12px;
    }
    .sum-box {
      background: #07150f;
      border: 1px solid var(--card-border);
      padding: 10px 6px;
      border-radius: 8px;
      text-align: center;
    }
    .sum-box .sub { font-size: 10px; text-transform: uppercase; color: var(--text-dim); font-weight: 700; }
    .sum-box .big { font-size: 22px; font-weight: 900; color: #fff; margin-top: 2px; }

    /* Live / Editable 18-Hole Scorecard Sheet */
    .live-sc-modal-card {
      background: #0f231b;
      border: 1px solid var(--card-border);
      border-radius: 14px;
      padding: 14px 12px;
      max-width: 1080px;
      margin: 0 auto 30px auto;
    }
    .live-sc-header-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 10px;
      flex-wrap: wrap;
    }
    .live-sc-return-top {
      background: var(--accent);
      color: #042f2e;
      border: none;
      border-radius: 8px;
      padding: 8px 12px;
      font-size: 12px;
      font-weight: 900;
      cursor: pointer;
    }
    .live-sc-save-btn {
      background: #0284c7;
      color: #ffffff;
      border: 1px solid #38bdf8;
      border-radius: 8px;
      padding: 8px 14px;
      font-size: 12px;
      font-weight: 900;
      cursor: pointer;
    }
    .live-sc-table {
      width: 100%;
      min-width: 960px;
      border-collapse: collapse;
      background: #ffffff;
      color: #0f172a;
      font-size: 11px;
      text-align: center;
    }
    .live-sc-table th,
    .live-sc-table td {
      border: 1px solid #94a3b8;
      padding: 4px 3px;
      white-space: nowrap;
      font-weight: 700;
    }
    .live-sc-table th.sticky-col,
    .live-sc-table td.sticky-col {
      position: sticky;
      left: 0;
      z-index: 3;
      text-align: left;
      padding-left: 8px;
      padding-right: 8px;
      font-weight: 800;
      min-width: 138px;
      border-right: 2px solid #475569;
    }
    .live-sc-olive th,
    .live-sc-olive td {
      background: #4b6028;
      color: #ffffff;
      font-weight: 800;
    }
    .live-sc-olive td.sticky-col,
    .live-sc-olive th.sticky-col {
      background: #3f5221;
      color: #ffffff;
    }
    .live-sc-white td {
      background: #ffffff;
      color: #0f172a;
    }
    .live-sc-white td.sticky-col {
      background: #f8fafc;
      color: #0f172a;
    }
    .live-sc-alt td {
      background: #f1f5f9;
      color: #0f172a;
    }
    .live-sc-alt td.sticky-col {
      background: #e2e8f0;
      color: #0f172a;
    }
    .live-sc-running td {
      background: #ecfdf5;
      color: #065f46;
      font-weight: 900;
    }
    .live-sc-running td.sticky-col {
      background: #d1fae5;
      color: #064e3b;
      text-align: right;
    }
    .live-sc-shot-hdr td {
      background: #f8fafc;
      color: #1e293b;
      font-size: 10.5px;
    }
    .live-sc-shot-hdr td.sticky-col {
      background: #e2e8f0;
    }
    .live-sc-shot-yds td {
      background: #ffffff;
      color: #0369a1;
      font-weight: 800;
    }
    .live-sc-shot-yds td.sticky-col {
      background: #f8fafc;
      color: #475569;
    }
    .live-sc-sum-col {
      border-left: 2px solid #475569 !important;
      border-right: 2px solid #475569 !important;
      font-weight: 900 !important;
    }
    .live-sc-blank-sum {
      background: #cbd5e1 !important;
    }
    .sc-edit-num {
      width: 34px;
      padding: 2px 1px;
      font-size: 11px;
      font-weight: 800;
      text-align: center;
      border: 1px solid #cbd5e1;
      border-radius: 3px;
      background: #ffffff;
      color: #0f172a;
    }
    .sc-edit-num:focus {
      outline: 2px solid #0284c7;
      border-color: #0284c7;
    }
    .sc-edit-yds {
      width: 40px;
      padding: 2px 1px;
      font-size: 10.5px;
      font-weight: 800;
      text-align: center;
      border: 1px solid #cbd5e1;
      border-radius: 3px;
      background: #ffffff;
      color: #0369a1;
    }
    .sc-edit-sel {
      padding: 2px 0;
      font-size: 10.5px;
      font-weight: 700;
      border: 1px solid #cbd5e1;
      border-radius: 3px;
      background: #ffffff;
      color: #0f172a;
      max-width: 58px;
    }
    .score-birdie {
      color: #dc2626 !important;
      font-weight: 900 !important;
    }
    .score-bogey {
      color: #1d4ed8 !important;
      font-weight: 900 !important;
    }
    .live-sc-cancel-btn {
      background: var(--danger);
      color: #ffffff;
      border: 1px solid #fca5a5;
      border-radius: 8px;
      padding: 8px 14px;
      font-size: 12px;
      font-weight: 900;
      cursor: pointer;
      touch-action: manipulation;
    }
    .live-sc-actions-bottom {
      display: flex;
      gap: 10px;
      margin-top: 10px;
    }

    .matrix-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
      margin-bottom: 14px;
    }
    .matrix-table th, .matrix-table td {
      border: 1px solid var(--card-border);
      padding: 7px 4px;
      text-align: center;
    }
    .matrix-table th {
      background: #07150f;
      color: #86efac;
      font-size: 11px;
    }
    .matrix-table td:first-child {
      text-align: left;
      padding-left: 8px;
      font-weight: 700;
    }
    .col-curr {
      background: rgba(16, 185, 129, 0.15);
      color: #34d399;
      font-weight: 800;
    }

    .round-item {
      background: #07150f;
      border: 1px solid var(--card-border);
      border-radius: 9px;
      padding: 12px;
      margin-bottom: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }
    .round-item-actions {
      display: flex;
      gap: 6px;
      align-items: center;
      flex-shrink: 0;
    }
    .load-hist-btn {
      background: linear-gradient(180deg, #0ea5e9 0%, #0369a1 100%);
      border: 1px solid #38bdf8;
      color: #fff;
      padding: 7px 12px;
      border-radius: 6px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
    }
    .del-btn {
      background: #dc2626;
      color: #fff;
      border: none;
      padding: 7px 11px;
      border-radius: 6px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
    }

    /* Sync & Course Managers */
    .sync-section {
      background: #07150f;
      border: 1px solid var(--card-border);
      border-radius: 10px;
      padding: 13px;
      margin-bottom: 14px;
    }
    .sync-section.gh-featured {
      border: 1.5px solid #34d399;
      background: linear-gradient(180deg, #092117 0%, #06150f 100%);
    }
    .sync-sec-title {
      font-size: 14px;
      font-weight: 800;
      color: #6ee7b7;
      margin-bottom: 6px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
    }
    .sync-sec-desc {
      font-size: 12px;
      color: #cbd5e1;
      line-height: 1.4;
      margin-bottom: 10px;
    }
    .gh-input-row {
      display: flex;
      gap: 8px;
      margin-bottom: 8px;
      flex-wrap: wrap;
    }
    .gh-field-input {
      flex: 1;
      min-width: 140px;
      background: #0b1f17;
      border: 1px solid #2b5944;
      border-radius: 8px;
      color: #f0fdf4;
      padding: 9px 10px;
      font-size: 12.5px;
      font-family: monospace;
      outline: none;
    }
    .gh-field-input:focus {
      border-color: #34d399;
    }
    .sync-textarea {
      width: 100%;
      min-height: 74px;
      background: #0b1f17;
      border: 1px solid #1b3d30;
      border-radius: 8px;
      color: #f0fdf4;
      padding: 9px;
      font-size: 12px;
      font-family: monospace;
      margin-bottom: 8px;
      resize: vertical;
    }
    .sync-btn-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }
    .sync-btn {
      padding: 11px 10px;
      border-radius: 8px;
      font-size: 13px;
      font-weight: 800;
      border: 1px solid transparent;
      cursor: pointer;
      text-align: center;
    }
    .sync-btn-primary {
      background: #10b981;
      color: #042f2e;
      border-color: #34d399;
    }
    .sync-btn-blue {
      background: #0284c7;
      color: #fff;
      border-color: #38bdf8;
    }
    .sync-btn-amber {
      background: #d97706;
      color: #fff;
      border-color: #fbbf24;
    }
    .sync-status-msg {
      margin-top: 8px;
      font-size: 12px;
      font-weight: 700;
      color: #34d399;
      display: none;
    }
    /* v3.9 Manage Courses Hole GPS Grid */
    .sync-gps-table-wrap {
      margin: 12px 0;
      border-radius: 8px;
      overflow: hidden;
      border: 1px solid #cbd5e1;
      background: #ffffff;
    }
    .sync-gps-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
      color: #111827;
      text-align: center;
    }
    .sync-gps-table th {
      background: #f1f5f9;
      color: #0f172a;
      border: 1px solid #94a3b8;
      padding: 6px 4px;
      font-weight: 800;
    }
    .sync-gps-table td {
      border: 1px solid #94a3b8;
      padding: 5px 4px;
      height: 28px;
    }
    .sync-hole-btn-cell {
      width: 48px;
      font-weight: 800;
      background: #e2e8f0;
      color: #0f172a;
      cursor: pointer;
      user-select: none;
      touch-action: manipulation;
    }
    .sync-hole-btn-cell:active {
      background: #0284c7;
      color: #ffffff;
    }
    .sync-hole-btn-cell.locking {
      background: #f59e0b;
      color: #1c1917;
    }
    .sync-hole-btn-cell.has-gps {
      background: #10b981;
      color: #042f2e;
    }
    .sync-gps-coord-cell {
      text-align: left;
      padding-left: 6px !important;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 10.5px;
      color: #1e293b;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      max-width: 125px;
    }
    .sync-gps-controls {
      margin: 12px 0 6px 0;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }
    .gps-mode-toggle {
      display: inline-flex;
      border: 1px solid #38bdf8;
      border-radius: 8px;
      overflow: hidden;
      background: #0f172a;
      margin-left: auto;
    }
    .gps-mode-btn {
      background: transparent;
      color: #94a3b8;
      border: none;
      padding: 6px 10px;
      font-size: 11px;
      font-weight: 800;
      cursor: pointer;
      touch-action: manipulation;
    }
    .gps-mode-btn.active {
      background: #0284c7;
      color: #ffffff;
    }
    .sync-gps-manual-input {
      width: 100%;
      box-sizing: border-box;
      border: 1px solid #38bdf8;
      border-radius: 4px;
      padding: 2px 4px;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 10.5px;
      color: #0f172a;
      background: #f0f9ff;
    }
  </style>
</head>
<body>

  <!-- ================= 1. WELCOME SCREEN ================= -->
  <div id="welcomeScreen" class="screen active">
    <div class="welcome-container">
      <div class="welcome-header">
        <div class="welcome-title">Welcome to the Golf-Scorecard</div>
        <div class="welcome-sub-row">
          <span class="welcome-ver">V4.6 · 1-CLICK GITHUB AUTO-SYNC</span>
          <button type="button" id="ghStatusPill" class="gh-pill-btn" onclick="openSyncModal()">
            <span id="ghStatusDot" class="gh-pill-dot"></span>
            <span id="ghStatusText">Setup Auto-Sync</span>
          </button>
        </div>
      </div>

      <div class="welcome-nav-grid">
        <button type="button" class="w-nav-btn w-btn-blue" onclick="openClubMatrix()">🎯 Club Yardages</button>
        <button type="button" class="w-nav-btn w-btn-amber" onclick="openRoundsModal()">📂 Rounds</button>
        <button type="button" class="w-nav-btn w-btn-green" onclick="openSummary()">📊 Summary</button>
        <button type="button" class="w-nav-btn w-btn-purple" onclick="openGuidesScreen()">📚 Practice Guides</button>
      </div>

      <button type="button" class="sync-launch-btn" onclick="openSyncModal()">
        🔄 Manage Courses, Guides &amp; Sync Devices
      </button>

      <button type="button" class="videos-launch-btn" onclick="openVideosScreen()">
        🎬 Golf Videos
      </button>

      <div class="section-heading">Select Course to Play</div>

      <div class="course-list" id="courseCardsContainer"></div>

      <button type="button" id="loadOpenRoundBtn" class="load-open-btn" onclick="resumeOpenRound()">
        ▶ Load Open Round
      </button>
    </div>

    <!-- Hidden File Input for Course Card Photo Picker -->
    <input type="file" id="coursePhotoFileInput" accept="image/*" style="display:none;" onchange="handleCoursePhotoPicked(event)">
  </div>

  <!-- ================= GOLF VIDEOS VAULT SCREEN ================= -->
  <div id="videosScreen" class="screen">
    <div class="videos-container">
      <div class="videos-top-bar">
        <div class="videos-page-title">🎬 Golf Videos</div>
        <button type="button" class="home-mini-btn" onclick="showScreen('welcomeScreen')">🏠 Home</button>
      </div>

      <div class="video-add-box">
        <div class="video-add-heading">Save Frequent Drill or Swing Video</div>
        <div class="video-form-row">
          <input type="url" id="videoUrlInput" class="video-input" placeholder="Paste YouTube or Facebook link...">
          <select id="videoCatInput" class="video-cat-select">
            <option value="Driver">Driver</option>
            <option value="Iron">Iron</option>
            <option value="Short Game">Short Game</option>
            <option value="Putting">Putting</option>
          </select>
        </div>
        <input type="text" id="videoTitleInput" class="video-input" style="margin-bottom:8px;" placeholder="Title (auto-fills for YouTube if left blank)">
        <button type="button" class="video-add-submit" onclick="addSavedVideo()">➕ Add Video to Vault</button>
      </div>

      <div id="videoCategoriesContainer"></div>

      <button type="button" class="tee-return-btn" style="margin-top:8px;" onclick="showScreen('welcomeScreen')">
        Return to Welcome Page
      </button>
    </div>

    <!-- Hidden File Input for Video Tile Custom Thumbnail Picker -->
    <input type="file" id="videoThumbFileInput" accept="image/*" style="display:none;" onchange="handleVideoThumbPicked(event)">
  </div>

  <!-- ================= 2. TEE SELECTION SCREEN ================= -->
  <div id="teeScreen" class="screen">
    <div class="tee-container">
      <div id="selectedCoursePreview"></div>

      <div class="tee-select-heading">Select Teebox</div>

      <div class="date-picker-box">
        <label for="roundDateInput">Round Date:</label>
        <input type="date" id="roundDateInput">
      </div>

      <div class="tee-list" id="teeOptionsList"></div>

      <button type="button" id="startRoundBtn" class="tee-action-btn" disabled onclick="confirmStartRound()">
        Start Round
      </button>
      <button type="button" class="tee-return-btn" onclick="showScreen('welcomeScreen')">
        Return to Welcome Page
      </button>
    </div>
  </div>

  <!-- ================= 3. ACTIVE SCORING SCREEN ================= -->
  <div id="scoringScreen" class="screen">
    <div class="scoring-top-bar">
      <div class="course-banner-info" id="activeCourseBanner">Course · Tee · Date</div>
      <button type="button" class="home-mini-btn" onclick="returnToWelcomeFromRound()">🏠 Home</button>
    </div>

    <div class="hole-nav" id="holeNav"></div>

    <div class="hole-card">
      <div class="hole-header">
        <div>
          <span class="hole-label" id="currentHoleLabel">Hole #1</span>
          <span class="hcp-tag" id="currentHoleHcp">HCP 12</span>
        </div>
        <div class="total-yards-box">
          <input type="number" id="inputYards" oninput="updateHoleField('yards', this.value)">
          <span style="font-size: 11px; color: var(--text-dim);">yds</span>
        </div>
      </div>

      <!-- v4.1: only holes marked as played count toward stats -->
      <button type="button" id="playedToggle" class="played-toggle" onclick="togglePlayedFlag()"></button>

      <!-- Par Selector -->
      <div class="field-group">
        <label class="field-label">Par for this hole</label>
        <div class="btn-row" id="parBtns">
          <div class="select-btn" onclick="setPar(3)">Par 3</div>
          <div class="select-btn" onclick="setPar(4)">Par 4</div>
          <div class="select-btn" onclick="setPar(5)">Par 5</div>
        </div>
      </div>

      <!-- v3.9 Tee box / Front of Green / Hole Distance Bar -->
      <div class="tee-green-bar">
        <button type="button" id="btnTeeBox" class="tg-btn" onclick="toggleHoleStartGps()">
          Tee box
        </button>
        <button type="button" id="btnFrontGreen" class="tg-btn" onclick="toggleFrontGreenGps()">
          Distance to Green
        </button>
        <div class="tg-distance-box" id="holeDistanceBox">
          <span class="tg-distance-label">Distance to Green</span>
          <span class="tg-distance-val" id="holeDistanceVal">--</span>
        </div>
      </div>

      <!-- Live Satellite Lock Status Banner -->
      <div id="gpsLockBanner" class="gps-lock-banner">
        <span id="gpsLockText">🛰️ Locking satellites...</span>
        <button type="button" id="gpsOverrideBtn" class="gps-override-btn" style="display:none;" onclick="acceptBestGpsNow()">Use Now</button>
      </div>

      <!-- Tee Shot -->
      <div class="field-group">
        <label class="field-label">Tee Shot (Drive Distance &amp; Club)</label>
        <div class="shot-grid-row">
          <select class="club-select" id="teeClub" onchange="updateHoleField('teeClub', this.value)"></select>
          <div class="hit-display" id="hitDisplay1">Hit: --</div>
          <button type="button" class="calc-dist-btn" id="calcBtn1" onclick="toggleShotDistance(1)">Calc Distance</button>
        </div>
      </div>

      <!-- Second Shot -->
      <div class="field-group">
        <label class="field-label">Second Shot (Distance Hit &amp; Club)</label>
        <div class="shot-grid-row">
          <select class="club-select" id="shot2Club" onchange="updateHoleField('shot2Club', this.value)"></select>
          <div class="hit-display" id="hitDisplay2">Hit: --</div>
          <button type="button" class="calc-dist-btn" id="calcBtn2" onclick="toggleShotDistance(2)">Calc Distance</button>
        </div>
      </div>

      <!-- Third Shot -->
      <div class="field-group">
        <label class="field-label">Third Shot (Distance Hit &amp; Club)</label>
        <div class="shot-grid-row">
          <select class="club-select" id="shot3Club" onchange="updateHoleField('shot3Club', this.value)"></select>
          <div class="hit-display" id="hitDisplay3">Hit: --</div>
          <button type="button" class="calc-dist-btn" id="calcBtn3" onclick="toggleShotDistance(3)">Calc Distance</button>
        </div>
      </div>

      <!-- Drive in Fairway -->
      <div class="field-group">
        <label class="field-label">Drive in Fairway?</label>
        <div class="btn-row" id="fairwayBtns">
          <div class="select-btn" onclick="setFairway('yes')">Yes</div>
          <div class="select-btn" onclick="setFairway('no')">No</div>
          <div class="select-btn" onclick="setFairway('na')">N/A (Par 3)</div>
        </div>
      </div>

      <!-- GIR -->
      <div class="field-group">
        <label class="field-label">Hit Green in Regulation (GIR)?</label>
        <div class="btn-row" id="girBtns">
          <div class="select-btn" onclick="setGir('yes')">Yes</div>
          <div class="select-btn" onclick="setGir('no')">No</div>
        </div>
      </div>

      <!-- Putts, Score & View Scorecard -->
      <div class="hole-footer-grid">
        <div>
          <label class="field-label" style="text-align:center;">How Many Putts?</label>
          <div class="counter-row">
            <button type="button" class="counter-btn" onclick="changePutts(-1)">-</button>
            <div class="counter-val" id="puttsVal">2</div>
            <button type="button" class="counter-btn" onclick="changePutts(1)">+</button>
          </div>
        </div>
        <div>
          <label class="field-label" style="text-align:center;">Total Hole Score</label>
          <div class="counter-row">
            <button type="button" class="counter-btn" onclick="changeScore(-1)">-</button>
            <div class="counter-val" id="scoreVal">4</div>
            <button type="button" class="counter-btn" onclick="changeScore(1)">+</button>
          </div>
        </div>
        <div>
          <button type="button" class="view-scorecard-card-btn" onclick="openLiveScorecardModal()">
            View Scorecard
          </button>
        </div>
      </div>
    </div>

    <div class="bottom-bar">
      <button type="button" class="nav-action-btn" onclick="navigateHole(-1)">◀ Prev</button>
      <button type="button" class="nav-action-btn" onclick="navigateHole(1)">Next ▶</button>
      <button type="button" class="nav-action-btn done-btn" onclick="openSummary()">✓ Done</button>
    </div>
  </div>

  <!-- ================= 4. PRACTICE GUIDES & DRILLS SCREEN ================= -->
  <div id="guidesScreen" class="screen">
    <div class="guides-container">
      <div class="guides-top-bar">
        <div class="guides-page-title">📚 Practice Guides &amp; Targets</div>
        <button type="button" class="home-mini-btn" onclick="showScreen('welcomeScreen')">🏠 Home</button>
      </div>

      <div class="guide-selector-row">
        <select id="guideSelector" class="guide-select-dropdown" onchange="renderSelectedGuide()"></select>
        <button type="button" class="guide-add-btn" onclick="openSyncModal()">➕ Add Guide</button>
      </div>

      <div id="activeGuideContent"></div>

      <button type="button" class="nav-action-btn done-btn" style="width:100%;" onclick="showScreen('welcomeScreen')">
        Return to Welcome Screen
      </button>
    </div>
  </div>

  <!-- ================= LIVE / EDITABLE 18-HOLE SCORECARD MODAL ================= -->
  <div id="liveScorecardModal" class="overlay-modal">
    <div class="live-sc-modal-card">
      <div class="live-sc-header-bar">
        <div>
          <div style="font-size:17px; font-weight:900; color:#34d399;" id="liveScTitle">Live Scorecard</div>
          <div style="font-size:11.5px; color:#a7f3d0;" id="liveScSubtitle">Tap any cell to edit · Swipe left/right for all 18 holes</div>
        </div>
        <div style="display:flex; gap:6px; align-items:center;">
          <button type="button" class="live-sc-save-btn" id="liveScSaveBtnTop" onclick="saveScorecardEdits()">
            💾 Save Changes
          </button>
          <button type="button" class="live-sc-return-top" id="liveScReturnBtnTop" onclick="closeScorecardModal()">
            ◀ Return
          </button>
          <button type="button" class="live-sc-cancel-btn" id="liveScCancelBtnTop" style="display:none;" onclick="cancelActiveRound()">
            ✕ Cancel Round
          </button>
        </div>
      </div>

      <div class="table-scroll-wrap" style="border-radius:8px; border:1.5px solid #94a3b8; margin-bottom:10px;">
        <table class="live-sc-table" id="liveScorecardTable"></table>
      </div>

      <div class="live-sc-actions-bottom">
        <button type="button" class="nav-action-btn" style="background:#0284c7; border-color:#38bdf8;" id="liveScSaveBtnBot" onclick="saveScorecardEdits()">
          💾 Save Changes
        </button>
        <button type="button" class="nav-action-btn done-btn" id="liveScReturnBtnBot" onclick="closeScorecardModal()">
          ◀ Return to Hole-by-Hole
        </button>
      </div>
    </div>
  </div>

  <!-- ================= SUMMARY MODAL ================= -->
  <div id="summaryModal" class="overlay-modal">
    <div class="modal-card">
      <div class="modal-title">Round Summary</div>
      <div id="summaryCourseSub" style="text-align:center; font-size:12px; color:#a7f3d0; margin-bottom:12px;"></div>
      <div id="summaryHolesNote" style="display:none; text-align:center; font-size:12px; color:#fbbf24; margin-bottom:12px;"></div>

      <div class="sum-grid">
        <div class="sum-box">
          <div class="sub">Front 9</div>
          <div class="big" id="frontScore">0</div>
          <div class="sub" id="frontParDiff">E</div>
        </div>
        <div class="sum-box">
          <div class="sub">Back 9</div>
          <div class="big" id="backScore">0</div>
          <div class="sub" id="backParDiff">E</div>
        </div>
        <div class="sum-box" style="border-color: var(--accent);">
          <div class="sub">Total 18</div>
          <div class="big" style="color:#34d399;" id="totalScore">0</div>
          <div class="sub" id="totalParDiff">E</div>
        </div>
      </div>

      <div class="sum-grid">
        <div class="sum-box">
          <div class="sub">Fairways</div>
          <div class="big" id="sumFairways">0%</div>
        </div>
        <div class="sum-box">
          <div class="sub">GIR</div>
          <div class="big" id="sumGir">0%</div>
        </div>
        <div class="sum-box">
          <div class="sub">Differential</div>
          <div class="big" id="sumDiff">--</div>
        </div>
      </div>

      <div style="display:flex; flex-direction:column; gap:9px; margin-top:14px;">
        <button type="button" class="nav-action-btn done-btn" onclick="saveCompletedRound()">💾 Save Round to History</button>
        <button type="button" class="nav-action-btn" style="background:#0284c7; border-color:#38bdf8;" onclick="exportToCSV()">📥 Export Round to CSV</button>
        <button type="button" class="nav-action-btn" onclick="closeModal('summaryModal')">Return</button>
      </div>
    </div>
  </div>

  <!-- ================= CLUB YARDAGES MATRIX MODAL ================= -->
  <div id="clubModal" class="overlay-modal">
    <div class="modal-card">
      <div class="modal-title">Actual Club Yardages (5-Round Avg)</div>
      <div style="overflow-x:auto;">
        <table class="matrix-table" id="clubMatrixTable"></table>
      </div>
      <button type="button" class="nav-action-btn done-btn" style="width:100%;" onclick="closeModal('clubModal')">Return</button>
    </div>
  </div>

  <!-- ================= ROUNDS HISTORY MODAL ================= -->
  <div id="roundsModal" class="overlay-modal">
    <div class="modal-card">
      <div class="modal-title">Saved Round History</div>
      <div id="roundsHistoryList"></div>
      <button type="button" class="nav-action-btn" style="width:100%; margin-top:8px;" onclick="closeModal('roundsModal')">Return</button>
    </div>
  </div>

  <!-- ================= MANAGE COURSES, GUIDES & SYNC MODAL ================= -->
  <div id="syncModal" class="overlay-modal">
    <div class="modal-card">
      <div class="modal-title">🔄 Manage Courses, Guides &amp; Sync</div>

      <!-- 1-CLICK GITHUB AUTO-SYNC -->
      <div class="sync-section gh-featured">
        <div class="sync-sec-title">
          <span>⚡ 1-Click GitHub Auto-Sync</span>
          <span id="ghModalBadge" style="font-size:11px; color:#86efac;">Not Connected</span>
        </div>
        <div class="sync-sec-desc">
          Connect your GitHub Golf Scorecard repository once per device. Every round, score edit, course, video, or GPS coordinate automatically syncs across your phone, Surface, and PC via <code>golf-sync.json</code>.
        </div>
        <div class="gh-input-row">
          <input type="text" id="ghRepoInput" class="gh-field-input" placeholder="Repo name (e.g., Golf-Scorecard)" value="Golf-Scorecard">
        </div>
        <div class="gh-input-row">
          <input type="password" id="ghTokenInput" class="gh-field-input" placeholder="github_pat_..." autocomplete="off">
          <button type="button" class="sync-btn sync-btn-primary" style="flex-shrink:0;" onclick="connectGitHubAutoSync()">Connect &amp; Sync</button>
        </div>
        <div class="sync-btn-grid">
          <button type="button" class="sync-btn sync-btn-blue" onclick="pullFromGitHubNow(false)">↻ Pull Latest Now</button>
          <button type="button" id="ghDisconnectBtn" class="sync-btn" style="background:#3f1d1d; color:#fca5a5; border-color:#7f1d1d; display:none;" onclick="disconnectGitHubAutoSync()">Disconnect Token</button>
        </div>
        <div id="ghSyncStatusMsg" class="sync-status-msg"></div>
      </div>

      <div class="sync-section">
        <div class="sync-sec-title">1. Add New Course or Practice Guide</div>
        <div class="sync-sec-desc">
          Paste a <b>Course Import Code</b> (<code>COURSE1:</code>), a <b>Practice Guide Code</b> (<code>GUIDE1:</code>), or a full Sync Code below and tap Import.
        </div>
        <textarea id="importCodeInput" class="sync-textarea" placeholder="Paste COURSE1:, GUIDE1:, or GOLF1: code here..."></textarea>
        <div class="sync-btn-grid">
          <button type="button" class="sync-btn sync-btn-primary" onclick="importFromTextBox()">➕ Import Pasted Code</button>
          <button type="button" class="sync-btn sync-btn-blue" onclick="triggerFileImport()">📂 Import .JSON File</button>
        </div>
        <input type="file" id="jsonFileInput" accept=".json,application/json,text/plain" style="display:none;" onchange="handleFileImport(event)">
        <div id="importStatusMsg" class="sync-status-msg"></div>
      </div>

      <div class="sync-section">
        <div class="sync-sec-title">2. Manual Backup: Export Courses, Guides, Videos &amp; Rounds</div>
        <div class="sync-sec-desc">
          Download a manual backup file or copy a sync code anytime.
        </div>
        <label style="display:flex; align-items:center; gap:8px; font-size:12px; color:#cbd5e1; margin-bottom:10px; cursor:pointer;">
          <input type="checkbox" id="exportIncludePhotos" checked>
          Include custom course photos (makes the file and sync code much larger)
        </label>
        <div class="sync-btn-grid">
          <button type="button" class="sync-btn sync-btn-amber" onclick="exportFullSyncFile()">💾 Export .JSON File</button>
          <button type="button" class="sync-btn sync-btn-blue" onclick="copyFullSyncCode()">📋 Copy Sync Code</button>
        </div>
        <div id="exportStatusMsg" class="sync-status-msg"></div>
      </div>

      <!-- v3.9 Course-Specific GPS Selector + Manual/Auto Toggle -->
      <div class="sync-gps-controls">
        <div style="display:flex; align-items:center; gap:6px; flex:1; min-width:180px;">
          <label for="syncGpsCourseSelect" style="font-size: 12px; font-weight: 700; color: #86efac; white-space: nowrap;">
            GPS Grid For:
          </label>
          <select id="syncGpsCourseSelect" class="club-select" style="padding: 8px 10px; font-size: 13px;" onchange="onSyncGpsCourseChange()">
          </select>
        </div>

        <div class="gps-mode-toggle" role="group" aria-label="GPS Entry Mode">
          <button type="button" id="btnGpsModeAuto" class="gps-mode-btn active" onclick="setSyncGpsMode('auto')">
            System Calculated
          </button>
          <button type="button" id="btnGpsModeManual" class="gps-mode-btn" onclick="setSyncGpsMode('manual')">
            Manual Entry
          </button>
        </div>
      </div>

      <!-- v3.9 18-Hole GPS Coordinate Capture Grid -->
      <div class="sync-gps-table-wrap">
        <table class="sync-gps-table" id="syncGpsGridTable">
          <thead>
            <tr>
              <th>Hole #</th>
              <th>GPS Coordinates</th>
              <th>Hole #</th>
              <th>GPS Coordinates</th>
            </tr>
          </thead>
          <tbody id="syncGpsGridBody"></tbody>
        </table>
      </div>
      <div id="syncGpsStatusMsg" class="sync-status-msg" style="margin-bottom:8px; text-align:center;"></div>
      <div id="syncInventoryInfo" style="font-size:12px; color:#a7f3d0; text-align:center; margin-bottom:12px;"></div>

      <button type="button" class="nav-action-btn" style="width:100%;" onclick="closeModal('syncModal')">Return</button>
    </div>
  </div>

  <script>
    const MAX_ALLOWED_ACCURACY_FEET = 25;
    const GPS_AVERAGING_WINDOW_MS = 5000;

    const STATE_NAMES = {
      AL: "Alabama", AK: "Alaska", AZ: "Arizona", AR: "Arkansas", CA: "California",
      CO: "Colorado", CT: "Connecticut", DE: "Delaware", FL: "Florida", GA: "Georgia",
      HI: "Hawaii", ID: "Idaho", IL: "Illinois", IN: "Indiana", IA: "Iowa",
      KS: "Kansas", KY: "Kentucky", LA: "Louisiana", ME: "Maine", MD: "Maryland",
      MA: "Massachusetts", MI: "Michigan", MN: "Minnesota", MS: "Mississippi", MO: "Missouri",
      MT: "Montana", NE: "Nebraska", NV: "Nevada", NH: "New Hampshire", NJ: "New Jersey",
      NM: "New Mexico", NY: "New York", NC: "North Carolina", ND: "North Dakota", OH: "Ohio",
      OK: "Oklahoma", OR: "Oregon", PA: "Pennsylvania", RI: "Rhode Island", SC: "South Carolina",
      SD: "South Dakota", TN: "Tennessee", TX: "Texas", UT: "Utah", VT: "Vermont",
      VA: "Virginia", WA: "Washington", WV: "West Virginia", WI: "Wisconsin", WY: "Wyoming",
      DC: "District of Columbia"
    };

    const BUILTIN_GUIDES = {
      bag_target_smash_guide: {
        title: "Golf Bag Target Yardage & Smash Factor Guide",
        subtitle: "Rapsodo Launch Monitor Benchmarks · Carry, Smash & Swing Speed",
        columns: ["Club", "Smash", "Carry", "Speed"],
        rows: [
          {
            cells: ["Driver (Big Bertha)", "1.44–1.48", "185–200 yds", "~84–85 mph"],
            note: "Clears 200+ yds total with rollout; you have already hit 198 yds carry at 1.48 smash."
          },
          {
            cells: ["3-Wood", "1.40–1.44", "175–190 yds", "~81–84 mph"],
            note: "Clean mat strikes hit 180.5–190 yds carry at 1.44 smash."
          },
          {
            cells: ["5-Wood", "1.38–1.42", "165–175 yds", "~80–82 mph"],
            note: "Bridges the gap between your 3-wood and 3-hybrid; clean sweeps carry ~163–175 yds."
          },
          {
            cells: ["3-Hybrid", "1.35–1.39", "155–162 yds", "~78–80 mph"],
            note: "Your flush benchmark sits at 162 yds carry with a 1.39 smash."
          },
          {
            cells: ["4-Hybrid", "1.34–1.38", "148–155 yds", "~77–79 mph"],
            note: "Sits roughly 7–10 yds behind your 3-hybrid, matching your strong 4-iron carry window (~146–159 yds)."
          },
          {
            cells: ["5-Iron", "1.33–1.37", "142–148 yds", "~75–77 mph"],
            note: "Interpolated between your 4-iron/hybrid and 7-iron benchmarks."
          },
          {
            cells: ["6-Iron", "1.32–1.36", "135–142 yds", "~73–75 mph"],
            note: "Bridges the gap into your 7-iron window."
          },
          {
            cells: ["7-Iron", "1.32–1.36", "130–138 yds", "~71–74 mph"],
            note: "Your most consistent mid-iron; solid strikes sit right at 133–137 yds (peaking at 148 yds)."
          },
          {
            cells: ["8-Iron", "1.28–1.32", "122–130 yds", "~70–72 mph"],
            note: "Your core \"Solid & Straight\" benchmark; clean strikes carry 124–137 yds."
          },
          {
            cells: ["9-Iron", "1.22–1.26", "110–116 yds", "~69–71 mph"],
            note: "Consistently averages ~110–112 yds carry with tight lateral dispersion."
          },
          {
            cells: ["PW (43°)", "1.18–1.23", "100–106 yds", "~67–68 mph"],
            note: "Keep launch angle around 26°–30° (avoiding 34°+ flips) to lock in 100+ yds carry."
          }
        ],
        callout: "Range Ball Adjustment: If you are hitting worn range balls rather than premium course balls, expect your smash factor readings to sit roughly 0.03–0.05 lower and carry distances 5–15 yards shorter even on pure sweet-spot strikes."
      }
    };

    const BUILTIN_COURSES = {
      carolina_springs: {
        name: "Carolina Springs Golf Club",
        location: "Fountain Inn, SC",
        address: "1680 Scuffletown Rd, Fountain Inn, SC 29644",
        mapUrl: "https://maps.google.com/?q=1680+Scuffletown+Rd,+Fountain+Inn,+SC+29644",
        photo: "https://images.unsplash.com/photo-1587174486073-ae5e5cff23aa?auto=format&fit=crop&w=500&q=80",
        tees: {
          blue: { name: "Blue Tees", rating: 72.7, slope: 131, yards: [387, 490, 424, 382, 172, 390, 417, 212, 505, 508, 371, 447, 200, 370, 432, 392, 199, 505] },
          white: { name: "White Tees", rating: 70.8, slope: 125, yards: [368, 465, 395, 360, 154, 377, 390, 193, 472, 488, 344, 420, 178, 357, 412, 375, 184, 472] },
          green: { name: "Green Tees", rating: 68.7, slope: 122, yards: [346, 429, 368, 337, 143, 360, 362, 166, 441, 444, 338, 395, 152, 339, 388, 358, 162, 448] },
          gold: { name: "Gold Tees", rating: 70.4, slope: 125, yards: [315, 406, 292, 287, 87, 332, 339, 110, 428, 398, 314, 273, 126, 330, 319, 343, 144, 356] },
          red: { name: "Red Tees", rating: 66.0, slope: 115, yards: [248, 338, 284, 280, 83, 233, 290, 104, 341, 370, 241, 254, 78, 248, 275, 282, 137, 322] }
        },
        pars: [4, 5, 4, 4, 3, 4, 4, 3, 5, 5, 4, 4, 3, 4, 4, 4, 3, 5],
        hcp:  [12, 18, 2, 4, 14, 6, 8, 10, 16, 11, 17, 1, 7, 13, 3, 5, 15, 9]
      },
      willow_creek_ut: {
        name: "Willow Creek Country Club",
        location: "Sandy, UT",
        address: "8505 Willow Creek Dr, Sandy, UT 84093",
        mapUrl: "https://maps.google.com/?q=8505+Willow+Creek+Dr,+Sandy,+UT+84093",
        photo: "https://images.unsplash.com/photo-1535131749006-b7f58c99034b?auto=format&fit=crop&w=500&q=80",
        tees: {
          black: { name: "Black Tees", rating: 73.5, slope: 142, yards: [547, 206, 554, 468, 184, 437, 207, 426, 398, 582, 222, 572, 383, 384, 166, 387, 574, 349] },
          black_blue: { name: "Black / Blue Combo", rating: 72.4, slope: 139, yards: [514, 194, 554, 446, 184, 437, 207, 367, 398, 582, 176, 531, 368, 384, 166, 387, 549, 349] },
          blue: { name: "Blue Tees", rating: 71.1, slope: 137, yards: [514, 194, 539, 446, 166, 386, 184, 367, 374, 514, 176, 531, 368, 366, 136, 367, 549, 323] },
          blue_white: { name: "Blue / White Combo", rating: 70.5, slope: 132, yards: [481, 169, 539, 438, 166, 386, 184, 348, 374, 514, 155, 478, 336, 366, 136, 367, 513, 323] },
          white: { name: "White Tees", rating: 69.1, slope: 127, yards: [481, 169, 499, 438, 133, 369, 143, 348, 353, 488, 155, 478, 336, 347, 124, 317, 513, 294] },
          white_green: { name: "White / Green Combo", rating: 68.1, slope: 123, yards: [455, 136, 499, 416, 133, 369, 143, 333, 353, 488, 129, 444, 309, 347, 124, 317, 484, 294] },
          green: { name: "Green Tees", rating: 66.6, slope: 116, yards: [455, 136, 464, 416, 113, 324, 125, 333, 328, 428, 129, 444, 309, 312, 98, 297, 484, 253] }
        },
        pars: [5, 3, 5, 4, 3, 4, 3, 4, 4, 5, 3, 5, 4, 4, 3, 4, 5, 4],
        hcp:  [17, 5, 15, 1, 13, 7, 11, 3, 9, 14, 4, 12, 2, 8, 16, 6, 10, 18]
      },
      willow_creek: {
        name: "Willow Creek Golf Club",
        location: "Greer, SC",
        address: "205 Sandy Run, Greer, SC 29651",
        mapUrl: "https://maps.google.com/?q=205+Sandy+Run,+Greer,+SC+29651",
        photo: "https://images.unsplash.com/photo-1592919505780-303950717480?auto=format&fit=crop&w=500&q=80",
        tees: {
          gold: { name: "Gold Tees", rating: 71.8, slope: 140, yards: [541, 409, 174, 348, 510, 394, 175, 367, 377, 387, 343, 175, 388, 374, 568, 185, 383, 500] },
          blue: { name: "Blue Tees", rating: 69.7, slope: 134, yards: [510, 381, 153, 313, 483, 363, 142, 335, 344, 358, 312, 153, 360, 345, 530, 161, 354, 473] },
          white_men: { name: "White (Men's)", rating: 67.8, slope: 123, yards: [475, 346, 140, 299, 465, 320, 125, 295, 303, 341, 280, 125, 337, 316, 510, 143, 315, 453] },
          orange: { name: "Orange Tees", rating: 66.5, slope: 122, yards: [450, 307, 140, 299, 426, 320, 125, 295, 303, 311, 280, 125, 307, 290, 475, 143, 315, 410] },
          red: { name: "Red Tees", rating: 67.5, slope: 124, yards: [405, 277, 76, 242, 368, 285, 105, 258, 270, 278, 231, 99, 275, 249, 447, 120, 281, 383] }
        },
        pars: [5, 4, 3, 4, 5, 4, 3, 4, 4, 4, 4, 3, 4, 4, 5, 3, 4, 5],
        hcp:  [10, 2, 12, 14, 16, 4, 18, 6, 8, 9, 15, 13, 1, 7, 5, 11, 3, 17]
      },
      standard_72: {
        name: "Generic Par 72",
        location: "Standard",
        address: "Standard Par 72 Layout",
        mapUrl: "",
        photo: "",
        tees: {
          white: { name: "White Tees", rating: 70.0, slope: 120, yards: [380, 405, 165, 370, 515, 390, 180, 410, 525, 385, 395, 155, 415, 530, 360, 420, 175, 540] }
        },
        pars: [4, 4, 3, 4, 5, 4, 3, 4, 5, 4, 4, 3, 4, 5, 4, 4, 3, 5],
        hcp:  [9, 3, 15, 11, 1, 7, 17, 5, 13, 10, 8, 16, 4, 2, 12, 6, 18, 14]
      }
    };

    const CLUB_LIST = [
      "Driver",
      "3-Wood",
      "5-Wood",
      "3-Hybrid",
      "4-Hybrid",
      "5-Iron",
      "6-Iron",
      "7-Iron",
      "8-Iron",
      "9-Iron",
      "PW (43°)",
      "AW (49°)",
      "SW (56°)",
      "SW (55°)",
      "LW (60°)"
    ];

    const VIDEO_CATEGORIES = ["Driver", "Iron", "Short Game", "Putting"];

    const STORAGE_ACTIVE = "golf_scorecard_active_v30";
    const STORAGE_HISTORY = "golf_scorecard_history_master";
    const STORAGE_CUSTOM_COURSES = "golf_scorecard_custom_courses_v1";
    const STORAGE_COURSE_PHOTOS = "golf_scorecard_custom_photos_v1";
    const STORAGE_CUSTOM_GUIDES = "golf_scorecard_custom_guides_v1";
    const STORAGE_SAVED_VIDEOS = "golf_scorecard_saved_videos_v1";
    const STORAGE_DELETED_ROUNDS = "golf_scorecard_deleted_rounds_v1";

    // GitHub 1-Click Auto-Sync Storage Keys
    const STORAGE_GH_TOKEN = "golf_scorecard_gh_token_v1";
    const STORAGE_GH_REPO = "golf_scorecard_gh_repo_v1";
    const GH_OWNER = "mberggren241";
    const GH_DEFAULT_REPO = "Golf-Scorecard";
    const GH_SYNC_PATH = "golf-sync.json";
    const GH_BRANCH = "main";

    let customCourses = {};
    let customPhotoOverrides = {};
    let customGuides = {};
    let savedVideos = [];
    let photoTargetCourseKey = null;
    let thumbTargetVideoId = null;
    let activeRound = null;
    let selectedCourseKey = null;
    let selectedTeeKey = null;
    let activeHole = 1;
    let activeGpsWatch = null;
    let syncGpsLock = null;

    let scorecardEditRound = null;
    let scorecardEditHistoryIdx = null;

    // GitHub Auto-Sync State
    let isGhSyncing = false;
    let pendingGhSync = false;
    let ghDebounceTimer = null;

    /* ================= 1-CLICK GITHUB AUTO-SYNC ENGINE ================= */
    function getGhToken() {
      try { return localStorage.getItem(STORAGE_GH_TOKEN) || ""; } catch (e) { return ""; }
    }

    function getGhRepo() {
      try {
        const r = (localStorage.getItem(STORAGE_GH_REPO) || "").trim();
        if (!r) return GH_DEFAULT_REPO;
        return r.includes("/") ? r.split("/").pop() : r;
      } catch (e) {
        return GH_DEFAULT_REPO;
      }
    }

    function setGhCredentials(repoName, token) {
      try {
        const cleanRepo = (repoName || GH_DEFAULT_REPO).trim();
        localStorage.setItem(STORAGE_GH_REPO, cleanRepo.includes("/") ? cleanRepo.split("/").pop() : cleanRepo);
        if (token) localStorage.setItem(STORAGE_GH_TOKEN, token.trim());
        else localStorage.removeItem(STORAGE_GH_TOKEN);
      } catch (e) {}
    }

    function setGhPillState(state, label) {
      const dot = document.getElementById("ghStatusDot");
      const text = document.getElementById("ghStatusText");
      const badge = document.getElementById("ghModalBadge");
      if (text) text.textContent = label;
      if (badge) badge.textContent = label;
      if (dot) {
        dot.className = "gh-pill-dot";
        if (state === "synced") dot.classList.add("synced");
        else if (state === "syncing") dot.classList.add("syncing");
        else if (state === "error") dot.classList.add("error");
      }
    }

    function utf8ToBase64(str) {
      const bytes = new TextEncoder().encode(str);
      let bin = "";
      for (let i = 0; i < bytes.length; i++) bin += String.fromCharCode(bytes[i]);
      return btoa(bin);
    }

    function base64ToUtf8(b64) {
      const bin = atob(b64.replace(/\s/g, ""));
      const bytes = new Uint8Array(bin.length);
      for (let i = 0; i < bin.length; i++) bytes[i] = bin.charCodeAt(i);
      return new TextDecoder().decode(bytes);
    }

    function scheduleGitHubSync() {
      if (!getGhToken()) return;
      setGhPillState("syncing", "Saving...");
      clearTimeout(ghDebounceTimer);
      ghDebounceTimer = setTimeout(() => {
        pushToGitHubNow(false);
      }, 900);
    }

    async function fetchRemoteSyncFile(token, repo) {
      const apiUrl = `https://api.github.com/repos/${GH_OWNER}/${repo}/contents/${GH_SYNC_PATH}?ref=${GH_BRANCH}&t=${Date.now()}`;
      const res = await fetch(apiUrl, {
        headers: {
          "Accept": "application/vnd.github+json",
          "Authorization": `Bearer ${token}`,
          "X-GitHub-Api-Version": "2022-11-28"
        },
        cache: "no-store"
      });
      if (res.status === 404) return null; // File doesn't exist yet in repo
      if (!res.ok) {
        const err = await res.json().catch(() => ({}));
        throw new Error(err.message || `GitHub HTTP ${res.status}`);
      }
      const data = await res.json();
      return {
        sha: data.sha,
        text: base64ToUtf8(data.content)
      };
    }

    async function pushToGitHubNow(isManual) {
      const token = getGhToken();
      const repo = getGhRepo();
      if (!token) {
        setGhPillState("unconfigured", "Setup Auto-Sync");
        return false;
      }

      if (isGhSyncing) {
        pendingGhSync = true;
        return false;
      }

      isGhSyncing = true;
      setGhPillState("syncing", "Syncing...");

      try {
        // 1. Check if remote golf-sync.json already exists and merge its data first so nothing is overwritten
        const existing = await fetchRemoteSyncFile(token, repo);
        let remoteSha = null;
        if (existing) {
          remoteSha = existing.sha;
          if (existing.text) {
            mergeSyncJsonSilently(existing.text);
          }
        }

        // 2. Build full payload (always including photos for cloud sync)
        const photoBox = document.getElementById("exportIncludePhotos");
        const prevChecked = photoBox ? photoBox.checked : true;
        if (photoBox) photoBox.checked = true;
        const payload = buildFullSyncPayload();
        if (photoBox) photoBox.checked = prevChecked;

        const bodyObj = {
          message: "Auto-sync Golf Scorecard data",
          content: utf8ToBase64(JSON.stringify(payload)),
          branch: GH_BRANCH
        };
        if (remoteSha) bodyObj.sha = remoteSha;

        const putUrl = `https://api.github.com/repos/${GH_OWNER}/${repo}/contents/${GH_SYNC_PATH}`;
        const putRes = await fetch(putUrl, {
          method: "PUT",
          headers: {
            "Accept": "application/vnd.github+json",
            "Authorization": `Bearer ${token}`,
            "Content-Type": "application/json",
            "X-GitHub-Api-Version": "2022-11-28"
          },
          body: JSON.stringify(bodyObj)
        });

        if (!putRes.ok) {
          const err = await putRes.json().catch(() => ({}));
          throw new Error(err.message || `Commit failed (${putRes.status})`);
        }

        setGhPillState("synced", "Synced ✓");
        updateSyncInventoryText();
        if (isManual) {
          showStatus("ghSyncStatusMsg", `✓ Connected & synced to ${GH_OWNER}/${repo}!`, false);
        } else {
          const msgEl = document.getElementById("ghSyncStatusMsg");
          if (msgEl && msgEl.style.display === "block") {
            showStatus("ghSyncStatusMsg", `✓ Last synced at ${new Date().toLocaleTimeString()}`, false);
          }
        }
        return true;
      } catch (e) {
        setGhPillState("error", "Sync Error");
        showStatus("ghSyncStatusMsg", `Sync error (${GH_OWNER}/${repo}): ${e.message}`, true);
        return false;
      } finally {
        isGhSyncing = false;
        if (pendingGhSync) {
          pendingGhSync = false;
          scheduleGitHubSync();
        }
      }
    }

    async function pullFromGitHubNow(silent) {
      const token = getGhToken();
      const repo = getGhRepo();
      if (!token) {
        if (!silent) showStatus("ghSyncStatusMsg", "Paste your GitHub token first.", true);
        return;
      }
      if (isGhSyncing) return;

      try {
        if (!silent) setGhPillState("syncing", "Pulling...");
        const existing = await fetchRemoteSyncFile(token, repo);
        if (!existing) {
          // First time connecting to a fresh repo—push local data up to create golf-sync.json
          await pushToGitHubNow(!silent);
          return;
        }
        const summary = mergeSyncJsonSilently(existing.text);
        setGhPillState("synced", "Synced ✓");
        updateSyncInventoryText();
        if (!silent) {
          showStatus("ghSyncStatusMsg", summary || `✓ Pulled latest from ${GH_OWNER}/${repo} (all up to date).`, false);
        }
      } catch (e) {
        if (!silent) {
          setGhPillState("error", "Sync Error");
          showStatus("ghSyncStatusMsg", `Pull error: ${e.message}`, true);
        }
      }
    }

    function connectGitHubAutoSync() {
      const repoVal = document.getElementById("ghRepoInput").value.trim() || GH_DEFAULT_REPO;
      const tokenVal = document.getElementById("ghTokenInput").value.trim();
      if (!tokenVal) {
        showStatus("ghSyncStatusMsg", "Please paste your github_pat_... token first.", true);
        return;
      }
      setGhCredentials(repoVal, tokenVal);
      document.getElementById("ghDisconnectBtn").style.display = "block";
      pushToGitHubNow(true);
    }

    function disconnectGitHubAutoSync() {
      setGhCredentials(getGhRepo(), "");
      document.getElementById("ghTokenInput").value = "";
      document.getElementById("ghDisconnectBtn").style.display = "none";
      setGhPillState("unconfigured", "Setup Auto-Sync");
      showStatus("ghSyncStatusMsg", "Disconnected auto-sync token on this device.", "warn");
    }

    function getAllCourses() {
      const merged = {};
      Object.entries(BUILTIN_COURSES).forEach(([k, c]) => {
        merged[k] = Object.assign({}, c);
        if (customPhotoOverrides[k]) merged[k].photo = customPhotoOverrides[k];
      });
      Object.entries(customCourses).forEach(([k, c]) => {
        merged[k] = Object.assign({}, c);
        if (customPhotoOverrides[k]) merged[k].photo = customPhotoOverrides[k];
      });
      return merged;
    }

    function getAllGuides() {
      return Object.assign({}, BUILTIN_GUIDES, customGuides);
    }

    function extractStateInfo(courseObj) {
      const text = `${courseObj.address || ''} ${courseObj.location || ''}`;
      const match = text.match(/(?:,\s*|\s)([A-Z]{2})(?:\s+\d{5})?\s*$/);
      if (match && STATE_NAMES[match[1]]) {
        const abbr = match[1];
        return { code: abbr, label: `${STATE_NAMES[abbr]} (${abbr})` };
      }
      const commaMatch = text.match(/,\s*([A-Z]{2})\b/);
      if (commaMatch && STATE_NAMES[commaMatch[1]]) {
        const abbr = commaMatch[1];
        return { code: abbr, label: `${STATE_NAMES[abbr]} (${abbr})` };
      }
      return { code: "ZZ_OTHER", label: "Other Locations" };
    }

    function loadCustomCourses() {
      try {
        const raw = localStorage.getItem(STORAGE_CUSTOM_COURSES);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && typeof parsed === 'object') customCourses = parsed;
        }
      } catch (e) {}

      try {
        const rawPhotos = localStorage.getItem(STORAGE_COURSE_PHOTOS);
        if (rawPhotos) {
          const parsedPhotos = JSON.parse(rawPhotos);
          if (parsedPhotos && typeof parsedPhotos === 'object') customPhotoOverrides = parsedPhotos;
        }
      } catch (e) {}

      try {
        const rawGuides = localStorage.getItem(STORAGE_CUSTOM_GUIDES);
        if (rawGuides) {
          const parsedGuides = JSON.parse(rawGuides);
          if (parsedGuides && typeof parsedGuides === 'object') customGuides = parsedGuides;
        }
      } catch (e) {}

      try {
        const rawVideos = localStorage.getItem(STORAGE_SAVED_VIDEOS);
        if (rawVideos) {
          const parsedVideos = JSON.parse(rawVideos);
          if (Array.isArray(parsedVideos)) savedVideos = parsedVideos;
        }
      } catch (e) {}
    }

    let storageFailures = [];
    let activeSaveWarned = false;

    function trySave(key, value, label) {
      try {
        localStorage.setItem(key, value);
        return true;
      } catch (e) {
        storageFailures.push(label);
        return false;
      }
    }

    function reportStorageFailures() {
      if (storageFailures.length === 0) return false;
      const what = Array.from(new Set(storageFailures)).join(', ');
      storageFailures = [];
      alert(`Could not save ${what}: this device's browser storage is full or blocked. Remove unused custom courses or photos, then try again.`);
      return true;
    }

    function saveCustomCourses(skipGh) {
      const ok = trySave(STORAGE_CUSTOM_COURSES, JSON.stringify(customCourses), 'custom courses');
      if (ok && !skipGh) scheduleGitHubSync();
      return ok;
    }

    function saveCustomPhotoOverrides(skipGh) {
      const ok = trySave(STORAGE_COURSE_PHOTOS, JSON.stringify(customPhotoOverrides), 'course photos');
      if (ok && !skipGh) scheduleGitHubSync();
      return ok;
    }

    function saveCustomGuides(skipGh) {
      const ok = trySave(STORAGE_CUSTOM_GUIDES, JSON.stringify(customGuides), 'practice guides');
      if (ok && !skipGh) scheduleGitHubSync();
      return ok;
    }

    function saveVideosList(skipGh) {
      const ok = trySave(STORAGE_SAVED_VIDEOS, JSON.stringify(savedVideos), 'saved videos');
      if (ok && !skipGh) scheduleGitHubSync();
      return ok;
    }

    function loadDeletedRounds() {
      try {
        const o = JSON.parse(localStorage.getItem(STORAGE_DELETED_ROUNDS) || '{}');
        return (o && typeof o === 'object' && !Array.isArray(o)) ? o : {};
      } catch (e) {
        return {};
      }
    }

    function saveDeletedRounds(map, skipGh) {
      const cutoff = new Date(Date.now() - 400 * 24 * 3600 * 1000).toISOString();
      Object.keys(map).forEach(id => { if (typeof map[id] !== 'string' || map[id] < cutoff) delete map[id]; });
      const ok = trySave(STORAGE_DELETED_ROUNDS, JSON.stringify(map), 'deleted-round markers');
      if (ok && !skipGh) scheduleGitHubSync();
      return ok;
    }

    /* ================= GOLF VIDEOS VAULT ================= */
    function extractYouTubeId(url) {
      if (typeof url !== 'string') return null;
      const m = url.match(/(?:youtube\.com\/(?:watch\?(?:.*&)?v=|embed\/|shorts\/|live\/)|youtu\.be\/)([A-Za-z0-9_-]{11})/i);
      return m ? m[1] : null;
    }

    function detectVideoSource(url) {
      const ytId = extractYouTubeId(url);
      if (ytId) return { type: 'youtube', ytId: ytId, label: 'YouTube' };
      if (/facebook\.com|fb\.watch/i.test(url)) return { type: 'facebook', ytId: null, label: 'Facebook Video' };
      return { type: 'web', ytId: null, label: 'Video Link' };
    }

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function openVideosScreen() {
      renderVideosScreen();
      showScreen('videosScreen');
    }

    async function addSavedVideo() {
      const urlEl = document.getElementById('videoUrlInput');
      const catEl = document.getElementById('videoCatInput');
      const titleEl = document.getElementById('videoTitleInput');

      let rawUrl = (urlEl.value || '').trim();
      if (!rawUrl) {
        alert("Please paste a YouTube or Facebook video link first.");
        return;
      }
      if (!/^https?:\/\//i.test(rawUrl)) {
        rawUrl = 'https://' + rawUrl;
      }
      const cleanUrl = safeUrl(rawUrl, false);
      if (!cleanUrl) {
        alert("Please enter a valid http:// or https:// video link.");
        return;
      }

      const category = VIDEO_CATEGORIES.includes(catEl.value) ? catEl.value : 'Driver';
      const src = detectVideoSource(cleanUrl);
      let title = (titleEl.value || '').trim();

      if (!title && src.type === 'youtube') {
        try {
          const res = await fetch(`https://noembed.com/embed?url=${encodeURIComponent(cleanUrl)}`);
          if (res.ok) {
            const data = await res.json();
            if (data && typeof data.title === 'string' && data.title.trim()) {
              title = data.title.trim();
            }
          }
        } catch (e) {}
      }

      if (!title) {
        title = src.type === 'youtube'
          ? `${category} YouTube Drill`
          : (src.type === 'facebook' ? `${category} Facebook Video` : `${category} Golf Video`);
      }

      const item = {
        id: 'vid_' + Date.now(),
        url: cleanUrl,
        title: title,
        category: category,
        sourceType: src.type,
        ytId: src.ytId,
        thumb: src.ytId ? `https://i.ytimg.com/vi/${src.ytId}/hqdefault.jpg` : ''
      };

      savedVideos.unshift(item);
      saveVideosList();
      reportStorageFailures();

      urlEl.value = '';
      titleEl.value = '';
      renderVideosScreen();
    }

    function deleteSavedVideo(id) {
      const target = savedVideos.find(v => v.id === id);
      if (!target) return;
      if (confirm(`Remove "${target.title}" from Golf Videos?`)) {
        savedVideos = savedVideos.filter(v => v.id !== id);
        saveVideosList();
        reportStorageFailures();
        renderVideosScreen();
      }
    }

    function triggerVideoThumbPicker(videoId) {
      thumbTargetVideoId = videoId;
      const input = document.getElementById('videoThumbFileInput');
      input.value = '';
      input.click();
    }

    function handleVideoThumbPicked(event) {
      const file = event.target.files[0];
      if (!file || !thumbTargetVideoId) return;

      const reader = new FileReader();
      reader.onload = function(e) {
        const img = new Image();
        img.onload = function() {
          const maxW = 280;
          const scale = Math.min(1, maxW / img.width);
          const canvas = document.createElement('canvas');
          canvas.width = Math.round(img.width * scale);
          canvas.height = Math.round(img.height * scale);
          const ctx = canvas.getContext('2d');
          ctx.drawImage(img, 0, 0, canvas.width, canvas.height);

          const compressedDataUrl = canvas.toDataURL('image/jpeg', 0.8);
          const vid = savedVideos.find(v => v.id === thumbTargetVideoId);
          if (vid) {
            vid.thumb = compressedDataUrl;
            saveVideosList();
            reportStorageFailures();
            renderVideosScreen();
          }
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    function renderVideosScreen() {
      const container = document.getElementById('videoCategoriesContainer');
      if (!container) return;
      container.innerHTML = '';

      VIDEO_CATEGORIES.forEach(cat => {
        const items = savedVideos.filter(v => (v.category || 'Driver') === cat);
        const groupEl = document.createElement('div');
        groupEl.className = 'video-cat-group';

        const headerEl = document.createElement('div');
        headerEl.className = 'state-group-header';
        headerEl.innerHTML = `
          <span class="state-group-title">🏌️ ${cat}</span>
          <span class="state-group-count">${items.length} ${items.length === 1 ? 'Video' : 'Videos'}</span>
        `;
        groupEl.appendChild(headerEl);

        const stackEl = document.createElement('div');
        stackEl.className = 'video-cat-stack';

        if (items.length === 0) {
          const emptyEl = document.createElement('div');
          emptyEl.style.cssText = 'font-size:12px; color:#bbf7d0; opacity:0.75; padding:4px 8px;';
          emptyEl.textContent = `No ${cat.toLowerCase()} videos saved yet.`;
          stackEl.appendChild(emptyEl);
        } else {
          items.forEach(v => {
            const src = detectVideoSource(v.url);
            const fallbackCls = src.type === 'facebook' ? 'fb-bg' : (src.type === 'youtube' ? 'yt-bg' : 'web-bg');
            const fallbackLabel = src.type === 'facebook' ? 'FACEBOOK' : (src.type === 'youtube' ? 'YOUTUBE' : 'VIDEO');

            const thumbHtml = v.thumb
              ? `<img src="${escapeHtml(v.thumb)}" alt="${escapeHtml(v.title)}" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
                 <div class="video-thumb-fallback ${fallbackCls}" style="display:none;">▶ ${fallbackLabel}</div>`
              : `<div class="video-thumb-fallback ${fallbackCls}">▶ ${fallbackLabel}</div>`;

            const wrap = document.createElement('div');
            wrap.className = 'video-tile-wrap';
            wrap.innerHTML = `
              <div class="video-tile" onclick="window.open('${escapeHtml(v.url)}', '_blank', 'noopener')">
                <div class="video-thumb-box">
                  ${thumbHtml}
                  <span class="video-play-badge">▶ Watch</span>
                </div>
                <div class="video-info-box">
                  <div class="video-tile-title">${escapeHtml(v.title)}</div>
                  <div class="video-tile-source">${src.label}</div>
                </div>
              </div>
              <div class="video-tile-actions">
                <button type="button" class="video-mini-btn video-del-btn" onclick="event.stopPropagation(); deleteSavedVideo('${escapeHtml(v.id)}')">✕</button>
                <button type="button" class="video-mini-btn video-cam-btn" title="Set Thumbnail Photo" onclick="event.stopPropagation(); triggerVideoThumbPicker('${escapeHtml(v.id)}')">📷</button>
              </div>
            `;
            stackEl.appendChild(wrap);
          });
        }

        groupEl.appendChild(stackEl);
        container.appendChild(groupEl);
      });
    }

    /* ================= IN-APP SCREENSHOT / PHOTO PICKER ================= */
    function triggerCoursePhotoPicker(courseKey) {
      photoTargetCourseKey = courseKey;
      const input = document.getElementById('coursePhotoFileInput');
      input.value = '';
      input.click();
    }

    function handleCoursePhotoPicked(event) {
      const file = event.target.files[0];
      if (!file || !photoTargetCourseKey) return;

      const reader = new FileReader();
      reader.onload = function(e) {
        const img = new Image();
        img.onload = function() {
          const maxW = 380;
          const scale = Math.min(1, maxW / img.width);
          const canvas = document.createElement('canvas');
          canvas.width = Math.round(img.width * scale);
          canvas.height = Math.round(img.height * scale);
          const ctx = canvas.getContext('2d');
          ctx.drawImage(img, 0, 0, canvas.width, canvas.height);

          const compressedDataUrl = canvas.toDataURL('image/jpeg', 0.8);
          customPhotoOverrides[photoTargetCourseKey] = compressedDataUrl;

          if (customCourses[photoTargetCourseKey]) {
            customCourses[photoTargetCourseKey].photo = compressedDataUrl;
            saveCustomCourses(true);
          }
          saveCustomPhotoOverrides();
          reportStorageFailures();
          renderWelcomeCourses();
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    function migrateLegacyStorage() {
      try {
        let hist = JSON.parse(localStorage.getItem(STORAGE_HISTORY) || "[]");
        const legacyKeys = [
          "golf_scorecard_history_v29",
          "golf_scorecard_history_v28",
          "golf_scorecard_history_v27",
          "golf_scorecard_history_v26",
          "golf_scorecard_history_v24"
        ];
        legacyKeys.forEach(k => {
          const raw = localStorage.getItem(k);
          if (raw) {
            const arr = JSON.parse(raw);
            if (Array.isArray(arr)) {
              arr.forEach(item => {
                if (!hist.some(h => h.id === item.id)) hist.push(item);
              });
            }
          }
        });
        localStorage.setItem(STORAGE_HISTORY, JSON.stringify(hist));

        const oldActive = localStorage.getItem("golf_scorecard_active_v294") || localStorage.getItem("golf_scorecard_active_v293");
        if (oldActive && !localStorage.getItem(STORAGE_ACTIVE)) {
          localStorage.setItem(STORAGE_ACTIVE, oldActive);
        }
      } catch (e) {}
    }

    function initApp() {
      migrateLegacyStorage();
      loadCustomCourses();
      populateClubDropdowns();
      renderWelcomeCourses();
      checkOpenRoundStatus();

      if (getGhToken()) {
        setGhPillState("synced", "Synced ✓");
        pullFromGitHubNow(true);
      } else {
        setGhPillState("unconfigured", "Setup Auto-Sync");
      }
    }

    function showScreen(id) {
      stopActiveGpsWatch();
      document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
      document.getElementById(id).classList.add('active');
      window.scrollTo(0, 0);
      if (id === 'welcomeScreen') {
        renderWelcomeCourses();
        checkOpenRoundStatus();
      }
    }

    function populateClubDropdowns() {
      ['teeClub', 'shot2Club', 'shot3Club'].forEach((id, idx) => {
        const sel = document.getElementById(id);
        sel.innerHTML = idx > 0 ? '<option value="">Select Club...</option>' : '';
        CLUB_LIST.forEach(c => {
          const opt = document.createElement('option');
          opt.value = c;
          opt.textContent = c;
          sel.appendChild(opt);
        });
      });
    }

    function getTeeRowClass(teeKey, teeName) {
      const s = (teeKey + " " + teeName).toLowerCase();
      if (s.includes("black")) return "tee-black";
      if (s.includes("blue")) return "tee-blue";
      if (s.includes("green")) return "tee-green";
      if (s.includes("gold")) return "tee-gold";
      if (s.includes("orange")) return "tee-orange";
      if (s.includes("red")) return "tee-red";
      return "tee-white";
    }

    function buildPlaceCardHTML(courseKey, isCustom) {
      const all = getAllCourses();
      const c = all[courseKey];
      if (!c) return '';

      const totPar = c.pars.reduce((a, b) => a + Number(b || 4), 0);
      const displayAddress = c.address || c.location || "Golf Course";
      const mapHref = c.mapUrl || ("https://maps.google.com/?q=" + encodeURIComponent(c.name + " " + displayAddress));
      const customTag = isCustom ? `<span class="cc-custom-badge">CUSTOM</span>` : '';

      const photoBlock = c.photo
        ? `<img src="${c.photo}" alt="${c.name}" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
           <div class="place-photo-fallback" style="display:none;">
             <div class="golf-icon">⛳</div>
             <div class="golf-par-tag">PAR ${totPar}</div>
           </div>`
        : `<div class="place-photo-fallback">
             <div class="golf-icon">⛳</div>
             <div class="golf-par-tag">PAR ${totPar}</div>
           </div>`;

      return `
        <div class="place-card">
          <div class="place-photo-box">
            ${photoBlock}
          </div>
          <div class="place-info-box">
            <div class="place-title">${c.name}${customTag}</div>
            <div class="place-address">${displayAddress}</div>
            <a class="place-map-link" href="${mapHref}" target="_blank" rel="noopener" onclick="event.stopPropagation();">
              maps.app.goo.gl
            </a>
          </div>
        </div>
      `;
    }

    function buildMiniScorecardHTML(courseKey, isCustom) {
      const all = getAllCourses();
      const c = all[courseKey];
      if (!c) return '';

      let frontHead = '', backHead = '';
      let frontParCells = '', backParCells = '';
      let frontHcpCells = '', backHcpCells = '';
      let outPar = 0, inPar = 0;

      for (let i = 0; i < 9; i++) {
        const p = Number(c.pars[i] || 4);
        frontHead += `<th>${i + 1}</th>`;
        frontParCells += `<td>${p}</td>`;
        frontHcpCells += `<td>${c.hcp ? c.hcp[i] : '-'}</td>`;
        outPar += p;
      }
      for (let i = 9; i < 18; i++) {
        const p = Number(c.pars[i] || 4);
        backHead += `<th>${i + 1}</th>`;
        backParCells += `<td>${p}</td>`;
        backHcpCells += `<td>${c.hcp ? c.hcp[i] : '-'}</td>`;
        inPar += p;
      }
      const totPar = outPar + inPar;

      let teeRows = '';
      Object.entries(c.tees).forEach(([tKey, t]) => {
        let frontCells = '', backCells = '';
        let outYds = 0, inYds = 0;
        for (let i = 0; i < 9; i++) {
          const y = Number(t.yards[i] || 0);
          frontCells += `<td>${y}</td>`;
          outYds += y;
        }
        for (let i = 9; i < 18; i++) {
          const y = Number(t.yards[i] || 0);
          backCells += `<td>${y}</td>`;
          inYds += y;
        }
        const totYds = outYds + inYds;
        const cls = getTeeRowClass(tKey, t.name);
        const shortName = t.name
          .replace(" Tees", "")
          .replace(" (Men's)", "")
          .replace("Championship", "CHAMP")
          .toUpperCase();

        teeRows += `
          <tr class="${cls}">
            <td class="tee-name-col">${shortName}</td>
            ${frontCells}
            <td class="col-summary-cell">${outYds}</td>
            ${backCells}
            <td class="col-summary-cell">${inYds}</td>
            <td class="col-summary-cell">${totYds}</td>
          </tr>
        `;
      });

      const customTag = isCustom ? `<span class="cc-custom-badge">CUSTOM</span>` : '';

      return `
        <div class="scorecard-sheet">
          <div class="cc-header">
            <div class="cc-title">${c.name}${customTag}</div>
            <div class="cc-sub">${c.address || c.location || ''} · Par ${totPar}</div>
          </div>
          <div class="table-scroll-wrap">
            <table class="full-scorecard-table">
              <thead>
                <tr>
                  <th class="tee-name-col">HOLE</th>
                  ${frontHead}
                  <th class="col-summary-cell">OUT</th>
                  ${backHead}
                  <th class="col-summary-cell">IN</th>
                  <th class="col-summary-cell">TOT</th>
                </tr>
              </thead>
              <tbody>
                ${teeRows}
                <tr class="row-hcp">
                  <td class="tee-name-col">HCP</td>
                  ${frontHcpCells}
                  <td class="col-summary-cell"></td>
                  ${backHcpCells}
                  <td class="col-summary-cell"></td>
                  <td class="col-summary-cell"></td>
                </tr>
                <tr class="row-par">
                  <td class="tee-name-col">PAR</td>
                  ${frontParCells}
                  <td class="col-summary-cell">${outPar}</td>
                  ${backParCells}
                  <td class="col-summary-cell">${inPar}</td>
                  <td class="col-summary-cell">${totPar}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function renderWelcomeCourses() {
      const container = document.getElementById('courseCardsContainer');
      container.innerHTML = '';
      const all = getAllCourses();

      const stateBuckets = {};
      Object.keys(all).forEach(key => {
        if (key === 'standard_72') return;
        const c = all[key];
        const st = extractStateInfo(c);
        if (!stateBuckets[st.code]) {
          stateBuckets[st.code] = { label: st.label, items: [] };
        }
        stateBuckets[st.code].items.push({
          key: key,
          course: c,
          isCustom: Boolean(customCourses[key])
        });
      });

      const sortedStateCodes = Object.keys(stateBuckets).sort((a, b) =>
        stateBuckets[a].label.localeCompare(stateBuckets[b].label)
      );

      sortedStateCodes.forEach(code => {
        const bucket = stateBuckets[code];
        bucket.items.sort((a, b) => a.course.name.localeCompare(b.course.name));

        const groupEl = document.createElement('div');
        groupEl.className = 'state-group';

        const headerEl = document.createElement('div');
        headerEl.className = 'state-group-header';
        headerEl.innerHTML = `
          <span class="state-group-title">📍 ${bucket.label}</span>
          <span class="state-group-count">${bucket.items.length} ${bucket.items.length === 1 ? 'Course' : 'Courses'}</span>
        `;
        groupEl.appendChild(headerEl);

        const stackEl = document.createElement('div');
        stackEl.className = 'state-course-stack';

        bucket.items.forEach(item => {
          const wrap = document.createElement('div');
          wrap.className = 'course-card-wrap';
          wrap.innerHTML = buildPlaceCardHTML(item.key, item.isCustom);
          wrap.querySelector('.place-card').onclick = () => selectCourse(item.key);

          const photoBtn = document.createElement('button');
          photoBtn.type = 'button';
          photoBtn.className = 'change-photo-btn';
          photoBtn.textContent = '📷 Photo';
          photoBtn.onclick = (e) => {
            e.stopPropagation();
            triggerCoursePhotoPicker(item.key);
          };
          wrap.appendChild(photoBtn);

          if (item.isCustom) {
            const delBtn = document.createElement('button');
            delBtn.type = 'button';
            delBtn.className = 'delete-custom-course-btn';
            delBtn.textContent = '✕ Remove';
            delBtn.onclick = (e) => {
              e.stopPropagation();
              deleteCustomCourse(item.key);
            };
            wrap.appendChild(delBtn);
          }

          stackEl.appendChild(wrap);
        });

        groupEl.appendChild(stackEl);
        container.appendChild(groupEl);
      });

      const genBtn = document.createElement('div');
      genBtn.className = 'generic-card-btn';
      genBtn.textContent = 'Generic Scorecard';
      genBtn.onclick = () => selectCourse('standard_72');
      container.appendChild(genBtn);
    }

    function deleteCustomCourse(key) {
      const c = customCourses[key];
      if (!c) return;
      if (confirm(`Remove "${c.name}" from your saved courses?`)) {
        delete customCourses[key];
        delete customPhotoOverrides[key];
        saveCustomCourses(true);
        saveCustomPhotoOverrides();
        reportStorageFailures();
        renderWelcomeCourses();
      }
    }

    function checkOpenRoundStatus() {
      try {
        const raw = localStorage.getItem(STORAGE_ACTIVE);
        const btn = document.getElementById('loadOpenRoundBtn');
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && Array.isArray(parsed.holes) && parsed.holes.length === 18) {
            activeRound = parsed;
            btn.style.display = 'block';
            btn.textContent = `▶ Load Open Round (${parsed.courseName})`;
            return;
          }
        }
        btn.style.display = 'none';
      } catch (e) {}
    }

    function resumeOpenRound() {
      if (!activeRound) return;
      activeHole = activeRound.lastHole || 1;
      openScoringScreen();
    }

    /* ================= PRACTICE GUIDES SCREEN ================= */
    function openGuidesScreen(preferredKey) {
      const all = getAllGuides();
      const sel = document.getElementById('guideSelector');
      const prevVal = preferredKey || sel.value;
      sel.innerHTML = '';

      Object.entries(all).forEach(([k, g]) => {
        const opt = document.createElement('option');
        opt.value = k;
        opt.textContent = g.title;
        sel.appendChild(opt);
      });

      if (prevVal && all[prevVal]) sel.value = prevVal;
      renderSelectedGuide();
      showScreen('guidesScreen');
    }

    function renderSelectedGuide() {
      const all = getAllGuides();
      const key = document.getElementById('guideSelector').value;
      const g = all[key] || Object.values(all)[0];
      const container = document.getElementById('activeGuideContent');
      if (!g) {
        container.innerHTML = '';
        return;
      }

      const isCustom = Boolean(customGuides[key]);
      const delButtonHtml = isCustom
        ? `<button type="button" class="del-btn" onclick="deleteCustomGuide('${key}')">Delete</button>`
        : '';

      let tableHtml = '';
      if (Array.isArray(g.columns) && Array.isArray(g.rows)) {
        const ths = g.columns.map(col => `<th>${col}</th>`).join('');
        const trs = g.rows.map(r => {
          const tds = r.cells.map((val, idx) => {
            let cls = '';
            if (idx === 1) cls = 'smash-cell';
            if (idx === 2) cls = 'carry-cell';
            return `<td class="${cls}">${val}</td>`;
          }).join('');
          return `<tr>${tds}</tr>`;
        }).join('');
        tableHtml = `
          <div class="table-scroll-wrap">
            <table class="guide-table">
              <thead><tr>${ths}</tr></thead>
              <tbody>${trs}</tbody>
            </table>
          </div>
        `;
      }

      let notesHtml = '';
      if (Array.isArray(g.rows)) {
        const items = g.rows.filter(r => r.note).map(r => `
          <details class="guide-note-item" open>
            <summary class="guide-note-summary">
              <span>${r.cells[0]}</span>
              <span style="color:#34d399; font-size:12px;">${r.cells[2] || ''}</span>
            </summary>
            <div class="guide-note-body">${r.note}</div>
          </details>
        `).join('');
        if (items) {
          notesHtml = `<div style="margin-top:10px;"><div class="field-label">Club Notes &amp; Session Benchmarks</div>${items}</div>`;
        }
      }

      const sectionsHtml = Array.isArray(g.sections)
        ? g.sections.map(sec => `
            <details class="guide-note-item" open>
              <summary class="guide-note-summary"><span>${sec.heading}</span></summary>
              <div class="guide-note-body">${sec.body}</div>
            </details>
          `).join('')
        : '';

      const calloutHtml = g.callout
        ? `<div class="guide-callout-box">${g.callout}</div>`
        : '';

      container.innerHTML = `
        <div class="guide-card-shell">
          <div class="guide-header-block">
            <div>
              <div class="guide-main-title">${g.title}</div>
              <div class="guide-sub-meta">${g.subtitle || ''}</div>
            </div>
            ${delButtonHtml}
          </div>
          ${tableHtml}
          ${sectionsHtml}
          ${notesHtml}
          ${calloutHtml}
        </div>
      `;
    }

    function deleteCustomGuide(key) {
      const g = customGuides[key];
      if (!g) return;
      if (confirm(`Remove "${g.title}" from your practice guides?`)) {
        delete customGuides[key];
        saveCustomGuides();
        reportStorageFailures();
        openGuidesScreen();
      }
    }

    /* ================= TEE SELECTION FLOW ================= */
    function selectCourse(courseKey) {
      const all = getAllCourses();
      selectedCourseKey = courseKey;
      selectedTeeKey = null;
      const c = all[courseKey];

      const preview = document.getElementById('selectedCoursePreview');
      preview.innerHTML = courseKey === 'standard_72'
        ? `<div class="generic-card-btn" style="cursor:default;">Generic Par 72 Scorecard</div>`
        : buildMiniScorecardHTML(courseKey, Boolean(customCourses[courseKey]));

      document.getElementById('roundDateInput').value = new Date().toISOString().slice(0, 10);

      const list = document.getElementById('teeOptionsList');
      list.innerHTML = '';

      Object.entries(c.tees).forEach(([tKey, t]) => {
        const outYds = t.yards.slice(0, 9).reduce((a, b) => a + Number(b), 0);
        const inYds = t.yards.slice(9, 18).reduce((a, b) => a + Number(b), 0);
        const totYds = outYds + inYds;

        let dotColor = '#ffffff';
        const lk = (tKey + " " + t.name).toLowerCase();
        if (lk.includes('black')) dotColor = '#18181b';
        else if (lk.includes('blue')) dotColor = '#2563eb';
        else if (lk.includes('green')) dotColor = '#16a34a';
        else if (lk.includes('gold')) dotColor = '#eab308';
        else if (lk.includes('orange')) dotColor = '#ea580c';
        else if (lk.includes('red')) dotColor = '#dc2626';

        const row = document.createElement('div');
        row.className = 'tee-option';
        row.innerHTML = `
          <div><span class="tee-dot" style="background:${dotColor};"></span>${t.name}</div>
          <div style="font-size:13px; color:#bbf7d0;">${outYds}/${inYds}-${totYds}</div>
          <div style="font-size:13px; color:#fde68a;">${t.rating}/${t.slope} &gt;</div>
        `;
        row.onclick = () => {
          document.querySelectorAll('.tee-option').forEach(el => el.classList.remove('selected'));
          row.classList.add('selected');
          selectedTeeKey = tKey;
          document.getElementById('startRoundBtn').disabled = false;
        };
        list.appendChild(row);
      });

      document.getElementById('startRoundBtn').disabled = true;
      showScreen('teeScreen');
    }

    function confirmStartRound() {
      if (!selectedCourseKey || !selectedTeeKey) return;
      const all = getAllCourses();
      const c = all[selectedCourseKey];
      const t = c.tees[selectedTeeKey];
      const rDate = document.getElementById('roundDateInput').value || new Date().toISOString().slice(0, 10);

      const holes = [];
      for (let i = 0; i < 18; i++) {
        const p = Number(c.pars[i] || 4);
        holes.push({
          hole: i + 1,
          par: p,
          hcp: c.hcp ? Number(c.hcp[i] || (i + 1)) : (i + 1),
          yards: Number(t.yards[i] || 380),
          calcHoleDistance: null,
          teeClub: p === 3 ? '7-Iron' : 'Driver',
          shot1Yards: null,
          shot2Club: '',
          shot2Yards: null,
          shot3Club: '',
          shot3Yards: null,
          fairway: p === 3 ? 'na' : '',
          gir: '',
          putts: null,
          score: p,
          played: false,
          gpsPoints: {}
        });
      }

      activeRound = {
        id: 'rnd_' + Date.now(),
        courseKey: selectedCourseKey,
        courseName: c.name,
        teeKey: selectedTeeKey,
        teeName: t.name,
        rating: t.rating,
        slope: t.slope,
        date: rDate,
        lastHole: 1,
        trackPlayed: true,
        holes: holes
      };

      saveActiveRound();
      activeHole = 1;
      openScoringScreen();
    }

    function saveActiveRound() {
      if (!activeRound) return;
      activeRound.lastHole = activeHole;
      try {
        localStorage.setItem(STORAGE_ACTIVE, JSON.stringify(activeRound));
      } catch (e) {
        if (!activeSaveWarned) {
          activeSaveWarned = true;
          alert("Warning: this round could not be saved to the device (storage is full or blocked). Export a sync file soon so you don't lose it.");
        }
      }
    }

    function openScoringScreen() {
      const b = document.getElementById('activeCourseBanner');
      b.innerHTML = `${activeRound.courseName} (${activeRound.teeName})<br>${activeRound.rating} / ${activeRound.slope} · ${activeRound.date}`;
      showScreen('scoringScreen');
      loadHole(activeHole);
    }

    function returnToWelcomeFromRound() {
      stopActiveGpsWatch();
      saveActiveRound();
      scheduleGitHubSync();
      showScreen('welcomeScreen');
    }

    /* ================= HOLE SCORING & <25FT GPS SATELLITE GATE ================= */
    let wakeLockSentinel = null;

    async function acquireWakeLock() {
      try {
        if (!('wakeLock' in navigator) || wakeLockSentinel) return;
        const sentinel = await navigator.wakeLock.request('screen');
        if (!activeGpsWatch && !syncGpsLock) {
          sentinel.release().catch(() => {});
          return;
        }
        wakeLockSentinel = sentinel;
        sentinel.addEventListener('release', () => {
          if (wakeLockSentinel === sentinel) wakeLockSentinel = null;
        });
      } catch (e) {}
    }

    function releaseWakeLock() {
      if (activeGpsWatch || syncGpsLock) return;
      if (wakeLockSentinel) {
        const s = wakeLockSentinel;
        wakeLockSentinel = null;
        try { s.release().catch(() => {}); } catch (e) {}
      }
    }

    document.addEventListener('visibilitychange', () => {
      if (document.visibilityState === 'visible') {
        if (activeGpsWatch || syncGpsLock) acquireWakeLock();
        if (getGhToken()) pullFromGitHubNow(true);
      }
    });

    function stopActiveGpsWatch() {
      if (activeGpsWatch && activeGpsWatch.watchId !== null) {
        navigator.geolocation.clearWatch(activeGpsWatch.watchId);
      }
      if (activeGpsWatch && activeGpsWatch.avgTimer) {
        clearTimeout(activeGpsWatch.avgTimer);
      }
      activeGpsWatch = null;
      releaseWakeLock();
      const banner = document.getElementById('gpsLockBanner');
      const overrideBtn = document.getElementById('gpsOverrideBtn');
      if (banner) banner.classList.remove('visible');
      if (overrideBtn) overrideBtn.style.display = 'none';
    }

    function renderHoleNav() {
      const nav = document.getElementById('holeNav');
      nav.innerHTML = '';
      activeRound.holes.forEach(h => {
        const pill = document.createElement('div');
        pill.className = `hole-pill ${h.hole === activeHole ? 'active' : ''} ${h.played === true ? 'played' : ''}`;
        pill.onclick = () => jumpToHole(h.hole);
        pill.innerHTML = `<span class="h-num">#${h.hole}</span><span class="h-par">Par ${h.par}</span>`;
        nav.appendChild(pill);
      });
    }

    function loadHole(num) {
      stopActiveGpsWatch();
      activeHole = num;
      renderHole();
    }

    function renderHole() {
      const h = activeRound.holes[activeHole - 1];
      if (!h.gpsPoints) h.gpsPoints = {};

      document.getElementById('currentHoleLabel').textContent = `Hole #${h.hole}`;
      document.getElementById('currentHoleHcp').textContent = `HCP ${h.hcp}`;
      document.getElementById('inputYards').value = h.yards;

      document.querySelectorAll('#parBtns .select-btn').forEach((btn, idx) => {
        btn.classList.toggle('active', [3, 4, 5][idx] === h.par);
      });

      document.getElementById('teeClub').value = CLUB_LIST.includes(h.teeClub) ? h.teeClub : 'Driver';
      document.getElementById('shot2Club').value = CLUB_LIST.includes(h.shot2Club) ? h.shot2Club : '';
      document.getElementById('shot3Club').value = CLUB_LIST.includes(h.shot3Club) ? h.shot3Club : '';

      updateHitDisplay(1, h.shot1Yards, getShotErrYds(h, 1));
      updateHitDisplay(2, h.shot2Yards, getShotErrYds(h, 2));
      updateHitDisplay(3, h.shot3Yards, getShotErrYds(h, 3));

      const teeBtn = document.getElementById('btnTeeBox');
      const greenBtn = document.getElementById('btnFrontGreen');
      const distVal = document.getElementById('holeDistanceVal');

      teeBtn.classList.remove('locking');
      if (h.gpsPoints.p0) {
        teeBtn.classList.add('locked');
        teeBtn.innerHTML = '✓ Tee Set' +
          (h.gpsPoints.p0.accFt ? `<span class="btn-acc">±${h.gpsPoints.p0.accFt} ft</span>` : '');
      } else {
        teeBtn.classList.remove('locked');
        teeBtn.textContent = 'Tee box';
      }

      greenBtn.classList.remove('locking');
      if (h.gpsPoints.frontGreen) {
        greenBtn.classList.add('locked');
        greenBtn.innerHTML = '✓ Dist Set' +
          (h.gpsPoints.frontGreen.accFt ? `<span class="btn-acc">±${h.gpsPoints.frontGreen.accFt} ft</span>` : '');
      } else {
        greenBtn.classList.remove('locked');
        greenBtn.textContent = 'Distance to Green';
      }

      if (h.calcHoleDistance !== null && h.calcHoleDistance !== undefined) {
        distVal.textContent = `${h.calcHoleDistance} yds`;
      } else {
        distVal.textContent = '--';
      }

      document.querySelectorAll('#fairwayBtns .select-btn').forEach((btn, idx) => {
        btn.classList.toggle('active', ['yes', 'no', 'na'][idx] === h.fairway);
      });
      document.querySelectorAll('#girBtns .select-btn').forEach((btn, idx) => {
        btn.classList.toggle('active', ['yes', 'no'][idx] === h.gir);
      });

      document.getElementById('puttsVal').textContent = (h.putts === null || h.putts === undefined) ? '–' : h.putts;
      document.getElementById('scoreVal').textContent = h.score;

      updatePlayedUi(h);
      renderHoleNav();
      refreshLockUi();
      saveActiveRound();
    }

    function updatePlayedUi(h) {
      const btn = document.getElementById('playedToggle');
      if (!btn) return;
      const on = h.played === true;
      btn.classList.toggle('counted', on);
      btn.textContent = on
        ? '✓ Counted in round (tap to exclude)'
        : '○ Not counted yet (tap to count this hole)';
    }

    function markHolePlayed(h) {
      if (h.played === true) return;
      h.played = true;
      updatePlayedUi(h);
      renderHoleNav();
    }

    function togglePlayedFlag() {
      if (!activeRound) return;
      const h = activeRound.holes[activeHole - 1];
      h.played = !(h.played === true);
      saveActiveRound();
      renderHole();
    }

    function getShotErrYds(h, shotNum) {
      const gp = h.gpsPoints || {};
      const a = gp[`p${shotNum - 1}`];
      const b = gp[`p${shotNum}`];
      const yards = h[`shot${shotNum}Yards`];
      if (!a || !b || yards === null || yards === undefined) return null;
      if (haversineYards(a.lat, a.lng, b.lat, b.lng) !== Number(yards)) return null;
      const errFt = Math.sqrt(Math.pow(a.accFt || 0, 2) + Math.pow(b.accFt || 0, 2));
      return Math.max(1, Math.round(errFt / 3));
    }

    function updateHitDisplay(shotNum, yards, errYds) {
      const box = document.getElementById(`hitDisplay${shotNum}`);
      const btn = document.getElementById(`calcBtn${shotNum}`);
      btn.classList.remove('locking');
      btn.textContent = 'Calc Distance';
      if (yards !== null && yards !== undefined && !isNaN(yards)) {
        box.innerHTML = `Hit: ${yards}` +
          ((errYds !== null && errYds !== undefined) ? `<span class="hit-err">±${errYds} yds</span>` : '');
        box.classList.add('has-val');
        btn.classList.add('measured');
      } else {
        box.textContent = 'Hit: --';
        box.classList.remove('has-val');
        btn.classList.remove('measured');
      }
    }

    function haversineYards(lat1, lon1, lat2, lon2) {
      const R = 6371000;
      const toRad = x => x * Math.PI / 180;
      const dLat = toRad(lat2 - lat1);
      const dLon = toRad(lon2 - lon1);
      const a = Math.sin(dLat / 2) ** 2 +
                Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLon / 2) ** 2;
      const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
      return Math.round(R * c * 1.09361);
    }

    function commitGpsFix(targetType, shotNum, fix) {
      const h = activeRound.holes[activeHole - 1];
      if (!h.gpsPoints) h.gpsPoints = {};
      h.played = true;

      if (targetType === 'p0') {
        h.gpsPoints.p0 = { lat: fix.lat, lng: fix.lng, accFt: fix.accFt };
        if (h.gpsPoints.frontGreen) {
          h.calcHoleDistance = haversineYards(
            h.gpsPoints.p0.lat, h.gpsPoints.p0.lng,
            h.gpsPoints.frontGreen.lat, h.gpsPoints.frontGreen.lng
          );
        }
      } else if (targetType === 'frontGreen') {
        h.gpsPoints.frontGreen = { lat: fix.lat, lng: fix.lng, accFt: fix.accFt };
        loadHoleGpsGridData();
        const activeCourseKey = (activeRound && activeRound.courseKey) ? activeRound.courseKey : getActiveCourseKeyForGps();
        const courseGrid = getHoleGpsForCourse(activeCourseKey);
        const savedHoleCoord = courseGrid[h.hole];

        if (savedHoleCoord && savedHoleCoord.includes(',')) {
          const parts = savedHoleCoord.split(',').map(s => parseFloat(s.trim()));
          if (parts.length === 2 && !isNaN(parts[0]) && !isNaN(parts[1])) {
            h.calcHoleDistance = haversineYards(parts[0], parts[1], fix.lat, fix.lng);
          }
        } else {
          const cardYds = Number(h.yards || 0);
          if (h.gpsPoints.p0) {
            const traveled = haversineYards(
              h.gpsPoints.p0.lat, h.gpsPoints.p0.lng,
              fix.lat, fix.lng
            );
            h.calcHoleDistance = Math.max(0, cardYds - traveled);
          } else {
            h.calcHoleDistance = cardYds;
          }
        }
      } else {
        const prevKey = `p${shotNum - 1}`;
        const pointKey = `p${shotNum}`;
        const fieldName = `shot${shotNum}Yards`;
        const prev = h.gpsPoints[prevKey];
        if (prev) {
          h.gpsPoints[pointKey] = { lat: fix.lat, lng: fix.lng, accFt: fix.accFt };
          h[fieldName] = haversineYards(prev.lat, prev.lng, fix.lat, fix.lng);
        }
      }

      if (navigator.vibrate) {
        try { navigator.vibrate(60); } catch (e) {}
      }
      stopActiveGpsWatch();
      saveActiveRound();
      loadHole(activeHole);
    }

    function startHighAccuracyGpsLock(targetType, shotNum) {
      if (!navigator.geolocation) {
        alert("GPS is not supported on this browser.");
        return;
      }

      if (activeGpsWatch && activeGpsWatch.targetType === targetType && activeGpsWatch.shotNum === shotNum) {
        stopActiveGpsWatch();
        loadHole(activeHole);
        return;
      }

      stopActiveGpsWatch();

      const banner = document.getElementById('gpsLockBanner');
      const lockText = document.getElementById('gpsLockText');
      const overrideBtn = document.getElementById('gpsOverrideBtn');

      banner.classList.add('visible');
      lockText.textContent = `🛰️ Acquiring satellites (waiting for < ${MAX_ALLOWED_ACCURACY_FEET} ft)...`;
      overrideBtn.style.display = 'none';

      if (targetType === 'p0') {
        const teeBtn = document.getElementById('btnTeeBox');
        teeBtn.classList.add('locking');
        teeBtn.textContent = 'Locking...';
      } else if (targetType === 'frontGreen') {
        const greenBtn = document.getElementById('btnFrontGreen');
        greenBtn.classList.add('locking');
        greenBtn.textContent = 'Locking...';
      } else {
        const calcBtn = document.getElementById(`calcBtn${shotNum}`);
        calcBtn.classList.add('locking');
        calcBtn.textContent = 'Locking...';
      }

      const state = {
        watchId: null,
        targetType: targetType,
        shotNum: shotNum,
        bestFix: null,
        samples: [],
        avgTimer: null
      };
      activeGpsWatch = state;
      acquireWakeLock();

      state.watchId = navigator.geolocation.watchPosition(
        pos => {
          if (activeGpsWatch !== state) return;
          const accFt = Math.max(1, Math.round((pos.coords.accuracy || 999) * 3.28084));
          const fix = {
            lat: pos.coords.latitude,
            lng: pos.coords.longitude,
            accFt: accFt
          };

          if (!state.bestFix || accFt < state.bestFix.accFt) {
            state.bestFix = fix;
          }

          if (accFt <= MAX_ALLOWED_ACCURACY_FEET) {
            state.samples.push(fix);
            if (!state.avgTimer) {
              state.avgTimer = setTimeout(() => finishAveragedLock(state), GPS_AVERAGING_WINDOW_MS);
            }
            const n = state.samples.length;
            lockText.textContent = `🛰️ Averaging ${n} fix${n === 1 ? '' : 'es'} (best ±${state.bestFix.accFt} ft)...`;
            overrideBtn.style.display = 'inline-block';
            overrideBtn.textContent = 'Use Now';
            setLockButtonLabel(targetType, shotNum, `Averaging (${n})`);
            return;
          }

          if (state.samples.length > 0) return;

          lockText.textContent = `🛰️ Refining GPS: ±${accFt} ft (waiting for < ${MAX_ALLOWED_ACCURACY_FEET} ft)`;
          overrideBtn.style.display = 'inline-block';
          overrideBtn.textContent = `Use ±${state.bestFix.accFt}ft`;

          if (targetType === 'p0') {
            document.getElementById('btnTeeBox').textContent = `±${accFt}ft`;
          } else if (targetType === 'frontGreen') {
            document.getElementById('btnFrontGreen').textContent = `±${accFt}ft`;
          } else {
            document.getElementById(`calcBtn${shotNum}`).textContent = `±${accFt}ft`;
          }
        },
        err => {
          if (activeGpsWatch !== state) return;
          if (state.samples.length > 0) {
            finishAveragedLock(state);
            return;
          }
          stopActiveGpsWatch();
          alert("Could not get GPS fix. Make sure Location Services are enabled and try again.");
          loadHole(activeHole);
        },
        { enableHighAccuracy: true, maximumAge: 0, timeout: 15000 }
      );
    }

    function averageFixes(samples) {
      let sw = 0, lat = 0, lng = 0, acc = 0;
      samples.forEach(sm => {
        const w = 1 / (sm.accFt * sm.accFt);
        sw += w;
        lat += sm.lat * w;
        lng += sm.lng * w;
        acc += sm.accFt * w;
      });
      return { lat: lat / sw, lng: lng / sw, accFt: Math.max(1, Math.round(acc / sw)) };
    }

    function finishAveragedLock(state) {
      if (activeGpsWatch !== state || state.samples.length === 0) return;
      commitGpsFix(state.targetType, state.shotNum, averageFixes(state.samples));
    }

    function getLockButtonEl(targetType, shotNum) {
      return targetType === 'p0' ? document.getElementById('btnTeeBox')
        : targetType === 'frontGreen' ? document.getElementById('btnFrontGreen')
        : document.getElementById(`calcBtn${shotNum}`);
    }

    function setLockButtonLabel(targetType, shotNum, text) {
      const el = getLockButtonEl(targetType, shotNum);
      if (el) el.textContent = text;
    }

    function refreshLockUi() {
      const st = activeGpsWatch;
      if (!st) return;
      const n = st.samples ? st.samples.length : 0;
      const label = n > 0 ? `Averaging (${n})`
        : (st.bestFix ? `±${st.bestFix.accFt}ft` : 'Locking...');
      const el = getLockButtonEl(st.targetType, st.shotNum);
      if (el) {
        el.classList.add('locking');
        el.textContent = label;
      }
    }

    function acceptBestGpsNow() {
      if (!activeGpsWatch) return;
      const st = activeGpsWatch;
      if (st.samples.length > 0) {
        commitGpsFix(st.targetType, st.shotNum, averageFixes(st.samples));
      } else if (st.bestFix) {
        commitGpsFix(st.targetType, st.shotNum, st.bestFix);
      }
    }

    function toggleHoleStartGps() {
      const h = activeRound.holes[activeHole - 1];
      if (!h.gpsPoints) h.gpsPoints = {};

      if (activeGpsWatch && activeGpsWatch.targetType === 'p0') {
        stopActiveGpsWatch();
        loadHole(activeHole);
        return;
      }

      if (h.gpsPoints.p0) {
        if (!confirm("Clear the saved tee box position for this hole?")) return;
        delete h.gpsPoints.p0;
        h.calcHoleDistance = null;
        saveActiveRound();
        loadHole(activeHole);
        return;
      }

      startHighAccuracyGpsLock('p0', 0);
    }

    function toggleFrontGreenGps() {
      const h = activeRound.holes[activeHole - 1];
      if (!h.gpsPoints) h.gpsPoints = {};

      if (activeGpsWatch && activeGpsWatch.targetType === 'frontGreen') {
        stopActiveGpsWatch();
        loadHole(activeHole);
        return;
      }

      if (h.gpsPoints.frontGreen) {
        if (!confirm("Clear the saved Distance to Green for this hole?")) return;
        delete h.gpsPoints.frontGreen;
        h.calcHoleDistance = null;
        saveActiveRound();
        loadHole(activeHole);
        return;
      }

      startHighAccuracyGpsLock('frontGreen', 0);
    }

    function toggleShotDistance(shotNum) {
      const h = activeRound.holes[activeHole - 1];
      if (!h.gpsPoints) h.gpsPoints = {};
      const fieldName = `shot${shotNum}Yards`;
      const pointKey = `p${shotNum}`;
      const prevKey = `p${shotNum - 1}`;

      if (activeGpsWatch && activeGpsWatch.targetType === 'shot' && activeGpsWatch.shotNum === shotNum) {
        stopActiveGpsWatch();
        loadHole(activeHole);
        return;
      }

      if (h[fieldName] !== null && h[fieldName] !== undefined) {
        if (!confirm(`Clear the Shot ${shotNum} distance (${h[fieldName]} yds)?`)) return;
        h[fieldName] = null;
        delete h.gpsPoints[pointKey];
        saveActiveRound();
        loadHole(activeHole);
        return;
      }

      if (!h.gpsPoints[prevKey]) {
        alert(shotNum === 1
          ? "Tap the 'Tee box' button on the tee first to set your starting point."
          : `Measure Shot ${shotNum - 1} first so the app has your starting spot.`);
        return;
      }

      startHighAccuracyGpsLock('shot', shotNum);
    }

    function updateHoleField(field, val) {
      const h = activeRound.holes[activeHole - 1];
      h[field] = val;
      markHolePlayed(h);
      saveActiveRound();
    }

    function setPar(p) {
      const h = activeRound.holes[activeHole - 1];
      if (h.score === h.par) h.score = p;
      h.par = p;
      h.played = true;
      if (p === 3) h.fairway = 'na';
      else if (h.fairway === 'na') h.fairway = '';
      saveActiveRound();
      renderHole();
    }

    function setFairway(f) {
      const h = activeRound.holes[activeHole - 1];
      h.fairway = f;
      h.played = true;
      saveActiveRound();
      renderHole();
    }

    function setGir(g) {
      const h = activeRound.holes[activeHole - 1];
      h.gir = g;
      h.played = true;
      saveActiveRound();
      renderHole();
    }

    function changePutts(delta) {
      const h = activeRound.holes[activeHole - 1];
      if ((h.putts === null || h.putts === undefined) && delta < 0) return;
      h.putts = Math.max(0, (h.putts || 0) + delta);
      h.played = true;
      saveActiveRound();
      renderHole();
    }

    function changeScore(delta) {
      const h = activeRound.holes[activeHole - 1];
      h.score = Math.max(1, (h.score || h.par) + delta);
      h.played = true;
      saveActiveRound();
      renderHole();
    }

    function navigateHole(delta) {
      const target = activeHole + delta;
      if (target < 1 || target > 18) return;
      if (delta > 0) activeRound.holes[activeHole - 1].played = true;
      loadHole(target);
    }

    function jumpToHole(target) {
      if (target === activeHole + 1) activeRound.holes[activeHole - 1].played = true;
      loadHole(target);
    }

    /* ================= LIVE & EDITABLE 18-HOLE SCORECARD MODAL ================= */
    function getCountedFlags(rnd) {
      const holes = (rnd && rnd.holes) || [];
      const strict = (rnd && rnd.trackPlayed === true) || holes.some(h => h && h.played === true);
      return holes.map(h => strict ? Boolean(h && h.played === true) : true);
    }

    function formatShortClub(clubName) {
      if (!clubName) return '';
      return clubName
        .replace(' (43°)', '')
        .replace(' (49°)', '')
        .replace(' (56°)', '')
        .replace(' (55°)', '')
        .replace(' (60°)', '');
    }

    function buildClubOptionsHtml(selectedVal, includeBlank) {
      let opts = includeBlank ? `<option value=""></option>` : '';
      CLUB_LIST.forEach(c => {
        const shortC = formatShortClub(c);
        const sel = (c === selectedVal) ? ' selected' : '';
        opts += `<option value="${c}"${sel}>${shortC}</option>`;
      });
      return opts;
    }

    function openLiveScorecardModal() {
      if (!activeRound) return;
      stopActiveGpsWatch();
      scorecardEditHistoryIdx = null;
      scorecardEditRound = JSON.parse(JSON.stringify(activeRound));

      document.getElementById('liveScReturnBtnTop').textContent = '◀ Return';
      document.getElementById('liveScReturnBtnBot').textContent = '◀ Return to Hole-by-Hole';
      setLiveScTopButtons(true);
      renderEditableScorecardTable();
      document.getElementById('liveScorecardModal').style.display = 'block';
    }

    function loadHistoryRoundToScorecard(idx) {
      const hist = JSON.parse(localStorage.getItem(STORAGE_HISTORY) || "[]");
      const target = hist[idx];
      if (!target) return;

      scorecardEditHistoryIdx = idx;
      scorecardEditRound = JSON.parse(JSON.stringify(target));

      document.getElementById('liveScReturnBtnTop').textContent = '◀ Back to Rounds';
      document.getElementById('liveScReturnBtnBot').textContent = '◀ Return to Saved Rounds';
      setLiveScTopButtons(false);
      renderEditableScorecardTable();
      closeModal('roundsModal');
      document.getElementById('liveScorecardModal').style.display = 'block';
      document.getElementById('liveScorecardModal').scrollTop = 0;
    }

    function setLiveScTopButtons(isActiveRound) {
      document.getElementById('liveScSaveBtnTop').style.display = isActiveRound ? 'none' : '';
      document.getElementById('liveScReturnBtnTop').style.display = isActiveRound ? 'none' : '';
      document.getElementById('liveScCancelBtnTop').style.display = isActiveRound ? '' : 'none';
    }

    function cancelActiveRound() {
      if (!activeRound) return;
      if (!confirm("Cancel this round?\n\nEverything entered for it will be discarded and it will NOT be saved to your history.")) return;
      stopActiveGpsWatch();
      activeRound = null;
      activeHole = 1;
      try { localStorage.removeItem(STORAGE_ACTIVE); } catch (e) {}
      scheduleGitHubSync();
      scorecardEditRound = null;
      scorecardEditHistoryIdx = null;
      closeModal('liveScorecardModal');
      showScreen('welcomeScreen');
    }

    function closeScorecardModal() {
      closeModal('liveScorecardModal');
      if (scorecardEditHistoryIdx !== null) {
        openRoundsModal();
      }
      scorecardEditRound = null;
      scorecardEditHistoryIdx = null;
    }

    function onScorecardCellEdit(holeIdx, field, rawVal) {
      if (!scorecardEditRound || !scorecardEditRound.holes[holeIdx]) return;
      const h = scorecardEditRound.holes[holeIdx];
      h.played = true;

      if (field === 'score') {
        h.score = rawVal === '' ? h.par : Math.max(1, parseInt(rawVal, 10) || h.par);
      } else if (field === 'putts') {
        h.putts = rawVal === '' ? null : Math.max(0, parseInt(rawVal, 10) || 0);
      } else if (field === 'shot1Yards' || field === 'shot2Yards' || field === 'shot3Yards') {
        h[field] = rawVal === '' ? null : (parseInt(rawVal, 10) || null);
      } else {
        h[field] = rawVal;
      }

      renderEditableScorecardTable();
    }

    function saveScorecardEdits() {
      if (!scorecardEditRound) return;

      if (scorecardEditHistoryIdx !== null) {
        const hist = JSON.parse(localStorage.getItem(STORAGE_HISTORY) || "[]");
        const editCounted = getCountedFlags(scorecardEditRound);
        const totScore = scorecardEditRound.holes.reduce(
          (sum, h, i) => editCounted[i] ? sum + Number(h.score || h.par) : sum, 0);
        scorecardEditRound.totalScore = totScore;
        scorecardEditRound.holesPlayed = editCounted.filter(Boolean).length;
        scorecardEditRound.updatedAt = new Date().toISOString();
        hist[scorecardEditHistoryIdx] = scorecardEditRound;
        if (!trySave(STORAGE_HISTORY, JSON.stringify(hist), 'the round history')) {
          reportStorageFailures();
          return;
        }
        scheduleGitHubSync();

        closeModal('liveScorecardModal');
        openRoundsModal();
        alert(`Changes saved! Total score updated to ${totScore}.`);
      } else {
        activeRound = JSON.parse(JSON.stringify(scorecardEditRound));
        saveActiveRound();
        scheduleGitHubSync();
        loadHole(activeHole);
        closeModal('liveScorecardModal');
        alert("Changes saved to your active round!");
      }

      scorecardEditRound = null;
      scorecardEditHistoryIdx = null;
    }

    function renderEditableScorecardTable() {
      const rnd = scorecardEditRound;
      if (!rnd) return;
      const isHist = (scorecardEditHistoryIdx !== null);

      document.getElementById('liveScTitle').textContent = isHist
        ? `${rnd.courseName} — Edit Saved Round`
        : `${rnd.courseName} — Live Scorecard`;
      document.getElementById('liveScSubtitle').textContent =
        `${rnd.teeName} (${rnd.rating}/${rnd.slope}) · ${rnd.date} · Edit any cell & tap Save Changes`;

      const holes = rnd.holes;
      const teeShort = (rnd.teeName || '').replace(' Tees', '').toUpperCase();

      let outYds = 0, inYds = 0, outPar = 0, inPar = 0;
      for (let i = 0; i < 9; i++) {
        outYds += Number(holes[i].yards || 0);
        outPar += Number(holes[i].par || 4);
      }
      for (let i = 9; i < 18; i++) {
        inYds += Number(holes[i].yards || 0);
        inPar += Number(holes[i].par || 4);
      }
      const totYds = outYds + inYds;
      const totPar = outPar + inPar;

      const playedFlags = getCountedFlags(rnd);
      let runningScore = 0;
      let runningPar = 0;
      const runningScores = [];
      const runningDiffs = [];

      let outScore = 0, inScore = 0, outPlayedCount = 0, inPlayedCount = 0;
      let outPutts = 0, inPutts = 0;
      let outGir = 0, inGir = 0;
      let outFw = 0, inFw = 0;

      for (let i = 0; i < 18; i++) {
        const h = holes[i];
        if (playedFlags[i]) {
          const sc = Number(h.score || h.par);
          const pr = Number(h.par || 4);
          runningScore += sc;
          runningPar += pr;
          runningScores[i] = runningScore;
          const d = runningScore - runningPar;
          runningDiffs[i] = d === 0 ? 'E' : (d > 0 ? `+${d}` : `${d}`);

          if (i < 9) {
            outScore += sc;
            outPutts += Number(h.putts || 0);
            if (h.gir === 'yes') outGir++;
            if (h.fairway === 'yes') outFw++;
            outPlayedCount++;
          } else {
            inScore += sc;
            inPutts += Number(h.putts || 0);
            if (h.gir === 'yes') inGir++;
            if (h.fairway === 'yes') inFw++;
            inPlayedCount++;
          }
        } else {
          runningScores[i] = '';
          runningDiffs[i] = '';
        }
      }

      const totScoreDisplay = (outPlayedCount + inPlayedCount) > 0 ? (outScore + inScore) : '';
      const totPuttsDisplay = (outPlayedCount + inPlayedCount) > 0 ? (outPutts + inPutts) : '';
      const totGirDisplay = (outPlayedCount + inPlayedCount) > 0 ? (outGir + inGir) : '';
      const totFwDisplay = (outPlayedCount + inPlayedCount) > 0 ? (outFw + inFw) : '';

      function buildRowCells(renderHoleFn, outVal, inVal, totVal, hideSummaryCells) {
        let html = '';
        for (let i = 0; i < 9; i++) html += renderHoleFn(holes[i], i, playedFlags[i]);
        html += `<td class="live-sc-sum-col ${hideSummaryCells ? 'live-sc-blank-sum' : ''}">${hideSummaryCells ? '' : outVal}</td>`;
        for (let i = 9; i < 18; i++) html += renderHoleFn(holes[i], i, playedFlags[i]);
        html += `<td class="live-sc-sum-col ${hideSummaryCells ? 'live-sc-blank-sum' : ''}">${hideSummaryCells ? '' : inVal}</td>`;
        html += `<td class="live-sc-sum-col ${hideSummaryCells ? 'live-sc-blank-sum' : ''}">${hideSummaryCells ? '' : totVal}</td>`;
        return html;
      }

      const holeRow = `<tr class="live-sc-olive"><th class="sticky-col">HOLE</th>${
        buildRowCells((h) => `<th>${h.hole}</th>`, 'OUT', 'IN', 'TOT', false)
      }</tr>`;

      const teeYdsRow = `<tr class="live-sc-olive"><td class="sticky-col">${teeShort}</td>${
        buildRowCells((h) => `<td>${h.yards}</td>`, outYds, inYds, totYds, false)
      }</tr>`;

      const hcpRow = `<tr class="live-sc-olive"><td class="sticky-col">HCP</td>${
        buildRowCells((h) => `<td>${h.hcp}</td>`, '', '', '', false)
      }</tr>`;

      const parRow = `<tr class="live-sc-olive"><td class="sticky-col">PAR</td>${
        buildRowCells((h) => `<td>${h.par}</td>`, outPar, inPar, totPar, false)
      }</tr>`;

      const scoreRow = `<tr class="live-sc-white"><td class="sticky-col">Score</td>${
        buildRowCells((h, i, played) => {
          const val = played ? h.score : '';
          const diff = played ? (Number(h.score) - Number(h.par)) : 0;
          const cls = diff < 0 ? 'score-birdie' : (diff > 0 ? 'score-bogey' : '');
          return `<td><input type="number" min="1" max="20" class="sc-edit-num ${cls}" value="${val}" onchange="onScorecardCellEdit(${i}, 'score', this.value)"></td>`;
        }, outPlayedCount > 0 ? outScore : '', inPlayedCount > 0 ? inScore : '', totScoreDisplay, false)
      }</tr>`;

      const puttsRow = `<tr class="live-sc-alt"><td class="sticky-col">Putts</td>${
        buildRowCells((h, i, played) => {
          const val = (played && h.putts !== null && h.putts !== undefined) ? h.putts : '';
          return `<td><input type="number" min="0" max="10" class="sc-edit-num" value="${val}" onchange="onScorecardCellEdit(${i}, 'putts', this.value)"></td>`;
        }, outPlayedCount > 0 ? outPutts : '', inPlayedCount > 0 ? inPutts : '', totPuttsDisplay, false)
      }</tr>`;

      const girRow = `<tr class="live-sc-white"><td class="sticky-col">Green in reg</td>${
        buildRowCells((h, i, played) => {
          const val = played ? h.gir : '';
          return `<td><select class="sc-edit-sel" onchange="onScorecardCellEdit(${i}, 'gir', this.value)">
            <option value=""${val === '' ? ' selected' : ''}></option>
            <option value="yes"${val === 'yes' ? ' selected' : ''}>Yes</option>
            <option value="no"${val === 'no' ? ' selected' : ''}>No</option>
          </select></td>`;
        }, outPlayedCount > 0 ? outGir : '', inPlayedCount > 0 ? inGir : '', totGirDisplay, false)
      }</tr>`;

      const fwRow = `<tr class="live-sc-alt"><td class="sticky-col">Fairway hit</td>${
        buildRowCells((h, i, played) => {
          const val = played ? h.fairway : '';
          return `<td><select class="sc-edit-sel" onchange="onScorecardCellEdit(${i}, 'fairway', this.value)">
            <option value=""${val === '' ? ' selected' : ''}></option>
            <option value="yes"${val === 'yes' ? ' selected' : ''}>Yes</option>
            <option value="no"${val === 'no' ? ' selected' : ''}>No</option>
            <option value="na"${val === 'na' ? ' selected' : ''}>N/A</option>
          </select></td>`;
        }, outPlayedCount > 0 ? outFw : '', inPlayedCount > 0 ? inFw : '', totFwDisplay, false)
      }</tr>`;

      const runParRow = `<tr class="live-sc-running"><td class="sticky-col" style="text-align: left;">Over/Under</td>${
        buildRowCells((h, i) => `<td>${runningDiffs[i]}</td>`,
          outPlayedCount > 0 ? outScore : '', inPlayedCount > 0 ? inScore : '', totScoreDisplay, false)
      }</tr>`;

      const shot1ClubRow = `<tr class="live-sc-shot-hdr"><td class="sticky-col">Tee Shot (Club)</td>${
        buildRowCells((h, i, played) => `<td><select class="sc-edit-sel" onchange="onScorecardCellEdit(${i}, 'teeClub', this.value)">${buildClubOptionsHtml(played ? h.teeClub : '', true)}</select></td>`, '', '', '', true)
      }</tr>`;
      const shot1YdsRow = `<tr class="live-sc-shot-yds"><td class="sticky-col">Yardage</td>${
        buildRowCells((h, i, played) => `<td><input type="number" class="sc-edit-yds" value="${played && h.shot1Yards ? h.shot1Yards : ''}" onchange="onScorecardCellEdit(${i}, 'shot1Yards', this.value)"></td>`, '', '', '', true)
      }</tr>`;

      const shot2ClubRow = `<tr class="live-sc-shot-hdr"><td class="sticky-col">2nd Shot (Club)</td>${
        buildRowCells((h, i, played) => `<td><select class="sc-edit-sel" onchange="onScorecardCellEdit(${i}, 'shot2Club', this.value)">${buildClubOptionsHtml(played ? h.shot2Club : '', true)}</select></td>`, '', '', '', true)
      }</tr>`;
      const shot2YdsRow = `<tr class="live-sc-shot-yds"><td class="sticky-col">Yardage</td>${
        buildRowCells((h, i, played) => `<td><input type="number" class="sc-edit-yds" value="${played && h.shot2Yards ? h.shot2Yards : ''}" onchange="onScorecardCellEdit(${i}, 'shot2Yards', this.value)"></td>`, '', '', '', true)
      }</tr>`;

      const shot3ClubRow = `<tr class="live-sc-shot-hdr"><td class="sticky-col">3rd Shot (Club)</td>${
        buildRowCells((h, i, played) => `<td><select class="sc-edit-sel" onchange="onScorecardCellEdit(${i}, 'shot3Club', this.value)">${buildClubOptionsHtml(played ? h.shot3Club : '', true)}</select></td>`, '', '', '', true)
      }</tr>`;
      const shot3YdsRow = `<tr class="live-sc-shot-yds"><td class="sticky-col">Yardage</td>${
        buildRowCells((h, i, played) => `<td><input type="number" class="sc-edit-yds" value="${played && h.shot3Yards ? h.shot3Yards : ''}" onchange="onScorecardCellEdit(${i}, 'shot3Yards', this.value)"></td>`, '', '', '', true)
      }</tr>`;

      document.getElementById('liveScorecardTable').innerHTML = `
        <thead>${holeRow}</thead>
        <tbody>
          ${teeYdsRow}
          ${hcpRow}
          ${parRow}
          ${scoreRow}
          ${puttsRow}
          ${girRow}
          ${fwRow}
          ${runParRow}
          ${shot1ClubRow}
          ${shot1YdsRow}
          ${shot2ClubRow}
          ${shot2YdsRow}
          ${shot3ClubRow}
          ${shot3YdsRow}
        </tbody>
      `;
    }

    /* ================= SUMMARY, MATRIX, ROUNDS & SYNC ================= */
    function closeModal(id) {
      if (id === 'syncModal') stopSyncGpsLock();
      document.getElementById(id).style.display = 'none';
    }

    function openSummary() {
      stopActiveGpsWatch();
      let rnd = activeRound;
      if (!rnd) {
        const hist = JSON.parse(localStorage.getItem(STORAGE_HISTORY) || "[]");
        if (hist.length > 0) rnd = hist[0];
      }
      if (!rnd) {
        alert("No active or saved round found yet. Select a course to start a round!");
        return;
      }

      if (rnd === activeRound && document.getElementById('scoringScreen').classList.contains('active')) {
        const cur = activeRound.holes[activeHole - 1];
        if (cur && cur.played !== true) {
          cur.played = true;
          saveActiveRound();
          renderHole();
        }
      }

      const counted = getCountedFlags(rnd);
      let fScore = 0, fPar = 0, bScore = 0, bPar = 0, fCount = 0, bCount = 0;
      let fwHits = 0, fwOpp = 0, girHits = 0, girOpp = 0;

      rnd.holes.forEach((h, idx) => {
        if (!counted[idx]) return;
        const sc = Number(h.score || h.par);
        const pr = Number(h.par || 4);
        if (idx < 9) { fScore += sc; fPar += pr; fCount++; }
        else { bScore += sc; bPar += pr; bCount++; }
        if (h.fairway === 'yes') fwHits++;
        if (h.fairway === 'yes' || h.fairway === 'no') fwOpp++;
        if (h.gir === 'yes') girHits++;
        if (h.gir === 'yes' || h.gir === 'no') girOpp++;
      });

      const nCounted = fCount + bCount;
      const totScore = fScore + bScore;
      const totPar = fPar + bPar;
      const fmt = d => d === 0 ? 'Even' : (d > 0 ? `+${d}` : `${d}`);
      const sideLabel = (cnt, d, full) => cnt === 0 ? 'No holes' : (fmt(d) + (cnt < full ? ` · ${cnt} holes` : ''));
      const diff = nCounted === 18
        ? ((113 / (rnd.slope || 113)) * (totScore - (rnd.rating || 72))).toFixed(1)
        : '--';

      document.getElementById('summaryCourseSub').textContent = `${rnd.courseName} (${rnd.teeName}) · ${rnd.date}`;
      const note = document.getElementById('summaryHolesNote');
      if (nCounted < 18) {
        note.style.display = 'block';
        note.textContent = nCounted === 0
          ? 'No holes are counted yet. A hole counts once you score it, press Next, or tap "Count this hole".'
          : `Counting ${nCounted} of 18 holes. Holes you did not play are left out of these numbers.`;
      } else {
        note.style.display = 'none';
      }
      document.getElementById('frontScore').textContent = fCount ? fScore : '--';
      document.getElementById('frontParDiff').textContent = sideLabel(fCount, fScore - fPar, 9);
      document.getElementById('backScore').textContent = bCount ? bScore : '--';
      document.getElementById('backParDiff').textContent = sideLabel(bCount, bScore - bPar, 9);
      document.getElementById('totalScore').textContent = nCounted ? totScore : '--';
      document.getElementById('totalParDiff').textContent = sideLabel(nCounted, totScore - totPar, 18);
      document.getElementById('sumFairways').textContent = fwOpp ? `${Math.round((fwHits / fwOpp) * 100)}%` : 'N/A';
      document.getElementById('sumGir').textContent = girOpp ? `${Math.round((girHits / girOpp) * 100)}%` : 'N/A';
      document.getElementById('sumDiff').textContent = diff;

      document.getElementById('summaryModal').style.display = 'block';
    }

    function saveCompletedRound() {
      if (!activeRound) return;
      const counted = getCountedFlags(activeRound);
      const nCounted = counted.filter(Boolean).length;
      if (nCounted === 0) {
        alert("No holes are counted yet, so there is nothing to save. Score a hole or tap \"Count this hole\" first.");
        return;
      }
      if (nCounted < 18 && !confirm(`Only ${nCounted} of 18 holes are counted. Save this round anyway?`)) return;

      const hist = JSON.parse(localStorage.getItem(STORAGE_HISTORY) || "[]");
      const totScore = activeRound.holes.reduce(
        (sum, h, i) => counted[i] ? sum + Number(h.score || h.par) : sum, 0);
      const record = Object.assign({}, activeRound, {
        totalScore: totScore,
        holesPlayed: nCounted,
        savedAt: new Date().toISOString()
      });

      const existingIdx = hist.findIndex(r => r.id === record.id);
      if (existingIdx >= 0) hist[existingIdx] = record;
      else hist.unshift(record);

      if (!trySave(STORAGE_HISTORY, JSON.stringify(hist), 'the round history')) {
        reportStorageFailures();
        return;
      }
      localStorage.removeItem(STORAGE_ACTIVE);
      activeRound = null;
      scheduleGitHubSync();
      closeModal('summaryModal');
      alert("Round saved to History! Your Club Yardages matrix has been updated.");
      showScreen('welcomeScreen');
    }

    function openClubMatrix() {
      const hist = JSON.parse(localStorage.getItem(STORAGE_HISTORY) || "[]");
      const roundsToAnalyze = [];
      if (activeRound) roundsToAnalyze.push({ label: "Current", holes: activeRound.holes });
      hist.slice(0, activeRound ? 4 : 5).forEach((r, idx) => {
        roundsToAnalyze.push({ label: r.date ? r.date.slice(5) : `R-${idx + 1}`, holes: r.holes });
      });

      while (roundsToAnalyze.length < 5) {
        roundsToAnalyze.push({ label: "--", holes: null });
      }

      const tbl = document.getElementById('clubMatrixTable');
      let headHtml = `<tr><th>Club</th>`;
      roundsToAnalyze.forEach((r, i) => {
        headHtml += `<th class="${i === 0 ? 'col-curr' : ''}">${r.label}</th>`;
      });
      headHtml += `</tr>`;

      let bodyHtml = '';
      CLUB_LIST.forEach(club => {
        bodyHtml += `<tr><td>${club}</td>`;
        roundsToAnalyze.forEach((r, i) => {
          let avgStr = '--';
          if (r.holes) {
            const dists = [];
            r.holes.forEach(h => {
              if (h.teeClub === club && h.shot1Yards > 0) dists.push(Number(h.shot1Yards));
              if (h.shot2Club === club && h.shot2Yards > 0) dists.push(Number(h.shot2Yards));
              if (h.shot3Club === club && h.shot3Yards > 0) dists.push(Number(h.shot3Yards));
            });
            if (dists.length > 0) {
              const avg = Math.round(dists.reduce((a, b) => a + b, 0) / dists.length);
              avgStr = `${avg}`;
            }
          }
          bodyHtml += `<td class="${i === 0 ? 'col-curr' : ''}">${avgStr}</td>`;
        });
        bodyHtml += `</tr>`;
      });

      tbl.innerHTML = `<thead>${headHtml}</thead><tbody>${bodyHtml}</tbody>`;
      document.getElementById('clubModal').style.display = 'block';
    }

    function openRoundsModal() {
      const hist = JSON.parse(localStorage.getItem(STORAGE_HISTORY) || "[]");
      const list = document.getElementById('roundsHistoryList');
      list.innerHTML = '';

      if (hist.length === 0) {
        list.innerHTML = `<div style="text-align:center; color:#9ca3af; padding:20px;">No saved rounds yet.</div>`;
      } else {
        hist.forEach((r, idx) => {
          const nHoles = (r.holesPlayed !== undefined && r.holesPlayed !== null)
            ? r.holesPlayed
            : getCountedFlags(r).filter(Boolean).length;
          const item = document.createElement('div');
          item.className = 'round-item';
          item.innerHTML = `
            <div>
              <div style="font-weight:800; font-size:14px;">${r.courseName} (${r.teeName})</div>
              <div style="font-size:12px; color:#86efac;">${r.date} · Score: <b>${r.totalScore}</b>${nHoles < 18 ? ` · ${nHoles} holes` : ''}</div>
            </div>
            <div class="round-item-actions">
              <button type="button" class="load-hist-btn" onclick="loadHistoryRoundToScorecard(${idx})">Load</button>
              <button type="button" class="del-btn" onclick="deleteHistoryRound(${idx})">Delete</button>
            </div>
          `;
          list.appendChild(item);
        });
      }
      document.getElementById('roundsModal').style.display = 'block';
    }

    function deleteHistoryRound(idx) {
      if (!confirm("Delete this round from history?")) return;
      const hist = JSON.parse(localStorage.getItem(STORAGE_HISTORY) || "[]");
      const gone = hist[idx];
      if (!gone) return;
      hist.splice(idx, 1);
      if (!trySave(STORAGE_HISTORY, JSON.stringify(hist), 'the round history')) {
        reportStorageFailures();
        return;
      }
      if (gone.id) {
        const deleted = loadDeletedRounds();
        deleted[gone.id] = new Date().toISOString();
        saveDeletedRounds(deleted, true);
      }
      scheduleGitHubSync();
      openRoundsModal();
    }

    function exportToCSV() {
      const rnd = activeRound || (JSON.parse(localStorage.getItem(STORAGE_HISTORY) || "[]")[0]);
      if (!rnd) return;
      const counted = getCountedFlags(rnd);
      const headers = ["Course", "Tee", "Date", "Hole", "Par", "HCP", "Yards", "Hole Distance (GPS)", "Score", "Putts", "Fairway", "GIR", "Tee Club", "Drive Yds", "Shot 2 Club", "Shot 2 Yds", "Shot 3 Club", "Shot 3 Yds"];
      const rows = [headers.join(",")];

      rnd.holes.forEach((h, idx) => {
        if (!counted[idx]) return;
        rows.push([
          `"${rnd.courseName}"`, `"${rnd.teeName}"`, rnd.date,
          h.hole, h.par, h.hcp, h.yards, h.calcHoleDistance || '', h.score, h.putts, h.fairway, h.gir,
          `"${h.teeClub || ''}"`, h.shot1Yards || '',
          `"${h.shot2Club || ''}"`, h.shot2Yards || '',
          `"${h.shot3Club || ''}"`, h.shot3Yards || ''
        ].join(","));
      });

      const blob = new Blob([rows.join("\n")], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `golf_round_${rnd.date}.csv`;
      document.body.appendChild(a);
      a.click();
      a.remove();
      setTimeout(() => URL.revokeObjectURL(url), 5000);
    }

    /* ================= COURSE & GUIDE MANAGER + TWO-WAY DEVICE SYNC ================= */
    function openSyncModal() {
      document.getElementById('importCodeInput').value = '';
      document.getElementById('importStatusMsg').style.display = 'none';
      document.getElementById('exportStatusMsg').style.display = 'none';
      document.getElementById('ghSyncStatusMsg').style.display = 'none';

      const repoInput = document.getElementById('ghRepoInput');
      const tokenInput = document.getElementById('ghTokenInput');
      const discBtn = document.getElementById('ghDisconnectBtn');
      const tok = getGhToken();
      if (repoInput) repoInput.value = getGhRepo();
      if (tokenInput) tokenInput.value = tok;
      if (discBtn) discBtn.style.display = tok ? 'block' : 'none';

      updateSyncInventoryText();
      renderSyncGpsGrid();
      document.getElementById('syncModal').style.display = 'block';
    }

    function updateSyncInventoryText() {
      loadHoleGpsGridData();
      const customCount = Object.keys(customCourses).length;
      const guideCount = Object.keys(getAllGuides()).length;
      const videoCount = savedVideos.length;
      const gpsCount = Object.values(courseGpsGrids).reduce((total, grid) => {
        return total + (grid && typeof grid === 'object' ? Object.keys(grid).length : 0);
      }, 0);
      const hist = JSON.parse(localStorage.getItem(STORAGE_HISTORY) || "[]");
      document.getElementById('syncInventoryInfo').textContent =
        `Stored on device: ${customCount} custom course(s) · ${guideCount} guide(s) · ${videoCount} video(s) · ${gpsCount} GPS hole(s) · ${hist.length} saved round(s)`;
    }

    function showStatus(elId, msg, isError) {
      const el = document.getElementById(elId);
      el.textContent = msg;
      el.style.color = isError === 'warn' ? '#fbbf24' : (isError ? '#f87171' : '#34d399');
      el.style.display = 'block';
    }

    function buildFullSyncPayload() {
      loadHoleGpsGridData();
      const hist = JSON.parse(localStorage.getItem(STORAGE_HISTORY) || "[]");

      const photoBox = document.getElementById('exportIncludePhotos');
      const includePhotos = !photoBox || photoBox.checked;
      let courses = customCourses;
      let photos = customPhotoOverrides;
      let videosOut = savedVideos;
      if (!includePhotos) {
        courses = {};
        Object.entries(customCourses).forEach(([k, c]) => {
          const isData = typeof c.photo === 'string' && c.photo.startsWith('data:');
          courses[k] = Object.assign({}, c, { photo: isData ? '' : c.photo });
        });
        photos = {};
        Object.entries(customPhotoOverrides).forEach(([k, v]) => {
          if (typeof v === 'string' && !v.startsWith('data:')) photos[k] = v;
        });
        videosOut = savedVideos.map(v => {
          const isData = typeof v.thumb === 'string' && v.thumb.startsWith('data:');
          return Object.assign({}, v, { thumb: isData ? (v.ytId ? `https://i.ytimg.com/vi/${v.ytId}/hqdefault.jpg` : '') : v.thumb });
        });
      }

      return {
        app: "golf-scorecard",
        version: "4.6",
        exportedAt: new Date().toISOString(),
        includesPhotos: includePhotos,
        customCourses: courses,
        customPhotoOverrides: photos,
        courseGpsGrids: courseGpsGrids,
        customGuides: customGuides,
        savedVideos: videosOut,
        roundHistory: hist,
        deletedRounds: loadDeletedRounds(),
        activeRound: activeRound
      };
    }

    function exportFullSyncFile() {
      try {
        const payload = buildFullSyncPayload();
        const jsonStr = JSON.stringify(payload, null, 2);
        const blob = new Blob([jsonStr], { type: "application/json;charset=utf-8;" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        const today = new Date().toISOString().slice(0, 10);
        a.href = url;
        a.download = `golf_scorecard_sync_${today}.json`;
        document.body.appendChild(a);
        a.click();
        a.remove();
        setTimeout(() => URL.revokeObjectURL(url), 5000);
        showStatus('exportStatusMsg', '✓ Sync file exported!', false);
      } catch (e) {
        showStatus('exportStatusMsg', 'Export failed: ' + e.message, true);
      }
    }

    function copyFullSyncCode() {
      try {
        const payload = buildFullSyncPayload();
        const code = "GOLF1:" + JSON.stringify(payload);
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(code).then(() => {
            showStatus('exportStatusMsg', '✓ Full Sync Code copied to clipboard!', false);
          }).catch(() => {
            fallbackCopyText(code);
          });
        } else {
          fallbackCopyText(code);
        }
      } catch (e) {
        showStatus('exportStatusMsg', 'Copy failed: ' + e.message, true);
      }
    }

    function fallbackCopyText(text) {
      const box = document.getElementById('importCodeInput');
      box.value = text;
      box.select();
      document.execCommand('copy');
      showStatus('exportStatusMsg', '✓ Sync Code placed in box and copied to clipboard!', false);
    }

    function triggerFileImport() {
      document.getElementById('jsonFileInput').click();
    }

    function handleFileImport(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(e) {
        processImportData(e.target.result);
        event.target.value = '';
      };
      reader.readAsText(file);
    }

    function importFromTextBox() {
      const raw = document.getElementById('importCodeInput').value.trim();
      if (!raw) {
        showStatus('importStatusMsg', 'Please paste a Course Code, Guide Code, or Sync Code first.', true);
        return;
      }
      processImportData(raw);
    }

    /* ---- v4.2 import validation helpers ---- */
    let importProblems = [];
    let importNotes = [];

    function toNum(v) {
      return (v === null || v === undefined || v === '') ? NaN : Number(v);
    }

    function sanitizeKey(k) {
      return String(k).replace(/[^A-Za-z0-9_-]/g, '_');
    }

    function safeUrl(u, allowData) {
      if (typeof u !== 'string') return '';
      const t = u.trim();
      return (allowData ? /^(data:image\/|https?:\/\/)/i : /^https?:\/\//i).test(t) ? t : '';
    }

    function isValidGpsCoord(str) {
      if (typeof str !== 'string') return false;
      const m = str.match(/^\s*(-?\d+(?:\.\d+)?)\s*,\s*(-?\d+(?:\.\d+)?)\s*$/);
      if (!m) return false;
      const lat = Number(m[1]), lng = Number(m[2]);
      return lat >= -90 && lat <= 90 && lng >= -180 && lng <= 180;
    }

    function roundStamp(r) {
      return (r && (r.updatedAt || r.savedAt)) || '';
    }

    function roundLooksValid(r) {
      if (!r || typeof r !== 'object' || !r.id || !Array.isArray(r.holes) || r.holes.length !== 18) return false;
      return r.holes.every(h => h && typeof h === 'object' &&
        toNum(h.par) >= 3 && toNum(h.par) <= 6 &&
        toNum(h.score) >= 1 && toNum(h.score) < 100);
    }

    function normalizeSingleCourse(obj) {
      const label = (obj && typeof obj.name === 'string' && obj.name.trim()) ? `"${obj.name.trim()}"` : 'a course';
      if (!obj || typeof obj.name !== 'string' || !obj.name.trim()) {
        importProblems.push('a course with no name');
        return null;
      }
      if (!obj.tees || typeof obj.tees !== 'object' || Array.isArray(obj.tees) || Object.keys(obj.tees).length === 0) {
        importProblems.push(`${label}: no tees`);
        return null;
      }
      if (!Array.isArray(obj.pars) || obj.pars.length !== 18 || obj.pars.some(p => !(toNum(p) >= 3 && toNum(p) <= 6))) {
        importProblems.push(`${label}: needs 18 pars between 3 and 6`);
        return null;
      }
      const pars = obj.pars.map(Number);
      const parTotal = pars.reduce((a, b) => a + b, 0);

      const tees = {};
      Object.entries(obj.tees).forEach(([tKey, t]) => {
        const teeLabel = (t && t.name) || tKey;
        if (!t || !Array.isArray(t.yards) || t.yards.length !== 18 || t.yards.some(y => !(toNum(y) > 0 && toNum(y) < 1000))) {
          importProblems.push(`${label}: tee "${teeLabel}" skipped (needs 18 yardages)`);
          return;
        }
        let rating = toNum(t.rating);
        let slope = toNum(t.slope);
        let defaulted = false;
        if (!(rating > 55 && rating < 85)) { rating = parTotal; defaulted = true; }
        if (!(slope >= 55 && slope <= 155)) { slope = 113; defaulted = true; }
        if (defaulted) importNotes.push(`${label}: tee "${teeLabel}" had no valid rating/slope, using ${rating}/${slope}`);
        tees[sanitizeKey(tKey)] = Object.assign({}, t, {
          name: String(t.name || tKey),
          rating: rating,
          slope: slope,
          yards: t.yards.map(Number)
        });
      });
      if (Object.keys(tees).length === 0) {
        importProblems.push(`${label}: no usable tees`);
        return null;
      }

      const rawKey = obj.key || obj.id || ('course_' + obj.name.toLowerCase().replace(/[^a-z0-9]+/g, '_'));
      const data = {
        name: obj.name.trim(),
        location: String(obj.location || ""),
        address: String(obj.address || obj.location || ""),
        mapUrl: safeUrl(obj.mapUrl, false),
        photo: safeUrl(obj.photo, true),
        tees: tees,
        pars: pars
      };
      if (Array.isArray(obj.hcp) && obj.hcp.length === 18 && obj.hcp.every(v => toNum(v) >= 1 && toNum(v) <= 18)) {
        data.hcp = obj.hcp.map(Number);
      } else {
        importNotes.push(`${label}: no valid handicap order, so HCP will show hole numbers`);
      }
      return { key: sanitizeKey(rawKey), data: data };
    }

    function normalizeSingleGuide(obj) {
      if (!obj || typeof obj.title !== 'string' || !obj.title.trim()) {
        importProblems.push('a guide with no title');
        return null;
      }
      const title = obj.title.trim();
      if (obj.rows !== undefined && obj.rows !== null &&
          (!Array.isArray(obj.rows) || obj.rows.some(r => !r || !Array.isArray(r.cells)))) {
        importProblems.push(`guide "${title}": every row needs a "cells" list`);
        return null;
      }
      if (obj.sections !== undefined && obj.sections !== null &&
          (!Array.isArray(obj.sections) || obj.sections.some(sec => !sec || typeof sec !== 'object'))) {
        importProblems.push(`guide "${title}": sections must be objects with a heading and body`);
        return null;
      }
      const rawKey = obj.key || obj.id || ('guide_' + title.toLowerCase().replace(/[^a-z0-9]+/g, '_'));
      return {
        key: sanitizeKey(rawKey),
        data: {
          title: title,
          subtitle: obj.subtitle || "",
          columns: Array.isArray(obj.columns) ? obj.columns : null,
          rows: Array.isArray(obj.rows) ? obj.rows : null,
          sections: Array.isArray(obj.sections) ? obj.sections : null,
          callout: obj.callout || ""
        }
      };
    }

    function mergeGpsHoles(courseKey, holesObj) {
      if (!holesObj || typeof holesObj !== 'object') return 0;
      const sk = sanitizeKey(courseKey);
      if (!courseGpsGrids[sk]) courseGpsGrids[sk] = {};
      let changed = 0, bad = 0;
      Object.entries(holesObj).forEach(([hNum, coord]) => {
        if (!coord) return;
        const n = Number(hNum);
        if (!Number.isInteger(n) || n < 1 || n > 18 || !isValidGpsCoord(coord)) { bad++; return; }
        const val = coord.trim();
        if (courseGpsGrids[sk][n] !== val) {
          courseGpsGrids[sk][n] = val;
          changed++;
        }
      });
      if (bad) importProblems.push(`${bad} invalid GPS coordinate(s) for ${sk}`);
      return changed;
    }

    function summarizeList(list, max) {
      const shown = list.slice(0, max).join('; ');
      return list.length > max ? `${shown}; +${list.length - max} more` : shown;
    }

    // Silent merge used both by manual import and by background GitHub pull
    function mergeSyncJsonSilently(rawText, skipGhPush) {
      importProblems = [];
      importNotes = [];
      storageFailures = [];

      let cleaned = String(rawText).replace(/^\uFEFF/, '').trim();
      let forceGuide = false;
      if (cleaned.startsWith("GOLF1:")) cleaned = cleaned.slice(6).trim();
      if (cleaned.startsWith("COURSE1:")) cleaned = cleaned.slice(8).trim();
      if (cleaned.startsWith("GUIDE1:")) {
        cleaned = cleaned.slice(7).trim();
        forceGuide = true;
      }

      const parsed = JSON.parse(cleaned);
      if (!parsed || typeof parsed !== 'object') {
        throw new Error("Unrecognized course, guide, or sync format.");
      }

      let coursesAdded = 0, guidesAdded = 0, videosAdded = 0, gpsChanged = 0;
      let roundsAdded = 0, roundsUpdated = 0, roundsRemoved = 0;
      let activeRestored = false;
      let lastImportedGuideKey = null;

      const putCourse = norm => {
        const prev = customCourses[norm.key];
        if (!norm.data.photo && prev && prev.photo) norm.data.photo = prev.photo;
        if (JSON.stringify(prev) !== JSON.stringify(norm.data)) coursesAdded++;
        customCourses[norm.key] = norm.data;
      };
      const putGuide = normG => {
        if (JSON.stringify(customGuides[normG.key]) !== JSON.stringify(normG.data)) guidesAdded++;
        customGuides[normG.key] = normG.data;
        lastImportedGuideKey = normG.key;
      };

      if (forceGuide || (parsed.title && (parsed.rows || parsed.sections))) {
        const normG = normalizeSingleGuide(parsed);
        if (!normG) throw new Error(importProblems.join('; ') || "Invalid practice guide format.");
        putGuide(normG);
        saveCustomGuides(true);
      }
      else if (parsed.customCourses || parsed.roundHistory || parsed.activeRound || parsed.customPhotoOverrides ||
               parsed.customGuides || parsed.savedVideos || parsed.holeGpsGridData || parsed.courseGpsGrids || parsed.deletedRounds) {

        if (parsed.customCourses && typeof parsed.customCourses === 'object') {
          Object.entries(parsed.customCourses).forEach(([k, cObj]) => {
            const norm = normalizeSingleCourse(Object.assign({ key: k }, cObj));
            if (norm) putCourse(norm);
          });
          saveCustomCourses(true);
        }

        if (parsed.customGuides && typeof parsed.customGuides === 'object') {
          Object.entries(parsed.customGuides).forEach(([k, gObj]) => {
            const normG = normalizeSingleGuide(Object.assign({ key: k }, gObj));
            if (normG) putGuide(normG);
          });
          saveCustomGuides(true);
        }

        if (Array.isArray(parsed.savedVideos)) {
          parsed.savedVideos.forEach(v => {
            const cleanUrl = safeUrl(v && v.url, false);
            if (!cleanUrl) return;
            const cat = VIDEO_CATEGORIES.includes(v.category) ? v.category : 'Driver';
            const src = detectVideoSource(cleanUrl);
            const existingIdx = savedVideos.findIndex(x => x.id === v.id || x.url === cleanUrl);
            const normVid = {
              id: sanitizeKey(v.id || ('vid_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6))),
              url: cleanUrl,
              title: String(v.title || `${cat} Video`).trim(),
              category: cat,
              sourceType: src.type,
              ytId: src.ytId,
              thumb: safeUrl(v.thumb, true) || (src.ytId ? `https://i.ytimg.com/vi/${src.ytId}/hqdefault.jpg` : '')
            };
            if (existingIdx < 0) {
              savedVideos.push(normVid);
              videosAdded++;
            } else {
              if (!normVid.thumb && savedVideos[existingIdx].thumb) normVid.thumb = savedVideos[existingIdx].thumb;
              if (JSON.stringify(savedVideos[existingIdx]) !== JSON.stringify(normVid)) videosAdded++;
              savedVideos[existingIdx] = normVid;
            }
          });
          saveVideosList(true);
        }

        if (parsed.customPhotoOverrides && typeof parsed.customPhotoOverrides === 'object') {
          let badPhotos = 0;
          Object.entries(parsed.customPhotoOverrides).forEach(([k, v]) => {
            const url = safeUrl(v, true);
            if (url) customPhotoOverrides[sanitizeKey(k)] = url;
            else if (v) badPhotos++;
          });
          if (badPhotos) importProblems.push(`${badPhotos} course photo(s) with an unsafe or unreadable address`);
          saveCustomPhotoOverrides(true);
        }

        if ((parsed.courseGpsGrids && typeof parsed.courseGpsGrids === 'object') ||
            (parsed.holeGpsGridData && typeof parsed.holeGpsGridData === 'object')) {
          loadHoleGpsGridData();
          if (parsed.courseGpsGrids && typeof parsed.courseGpsGrids === 'object') {
            Object.entries(parsed.courseGpsGrids).forEach(([cKey, holesObj]) => {
              gpsChanged += mergeGpsHoles(cKey, holesObj);
            });
          } else {
            gpsChanged += mergeGpsHoles(getActiveCourseKeyForGps(), parsed.holeGpsGridData);
          }
          saveHoleGpsGridData(true);
          renderSyncGpsGrid();
        }

        if (Array.isArray(parsed.roundHistory) || parsed.deletedRounds) {
          const deleted = loadDeletedRounds();
          if (parsed.deletedRounds && typeof parsed.deletedRounds === 'object') {
            Object.entries(parsed.deletedRounds).forEach(([id, stamp]) => {
              if (typeof stamp === 'string' && (!deleted[id] || stamp > deleted[id])) deleted[id] = stamp;
            });
          }

          let hist = JSON.parse(localStorage.getItem(STORAGE_HISTORY) || "[]");
          hist = hist.filter(r => {
            const t = deleted[r.id];
            if (t && t >= roundStamp(r)) { roundsRemoved++; return false; }
            return true;
          });

          let unreadable = 0;
          if (Array.isArray(parsed.roundHistory)) {
            parsed.roundHistory.forEach(r => {
              if (!roundLooksValid(r)) { unreadable++; return; }
              const t = deleted[r.id];
              if (t && t >= roundStamp(r)) return;
              const idx = hist.findIndex(x => x.id === r.id);
              if (idx < 0) {
                hist.push(r);
                roundsAdded++;
              } else if (roundStamp(r) > roundStamp(hist[idx])) {
                hist[idx] = r;
                roundsUpdated++;
              }
            });
          }
          if (unreadable) importProblems.push(`${unreadable} round(s) with unreadable hole data`);

          hist.sort((a, b) => (b.date || '').localeCompare(a.date || '') || roundStamp(b).localeCompare(roundStamp(a)));
          trySave(STORAGE_HISTORY, JSON.stringify(hist), 'the round history');
          saveDeletedRounds(deleted, true);

          if (parsed.activeRound && roundLooksValid(parsed.activeRound) && !activeRound) {
            const aid = parsed.activeRound.id;
            if (!hist.some(x => x.id === aid) && !deleted[aid]) {
              activeRound = parsed.activeRound;
              activeHole = Number(activeRound.lastHole) >= 1 && Number(activeRound.lastHole) <= 18
                ? Number(activeRound.lastHole) : 1;
              saveActiveRound();
              activeRestored = true;
            }
          }
        }
        else if (parsed.activeRound && roundLooksValid(parsed.activeRound) && !activeRound) {
          activeRound = parsed.activeRound;
          activeHole = Number(activeRound.lastHole) >= 1 && Number(activeRound.lastHole) <= 18
            ? Number(activeRound.lastHole) : 1;
          saveActiveRound();
          activeRestored = true;
        }
      }
      else if (parsed.name && parsed.tees && parsed.pars) {
        const norm = normalizeSingleCourse(parsed);
        if (!norm) throw new Error("Invalid course: " + (importProblems.join('; ') || "unrecognized structure") + ".");
        putCourse(norm);
        saveCustomCourses(true);
      }
      else if (Array.isArray(parsed)) {
        parsed.forEach(item => {
          const norm = normalizeSingleCourse(item);
          if (norm) putCourse(norm);
        });
        saveCustomCourses(true);
      } else {
        throw new Error("Unrecognized course, guide, or sync format.");
      }

      renderWelcomeCourses();
      checkOpenRoundStatus();
      updateSyncInventoryText();

      if (document.getElementById('guidesScreen').classList.contains('active')) {
        openGuidesScreen(lastImportedGuideKey);
      }
      if (document.getElementById('videosScreen').classList.contains('active')) {
        renderVideosScreen();
      }

      const parts = [];
      if (coursesAdded > 0) parts.push(`${coursesAdded} course(s)`);
      if (guidesAdded > 0) parts.push(`${guidesAdded} guide(s)`);
      if (videosAdded > 0) parts.push(`${videosAdded} video(s)`);
      if (roundsAdded > 0) parts.push(`${roundsAdded} new round(s)`);
      if (roundsUpdated > 0) parts.push(`${roundsUpdated} round(s) updated`);
      if (roundsRemoved > 0) parts.push(`${roundsRemoved} round(s) removed`);
      if (gpsChanged > 0) parts.push(`${gpsChanged} GPS hole(s)`);
      if (activeRestored) parts.push(`1 open round`);

      return parts.length > 0 ? `✓ Synced: ${parts.join(', ')}.` : '';
    }

    function processImportData(rawText) {
      try {
        const summary = mergeSyncJsonSilently(rawText);
        document.getElementById('importCodeInput').value = '';
        scheduleGitHubSync();

        let msg = summary || '✓ Sync complete (everything was already up to date).';
        let level = false;
        if (importProblems.length) {
          msg += ` Skipped: ${summarizeList(importProblems, 4)}.`;
          level = 'warn';
        }
        if (importNotes.length) {
          msg += ` Note: ${summarizeList(importNotes, 3)}.`;
          level = level || 'warn';
        }
        if (storageFailures.length) {
          const what = Array.from(new Set(storageFailures)).join(', ');
          msg = `⚠ Import finished, but this device could not save: ${what}. Storage may be full.`;
          level = true;
        }
        showStatus('importStatusMsg', msg, level);
      } catch (e) {
        showStatus('importStatusMsg', 'Import error: ' + e.message, true);
      } finally {
        storageFailures = [];
      }
    }

    /* ================= v3.9 COURSE-SPECIFIC 18-HOLE GPS GRID ================= */
    const STORAGE_HOLE_GPS_GRID = "golf_scorecard_hole_gps_grid_v1";
    const STORAGE_COURSE_GPS_GRIDS = "golf_scorecard_course_gps_grids_v2";
    let courseGpsGrids = {};
    let selectedSyncGpsCourseKey = null;
    let syncGpsEntryMode = 'auto';

    function getActiveCourseKeyForGps() {
      if (activeRound && activeRound.courseKey) return activeRound.courseKey;
      if (typeof selectedCourseKey !== 'undefined' && selectedCourseKey) return selectedCourseKey;
      const allKeys = Object.keys(getAllCoursesMap());
      return allKeys[0] || 'default';
    }

    function getAllCoursesMap() {
      return getAllCourses();
    }

    function loadHoleGpsGridData() {
      try {
        const rawV2 = localStorage.getItem(STORAGE_COURSE_GPS_GRIDS);
        courseGpsGrids = rawV2 ? JSON.parse(rawV2) : {};

        const rawV1 = localStorage.getItem(STORAGE_HOLE_GPS_GRID);
        if (rawV1) {
          const oldGlobal = JSON.parse(rawV1);
          if (oldGlobal && typeof oldGlobal === 'object' && Object.keys(oldGlobal).length > 0) {
            const fallbackKey = getActiveCourseKeyForGps();
            if (!courseGpsGrids[fallbackKey] || Object.keys(courseGpsGrids[fallbackKey]).length === 0) {
              courseGpsGrids[fallbackKey] = oldGlobal;
              saveHoleGpsGridData(true);
            }
          }
          localStorage.removeItem(STORAGE_HOLE_GPS_GRID);
        }
      } catch (e) {
        courseGpsGrids = {};
      }
    }

    function saveHoleGpsGridData(skipGh) {
      const ok = trySave(STORAGE_COURSE_GPS_GRIDS, JSON.stringify(courseGpsGrids), 'hole GPS coordinates');
      if (ok && !skipGh) scheduleGitHubSync();
      return ok;
    }

    function getHoleGpsForCourse(courseKey) {
      if (!courseKey) courseKey = getActiveCourseKeyForGps();
      if (!courseGpsGrids[courseKey] || typeof courseGpsGrids[courseKey] !== 'object') {
        courseGpsGrids[courseKey] = {};
      }
      return courseGpsGrids[courseKey];
    }

    function populateSyncGpsCourseDropdown() {
      const sel = document.getElementById('syncGpsCourseSelect');
      if (!sel) return;
      const allCourses = getAllCoursesMap();
      const keys = Object.keys(allCourses);

      if (!selectedSyncGpsCourseKey || !allCourses[selectedSyncGpsCourseKey]) {
        selectedSyncGpsCourseKey = getActiveCourseKeyForGps();
      }

      sel.innerHTML = keys.map(k => {
        const c = allCourses[k];
        const label = c.location ? `${c.name} (${c.location})` : (c.name || k);
        const count = Object.keys(courseGpsGrids[k] || {}).length;
        const badge = count > 0 ? ` [${count} GPS]` : '';
        return `<option value="${k}" ${k === selectedSyncGpsCourseKey ? 'selected' : ''}>${label}${badge}</option>`;
      }).join('');
    }

    function onSyncGpsCourseChange() {
      const sel = document.getElementById('syncGpsCourseSelect');
      if (sel && sel.value) {
        stopSyncGpsLock();
        selectedSyncGpsCourseKey = sel.value;
        renderSyncGpsGrid();
      }
    }

    function setSyncGpsMode(mode) {
      stopSyncGpsLock();
      syncGpsEntryMode = mode === 'manual' ? 'manual' : 'auto';
      const autoBtn = document.getElementById('btnGpsModeAuto');
      const manualBtn = document.getElementById('btnGpsModeManual');
      if (autoBtn) autoBtn.classList.toggle('active', syncGpsEntryMode === 'auto');
      if (manualBtn) manualBtn.classList.toggle('active', syncGpsEntryMode === 'manual');

      const statusEl = document.getElementById('syncGpsStatusMsg');
      if (statusEl) {
        statusEl.style.display = 'block';
        if (syncGpsEntryMode === 'manual') {
          statusEl.style.color = '#38bdf8';
          statusEl.textContent = 'Manual Entry active: type or paste "lat, lng" in any hole box.';
        } else {
          statusEl.style.color = '#86efac';
          statusEl.textContent = 'System Calculated active: tap any Hole # to lock device GPS.';
        }
      }
      renderSyncGpsGrid();
    }

    function saveManualHoleGps(holeNum, rawValue) {
      loadHoleGpsGridData();
      const targetCourseKey = selectedSyncGpsCourseKey || getActiveCourseKeyForGps();
      const grid = getHoleGpsForCourse(targetCourseKey);
      const val = (rawValue || '').trim();
      const statusEl = document.getElementById('syncGpsStatusMsg');

      if (!val) {
        delete grid[holeNum];
        saveHoleGpsGridData();
        reportStorageFailures();
        populateSyncGpsCourseDropdown();
        updateSyncInventoryText();
        const btnCell = document.getElementById(`syncHoleBtn_${holeNum}`);
        if (btnCell) btnCell.classList.remove('has-gps');
        return;
      }

      grid[holeNum] = val;
      saveHoleGpsGridData();
      reportStorageFailures();
      populateSyncGpsCourseDropdown();
      updateSyncInventoryText();

      const btnCell = document.getElementById(`syncHoleBtn_${holeNum}`);
      if (btnCell) btnCell.classList.add('has-gps');

      if (statusEl) {
        statusEl.style.display = 'block';
        if (val.includes(',')) {
          statusEl.style.color = '#34d399';
          statusEl.textContent = `✓ Saved Hole #${holeNum} coordinates: ${val}`;
        } else {
          statusEl.style.color = '#fbbf24';
          statusEl.textContent = `Saved Hole #${holeNum}, but format should be "lat, lng" (with a comma).`;
        }
      }
    }

    function renderSyncGpsGrid() {
      loadHoleGpsGridData();
      populateSyncGpsCourseDropdown();

      const targetCourseKey = selectedSyncGpsCourseKey || getActiveCourseKeyForGps();
      const grid = getHoleGpsForCourse(targetCourseKey);
      const tbody = document.getElementById('syncGpsGridBody');
      if (!tbody) return;
      let html = '';

      for (let i = 1; i <= 9; i++) {
        const leftHole = i;
        const rightHole = i + 9;
        const leftCoord = grid[leftHole] || '';
        const rightCoord = grid[rightHole] || '';

        const leftCellContent = syncGpsEntryMode === 'manual'
          ? `<input type="text" class="sync-gps-manual-input" value="${leftCoord}" placeholder="lat, lng" onblur="saveManualHoleGps(${leftHole}, this.value)" onkeydown="if(event.key==='Enter'){this.blur();}">`
          : leftCoord;

        const rightCellContent = syncGpsEntryMode === 'manual'
          ? `<input type="text" class="sync-gps-manual-input" value="${rightCoord}" placeholder="lat, lng" onblur="saveManualHoleGps(${rightHole}, this.value)" onkeydown="if(event.key==='Enter'){this.blur();}">`
          : rightCoord;

        html += `
          <tr>
            <td class="sync-hole-btn-cell ${leftCoord ? 'has-gps' : ''}" id="syncHoleBtn_${leftHole}" onclick="captureSyncHoleGps(${leftHole})">${leftHole}</td>
            <td class="sync-gps-coord-cell" id="syncHoleCoord_${leftHole}">${leftCellContent}</td>
            <td class="sync-hole-btn-cell ${rightCoord ? 'has-gps' : ''}" id="syncHoleBtn_${rightHole}" onclick="captureSyncHoleGps(${rightHole})">${rightHole}</td>
            <td class="sync-gps-coord-cell" id="syncHoleCoord_${rightHole}">${rightCellContent}</td>
          </tr>
        `;
      }
      tbody.innerHTML = html;
    }

    function stopSyncGpsLock() {
      const st = syncGpsLock;
      syncGpsLock = null;
      if (st) {
        if (st.watchId !== null) navigator.geolocation.clearWatch(st.watchId);
        if (st.avgTimer) clearTimeout(st.avgTimer);
      }
      releaseWakeLock();
    }

    function setSyncStatus(msg, color) {
      const el = document.getElementById('syncGpsStatusMsg');
      if (!el) return;
      el.style.color = color;
      el.textContent = msg;
      el.style.display = 'block';
    }

    function finishSyncGpsLock(st) {
      if (syncGpsLock !== st || st.samples.length === 0) return;
      const avg = averageFixes(st.samples);
      const n = st.samples.length;
      stopSyncGpsLock();

      loadHoleGpsGridData();
      const grid = getHoleGpsForCourse(st.courseKey);
      const lat = avg.lat.toFixed(6);
      const lng = avg.lng.toFixed(6);
      grid[st.holeNum] = `${lat}, ${lng}`;
      saveHoleGpsGridData();
      reportStorageFailures();
      updateSyncInventoryText();
      renderSyncGpsGrid();
      setSyncStatus(
        `✓ ${st.courseName} Hole #${st.holeNum} locked (±${avg.accFt} ft, ${n} fix${n === 1 ? '' : 'es'} averaged): ${lat}, ${lng}`,
        '#34d399');
    }

    function captureSyncHoleGps(holeNum) {
      if (syncGpsEntryMode === 'manual') {
        const inputEl = document.querySelector(`#syncHoleCoord_${holeNum} input`);
        if (inputEl) inputEl.focus();
        return;
      }

      if (syncGpsLock) {
        const sameHole = syncGpsLock.holeNum === holeNum;
        stopSyncGpsLock();
        renderSyncGpsGrid();
        if (sameHole) {
          setSyncStatus('GPS lock cancelled.', '#fbbf24');
          return;
        }
      }

      loadHoleGpsGridData();
      const targetCourseKey = selectedSyncGpsCourseKey || getActiveCourseKeyForGps();
      const grid = getHoleGpsForCourse(targetCourseKey);
      const courseName = (getAllCoursesMap()[targetCourseKey]?.name) || targetCourseKey;

      if (grid[holeNum]) {
        if (confirm(`Clear saved GPS coordinates for ${courseName} — Hole #${holeNum}?`)) {
          delete grid[holeNum];
          saveHoleGpsGridData();
          reportStorageFailures();
          updateSyncInventoryText();
          renderSyncGpsGrid();
        }
        return;
      }

      if (!navigator.geolocation) {
        alert("GPS is not supported on this browser.");
        return;
      }

      const btnCell = document.getElementById(`syncHoleBtn_${holeNum}`);
      const coordCell = document.getElementById(`syncHoleCoord_${holeNum}`);
      if (btnCell) btnCell.classList.add('locking');
      if (coordCell) coordCell.textContent = 'Locking...';
      setSyncStatus(
        `🛰️ Locking ${courseName} Hole #${holeNum} GPS (waiting for < ${MAX_ALLOWED_ACCURACY_FEET} ft). Tap the hole again to cancel.`,
        '#fbbf24');

      const st = {
        watchId: null,
        holeNum: holeNum,
        courseKey: targetCourseKey,
        courseName: courseName,
        samples: [],
        bestFt: null,
        avgTimer: null
      };
      syncGpsLock = st;
      acquireWakeLock();

      st.watchId = navigator.geolocation.watchPosition(
        pos => {
          if (syncGpsLock !== st) return;
          const accFt = Math.max(1, Math.round((pos.coords.accuracy || 999) * 3.28084));
          const cell = document.getElementById(`syncHoleCoord_${st.holeNum}`);

          if (accFt <= MAX_ALLOWED_ACCURACY_FEET) {
            st.samples.push({ lat: pos.coords.latitude, lng: pos.coords.longitude, accFt: accFt });
            if (st.bestFt === null || accFt < st.bestFt) st.bestFt = accFt;
            if (!st.avgTimer) {
              st.avgTimer = setTimeout(() => finishSyncGpsLock(st), GPS_AVERAGING_WINDOW_MS);
            }
            const n = st.samples.length;
            if (cell) cell.textContent = `Averaging (${n})...`;
            setSyncStatus(
              `🛰️ Averaging ${n} fix${n === 1 ? '' : 'es'} for ${st.courseName} Hole #${st.holeNum} (best ±${st.bestFt} ft)...`,
              '#fbbf24');
          } else if (st.samples.length === 0 && cell) {
            cell.textContent = `±${accFt}ft...`;
          }
        },
        () => {
          if (syncGpsLock !== st) return;
          if (st.samples.length > 0) {
            finishSyncGpsLock(st);
            return;
          }
          stopSyncGpsLock();
          renderSyncGpsGrid();
          setSyncStatus(`Unable to lock GPS for ${st.courseName} Hole #${st.holeNum}. Check Location permissions.`, '#f87171');
        },
        { enableHighAccuracy: true, maximumAge: 0, timeout: 15000 }
      );
    }

    window.addEventListener('DOMContentLoaded', initApp);
  </script>
</body>
</html>
