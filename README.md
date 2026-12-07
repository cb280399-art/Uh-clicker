<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Uh Clicker</title>
<style>
  :root {
    --bg: #0f172a;
    --panel: #1e293b;
    --panel-light: #334155;
    --text: #f8fafc;
    --muted: #94a3b8;
    --accent: #38bdf8;
    --gold: #fbbf24;
    --apple: #f43f5e;
    --purple: #a855f7;
    --green: #22c55e;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', system-ui, sans-serif; user-select: none; }
  body {
    background: var(--bg);
    color: var(--text);
    height: 100vh;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    transition: background 0.6s ease;
  }

  /* Custom Themes from GA Shop */
  body.theme-neon { --bg: #090d16; --panel: #111827; --accent: #00f5d4; }
  body.theme-sunset { --bg: #2a0819; --panel: #3f1027; --accent: #fb7185; }
  body.theme-matrix { --bg: #031206; --panel: #08240e; --accent: #4ade80; }

  /* Top Bar */
  .top-bar {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    padding: 12px 18px;
    z-index: 10;
    gap: 10px;
  }
  .top-left, .top-center, .top-right { display: flex; flex-direction: column; gap: 8px; }
  .top-center { align-items: center; }
  .top-right { align-items: flex-end; }

  .pill {
    background: var(--panel);
    border: 1px solid rgba(255,255,255,0.12);
    padding: 8px 14px;
    border-radius: 12px;
    display: flex;
    align-items: center;
    gap: 8px;
    font-weight: 700;
    box-shadow: 0 4px 12px rgba(0,0,0,0.3);
  }
  .pill.gold { border-color: var(--gold); color: var(--gold); }
  .pill.purple { border-color: var(--purple); color: #e9d5ff; }
  .pill.clickable { cursor: pointer; transition: transform 0.15s, box-shadow 0.15s; }
  .pill.clickable:hover { transform: scale(1.04); }
  .pill.ready {
    animation: pulseGlow 1.2s infinite alternate;
    background: linear-gradient(135deg, #581c87, #3b0764);
    border-color: #f0abfc;
    color: #fff;
  }
  .pill.um-ready {
    animation: pulseGold 1.2s infinite alternate;
    background: linear-gradient(135deg, #9f1239, #881337);
    border-color: #fda4af;
    color: #fff;
  }

  @keyframes pulseGlow {
    from { box-shadow: 0 0 8px #c084fc; }
    to { box-shadow: 0 0 22px #f0abfc; }
  }
  @keyframes pulseGold {
    from { box-shadow: 0 0 8px #fb7185; }
    to { box-shadow: 0 0 22px #fde047; }
  }

  .lifetime-box {
    font-size: 1.05rem;
    font-weight: 800;
    color: var(--accent);
    background: rgba(15, 23, 42, 0.75);
    padding: 6px 12px;
    border-radius: 10px;
    border: 1px solid rgba(56, 189, 248, 0.3);
  }

  .btn-small {
    background: var(--panel-light);
    color: var(--text);
    border: 1px solid rgba(255,255,255,0.15);
    padding: 6px 12px;
    border-radius: 8px;
    font-weight: 700;
    cursor: pointer;
    font-size: 0.85rem;
  }
  .btn-small:hover { filter: brightness(1.15); }

  /* Main Layout */
  .main-grid {
    flex: 1;
    display: grid;
    grid-template-columns: 1fr 370px;
    gap: 16px;
    padding: 0 18px 18px 18px;
    overflow: hidden;
  }

  /* Center Click Zone */
  .click-zone {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
    background: rgba(30, 41, 59, 0.45);
    border-radius: 20px;
    border: 1px solid rgba(255,255,255,0.08);
    padding: 20px;
  }
  .world-badge {
    font-size: 0.9rem;
    text-transform: uppercase;
    letter-spacing: 1.5px;
    color: var(--muted);
    margin-bottom: 6px;
    font-weight: 700;
  }
  .score-display {
    font-size: 2.6rem;
    font-weight: 900;
    margin-bottom: 4px;
    text-align: center;
  }
  .sub-stats {
    color: var(--muted);
    font-size: 0.95rem;
    margin-bottom: 24px;
    display: flex;
    gap: 16px;
  }

  #mainBtn {
    width: 190px;
    height: 190px;
    border-radius: 50%;
    border: 6px solid var(--accent);
    background: radial-gradient(circle at 30% 30%, #334155, #0f172a);
    color: #fff;
    font-size: 2.6rem;
    font-weight: 900;
    cursor: pointer;
    box-shadow: 0 12px 30px rgba(0,0,0,0.5), inset 0 0 20px rgba(56,189,248,0.25);
    transition: transform 0.06s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 10px;
  }
  #mainBtn:active { transform: scale(0.93); }
  #mainBtn.golden-state {
    border-color: var(--gold);
    background: radial-gradient(circle at 30% 30%, #fde047, #b45309);
    color: #1e1b4b;
    box-shadow: 0 0 35px rgba(251, 191, 36, 0.8);
  }
  #mainBtn.shape-square { border-radius: 24px; }
  #mainBtn.shape-diamond { border-radius: 24px; transform: rotate(45deg); }
  #mainBtn.shape-diamond span { transform: rotate(-45deg); display: inline-block; }
  #mainBtn.shape-diamond:active { transform: rotate(45deg) scale(0.93); }

  .progress-wrap {
    width: 80%;
    max-width: 360px;
    margin-top: 24px;
  }
  .progress-label {
    display: flex;
    justify-content: space-between;
    font-size: 0.8rem;
    color: var(--muted);
    margin-bottom: 4px;
  }
  .progress-bar {
    width: 100%;
    height: 10px;
    background: #0f172a;
    border-radius: 999px;
    overflow: hidden;
    border: 1px solid rgba(255,255,255,0.1);
  }
  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #f59e0b, #fde047);
    width: 0%;
    transition: width 0.15s linear;
  }

  /* Bottom Bar inside Click Zone */
  .bottom-controls {
    position: absolute;
    bottom: 14px;
    left: 14px;
    right: 14px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  /* Right Shop Panel */
  .shop-panel {
    background: var(--panel);
    border-radius: 20px;
    border: 1px solid rgba(255,255,255,0.1);
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }
  .shop-tabs {
    display: flex;
    border-bottom: 1px solid rgba(255,255,255,0.1);
  }
  .tab-btn {
    flex: 1;
    padding: 12px 6px;
    background: transparent;
    border: none;
    color: var(--muted);
    font-weight: 800;
    font-size: 0.85rem;
    cursor: pointer;
    border-bottom: 3px solid transparent;
  }
  .tab-btn.active { color: var(--text); border-bottom-color: var(--accent); background: rgba(255,255,255,0.04); }
  .tab-btn.gold-tab.active { color: var(--gold); border-bottom-color: var(--gold); }
  .tab-btn.apple-tab.active { color: var(--apple); border-bottom-color: var(--apple); }

  .shop-list {
    flex: 1;
    overflow-y: auto;
    padding: 12px;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .upgrade-card {
    background: rgba(15, 23, 42, 0.7);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 12px;
    padding: 10px 12px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    cursor: pointer;
    transition: background 0.15s, border-color 0.15s;
  }
  .upgrade-card:hover:not(.disabled) { background: rgba(51, 65, 85, 0.7); border-color: var(--accent); }
  .upgrade-card.disabled { opacity: 0.5; cursor: not-allowed; }
  .upg-info h4 { font-size: 0.95rem; margin-bottom: 2px; }
  .upg-info p { font-size: 0.78rem; color: var(--muted); }
  .upg-cost { text-align: right; }
  .upg-cost .price { font-weight: 800; font-size: 0.9rem; color: var(--accent); }
  .upg-cost.gold .price { color: var(--gold); }
  .upg-cost.apple .price { color: var(--apple); }
  .upg-cost .count { font-size: 0.75rem; color: var(--muted); }

  /* Floating Text */
  .float-num {
    position: fixed;
    pointer-events: none;
    font-weight: 900;
    font-size: 1.2rem;
    color: #fff;
    text-shadow: 0 2px 6px rgba(0,0,0,0.8);
    animation: floatUp 0.85s ease-out forwards;
    z-index: 999;
  }
  @keyframes floatUp {
    0% { opacity: 1; transform: translateY(0) scale(1); }
    100% { opacity: 0; transform: translateY(-65px) scale(1.2); }
  }

  /* Modals & Overlays */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.75);
    display: none;
    align-items: center;
    justify-content: center;
    z-index: 100;
    padding: 16px;
  }
  .modal-backdrop.open { display: flex; }
  .modal {
    background: var(--panel);
    border: 1px solid rgba(255,255,255,0.18);
    border-radius: 18px;
    padding: 20px;
    width: 100%;
    max-width: 440px;
    max-height: 85vh;
    overflow-y: auto;
    box-shadow: 0 20px 50px rgba(0,0,0,0.7);
  }
  .modal h2 { margin-bottom: 12px; font-size: 1.3rem; }
  .modal-actions { display: flex; gap: 10px; justify-content: flex-end; margin-top: 16px; }
  .btn-primary { background: var(--accent); color: #0f172a; border: none; padding: 8px 16px; border-radius: 8px; font-weight: 800; cursor: pointer; }
  .btn-danger { background: var(--apple); color: #fff; border: none; padding: 8px 16px; border-radius: 8px; font-weight: 800; cursor: pointer; }

  .preview-box {
    background: #0f172a;
    border: 2px dashed var(--apple);
    border-radius: 14px;
    padding: 20px;
    text-align: center;
    margin: 12px 0;
  }
  .preview-icon { font-size: 3rem; margin-bottom: 8px; }

  input[type="text"], input[type="number"] {
    width: 100%;
    padding: 10px;
    border-radius: 8px;
    border: 1px solid rgba(255,255,255,0.2);
    background: #0f172a;
    color: #fff;
    font-size: 1rem;
    margin-top: 6px;
  }

  /* Mod Menu Grid */
  .mod-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 10px; }
  .mod-btn {
    background: #0f172a;
    border: 1px solid #4ade80;
    color: #4ade80;
    padding: 8px;
    border-radius: 8px;
    font-weight: 700;
    font-size: 0.8rem;
    cursor: pointer;
  }
  .mod-btn:hover { background: #14532d; color: #fff; }

  /* Fullscreen Animations */
  #fxOverlay {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 500;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 3rem;
