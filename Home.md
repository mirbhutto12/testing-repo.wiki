<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>SONU KING - VIP Gaming Portal (Demo)</title>
    <style>
        :root {
            --bg-dark: #0b0e17;
            --card-bg: #151a28;
            --card-bg-2: #1b2236;
            --card-border: #28324d;
            --gold: #ffd700;
            --gold-grad: linear-gradient(135deg, #ffd700 0%, #ff9900 100%);
            --purple-grad: linear-gradient(135deg, #4b1d96 0%, #1d1145 100%);
            --green: #22c55e;
            --red: #ef4444;
            --text-muted: #94a3b8;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: #05070c;
            color: #ffffff;
            display: flex;
            justify-content: center;
            min-height: 100vh;
        }

        .app-shell {
            width: 100%;
            max-width: 480px;
            background-color: var(--bg-dark);
            min-height: 100vh;
            position: relative;
            padding-bottom: 76px;
            border-left: 1px solid #1e2538;
            border-right: 1px solid #1e2538;
            overflow-x: hidden;
        }

        /* Header */
        .header {
            background: linear-gradient(90deg, #13182b, #231442);
            padding: 10px 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(255, 215, 0, 0.35);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header-left {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .menu-btn {
            position: relative;
            background: transparent;
            border: none;
            color: #fff;
            font-size: 20px;
            cursor: pointer;
            padding: 2px 4px;
        }

        .notif-pill {
            position: absolute;
            top: -4px;
            right: -6px;
            background: #ef4444;
            color: #fff;
            font-size: 9px;
            font-weight: 800;
            padding: 1px 4px;
            border-radius: 10px;
            line-height: 1.2;
        }

        .logo {
            font-size: 18px;
            font-weight: 900;
            background: var(--gold-grad);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            letter-spacing: 0.4px;
            cursor: pointer;
        }

        .header-right {
            display: flex;
            align-items: center;
            gap: 7px;
        }

        .bal-pill {
            background: #0d111c;
            border: 1px solid rgba(255, 215, 0, 0.45);
            padding: 5px 9px;
            border-radius: 18px;
            font-size: 12px;
            font-weight: 700;
            color: var(--gold);
            display: flex;
            align-items: center;
            gap: 5px;
            cursor: pointer;
        }

        .refresh-icon {
            font-size: 12px;
            display: inline-block;
            transition: transform 0.5s;
        }

        .spin-once { transform: rotate(360deg); }

        .btn-top-dep {
            position: relative;
            background: var(--gold-grad);
            color: #000;
            border: none;
            padding: 6px 11px;
            border-radius: 16px;
            font-size: 11px;
            font-weight: 800;
            cursor: pointer;
        }

        .plus7-tag {
            position: absolute;
            top: -8px;
            right: -3px;
            background: #ef4444;
            color: #fff;
            font-size: 9px;
            font-weight: 800;
            padding: 1px 5px;
            border-radius: 8px;
        }

        .icon-btn {
            background: transparent;
            border: none;
            color: #e2e8f0;
            font-size: 17px;
            cursor: pointer;
            padding: 3px;
        }

        /* Sub-wallet Bar */
        .sub-bar {
            background: #111625;
            padding: 7px 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid var(--card-border);
            font-size: 12px;
        }

        .sub-bar-group {
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .mini-btn {
            background: #232b42;
            color: #fff;
            border: 1px solid #38466b;
            padding: 2px 8px;
            border-radius: 6px;
            font-size: 11px;
            font-weight: 700;
            cursor: pointer;
        }

        .mini-btn.gold {
            background: var(--gold-grad);
            color: #000;
            border-color: var(--gold);
        }

        /* Page Views */
        .page-view { display: none; animation: fadeIn 0.2s ease; }
        .page-view.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }

        /* Banner Slider */
        .slider-container {
            position: relative;
            margin: 10px 12px;
            border-radius: 12px;
            overflow: hidden;
            border: 1px solid rgba(255, 215, 0, 0.28);
            box-shadow: 0 6px 20px rgba(0,0,0,0.45);
        }
        .slides { display: flex; transition: transform 0.4s ease; }
        .slide {
            min-width: 100%;
            height: 125px;
            padding: 16px 34px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            cursor: pointer;
        }
        .slide-1 { background: linear-gradient(135deg, #1b2845 0%, #482173 100%); }
        .slide-2 { background: linear-gradient(135deg, #78350f 0%, #b45309 60%, #451a03 100%); }
        .slide-3 { background: linear-gradient(135deg, #7f1d1d 0%, #b91c1c 100%); }
        .slide-tag {
            width: fit-content;
            background: rgba(255,215,0,0.2);
            color: var(--gold);
            font-size: 9px;
            font-weight: 800;
            padding: 2px 8px;
            border-radius: 12px;
            border: 1px solid rgba(255,215,0,0.4);
            margin-bottom: 5px;
        }
        .slide h2 { font-size: 18px; font-weight: 900; }
        .slide h2 span { color: var(--gold); }
        .slide p { font-size: 11px; color: #e2e8f0; margin-top: 3px; }
        .slider-btn {
            position: absolute; top: 50%; transform: translateY(-50%);
            background: rgba(0,0,0,0.45); color: #fff; border: 1px solid rgba(255,255,255,0.2);
            width: 26px; height: 26px; border-radius: 50%; cursor: pointer; z-index: 4;
        }
        .slider-btn.prev { left: 6px; }
        .slider-btn.next { right: 6px; }
        .slider-dots { position: absolute; bottom: 7px; left: 50%; transform: translateX(-50%); display: flex; gap: 5px; }
        .dot { width: 6px; height: 6px; border-radius: 50%; background: rgba(255,255,255,0.35); cursor: pointer; }
        .dot.active { background: var(--gold); width: 15px; border-radius: 4px; }

        /* Marquee & Search */
        .marquee-box {
            background: var(--card-bg);
            padding: 6px 12px;
            margin: 0 12px 10px;
            border-radius: 8px;
            font-size: 11px;
            color: var(--gold);
            border: 1px solid var(--card-border);
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .search-wrap { padding: 0 12px 10px; display: none; }
        .search-wrap.open { display: block; }
        .search-input {
            width: 100%; background: var(--card-bg); border: 1px solid var(--gold);
            color: #fff; padding: 8px 12px; border-radius: 10px; font-size: 12px; outline: none;
        }

        /* Categories */
        .categories {
            display: flex; gap: 8px; padding: 0 12px 12px; overflow-x: auto; scrollbar-width: none;
        }
        .categories::-webkit-scrollbar { display: none; }
        .cat-tab {
            background: var(--card-bg); color: #cbd5e1; padding: 7px 13px;
            border-radius: 18px; font-size: 12px; font-weight: 600; cursor: pointer;
            white-space: nowrap; border: 1px solid var(--card-border);
        }
        .cat-tab.active {
            background: var(--gold-grad); color: #000; border-color: var(--gold); font-weight: 800;
        }

        /* Game Grid */
        .game-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 9px;
            padding: 0 12px;
        }

        .game-card {
            background: var(--card-bg);
            border-radius: 12px;
            overflow: hidden;
            border: 1px solid var(--card-border);
            position: relative;
            cursor: pointer;
            transition: transform 0.15s;
        }
        .game-card:active { transform: scale(0.95); }
        .game-card.playable { border-color: rgba(255, 215, 0, 0.55); box-shadow: 0 0 10px rgba(255,215,0,0.12); }

        .game-thumb {
            height: 112px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            position: relative;
            padding: 6px;
        }

        .prov-tag {
            position: absolute;
            top: 5px;
            left: 50%;
            transform: translateX(-50%);
            font-size: 10px;
            font-weight: 900;
            letter-spacing: 0.5px;
            color: #fff;
            text-shadow: 0 1px 3px rgba(0,0,0,0.8);
            background: rgba(0,0,0,0.35);
            padding: 1px 6px;
            border-radius: 6px;
        }

        .hot-thumb-icon {
            position: absolute;
            top: 5px;
            left: 5px;
            font-size: 11px;
            background: rgba(249, 115, 22, 0.9);
            border-radius: 50%;
            width: 18px;
            height: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .fav-star {
            position: absolute;
            top: 5px;
            right: 5px;
            font-size: 13px;
            color: rgba(255,255,255,0.75);
            background: rgba(0,0,0,0.35);
            width: 20px;
            height: 20px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 3;
        }
        .fav-star.active { color: var(--gold); }

        .mult-tag {
            position: absolute;
            bottom: 24px;
            left: 5px;
            background: #ef4444;
            color: #fff;
            font-size: 9px;
            font-weight: 900;
            padding: 1px 5px;
            border-radius: 5px;
            border: 1px solid rgba(255,215,0,0.6);
        }

        .play-tag {
            position: absolute;
            bottom: 24px;
            right: 5px;
            background: #22c55e;
            color: #000;
            font-size: 8px;
            font-weight: 900;
            padding: 2px 5px;
            border-radius: 4px;
        }

        .game-emoji { font-size: 36px; margin-top: 8px; filter: drop-shadow(0 3px 6px rgba(0,0,0,0.5)); }

        .game-label {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(11, 14, 23, 0.85);
            padding: 4px;
            text-align: center;
            font-size: 11px;
            font-weight: 700;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        /* Floating Widget */
        .float-promo {
            position: fixed;
            bottom: 78px;
            right: max(12px, calc(50% - 228px));
            background: linear-gradient(135deg, #f59e0b, #ef4444);
            border: 2px solid var(--gold);
            border-radius: 50%;
            width: 54px;
            height: 54px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            box-shadow: 0 4px 16px rgba(245,158,11,0.5);
            cursor: pointer;
            z-index: 90;
        }
        .float-promo span { font-size: 8px; font-weight: 900; color: #fff; }
        .float-close {
            position: absolute; top: -5px; right: -4px;
            background: #0b0e17; color: #fff; border: 1px solid #fff;
            width: 16px; height: 16px; border-radius: 50%; font-size: 10px;
            display: flex; align-items: center; justify-content: center;
        }

        /* Subpage Header */
        .sub-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 14px;
            background: #121726;
            border-bottom: 1px solid var(--card-border);
            position: sticky;
            top: 52px;
            z-index: 80;
        }
        .sub-header-left { display: flex; align-items: center; gap: 10px; }
        .btn-back {
            background: #21283d; color: #fff; border: 1px solid #354061;
            padding: 5px 11px; border-radius: 8px; font-size: 12px; font-weight: 700; cursor: pointer;
        }

        /* Deposit View */
        .dep-tabs {
            display: flex;
            gap: 14px;
            padding: 10px 14px 0;
            border-bottom: 1px solid var(--card-border);
            background: #111625;
        }
        .dep-tab {
            position: relative;
            padding: 8px 4px 10px;
            font-size: 13px;
            font-weight: 700;
            color: var(--text-muted);
            cursor: pointer;
            border-bottom: 2px solid transparent;
        }
        .dep-tab.active {
            color: var(--gold);
            border-bottom-color: var(--gold);
        }
        .dep-tab .tag {
            background: #ef4444; color: #fff; font-size: 9px; padding: 1px 5px;
            border-radius: 8px; margin-left: 4px; vertical-align: top;
        }

        .dep-section { padding: 12px; }
        .dep-title { font-size: 13px; font-weight: 700; color: #e2e8f0; margin-bottom: 8px; }

        .pay-methods {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
            margin-bottom: 12px;
        }
        .pay-card {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 8px;
            padding: 9px 10px;
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 12px;
            font-weight: 700;
            cursor: pointer;
            position: relative;
        }
        .pay-card.active {
            border-color: var(--gold);
            background: rgba(255, 215, 0, 0.1);
            color: var(--gold);
        }
        .pay-badge {
            width: 24px; height: 24px; border-radius: 5px;
            display: flex; align-items: center; justify-content: center;
            font-size: 11px; font-weight: 900; flex-shrink: 0;
        }

        .channel-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 7px;
            margin-bottom: 14px;
        }
        .channel-box {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 8px;
            padding: 7px 4px;
            text-align: center;
            font-size: 11px;
            cursor: pointer;
        }
        .channel-box.active { border-color: var(--gold); background: rgba(255,215,0,0.08); }
        .channel-box small { display: block; font-size: 9px; color: var(--text-muted); margin-top: 2px; }

        .dep-input-wrap {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 8px;
            padding: 10px 12px;
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 10px;
        }
        .dep-input-wrap input {
            background: transparent; border: none; color: #fff; font-size: 14px;
            font-weight: 700; width: 100%; outline: none;
        }

        .amt-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 7px;
            margin-bottom: 12px;
        }
        .amt-btn {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 8px;
            padding: 8px 4px;
            text-align: center;
            cursor: pointer;
            color: #fff;
        }
        .amt-btn.active { border-color: var(--gold); background: rgba(255,215,0,0.14); }
        .amt-btn strong { display: block; font-size: 13px; }
        .amt-btn span { font-size: 10px; color: var(--gold); font-weight: 700; }

        .promo-timer-box {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 10px;
            padding: 10px 12px;
            margin-bottom: 12px;
            font-size: 11px;
        }
        .promo-timer-top {
            display: flex; justify-content: space-between; align-items: center; margin-bottom: 6px;
        }
        .countdown-pill {
            background: rgba(239,68,68,0.2); color: #f87171; border: 1px solid #ef4444;
            padding: 2px 7px; border-radius: 6px; font-weight: 800; font-size: 10px;
        }

        /* Profile View */
        .prof-hero {
            background: linear-gradient(135deg, #1b2238 0%, #2b164d 100%);
            padding: 16px 14px;
            border-bottom: 1px solid var(--card-border);
        }
        .prof-user-row { display: flex; align-items: center; gap: 12px; margin-bottom: 14px; }
        .prof-avatar {
            width: 52px; height: 52px; border-radius: 50%;
            background: var(--gold-grad); border: 2px solid #fff;
            display: flex; align-items: center; justify-content: center;
            font-size: 26px; color: #000; font-weight: 900;
        }
        .prof-meta h4 { font-size: 15px; font-weight: 800; }
        .prof-meta p { font-size: 12px; color: #cbd5e1; margin-top: 2px; }
        .copy-id-btn {
            background: rgba(255,255,255,0.12); border: none; color: var(--gold);
            padding: 2px 6px; border-radius: 4px; font-size: 10px; cursor: pointer; margin-left: 4px;
        }

        .prof-quick-actions {
            display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; text-align: center;
        }
        .pq-item {
            background: rgba(11,14,23,0.55); border: 1px solid var(--card-border);
            border-radius: 10px; padding: 9px 4px; cursor: pointer; position: relative;
        }
        .pq-item .ico { font-size: 20px; display: block; margin-bottom: 3px; }
        .pq-item span { font-size: 11px; font-weight: 600; }
        .pq-badge {
            position: absolute; top: -5px; right: 4px;
            background: #22c55e; color: #000; font-size: 8px; font-weight: 900;
            padding: 1px 4px; border-radius: 6px;
        }
        .pq-badge.red { background: #ef4444; color: #fff; }

        .vip-card {
            margin: 12px;
            background: linear-gradient(135deg, #1e293b, #111827);
            border: 1px solid rgba(255,215,0,0.45);
            border-radius: 12px;
            padding: 14px;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        .vip-medal {
            width: 50px; height: 50px; border-radius: 50%;
            background: var(--gold-grad); color: #000;
            display: flex; align-items: center; justify-content: center;
            font-size: 18px; font-weight: 900; flex-shrink: 0;
            box-shadow: 0 0 14px rgba(255,215,0,0.35);
        }
        .vip-info { flex: 1; }
        .vip-bar-bg {
            background: #0b0e17; height: 8px; border-radius: 6px; overflow: hidden; margin: 6px 0;
            border: 1px solid #334155;
        }
        .vip-bar-fill {
            height: 100%; background: var(--gold-grad); width: 22%; transition: width 0.3s;
        }

        .menu-list {
            margin: 0 12px 14px;
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 12px;
            overflow: hidden;
        }
        .menu-row {
            display: flex; justify-content: space-between; align-items: center;
            padding: 12px 14px; border-bottom: 1px solid #1e263b; cursor: pointer; font-size: 13px;
        }
        .menu-row:last-child { border-bottom: none; }
        .menu-row-left { display: flex; align-items: center; gap: 10px; font-weight: 600; }
        .menu-row-right { font-size: 11px; color: var(--text-muted); }

        /* Shared Game Controls */
        .arena-box {
            margin: 12px; background: var(--card-bg); border: 1px solid var(--card-border);
            border-radius: 14px; padding: 14px;
        }
        .bet-label-row {
            display: flex; justify-content: space-between; font-size: 12px;
            color: var(--text-muted); margin-top: 12px; margin-bottom: 6px;
        }
        .bet-controls { display: flex; gap: 6px; flex-wrap: wrap; }
        .chip-btn {
            flex: 1; min-width: 48px; background: #1e263b; border: 1px solid #334155; color: #fff;
            padding: 7px 4px; border-radius: 8px; font-size: 12px; font-weight: 700; cursor: pointer;
        }
        .chip-btn.selected { border-color: var(--gold); background: rgba(255,215,0,0.16); color: var(--gold); }

        .action-btn {
            width: 100%; margin-top: 12px; padding: 12px; border-radius: 10px; border: none;
            font-size: 14px; font-weight: 800; cursor: pointer; background: var(--gold-grad); color: #000;
        }
        .action-btn.green { background: linear-gradient(135deg, #22c55e, #15803d); color: #fff; }
        .action-btn.red { background: linear-gradient(135deg, #ef4444, #b91c1c); color: #fff; }
        .action-btn:disabled { opacity: 0.55; cursor: not-allowed; }

        /* Fortune Garuda 500/1000 Reels */
        .garuda-board {
            background: radial-gradient(circle at top, #422006, #0b0e17 75%);
            border: 2px solid var(--gold);
            border-radius: 12px;
            padding: 12px;
        }
        .garuda-reels-wrap {
            display: grid;
            grid-template-columns: 3fr 1.15fr;
            gap: 8px;
        }
        .garuda-main-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 6px;
            background: rgba(0,0,0,0.45);
            padding: 6px;
            border-radius: 8px;
            border: 1px solid #713f12;
        }
        .g-cell {
            height: 54px;
            background: linear-gradient(180deg, #1e293b, #0f172a);
            border: 1px solid #475569;
            border-radius: 7px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            font-weight: 900;
        }
        .g-cell.win { border-color: var(--gold); box-shadow: 0 0 10px rgba(255,215,0,0.6); background: rgba(255,215,0,0.16); }

        .garuda-special-reel {
            display: flex;
            flex-direction: column;
            gap: 6px;
            background: rgba(120, 53, 15, 0.35);
            padding: 6px;
            border-radius: 8px;
            border: 1px solid var(--gold);
        }
        .g-mult-cell {
            height: 54px;
            background: #1a1205;
            border: 1px solid #78350f;
            border-radius: 7px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 13px;
            font-weight: 900;
            color: #94a3b8;
        }
        .g-mult-cell.center {
            background: linear-gradient(135deg, #b45309, #f59e0b);
            color: #000;
            border: 2px solid #fff;
            font-size: 15px;
        }

        .extra-bet-row {
            display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; margin-top: 10px;
        }
        .ex-btn {
            background: #1e263b; border: 1px solid #334155; color: #cbd5e1;
            padding: 6px 4px; border-radius: 8px; font-size: 11px; font-weight: 700; cursor: pointer; text-align: center;
        }
        .ex-btn.active { border-color: var(--gold); background: rgba(255,215,0,0.18); color: var(--gold); }

        /* Chicken Road 2.0 */
        .chicken-lane {
            display: flex; gap: 6px; overflow-x: auto; padding: 10px 4px;
            background: #0d1322; border-radius: 10px; border: 1px solid #2b3654;
        }
        .road-step {
            min-width: 64px; height: 82px; background: #1e293b; border: 1px solid #334155;
            border-radius: 10px; display: flex; flex-direction: column; align-items: center;
            justify-content: center; font-size: 12px; font-weight: 800; gap: 4px;
        }
        .road-step.passed { background: rgba(34,197,94,0.2); border-color: #22c55e; color: #4ade80; }
        .road-step.current { border-color: var(--gold); background: rgba(255,215,0,0.16); color: var(--gold); }
        .road-step.boom { background: rgba(239,68,68,0.25); border-color: #ef4444; }

        /* Aviator / DT / Mines */
        .aviator-sky {
            height: 165px; background: radial-gradient(circle at bottom left, #3b0764, #090d16 75%);
            border-radius: 12px; border: 1px solid #3b2d5e;
            display: flex; flex-direction: column; align-items: center; justify-content: center;
        }
        .aviator-mult { font-size: 38px; font-weight: 900; }
        .dt-table { display: grid; grid-template-columns: 1fr auto 1fr; gap: 10px; align-items: center; text-align: center; margin-bottom: 12px; }
        .dt-card {
            height: 96px; background: linear-gradient(135deg, #1e293b, #0f172a);
            border: 2px solid #334155; border-radius: 10px;
            display: flex; align-items: center; justify-content: center; font-size: 28px; font-weight: 900;
        }
        .mines-grid { display: grid; grid-template-columns: repeat(5, 1fr); gap: 6px; margin: 10px 0; }
        .mine-tile {
            aspect-ratio: 1; background: #1e293b; border: 1px solid #334155; border-radius: 8px;
            font-size: 18px; display: flex; align-items: center; justify-content: center; cursor: pointer;
        }
        .mine-tile.safe { background: rgba(34,197,94,0.2); border-color: #22c55e; }
        .mine-tile.boom { background: rgba(239,68,68,0.25); border-color: #ef4444; }

        /* Info & Support Cards */
        .info-card {
            margin: 12px; background: var(--card-bg); border: 1px solid var(--card-border);
            border-radius: 12px; padding: 14px;
        }
        .info-card h4 { color: var(--gold); margin-bottom: 6px; font-size: 14px; }
        .info-card p { color: #cbd5e1; font-size: 12px; line-height: 1.5; }
        .btn-sm {
            margin-top: 8px; background: var(--gold-grad); color: #000; border: none;
            padding: 7px 13px; border-radius: 8px; font-size: 12px; font-weight: 800; cursor: pointer;
        }

        /* Records Table */
        .rec-item {
            display: flex; justify-content: space-between; align-items: center;
            padding: 10px 0; border-bottom: 1px solid #1e263b; font-size: 12px;
        }
        .rec-item:last-child { border-bottom: none; }

        /* Modal & Toast */
        .modal {
            display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.82);
            justify-content: center; align-items: center; z-index: 250; padding: 16px;
        }
        .modal-content {
            background: #151a28; padding: 20px; border-radius: 14px; width: 100%;
            max-width: 340px; text-align: center; border: 1px solid var(--gold);
        }
        .toast {
            position: fixed; top: 62px; left: 50%; transform: translateX(-50%);
            background: #1e293b; color: var(--gold); border: 1px solid var(--gold);
            padding: 8px 16px; border-radius: 20px; font-size: 12px; font-weight: 700;
            z-index: 300; display: none; white-space: nowrap; box-shadow: 0 4px 16px rgba(0,0,0,0.6);
        }

        /* 5-Tab Bottom Nav */
        .bottom-nav {
            position: fixed; bottom: 0; width: 100%; max-width: 480px;
            background: #121726; display: flex; justify-content: space-around;
            padding: 8px 0; border-top: 1px solid var(--card-border); z-index: 100;
        }
        .nav-item {
            text-align: center; font-size: 10px; color: var(--text-muted);
            cursor: pointer; flex: 1; position: relative;
        }
        .nav-item .icon { font-size: 18px; display: block; margin-bottom: 2px; }
        .nav-item.active { color: var(--gold); font-weight: 800; }
        .nav-badge {
            position: absolute; top: -2px; right: 16px; background: #ef4444;
            color: #fff; font-size: 8px; font-weight: 800; padding: 1px 4px; border-radius: 8px;
        }
    </style>
</head>
<body>
<div class="app-shell">

    <!-- Header -->
    <div class="header">
        <div class="header-left">
            <button class="menu-btn" onclick="switchView('promoView')">☰<span class="notif-pill">9</span></button>
            <div class="logo" onclick="switchView('homeView')">👑 SONU KING</div>
        </div>
        <div class="header-right">
            <div class="bal-pill" onclick="refreshBalance(this)">
                <span class="curr-label">PKR</span>
                <span id="balance">5,000.00</span>
                <span class="refresh-icon">🔄</span>
            </div>
            <button class="btn-top-dep" onclick="switchView('depositView')">
                Deposit <span class="plus7-tag">+7%</span>
            </button>
            <button class="icon-btn" onclick="toggleSearch()">🔍</button>
        </div>
    </div>

    <div class="toast" id="toastMsg"></div>

    <!-- ==================== HOME VIEW ==================== -->
    <div id="homeView" class="page-view active">
        <!-- Sub-wallet & Points Bar -->
        <div class="sub-bar">
            <div class="sub-bar-group">
                <span>🟡 N-Wallet <strong id="noWalletBal">0.00</strong></span>
                <button class="mini-btn" onclick="switchView('depositView')">Buy</button>
            </div>
            <div class="sub-bar-group">
                <span>Points <strong id="pointsBal">120.00</strong></span>
                <button class="mini-btn gold" onclick="openPointsDraw()">Draw</button>
            </div>
        </div>

        <!-- Banner Slider -->
        <div class="slider-container">
            <div class="slides" id="bannerSlides">
                <div class="slide slide-1" onclick="switchView('promoView')">
                    <span class="slide-tag">SONU KING OFFICIAL</span>
                    <h2>VIP PORTAL <span>PKR DEMO</span></h2>
                    <p>Tap for Welcome Bonus & Deposit Rewards</p>
                </div>
                <div class="slide slide-2" onclick="openGaruda(1000)">
                    <span class="slide-tag">NEW PLAYABLE SLOT</span>
                    <h2>🦅 FORTUNE GARUDA <span>1000x</span></h2>
                    <p>3x3 Reels + 4th Special Multiplier & Extra Bet</p>
                </div>
                <div class="slide slide-3" onclick="openPlayableGame('chickenView')">
                    <span class="slide-tag">HOT CRASH GAME</span>
                    <h2>🐔 CHICKEN ROAD <span>2.0</span></h2>
                    <p>Step forward, multiply demo bet & cash out!</p>
                </div>
            </div>
            <button class="slider-btn prev" onclick="prevSlide()">‹</button>
            <button class="slider-btn next" onclick="nextSlide()">›</button>
            <div class="slider-dots" id="sliderDots">
                <div class="dot active" onclick="goToSlide(0)"></div>
                <div class="dot" onclick="goToSlide(1)"></div>
                <div class="dot" onclick="goToSlide(2)"></div>
            </div>
        </div>

        <!-- Marquee -->
        <div class="marquee-box">
            <span>📢</span>
            <marquee id="marqueeText">🔥 SONU KING VIP Portal • Play Fortune Garuda 500/1000, Chicken Road 2.0, Aviator, Dragon Tiger & Mines Demo!</marquee>
        </div>

        <!-- Search -->
        <div class="search-wrap" id="searchWrap">
            <input type="text" class="search-input" id="searchBox" placeholder="🔍 Search games (Garuda, Aviator, Chicken, Mines)..." oninput="applyFilters()">
        </div>

        <!-- Categories -->
        <div class="categories">
            <div class="cat-tab active" onclick="selectCategory('all', this)">🔥 Hot</div>
            <div class="cat-tab" onclick="selectCategory('slots', this)">🎰 Slots (JILI/PG)</div>
            <div class="cat-tab" onclick="selectCategory('crash', this)">✈️ Crash</div>
            <div class="cat-tab" onclick="selectCategory('cards', this)">🃏 Cards</div>
            <div class="cat-tab" onclick="selectCategory('fav', this)">⭐ Favorites</div>
        </div>

        <!-- 3-Column Game Grid -->
        <div class="game-grid" id="gameGrid">
            <div class="game-card playable" data-cat="crash" data-name="aviator spribe" onclick="openPlayableGame('aviatorView')">
                <div class="game-thumb" style="background: linear-gradient(135deg, #991b1b, #1e1b4b);">
                    <span class="hot-thumb-icon">🔥</span>
                    <span class="prov-tag">SPRIBE</span>
                    <span class="fav-star" onclick="toggleFav(event, this)">★</span>
                    <div class="game-emoji">✈️</div>
                    <span class="play-tag">PLAY</span>
                    <div class="game-label">Aviator</div>
                </div>
            </div>

            <div class="game-card playable" data-cat="crash" data-name="chicken road 2.0" onclick="openPlayableGame('chickenView')">
                <div class="game-thumb" style="background: linear-gradient(135deg, #b91c1c, #7f1d1d);">
                    <span class="hot-thumb-icon">🔥</span>
                    <span class="prov-tag">IN</span>
                    <span class="fav-star active" onclick="toggleFav(event, this)">★</span>
                    <div class="game-emoji">🐔</div>
                    <span class="play-tag">PLAY</span>
                    <div class="game-label">Chicken Road 2.0</div>
                </div>
            </div>

            <div class="game-card playable" data-cat="slots" data-name="fortune garuda 1000" onclick="openGaruda(1000)">
                <div class="game-thumb" style="background: linear-gradient(135deg, #6b21a8, #b45309);">
                    <span class="hot-thumb-icon">🔥</span>
                    <span class="prov-tag">JILI</span>
                    <span class="fav-star active" onclick="toggleFav(event, this)">★</span>
                    <span class="mult-tag">1000x</span>
                    <span class="play-tag">PLAY</span>
                    <div class="game-emoji">🦅</div>
                    <div class="game-label">Fortune Garuda 1000</div>
                </div>
            </div>

            <div class="game-card playable" data-cat="slots" data-name="fortune garuda 500" onclick="openGaruda(500)">
                <div class="game-thumb" style="background: linear-gradient(135deg, #b45309, #fbbf24);">
                    <span class="hot-thumb-icon">🔥</span>
                    <span class="prov-tag">JILI</span>
                    <span class="fav-star" onclick="toggleFav(event, this)">★</span>
                    <span class="mult-tag">500x</span>
                    <span class="play-tag">PLAY</span>
                    <div class="game-emoji">🏆</div>
                    <div class="game-label">Fortune Garuda 500</div>
                </div>
            </div>

            <div class="game-card playable" data-cat="cards" data-name="dragon tiger" onclick="openPlayableGame('dtView')">
                <div class="game-thumb" style="background: linear-gradient(135deg, #0f766e, #15803d);">
                    <span class="hot-thumb-icon">🔥</span>
                    <span class="prov-tag">WG</span>
                    <span class="fav-star" onclick="toggleFav(event, this)">★</span>
                    <span class="play-tag">PLAY</span>
                    <div class="game-emoji">🐉</div>
                    <div class="game-label">Dragon Tiger</div>
                </div>
            </div>

            <div class="game-card playable" data-cat="crash" data-name="mines pro" onclick="openPlayableGame('minesView')">
                <div class="game-thumb" style="background: linear-gradient(135deg, #1d4ed8, #1e3a8a);">
                    <span class="hot-thumb-icon">🔥</span>
                    <span class="prov-tag">JILI</span>
                    <span class="fav-star" onclick="toggleFav(event, this)">★</span>
                    <span class="play-tag">PLAY</span>
                    <div class="game-emoji">💣</div>
                    <div class="game-label">Mines Pro</div>
                </div>
            </div>

            <div class="game-card" data-cat="slots" data-name="piggy bank" onclick="openPreviewModal('Piggy Bank (JDB)', '🐷')">
                <div class="game-thumb" style="background: linear-gradient(135deg, #9a3412, #451a03);">
                    <span class="hot-thumb-icon">🔥</span>
                    <span class="prov-tag">JDB</span>
                    <span class="fav-star" onclick="toggleFav(event, this)">★</span>
                    <span class="mult-tag">13000x</span>
                    <div class="game-emoji">🐷</div>
                    <div class="game-label">Piggy Bank</div>
                </div>
            </div>

            <div class="game-card" data-cat="slots" data-name="fortune gems 3" onclick="openPreviewModal('Fortune Gems 3', '💎')">
                <div class="game-thumb" style="background: linear-gradient(135deg, #be185d, #831843);">
                    <span class="hot-thumb-icon">🔥</span>
                    <span class="prov-tag">JILI</span>
                    <span class="fav-star" onclick="toggleFav(event, this)">★</span>
                    <div class="game-emoji">💎</div>
                    <div class="game-label">Fortune Gems 3</div>
                </div>
            </div>

            <div class="game-card" data-cat="slots" data-name="crazy 777" onclick="openPreviewModal('Crazy777 (WG)', '7️⃣')">
                <div class="game-thumb" style="background: linear-gradient(135deg, #5b21b6, #312e81);">
                    <span class="hot-thumb-icon">🔥</span>
                    <span class="prov-tag">WG</span>
                    <span class="fav-star" onclick="toggleFav(event, this)">★</span>
                    <span class="mult-tag">10000x</span>
                    <div class="game-emoji">🎰</div>
                    <div class="game-label">Crazy777</div>
                </div>
            </div>

            <div class="game-card" data-cat="slots" data-name="wild bounty showdown" onclick="openPreviewModal('Wild Bounty Showdown', '🤠')">
                <div class="game-thumb" style="background: linear-gradient(135deg, #78350f, #365314);">
                    <span class="hot-thumb-icon">🔥</span>
                    <span class="prov-tag">PG</span>
                    <span class="fav-star" onclick="toggleFav(event, this)">★</span>
                    <div class="game-emoji">🤠</div>
                    <div class="game-label">Wild Bounty</div>
                </div>
            </div>

            <div class="game-card" data-cat="slots" data-name="money coming" onclick="openPreviewModal('Money Coming', '💵')">
                <div class="game-thumb" style="background: linear-gradient(135deg, #166534, #064e3b);">
                    <span class="hot-thumb-icon">🔥</span>
                    <span class="prov-tag">JILI</span>
                    <span class="fav-star" onclick="toggleFav(event, this)">★</span>
                    <span class="mult-tag">10000x</span>
                    <div class="game-emoji">💵</div>
                    <div class="game-label">Money Coming</div>
                </div>
            </div>

            <div class="game-card" data-cat="slots" data-name="anubis wrath" onclick="openPreviewModal('Anubis Wrath', '🐺')">
                <div class="game-thumb" style="background: linear-gradient(135deg, #4c1d95, #111827);">
                    <span class="hot-thumb-icon">🔥</span>
                    <span class="prov-tag">PG</span>
                    <span class="fav-star" onclick="toggleFav(event, this)">★</span>
                    <div class="game-emoji">🐺</div>
                    <div class="game-label">Anubis Wrath</div>
                </div>
            </div>
        </div>

        <!-- Floating Promo Widget -->
        <div class="float-promo" id="floatPromo" onclick="openPointsDraw()">
            <span class="float-close" onclick="event.stopPropagation(); document.getElementById('floatPromo').style.display='none';">×</span>
            🎁
            <span>BONUS</span>
        </div>
    </div>

    <!-- ==================== DEPOSIT VIEW ==================== -->
    <div id="depositView" class="page-view">
        <div class="sub-header">
            <div class="sub-header-left">
                <button class="btn-back" onclick="switchView('homeView')">‹ Back</button>
                <h3>Deposit</h3>
            </div>
            <div>
                <button class="icon-btn" onclick="switchView('supportView')">🎧</button>
                <button class="icon-btn" onclick="openRecords()">📄</button>
            </div>
        </div>

        <div style="padding:10px 14px; background:#111625; font-size:13px; display:flex; align-items:center; gap:8px;">
            <span>Balance</span>
            <strong style="color:var(--gold);" id="depBalMirror">5,000.00 PKR</strong>
            <span style="cursor:pointer;" onclick="refreshBalance(this)">🔄</span>
        </div>

        <div class="dep-tabs">
            <div class="dep-tab active" onclick="switchDepTab('online', this)">📱 Online deposit <span class="tag">+3%</span></div>
            <div class="dep-tab" onclick="switchDepTab('crypto', this)">🪙 Crypto <span class="tag">+7%</span></div>
        </div>

        <div class="dep-section">
            <div class="dep-title">Payment method</div>
            <div class="pay-methods" id="payMethodsGrid">
                <div class="pay-card active" onclick="selectPayMethod(this, 'JazzCash')"><span class="pay-badge" style="background:#ef4444;color:#fff;">JC</span> JazzCash</div>
                <div class="pay-card" onclick="selectPayMethod(this, 'JazzCash-Scan')"><span class="pay-badge" style="background:#dc2626;color:#fff;">QR</span> JazzCash-Scan</div>
                <div class="pay-card" onclick="selectPayMethod(this, 'EasyPaisa')"><span class="pay-badge" style="background:#22c55e;color:#000;">EP</span> EasyPaisa</div>
                <div class="pay-card" onclick="selectPayMethod(this, 'Easypaisa-Scan')"><span class="pay-badge" style="background:#16a34a;color:#fff;">QR</span> Easypaisa-Scan</div>
                <div class="pay-card" onclick="selectPayMethod(this, 'No Wallet (+3%)')"><span class="pay-badge" style="background:#2563eb;color:#fff;">N</span> No Wallet <span class="plus7-tag" style="top:-6px;">+3%</span></div>
                <div class="pay-card" onclick="selectPayMethod(this, 'Raast Manual')"><span class="pay-badge" style="background:#f59e0b;color:#000;">🏛</span> Manual Raast</div>
            </div>

            <div class="channel-grid">
                <div class="channel-box active" onclick="selectChannel(this)"><strong>【HOT】</strong><small>Rs 100~50000</small></div>
                <div class="channel-box" onclick="selectChannel(this)"><strong>【HOT】</strong><small>Rs 100~100000</small></div>
                <div class="channel-box" onclick="selectChannel(this)"><strong>Fast Pay</strong><small>Rs 100~50000</small></div>
            </div>

            <div class="dep-title">Deposit amount</div>
            <div class="dep-input-wrap">
                <span style="color:var(--gold); font-weight:800;">Rs</span>
                <input type="number" id="depAmountInput" placeholder="Min 100 ~ Max 50,000" value="1000">
            </div>

            <div class="amt-grid">
                <button class="amt-btn" onclick="pickDepAmt(200, 1, this)"><strong>200</strong><span>+1.00</span></button>
                <button class="amt-btn" onclick="pickDepAmt(500, 2.5, this)"><strong>500</strong><span>+2.50</span></button>
                <button class="amt-btn active" onclick="pickDepAmt(1000, 782, this)"><strong>1,000</strong><span>+782.00</span></button>
                <button class="amt-btn" onclick="pickDepAmt(3000, 792, this)"><strong>3,000</strong><span>+792.00</span></button>
                <button class="amt-btn" onclick="pickDepAmt(5000, 3579, this)"><strong>5,000</strong><span>+3,579</span></button>
                <button class="amt-btn" onclick="pickDepAmt(10000, 3604, this)"><strong>10,000</strong><span>+3,604</span></button>
                <button class="amt-btn" onclick="pickDepAmt(30000, 11481, this)"><strong>30,000</strong><span>+11,481</span></button>
                <button class="amt-btn" onclick="pickDepAmt(50000, 89358, this)"><strong>50,000</strong><span>+89,358</span></button>
            </div>

            <div class="promo-timer-box">
                <div class="promo-timer-top">
                    <span style="font-weight:800; color:var(--gold);">🎁 Deposit promotion</span>
                    <span class="countdown-pill" id="depCountdown">⚡ LT 13:41:44</span>
                </div>
                <p style="color:#cbd5e1;">Accumulated daily deposit receives additional demo bonus rewards. (Presentation UI Only)</p>
            </div>

            <button class="action-btn green" onclick="submitDemoDeposit()">Deposit Now (Demo)</button>
        </div>
    </div>

    <!-- ==================== PROFILE VIEW ==================== -->
    <div id="profileView" class="page-view">
        <div class="prof-hero">
            <div style="display:flex; justify-content:space-between; margin-bottom:10px;">
                <button class="btn-back" onclick="switchView('homeView')">‹ Home</button>
                <div>
                    <button class="icon-btn" onclick="switchView('supportView')">🎧</button>
                    <button class="icon-btn" onclick="showToast('5 new VIP messages')">💬</button>
                </div>
            </div>
            <div class="prof-user-row">
                <div class="prof-avatar">👑</div>
                <div class="prof-meta">
                    <h4>mirbhutto12 <span style="font-size:11px; color:var(--gold);">(SONU KING)</span></h4>
                    <p>ID: <strong id="profileId">492143617</strong> <button class="copy-id-btn" onclick="copyText(userId, 'User ID copied!')">Copy</button> | <strong style="color:var(--gold);" id="profBalMirror">5,000.00 PKR</strong></p>
                </div>
            </div>
            <div class="prof-quick-actions">
                <div class="pq-item" onclick="openWithdrawModal()"><span class="ico">💳</span><span>Withdraw</span></div>
                <div class="pq-item" onclick="switchView('depositView')"><span class="pq-badge red">+7%</span><span class="ico">💰</span><span>Deposit</span></div>
                <div class="pq-item" onclick="claimBonus(200, 'Interest Bonus')"><span class="pq-badge">200%</span><span class="ico">🐷</span><span>Interest</span></div>
                <div class="pq-item" onclick="claimBonus(300, 'VIP Fund')"><span class="pq-badge">300</span><span class="ico">🤲</span><span>Fund</span></div>
            </div>
        </div>

        <div class="sub-bar">
            <div class="sub-bar-group">
                <span>🟡 N-Wallet 0.00</span>
                <button class="mini-btn" onclick="switchView('depositView')">Buy</button>
            </div>
            <div class="sub-bar-group">
                <span>Points <strong id="profPoints">120.00</strong></span>
                <button class="mini-btn gold" onclick="openPointsDraw()">Draw</button>
            </div>
        </div>

        <!-- VIP Progress Card -->
        <div class="vip-card">
            <div class="vip-medal">V3</div>
            <div class="vip-info">
                <div style="display:flex; justify-content:space-between; font-size:12px;">
                    <strong>VIP Level 3</strong>
                    <span style="color:var(--gold);">Next bonus: 500.00</span>
                </div>
                <div class="vip-bar-bg"><div class="vip-bar-fill" id="vipProgressFill"></div></div>
                <div style="display:flex; justify-content:space-between; font-size:10px; color:var(--text-muted);">
                    <span id="vipBetText">63,892.98 / 350,000.00</span>
                    <span>VIP requires Bets</span>
                </div>
            </div>
        </div>

        <div class="menu-list">
            <div class="menu-row" onclick="openRecords()">
                <div class="menu-row-left">📋 My Records</div>
                <div class="menu-row-right">Details, bets, deposits ›</div>
            </div>
            <div class="menu-row" onclick="openWithdrawModal()">
                <div class="menu-row-left">🏦 Manage withdrawal</div>
                <div class="menu-row-right">JazzCash / EasyPaisa ›</div>
            </div>
            <div class="menu-row" onclick="switchView('inviteView')">
                <div class="menu-row-left">👥 Invite</div>
                <div class="menu-row-right" style="color:var(--gold);">Invite 1 person PKR 5,000 ›</div>
            </div>
            <div class="menu-row" onclick="showToast('Profile verified (Demo Mode)')">
                <div class="menu-row-left">👤 Profile</div>
                <div class="menu-row-right">Verified ›</div>
            </div>
            <div class="menu-row" onclick="showToast('PIN & 2FA active in full version')">
                <div class="menu-row-left">🛡️ Security Center</div>
                <div class="menu-row-right">Protected ›</div>
            </div>
            <div class="menu-row" onclick="switchView('supportView')">
                <div class="menu-row-left">❓ FAQ & Support</div>
                <div class="menu-row-right">24/7 ›</div>
            </div>
            <div class="menu-row" onclick="resetBalance()">
                <div class="menu-row-left">🔄 Reset Demo Balance</div>
                <div class="menu-row-right">5,000 PKR ›</div>
            </div>
        </div>
    </div>

    <!-- ==================== FORTUNE GARUDA 500 / 1000 VIEW ==================== -->
    <div id="garudaView" class="page-view">
        <div class="sub-header">
            <div class="sub-header-left">
                <button class="btn-back" onclick="switchView('homeView')">← Back</button>
                <h3 id="garudaTitle">🦅 Fortune Garuda 1000</h3>
            </div>
            <span style="font-size:12px; color:var(--gold); font-weight:800;">JILI SLOT</span>
        </div>
        <div class="arena-box">
            <div class="garuda-board">
                <div style="display:flex; justify-content:space-between; font-size:11px; margin-bottom:8px; color:var(--gold); font-weight:800;">
                    <span>3×3 Reels • 5 Paylines</span>
                    <span id="garudaStatus">Ready to Spin!</span>
                </div>
                <div class="garuda-reels-wrap">
                    <div class="garuda-main-grid" id="garudaMainGrid">
                        <div class="g-cell">🦅</div><div class="g-cell">💎</div><div class="g-cell">🔴</div>
                        <div class="g-cell">👑</div><div class="g-cell">🦅</div><div class="g-cell">🔵</div>
                        <div class="g-cell">🟢</div><div class="g-cell">💎</div><div class="g-cell">🦅</div>
                    </div>
                    <div class="garuda-special-reel" id="garudaSpecialReel">
                        <div class="g-mult-cell">10x</div>
                        <div class="g-mult-cell center" id="garudaCenterMult">5x</div>
                        <div class="g-mult-cell">ExNudge</div>
                    </div>
                </div>
            </div>

            <div class="bet-label-row">
                <span>Extra Bet (Higher Multipliers)</span>
                <span id="garudaCostText" style="color:var(--gold);">Cost: 100 PKR</span>
            </div>
            <div class="extra-bet-row">
                <button class="ex-btn active" onclick="setGarudaExtra(1, this)">Normal (1x)</button>
                <button class="ex-btn" onclick="setGarudaExtra(1.5, this)">Extra 1.5x</button>
                <button class="ex-btn" onclick="setGarudaExtra(8, this)">Super 8x</button>
            </div>

            <div class="bet-label-row"><span>Base Bet Amount</span></div>
            <div class="bet-controls" id="garudaBetChips">
                <button class="chip-btn" onclick="setGameBet('garuda', 10, this)">10</button>
                <button class="chip-btn" onclick="setGameBet('garuda', 50, this)">50</button>
                <button class="chip-btn selected" onclick="setGameBet('garuda', 100, this)">100</button>
                <button class="chip-btn" onclick="setGameBet('garuda', 500, this)">500</button>
                <button class="chip-btn" onclick="setGameBet('garuda', 1000, this)">1000</button>
            </div>

            <button class="action-btn" id="garudaSpinBtn" onclick="spinGaruda()">🎰 SPIN GARUDA</button>
        </div>
    </div>

    <!-- ==================== CHICKEN ROAD 2.0 VIEW ==================== -->
    <div id="chickenView" class="page-view">
        <div class="sub-header">
            <div class="sub-header-left">
                <button class="btn-back" onclick="switchView('homeView')">← Back</button>
                <h3>🐔 Chicken Road 2.0</h3>
            </div>
            <span style="font-size:12px; color:#4ade80; font-weight:800;">IN DEMO</span>
        </div>
        <div class="arena-box">
            <div style="display:flex; justify-content:space-between; font-size:12px; margin-bottom:8px;">
                <span>Step: <strong id="chStepText">0 / 6</strong></span>
                <span style="color:var(--gold);">Current Win: <strong id="chWinText">0</strong></span>
            </div>
            <div class="chicken-lane" id="chickenLane"></div>

            <div class="bet-label-row"><span>Select Bet</span></div>
            <div class="bet-controls" id="chickenBetChips">
                <button class="chip-btn" onclick="setGameBet('chicken', 10, this)">10</button>
                <button class="chip-btn" onclick="setGameBet('chicken', 50, this)">50</button>
                <button class="chip-btn selected" onclick="setGameBet('chicken', 100, this)">100</button>
                <button class="chip-btn" onclick="setGameBet('chicken', 500, this)">500</button>
                <button class="chip-btn" onclick="setGameBet('chicken', 1000, this)">1000</button>
            </div>

            <button class="action-btn green" id="chStartBtn" onclick="startChicken()">🐔 Start Road (Bet 100)</button>
            <div style="display:none; gap:8px; margin-top:12px;" id="chPlayBtns">
                <button class="action-btn" style="margin-top:0; flex:1;" onclick="stepChicken()">🏃 Next Step</button>
                <button class="action-btn green" style="margin-top:0; flex:1;" onclick="cashChicken()">💰 Cash Out</button>
            </div>
        </div>
    </div>

    <!-- ==================== AVIATOR VIEW ==================== -->
    <div id="aviatorView" class="page-view">
        <div class="sub-header">
            <div class="sub-header-left">
                <button class="btn-back" onclick="exitAviator()">← Back</button>
                <h3>✈️ Aviator (SPRIBE)</h3>
            </div>
        </div>
        <div class="arena-box">
            <div class="aviator-sky">
                <div style="font-size:34px;" id="avPlane">✈️</div>
                <div class="aviator-mult" id="avMult">1.00x</div>
                <div style="font-size:12px; color:var(--gold); font-weight:700;" id="avStatus">Ready (Bet: 100)</div>
            </div>
            <div class="bet-label-row"><span>Select Bet</span></div>
            <div class="bet-controls">
                <button class="chip-btn" onclick="setGameBet('aviator', 10, this)">10</button>
                <button class="chip-btn" onclick="setGameBet('aviator', 50, this)">50</button>
                <button class="chip-btn selected" onclick="setGameBet('aviator', 100, this)">100</button>
                <button class="chip-btn" onclick="setGameBet('aviator', 500, this)">500</button>
                <button class="chip-btn" onclick="setGameBet('aviator', 1000, this)">1000</button>
            </div>
            <button class="action-btn green" id="avStartBtn" onclick="startAviator()">🚀 Place Bet</button>
            <button class="action-btn" id="avCashBtn" onclick="cashoutAviator()" style="display:none;">💰 Cash Out Now</button>
        </div>
    </div>

    <!-- ==================== DRAGON TIGER VIEW ==================== -->
    <div id="dtView" class="page-view">
        <div class="sub-header">
            <div class="sub-header-left">
                <button class="btn-back" onclick="switchView('homeView')">← Back</button>
                <h3>🐉 Dragon vs Tiger</h3>
            </div>
        </div>
        <div class="arena-box">
            <div class="dt-table">
                <div>
                    <div style="font-size:12px; color:#f87171; font-weight:700; margin-bottom:6px;">🐉 DRAGON</div>
                    <div class="dt-card" id="dragonCard">🂠</div>
                </div>
                <div style="font-weight:900; color:var(--gold);">VS</div>
                <div>
                    <div style="font-size:12px; color:#fbbf24; font-weight:700; margin-bottom:6px;">🐯 TIGER</div>
                    <div class="dt-card" id="tigerCard">🂠</div>
                </div>
            </div>
            <div id="dtResult" style="text-align:center; font-size:13px; color:var(--gold); font-weight:700;">Pick side & play!</div>
            <div class="bet-label-row"><span>Select Bet</span></div>
            <div class="bet-controls">
                <button class="chip-btn" onclick="setGameBet('dt', 10, this)">10</button>
                <button class="chip-btn" onclick="setGameBet('dt', 50, this)">50</button>
                <button class="chip-btn selected" onclick="setGameBet('dt', 100, this)">100</button>
                <button class="chip-btn" onclick="setGameBet('dt', 500, this)">500</button>
                <button class="chip-btn" onclick="setGameBet('dt', 1000, this)">1000</button>
            </div>
            <div style="display:grid; grid-template-columns:1fr 1fr 1fr; gap:8px; margin-top:12px;">
                <button class="action-btn red" style="margin-top:0; font-size:12px;" onclick="playDT('dragon')">Dragon 2x</button>
                <button class="action-btn green" style="margin-top:0; font-size:12px;" onclick="playDT('tie')">Tie 8x</button>
                <button class="action-btn" style="margin-top:0; font-size:12px;" onclick="playDT('tiger')">Tiger 2x</button>
            </div>
        </div>
    </div>

    <!-- ==================== MINES VIEW ==================== -->
    <div id="minesView" class="page-view">
        <div class="sub-header">
            <div class="sub-header-left">
                <button class="btn-back" onclick="switchView('homeView')">← Back</button>
                <h3>💣 Mines Pro</h3>
            </div>
        </div>
        <div class="arena-box">
            <div style="display:flex; justify-content:space-between; font-size:13px; font-weight:700;">
                <span>Mines: 3</span>
                <span style="color:var(--gold);" id="minesMult">Win: 0</span>
            </div>
            <div class="mines-grid" id="minesGrid"></div>
            <div class="bet-label-row"><span>Select Bet</span></div>
            <div class="bet-controls">
                <button class="chip-btn" onclick="setGameBet('mines', 10, this)">10</button>
                <button class="chip-btn" onclick="setGameBet('mines', 50, this)">50</button>
                <button class="chip-btn selected" onclick="setGameBet('mines', 100, this)">100</button>
                <button class="chip-btn" onclick="setGameBet('mines', 500, this)">500</button>
                <button class="chip-btn" onclick="setGameBet('mines', 1000, this)">1000</button>
            </div>
            <button class="action-btn green" id="minesStartBtn" onclick="startMines()">💎 Start Round (100)</button>
            <button class="action-btn" id="minesCashBtn" onclick="cashoutMines()" style="display:none;">💰 Cash Out</button>
        </div>
    </div>

    <!-- ==================== PROMO, INVITE, SUPPORT & RECORDS VIEWS ==================== -->
    <div id="promoView" class="page-view">
        <div class="sub-header">
            <div class="sub-header-left"><button class="btn-back" onclick="switchView('homeView')">← Back</button><h3>🎁 VIP Promotions</h3></div>
        </div>
        <div class="info-card">
            <h4>👑 SONU KING Welcome Bonus</h4>
            <p>Demo account test karne ke liye +1,000 free demo chips hasil karein.</p>
            <button class="btn-sm" onclick="claimBonus(1000, 'Welcome Bonus')">Claim +1,000 Demo</button>
        </div>
        <div class="info-card">
            <h4>⚡ First Deposit +7% Crypto / +3% Online</h4>
            <p>Deposit page par JazzCash, EasyPaisa ya Crypto select karke bonus test karein.</p>
            <button class="btn-sm" onclick="switchView('depositView')">Go to Deposit</button>
        </div>
        <div class="info-card">
            <h4>🎯 Points Lucky Draw</h4>
            <p>Har game khelne par points jama hotay hain. Free spin draw check karein!</p>
            <button class="btn-sm" onclick="openPointsDraw()">Open Lucky Draw</button>
        </div>
    </div>

    <div id="inviteView" class="page-view">
        <div class="sub-header">
            <div class="sub-header-left"><button class="btn-back" onclick="switchView('homeView')">← Back</button><h3>👥 Invite & Earn</h3></div>
        </div>
        <div class="info-card">
            <h4>🎉 Invite 1 Person = PKR 5,000 (Demo)</h4>
            <p id="refLinkText" style="word-break:break-all; color:#fff; background:#0b0e17; padding:8px; border-radius:6px; margin-top:6px;">https://mirbhutto12.github.io/testing-repo/?id=492143617&currency=PKR</p>
            <button class="btn-sm" onclick="copyText(document.getElementById('refLinkText').innerText, 'Referral link copied!')">📋 Copy Invite Link</button>
        </div>
    </div>

    <div id="supportView" class="page-view">
        <div class="sub-header">
            <div class="sub-header-left"><button class="btn-back" onclick="switchView('homeView')">← Back</button><h3>🎧 24/7 VIP Support</h3></div>
        </div>
        <div class="info-card">
            <h4>👑 SONU KING Official Helpdesk</h4>
            <p>Client presentation ke liye yeh 24/7 WhatsApp, Telegram aur Live Chat support preview hai.</p>
            <div style="display:flex; gap:8px; margin-top:10px;">
                <button class="btn-sm" onclick="showToast('Opening WhatsApp Support (Demo)')">💬 WhatsApp</button>
                <button class="btn-sm" style="background:#38bdf8;" onclick="showToast('Opening Telegram Channel (Demo)')">✈️ Telegram</button>
            </div>
        </div>
        <div class="info-card">
            <h4>❓ Quick FAQ</h4>
            <p><strong>Q: Deposit & Withdrawal kaise hota hai?</strong><br>A: JazzCash, EasyPaisa, Raast aur Crypto ke zariye instant system (Demo mode mein dummy chips add hoti hain).</p>
        </div>
    </div>

    <div id="recordsView" class="page-view">
        <div class="sub-header">
            <div class="sub-header-left"><button class="btn-back" onclick="switchView('profileView')">← Back</button><h3>📋 My Records</h3></div>
        </div>
        <div class="info-card" id="recordsContainer"></div>
    </div>

    <!-- Preview Modal -->
    <div class="modal" id="previewModal">
        <div class="modal-content">
            <div id="modalIcon" style="font-size:44px; margin-bottom:8px;">🎰</div>
            <h3 id="modalTitle" style="color:var(--gold); margin-bottom:8px;">Game Preview</h3>
            <p style="font-size:13px; color:#cbd5e1; margin-bottom:14px;">Yeh <strong>SONU KING</strong> static UI card hai. Live khelne ke liye <strong>Fortune Garuda 500/1000, Chicken Road 2.0, Aviator, Dragon Tiger, ya Mines</strong> open karein!</p>
            <button class="action-btn" onclick="closeModal('previewModal')">Theek Hai</button>
        </div>
    </div>

    <!-- Points Draw / Withdraw Modal -->
    <div class="modal" id="actionModal">
        <div class="modal-content">
            <div style="font-size:40px; margin-bottom:6px;" id="actModalIco">🎯</div>
            <h3 id="actModalTitle" style="color:var(--gold); margin-bottom:8px;">Lucky Draw</h3>
            <p id="actModalBody" style="font-size:12px; color:#cbd5e1; margin-bottom:14px;"></p>
            <button class="action-btn" id="actModalBtn">Confirm</button>
            <button class="action-btn" style="background:#334155; color:#fff; margin-top:8px;" onclick="closeModal('actionModal')">Close</button>
        </div>
    </div>

    <!-- 5-Tab Bottom Nav -->
    <div class="bottom-nav">
        <div class="nav-item active" id="nav-homeView" onclick="switchView('homeView')"><span class="icon">🏠</span>Home</div>
        <div class="nav-item" id="nav-promoView" onclick="switchView('promoView')"><span class="nav-badge">9</span><span class="icon">🎁</span>Promo</div>
        <div class="nav-item" id="nav-depositView" onclick="switchView('depositView')"><span class="nav-badge">+7%</span><span class="icon">💳</span>Deposit</div>
        <div class="nav-item" id="nav-supportView" onclick="switchView('supportView')"><span class="icon">🎧</span>Support</div>
        <div class="nav-item" id="nav-profileView" onclick="switchView('profileView')"><span class="icon">👤</span>Profile</div>
    </div>

</div>

<script>
    const params = new URLSearchParams(window.location.search);
    const userId = params.get('id') || '492143617';
    const currency = params.get('currency') || 'PKR';
    document.querySelectorAll('.curr-label').forEach(el => el.innerText = currency);
    document.getElementById('profileId').innerText = userId;
    document.getElementById('refLinkText').innerText = `https://mirbhutto12.github.io/testing-repo/?id=${userId}&currency=${currency}`;

    let balance = 5000;
    let points = 120;
    let vipBets = 63892.98;
    const vipTarget = 350000;
    const recordsList = [
        { title: 'Welcome Demo Credit', time: 'Today', amt: '+5,000.00', win: true }
    ];

    function syncUI() {
        const formatted = balance.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
        document.getElementById('balance').innerText = formatted;
        document.getElementById('depBalMirror').innerText = formatted + ' ' + currency;
        document.getElementById('profBalMirror').innerText = formatted + ' ' + currency;
        document.getElementById('pointsBal').innerText = points.toFixed(2);
        document.getElementById('profPoints').innerText = points.toFixed(2);
        const pct = Math.min(100, (vipBets / vipTarget) * 100);
        document.getElementById('vipProgressFill').style.width = pct.toFixed(1) + '%';
        document.getElementById('vipBetText').innerText = `${vipBets.toLocaleString('en-US',{maximumFractionDigits:2})} / 350,000.00`;
    }

    function addRecord(title, amt, win) {
        recordsList.unshift({ title, time: new Date().toLocaleTimeString([], {hour:'2-digit', minute:'2-digit'}), amt, win });
        if (recordsList.length > 25) recordsList.pop();
    }

    function placeBetState(betAmt, gameName) {
        if (balance < betAmt) {
            showToast('Low balance! Deposit demo chips first.');
            return false;
        }
        balance -= betAmt;
        vipBets += betAmt;
        points += +(betAmt * 0.05).toFixed(2);
        syncUI();
        addRecord(`${gameName} Bet`, `-${betAmt.toLocaleString()}`, false);
        return true;
    }

    function creditWin(winAmt, gameName) {
        if (winAmt <= 0) return;
        balance += winAmt;
        syncUI();
        addRecord(`${gameName} Win`, `+${winAmt.toLocaleString()}`, true);
    }

    function showToast(msg) {
        const t = document.getElementById('toastMsg');
        t.innerText = msg;
        t.style.display = 'block';
        setTimeout(() => { t.style.display = 'none'; }, 2400);
    }

    function refreshBalance(el) {
        const icon = el.querySelector('.refresh-icon') || el;
        icon.classList.add('spin-once');
        setTimeout(() => icon.classList.remove('spin-once'), 500);
        syncUI();
        showToast('Balance refreshed!');
    }

    function copyText(txt, msg) {
        if (navigator.clipboard) navigator.clipboard.writeText(txt);
        showToast(msg);
    }

    function switchView(viewId) {
        document.querySelectorAll('.page-view').forEach(v => v.classList.remove('active'));
        document.getElementById(viewId).classList.add('active');
        document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
        const nav = document.getElementById('nav-' + viewId);
        if (nav) nav.classList.add('active');
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function toggleSearch() {
        document.getElementById('searchWrap').classList.toggle('open');
    }

    // Banner Slider
    let slideIndex = 0;
    function updateSlider() {
        document.getElementById('bannerSlides').style.transform = `translateX(-${slideIndex * 100}%)`;
        document.querySelectorAll('.dot').forEach((d, i) => d.classList.toggle('active', i === slideIndex));
    }
    function nextSlide() { slideIndex = (slideIndex + 1) % 3; updateSlider(); }
    function prevSlide() { slideIndex = (slideIndex + 2) % 3; updateSlider(); }
    function goToSlide(i) { slideIndex = i; updateSlider(); }
    setInterval(nextSlide, 4500);

    // Filter & Favorites
    let activeCat = 'all';
    function selectCategory(cat, btn) {
        activeCat = cat;
        document.querySelectorAll('.cat-tab').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        applyFilters();
    }
    function toggleFav(e, star) {
        e.stopPropagation();
        star.classList.toggle('active');
        applyFilters();
    }
    function applyFilters() {
        const q = document.getElementById('searchBox').value.trim().toLowerCase();
        document.querySelectorAll('.game-card').forEach(card => {
            const isFav = card.querySelector('.fav-star').classList.contains('active');
            const catMatch = activeCat === 'all' || (activeCat === 'fav' ? isFav : card.dataset.cat === activeCat);
            const nameMatch = card.dataset.name.includes(q);
            card.style.display = (catMatch && nameMatch) ? 'block' : 'none';
        });
    }

    // Deposit Logic
    let selectedPay = 'JazzCash';
    let selectedDepBonus = 782;
    function switchDepTab(tab, btn) {
        document.querySelectorAll('.dep-tab').forEach(t => t.classList.remove('active'));
        btn.classList.add('active');
        const grid = document.getElementById('payMethodsGrid');
        if (tab === 'crypto') {
            grid.innerHTML = `
                <div class="pay-card active" onclick="selectPayMethod(this, 'USDT TRC20')"><span class="pay-badge" style="background:#22c55e;color:#000;">₮</span> USDT (TRC20)</div>
                <div class="pay-card" onclick="selectPayMethod(this, 'USDT BEP20')"><span class="pay-badge" style="background:#f59e0b;color:#000;">₮</span> USDT (BEP20)</div>`;
            selectedPay = 'USDT TRC20';
        } else {
            grid.innerHTML = `
                <div class="pay-card active" onclick="selectPayMethod(this, 'JazzCash')"><span class="pay-badge" style="background:#ef4444;color:#fff;">JC</span> JazzCash</div>
                <div class="pay-card" onclick="selectPayMethod(this, 'JazzCash-Scan')"><span class="pay-badge" style="background:#dc2626;color:#fff;">QR</span> JazzCash-Scan</div>
                <div class="pay-card" onclick="selectPayMethod(this, 'EasyPaisa')"><span class="pay-badge" style="background:#22c55e;color:#000;">EP</span> EasyPaisa</div>
                <div class="pay-card" onclick="selectPayMethod(this, 'Easypaisa-Scan')"><span class="pay-badge" style="background:#16a34a;color:#fff;">QR</span> Easypaisa-Scan</div>
                <div class="pay-card" onclick="selectPayMethod(this, 'No Wallet (+3%)')"><span class="pay-badge" style="background:#2563eb;color:#fff;">N</span> No Wallet</div>
                <div class="pay-card" onclick="selectPayMethod(this, 'Raast Manual')"><span class="pay-badge" style="background:#f59e0b;color:#000;">🏛</span> Manual Raast</div>`;
            selectedPay = 'JazzCash';
        }
    }
    function selectPayMethod(el, name) {
        document.querySelectorAll('.pay-card').forEach(c => c.classList.remove('active'));
        el.classList.add('active');
        selectedPay = name;
    }
    function selectChannel(el) {
        document.querySelectorAll('.channel-box').forEach(c => c.classList.remove('active'));
        el.classList.add('active');
    }
    function pickDepAmt(amt, bonus, btn) {
        document.getElementById('depAmountInput').value = amt;
        selectedDepBonus = bonus;
        document.querySelectorAll('.amt-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
    }
    function submitDemoDeposit() {
        const amt = Math.max(100, parseInt(document.getElementById('depAmountInput').value || 0));
        const totalAdd = amt + selectedDepBonus;
        balance += totalAdd;
        syncUI();
        addRecord(`Demo Deposit (${selectedPay})`, `+${totalAdd.toLocaleString()}`, true);
        showToast(`✅ +${amt} + ${selectedDepBonus} Bonus Added!`);
    }

    // Countdown Timer
    let secsLeft = 13 * 3600 + 41 * 60 + 44;
    setInterval(() => {
        if (secsLeft > 0) secsLeft--;
        const h = String(Math.floor(secsLeft / 3600)).padStart(2,'0');
        const m = String(Math.floor((secsLeft % 3600) / 60)).padStart(2,'0');
        const s = String(secsLeft % 60).padStart(2,'0');
        document.getElementById('depCountdown').innerText = `⚡ LT ${h}:${m}:${s}`;
    }, 1000);

    // Modals & Records
    function openPreviewModal(title, icon) {
        document.getElementById('modalTitle').innerText = title;
        document.getElementById('modalIcon').innerText = icon;
        document.getElementById('previewModal').style.display = 'flex';
    }
    function closeModal(id) { document.getElementById(id).style.display = 'none'; }

    function claimBonus(amt, label) {
        balance += amt;
        syncUI();
        addRecord(label, `+${amt}`, true);
        showToast(`🎁 +${amt} ${currency} Claimed!`);
    }

    function resetBalance() {
        balance = 5000;
        syncUI();
        showToast('Balance reset to 5,000 PKR');
    }

    function openRecords() {
        const box = document.getElementById('recordsContainer');
        box.innerHTML = recordsList.map(r => `
            <div class="rec-item">
                <div><strong>${r.title}</strong><div style="font-size:10px;color:#94a3b8;">${r.time}</div></div>
                <strong style="color:${r.win ? '#22c55e' : '#f87171'};">${r.amt} ${currency}</strong>
            </div>`).join('');
        switchView('recordsView');
    }

    function openPointsDraw() {
        document.getElementById('actModalIco').innerText = '🎡';
        document.getElementById('actModalTitle').innerText = 'Points Lucky Draw';
        document.getElementById('actModalBody').innerText = `Aap ke paas ${points.toFixed(0)} Points hain. 50 Points spend karke random PKR Bonus jeetein!`;
        const btn = document.getElementById('actModalBtn');
        btn.innerText = 'Spin Draw (50 Pts)';
        btn.onclick = () => {
            if (points < 50) return showToast('Need 50 Points! Play games first.');
            points -= 50;
            const prizes = [100, 250, 500, 1000];
            const won = prizes[Math.floor(Math.random() * prizes.length)];
            balance += won;
            syncUI();
            addRecord('Points Lucky Draw', `+${won}`, true);
            closeModal('actionModal');
            showToast(`🎉 Lucky Draw Won +${won} ${currency}!`);
        };
        document.getElementById('actionModal').style.display = 'flex';
    }

    function openWithdrawModal() {
        document.getElementById('actModalIco').innerText = '🏦';
        document.getElementById('actModalTitle').innerText = 'Withdraw (Demo UI)';
        document.getElementById('actModalBody').innerText = 'Linked Account: JazzCash (0300-XXXXXXX). Demo mode mein test withdrawal 500 PKR subtract karega.';
        const btn = document.getElementById('actModalBtn');
        btn.innerText = 'Test Withdraw 500 PKR';
        btn.onclick = () => {
            if (balance < 500) return showToast('Low balance for 500 PKR test!');
            balance -= 500;
            syncUI();
            addRecord('Demo Withdraw (JazzCash)', '-500', false);
            closeModal('actionModal');
            showToast('✅ Demo Withdrawal Submitted!');
        };
        document.getElementById('actionModal').style.display = 'flex';
    }

    // Shared Bet Selector
    const gameBets = { garuda: 100, chicken: 100, aviator: 100, dt: 100, mines: 100 };
    function setGameBet(game, amt, btn) {
        gameBets[game] = amt;
        btn.parentElement.querySelectorAll('.chip-btn').forEach(b => b.classList.remove('selected'));
        btn.classList.add('selected');
        if (game === 'garuda') updateGarudaCost();
        if (game === 'chicken') document.getElementById('chStartBtn').innerText = `🐔 Start Road (Bet ${amt})`;
        if (game === 'aviator') document.getElementById('avStatus').innerText = `Ready (Bet: ${amt})`;
        if (game === 'mines') document.getElementById('minesStartBtn').innerText = `💎 Start Round (${amt})`;
    }

    function openPlayableGame(viewId) {
        if (viewId === 'minesView') renderMinesBoard(false);
        if (viewId === 'chickenView') renderChickenLane();
        switchView(viewId);
    }

    // ================= FORTUNE GARUDA 500 / 1000 =================
    let garudaEdition = 1000;
    let garudaExtra = 1;
    let garudaSpinning = false;
    const garudaSyms = [
        { icon: '🦅', pay: 5 }, { icon: '👑', pay: 3 }, { icon: '💎', pay: 2 },
        { icon: '🔴', pay: 1.5 }, { icon: '🔵', pay: 1.2 }, { icon: '🟢', pay: 1 }, { icon: '🅰️', pay: 0.8 }
    ];

    function openGaruda(edition) {
        garudaEdition = edition;
        document.getElementById('garudaTitle').innerText = `🦅 Fortune Garuda ${edition}`;
        updateGarudaCost();
        switchView('garudaView');
    }
    function setGarudaExtra(mult, btn) {
        garudaExtra = mult;
        document.querySelectorAll('.ex-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        updateGarudaCost();
    }
    function updateGarudaCost() {
        const cost = Math.round(gameBets.garuda * garudaExtra);
        document.getElementById('garudaCostText').innerText = `Cost: ${cost} ${currency}`;
    }

    function spinGaruda() {
        if (garudaSpinning) return;
        const baseBet = gameBets.garuda;
        const cost = Math.round(baseBet * garudaExtra);
        if (!placeBetState(cost, `Garuda ${garudaEdition}`)) return;

        garudaSpinning = true;
        document.getElementById('garudaSpinBtn').disabled = true;
        document.getElementById('garudaStatus').innerText = 'Spinning Reels...';

        const cells = document.querySelectorAll('#garudaMainGrid .g-cell');
        cells.forEach(c => c.classList.remove('win'));

        let ticks = 0;
        const anim = setInterval(() => {
            cells.forEach(c => { c.innerText = garudaSyms[Math.floor(Math.random() * garudaSyms.length)].icon; });
            ticks++;
            if (ticks >= 10) {
                clearInterval(anim);
                finishGarudaSpin(baseBet, cells);
            }
        }, 75);
    }

    function finishGarudaSpin(baseBet, cells) {
        const grid = Array.from({length: 9}, () => garudaSyms[Math.floor(Math.random() * garudaSyms.length)]);
        if (Math.random() < 0.48) {
            const sym = garudaSyms[Math.floor(Math.random() * 5)];
            grid[3] = sym; grid[4] = sym; grid[5] = sym;
        }
        grid.forEach((s, i) => cells[i].innerText = s.icon);

        let multPool = garudaEdition === 1000 ? [1,2,3,5,10,25,50,100,1000] : [1,2,3,5,10,25,50,100,500];
        if (garudaExtra === 1.5) multPool = multPool.filter(m => m >= 3);
        if (garudaExtra === 8) multPool = multPool.filter(m => m >= 15);
        const topM = multPool[Math.floor(Math.random() * multPool.length)];
        const centerM = multPool[Math.floor(Math.random() * multPool.length)];
        const botM = Math.random() < 0.3 ? 'ExNudge' : multPool[Math.floor(Math.random() * multPool.length)] + 'x';

        const spec = document.querySelectorAll('#garudaSpecialReel .g-mult-cell');
        spec[0].innerText = topM + 'x';
        spec[1].innerText = centerM + 'x';
        spec[2].innerText = botM;

        const lines = [[0,1,2],[3,4,5],[6,7,8],[0,4,8],[2,4,6]];
        let baseWin = 0;
        lines.forEach(line => {
            if (grid[line[0]].icon === grid[line[1]].icon && grid[line[1]].icon === grid[line[2]].icon) {
                baseWin += baseBet * grid[line[0]].pay;
                line.forEach(idx => cells[idx].classList.add('win'));
            }
        });

        const totalWin = Math.round(baseWin * centerM);
        if (totalWin > 0) {
            creditWin(totalWin, `Garuda ${garudaEdition}`);
            document.getElementById('garudaStatus').innerText = `🎉 WON ${totalWin} (${centerM}x)!`;
            showToast(`🦅 Garuda Win +${totalWin} ${currency}!`);
        } else {
            document.getElementById('garudaStatus').innerText = 'No line match. Spin again!';
        }
        garudaSpinning = false;
        document.getElementById('garudaSpinBtn').disabled = false;
    }

    // ================= CHICKEN ROAD 2.0 =================
    const chMults = [1.25, 1.65, 2.20, 3.10, 4.80, 8.00];
    let chActive = false, chStep = 0, chTrap = -1;
    function renderChickenLane() {
        const lane = document.getElementById('chickenLane');
        lane.innerHTML = chMults.map((m, i) => `
            <div class="road-step ${i < chStep ? 'passed' : (i === chStep && chActive ? 'current' : '')}" id="chStep-${i}">
                <span style="font-size:20px;">${i < chStep ? '🍗' : '🥚'}</span>
                <span>${m}x</span>
            </div>`).join('');
    }
    function startChicken() {
        const bet = gameBets.chicken;
        if (!placeBetState(bet, 'Chicken Road 2.0')) return;
        chActive = true; chStep = 0;
        chTrap = Math.floor(Math.random() * 6);
        renderChickenLane();
        document.getElementById('chStepText').innerText = '0 / 6';
        document.getElementById('chWinText').innerText = bet;
        document.getElementById('chStartBtn').style.display = 'none';
        document.getElementById('chPlayBtns').style.display = 'flex';
    }
    function stepChicken() {
        if (!chActive) return;
        if (chStep === chTrap) {
            const tile = document.getElementById(`chStep-${chStep}`);
            tile.className = 'road-step boom';
            tile.innerHTML = '<span style="font-size:20px;">🔥</span><span>CRASH</span>';
            chActive = false;
            showToast('🔥 Oops! Chicken got toasted.');
            document.getElementById('chPlayBtns').style.display = 'none';
            document.getElementById('chStartBtn').style.display = 'block';
            return;
        }
        chStep++;
        const winVal = Math.round(gameBets.chicken * chMults[chStep - 1]);
        document.getElementById('chStepText').innerText = `${chStep} / 6`;
        document.getElementById('chWinText').innerText = winVal;
        renderChickenLane();
        if (chStep === 6) cashChicken();
    }
    function cashChicken() {
        if (!chActive || chStep === 0) return showToast('Take at least 1 step first!');
        chActive = false;
        const winVal = Math.round(gameBets.chicken * chMults[chStep - 1]);
        creditWin(winVal, 'Chicken Road 2.0');
        showToast(`🐔 Cashed Out +${winVal} ${currency}!`);
        document.getElementById('chPlayBtns').style.display = 'none';
        document.getElementById('chStartBtn').style.display = 'block';
    }

    // ================= AVIATOR =================
    let avTimer = null, avMult = 1.00, avCrashAt = 2.0, avFlying = false;
    function startAviator() {
        const bet = gameBets.aviator;
        if (!placeBetState(bet, 'Aviator')) return;
        avFlying = true; avMult = 1.00;
        avCrashAt = +(1.20 + Math.random() * 4.5).toFixed(2);
        document.getElementById('avStartBtn').style.display = 'none';
        document.getElementById('avCashBtn').style.display = 'block';
        document.getElementById('avMult').style.color = '#fff';
        document.getElementById('avStatus').innerText = 'Flying... Tap Cash Out!';
        avTimer = setInterval(() => {
            avMult = +(avMult + 0.03).toFixed(2);
            document.getElementById('avMult').innerText = avMult.toFixed(2) + 'x';
            if (avMult >= avCrashAt) {
                clearInterval(avTimer); avFlying = false;
                document.getElementById('avMult').style.color = '#ef4444';
                document.getElementById('avStatus').innerText = `💥 Flew Away at ${avCrashAt.toFixed(2)}x`;
                document.getElementById('avCashBtn').style.display = 'none';
                document.getElementById('avStartBtn').style.display = 'block';
            }
        }, 70);
    }
    function cashoutAviator() {
        if (!avFlying) return;
        clearInterval(avTimer); avFlying = false;
        const win = Math.floor(gameBets.aviator * avMult);
        creditWin(win, 'Aviator');
        document.getElementById('avMult').style.color = '#22c55e';
        document.getElementById('avStatus').innerText = `✅ Won ${win} ${currency}`;
        showToast(`✈️ Aviator Won +${win} ${currency}!`);
        document.getElementById('avCashBtn').style.display = 'none';
        document.getElementById('avStartBtn').style.display = 'block';
    }
    function exitAviator() { clearInterval(avTimer); avFlying = false; switchView('homeView'); }

    // ================= DRAGON TIGER =================
    function playDT(pick) {
        const bet = gameBets.dt;
        if (!placeBetState(bet, 'Dragon Tiger')) return;
        const ranks = ['2','3','4','5','6','7','8','9','10','J','Q','K','A'];
        const dIdx = Math.floor(Math.random() * 13), tIdx = Math.floor(Math.random() * 13);
        document.getElementById('dragonCard').innerText = ranks[dIdx];
        document.getElementById('tigerCard').innerText = ranks[tIdx];
        const winner = dIdx > tIdx ? 'dragon' : (tIdx > dIdx ? 'tiger' : 'tie');
        if (pick === winner) {
            const win = winner === 'tie' ? bet * 8 : bet * 2;
            creditWin(win, 'Dragon Tiger');
            document.getElementById('dtResult').innerText = `🎉 ${winner.toUpperCase()} WINS! +${win} ${currency}`;
            showToast(`🐉 Won +${win} ${currency}!`);
        } else {
            document.getElementById('dtResult').innerText = `${winner.toUpperCase()} Wins! Try again.`;
        }
    }

    // ================= MINES =================
    let minesActive = false, mineBombs = [], minesWin = 0;
    function renderMinesBoard(clickable) {
        const grid = document.getElementById('minesGrid');
        grid.innerHTML = '';
        for (let i = 0; i < 25; i++) {
            const tile = document.createElement('div');
            tile.className = 'mine-tile';
            tile.innerText = '❓';
            if (clickable) tile.onclick = () => clickMineTile(i, tile);
            grid.appendChild(tile);
        }
    }
    function startMines() {
        const bet = gameBets.mines;
        if (!placeBetState(bet, 'Mines Pro')) return;
        minesActive = true; minesWin = bet; mineBombs = [];
        while (mineBombs.length < 3) {
            const r = Math.floor(Math.random() * 25);
            if (!mineBombs.includes(r)) mineBombs.push(r);
        }
        renderMinesBoard(true);
        document.getElementById('minesMult').innerText = `Win: ${minesWin}`;
        document.getElementById('minesStartBtn').style.display = 'none';
        document.getElementById('minesCashBtn').style.display = 'block';
    }
    function clickMineTile(idx, tile) {
        if (!minesActive || tile.classList.contains('safe')) return;
        if (mineBombs.includes(idx)) {
            tile.classList.add('boom'); tile.innerText = '💣'; minesActive = false;
            showToast('💥 Boom! Mine hit.');
            document.getElementById('minesCashBtn').style.display = 'none';
            document.getElementById('minesStartBtn').style.display = 'block';
        } else {
            tile.classList.add('safe'); tile.innerText = '💎';
            minesWin = Math.floor(minesWin * 1.25);
            document.getElementById('minesMult').innerText = `Win: ${minesWin}`;
        }
    }
    function cashoutMines() {
        if (!minesActive) return;
        minesActive = false;
        creditWin(minesWin, 'Mines Pro');
        showToast(`💎 Cashed out +${minesWin} ${currency}!`);
        document.getElementById('minesCashBtn').style.display = 'none';
        document.getElementById('minesStartBtn').style.display = 'block';
    }

    syncUI();
</script>
</body>
</html>