<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Xylex Tweaks — Fortnite PC Optimization</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;500;600;700;800;900&family=Inter:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  --bg:#020805;--bg2:#040f08;--panel:#071510;--panel2:#0a1c12;
  --border:rgba(0,255,100,0.1);--border-glow:rgba(0,255,100,0.25);
  --g1:#00ff64;--g2:#00c44f;--g3:#009938;
  --teal:#00e5ff;--teal2:#00b8d4;
  --text:#a8c4b0;--text-dim:#4a6650;--white:#e8f5ec;
}
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font-family:'Inter',sans-serif;font-size:14px;line-height:1.6;overflow-x:hidden;cursor:none}
a{color:inherit;text-decoration:none}

/* CURSOR */
#cursor-dot{position:fixed;width:8px;height:8px;background:var(--g1);border-radius:50%;pointer-events:none;z-index:99999;transform:translate(-50%,-50%);box-shadow:0 0 12px var(--g1),0 0 24px rgba(0,255,100,0.5);transition:width .15s,height .15s,background .15s}
#cursor-ring{position:fixed;width:28px;height:28px;border:1.5px solid rgba(0,255,100,0.5);border-radius:50%;pointer-events:none;z-index:99998;transform:translate(-50%,-50%);transition:width .2s,height .2s,border-color .2s}
#trail-canvas{position:fixed;inset:0;pointer-events:none;z-index:9999}
#vfx-canvas{position:absolute;inset:0;pointer-events:none;z-index:1}

/* BACKGROUND */
.grid-bg{position:fixed;inset:0;background-image:linear-gradient(rgba(0,255,100,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,255,100,0.03) 1px,transparent 1px);background-size:48px 48px;pointer-events:none;z-index:0}
.grid-bg::after{content:'';position:absolute;inset:0;background:radial-gradient(ellipse 70% 60% at 50% 0%,rgba(0,255,100,0.04) 0%,transparent 70%)}
.scanlines{position:fixed;inset:0;background:repeating-linear-gradient(0deg,transparent,transparent 2px,rgba(0,0,0,0.07) 2px,rgba(0,0,0,0.07) 4px);pointer-events:none;z-index:1}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:1000;display:flex;align-items:center;justify-content:space-between;padding:0 48px;height:60px;background:rgba(2,8,5,0.88);backdrop-filter:blur(20px);border-bottom:1px solid var(--border)}
.nav-logo{font-family:'Orbitron',sans-serif;font-size:16px;font-weight:800;color:var(--g1);letter-spacing:3px;text-transform:uppercase;text-shadow:0 0 20px rgba(0,255,100,0.6);display:flex;align-items:center;gap:10px}
.logo-dot{width:8px;height:8px;background:var(--g1);border-radius:50%;box-shadow:0 0 10px var(--g1);animation:pulse-dot 2s ease-in-out infinite}
@keyframes pulse-dot{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.5;transform:scale(.7)}}
.nav-links{display:flex;gap:32px;list-style:none}
.nav-links a{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--text-dim);letter-spacing:2px;text-transform:uppercase;transition:color .2s;position:relative}
.nav-links a::after{content:'';position:absolute;bottom:-4px;left:0;right:0;height:1px;background:var(--g1);transform:scaleX(0);transition:transform .2s;box-shadow:0 0 8px var(--g1)}
.nav-links a:hover{color:var(--g1)}.nav-links a:hover::after{transform:scaleX(1)}
.nav-badge{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--bg);background:var(--g1);padding:5px 14px;border-radius:2px;letter-spacing:1px;font-weight:600;text-transform:uppercase;box-shadow:0 0 16px rgba(0,255,100,0.4);transition:box-shadow .2s;cursor:none}
.nav-badge:hover{box-shadow:0 0 28px rgba(0,255,100,0.7)}

/* ═══════════ HERO ═══════════ */
.hero{position:relative;z-index:2;min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:100px 24px 80px;overflow:hidden}

/* orbiting rings */
.ring{position:absolute;border-radius:50%;border:1px solid;pointer-events:none}
.ring-1{width:500px;height:500px;border-color:rgba(0,255,100,0.07);animation:spin-cw 20s linear infinite}
.ring-2{width:700px;height:700px;border-color:rgba(0,229,255,0.05);animation:spin-ccw 28s linear infinite}
.ring-3{width:900px;height:900px;border-color:rgba(0,255,100,0.04);animation:spin-cw 40s linear infinite}
.ring-4{width:1100px;height:1100px;border-color:rgba(0,229,255,0.03);animation:spin-ccw 55s linear infinite}
@keyframes spin-cw{to{transform:rotate(360deg)}}
@keyframes spin-ccw{to{transform:rotate(-360deg)}}

/* ring tick marks */
.ring::before{content:'';position:absolute;top:-3px;left:50%;width:6px;height:6px;background:var(--g1);border-radius:50%;transform:translateX(-50%);box-shadow:0 0 10px var(--g1),0 0 20px var(--g1)}

/* central glow burst */
.hero-glow-core{position:absolute;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(0,255,100,0.12) 0%,rgba(0,229,255,0.04) 40%,transparent 70%);pointer-events:none;animation:breathe 4s ease-in-out infinite}
@keyframes breathe{0%,100%{transform:scale(1);opacity:1}50%{transform:scale(1.15);opacity:.7}}

/* hero badge */
.hero-tag{font-family:'JetBrains Mono',monospace;font-size:11px;letter-spacing:3px;text-transform:uppercase;color:var(--g2);border:1px solid rgba(0,196,79,0.3);padding:6px 18px;border-radius:2px;margin-bottom:32px;background:rgba(0,196,79,0.06);display:inline-block;position:relative;z-index:3;animation:fadein-up .8s ease both}
@keyframes fadein-up{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}

/* ═══ TITLE ANIMATION ═══ */
.hero-title{font-family:'Orbitron',sans-serif;font-size:clamp(48px,10vw,108px);font-weight:900;line-height:.95;letter-spacing:-2px;margin-bottom:8px;position:relative;z-index:3}

/* XYLEX word — glitch + scanline reveal + neon */
.title-xylex{display:block;color:var(--g1);position:relative;animation:title-appear .6s ease .3s both}
@keyframes title-appear{from{opacity:0;transform:translateY(-20px) skewX(-5deg)}to{opacity:1;transform:none}}

.title-xylex .char{display:inline-block;animation:char-drop .5s ease both}
.title-xylex .char:nth-child(1){animation-delay:.4s}
.title-xylex .char:nth-child(2){animation-delay:.5s}
.title-xylex .char:nth-child(3){animation-delay:.6s}
.title-xylex .char:nth-child(4){animation-delay:.7s}
.title-xylex .char:nth-child(5){animation-delay:.8s}
@keyframes char-drop{0%{opacity:0;transform:translateY(-40px) scaleY(1.4);filter:blur(8px)}60%{opacity:1;transform:translateY(4px) scaleY(.95)}100%{transform:none;filter:none}}

/* glitch layers */
.title-xylex::before,.title-xylex::after{content:'XYLEX';position:absolute;top:0;left:0;right:0;font-family:'Orbitron',sans-serif;font-size:inherit;font-weight:900;pointer-events:none}
.title-xylex::before{color:var(--teal);animation:glitch-1 4s infinite;clip-path:polygon(0 20%,100% 20%,100% 35%,0 35%)}
.title-xylex::after{color:#ff003c;animation:glitch-2 4s infinite;clip-path:polygon(0 60%,100% 60%,100% 75%,0 75%)}
@keyframes glitch-1{0%,90%,100%{transform:none;opacity:0}91%{transform:translateX(-4px);opacity:.7}92%{transform:translateX(4px);opacity:.5}93%{transform:translateX(-2px);opacity:.8}94%,100%{transform:none;opacity:0}}
@keyframes glitch-2{0%,88%,100%{transform:none;opacity:0}89%{transform:translateX(4px);opacity:.6}90%{transform:translateX(-4px);opacity:.4}91%{transform:none;opacity:0}}

/* neon glow pulse on XYLEX */
.title-xylex{text-shadow:0 0 20px rgba(0,255,100,0.8),0 0 60px rgba(0,255,100,0.4),0 0 120px rgba(0,255,100,0.15);animation:title-appear .6s ease .3s both,neon-breathe 3s ease-in-out 1.5s infinite}
@keyframes neon-breathe{0%,100%{text-shadow:0 0 20px rgba(0,255,100,0.8),0 0 60px rgba(0,255,100,0.4),0 0 120px rgba(0,255,100,0.15)}50%{text-shadow:0 0 40px rgba(0,255,100,1),0 0 80px rgba(0,255,100,0.6),0 0 160px rgba(0,255,100,0.25),0 0 240px rgba(0,229,255,0.1)}}

/* TWEAKS word */
.title-tweaks{display:block;color:var(--white);letter-spacing:8px;animation:tweaks-appear .7s ease .9s both;position:relative}
@keyframes tweaks-appear{from{opacity:0;letter-spacing:32px;filter:blur(12px)}to{opacity:1;letter-spacing:8px;filter:none}}

/* underscore blink */
.title-cursor{display:inline-block;color:var(--g1);animation:blink .9s step-end infinite;margin-left:4px}
@keyframes blink{0%,100%{opacity:1}50%{opacity:0}}

/* scan line sweep on title */
.title-scanwipe{position:absolute;inset:0;background:linear-gradient(to bottom,transparent 0%,rgba(0,255,100,0.08) 50%,transparent 100%);height:60px;animation:scan-wipe 3s ease 1s both}
@keyframes scan-wipe{from{top:-60px;opacity:1}to{top:120%;opacity:0}}

.hero-sub{font-size:15px;color:var(--text-dim);max-width:480px;margin:24px auto 40px;font-weight:300;line-height:1.8;position:relative;z-index:3;animation:fadein-up .8s ease 1.2s both}
.hero-sub span{color:var(--g2);font-weight:500}

.hero-ctas{display:flex;gap:14px;flex-wrap:wrap;justify-content:center;margin-bottom:56px;position:relative;z-index:3;animation:fadein-up .8s ease 1.4s both}
.btn-primary{font-family:'JetBrains Mono',monospace;font-size:12px;font-weight:600;letter-spacing:2px;text-transform:uppercase;background:var(--g1);color:#020805;padding:14px 32px;border-radius:3px;border:none;box-shadow:0 0 24px rgba(0,255,100,0.4),inset 0 1px 0 rgba(255,255,255,0.2);cursor:none;transition:box-shadow .2s,transform .1s;position:relative;overflow:hidden}
.btn-primary::before{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(255,255,255,0.1) 0%,transparent 60%)}
.btn-primary:hover{box-shadow:0 0 40px rgba(0,255,100,0.7),inset 0 1px 0 rgba(255,255,255,0.2);transform:translateY(-1px)}
.btn-secondary{font-family:'JetBrains Mono',monospace;font-size:12px;font-weight:500;letter-spacing:2px;text-transform:uppercase;background:transparent;color:var(--g2);padding:14px 32px;border-radius:3px;border:1px solid var(--border-glow);cursor:none;transition:background .2s,box-shadow .2s}
.btn-secondary:hover{background:rgba(0,255,100,0.05);box-shadow:0 0 20px rgba(0,255,100,0.15)}

.hero-stats{display:flex;gap:0;border:1px solid var(--border);border-radius:4px;overflow:hidden;background:var(--panel);position:relative;z-index:3;animation:fadein-up .8s ease 1.6s both}
.hstat{padding:16px 32px;text-align:center;border-right:1px solid var(--border);position:relative}
.hstat:last-child{border-right:none}
.hstat-num{font-family:'Orbitron',sans-serif;font-size:28px;font-weight:700;color:var(--g1);display:block;line-height:1;text-shadow:0 0 20px rgba(0,255,100,0.4)}
.hstat-lbl{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--text-dim);letter-spacing:1.5px;text-transform:uppercase;margin-top:4px;display:block}

/* floating energy orbs */
.orb{position:absolute;border-radius:50%;pointer-events:none;filter:blur(1px)}
.orb-1{width:6px;height:6px;background:var(--g1);box-shadow:0 0 12px var(--g1),0 0 24px rgba(0,255,100,0.5);animation:orb-float-1 7s ease-in-out infinite}
.orb-2{width:4px;height:4px;background:var(--teal);box-shadow:0 0 10px var(--teal);animation:orb-float-2 5s ease-in-out infinite}
.orb-3{width:5px;height:5px;background:var(--g2);box-shadow:0 0 10px var(--g2);animation:orb-float-3 9s ease-in-out infinite}
.orb-4{width:3px;height:3px;background:var(--teal);box-shadow:0 0 8px var(--teal);animation:orb-float-4 6s ease-in-out infinite}
.orb-5{width:5px;height:5px;background:var(--g1);box-shadow:0 0 12px var(--g1);animation:orb-float-5 8s ease-in-out infinite}
.orb-6{width:4px;height:4px;background:#ff003c;box-shadow:0 0 8px #ff003c;animation:orb-float-6 11s ease-in-out infinite}

@keyframes orb-float-1{0%{transform:translate(0,0)}25%{transform:translate(80px,-120px)}50%{transform:translate(-40px,-200px)}75%{transform:translate(120px,-80px)}100%{transform:translate(0,0)}}
@keyframes orb-float-2{0%{transform:translate(0,0)}33%{transform:translate(-100px,-80px)}66%{transform:translate(60px,-160px)}100%{transform:translate(0,0)}}
@keyframes orb-float-3{0%{transform:translate(0,0)}20%{transform:translate(140px,-60px)}60%{transform:translate(-80px,-180px)}100%{transform:translate(0,0)}}
@keyframes orb-float-4{0%{transform:translate(0,0)}40%{transform:translate(-120px,-100px)}70%{transform:translate(40px,-140px)}100%{transform:translate(0,0)}}
@keyframes orb-float-5{0%{transform:translate(0,0)}30%{transform:translate(100px,-140px)}65%{transform:translate(-60px,-80px)}100%{transform:translate(0,0)}}
@keyframes orb-float-6{0%{transform:translate(0,0)}45%{transform:translate(-80px,-200px)}80%{transform:translate(60px,-60px)}100%{transform:translate(0,0)}}

/* corner decorations */
.corner{position:absolute;width:60px;height:60px;pointer-events:none}
.corner-tl{top:80px;left:40px;border-top:2px solid rgba(0,255,100,0.4);border-left:2px solid rgba(0,255,100,0.4);animation:corner-pulse 3s ease-in-out infinite}
.corner-tr{top:80px;right:40px;border-top:2px solid rgba(0,229,255,0.4);border-right:2px solid rgba(0,229,255,0.4);animation:corner-pulse 3s ease-in-out infinite .5s}
.corner-bl{bottom:80px;left:40px;border-bottom:2px solid rgba(0,255,100,0.3);border-left:2px solid rgba(0,255,100,0.3);animation:corner-pulse 3s ease-in-out infinite 1s}
.corner-br{bottom:80px;right:40px;border-bottom:2px solid rgba(0,229,255,0.3);border-right:2px solid rgba(0,229,255,0.3);animation:corner-pulse 3s ease-in-out infinite 1.5s}
@keyframes corner-pulse{0%,100%{opacity:.4}50%{opacity:1}}
/* corner dots */
.corner::before,.corner::after{content:'';position:absolute;width:5px;height:5px;border-radius:50%;background:currentColor}
.corner-tl::before{top:-2px;left:-2px;color:var(--g1);box-shadow:0 0 8px var(--g1)}
.corner-tl::after{bottom:0;right:0;color:var(--g1);width:3px;height:3px}
.corner-tr::before{top:-2px;right:-2px;color:var(--teal);box-shadow:0 0 8px var(--teal)}
.corner-tr::after{bottom:0;left:0;color:var(--teal);width:3px;height:3px}
.corner-bl::before{bottom:-2px;left:-2px;color:var(--g2);box-shadow:0 0 8px var(--g2)}
.corner-br::before{bottom:-2px;right:-2px;color:var(--teal2);box-shadow:0 0 8px var(--teal2)}

/* side lines */
.side-line{position:absolute;pointer-events:none}
.side-line-l{left:80px;top:20%;bottom:20%;width:1px;background:linear-gradient(to bottom,transparent,rgba(0,255,100,0.2),transparent);animation:side-glow 4s ease-in-out infinite}
.side-line-r{right:80px;top:20%;bottom:20%;width:1px;background:linear-gradient(to bottom,transparent,rgba(0,229,255,0.15),transparent);animation:side-glow 4s ease-in-out infinite .8s}
@keyframes side-glow{0%,100%{opacity:.4}50%{opacity:1}}

/* data stream particles — canvas handles these */

/* scroll hint */
.scroll-hint{position:absolute;bottom:32px;left:50%;transform:translateX(-50%);display:flex;flex-direction:column;align-items:center;gap:6px;font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:2px;color:var(--text-dim);text-transform:uppercase;animation:fade-bounce 2.5s ease-in-out infinite}
@keyframes fade-bounce{0%,100%{opacity:.4;transform:translateX(-50%) translateY(0)}50%{opacity:1;transform:translateX(-50%) translateY(6px)}}
.scroll-line{width:1px;height:40px;background:linear-gradient(to bottom,var(--g1),transparent)}

/* ═══════════ REST OF PAGE ═══════════ */
section{position:relative;z-index:2;padding:80px 48px;max-width:1200px;margin:0 auto}
.section-label{display:flex;align-items:center;gap:14px;margin-bottom:48px}
.section-label::before,.section-label::after{content:'';flex:1;height:1px}
.section-label::before{background:linear-gradient(to right,transparent,var(--border))}
.section-label::after{background:linear-gradient(to left,transparent,var(--border))}
.section-label-text{font-family:'JetBrains Mono',monospace;font-size:11px;letter-spacing:3px;color:var(--g2);text-transform:uppercase;white-space:nowrap;display:flex;align-items:center;gap:8px}
.section-label-text::before{content:'//';color:var(--text-dim)}

.tweak-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(320px,1fr));gap:12px}
.tweak-card{background:var(--panel);border:1px solid var(--border);border-radius:4px;padding:20px 22px;position:relative;overflow:hidden;transition:border-color .25s,transform .2s,box-shadow .25s}
.tweak-card::before{content:'';position:absolute;top:0;left:0;width:2px;height:100%;background:var(--g1);box-shadow:0 0 12px var(--g1);opacity:0;transition:opacity .25s}
.tweak-card:hover{border-color:var(--border-glow);transform:translateY(-2px);box-shadow:0 8px 32px rgba(0,0,0,0.4),0 0 24px rgba(0,255,100,0.06)}
.tweak-card:hover::before{opacity:1}
.tweak-card::after{content:'';position:absolute;top:0;right:0;width:60px;height:60px;background:radial-gradient(circle at top right,rgba(0,255,100,0.06),transparent 70%);pointer-events:none}

.impact-chip{display:inline-flex;align-items:center;gap:5px;font-family:'JetBrains Mono',monospace;font-size:9px;font-weight:600;letter-spacing:1.5px;text-transform:uppercase;padding:3px 9px;border-radius:2px;margin-bottom:10px}
.chip-high{background:rgba(0,255,100,0.12);color:var(--g1);border:1px solid rgba(0,255,100,0.2)}
.chip-med{background:rgba(255,200,0,0.1);color:#ffc800;border:1px solid rgba(255,200,0,0.2)}
.chip-ping{background:rgba(0,229,255,0.1);color:var(--teal);border:1px solid rgba(0,229,255,0.2)}

.tc-title{font-family:'Orbitron',sans-serif;font-size:13px;font-weight:600;color:var(--white);margin-bottom:8px;letter-spacing:.5px}
.tc-desc{font-size:12.5px;color:var(--text-dim);line-height:1.55}
.tc-desc code{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--g2);background:rgba(0,196,79,0.08);padding:1px 5px;border-radius:2px}

.code-showcase{background:#010604;border:1px solid var(--border);border-radius:6px;overflow:hidden;margin-top:40px}
.code-topbar{display:flex;align-items:center;gap:10px;padding:12px 18px;border-bottom:1px solid var(--border);background:var(--panel)}
.dot-r{width:10px;height:10px;border-radius:50%;background:#ff5f57}
.dot-y{width:10px;height:10px;border-radius:50%;background:#febc2e}
.dot-g{width:10px;height:10px;border-radius:50%;background:var(--g2)}
.code-filename{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--text-dim);margin-left:8px;letter-spacing:1px}
.code-body-main{padding:24px 28px;font-family:'JetBrains Mono',monospace;font-size:12.5px;line-height:1.9;color:var(--text);overflow-x:auto;white-space:pre}
.code-body-main .cm{color:#3a5c40}.code-body-main .ck{color:var(--g2)}.code-body-main .cv{color:var(--g1);text-shadow:0 0 8px rgba(0,255,100,0.3)}.code-body-main .ln{color:#1e3325;margin-right:20px;user-select:none}

.settings-wrap{border:1px solid var(--border);border-radius:6px;overflow:hidden}
.settings-wrap table{width:100%;border-collapse:collapse}
.settings-wrap th{font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--text-dim);padding:10px 18px;text-align:left;background:var(--panel2);border-bottom:1px solid var(--border)}
.settings-wrap td{padding:11px 18px;font-size:13px;border-bottom:1px solid rgba(0,255,100,0.04);vertical-align:middle}
.settings-wrap tr:last-child td{border-bottom:none}.settings-wrap tr:hover td{background:rgba(0,255,100,0.025)}
.td-name{color:var(--white);font-weight:500}.td-val{font-family:'JetBrains Mono',monospace;font-size:12px}
.val-on{color:var(--g1)}.val-off{color:#ff4757}.val-mid{color:#ffc800}.td-note{color:var(--text-dim);font-size:12px}

.info-row{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:12px;margin-top:48px}
.info-card{background:var(--panel);border:1px solid var(--border);border-radius:4px;padding:22px 20px;text-align:center;transition:border-color .25s,box-shadow .25s}
.info-card:hover{border-color:var(--border-glow);box-shadow:0 0 24px rgba(0,255,100,0.07)}
.info-icon{font-size:28px;margin-bottom:12px;display:block}
.info-num{font-family:'Orbitron',sans-serif;font-size:32px;font-weight:800;color:var(--g1);display:block;line-height:1;text-shadow:0 0 20px rgba(0,255,100,0.35)}
.info-label{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--text-dim);letter-spacing:1.5px;text-transform:uppercase;margin-top:6px;display:block}

.note-block{display:flex;gap:14px;align-items:flex-start;background:rgba(0,229,255,0.04);border:1px solid rgba(0,229,255,0.15);border-radius:4px;padding:16px 18px;margin:20px 0}
.note-icon{font-size:18px;flex-shrink:0;margin-top:1px}
.note-text{font-size:13px;color:rgba(0,229,255,0.8);line-height:1.55}
.note-text strong{color:var(--teal)}
.warn-block{display:flex;gap:14px;align-items:flex-start;background:rgba(255,200,0,0.04);border:1px solid rgba(255,200,0,0.18);border-radius:4px;padding:16px 18px;margin:20px 0}
.warn-text{font-size:13px;color:rgba(255,200,0,0.8);line-height:1.55}
.warn-text strong{color:#ffc800}

footer{position:relative;z-index:2;border-top:1px solid var(--border);padding:32px 48px;display:flex;align-items:center;justify-content:space-between}
.footer-logo{font-family:'Orbitron',sans-serif;font-size:14px;font-weight:800;color:var(--g1);letter-spacing:3px;text-shadow:0 0 16px rgba(0,255,100,0.4)}
.footer-note{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--text-dim);letter-spacing:1px}

.section-divider{position:relative;z-index:2;max-width:1200px;margin:0 auto;padding:0 48px}
.divider-line{height:1px;background:linear-gradient(90deg,transparent,var(--border) 20%,var(--border) 80%,transparent)}

.checklist{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:8px}
.cl-item{display:flex;align-items:center;gap:10px;font-size:13px;color:var(--text);background:var(--panel);border:1px solid var(--border);border-radius:3px;padding:10px 14px;transition:border-color .2s}
.cl-item:hover{border-color:var(--border-glow)}
.cl-box{width:18px;height:18px;border:1.5px solid var(--g3);border-radius:3px;display:flex;align-items:center;justify-content:center;font-size:10px;color:var(--g1);flex-shrink:0;box-shadow:0 0 6px rgba(0,255,100,0.2)}

.tag-row{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
.tag{font-family:'JetBrains Mono',monospace;font-size:10px;padding:4px 10px;border:1px solid var(--border);border-radius:2px;color:var(--text-dim);letter-spacing:1px;transition:all .2s}
.tag:hover{color:var(--g1);border-color:var(--border-glow);background:rgba(0,255,100,0.05)}

@media(max-width:768px){nav{padding:0 20px}.nav-links{display:none}section{padding:60px 20px}footer{flex-direction:column;gap:12px;text-align:center}.checklist{grid-template-columns:1fr}}
</style>
</head>
<body>

<div class="grid-bg"></div>
<div class="scanlines"></div>
<div id="cursor-dot"></div>
<div id="cursor-ring"></div>
<canvas id="trail-canvas"></canvas>

<!-- NAV -->
<nav>
  <div class="nav-logo"><div class="logo-dot"></div>XYLEX TWEAKS</div>
  <ul class="nav-links">
    <li><a href="#tweaks">Tweaks</a></li>
    <li><a href="#ingame">In-Game</a></li>
    <li><a href="#network">Network</a></li>
    <li><a href="#config">Config</a></li>
  </ul>
  <a class="nav-badge" href="#tweaks">Get Started</a>
</nav>

<!-- ════════════════════ HERO ════════════════════ -->
<section class="hero" style="max-width:100%;padding-left:48px;padding-right:48px" id="home">
  <!-- VFX canvas for hero only -->
  <canvas id="vfx-canvas"></canvas>

  <!-- Orbiting rings -->
  <div class="ring ring-1"></div>
  <div class="ring ring-2"></div>
  <div class="ring ring-3"></div>
  <div class="ring ring-4"></div>

  <!-- Central glow -->
  <div class="hero-glow-core"></div>

  <!-- Corner decorations -->
  <div class="corner corner-tl"></div>
  <div class="corner corner-tr"></div>
  <div class="corner corner-bl"></div>
  <div class="corner corner-br"></div>

  <!-- Side lines -->
  <div class="side-line side-line-l"></div>
  <div class="side-line side-line-r"></div>

  <!-- Floating orbs -->
  <div class="orb orb-1" style="left:15%;top:30%"></div>
  <div class="orb orb-2" style="right:18%;top:25%"></div>
  <div class="orb orb-3" style="left:25%;top:65%"></div>
  <div class="orb orb-4" style="right:22%;top:60%"></div>
  <div class="orb orb-5" style="left:8%;top:50%"></div>
  <div class="orb orb-6" style="right:10%;top:45%"></div>

  <!-- Tag -->
  <div class="hero-tag">⚡ Fortnite PC Optimization Suite v2</div>

  <!-- ANIMATED TITLE -->
  <h1 class="hero-title">
    <span class="title-xylex">
      <div class="title-scanwipe"></div>
      <span class="char">X</span><span class="char">Y</span><span class="char">L</span><span class="char">E</span><span class="char">X</span>
    </span>
    <span class="title-tweaks">TWEAKS<span class="title-cursor">_</span></span>
  </h1>

  <p class="hero-sub">Max your FPS. Kill your ping. <span>Zero stutter.</span><br>Every tweak you need — Windows, GPU, config, and beyond.</p>

  <div class="hero-ctas">
    <a class="btn-primary" href="#tweaks">Explore Tweaks</a>
    <a class="btn-secondary" href="#config">Config File</a>
  </div>

  <div class="hero-stats">
    <div class="hstat"><span class="hstat-num">40+</span><span class="hstat-lbl">Tweaks</span></div>
    <div class="hstat"><span class="hstat-num">6</span><span class="hstat-lbl">Categories</span></div>
    <div class="hstat"><span class="hstat-num">0ms</span><span class="hstat-lbl">Target Delay</span></div>
    <div class="hstat"><span class="hstat-num">∞</span><span class="hstat-lbl">Max FPS</span></div>
  </div>

  <div class="scroll-hint"><div class="scroll-line"></div>Scroll</div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- WINDOWS TWEAKS -->
<section id="tweaks">
  <div class="section-label"><span class="section-label-text">Windows System Tweaks</span></div>
  <div class="warn-block">
    <span class="note-icon">⚠️</span>
    <div class="warn-text"><strong>Before anything:</strong> Create a System Restore Point — search "Create a restore point" in Start. Some tweaks touch system files; this keeps you safe.</div>
  </div>
  <div class="tweak-grid">
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">High Performance Power Plan</div><div class="tc-desc">Open Admin PowerShell and run:<br><br><code>powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c</code><br><br>Stops Windows from throttling your CPU frequency mid-game.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Hardware GPU Scheduling (HAGS)</div><div class="tc-desc">Settings → System → Display → Graphics → <code>Hardware-accelerated GPU scheduling</code> → On. Reduces CPU-to-GPU command latency. Reboot after enabling.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Disable Xbox Game Bar &amp; DVR</div><div class="tc-desc">Settings → Gaming → Xbox Game Bar → Off. Then Gaming → Captures → Off. Background recording eats GPU memory bandwidth and spikes frame time.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Disable Fullscreen Optimizations</div><div class="tc-desc">Right-click <code>FortniteClient-Win64-Shipping.exe</code> → Properties → Compatibility → check both <em>Disable fullscreen optimizations</em> and <em>Run as administrator</em>.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Set Process Priority to High</div><div class="tc-desc">After launching Fortnite: Task Manager → Details tab → right-click <code>FortniteClient-Win64-Shipping.exe</code> → Set Priority → <em>High</em>. More CPU time for your game.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Strip Windows Visual Effects</div><div class="tc-desc">Search <code>Adjust the appearance and performance of Windows</code> → select <em>Adjust for best performance</em>. Eliminates animations consuming CPU during gameplay.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Kill Startup Programs</div><div class="tc-desc">Task Manager → Startup tab → disable everything non-essential. Discord, Spotify, OneDrive, Teams — all eating RAM before you even load in.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Enable XMP / EXPO in BIOS</div><div class="tc-desc">Restart → DEL or F2 → find <em>XMP</em> (Intel) or <em>EXPO</em> (AMD) → Enable. Runs RAM at rated speed (e.g. 3200MHz instead of 2133MHz). Massive Fortnite FPS gain.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Block Auto-Updates During Gaming</div><div class="tc-desc">Settings → Windows Update → Advanced Options → Active Hours → set to your gaming window. Prevents update downloads from spiking CPU and disk mid-match.</div></div>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- IN-GAME SETTINGS -->
<section id="ingame">
  <div class="section-label"><span class="section-label-text">In-Game Settings</span></div>
  <div class="settings-wrap">
    <table>
      <thead><tr><th>Setting</th><th>Value</th><th>Reason</th></tr></thead>
      <tbody>
        <tr><td class="td-name">Window Mode</td><td class="td-val val-on">Fullscreen</td><td class="td-note">Exclusive fullscreen = minimum input lag vs. borderless</td></tr>
        <tr><td class="td-name">Resolution</td><td class="td-val val-on">Native (1920×1080)</td><td class="td-note">Match monitor native — sharpest image</td></tr>
        <tr><td class="td-name">Frame Rate Limit</td><td class="td-val val-on">Match monitor Hz</td><td class="td-note">Set to 144, 240, or Unlimited</td></tr>
        <tr><td class="td-name">3D Resolution</td><td class="td-val val-on">100%</td><td class="td-note">Never lower — blurs everything and hurts visibility</td></tr>
        <tr><td class="td-name">View Distance</td><td class="td-val val-mid">Near / Medium</td><td class="td-note">Biggest FPS gain. Near is fully viable competitively</td></tr>
        <tr><td class="td-name">Shadows</td><td class="td-val val-off">Off</td><td class="td-note">Largest single GPU drain. Off = cleaner + more FPS</td></tr>
        <tr><td class="td-name">Anti-Aliasing</td><td class="td-val val-off">Off</td><td class="td-note">Off = max FPS on sharp monitors; Epic if you want TSR</td></tr>
        <tr><td class="td-name">Textures</td><td class="td-val val-mid">Medium</td><td class="td-note">Low VRAM impact; medium looks fine</td></tr>
        <tr><td class="td-name">Effects Quality</td><td class="td-val val-off">Low</td><td class="td-note">Particle effects destroy FPS in fights — always Low</td></tr>
        <tr><td class="td-name">Post Processing</td><td class="td-val val-off">Low</td><td class="td-note">Removes bloom, depth of field, and film grain</td></tr>
        <tr><td class="td-name">Motion Blur</td><td class="td-val val-off">Off</td><td class="td-note">Adds latency and obscures targets</td></tr>
        <tr><td class="td-name">Rendering Mode</td><td class="td-val val-on">DirectX 12</td><td class="td-note">Better multi-threaded GPU use on modern hardware</td></tr>
        <tr><td class="td-name">NVIDIA Reflex</td><td class="td-val val-on">Enabled + Boost</td><td class="td-note">Single biggest latency reduction available in-game</td></tr>
        <tr><td class="td-name">VSync</td><td class="td-val val-off">Off</td><td class="td-note">Adds 1–2 frames of delay. Never use without G-Sync</td></tr>
        <tr><td class="td-name">Show FPS</td><td class="td-val val-on">On</td><td class="td-note">Always monitor your actual performance</td></tr>
      </tbody>
    </table>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- NVIDIA -->
<section>
  <div class="section-label"><span class="section-label-text">NVIDIA Control Panel</span></div>
  <div class="note-block">
    <span class="note-icon">💡</span>
    <div class="note-text"><strong>AMD Users:</strong> Radeon Software → Gaming → Fortnite: Anti-Lag = Enabled, Chill = Off, Image Sharpening = On, Texture Filtering = Performance.</div>
  </div>
  <div class="settings-wrap">
    <table>
      <thead><tr><th>Setting (3D Settings → Manage 3D Settings)</th><th>Value</th></tr></thead>
      <tbody>
        <tr><td class="td-name">Image Sharpening</td><td class="td-val val-on">On — Sharpening 0.50, Ignore Film Grain 0.17</td></tr>
        <tr><td class="td-name">Low Latency Mode</td><td class="td-val val-on">Ultra</td></tr>
        <tr><td class="td-name">Max Frame Rate</td><td class="td-val val-on">Set to your monitor's Hz</td></tr>
        <tr><td class="td-name">Power Management Mode</td><td class="td-val val-on">Prefer Maximum Performance</td></tr>
        <tr><td class="td-name">Texture Filtering — Quality</td><td class="td-val val-on">High Performance</td></tr>
        <tr><td class="td-name">Threaded Optimization</td><td class="td-val val-on">On</td></tr>
        <tr><td class="td-name">Vertical Sync</td><td class="td-val val-off">Off</td></tr>
        <tr><td class="td-name">Triple Buffering</td><td class="td-val val-off">Off</td></tr>
        <tr><td class="td-name">Antialiasing — FXAA</td><td class="td-val val-off">Off</td></tr>
        <tr><td class="td-name">Antialiasing — Mode</td><td class="td-val val-mid">Application-controlled</td></tr>
      </tbody>
    </table>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- CONFIG -->
<section id="config">
  <div class="section-label"><span class="section-label-text">GameUserSettings.ini Config</span></div>
  <p style="color:var(--text-dim);font-size:13px;margin-bottom:8px">Navigate to the path below, open in Notepad, paste these values, then right-click → Properties → <strong style="color:var(--g2)">check Read-Only</strong>.</p>
  <div class="code-showcase">
    <div class="code-topbar"><div class="dot-r"></div><div class="dot-y"></div><div class="dot-g"></div><span class="code-filename">%LOCALAPPDATA%\FortniteGame\Saved\Config\WindowsClient\GameUserSettings.ini</span></div>
    <div class="code-body-main"><span class="ln">01</span><span class="cm">; ─── Frame Rate Control ───────────────────</span>
<span class="ln">02</span><span class="ck">bSmoothFrameRate</span>=<span class="cv">False</span>
<span class="ln">03</span><span class="ck">FrameRateLimit</span>=<span class="cv">0.000000</span>         <span class="cm">; 0 = uncapped</span>
<span class="ln">04</span><span class="ck">bUseVSync</span>=<span class="cv">False</span>
<span class="ln">05</span><span class="ck">bUseDynamicResolution</span>=<span class="cv">False</span>
<span class="ln">06</span>
<span class="ln">07</span><span class="cm">; ─── Fullscreen / Resolution ──────────────</span>
<span class="ln">08</span><span class="ck">FullscreenMode</span>=<span class="cv">1</span>               <span class="cm">; 1 = exclusive fullscreen</span>
<span class="ln">09</span><span class="ck">LastConfirmedResolutionSizeX</span>=<span class="cv">1920</span>
<span class="ln">10</span><span class="ck">LastConfirmedResolutionSizeY</span>=<span class="cv">1080</span>
<span class="ln">11</span>
<span class="ln">12</span><span class="cm">; ─── Quality (Competitive / Max FPS) ─────</span>
<span class="ln">13</span><span class="ck">sg.ShadowQuality</span>=<span class="cv">0</span>
<span class="ln">14</span><span class="ck">sg.GlobalIlluminationQuality</span>=<span class="cv">0</span>
<span class="ln">15</span><span class="ck">sg.ReflectionQuality</span>=<span class="cv">0</span>
<span class="ln">16</span><span class="ck">sg.PostProcessQuality</span>=<span class="cv">0</span>
<span class="ln">17</span><span class="ck">sg.TextureQuality</span>=<span class="cv">1</span>          <span class="cm">; 0=Low 1=Med 2=High 3=Epic</span>
<span class="ln">18</span><span class="ck">sg.EffectsQuality</span>=<span class="cv">0</span>
<span class="ln">19</span><span class="ck">sg.ViewDistanceQuality</span>=<span class="cv">1</span>
<span class="ln">20</span><span class="ck">sg.AntiAliasingQuality</span>=<span class="cv">0</span></div>
  </div>
  <div class="warn-block" style="margin-top:16px"><span class="note-icon">⚠️</span><div class="warn-text"><strong>Read-Only is critical.</strong> Fortnite overwrites this file on every launch unless you protect it. Right-click → Properties → tick Read-Only → Apply.</div></div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- NETWORK -->
<section id="network">
  <div class="section-label"><span class="section-label-text">Network &amp; Ping Optimization</span></div>
  <div class="tweak-grid">
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Ethernet Over Wi-Fi</div><div class="tc-desc">Wired = consistent 1–5ms latency. Wi-Fi = variable 20–80ms with spikes. If wiring isn't possible, use Wi-Fi 6 on the 5GHz band exclusively.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-ping">🌐 Ping Fix</div><div class="tc-title">Switch DNS to 1.1.1.1</div><div class="tc-desc">Network Adapter Settings → IPv4 → Custom DNS → <code>1.1.1.1</code> primary, <code>1.0.0.1</code> secondary. Cloudflare DNS is faster than ISP default for most regions.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-ping">🌐 Ping Fix</div><div class="tc-title">Disable Network Throttling</div><div class="tc-desc">Run in Admin PowerShell:<br><code>Set-NetTCPSetting -SettingName internet -AutoTuningLevelLocal disabled</code></div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Close Bandwidth Hogs</div><div class="tc-desc">Before queuing: close browser, Discord video, OneDrive/Dropbox sync, Steam/Epic downloads. All compete for your upload during matches.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Select Nearest Fortnite Server</div><div class="tc-desc">Manually select <em>Recommended Region</em> in matchmaking rather than Auto. Prevents routing to a distant server during off-peak hours.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-ping">🌐 Ping Fix</div><div class="tc-title">Router QoS — Prioritize Gaming</div><div class="tc-desc">In your router settings, enable QoS and set your PC's MAC address as highest priority. Game packets win the bandwidth race against other devices.</div></div>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- HARDWARE -->
<section>
  <div class="section-label"><span class="section-label-text">Hardware &amp; Maintenance</span></div>
  <div class="tweak-grid">
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Install Fortnite on NVMe SSD</div><div class="tc-desc">HDD causes mid-match loading stutters as assets stream in. An NVMe SSD eliminates these entirely. SATA SSD is an acceptable middle ground.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Keep GPU Drivers Current</div><div class="tc-desc">Use GeForce Experience (Nvidia) or Radeon Software (AMD). Outdated GPU drivers are one of the most common causes of random crashes and frame spikes.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Clear Fortnite Shader Cache</div><div class="tc-desc">Delete: <code>%LOCALAPPDATA%\FortniteGame\Saved\Cache</code>. Corrupt shader cache = stutters every time a new visual effect appears. Let it rebuild clean.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Confirm Monitor at Max Hz</div><div class="tc-desc">Settings → System → Display → Advanced Display → verify your monitor shows its correct refresh rate. Windows resets to 60Hz after driver updates — even on 240Hz panels.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Disable Mouse Acceleration</div><div class="tc-desc">Settings → Mouse → Additional Settings → Pointer Options → uncheck <em>Enhance pointer precision</em>. Consistent 1:1 tracking at low DPI (400–800).</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Clean PC &amp; Repaste CPU/GPU</div><div class="tc-desc">Dust causes thermal throttling — CPU and GPU reduce frequency to protect themselves. Clean every 3–6 months and reapply thermal paste annually.</div></div>
  </div>
  <div class="info-row">
    <div class="info-card"><span class="info-icon">⚡</span><span class="info-num">40+</span><span class="info-label">Total Tweaks</span></div>
    <div class="info-card"><span class="info-icon">🎯</span><span class="info-num">~30%</span><span class="info-label">Avg FPS Boost</span></div>
    <div class="info-card"><span class="info-icon">🌐</span><span class="info-num">&lt;5ms</span><span class="info-label">Target Ping</span></div>
    <div class="info-card"><span class="info-icon">🔧</span><span class="info-num">0</span><span class="info-label">Cost</span></div>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- CHECKLIST -->
<section>
  <div class="section-label"><span class="section-label-text">Pre-Game Session Checklist</span></div>
  <div class="checklist">
    <div class="cl-item"><div class="cl-box">✓</div>Close all background apps before launching</div>
    <div class="cl-item"><div class="cl-box">✓</div>Ethernet plugged in or 5GHz Wi-Fi confirmed</div>
    <div class="cl-item"><div class="cl-box">✓</div>Monitor confirmed running at max Hz</div>
    <div class="cl-item"><div class="cl-box">✓</div>Process priority set to High after launch</div>
    <div class="cl-item"><div class="cl-box">✓</div>NVIDIA Reflex → Enabled + Boost active</div>
    <div class="cl-item"><div class="cl-box">✓</div>GameUserSettings.ini still set to Read-Only</div>
    <div class="cl-item"><div class="cl-box">✓</div>No Windows Update actively downloading</div>
    <div class="cl-item"><div class="cl-box">✓</div>Power plan set to High Performance</div>
  </div>
  <div class="tag-row" style="margin-top:20px">
    <span class="tag">DirectX 12</span><span class="tag">NVIDIA Reflex</span><span class="tag">XMP Enabled</span>
    <span class="tag">Shadows Off</span><span class="tag">Effects Low</span><span class="tag">Exclusive Fullscreen</span>
    <span class="tag">VSync Off</span><span class="tag">Read-Only Config</span><span class="tag">Wired Connection</span><span class="tag">1.1.1.1 DNS</span>
  </div>
</section>

<footer>
  <div class="footer-logo">XYLEX TWEAKS</div>
  <div class="footer-note">Built for Fortnite players who want every frame. · Free forever.</div>
</footer>

<script>
/* ═══════════════════════════════════════
   CURSOR
═══════════════════════════════════════ */
const dot = document.getElementById('cursor-dot');
const ring = document.getElementById('cursor-ring');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{mx=e.clientX;my=e.clientY;dot.style.left=mx+'px';dot.style.top=my+'px'});
(function rl(){rx+=(mx-rx)*.14;ry+=(my-ry)*.14;ring.style.left=rx+'px';ring.style.top=ry+'px';requestAnimationFrame(rl)})();
document.querySelectorAll('a,button,.tweak-card,.info-card,.cl-item,.tag').forEach(el=>{
  el.addEventListener('mouseenter',()=>{dot.style.width='16px';dot.style.height='16px';ring.style.width='48px';ring.style.height='48px';ring.style.borderColor='rgba(0,229,255,0.6)'});
  el.addEventListener('mouseleave',()=>{dot.style.width='8px';dot.style.height='8px';ring.style.width='28px';ring.style.height='28px';ring.style.borderColor='rgba(0,255,100,0.5)'});
});

/* ═══════════════════════════════════════
   TRAIL CANVAS
═══════════════════════════════════════ */
const tCanvas=document.getElementById('trail-canvas');
const tCtx=tCanvas.getContext('2d');
function resizeTCanvas(){tCanvas.width=window.innerWidth;tCanvas.height=window.innerHeight}
resizeTCanvas();window.addEventListener('resize',resizeTCanvas);
const tParticles=[];
class TParticle{constructor(x,y){this.x=x;this.y=y;this.life=1;this.size=Math.random()*3.5+1;this.speed=Math.random()*.8+.2;this.vx=(Math.random()-.5)*1.2;this.vy=(Math.random()-.5)*1.2;this.hue=175+Math.random()*20}
update(){this.x+=this.vx;this.y+=this.vy;this.life-=.022*this.speed;this.size*=.98;this.hue+=.5}
draw(c){c.save();c.globalAlpha=this.life*.85;c.shadowBlur=8;c.shadowColor=`hsl(${this.hue},100%,60%)`;c.fillStyle=`hsl(${this.hue},100%,60%)`;c.beginPath();c.arc(this.x,this.y,this.size,0,Math.PI*2);c.fill();c.restore()}}
const tPoints=[];let lx=0,ly=0;
document.addEventListener('mousemove',e=>{
  const x=e.clientX,y=e.clientY;
  tPoints.push({x,y,age:1});if(tPoints.length>60)tPoints.shift();
  const d=Math.hypot(x-lx,y-ly);
  if(d>4){const c=Math.min(3,Math.floor(d/5));for(let i=0;i<c;i++)tParticles.push(new TParticle(x,y));if(tParticles.length>120)tParticles.splice(0,tParticles.length-120);lx=x;ly=y}
});
function drawTrail(){
  tCtx.clearRect(0,0,tCanvas.width,tCanvas.height);
  if(tPoints.length>2){tCtx.save();tCtx.lineCap='round';tCtx.lineJoin='round';
    for(let i=1;i<tPoints.length;i++){const t=i/tPoints.length,p=tPoints[i],pp=tPoints[i-1];
      const hue=175+(1-t)*25,alpha=t*.7,width=t*2.5;
      tCtx.beginPath();tCtx.strokeStyle=`hsla(${hue},100%,60%,${alpha})`;tCtx.lineWidth=width;tCtx.shadowBlur=10;tCtx.shadowColor=`hsla(${hue},100%,70%,${alpha*.6})`;tCtx.moveTo(pp.x,pp.y);tCtx.lineTo(p.x,p.y);tCtx.stroke()}
    tCtx.restore()}
  for(let i=tParticles.length-1;i>=0;i--){const p=tParticles[i];p.update();p.draw(tCtx);if(p.life<=0||p.size<.2)tParticles.splice(i,1)}
  for(let i=tPoints.length-1;i>=0;i--){tPoints[i].age-=.02;if(tPoints[i].age<=0)tPoints.splice(i,1)}
  requestAnimationFrame(drawTrail)}
drawTrail();

/* ═══════════════════════════════════════
   HERO VFX CANVAS
═══════════════════════════════════════ */
const vCanvas=document.getElementById('vfx-canvas');
const vCtx=vCanvas.getContext('2d');
const hero=document.querySelector('.hero');
function resizeVCanvas(){vCanvas.width=hero.offsetWidth;vCanvas.height=hero.offsetHeight}
resizeVCanvas();window.addEventListener('resize',resizeVCanvas);
const W=()=>vCanvas.width,H=()=>vCanvas.height;

/* ── DATA RAIN ── */
const COLS=Math.floor(window.innerWidth/22);
const drops=Array.from({length:COLS},()=>Math.random()*-100);
const CHARS='01XYLEX⚡FPS0MS10240';

/* ── LIGHTNING BOLTS ── */
class Lightning{
  constructor(){this.reset()}
  reset(){this.x=Math.random()*W();this.y=0;this.segs=[];this.alpha=0;this.maxAlpha=.5+Math.random()*.5;this.life=0;this.maxLife=20+Math.random()*15;this.color=Math.random()<.6?'0,255,100':'0,229,255';
    let cx=this.x,cy=0;for(let i=0;i<8+Math.random()*6;i++){cx+=(Math.random()-.5)*80;cy+=Math.random()*60+20;this.segs.push({x:cx,y:cy})}}
  update(){this.life++;if(this.life<4)this.alpha=this.life/4*this.maxAlpha;else if(this.life>this.maxLife-4)this.alpha=(this.maxLife-this.life)/4*this.maxAlpha;else this.alpha=this.maxAlpha}
  draw(c){if(this.life>=this.maxLife)return;c.save();c.strokeStyle=`rgba(${this.color},${this.alpha})`;c.lineWidth=1.5;c.shadowBlur=12;c.shadowColor=`rgba(${this.color},${this.alpha*.5})`;c.beginPath();c.moveTo(this.x,0);for(const s of this.segs)c.lineTo(s.x,s.y);c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

/* ── SCAN LINES ── */
let scanY=0;

/* ── HEX NODES ── */
class HexNode{
  constructor(){this.reset()}
  reset(){this.x=Math.random()*W();this.y=Math.random()*H();this.r=20+Math.random()*20;this.alpha=0;this.life=0;this.maxLife=120+Math.random()*80;this.color=Math.random()<.7?'0,255,100':'0,229,255'}
  update(){this.life++;if(this.life<20)this.alpha=this.life/20*.3;else if(this.life>this.maxLife-20)this.alpha=(this.maxLife-this.life)/20*.3;else this.alpha=.3}
  draw(c){c.save();c.strokeStyle=`rgba(${this.color},${this.alpha*.5})`;c.lineWidth=1;c.shadowBlur=6;c.shadowColor=`rgba(${this.color},${this.alpha*.3})`;c.beginPath();for(let i=0;i<6;i++){const a=i*Math.PI/3,nx=this.x+this.r*Math.cos(a),ny=this.y+this.r*Math.sin(a);i===0?c.moveTo(nx,ny):c.lineTo(nx,ny)}c.closePath();c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

/* ── ENERGY RINGS ── */
class EnergyRing{
  constructor(){this.x=W()/2;this.y=H()/2;this.r=0;this.life=0;this.maxLife=80+Math.random()*40;this.color=Math.random()<.6?'0,255,100':'0,229,255'}
  update(){this.life++;this.r=this.life*(W()*.007)}
  draw(c){const alpha=(1-this.life/this.maxLife)*.4;c.save();c.strokeStyle=`rgba(${this.color},${alpha})`;c.lineWidth=1;c.shadowBlur=8;c.shadowColor=`rgba(${this.color},${alpha*.5})`;c.beginPath();c.arc(this.x,this.y,this.r,0,Math.PI*2);c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

/* ── GRID PULSE LINES ── */
class GridPulse{
  constructor(){this.isH=Math.random()<.5;this.pos=Math.random()*(this.isH?H():W());this.life=0;this.maxLife=60+Math.random()*40;this.color=Math.random()<.7?'0,255,100':'0,229,255'}
  update(){this.life++}
  draw(c){const alpha=(1-this.life/this.maxLife)*.2;c.save();c.strokeStyle=`rgba(${this.color},${alpha})`;c.lineWidth=1;c.shadowBlur=6;c.shadowColor=`rgba(${this.color},${alpha*.5})`;c.beginPath();if(this.isH){c.moveTo(0,this.pos);c.lineTo(W(),this.pos)}else{c.moveTo(this.pos,0);c.lineTo(this.pos,H())}c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

const lightnings=[];
const hexNodes=Array.from({length:8},()=>new HexNode());
const energyRings=[new EnergyRing()];
const gridPulses=[];
let frame=0;

function drawVFX(){
  vCtx.clearRect(0,0,W(),H());
  frame++;

  /* DATA RAIN */
  vCtx.font='13px JetBrains Mono,monospace';
  for(let i=0;i<COLS;i++){
    const ch=CHARS[Math.floor(Math.random()*CHARS.length)];
    const x=i*22,y=drops[i]*22;
    const alpha=Math.random()*.15+.03;
    vCtx.fillStyle=`rgba(0,255,100,${alpha})`;
    if(y>0&&y<H())vCtx.fillText(ch,x,y);
    drops[i]+=.3;
    if(drops[i]*22>H()&&Math.random()>.97)drops[i]=0;
  }

  /* LIGHTNING — spawn every ~120 frames */
  if(frame%120===0&&Math.random()<.7)lightnings.push(new Lightning());
  for(let i=lightnings.length-1;i>=0;i--){lightnings[i].update();lightnings[i].draw(vCtx);if(lightnings[i].done())lightnings.splice(i,1)}

  /* HEX NODES */
  for(let i=0;i<hexNodes.length;i++){hexNodes[i].update();hexNodes[i].draw(vCtx);if(hexNodes[i].done())hexNodes[i]=new HexNode()}

  /* ENERGY RINGS — spawn every 90 frames */
  if(frame%90===0)energyRings.push(new EnergyRing());
  for(let i=energyRings.length-1;i>=0;i--){energyRings[i].update();energyRings[i].draw(vCtx);if(energyRings[i].done())energyRings.splice(i,1)}

  /* GRID PULSES — spawn every 70 frames */
  if(frame%70===0)gridPulses.push(new GridPulse());
  for(let i=gridPulses.length-1;i>=0;i--){gridPulses[i].update();gridPulses[i].draw(vCtx);if(gridPulses[i].done())gridPulses.splice(i,1)}

  /* HORIZONTAL SCAN LINE */
  scanY=(scanY+1.2)%H();
  const sg=vCtx.createLinearGradient(0,scanY-30,0,scanY+30);
  sg.addColorStop(0,'rgba(0,255,100,0)');
  sg.addColorStop(.5,'rgba(0,255,100,0.06)');
  sg.addColorStop(1,'rgba(0,255,100,0)');
  vCtx.fillStyle=sg;vCtx.fillRect(0,scanY-30,W(),60);

  requestAnimationFrame(drawVFX)}
drawVFX();

/* ═══════════════════════════════════════
   SCROLL REVEAL
═══════════════════════════════════════ */
const obs=new IntersectionObserver(entries=>{
  entries.forEach((e,i)=>{if(e.isIntersecting){setTimeout(()=>{e.target.style.opacity='1';e.target.style.transform='translateY(0)'},i*60);obs.unobserve(e.target)}})
},{threshold:.1});
document.querySelectorAll('.tweak-card,.info-card,.cl-item').forEach(el=>{el.style.opacity='0';el.style.transform='translateY(20px)';el.style.transition='opacity .4s ease,transform .4s ease';obs.observe(el)});
</script>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Xylex Tweaks — Fortnite PC Optimization</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;500;600;700;800;900&family=Inter:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  --bg:#020805;--bg2:#040f08;--panel:#071510;--panel2:#0a1c12;
  --border:rgba(0,255,100,0.1);--border-glow:rgba(0,255,100,0.25);
  --g1:#00ff64;--g2:#00c44f;--g3:#009938;
  --teal:#00e5ff;--teal2:#00b8d4;
  --text:#a8c4b0;--text-dim:#4a6650;--white:#e8f5ec;
}
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font-family:'Inter',sans-serif;font-size:14px;line-height:1.6;overflow-x:hidden;cursor:none}
a{color:inherit;text-decoration:none}

/* CURSOR */
#cursor-dot{position:fixed;width:8px;height:8px;background:var(--g1);border-radius:50%;pointer-events:none;z-index:99999;transform:translate(-50%,-50%);box-shadow:0 0 12px var(--g1),0 0 24px rgba(0,255,100,0.5);transition:width .15s,height .15s,background .15s}
#cursor-ring{position:fixed;width:28px;height:28px;border:1.5px solid rgba(0,255,100,0.5);border-radius:50%;pointer-events:none;z-index:99998;transform:translate(-50%,-50%);transition:width .2s,height .2s,border-color .2s}
#trail-canvas{position:fixed;inset:0;pointer-events:none;z-index:9999}
#vfx-canvas{position:absolute;inset:0;pointer-events:none;z-index:1}

/* BACKGROUND */
.grid-bg{position:fixed;inset:0;background-image:linear-gradient(rgba(0,255,100,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,255,100,0.03) 1px,transparent 1px);background-size:48px 48px;pointer-events:none;z-index:0}
.grid-bg::after{content:'';position:absolute;inset:0;background:radial-gradient(ellipse 70% 60% at 50% 0%,rgba(0,255,100,0.04) 0%,transparent 70%)}
.scanlines{position:fixed;inset:0;background:repeating-linear-gradient(0deg,transparent,transparent 2px,rgba(0,0,0,0.07) 2px,rgba(0,0,0,0.07) 4px);pointer-events:none;z-index:1}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:1000;display:flex;align-items:center;justify-content:space-between;padding:0 48px;height:60px;background:rgba(2,8,5,0.88);backdrop-filter:blur(20px);border-bottom:1px solid var(--border)}
.nav-logo{font-family:'Orbitron',sans-serif;font-size:16px;font-weight:800;color:var(--g1);letter-spacing:3px;text-transform:uppercase;text-shadow:0 0 20px rgba(0,255,100,0.6);display:flex;align-items:center;gap:10px}
.logo-dot{width:8px;height:8px;background:var(--g1);border-radius:50%;box-shadow:0 0 10px var(--g1);animation:pulse-dot 2s ease-in-out infinite}
@keyframes pulse-dot{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.5;transform:scale(.7)}}
.nav-links{display:flex;gap:32px;list-style:none}
.nav-links a{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--text-dim);letter-spacing:2px;text-transform:uppercase;transition:color .2s;position:relative}
.nav-links a::after{content:'';position:absolute;bottom:-4px;left:0;right:0;height:1px;background:var(--g1);transform:scaleX(0);transition:transform .2s;box-shadow:0 0 8px var(--g1)}
.nav-links a:hover{color:var(--g1)}.nav-links a:hover::after{transform:scaleX(1)}
.nav-badge{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--bg);background:var(--g1);padding:5px 14px;border-radius:2px;letter-spacing:1px;font-weight:600;text-transform:uppercase;box-shadow:0 0 16px rgba(0,255,100,0.4);transition:box-shadow .2s;cursor:none}
.nav-badge:hover{box-shadow:0 0 28px rgba(0,255,100,0.7)}

/* ═══════════ HERO ═══════════ */
.hero{position:relative;z-index:2;min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:100px 24px 80px;overflow:hidden}

/* orbiting rings */
.ring{position:absolute;border-radius:50%;border:1px solid;pointer-events:none}
.ring-1{width:500px;height:500px;border-color:rgba(0,255,100,0.07);animation:spin-cw 20s linear infinite}
.ring-2{width:700px;height:700px;border-color:rgba(0,229,255,0.05);animation:spin-ccw 28s linear infinite}
.ring-3{width:900px;height:900px;border-color:rgba(0,255,100,0.04);animation:spin-cw 40s linear infinite}
.ring-4{width:1100px;height:1100px;border-color:rgba(0,229,255,0.03);animation:spin-ccw 55s linear infinite}
@keyframes spin-cw{to{transform:rotate(360deg)}}
@keyframes spin-ccw{to{transform:rotate(-360deg)}}

/* ring tick marks */
.ring::before{content:'';position:absolute;top:-3px;left:50%;width:6px;height:6px;background:var(--g1);border-radius:50%;transform:translateX(-50%);box-shadow:0 0 10px var(--g1),0 0 20px var(--g1)}

/* central glow burst */
.hero-glow-core{position:absolute;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(0,255,100,0.12) 0%,rgba(0,229,255,0.04) 40%,transparent 70%);pointer-events:none;animation:breathe 4s ease-in-out infinite}
@keyframes breathe{0%,100%{transform:scale(1);opacity:1}50%{transform:scale(1.15);opacity:.7}}

/* hero badge */
.hero-tag{font-family:'JetBrains Mono',monospace;font-size:11px;letter-spacing:3px;text-transform:uppercase;color:var(--g2);border:1px solid rgba(0,196,79,0.3);padding:6px 18px;border-radius:2px;margin-bottom:32px;background:rgba(0,196,79,0.06);display:inline-block;position:relative;z-index:3;animation:fadein-up .8s ease both}
@keyframes fadein-up{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}

/* ═══ TITLE ANIMATION ═══ */
.hero-title{font-family:'Orbitron',sans-serif;font-size:clamp(48px,10vw,108px);font-weight:900;line-height:.95;letter-spacing:-2px;margin-bottom:8px;position:relative;z-index:3}

/* XYLEX word — glitch + scanline reveal + neon */
.title-xylex{display:block;color:var(--g1);position:relative;animation:title-appear .6s ease .3s both}
@keyframes title-appear{from{opacity:0;transform:translateY(-20px) skewX(-5deg)}to{opacity:1;transform:none}}

.title-xylex .char{display:inline-block;animation:char-drop .5s ease both}
.title-xylex .char:nth-child(1){animation-delay:.4s}
.title-xylex .char:nth-child(2){animation-delay:.5s}
.title-xylex .char:nth-child(3){animation-delay:.6s}
.title-xylex .char:nth-child(4){animation-delay:.7s}
.title-xylex .char:nth-child(5){animation-delay:.8s}
@keyframes char-drop{0%{opacity:0;transform:translateY(-40px) scaleY(1.4);filter:blur(8px)}60%{opacity:1;transform:translateY(4px) scaleY(.95)}100%{transform:none;filter:none}}

/* glitch layers */
.title-xylex::before,.title-xylex::after{content:'XYLEX';position:absolute;top:0;left:0;right:0;font-family:'Orbitron',sans-serif;font-size:inherit;font-weight:900;pointer-events:none}
.title-xylex::before{color:var(--teal);animation:glitch-1 4s infinite;clip-path:polygon(0 20%,100% 20%,100% 35%,0 35%)}
.title-xylex::after{color:#ff003c;animation:glitch-2 4s infinite;clip-path:polygon(0 60%,100% 60%,100% 75%,0 75%)}
@keyframes glitch-1{0%,90%,100%{transform:none;opacity:0}91%{transform:translateX(-4px);opacity:.7}92%{transform:translateX(4px);opacity:.5}93%{transform:translateX(-2px);opacity:.8}94%,100%{transform:none;opacity:0}}
@keyframes glitch-2{0%,88%,100%{transform:none;opacity:0}89%{transform:translateX(4px);opacity:.6}90%{transform:translateX(-4px);opacity:.4}91%{transform:none;opacity:0}}

/* neon glow pulse on XYLEX */
.title-xylex{text-shadow:0 0 20px rgba(0,255,100,0.8),0 0 60px rgba(0,255,100,0.4),0 0 120px rgba(0,255,100,0.15);animation:title-appear .6s ease .3s both,neon-breathe 3s ease-in-out 1.5s infinite}
@keyframes neon-breathe{0%,100%{text-shadow:0 0 20px rgba(0,255,100,0.8),0 0 60px rgba(0,255,100,0.4),0 0 120px rgba(0,255,100,0.15)}50%{text-shadow:0 0 40px rgba(0,255,100,1),0 0 80px rgba(0,255,100,0.6),0 0 160px rgba(0,255,100,0.25),0 0 240px rgba(0,229,255,0.1)}}

/* TWEAKS word */
.title-tweaks{display:block;color:var(--white);letter-spacing:8px;animation:tweaks-appear .7s ease .9s both;position:relative}
@keyframes tweaks-appear{from{opacity:0;letter-spacing:32px;filter:blur(12px)}to{opacity:1;letter-spacing:8px;filter:none}}

/* underscore blink */
.title-cursor{display:inline-block;color:var(--g1);animation:blink .9s step-end infinite;margin-left:4px}
@keyframes blink{0%,100%{opacity:1}50%{opacity:0}}

/* scan line sweep on title */
.title-scanwipe{position:absolute;inset:0;background:linear-gradient(to bottom,transparent 0%,rgba(0,255,100,0.08) 50%,transparent 100%);height:60px;animation:scan-wipe 3s ease 1s both}
@keyframes scan-wipe{from{top:-60px;opacity:1}to{top:120%;opacity:0}}

.hero-sub{font-size:15px;color:var(--text-dim);max-width:480px;margin:24px auto 40px;font-weight:300;line-height:1.8;position:relative;z-index:3;animation:fadein-up .8s ease 1.2s both}
.hero-sub span{color:var(--g2);font-weight:500}

.hero-ctas{display:flex;gap:14px;flex-wrap:wrap;justify-content:center;margin-bottom:56px;position:relative;z-index:3;animation:fadein-up .8s ease 1.4s both}
.btn-primary{font-family:'JetBrains Mono',monospace;font-size:12px;font-weight:600;letter-spacing:2px;text-transform:uppercase;background:var(--g1);color:#020805;padding:14px 32px;border-radius:3px;border:none;box-shadow:0 0 24px rgba(0,255,100,0.4),inset 0 1px 0 rgba(255,255,255,0.2);cursor:none;transition:box-shadow .2s,transform .1s;position:relative;overflow:hidden}
.btn-primary::before{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(255,255,255,0.1) 0%,transparent 60%)}
.btn-primary:hover{box-shadow:0 0 40px rgba(0,255,100,0.7),inset 0 1px 0 rgba(255,255,255,0.2);transform:translateY(-1px)}
.btn-secondary{font-family:'JetBrains Mono',monospace;font-size:12px;font-weight:500;letter-spacing:2px;text-transform:uppercase;background:transparent;color:var(--g2);padding:14px 32px;border-radius:3px;border:1px solid var(--border-glow);cursor:none;transition:background .2s,box-shadow .2s}
.btn-secondary:hover{background:rgba(0,255,100,0.05);box-shadow:0 0 20px rgba(0,255,100,0.15)}

.hero-stats{display:flex;gap:0;border:1px solid var(--border);border-radius:4px;overflow:hidden;background:var(--panel);position:relative;z-index:3;animation:fadein-up .8s ease 1.6s both}
.hstat{padding:16px 32px;text-align:center;border-right:1px solid var(--border);position:relative}
.hstat:last-child{border-right:none}
.hstat-num{font-family:'Orbitron',sans-serif;font-size:28px;font-weight:700;color:var(--g1);display:block;line-height:1;text-shadow:0 0 20px rgba(0,255,100,0.4)}
.hstat-lbl{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--text-dim);letter-spacing:1.5px;text-transform:uppercase;margin-top:4px;display:block}

/* floating energy orbs */
.orb{position:absolute;border-radius:50%;pointer-events:none;filter:blur(1px)}
.orb-1{width:6px;height:6px;background:var(--g1);box-shadow:0 0 12px var(--g1),0 0 24px rgba(0,255,100,0.5);animation:orb-float-1 7s ease-in-out infinite}
.orb-2{width:4px;height:4px;background:var(--teal);box-shadow:0 0 10px var(--teal);animation:orb-float-2 5s ease-in-out infinite}
.orb-3{width:5px;height:5px;background:var(--g2);box-shadow:0 0 10px var(--g2);animation:orb-float-3 9s ease-in-out infinite}
.orb-4{width:3px;height:3px;background:var(--teal);box-shadow:0 0 8px var(--teal);animation:orb-float-4 6s ease-in-out infinite}
.orb-5{width:5px;height:5px;background:var(--g1);box-shadow:0 0 12px var(--g1);animation:orb-float-5 8s ease-in-out infinite}
.orb-6{width:4px;height:4px;background:#ff003c;box-shadow:0 0 8px #ff003c;animation:orb-float-6 11s ease-in-out infinite}

@keyframes orb-float-1{0%{transform:translate(0,0)}25%{transform:translate(80px,-120px)}50%{transform:translate(-40px,-200px)}75%{transform:translate(120px,-80px)}100%{transform:translate(0,0)}}
@keyframes orb-float-2{0%{transform:translate(0,0)}33%{transform:translate(-100px,-80px)}66%{transform:translate(60px,-160px)}100%{transform:translate(0,0)}}
@keyframes orb-float-3{0%{transform:translate(0,0)}20%{transform:translate(140px,-60px)}60%{transform:translate(-80px,-180px)}100%{transform:translate(0,0)}}
@keyframes orb-float-4{0%{transform:translate(0,0)}40%{transform:translate(-120px,-100px)}70%{transform:translate(40px,-140px)}100%{transform:translate(0,0)}}
@keyframes orb-float-5{0%{transform:translate(0,0)}30%{transform:translate(100px,-140px)}65%{transform:translate(-60px,-80px)}100%{transform:translate(0,0)}}
@keyframes orb-float-6{0%{transform:translate(0,0)}45%{transform:translate(-80px,-200px)}80%{transform:translate(60px,-60px)}100%{transform:translate(0,0)}}

/* corner decorations */
.corner{position:absolute;width:60px;height:60px;pointer-events:none}
.corner-tl{top:80px;left:40px;border-top:2px solid rgba(0,255,100,0.4);border-left:2px solid rgba(0,255,100,0.4);animation:corner-pulse 3s ease-in-out infinite}
.corner-tr{top:80px;right:40px;border-top:2px solid rgba(0,229,255,0.4);border-right:2px solid rgba(0,229,255,0.4);animation:corner-pulse 3s ease-in-out infinite .5s}
.corner-bl{bottom:80px;left:40px;border-bottom:2px solid rgba(0,255,100,0.3);border-left:2px solid rgba(0,255,100,0.3);animation:corner-pulse 3s ease-in-out infinite 1s}
.corner-br{bottom:80px;right:40px;border-bottom:2px solid rgba(0,229,255,0.3);border-right:2px solid rgba(0,229,255,0.3);animation:corner-pulse 3s ease-in-out infinite 1.5s}
@keyframes corner-pulse{0%,100%{opacity:.4}50%{opacity:1}}
/* corner dots */
.corner::before,.corner::after{content:'';position:absolute;width:5px;height:5px;border-radius:50%;background:currentColor}
.corner-tl::before{top:-2px;left:-2px;color:var(--g1);box-shadow:0 0 8px var(--g1)}
.corner-tl::after{bottom:0;right:0;color:var(--g1);width:3px;height:3px}
.corner-tr::before{top:-2px;right:-2px;color:var(--teal);box-shadow:0 0 8px var(--teal)}
.corner-tr::after{bottom:0;left:0;color:var(--teal);width:3px;height:3px}
.corner-bl::before{bottom:-2px;left:-2px;color:var(--g2);box-shadow:0 0 8px var(--g2)}
.corner-br::before{bottom:-2px;right:-2px;color:var(--teal2);box-shadow:0 0 8px var(--teal2)}

/* side lines */
.side-line{position:absolute;pointer-events:none}
.side-line-l{left:80px;top:20%;bottom:20%;width:1px;background:linear-gradient(to bottom,transparent,rgba(0,255,100,0.2),transparent);animation:side-glow 4s ease-in-out infinite}
.side-line-r{right:80px;top:20%;bottom:20%;width:1px;background:linear-gradient(to bottom,transparent,rgba(0,229,255,0.15),transparent);animation:side-glow 4s ease-in-out infinite .8s}
@keyframes side-glow{0%,100%{opacity:.4}50%{opacity:1}}

/* data stream particles — canvas handles these */

/* scroll hint */
.scroll-hint{position:absolute;bottom:32px;left:50%;transform:translateX(-50%);display:flex;flex-direction:column;align-items:center;gap:6px;font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:2px;color:var(--text-dim);text-transform:uppercase;animation:fade-bounce 2.5s ease-in-out infinite}
@keyframes fade-bounce{0%,100%{opacity:.4;transform:translateX(-50%) translateY(0)}50%{opacity:1;transform:translateX(-50%) translateY(6px)}}
.scroll-line{width:1px;height:40px;background:linear-gradient(to bottom,var(--g1),transparent)}

/* ═══════════ REST OF PAGE ═══════════ */
section{position:relative;z-index:2;padding:80px 48px;max-width:1200px;margin:0 auto}
.section-label{display:flex;align-items:center;gap:14px;margin-bottom:48px}
.section-label::before,.section-label::after{content:'';flex:1;height:1px}
.section-label::before{background:linear-gradient(to right,transparent,var(--border))}
.section-label::after{background:linear-gradient(to left,transparent,var(--border))}
.section-label-text{font-family:'JetBrains Mono',monospace;font-size:11px;letter-spacing:3px;color:var(--g2);text-transform:uppercase;white-space:nowrap;display:flex;align-items:center;gap:8px}
.section-label-text::before{content:'//';color:var(--text-dim)}

.tweak-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(320px,1fr));gap:12px}
.tweak-card{background:var(--panel);border:1px solid var(--border);border-radius:4px;padding:20px 22px;position:relative;overflow:hidden;transition:border-color .25s,transform .2s,box-shadow .25s}
.tweak-card::before{content:'';position:absolute;top:0;left:0;width:2px;height:100%;background:var(--g1);box-shadow:0 0 12px var(--g1);opacity:0;transition:opacity .25s}
.tweak-card:hover{border-color:var(--border-glow);transform:translateY(-2px);box-shadow:0 8px 32px rgba(0,0,0,0.4),0 0 24px rgba(0,255,100,0.06)}
.tweak-card:hover::before{opacity:1}
.tweak-card::after{content:'';position:absolute;top:0;right:0;width:60px;height:60px;background:radial-gradient(circle at top right,rgba(0,255,100,0.06),transparent 70%);pointer-events:none}

.impact-chip{display:inline-flex;align-items:center;gap:5px;font-family:'JetBrains Mono',monospace;font-size:9px;font-weight:600;letter-spacing:1.5px;text-transform:uppercase;padding:3px 9px;border-radius:2px;margin-bottom:10px}
.chip-high{background:rgba(0,255,100,0.12);color:var(--g1);border:1px solid rgba(0,255,100,0.2)}
.chip-med{background:rgba(255,200,0,0.1);color:#ffc800;border:1px solid rgba(255,200,0,0.2)}
.chip-ping{background:rgba(0,229,255,0.1);color:var(--teal);border:1px solid rgba(0,229,255,0.2)}

.tc-title{font-family:'Orbitron',sans-serif;font-size:13px;font-weight:600;color:var(--white);margin-bottom:8px;letter-spacing:.5px}
.tc-desc{font-size:12.5px;color:var(--text-dim);line-height:1.55}
.tc-desc code{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--g2);background:rgba(0,196,79,0.08);padding:1px 5px;border-radius:2px}

.code-showcase{background:#010604;border:1px solid var(--border);border-radius:6px;overflow:hidden;margin-top:40px}
.code-topbar{display:flex;align-items:center;gap:10px;padding:12px 18px;border-bottom:1px solid var(--border);background:var(--panel)}
.dot-r{width:10px;height:10px;border-radius:50%;background:#ff5f57}
.dot-y{width:10px;height:10px;border-radius:50%;background:#febc2e}
.dot-g{width:10px;height:10px;border-radius:50%;background:var(--g2)}
.code-filename{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--text-dim);margin-left:8px;letter-spacing:1px}
.code-body-main{padding:24px 28px;font-family:'JetBrains Mono',monospace;font-size:12.5px;line-height:1.9;color:var(--text);overflow-x:auto;white-space:pre}
.code-body-main .cm{color:#3a5c40}.code-body-main .ck{color:var(--g2)}.code-body-main .cv{color:var(--g1);text-shadow:0 0 8px rgba(0,255,100,0.3)}.code-body-main .ln{color:#1e3325;margin-right:20px;user-select:none}

.settings-wrap{border:1px solid var(--border);border-radius:6px;overflow:hidden}
.settings-wrap table{width:100%;border-collapse:collapse}
.settings-wrap th{font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--text-dim);padding:10px 18px;text-align:left;background:var(--panel2);border-bottom:1px solid var(--border)}
.settings-wrap td{padding:11px 18px;font-size:13px;border-bottom:1px solid rgba(0,255,100,0.04);vertical-align:middle}
.settings-wrap tr:last-child td{border-bottom:none}.settings-wrap tr:hover td{background:rgba(0,255,100,0.025)}
.td-name{color:var(--white);font-weight:500}.td-val{font-family:'JetBrains Mono',monospace;font-size:12px}
.val-on{color:var(--g1)}.val-off{color:#ff4757}.val-mid{color:#ffc800}.td-note{color:var(--text-dim);font-size:12px}

.info-row{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:12px;margin-top:48px}
.info-card{background:var(--panel);border:1px solid var(--border);border-radius:4px;padding:22px 20px;text-align:center;transition:border-color .25s,box-shadow .25s}
.info-card:hover{border-color:var(--border-glow);box-shadow:0 0 24px rgba(0,255,100,0.07)}
.info-icon{font-size:28px;margin-bottom:12px;display:block}
.info-num{font-family:'Orbitron',sans-serif;font-size:32px;font-weight:800;color:var(--g1);display:block;line-height:1;text-shadow:0 0 20px rgba(0,255,100,0.35)}
.info-label{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--text-dim);letter-spacing:1.5px;text-transform:uppercase;margin-top:6px;display:block}

.note-block{display:flex;gap:14px;align-items:flex-start;background:rgba(0,229,255,0.04);border:1px solid rgba(0,229,255,0.15);border-radius:4px;padding:16px 18px;margin:20px 0}
.note-icon{font-size:18px;flex-shrink:0;margin-top:1px}
.note-text{font-size:13px;color:rgba(0,229,255,0.8);line-height:1.55}
.note-text strong{color:var(--teal)}
.warn-block{display:flex;gap:14px;align-items:flex-start;background:rgba(255,200,0,0.04);border:1px solid rgba(255,200,0,0.18);border-radius:4px;padding:16px 18px;margin:20px 0}
.warn-text{font-size:13px;color:rgba(255,200,0,0.8);line-height:1.55}
.warn-text strong{color:#ffc800}

footer{position:relative;z-index:2;border-top:1px solid var(--border);padding:32px 48px;display:flex;align-items:center;justify-content:space-between}
.footer-logo{font-family:'Orbitron',sans-serif;font-size:14px;font-weight:800;color:var(--g1);letter-spacing:3px;text-shadow:0 0 16px rgba(0,255,100,0.4)}
.footer-note{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--text-dim);letter-spacing:1px}

.section-divider{position:relative;z-index:2;max-width:1200px;margin:0 auto;padding:0 48px}
.divider-line{height:1px;background:linear-gradient(90deg,transparent,var(--border) 20%,var(--border) 80%,transparent)}

.checklist{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:8px}
.cl-item{display:flex;align-items:center;gap:10px;font-size:13px;color:var(--text);background:var(--panel);border:1px solid var(--border);border-radius:3px;padding:10px 14px;transition:border-color .2s}
.cl-item:hover{border-color:var(--border-glow)}
.cl-box{width:18px;height:18px;border:1.5px solid var(--g3);border-radius:3px;display:flex;align-items:center;justify-content:center;font-size:10px;color:var(--g1);flex-shrink:0;box-shadow:0 0 6px rgba(0,255,100,0.2)}

.tag-row{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
.tag{font-family:'JetBrains Mono',monospace;font-size:10px;padding:4px 10px;border:1px solid var(--border);border-radius:2px;color:var(--text-dim);letter-spacing:1px;transition:all .2s}
.tag:hover{color:var(--g1);border-color:var(--border-glow);background:rgba(0,255,100,0.05)}

@media(max-width:768px){nav{padding:0 20px}.nav-links{display:none}section{padding:60px 20px}footer{flex-direction:column;gap:12px;text-align:center}.checklist{grid-template-columns:1fr}}
</style>
</head>
<body>

<div class="grid-bg"></div>
<div class="scanlines"></div>
<div id="cursor-dot"></div>
<div id="cursor-ring"></div>
<canvas id="trail-canvas"></canvas>

<!-- NAV -->
<nav>
  <div class="nav-logo"><div class="logo-dot"></div>XYLEX TWEAKS</div>
  <ul class="nav-links">
    <li><a href="#tweaks">Tweaks</a></li>
    <li><a href="#ingame">In-Game</a></li>
    <li><a href="#network">Network</a></li>
    <li><a href="#config">Config</a></li>
  </ul>
  <a class="nav-badge" href="#tweaks">Get Started</a>
</nav>

<!-- ════════════════════ HERO ════════════════════ -->
<section class="hero" style="max-width:100%;padding-left:48px;padding-right:48px" id="home">
  <!-- VFX canvas for hero only -->
  <canvas id="vfx-canvas"></canvas>

  <!-- Orbiting rings -->
  <div class="ring ring-1"></div>
  <div class="ring ring-2"></div>
  <div class="ring ring-3"></div>
  <div class="ring ring-4"></div>

  <!-- Central glow -->
  <div class="hero-glow-core"></div>

  <!-- Corner decorations -->
  <div class="corner corner-tl"></div>
  <div class="corner corner-tr"></div>
  <div class="corner corner-bl"></div>
  <div class="corner corner-br"></div>

  <!-- Side lines -->
  <div class="side-line side-line-l"></div>
  <div class="side-line side-line-r"></div>

  <!-- Floating orbs -->
  <div class="orb orb-1" style="left:15%;top:30%"></div>
  <div class="orb orb-2" style="right:18%;top:25%"></div>
  <div class="orb orb-3" style="left:25%;top:65%"></div>
  <div class="orb orb-4" style="right:22%;top:60%"></div>
  <div class="orb orb-5" style="left:8%;top:50%"></div>
  <div class="orb orb-6" style="right:10%;top:45%"></div>

  <!-- Tag -->
  <div class="hero-tag">⚡ Fortnite PC Optimization Suite v2</div>

  <!-- ANIMATED TITLE -->
  <h1 class="hero-title">
    <span class="title-xylex">
      <div class="title-scanwipe"></div>
      <span class="char">X</span><span class="char">Y</span><span class="char">L</span><span class="char">E</span><span class="char">X</span>
    </span>
    <span class="title-tweaks">TWEAKS<span class="title-cursor">_</span></span>
  </h1>

  <p class="hero-sub">Max your FPS. Kill your ping. <span>Zero stutter.</span><br>Every tweak you need — Windows, GPU, config, and beyond.</p>

  <div class="hero-ctas">
    <a class="btn-primary" href="#tweaks">Explore Tweaks</a>
    <a class="btn-secondary" href="#config">Config File</a>
  </div>

  <div class="hero-stats">
    <div class="hstat"><span class="hstat-num">40+</span><span class="hstat-lbl">Tweaks</span></div>
    <div class="hstat"><span class="hstat-num">6</span><span class="hstat-lbl">Categories</span></div>
    <div class="hstat"><span class="hstat-num">0ms</span><span class="hstat-lbl">Target Delay</span></div>
    <div class="hstat"><span class="hstat-num">∞</span><span class="hstat-lbl">Max FPS</span></div>
  </div>

  <div class="scroll-hint"><div class="scroll-line"></div>Scroll</div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- WINDOWS TWEAKS -->
<section id="tweaks">
  <div class="section-label"><span class="section-label-text">Windows System Tweaks</span></div>
  <div class="warn-block">
    <span class="note-icon">⚠️</span>
    <div class="warn-text"><strong>Before anything:</strong> Create a System Restore Point — search "Create a restore point" in Start. Some tweaks touch system files; this keeps you safe.</div>
  </div>
  <div class="tweak-grid">
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">High Performance Power Plan</div><div class="tc-desc">Open Admin PowerShell and run:<br><br><code>powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c</code><br><br>Stops Windows from throttling your CPU frequency mid-game.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Hardware GPU Scheduling (HAGS)</div><div class="tc-desc">Settings → System → Display → Graphics → <code>Hardware-accelerated GPU scheduling</code> → On. Reduces CPU-to-GPU command latency. Reboot after enabling.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Disable Xbox Game Bar &amp; DVR</div><div class="tc-desc">Settings → Gaming → Xbox Game Bar → Off. Then Gaming → Captures → Off. Background recording eats GPU memory bandwidth and spikes frame time.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Disable Fullscreen Optimizations</div><div class="tc-desc">Right-click <code>FortniteClient-Win64-Shipping.exe</code> → Properties → Compatibility → check both <em>Disable fullscreen optimizations</em> and <em>Run as administrator</em>.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Set Process Priority to High</div><div class="tc-desc">After launching Fortnite: Task Manager → Details tab → right-click <code>FortniteClient-Win64-Shipping.exe</code> → Set Priority → <em>High</em>. More CPU time for your game.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Strip Windows Visual Effects</div><div class="tc-desc">Search <code>Adjust the appearance and performance of Windows</code> → select <em>Adjust for best performance</em>. Eliminates animations consuming CPU during gameplay.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Kill Startup Programs</div><div class="tc-desc">Task Manager → Startup tab → disable everything non-essential. Discord, Spotify, OneDrive, Teams — all eating RAM before you even load in.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Enable XMP / EXPO in BIOS</div><div class="tc-desc">Restart → DEL or F2 → find <em>XMP</em> (Intel) or <em>EXPO</em> (AMD) → Enable. Runs RAM at rated speed (e.g. 3200MHz instead of 2133MHz). Massive Fortnite FPS gain.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Block Auto-Updates During Gaming</div><div class="tc-desc">Settings → Windows Update → Advanced Options → Active Hours → set to your gaming window. Prevents update downloads from spiking CPU and disk mid-match.</div></div>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- IN-GAME SETTINGS -->
<section id="ingame">
  <div class="section-label"><span class="section-label-text">In-Game Settings</span></div>
  <div class="settings-wrap">
    <table>
      <thead><tr><th>Setting</th><th>Value</th><th>Reason</th></tr></thead>
      <tbody>
        <tr><td class="td-name">Window Mode</td><td class="td-val val-on">Fullscreen</td><td class="td-note">Exclusive fullscreen = minimum input lag vs. borderless</td></tr>
        <tr><td class="td-name">Resolution</td><td class="td-val val-on">Native (1920×1080)</td><td class="td-note">Match monitor native — sharpest image</td></tr>
        <tr><td class="td-name">Frame Rate Limit</td><td class="td-val val-on">Match monitor Hz</td><td class="td-note">Set to 144, 240, or Unlimited</td></tr>
        <tr><td class="td-name">3D Resolution</td><td class="td-val val-on">100%</td><td class="td-note">Never lower — blurs everything and hurts visibility</td></tr>
        <tr><td class="td-name">View Distance</td><td class="td-val val-mid">Near / Medium</td><td class="td-note">Biggest FPS gain. Near is fully viable competitively</td></tr>
        <tr><td class="td-name">Shadows</td><td class="td-val val-off">Off</td><td class="td-note">Largest single GPU drain. Off = cleaner + more FPS</td></tr>
        <tr><td class="td-name">Anti-Aliasing</td><td class="td-val val-off">Off</td><td class="td-note">Off = max FPS on sharp monitors; Epic if you want TSR</td></tr>
        <tr><td class="td-name">Textures</td><td class="td-val val-mid">Medium</td><td class="td-note">Low VRAM impact; medium looks fine</td></tr>
        <tr><td class="td-name">Effects Quality</td><td class="td-val val-off">Low</td><td class="td-note">Particle effects destroy FPS in fights — always Low</td></tr>
        <tr><td class="td-name">Post Processing</td><td class="td-val val-off">Low</td><td class="td-note">Removes bloom, depth of field, and film grain</td></tr>
        <tr><td class="td-name">Motion Blur</td><td class="td-val val-off">Off</td><td class="td-note">Adds latency and obscures targets</td></tr>
        <tr><td class="td-name">Rendering Mode</td><td class="td-val val-on">DirectX 12</td><td class="td-note">Better multi-threaded GPU use on modern hardware</td></tr>
        <tr><td class="td-name">NVIDIA Reflex</td><td class="td-val val-on">Enabled + Boost</td><td class="td-note">Single biggest latency reduction available in-game</td></tr>
        <tr><td class="td-name">VSync</td><td class="td-val val-off">Off</td><td class="td-note">Adds 1–2 frames of delay. Never use without G-Sync</td></tr>
        <tr><td class="td-name">Show FPS</td><td class="td-val val-on">On</td><td class="td-note">Always monitor your actual performance</td></tr>
      </tbody>
    </table>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- NVIDIA -->
<section>
  <div class="section-label"><span class="section-label-text">NVIDIA Control Panel</span></div>
  <div class="note-block">
    <span class="note-icon">💡</span>
    <div class="note-text"><strong>AMD Users:</strong> Radeon Software → Gaming → Fortnite: Anti-Lag = Enabled, Chill = Off, Image Sharpening = On, Texture Filtering = Performance.</div>
  </div>
  <div class="settings-wrap">
    <table>
      <thead><tr><th>Setting (3D Settings → Manage 3D Settings)</th><th>Value</th></tr></thead>
      <tbody>
        <tr><td class="td-name">Image Sharpening</td><td class="td-val val-on">On — Sharpening 0.50, Ignore Film Grain 0.17</td></tr>
        <tr><td class="td-name">Low Latency Mode</td><td class="td-val val-on">Ultra</td></tr>
        <tr><td class="td-name">Max Frame Rate</td><td class="td-val val-on">Set to your monitor's Hz</td></tr>
        <tr><td class="td-name">Power Management Mode</td><td class="td-val val-on">Prefer Maximum Performance</td></tr>
        <tr><td class="td-name">Texture Filtering — Quality</td><td class="td-val val-on">High Performance</td></tr>
        <tr><td class="td-name">Threaded Optimization</td><td class="td-val val-on">On</td></tr>
        <tr><td class="td-name">Vertical Sync</td><td class="td-val val-off">Off</td></tr>
        <tr><td class="td-name">Triple Buffering</td><td class="td-val val-off">Off</td></tr>
        <tr><td class="td-name">Antialiasing — FXAA</td><td class="td-val val-off">Off</td></tr>
        <tr><td class="td-name">Antialiasing — Mode</td><td class="td-val val-mid">Application-controlled</td></tr>
      </tbody>
    </table>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- CONFIG -->
<section id="config">
  <div class="section-label"><span class="section-label-text">GameUserSettings.ini Config</span></div>
  <p style="color:var(--text-dim);font-size:13px;margin-bottom:8px">Navigate to the path below, open in Notepad, paste these values, then right-click → Properties → <strong style="color:var(--g2)">check Read-Only</strong>.</p>
  <div class="code-showcase">
    <div class="code-topbar"><div class="dot-r"></div><div class="dot-y"></div><div class="dot-g"></div><span class="code-filename">%LOCALAPPDATA%\FortniteGame\Saved\Config\WindowsClient\GameUserSettings.ini</span></div>
    <div class="code-body-main"><span class="ln">01</span><span class="cm">; ─── Frame Rate Control ───────────────────</span>
<span class="ln">02</span><span class="ck">bSmoothFrameRate</span>=<span class="cv">False</span>
<span class="ln">03</span><span class="ck">FrameRateLimit</span>=<span class="cv">0.000000</span>         <span class="cm">; 0 = uncapped</span>
<span class="ln">04</span><span class="ck">bUseVSync</span>=<span class="cv">False</span>
<span class="ln">05</span><span class="ck">bUseDynamicResolution</span>=<span class="cv">False</span>
<span class="ln">06</span>
<span class="ln">07</span><span class="cm">; ─── Fullscreen / Resolution ──────────────</span>
<span class="ln">08</span><span class="ck">FullscreenMode</span>=<span class="cv">1</span>               <span class="cm">; 1 = exclusive fullscreen</span>
<span class="ln">09</span><span class="ck">LastConfirmedResolutionSizeX</span>=<span class="cv">1920</span>
<span class="ln">10</span><span class="ck">LastConfirmedResolutionSizeY</span>=<span class="cv">1080</span>
<span class="ln">11</span>
<span class="ln">12</span><span class="cm">; ─── Quality (Competitive / Max FPS) ─────</span>
<span class="ln">13</span><span class="ck">sg.ShadowQuality</span>=<span class="cv">0</span>
<span class="ln">14</span><span class="ck">sg.GlobalIlluminationQuality</span>=<span class="cv">0</span>
<span class="ln">15</span><span class="ck">sg.ReflectionQuality</span>=<span class="cv">0</span>
<span class="ln">16</span><span class="ck">sg.PostProcessQuality</span>=<span class="cv">0</span>
<span class="ln">17</span><span class="ck">sg.TextureQuality</span>=<span class="cv">1</span>          <span class="cm">; 0=Low 1=Med 2=High 3=Epic</span>
<span class="ln">18</span><span class="ck">sg.EffectsQuality</span>=<span class="cv">0</span>
<span class="ln">19</span><span class="ck">sg.ViewDistanceQuality</span>=<span class="cv">1</span>
<span class="ln">20</span><span class="ck">sg.AntiAliasingQuality</span>=<span class="cv">0</span></div>
  </div>
  <div class="warn-block" style="margin-top:16px"><span class="note-icon">⚠️</span><div class="warn-text"><strong>Read-Only is critical.</strong> Fortnite overwrites this file on every launch unless you protect it. Right-click → Properties → tick Read-Only → Apply.</div></div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- NETWORK -->
<section id="network">
  <div class="section-label"><span class="section-label-text">Network &amp; Ping Optimization</span></div>
  <div class="tweak-grid">
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Ethernet Over Wi-Fi</div><div class="tc-desc">Wired = consistent 1–5ms latency. Wi-Fi = variable 20–80ms with spikes. If wiring isn't possible, use Wi-Fi 6 on the 5GHz band exclusively.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-ping">🌐 Ping Fix</div><div class="tc-title">Switch DNS to 1.1.1.1</div><div class="tc-desc">Network Adapter Settings → IPv4 → Custom DNS → <code>1.1.1.1</code> primary, <code>1.0.0.1</code> secondary. Cloudflare DNS is faster than ISP default for most regions.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-ping">🌐 Ping Fix</div><div class="tc-title">Disable Network Throttling</div><div class="tc-desc">Run in Admin PowerShell:<br><code>Set-NetTCPSetting -SettingName internet -AutoTuningLevelLocal disabled</code></div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Close Bandwidth Hogs</div><div class="tc-desc">Before queuing: close browser, Discord video, OneDrive/Dropbox sync, Steam/Epic downloads. All compete for your upload during matches.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Select Nearest Fortnite Server</div><div class="tc-desc">Manually select <em>Recommended Region</em> in matchmaking rather than Auto. Prevents routing to a distant server during off-peak hours.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-ping">🌐 Ping Fix</div><div class="tc-title">Router QoS — Prioritize Gaming</div><div class="tc-desc">In your router settings, enable QoS and set your PC's MAC address as highest priority. Game packets win the bandwidth race against other devices.</div></div>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- HARDWARE -->
<section>
  <div class="section-label"><span class="section-label-text">Hardware &amp; Maintenance</span></div>
  <div class="tweak-grid">
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Install Fortnite on NVMe SSD</div><div class="tc-desc">HDD causes mid-match loading stutters as assets stream in. An NVMe SSD eliminates these entirely. SATA SSD is an acceptable middle ground.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Keep GPU Drivers Current</div><div class="tc-desc">Use GeForce Experience (Nvidia) or Radeon Software (AMD). Outdated GPU drivers are one of the most common causes of random crashes and frame spikes.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Clear Fortnite Shader Cache</div><div class="tc-desc">Delete: <code>%LOCALAPPDATA%\FortniteGame\Saved\Cache</code>. Corrupt shader cache = stutters every time a new visual effect appears. Let it rebuild clean.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Confirm Monitor at Max Hz</div><div class="tc-desc">Settings → System → Display → Advanced Display → verify your monitor shows its correct refresh rate. Windows resets to 60Hz after driver updates — even on 240Hz panels.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Disable Mouse Acceleration</div><div class="tc-desc">Settings → Mouse → Additional Settings → Pointer Options → uncheck <em>Enhance pointer precision</em>. Consistent 1:1 tracking at low DPI (400–800).</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Clean PC &amp; Repaste CPU/GPU</div><div class="tc-desc">Dust causes thermal throttling — CPU and GPU reduce frequency to protect themselves. Clean every 3–6 months and reapply thermal paste annually.</div></div>
  </div>
  <div class="info-row">
    <div class="info-card"><span class="info-icon">⚡</span><span class="info-num">40+</span><span class="info-label">Total Tweaks</span></div>
    <div class="info-card"><span class="info-icon">🎯</span><span class="info-num">~30%</span><span class="info-label">Avg FPS Boost</span></div>
    <div class="info-card"><span class="info-icon">🌐</span><span class="info-num">&lt;5ms</span><span class="info-label">Target Ping</span></div>
    <div class="info-card"><span class="info-icon">🔧</span><span class="info-num">0</span><span class="info-label">Cost</span></div>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- CHECKLIST -->
<section>
  <div class="section-label"><span class="section-label-text">Pre-Game Session Checklist</span></div>
  <div class="checklist">
    <div class="cl-item"><div class="cl-box">✓</div>Close all background apps before launching</div>
    <div class="cl-item"><div class="cl-box">✓</div>Ethernet plugged in or 5GHz Wi-Fi confirmed</div>
    <div class="cl-item"><div class="cl-box">✓</div>Monitor confirmed running at max Hz</div>
    <div class="cl-item"><div class="cl-box">✓</div>Process priority set to High after launch</div>
    <div class="cl-item"><div class="cl-box">✓</div>NVIDIA Reflex → Enabled + Boost active</div>
    <div class="cl-item"><div class="cl-box">✓</div>GameUserSettings.ini still set to Read-Only</div>
    <div class="cl-item"><div class="cl-box">✓</div>No Windows Update actively downloading</div>
    <div class="cl-item"><div class="cl-box">✓</div>Power plan set to High Performance</div>
  </div>
  <div class="tag-row" style="margin-top:20px">
    <span class="tag">DirectX 12</span><span class="tag">NVIDIA Reflex</span><span class="tag">XMP Enabled</span>
    <span class="tag">Shadows Off</span><span class="tag">Effects Low</span><span class="tag">Exclusive Fullscreen</span>
    <span class="tag">VSync Off</span><span class="tag">Read-Only Config</span><span class="tag">Wired Connection</span><span class="tag">1.1.1.1 DNS</span>
  </div>
</section>

<footer>
  <div class="footer-logo">XYLEX TWEAKS</div>
  <div class="footer-note">Built for Fortnite players who want every frame. · Free forever.</div>
</footer>

<script>
/* ═══════════════════════════════════════
   CURSOR
═══════════════════════════════════════ */
const dot = document.getElementById('cursor-dot');
const ring = document.getElementById('cursor-ring');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{mx=e.clientX;my=e.clientY;dot.style.left=mx+'px';dot.style.top=my+'px'});
(function rl(){rx+=(mx-rx)*.14;ry+=(my-ry)*.14;ring.style.left=rx+'px';ring.style.top=ry+'px';requestAnimationFrame(rl)})();
document.querySelectorAll('a,button,.tweak-card,.info-card,.cl-item,.tag').forEach(el=>{
  el.addEventListener('mouseenter',()=>{dot.style.width='16px';dot.style.height='16px';ring.style.width='48px';ring.style.height='48px';ring.style.borderColor='rgba(0,229,255,0.6)'});
  el.addEventListener('mouseleave',()=>{dot.style.width='8px';dot.style.height='8px';ring.style.width='28px';ring.style.height='28px';ring.style.borderColor='rgba(0,255,100,0.5)'});
});

/* ═══════════════════════════════════════
   TRAIL CANVAS
═══════════════════════════════════════ */
const tCanvas=document.getElementById('trail-canvas');
const tCtx=tCanvas.getContext('2d');
function resizeTCanvas(){tCanvas.width=window.innerWidth;tCanvas.height=window.innerHeight}
resizeTCanvas();window.addEventListener('resize',resizeTCanvas);
const tParticles=[];
class TParticle{constructor(x,y){this.x=x;this.y=y;this.life=1;this.size=Math.random()*3.5+1;this.speed=Math.random()*.8+.2;this.vx=(Math.random()-.5)*1.2;this.vy=(Math.random()-.5)*1.2;this.hue=175+Math.random()*20}
update(){this.x+=this.vx;this.y+=this.vy;this.life-=.022*this.speed;this.size*=.98;this.hue+=.5}
draw(c){c.save();c.globalAlpha=this.life*.85;c.shadowBlur=8;c.shadowColor=`hsl(${this.hue},100%,60%)`;c.fillStyle=`hsl(${this.hue},100%,60%)`;c.beginPath();c.arc(this.x,this.y,this.size,0,Math.PI*2);c.fill();c.restore()}}
const tPoints=[];let lx=0,ly=0;
document.addEventListener('mousemove',e=>{
  const x=e.clientX,y=e.clientY;
  tPoints.push({x,y,age:1});if(tPoints.length>60)tPoints.shift();
  const d=Math.hypot(x-lx,y-ly);
  if(d>4){const c=Math.min(3,Math.floor(d/5));for(let i=0;i<c;i++)tParticles.push(new TParticle(x,y));if(tParticles.length>120)tParticles.splice(0,tParticles.length-120);lx=x;ly=y}
});
function drawTrail(){
  tCtx.clearRect(0,0,tCanvas.width,tCanvas.height);
  if(tPoints.length>2){tCtx.save();tCtx.lineCap='round';tCtx.lineJoin='round';
    for(let i=1;i<tPoints.length;i++){const t=i/tPoints.length,p=tPoints[i],pp=tPoints[i-1];
      const hue=175+(1-t)*25,alpha=t*.7,width=t*2.5;
      tCtx.beginPath();tCtx.strokeStyle=`hsla(${hue},100%,60%,${alpha})`;tCtx.lineWidth=width;tCtx.shadowBlur=10;tCtx.shadowColor=`hsla(${hue},100%,70%,${alpha*.6})`;tCtx.moveTo(pp.x,pp.y);tCtx.lineTo(p.x,p.y);tCtx.stroke()}
    tCtx.restore()}
  for(let i=tParticles.length-1;i>=0;i--){const p=tParticles[i];p.update();p.draw(tCtx);if(p.life<=0||p.size<.2)tParticles.splice(i,1)}
  for(let i=tPoints.length-1;i>=0;i--){tPoints[i].age-=.02;if(tPoints[i].age<=0)tPoints.splice(i,1)}
  requestAnimationFrame(drawTrail)}
drawTrail();

/* ═══════════════════════════════════════
   HERO VFX CANVAS
═══════════════════════════════════════ */
const vCanvas=document.getElementById('vfx-canvas');
const vCtx=vCanvas.getContext('2d');
const hero=document.querySelector('.hero');
function resizeVCanvas(){vCanvas.width=hero.offsetWidth;vCanvas.height=hero.offsetHeight}
resizeVCanvas();window.addEventListener('resize',resizeVCanvas);
const W=()=>vCanvas.width,H=()=>vCanvas.height;

/* ── DATA RAIN ── */
const COLS=Math.floor(window.innerWidth/22);
const drops=Array.from({length:COLS},()=>Math.random()*-100);
const CHARS='01XYLEX⚡FPS0MS10240';

/* ── LIGHTNING BOLTS ── */
class Lightning{
  constructor(){this.reset()}
  reset(){this.x=Math.random()*W();this.y=0;this.segs=[];this.alpha=0;this.maxAlpha=.5+Math.random()*.5;this.life=0;this.maxLife=20+Math.random()*15;this.color=Math.random()<.6?'0,255,100':'0,229,255';
    let cx=this.x,cy=0;for(let i=0;i<8+Math.random()*6;i++){cx+=(Math.random()-.5)*80;cy+=Math.random()*60+20;this.segs.push({x:cx,y:cy})}}
  update(){this.life++;if(this.life<4)this.alpha=this.life/4*this.maxAlpha;else if(this.life>this.maxLife-4)this.alpha=(this.maxLife-this.life)/4*this.maxAlpha;else this.alpha=this.maxAlpha}
  draw(c){if(this.life>=this.maxLife)return;c.save();c.strokeStyle=`rgba(${this.color},${this.alpha})`;c.lineWidth=1.5;c.shadowBlur=12;c.shadowColor=`rgba(${this.color},${this.alpha*.5})`;c.beginPath();c.moveTo(this.x,0);for(const s of this.segs)c.lineTo(s.x,s.y);c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

/* ── SCAN LINES ── */
let scanY=0;

/* ── HEX NODES ── */
class HexNode{
  constructor(){this.reset()}
  reset(){this.x=Math.random()*W();this.y=Math.random()*H();this.r=20+Math.random()*20;this.alpha=0;this.life=0;this.maxLife=120+Math.random()*80;this.color=Math.random()<.7?'0,255,100':'0,229,255'}
  update(){this.life++;if(this.life<20)this.alpha=this.life/20*.3;else if(this.life>this.maxLife-20)this.alpha=(this.maxLife-this.life)/20*.3;else this.alpha=.3}
  draw(c){c.save();c.strokeStyle=`rgba(${this.color},${this.alpha*.5})`;c.lineWidth=1;c.shadowBlur=6;c.shadowColor=`rgba(${this.color},${this.alpha*.3})`;c.beginPath();for(let i=0;i<6;i++){const a=i*Math.PI/3,nx=this.x+this.r*Math.cos(a),ny=this.y+this.r*Math.sin(a);i===0?c.moveTo(nx,ny):c.lineTo(nx,ny)}c.closePath();c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

/* ── ENERGY RINGS ── */
class EnergyRing{
  constructor(){this.x=W()/2;this.y=H()/2;this.r=0;this.life=0;this.maxLife=80+Math.random()*40;this.color=Math.random()<.6?'0,255,100':'0,229,255'}
  update(){this.life++;this.r=this.life*(W()*.007)}
  draw(c){const alpha=(1-this.life/this.maxLife)*.4;c.save();c.strokeStyle=`rgba(${this.color},${alpha})`;c.lineWidth=1;c.shadowBlur=8;c.shadowColor=`rgba(${this.color},${alpha*.5})`;c.beginPath();c.arc(this.x,this.y,this.r,0,Math.PI*2);c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

/* ── GRID PULSE LINES ── */
class GridPulse{
  constructor(){this.isH=Math.random()<.5;this.pos=Math.random()*(this.isH?H():W());this.life=0;this.maxLife=60+Math.random()*40;this.color=Math.random()<.7?'0,255,100':'0,229,255'}
  update(){this.life++}
  draw(c){const alpha=(1-this.life/this.maxLife)*.2;c.save();c.strokeStyle=`rgba(${this.color},${alpha})`;c.lineWidth=1;c.shadowBlur=6;c.shadowColor=`rgba(${this.color},${alpha*.5})`;c.beginPath();if(this.isH){c.moveTo(0,this.pos);c.lineTo(W(),this.pos)}else{c.moveTo(this.pos,0);c.lineTo(this.pos,H())}c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

const lightnings=[];
const hexNodes=Array.from({length:8},()=>new HexNode());
const energyRings=[new EnergyRing()];
const gridPulses=[];
let frame=0;

function drawVFX(){
  vCtx.clearRect(0,0,W(),H());
  frame++;

  /* DATA RAIN */
  vCtx.font='13px JetBrains Mono,monospace';
  for(let i=0;i<COLS;i++){
    const ch=CHARS[Math.floor(Math.random()*CHARS.length)];
    const x=i*22,y=drops[i]*22;
    const alpha=Math.random()*.15+.03;
    vCtx.fillStyle=`rgba(0,255,100,${alpha})`;
    if(y>0&&y<H())vCtx.fillText(ch,x,y);
    drops[i]+=.3;
    if(drops[i]*22>H()&&Math.random()>.97)drops[i]=0;
  }

  /* LIGHTNING — spawn every ~120 frames */
  if(frame%120===0&&Math.random()<.7)lightnings.push(new Lightning());
  for(let i=lightnings.length-1;i>=0;i--){lightnings[i].update();lightnings[i].draw(vCtx);if(lightnings[i].done())lightnings.splice(i,1)}

  /* HEX NODES */
  for(let i=0;i<hexNodes.length;i++){hexNodes[i].update();hexNodes[i].draw(vCtx);if(hexNodes[i].done())hexNodes[i]=new HexNode()}

  /* ENERGY RINGS — spawn every 90 frames */
  if(frame%90===0)energyRings.push(new EnergyRing());
  for(let i=energyRings.length-1;i>=0;i--){energyRings[i].update();energyRings[i].draw(vCtx);if(energyRings[i].done())energyRings.splice(i,1)}

  /* GRID PULSES — spawn every 70 frames */
  if(frame%70===0)gridPulses.push(new GridPulse());
  for(let i=gridPulses.length-1;i>=0;i--){gridPulses[i].update();gridPulses[i].draw(vCtx);if(gridPulses[i].done())gridPulses.splice(i,1)}

  /* HORIZONTAL SCAN LINE */
  scanY=(scanY+1.2)%H();
  const sg=vCtx.createLinearGradient(0,scanY-30,0,scanY+30);
  sg.addColorStop(0,'rgba(0,255,100,0)');
  sg.addColorStop(.5,'rgba(0,255,100,0.06)');
  sg.addColorStop(1,'rgba(0,255,100,0)');
  vCtx.fillStyle=sg;vCtx.fillRect(0,scanY-30,W(),60);

  requestAnimationFrame(drawVFX)}
drawVFX();

/* ═══════════════════════════════════════
   SCROLL REVEAL
═══════════════════════════════════════ */
const obs=new IntersectionObserver(entries=>{
  entries.forEach((e,i)=>{if(e.isIntersecting){setTimeout(()=>{e.target.style.opacity='1';e.target.style.transform='translateY(0)'},i*60);obs.unobserve(e.target)}})
},{threshold:.1});
document.querySelectorAll('.tweak-card,.info-card,.cl-item').forEach(el=>{el.style.opacity='0';el.style.transform='translateY(20px)';el.style.transition='opacity .4s ease,transform .4s ease';obs.observe(el)});
</script>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Xylex Tweaks — Fortnite PC Optimization</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;500;600;700;800;900&family=Inter:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  --bg:#020805;--bg2:#040f08;--panel:#071510;--panel2:#0a1c12;
  --border:rgba(0,255,100,0.1);--border-glow:rgba(0,255,100,0.25);
  --g1:#00ff64;--g2:#00c44f;--g3:#009938;
  --teal:#00e5ff;--teal2:#00b8d4;
  --text:#a8c4b0;--text-dim:#4a6650;--white:#e8f5ec;
}
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font-family:'Inter',sans-serif;font-size:14px;line-height:1.6;overflow-x:hidden;cursor:none}
a{color:inherit;text-decoration:none}

/* CURSOR */
#cursor-dot{position:fixed;width:8px;height:8px;background:var(--g1);border-radius:50%;pointer-events:none;z-index:99999;transform:translate(-50%,-50%);box-shadow:0 0 12px var(--g1),0 0 24px rgba(0,255,100,0.5);transition:width .15s,height .15s,background .15s}
#cursor-ring{position:fixed;width:28px;height:28px;border:1.5px solid rgba(0,255,100,0.5);border-radius:50%;pointer-events:none;z-index:99998;transform:translate(-50%,-50%);transition:width .2s,height .2s,border-color .2s}
#trail-canvas{position:fixed;inset:0;pointer-events:none;z-index:9999}
#vfx-canvas{position:absolute;inset:0;pointer-events:none;z-index:1}

/* BACKGROUND */
.grid-bg{position:fixed;inset:0;background-image:linear-gradient(rgba(0,255,100,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,255,100,0.03) 1px,transparent 1px);background-size:48px 48px;pointer-events:none;z-index:0}
.grid-bg::after{content:'';position:absolute;inset:0;background:radial-gradient(ellipse 70% 60% at 50% 0%,rgba(0,255,100,0.04) 0%,transparent 70%)}
.scanlines{position:fixed;inset:0;background:repeating-linear-gradient(0deg,transparent,transparent 2px,rgba(0,0,0,0.07) 2px,rgba(0,0,0,0.07) 4px);pointer-events:none;z-index:1}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:1000;display:flex;align-items:center;justify-content:space-between;padding:0 48px;height:60px;background:rgba(2,8,5,0.88);backdrop-filter:blur(20px);border-bottom:1px solid var(--border)}
.nav-logo{font-family:'Orbitron',sans-serif;font-size:16px;font-weight:800;color:var(--g1);letter-spacing:3px;text-transform:uppercase;text-shadow:0 0 20px rgba(0,255,100,0.6);display:flex;align-items:center;gap:10px}
.logo-dot{width:8px;height:8px;background:var(--g1);border-radius:50%;box-shadow:0 0 10px var(--g1);animation:pulse-dot 2s ease-in-out infinite}
@keyframes pulse-dot{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.5;transform:scale(.7)}}
.nav-links{display:flex;gap:32px;list-style:none}
.nav-links a{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--text-dim);letter-spacing:2px;text-transform:uppercase;transition:color .2s;position:relative}
.nav-links a::after{content:'';position:absolute;bottom:-4px;left:0;right:0;height:1px;background:var(--g1);transform:scaleX(0);transition:transform .2s;box-shadow:0 0 8px var(--g1)}
.nav-links a:hover{color:var(--g1)}.nav-links a:hover::after{transform:scaleX(1)}
.nav-badge{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--bg);background:var(--g1);padding:5px 14px;border-radius:2px;letter-spacing:1px;font-weight:600;text-transform:uppercase;box-shadow:0 0 16px rgba(0,255,100,0.4);transition:box-shadow .2s;cursor:none}
.nav-badge:hover{box-shadow:0 0 28px rgba(0,255,100,0.7)}

/* ═══════════ HERO ═══════════ */
.hero{position:relative;z-index:2;min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:100px 24px 80px;overflow:hidden}

/* orbiting rings */
.ring{position:absolute;border-radius:50%;border:1px solid;pointer-events:none}
.ring-1{width:500px;height:500px;border-color:rgba(0,255,100,0.07);animation:spin-cw 20s linear infinite}
.ring-2{width:700px;height:700px;border-color:rgba(0,229,255,0.05);animation:spin-ccw 28s linear infinite}
.ring-3{width:900px;height:900px;border-color:rgba(0,255,100,0.04);animation:spin-cw 40s linear infinite}
.ring-4{width:1100px;height:1100px;border-color:rgba(0,229,255,0.03);animation:spin-ccw 55s linear infinite}
@keyframes spin-cw{to{transform:rotate(360deg)}}
@keyframes spin-ccw{to{transform:rotate(-360deg)}}

/* ring tick marks */
.ring::before{content:'';position:absolute;top:-3px;left:50%;width:6px;height:6px;background:var(--g1);border-radius:50%;transform:translateX(-50%);box-shadow:0 0 10px var(--g1),0 0 20px var(--g1)}

/* central glow burst */
.hero-glow-core{position:absolute;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(0,255,100,0.12) 0%,rgba(0,229,255,0.04) 40%,transparent 70%);pointer-events:none;animation:breathe 4s ease-in-out infinite}
@keyframes breathe{0%,100%{transform:scale(1);opacity:1}50%{transform:scale(1.15);opacity:.7}}

/* hero badge */
.hero-tag{font-family:'JetBrains Mono',monospace;font-size:11px;letter-spacing:3px;text-transform:uppercase;color:var(--g2);border:1px solid rgba(0,196,79,0.3);padding:6px 18px;border-radius:2px;margin-bottom:32px;background:rgba(0,196,79,0.06);display:inline-block;position:relative;z-index:3;animation:fadein-up .8s ease both}
@keyframes fadein-up{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}

/* ═══ TITLE ANIMATION ═══ */
.hero-title{font-family:'Orbitron',sans-serif;font-size:clamp(48px,10vw,108px);font-weight:900;line-height:.95;letter-spacing:-2px;margin-bottom:8px;position:relative;z-index:3}

/* XYLEX word — glitch + scanline reveal + neon */
.title-xylex{display:block;color:var(--g1);position:relative;animation:title-appear .6s ease .3s both}
@keyframes title-appear{from{opacity:0;transform:translateY(-20px) skewX(-5deg)}to{opacity:1;transform:none}}

.title-xylex .char{display:inline-block;animation:char-drop .5s ease both}
.title-xylex .char:nth-child(1){animation-delay:.4s}
.title-xylex .char:nth-child(2){animation-delay:.5s}
.title-xylex .char:nth-child(3){animation-delay:.6s}
.title-xylex .char:nth-child(4){animation-delay:.7s}
.title-xylex .char:nth-child(5){animation-delay:.8s}
@keyframes char-drop{0%{opacity:0;transform:translateY(-40px) scaleY(1.4);filter:blur(8px)}60%{opacity:1;transform:translateY(4px) scaleY(.95)}100%{transform:none;filter:none}}

/* glitch layers */
.title-xylex::before,.title-xylex::after{content:'XYLEX';position:absolute;top:0;left:0;right:0;font-family:'Orbitron',sans-serif;font-size:inherit;font-weight:900;pointer-events:none}
.title-xylex::before{color:var(--teal);animation:glitch-1 4s infinite;clip-path:polygon(0 20%,100% 20%,100% 35%,0 35%)}
.title-xylex::after{color:#ff003c;animation:glitch-2 4s infinite;clip-path:polygon(0 60%,100% 60%,100% 75%,0 75%)}
@keyframes glitch-1{0%,90%,100%{transform:none;opacity:0}91%{transform:translateX(-4px);opacity:.7}92%{transform:translateX(4px);opacity:.5}93%{transform:translateX(-2px);opacity:.8}94%,100%{transform:none;opacity:0}}
@keyframes glitch-2{0%,88%,100%{transform:none;opacity:0}89%{transform:translateX(4px);opacity:.6}90%{transform:translateX(-4px);opacity:.4}91%{transform:none;opacity:0}}

/* neon glow pulse on XYLEX */
.title-xylex{text-shadow:0 0 20px rgba(0,255,100,0.8),0 0 60px rgba(0,255,100,0.4),0 0 120px rgba(0,255,100,0.15);animation:title-appear .6s ease .3s both,neon-breathe 3s ease-in-out 1.5s infinite}
@keyframes neon-breathe{0%,100%{text-shadow:0 0 20px rgba(0,255,100,0.8),0 0 60px rgba(0,255,100,0.4),0 0 120px rgba(0,255,100,0.15)}50%{text-shadow:0 0 40px rgba(0,255,100,1),0 0 80px rgba(0,255,100,0.6),0 0 160px rgba(0,255,100,0.25),0 0 240px rgba(0,229,255,0.1)}}

/* TWEAKS word */
.title-tweaks{display:block;color:var(--white);letter-spacing:8px;animation:tweaks-appear .7s ease .9s both;position:relative}
@keyframes tweaks-appear{from{opacity:0;letter-spacing:32px;filter:blur(12px)}to{opacity:1;letter-spacing:8px;filter:none}}

/* underscore blink */
.title-cursor{display:inline-block;color:var(--g1);animation:blink .9s step-end infinite;margin-left:4px}
@keyframes blink{0%,100%{opacity:1}50%{opacity:0}}

/* scan line sweep on title */
.title-scanwipe{position:absolute;inset:0;background:linear-gradient(to bottom,transparent 0%,rgba(0,255,100,0.08) 50%,transparent 100%);height:60px;animation:scan-wipe 3s ease 1s both}
@keyframes scan-wipe{from{top:-60px;opacity:1}to{top:120%;opacity:0}}

.hero-sub{font-size:15px;color:var(--text-dim);max-width:480px;margin:24px auto 40px;font-weight:300;line-height:1.8;position:relative;z-index:3;animation:fadein-up .8s ease 1.2s both}
.hero-sub span{color:var(--g2);font-weight:500}

.hero-ctas{display:flex;gap:14px;flex-wrap:wrap;justify-content:center;margin-bottom:56px;position:relative;z-index:3;animation:fadein-up .8s ease 1.4s both}
.btn-primary{font-family:'JetBrains Mono',monospace;font-size:12px;font-weight:600;letter-spacing:2px;text-transform:uppercase;background:var(--g1);color:#020805;padding:14px 32px;border-radius:3px;border:none;box-shadow:0 0 24px rgba(0,255,100,0.4),inset 0 1px 0 rgba(255,255,255,0.2);cursor:none;transition:box-shadow .2s,transform .1s;position:relative;overflow:hidden}
.btn-primary::before{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(255,255,255,0.1) 0%,transparent 60%)}
.btn-primary:hover{box-shadow:0 0 40px rgba(0,255,100,0.7),inset 0 1px 0 rgba(255,255,255,0.2);transform:translateY(-1px)}
.btn-secondary{font-family:'JetBrains Mono',monospace;font-size:12px;font-weight:500;letter-spacing:2px;text-transform:uppercase;background:transparent;color:var(--g2);padding:14px 32px;border-radius:3px;border:1px solid var(--border-glow);cursor:none;transition:background .2s,box-shadow .2s}
.btn-secondary:hover{background:rgba(0,255,100,0.05);box-shadow:0 0 20px rgba(0,255,100,0.15)}

.hero-stats{display:flex;gap:0;border:1px solid var(--border);border-radius:4px;overflow:hidden;background:var(--panel);position:relative;z-index:3;animation:fadein-up .8s ease 1.6s both}
.hstat{padding:16px 32px;text-align:center;border-right:1px solid var(--border);position:relative}
.hstat:last-child{border-right:none}
.hstat-num{font-family:'Orbitron',sans-serif;font-size:28px;font-weight:700;color:var(--g1);display:block;line-height:1;text-shadow:0 0 20px rgba(0,255,100,0.4)}
.hstat-lbl{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--text-dim);letter-spacing:1.5px;text-transform:uppercase;margin-top:4px;display:block}

/* floating energy orbs */
.orb{position:absolute;border-radius:50%;pointer-events:none;filter:blur(1px)}
.orb-1{width:6px;height:6px;background:var(--g1);box-shadow:0 0 12px var(--g1),0 0 24px rgba(0,255,100,0.5);animation:orb-float-1 7s ease-in-out infinite}
.orb-2{width:4px;height:4px;background:var(--teal);box-shadow:0 0 10px var(--teal);animation:orb-float-2 5s ease-in-out infinite}
.orb-3{width:5px;height:5px;background:var(--g2);box-shadow:0 0 10px var(--g2);animation:orb-float-3 9s ease-in-out infinite}
.orb-4{width:3px;height:3px;background:var(--teal);box-shadow:0 0 8px var(--teal);animation:orb-float-4 6s ease-in-out infinite}
.orb-5{width:5px;height:5px;background:var(--g1);box-shadow:0 0 12px var(--g1);animation:orb-float-5 8s ease-in-out infinite}
.orb-6{width:4px;height:4px;background:#ff003c;box-shadow:0 0 8px #ff003c;animation:orb-float-6 11s ease-in-out infinite}

@keyframes orb-float-1{0%{transform:translate(0,0)}25%{transform:translate(80px,-120px)}50%{transform:translate(-40px,-200px)}75%{transform:translate(120px,-80px)}100%{transform:translate(0,0)}}
@keyframes orb-float-2{0%{transform:translate(0,0)}33%{transform:translate(-100px,-80px)}66%{transform:translate(60px,-160px)}100%{transform:translate(0,0)}}
@keyframes orb-float-3{0%{transform:translate(0,0)}20%{transform:translate(140px,-60px)}60%{transform:translate(-80px,-180px)}100%{transform:translate(0,0)}}
@keyframes orb-float-4{0%{transform:translate(0,0)}40%{transform:translate(-120px,-100px)}70%{transform:translate(40px,-140px)}100%{transform:translate(0,0)}}
@keyframes orb-float-5{0%{transform:translate(0,0)}30%{transform:translate(100px,-140px)}65%{transform:translate(-60px,-80px)}100%{transform:translate(0,0)}}
@keyframes orb-float-6{0%{transform:translate(0,0)}45%{transform:translate(-80px,-200px)}80%{transform:translate(60px,-60px)}100%{transform:translate(0,0)}}

/* corner decorations */
.corner{position:absolute;width:60px;height:60px;pointer-events:none}
.corner-tl{top:80px;left:40px;border-top:2px solid rgba(0,255,100,0.4);border-left:2px solid rgba(0,255,100,0.4);animation:corner-pulse 3s ease-in-out infinite}
.corner-tr{top:80px;right:40px;border-top:2px solid rgba(0,229,255,0.4);border-right:2px solid rgba(0,229,255,0.4);animation:corner-pulse 3s ease-in-out infinite .5s}
.corner-bl{bottom:80px;left:40px;border-bottom:2px solid rgba(0,255,100,0.3);border-left:2px solid rgba(0,255,100,0.3);animation:corner-pulse 3s ease-in-out infinite 1s}
.corner-br{bottom:80px;right:40px;border-bottom:2px solid rgba(0,229,255,0.3);border-right:2px solid rgba(0,229,255,0.3);animation:corner-pulse 3s ease-in-out infinite 1.5s}
@keyframes corner-pulse{0%,100%{opacity:.4}50%{opacity:1}}
/* corner dots */
.corner::before,.corner::after{content:'';position:absolute;width:5px;height:5px;border-radius:50%;background:currentColor}
.corner-tl::before{top:-2px;left:-2px;color:var(--g1);box-shadow:0 0 8px var(--g1)}
.corner-tl::after{bottom:0;right:0;color:var(--g1);width:3px;height:3px}
.corner-tr::before{top:-2px;right:-2px;color:var(--teal);box-shadow:0 0 8px var(--teal)}
.corner-tr::after{bottom:0;left:0;color:var(--teal);width:3px;height:3px}
.corner-bl::before{bottom:-2px;left:-2px;color:var(--g2);box-shadow:0 0 8px var(--g2)}
.corner-br::before{bottom:-2px;right:-2px;color:var(--teal2);box-shadow:0 0 8px var(--teal2)}

/* side lines */
.side-line{position:absolute;pointer-events:none}
.side-line-l{left:80px;top:20%;bottom:20%;width:1px;background:linear-gradient(to bottom,transparent,rgba(0,255,100,0.2),transparent);animation:side-glow 4s ease-in-out infinite}
.side-line-r{right:80px;top:20%;bottom:20%;width:1px;background:linear-gradient(to bottom,transparent,rgba(0,229,255,0.15),transparent);animation:side-glow 4s ease-in-out infinite .8s}
@keyframes side-glow{0%,100%{opacity:.4}50%{opacity:1}}

/* data stream particles — canvas handles these */

/* scroll hint */
.scroll-hint{position:absolute;bottom:32px;left:50%;transform:translateX(-50%);display:flex;flex-direction:column;align-items:center;gap:6px;font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:2px;color:var(--text-dim);text-transform:uppercase;animation:fade-bounce 2.5s ease-in-out infinite}
@keyframes fade-bounce{0%,100%{opacity:.4;transform:translateX(-50%) translateY(0)}50%{opacity:1;transform:translateX(-50%) translateY(6px)}}
.scroll-line{width:1px;height:40px;background:linear-gradient(to bottom,var(--g1),transparent)}

/* ═══════════ REST OF PAGE ═══════════ */
section{position:relative;z-index:2;padding:80px 48px;max-width:1200px;margin:0 auto}
.section-label{display:flex;align-items:center;gap:14px;margin-bottom:48px}
.section-label::before,.section-label::after{content:'';flex:1;height:1px}
.section-label::before{background:linear-gradient(to right,transparent,var(--border))}
.section-label::after{background:linear-gradient(to left,transparent,var(--border))}
.section-label-text{font-family:'JetBrains Mono',monospace;font-size:11px;letter-spacing:3px;color:var(--g2);text-transform:uppercase;white-space:nowrap;display:flex;align-items:center;gap:8px}
.section-label-text::before{content:'//';color:var(--text-dim)}

.tweak-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(320px,1fr));gap:12px}
.tweak-card{background:var(--panel);border:1px solid var(--border);border-radius:4px;padding:20px 22px;position:relative;overflow:hidden;transition:border-color .25s,transform .2s,box-shadow .25s}
.tweak-card::before{content:'';position:absolute;top:0;left:0;width:2px;height:100%;background:var(--g1);box-shadow:0 0 12px var(--g1);opacity:0;transition:opacity .25s}
.tweak-card:hover{border-color:var(--border-glow);transform:translateY(-2px);box-shadow:0 8px 32px rgba(0,0,0,0.4),0 0 24px rgba(0,255,100,0.06)}
.tweak-card:hover::before{opacity:1}
.tweak-card::after{content:'';position:absolute;top:0;right:0;width:60px;height:60px;background:radial-gradient(circle at top right,rgba(0,255,100,0.06),transparent 70%);pointer-events:none}

.impact-chip{display:inline-flex;align-items:center;gap:5px;font-family:'JetBrains Mono',monospace;font-size:9px;font-weight:600;letter-spacing:1.5px;text-transform:uppercase;padding:3px 9px;border-radius:2px;margin-bottom:10px}
.chip-high{background:rgba(0,255,100,0.12);color:var(--g1);border:1px solid rgba(0,255,100,0.2)}
.chip-med{background:rgba(255,200,0,0.1);color:#ffc800;border:1px solid rgba(255,200,0,0.2)}
.chip-ping{background:rgba(0,229,255,0.1);color:var(--teal);border:1px solid rgba(0,229,255,0.2)}

.tc-title{font-family:'Orbitron',sans-serif;font-size:13px;font-weight:600;color:var(--white);margin-bottom:8px;letter-spacing:.5px}
.tc-desc{font-size:12.5px;color:var(--text-dim);line-height:1.55}
.tc-desc code{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--g2);background:rgba(0,196,79,0.08);padding:1px 5px;border-radius:2px}

.code-showcase{background:#010604;border:1px solid var(--border);border-radius:6px;overflow:hidden;margin-top:40px}
.code-topbar{display:flex;align-items:center;gap:10px;padding:12px 18px;border-bottom:1px solid var(--border);background:var(--panel)}
.dot-r{width:10px;height:10px;border-radius:50%;background:#ff5f57}
.dot-y{width:10px;height:10px;border-radius:50%;background:#febc2e}
.dot-g{width:10px;height:10px;border-radius:50%;background:var(--g2)}
.code-filename{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--text-dim);margin-left:8px;letter-spacing:1px}
.code-body-main{padding:24px 28px;font-family:'JetBrains Mono',monospace;font-size:12.5px;line-height:1.9;color:var(--text);overflow-x:auto;white-space:pre}
.code-body-main .cm{color:#3a5c40}.code-body-main .ck{color:var(--g2)}.code-body-main .cv{color:var(--g1);text-shadow:0 0 8px rgba(0,255,100,0.3)}.code-body-main .ln{color:#1e3325;margin-right:20px;user-select:none}

.settings-wrap{border:1px solid var(--border);border-radius:6px;overflow:hidden}
.settings-wrap table{width:100%;border-collapse:collapse}
.settings-wrap th{font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--text-dim);padding:10px 18px;text-align:left;background:var(--panel2);border-bottom:1px solid var(--border)}
.settings-wrap td{padding:11px 18px;font-size:13px;border-bottom:1px solid rgba(0,255,100,0.04);vertical-align:middle}
.settings-wrap tr:last-child td{border-bottom:none}.settings-wrap tr:hover td{background:rgba(0,255,100,0.025)}
.td-name{color:var(--white);font-weight:500}.td-val{font-family:'JetBrains Mono',monospace;font-size:12px}
.val-on{color:var(--g1)}.val-off{color:#ff4757}.val-mid{color:#ffc800}.td-note{color:var(--text-dim);font-size:12px}

.info-row{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:12px;margin-top:48px}
.info-card{background:var(--panel);border:1px solid var(--border);border-radius:4px;padding:22px 20px;text-align:center;transition:border-color .25s,box-shadow .25s}
.info-card:hover{border-color:var(--border-glow);box-shadow:0 0 24px rgba(0,255,100,0.07)}
.info-icon{font-size:28px;margin-bottom:12px;display:block}
.info-num{font-family:'Orbitron',sans-serif;font-size:32px;font-weight:800;color:var(--g1);display:block;line-height:1;text-shadow:0 0 20px rgba(0,255,100,0.35)}
.info-label{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--text-dim);letter-spacing:1.5px;text-transform:uppercase;margin-top:6px;display:block}

.note-block{display:flex;gap:14px;align-items:flex-start;background:rgba(0,229,255,0.04);border:1px solid rgba(0,229,255,0.15);border-radius:4px;padding:16px 18px;margin:20px 0}
.note-icon{font-size:18px;flex-shrink:0;margin-top:1px}
.note-text{font-size:13px;color:rgba(0,229,255,0.8);line-height:1.55}
.note-text strong{color:var(--teal)}
.warn-block{display:flex;gap:14px;align-items:flex-start;background:rgba(255,200,0,0.04);border:1px solid rgba(255,200,0,0.18);border-radius:4px;padding:16px 18px;margin:20px 0}
.warn-text{font-size:13px;color:rgba(255,200,0,0.8);line-height:1.55}
.warn-text strong{color:#ffc800}

footer{position:relative;z-index:2;border-top:1px solid var(--border);padding:32px 48px;display:flex;align-items:center;justify-content:space-between}
.footer-logo{font-family:'Orbitron',sans-serif;font-size:14px;font-weight:800;color:var(--g1);letter-spacing:3px;text-shadow:0 0 16px rgba(0,255,100,0.4)}
.footer-note{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--text-dim);letter-spacing:1px}

.section-divider{position:relative;z-index:2;max-width:1200px;margin:0 auto;padding:0 48px}
.divider-line{height:1px;background:linear-gradient(90deg,transparent,var(--border) 20%,var(--border) 80%,transparent)}

.checklist{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:8px}
.cl-item{display:flex;align-items:center;gap:10px;font-size:13px;color:var(--text);background:var(--panel);border:1px solid var(--border);border-radius:3px;padding:10px 14px;transition:border-color .2s}
.cl-item:hover{border-color:var(--border-glow)}
.cl-box{width:18px;height:18px;border:1.5px solid var(--g3);border-radius:3px;display:flex;align-items:center;justify-content:center;font-size:10px;color:var(--g1);flex-shrink:0;box-shadow:0 0 6px rgba(0,255,100,0.2)}

.tag-row{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
.tag{font-family:'JetBrains Mono',monospace;font-size:10px;padding:4px 10px;border:1px solid var(--border);border-radius:2px;color:var(--text-dim);letter-spacing:1px;transition:all .2s}
.tag:hover{color:var(--g1);border-color:var(--border-glow);background:rgba(0,255,100,0.05)}

@media(max-width:768px){nav{padding:0 20px}.nav-links{display:none}section{padding:60px 20px}footer{flex-direction:column;gap:12px;text-align:center}.checklist{grid-template-columns:1fr}}
</style>
</head>
<body>

<div class="grid-bg"></div>
<div class="scanlines"></div>
<div id="cursor-dot"></div>
<div id="cursor-ring"></div>
<canvas id="trail-canvas"></canvas>

<!-- NAV -->
<nav>
  <div class="nav-logo"><div class="logo-dot"></div>XYLEX TWEAKS</div>
  <ul class="nav-links">
    <li><a href="#tweaks">Tweaks</a></li>
    <li><a href="#ingame">In-Game</a></li>
    <li><a href="#network">Network</a></li>
    <li><a href="#config">Config</a></li>
  </ul>
  <a class="nav-badge" href="#tweaks">Get Started</a>
</nav>

<!-- ════════════════════ HERO ════════════════════ -->
<section class="hero" style="max-width:100%;padding-left:48px;padding-right:48px" id="home">
  <!-- VFX canvas for hero only -->
  <canvas id="vfx-canvas"></canvas>

  <!-- Orbiting rings -->
  <div class="ring ring-1"></div>
  <div class="ring ring-2"></div>
  <div class="ring ring-3"></div>
  <div class="ring ring-4"></div>

  <!-- Central glow -->
  <div class="hero-glow-core"></div>

  <!-- Corner decorations -->
  <div class="corner corner-tl"></div>
  <div class="corner corner-tr"></div>
  <div class="corner corner-bl"></div>
  <div class="corner corner-br"></div>

  <!-- Side lines -->
  <div class="side-line side-line-l"></div>
  <div class="side-line side-line-r"></div>

  <!-- Floating orbs -->
  <div class="orb orb-1" style="left:15%;top:30%"></div>
  <div class="orb orb-2" style="right:18%;top:25%"></div>
  <div class="orb orb-3" style="left:25%;top:65%"></div>
  <div class="orb orb-4" style="right:22%;top:60%"></div>
  <div class="orb orb-5" style="left:8%;top:50%"></div>
  <div class="orb orb-6" style="right:10%;top:45%"></div>

  <!-- Tag -->
  <div class="hero-tag">⚡ Fortnite PC Optimization Suite v2</div>

  <!-- ANIMATED TITLE -->
  <h1 class="hero-title">
    <span class="title-xylex">
      <div class="title-scanwipe"></div>
      <span class="char">X</span><span class="char">Y</span><span class="char">L</span><span class="char">E</span><span class="char">X</span>
    </span>
    <span class="title-tweaks">TWEAKS<span class="title-cursor">_</span></span>
  </h1>

  <p class="hero-sub">Max your FPS. Kill your ping. <span>Zero stutter.</span><br>Every tweak you need — Windows, GPU, config, and beyond.</p>

  <div class="hero-ctas">
    <a class="btn-primary" href="#tweaks">Explore Tweaks</a>
    <a class="btn-secondary" href="#config">Config File</a>
  </div>

  <div class="hero-stats">
    <div class="hstat"><span class="hstat-num">40+</span><span class="hstat-lbl">Tweaks</span></div>
    <div class="hstat"><span class="hstat-num">6</span><span class="hstat-lbl">Categories</span></div>
    <div class="hstat"><span class="hstat-num">0ms</span><span class="hstat-lbl">Target Delay</span></div>
    <div class="hstat"><span class="hstat-num">∞</span><span class="hstat-lbl">Max FPS</span></div>
  </div>

  <div class="scroll-hint"><div class="scroll-line"></div>Scroll</div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- WINDOWS TWEAKS -->
<section id="tweaks">
  <div class="section-label"><span class="section-label-text">Windows System Tweaks</span></div>
  <div class="warn-block">
    <span class="note-icon">⚠️</span>
    <div class="warn-text"><strong>Before anything:</strong> Create a System Restore Point — search "Create a restore point" in Start. Some tweaks touch system files; this keeps you safe.</div>
  </div>
  <div class="tweak-grid">
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">High Performance Power Plan</div><div class="tc-desc">Open Admin PowerShell and run:<br><br><code>powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c</code><br><br>Stops Windows from throttling your CPU frequency mid-game.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Hardware GPU Scheduling (HAGS)</div><div class="tc-desc">Settings → System → Display → Graphics → <code>Hardware-accelerated GPU scheduling</code> → On. Reduces CPU-to-GPU command latency. Reboot after enabling.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Disable Xbox Game Bar &amp; DVR</div><div class="tc-desc">Settings → Gaming → Xbox Game Bar → Off. Then Gaming → Captures → Off. Background recording eats GPU memory bandwidth and spikes frame time.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Disable Fullscreen Optimizations</div><div class="tc-desc">Right-click <code>FortniteClient-Win64-Shipping.exe</code> → Properties → Compatibility → check both <em>Disable fullscreen optimizations</em> and <em>Run as administrator</em>.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Set Process Priority to High</div><div class="tc-desc">After launching Fortnite: Task Manager → Details tab → right-click <code>FortniteClient-Win64-Shipping.exe</code> → Set Priority → <em>High</em>. More CPU time for your game.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Strip Windows Visual Effects</div><div class="tc-desc">Search <code>Adjust the appearance and performance of Windows</code> → select <em>Adjust for best performance</em>. Eliminates animations consuming CPU during gameplay.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Kill Startup Programs</div><div class="tc-desc">Task Manager → Startup tab → disable everything non-essential. Discord, Spotify, OneDrive, Teams — all eating RAM before you even load in.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Enable XMP / EXPO in BIOS</div><div class="tc-desc">Restart → DEL or F2 → find <em>XMP</em> (Intel) or <em>EXPO</em> (AMD) → Enable. Runs RAM at rated speed (e.g. 3200MHz instead of 2133MHz). Massive Fortnite FPS gain.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Block Auto-Updates During Gaming</div><div class="tc-desc">Settings → Windows Update → Advanced Options → Active Hours → set to your gaming window. Prevents update downloads from spiking CPU and disk mid-match.</div></div>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- IN-GAME SETTINGS -->
<section id="ingame">
  <div class="section-label"><span class="section-label-text">In-Game Settings</span></div>
  <div class="settings-wrap">
    <table>
      <thead><tr><th>Setting</th><th>Value</th><th>Reason</th></tr></thead>
      <tbody>
        <tr><td class="td-name">Window Mode</td><td class="td-val val-on">Fullscreen</td><td class="td-note">Exclusive fullscreen = minimum input lag vs. borderless</td></tr>
        <tr><td class="td-name">Resolution</td><td class="td-val val-on">Native (1920×1080)</td><td class="td-note">Match monitor native — sharpest image</td></tr>
        <tr><td class="td-name">Frame Rate Limit</td><td class="td-val val-on">Match monitor Hz</td><td class="td-note">Set to 144, 240, or Unlimited</td></tr>
        <tr><td class="td-name">3D Resolution</td><td class="td-val val-on">100%</td><td class="td-note">Never lower — blurs everything and hurts visibility</td></tr>
        <tr><td class="td-name">View Distance</td><td class="td-val val-mid">Near / Medium</td><td class="td-note">Biggest FPS gain. Near is fully viable competitively</td></tr>
        <tr><td class="td-name">Shadows</td><td class="td-val val-off">Off</td><td class="td-note">Largest single GPU drain. Off = cleaner + more FPS</td></tr>
        <tr><td class="td-name">Anti-Aliasing</td><td class="td-val val-off">Off</td><td class="td-note">Off = max FPS on sharp monitors; Epic if you want TSR</td></tr>
        <tr><td class="td-name">Textures</td><td class="td-val val-mid">Medium</td><td class="td-note">Low VRAM impact; medium looks fine</td></tr>
        <tr><td class="td-name">Effects Quality</td><td class="td-val val-off">Low</td><td class="td-note">Particle effects destroy FPS in fights — always Low</td></tr>
        <tr><td class="td-name">Post Processing</td><td class="td-val val-off">Low</td><td class="td-note">Removes bloom, depth of field, and film grain</td></tr>
        <tr><td class="td-name">Motion Blur</td><td class="td-val val-off">Off</td><td class="td-note">Adds latency and obscures targets</td></tr>
        <tr><td class="td-name">Rendering Mode</td><td class="td-val val-on">DirectX 12</td><td class="td-note">Better multi-threaded GPU use on modern hardware</td></tr>
        <tr><td class="td-name">NVIDIA Reflex</td><td class="td-val val-on">Enabled + Boost</td><td class="td-note">Single biggest latency reduction available in-game</td></tr>
        <tr><td class="td-name">VSync</td><td class="td-val val-off">Off</td><td class="td-note">Adds 1–2 frames of delay. Never use without G-Sync</td></tr>
        <tr><td class="td-name">Show FPS</td><td class="td-val val-on">On</td><td class="td-note">Always monitor your actual performance</td></tr>
      </tbody>
    </table>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- NVIDIA -->
<section>
  <div class="section-label"><span class="section-label-text">NVIDIA Control Panel</span></div>
  <div class="note-block">
    <span class="note-icon">💡</span>
    <div class="note-text"><strong>AMD Users:</strong> Radeon Software → Gaming → Fortnite: Anti-Lag = Enabled, Chill = Off, Image Sharpening = On, Texture Filtering = Performance.</div>
  </div>
  <div class="settings-wrap">
    <table>
      <thead><tr><th>Setting (3D Settings → Manage 3D Settings)</th><th>Value</th></tr></thead>
      <tbody>
        <tr><td class="td-name">Image Sharpening</td><td class="td-val val-on">On — Sharpening 0.50, Ignore Film Grain 0.17</td></tr>
        <tr><td class="td-name">Low Latency Mode</td><td class="td-val val-on">Ultra</td></tr>
        <tr><td class="td-name">Max Frame Rate</td><td class="td-val val-on">Set to your monitor's Hz</td></tr>
        <tr><td class="td-name">Power Management Mode</td><td class="td-val val-on">Prefer Maximum Performance</td></tr>
        <tr><td class="td-name">Texture Filtering — Quality</td><td class="td-val val-on">High Performance</td></tr>
        <tr><td class="td-name">Threaded Optimization</td><td class="td-val val-on">On</td></tr>
        <tr><td class="td-name">Vertical Sync</td><td class="td-val val-off">Off</td></tr>
        <tr><td class="td-name">Triple Buffering</td><td class="td-val val-off">Off</td></tr>
        <tr><td class="td-name">Antialiasing — FXAA</td><td class="td-val val-off">Off</td></tr>
        <tr><td class="td-name">Antialiasing — Mode</td><td class="td-val val-mid">Application-controlled</td></tr>
      </tbody>
    </table>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- CONFIG -->
<section id="config">
  <div class="section-label"><span class="section-label-text">GameUserSettings.ini Config</span></div>
  <p style="color:var(--text-dim);font-size:13px;margin-bottom:8px">Navigate to the path below, open in Notepad, paste these values, then right-click → Properties → <strong style="color:var(--g2)">check Read-Only</strong>.</p>
  <div class="code-showcase">
    <div class="code-topbar"><div class="dot-r"></div><div class="dot-y"></div><div class="dot-g"></div><span class="code-filename">%LOCALAPPDATA%\FortniteGame\Saved\Config\WindowsClient\GameUserSettings.ini</span></div>
    <div class="code-body-main"><span class="ln">01</span><span class="cm">; ─── Frame Rate Control ───────────────────</span>
<span class="ln">02</span><span class="ck">bSmoothFrameRate</span>=<span class="cv">False</span>
<span class="ln">03</span><span class="ck">FrameRateLimit</span>=<span class="cv">0.000000</span>         <span class="cm">; 0 = uncapped</span>
<span class="ln">04</span><span class="ck">bUseVSync</span>=<span class="cv">False</span>
<span class="ln">05</span><span class="ck">bUseDynamicResolution</span>=<span class="cv">False</span>
<span class="ln">06</span>
<span class="ln">07</span><span class="cm">; ─── Fullscreen / Resolution ──────────────</span>
<span class="ln">08</span><span class="ck">FullscreenMode</span>=<span class="cv">1</span>               <span class="cm">; 1 = exclusive fullscreen</span>
<span class="ln">09</span><span class="ck">LastConfirmedResolutionSizeX</span>=<span class="cv">1920</span>
<span class="ln">10</span><span class="ck">LastConfirmedResolutionSizeY</span>=<span class="cv">1080</span>
<span class="ln">11</span>
<span class="ln">12</span><span class="cm">; ─── Quality (Competitive / Max FPS) ─────</span>
<span class="ln">13</span><span class="ck">sg.ShadowQuality</span>=<span class="cv">0</span>
<span class="ln">14</span><span class="ck">sg.GlobalIlluminationQuality</span>=<span class="cv">0</span>
<span class="ln">15</span><span class="ck">sg.ReflectionQuality</span>=<span class="cv">0</span>
<span class="ln">16</span><span class="ck">sg.PostProcessQuality</span>=<span class="cv">0</span>
<span class="ln">17</span><span class="ck">sg.TextureQuality</span>=<span class="cv">1</span>          <span class="cm">; 0=Low 1=Med 2=High 3=Epic</span>
<span class="ln">18</span><span class="ck">sg.EffectsQuality</span>=<span class="cv">0</span>
<span class="ln">19</span><span class="ck">sg.ViewDistanceQuality</span>=<span class="cv">1</span>
<span class="ln">20</span><span class="ck">sg.AntiAliasingQuality</span>=<span class="cv">0</span></div>
  </div>
  <div class="warn-block" style="margin-top:16px"><span class="note-icon">⚠️</span><div class="warn-text"><strong>Read-Only is critical.</strong> Fortnite overwrites this file on every launch unless you protect it. Right-click → Properties → tick Read-Only → Apply.</div></div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- NETWORK -->
<section id="network">
  <div class="section-label"><span class="section-label-text">Network &amp; Ping Optimization</span></div>
  <div class="tweak-grid">
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Ethernet Over Wi-Fi</div><div class="tc-desc">Wired = consistent 1–5ms latency. Wi-Fi = variable 20–80ms with spikes. If wiring isn't possible, use Wi-Fi 6 on the 5GHz band exclusively.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-ping">🌐 Ping Fix</div><div class="tc-title">Switch DNS to 1.1.1.1</div><div class="tc-desc">Network Adapter Settings → IPv4 → Custom DNS → <code>1.1.1.1</code> primary, <code>1.0.0.1</code> secondary. Cloudflare DNS is faster than ISP default for most regions.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-ping">🌐 Ping Fix</div><div class="tc-title">Disable Network Throttling</div><div class="tc-desc">Run in Admin PowerShell:<br><code>Set-NetTCPSetting -SettingName internet -AutoTuningLevelLocal disabled</code></div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Close Bandwidth Hogs</div><div class="tc-desc">Before queuing: close browser, Discord video, OneDrive/Dropbox sync, Steam/Epic downloads. All compete for your upload during matches.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Select Nearest Fortnite Server</div><div class="tc-desc">Manually select <em>Recommended Region</em> in matchmaking rather than Auto. Prevents routing to a distant server during off-peak hours.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-ping">🌐 Ping Fix</div><div class="tc-title">Router QoS — Prioritize Gaming</div><div class="tc-desc">In your router settings, enable QoS and set your PC's MAC address as highest priority. Game packets win the bandwidth race against other devices.</div></div>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- HARDWARE -->
<section>
  <div class="section-label"><span class="section-label-text">Hardware &amp; Maintenance</span></div>
  <div class="tweak-grid">
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Install Fortnite on NVMe SSD</div><div class="tc-desc">HDD causes mid-match loading stutters as assets stream in. An NVMe SSD eliminates these entirely. SATA SSD is an acceptable middle ground.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Keep GPU Drivers Current</div><div class="tc-desc">Use GeForce Experience (Nvidia) or Radeon Software (AMD). Outdated GPU drivers are one of the most common causes of random crashes and frame spikes.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Clear Fortnite Shader Cache</div><div class="tc-desc">Delete: <code>%LOCALAPPDATA%\FortniteGame\Saved\Cache</code>. Corrupt shader cache = stutters every time a new visual effect appears. Let it rebuild clean.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Confirm Monitor at Max Hz</div><div class="tc-desc">Settings → System → Display → Advanced Display → verify your monitor shows its correct refresh rate. Windows resets to 60Hz after driver updates — even on 240Hz panels.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Disable Mouse Acceleration</div><div class="tc-desc">Settings → Mouse → Additional Settings → Pointer Options → uncheck <em>Enhance pointer precision</em>. Consistent 1:1 tracking at low DPI (400–800).</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Clean PC &amp; Repaste CPU/GPU</div><div class="tc-desc">Dust causes thermal throttling — CPU and GPU reduce frequency to protect themselves. Clean every 3–6 months and reapply thermal paste annually.</div></div>
  </div>
  <div class="info-row">
    <div class="info-card"><span class="info-icon">⚡</span><span class="info-num">40+</span><span class="info-label">Total Tweaks</span></div>
    <div class="info-card"><span class="info-icon">🎯</span><span class="info-num">~30%</span><span class="info-label">Avg FPS Boost</span></div>
    <div class="info-card"><span class="info-icon">🌐</span><span class="info-num">&lt;5ms</span><span class="info-label">Target Ping</span></div>
    <div class="info-card"><span class="info-icon">🔧</span><span class="info-num">0</span><span class="info-label">Cost</span></div>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- CHECKLIST -->
<section>
  <div class="section-label"><span class="section-label-text">Pre-Game Session Checklist</span></div>
  <div class="checklist">
    <div class="cl-item"><div class="cl-box">✓</div>Close all background apps before launching</div>
    <div class="cl-item"><div class="cl-box">✓</div>Ethernet plugged in or 5GHz Wi-Fi confirmed</div>
    <div class="cl-item"><div class="cl-box">✓</div>Monitor confirmed running at max Hz</div>
    <div class="cl-item"><div class="cl-box">✓</div>Process priority set to High after launch</div>
    <div class="cl-item"><div class="cl-box">✓</div>NVIDIA Reflex → Enabled + Boost active</div>
    <div class="cl-item"><div class="cl-box">✓</div>GameUserSettings.ini still set to Read-Only</div>
    <div class="cl-item"><div class="cl-box">✓</div>No Windows Update actively downloading</div>
    <div class="cl-item"><div class="cl-box">✓</div>Power plan set to High Performance</div>
  </div>
  <div class="tag-row" style="margin-top:20px">
    <span class="tag">DirectX 12</span><span class="tag">NVIDIA Reflex</span><span class="tag">XMP Enabled</span>
    <span class="tag">Shadows Off</span><span class="tag">Effects Low</span><span class="tag">Exclusive Fullscreen</span>
    <span class="tag">VSync Off</span><span class="tag">Read-Only Config</span><span class="tag">Wired Connection</span><span class="tag">1.1.1.1 DNS</span>
  </div>
</section>

<footer>
  <div class="footer-logo">XYLEX TWEAKS</div>
  <div class="footer-note">Built for Fortnite players who want every frame. · Free forever.</div>
</footer>

<script>
/* ═══════════════════════════════════════
   CURSOR
═══════════════════════════════════════ */
const dot = document.getElementById('cursor-dot');
const ring = document.getElementById('cursor-ring');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{mx=e.clientX;my=e.clientY;dot.style.left=mx+'px';dot.style.top=my+'px'});
(function rl(){rx+=(mx-rx)*.14;ry+=(my-ry)*.14;ring.style.left=rx+'px';ring.style.top=ry+'px';requestAnimationFrame(rl)})();
document.querySelectorAll('a,button,.tweak-card,.info-card,.cl-item,.tag').forEach(el=>{
  el.addEventListener('mouseenter',()=>{dot.style.width='16px';dot.style.height='16px';ring.style.width='48px';ring.style.height='48px';ring.style.borderColor='rgba(0,229,255,0.6)'});
  el.addEventListener('mouseleave',()=>{dot.style.width='8px';dot.style.height='8px';ring.style.width='28px';ring.style.height='28px';ring.style.borderColor='rgba(0,255,100,0.5)'});
});

/* ═══════════════════════════════════════
   TRAIL CANVAS
═══════════════════════════════════════ */
const tCanvas=document.getElementById('trail-canvas');
const tCtx=tCanvas.getContext('2d');
function resizeTCanvas(){tCanvas.width=window.innerWidth;tCanvas.height=window.innerHeight}
resizeTCanvas();window.addEventListener('resize',resizeTCanvas);
const tParticles=[];
class TParticle{constructor(x,y){this.x=x;this.y=y;this.life=1;this.size=Math.random()*3.5+1;this.speed=Math.random()*.8+.2;this.vx=(Math.random()-.5)*1.2;this.vy=(Math.random()-.5)*1.2;this.hue=175+Math.random()*20}
update(){this.x+=this.vx;this.y+=this.vy;this.life-=.022*this.speed;this.size*=.98;this.hue+=.5}
draw(c){c.save();c.globalAlpha=this.life*.85;c.shadowBlur=8;c.shadowColor=`hsl(${this.hue},100%,60%)`;c.fillStyle=`hsl(${this.hue},100%,60%)`;c.beginPath();c.arc(this.x,this.y,this.size,0,Math.PI*2);c.fill();c.restore()}}
const tPoints=[];let lx=0,ly=0;
document.addEventListener('mousemove',e=>{
  const x=e.clientX,y=e.clientY;
  tPoints.push({x,y,age:1});if(tPoints.length>60)tPoints.shift();
  const d=Math.hypot(x-lx,y-ly);
  if(d>4){const c=Math.min(3,Math.floor(d/5));for(let i=0;i<c;i++)tParticles.push(new TParticle(x,y));if(tParticles.length>120)tParticles.splice(0,tParticles.length-120);lx=x;ly=y}
});
function drawTrail(){
  tCtx.clearRect(0,0,tCanvas.width,tCanvas.height);
  if(tPoints.length>2){tCtx.save();tCtx.lineCap='round';tCtx.lineJoin='round';
    for(let i=1;i<tPoints.length;i++){const t=i/tPoints.length,p=tPoints[i],pp=tPoints[i-1];
      const hue=175+(1-t)*25,alpha=t*.7,width=t*2.5;
      tCtx.beginPath();tCtx.strokeStyle=`hsla(${hue},100%,60%,${alpha})`;tCtx.lineWidth=width;tCtx.shadowBlur=10;tCtx.shadowColor=`hsla(${hue},100%,70%,${alpha*.6})`;tCtx.moveTo(pp.x,pp.y);tCtx.lineTo(p.x,p.y);tCtx.stroke()}
    tCtx.restore()}
  for(let i=tParticles.length-1;i>=0;i--){const p=tParticles[i];p.update();p.draw(tCtx);if(p.life<=0||p.size<.2)tParticles.splice(i,1)}
  for(let i=tPoints.length-1;i>=0;i--){tPoints[i].age-=.02;if(tPoints[i].age<=0)tPoints.splice(i,1)}
  requestAnimationFrame(drawTrail)}
drawTrail();

/* ═══════════════════════════════════════
   HERO VFX CANVAS
═══════════════════════════════════════ */
const vCanvas=document.getElementById('vfx-canvas');
const vCtx=vCanvas.getContext('2d');
const hero=document.querySelector('.hero');
function resizeVCanvas(){vCanvas.width=hero.offsetWidth;vCanvas.height=hero.offsetHeight}
resizeVCanvas();window.addEventListener('resize',resizeVCanvas);
const W=()=>vCanvas.width,H=()=>vCanvas.height;

/* ── DATA RAIN ── */
const COLS=Math.floor(window.innerWidth/22);
const drops=Array.from({length:COLS},()=>Math.random()*-100);
const CHARS='01XYLEX⚡FPS0MS10240';

/* ── LIGHTNING BOLTS ── */
class Lightning{
  constructor(){this.reset()}
  reset(){this.x=Math.random()*W();this.y=0;this.segs=[];this.alpha=0;this.maxAlpha=.5+Math.random()*.5;this.life=0;this.maxLife=20+Math.random()*15;this.color=Math.random()<.6?'0,255,100':'0,229,255';
    let cx=this.x,cy=0;for(let i=0;i<8+Math.random()*6;i++){cx+=(Math.random()-.5)*80;cy+=Math.random()*60+20;this.segs.push({x:cx,y:cy})}}
  update(){this.life++;if(this.life<4)this.alpha=this.life/4*this.maxAlpha;else if(this.life>this.maxLife-4)this.alpha=(this.maxLife-this.life)/4*this.maxAlpha;else this.alpha=this.maxAlpha}
  draw(c){if(this.life>=this.maxLife)return;c.save();c.strokeStyle=`rgba(${this.color},${this.alpha})`;c.lineWidth=1.5;c.shadowBlur=12;c.shadowColor=`rgba(${this.color},${this.alpha*.5})`;c.beginPath();c.moveTo(this.x,0);for(const s of this.segs)c.lineTo(s.x,s.y);c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

/* ── SCAN LINES ── */
let scanY=0;

/* ── HEX NODES ── */
class HexNode{
  constructor(){this.reset()}
  reset(){this.x=Math.random()*W();this.y=Math.random()*H();this.r=20+Math.random()*20;this.alpha=0;this.life=0;this.maxLife=120+Math.random()*80;this.color=Math.random()<.7?'0,255,100':'0,229,255'}
  update(){this.life++;if(this.life<20)this.alpha=this.life/20*.3;else if(this.life>this.maxLife-20)this.alpha=(this.maxLife-this.life)/20*.3;else this.alpha=.3}
  draw(c){c.save();c.strokeStyle=`rgba(${this.color},${this.alpha*.5})`;c.lineWidth=1;c.shadowBlur=6;c.shadowColor=`rgba(${this.color},${this.alpha*.3})`;c.beginPath();for(let i=0;i<6;i++){const a=i*Math.PI/3,nx=this.x+this.r*Math.cos(a),ny=this.y+this.r*Math.sin(a);i===0?c.moveTo(nx,ny):c.lineTo(nx,ny)}c.closePath();c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

/* ── ENERGY RINGS ── */
class EnergyRing{
  constructor(){this.x=W()/2;this.y=H()/2;this.r=0;this.life=0;this.maxLife=80+Math.random()*40;this.color=Math.random()<.6?'0,255,100':'0,229,255'}
  update(){this.life++;this.r=this.life*(W()*.007)}
  draw(c){const alpha=(1-this.life/this.maxLife)*.4;c.save();c.strokeStyle=`rgba(${this.color},${alpha})`;c.lineWidth=1;c.shadowBlur=8;c.shadowColor=`rgba(${this.color},${alpha*.5})`;c.beginPath();c.arc(this.x,this.y,this.r,0,Math.PI*2);c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

/* ── GRID PULSE LINES ── */
class GridPulse{
  constructor(){this.isH=Math.random()<.5;this.pos=Math.random()*(this.isH?H():W());this.life=0;this.maxLife=60+Math.random()*40;this.color=Math.random()<.7?'0,255,100':'0,229,255'}
  update(){this.life++}
  draw(c){const alpha=(1-this.life/this.maxLife)*.2;c.save();c.strokeStyle=`rgba(${this.color},${alpha})`;c.lineWidth=1;c.shadowBlur=6;c.shadowColor=`rgba(${this.color},${alpha*.5})`;c.beginPath();if(this.isH){c.moveTo(0,this.pos);c.lineTo(W(),this.pos)}else{c.moveTo(this.pos,0);c.lineTo(this.pos,H())}c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

const lightnings=[];
const hexNodes=Array.from({length:8},()=>new HexNode());
const energyRings=[new EnergyRing()];
const gridPulses=[];
let frame=0;

function drawVFX(){
  vCtx.clearRect(0,0,W(),H());
  frame++;

  /* DATA RAIN */
  vCtx.font='13px JetBrains Mono,monospace';
  for(let i=0;i<COLS;i++){
    const ch=CHARS[Math.floor(Math.random()*CHARS.length)];
    const x=i*22,y=drops[i]*22;
    const alpha=Math.random()*.15+.03;
    vCtx.fillStyle=`rgba(0,255,100,${alpha})`;
    if(y>0&&y<H())vCtx.fillText(ch,x,y);
    drops[i]+=.3;
    if(drops[i]*22>H()&&Math.random()>.97)drops[i]=0;
  }

  /* LIGHTNING — spawn every ~120 frames */
  if(frame%120===0&&Math.random()<.7)lightnings.push(new Lightning());
  for(let i=lightnings.length-1;i>=0;i--){lightnings[i].update();lightnings[i].draw(vCtx);if(lightnings[i].done())lightnings.splice(i,1)}

  /* HEX NODES */
  for(let i=0;i<hexNodes.length;i++){hexNodes[i].update();hexNodes[i].draw(vCtx);if(hexNodes[i].done())hexNodes[i]=new HexNode()}

  /* ENERGY RINGS — spawn every 90 frames */
  if(frame%90===0)energyRings.push(new EnergyRing());
  for(let i=energyRings.length-1;i>=0;i--){energyRings[i].update();energyRings[i].draw(vCtx);if(energyRings[i].done())energyRings.splice(i,1)}

  /* GRID PULSES — spawn every 70 frames */
  if(frame%70===0)gridPulses.push(new GridPulse());
  for(let i=gridPulses.length-1;i>=0;i--){gridPulses[i].update();gridPulses[i].draw(vCtx);if(gridPulses[i].done())gridPulses.splice(i,1)}

  /* HORIZONTAL SCAN LINE */
  scanY=(scanY+1.2)%H();
  const sg=vCtx.createLinearGradient(0,scanY-30,0,scanY+30);
  sg.addColorStop(0,'rgba(0,255,100,0)');
  sg.addColorStop(.5,'rgba(0,255,100,0.06)');
  sg.addColorStop(1,'rgba(0,255,100,0)');
  vCtx.fillStyle=sg;vCtx.fillRect(0,scanY-30,W(),60);

  requestAnimationFrame(drawVFX)}
drawVFX();

/* ═══════════════════════════════════════
   SCROLL REVEAL
═══════════════════════════════════════ */
const obs=new IntersectionObserver(entries=>{
  entries.forEach((e,i)=>{if(e.isIntersecting){setTimeout(()=>{e.target.style.opacity='1';e.target.style.transform='translateY(0)'},i*60);obs.unobserve(e.target)}})
},{threshold:.1});
document.querySelectorAll('.tweak-card,.info-card,.cl-item').forEach(el=>{el.style.opacity='0';el.style.transform='translateY(20px)';el.style.transition='opacity .4s ease,transform .4s ease';obs.observe(el)});
</script>
</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Xylex Tweaks — Fortnite PC Optimization</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;500;600;700;800;900&family=Inter:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  --bg:#020805;--bg2:#040f08;--panel:#071510;--panel2:#0a1c12;
  --border:rgba(0,255,100,0.1);--border-glow:rgba(0,255,100,0.25);
  --g1:#00ff64;--g2:#00c44f;--g3:#009938;
  --teal:#00e5ff;--teal2:#00b8d4;
  --text:#a8c4b0;--text-dim:#4a6650;--white:#e8f5ec;
}
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font-family:'Inter',sans-serif;font-size:14px;line-height:1.6;overflow-x:hidden;cursor:none}
a{color:inherit;text-decoration:none}

/* CURSOR */
#cursor-dot{position:fixed;width:8px;height:8px;background:var(--g1);border-radius:50%;pointer-events:none;z-index:99999;transform:translate(-50%,-50%);box-shadow:0 0 12px var(--g1),0 0 24px rgba(0,255,100,0.5);transition:width .15s,height .15s,background .15s}
#cursor-ring{position:fixed;width:28px;height:28px;border:1.5px solid rgba(0,255,100,0.5);border-radius:50%;pointer-events:none;z-index:99998;transform:translate(-50%,-50%);transition:width .2s,height .2s,border-color .2s}
#trail-canvas{position:fixed;inset:0;pointer-events:none;z-index:9999}
#vfx-canvas{position:absolute;inset:0;pointer-events:none;z-index:1}

/* BACKGROUND */
.grid-bg{position:fixed;inset:0;background-image:linear-gradient(rgba(0,255,100,0.03) 1px,transparent 1px),linear-gradient(90deg,rgba(0,255,100,0.03) 1px,transparent 1px);background-size:48px 48px;pointer-events:none;z-index:0}
.grid-bg::after{content:'';position:absolute;inset:0;background:radial-gradient(ellipse 70% 60% at 50% 0%,rgba(0,255,100,0.04) 0%,transparent 70%)}
.scanlines{position:fixed;inset:0;background:repeating-linear-gradient(0deg,transparent,transparent 2px,rgba(0,0,0,0.07) 2px,rgba(0,0,0,0.07) 4px);pointer-events:none;z-index:1}

/* NAV */
nav{position:fixed;top:0;left:0;right:0;z-index:1000;display:flex;align-items:center;justify-content:space-between;padding:0 48px;height:60px;background:rgba(2,8,5,0.88);backdrop-filter:blur(20px);border-bottom:1px solid var(--border)}
.nav-logo{font-family:'Orbitron',sans-serif;font-size:16px;font-weight:800;color:var(--g1);letter-spacing:3px;text-transform:uppercase;text-shadow:0 0 20px rgba(0,255,100,0.6);display:flex;align-items:center;gap:10px}
.logo-dot{width:8px;height:8px;background:var(--g1);border-radius:50%;box-shadow:0 0 10px var(--g1);animation:pulse-dot 2s ease-in-out infinite}
@keyframes pulse-dot{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.5;transform:scale(.7)}}
.nav-links{display:flex;gap:32px;list-style:none}
.nav-links a{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--text-dim);letter-spacing:2px;text-transform:uppercase;transition:color .2s;position:relative}
.nav-links a::after{content:'';position:absolute;bottom:-4px;left:0;right:0;height:1px;background:var(--g1);transform:scaleX(0);transition:transform .2s;box-shadow:0 0 8px var(--g1)}
.nav-links a:hover{color:var(--g1)}.nav-links a:hover::after{transform:scaleX(1)}
.nav-badge{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--bg);background:var(--g1);padding:5px 14px;border-radius:2px;letter-spacing:1px;font-weight:600;text-transform:uppercase;box-shadow:0 0 16px rgba(0,255,100,0.4);transition:box-shadow .2s;cursor:none}
.nav-badge:hover{box-shadow:0 0 28px rgba(0,255,100,0.7)}

/* ═══════════ HERO ═══════════ */
.hero{position:relative;z-index:2;min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:100px 24px 80px;overflow:hidden}

/* orbiting rings */
.ring{position:absolute;border-radius:50%;border:1px solid;pointer-events:none}
.ring-1{width:500px;height:500px;border-color:rgba(0,255,100,0.07);animation:spin-cw 20s linear infinite}
.ring-2{width:700px;height:700px;border-color:rgba(0,229,255,0.05);animation:spin-ccw 28s linear infinite}
.ring-3{width:900px;height:900px;border-color:rgba(0,255,100,0.04);animation:spin-cw 40s linear infinite}
.ring-4{width:1100px;height:1100px;border-color:rgba(0,229,255,0.03);animation:spin-ccw 55s linear infinite}
@keyframes spin-cw{to{transform:rotate(360deg)}}
@keyframes spin-ccw{to{transform:rotate(-360deg)}}

/* ring tick marks */
.ring::before{content:'';position:absolute;top:-3px;left:50%;width:6px;height:6px;background:var(--g1);border-radius:50%;transform:translateX(-50%);box-shadow:0 0 10px var(--g1),0 0 20px var(--g1)}

/* central glow burst */
.hero-glow-core{position:absolute;width:400px;height:400px;border-radius:50%;background:radial-gradient(circle,rgba(0,255,100,0.12) 0%,rgba(0,229,255,0.04) 40%,transparent 70%);pointer-events:none;animation:breathe 4s ease-in-out infinite}
@keyframes breathe{0%,100%{transform:scale(1);opacity:1}50%{transform:scale(1.15);opacity:.7}}

/* hero badge */
.hero-tag{font-family:'JetBrains Mono',monospace;font-size:11px;letter-spacing:3px;text-transform:uppercase;color:var(--g2);border:1px solid rgba(0,196,79,0.3);padding:6px 18px;border-radius:2px;margin-bottom:32px;background:rgba(0,196,79,0.06);display:inline-block;position:relative;z-index:3;animation:fadein-up .8s ease both}
@keyframes fadein-up{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}

/* ═══ TITLE ANIMATION ═══ */
.hero-title{font-family:'Orbitron',sans-serif;font-size:clamp(48px,10vw,108px);font-weight:900;line-height:.95;letter-spacing:-2px;margin-bottom:8px;position:relative;z-index:3}

/* XYLEX word — glitch + scanline reveal + neon */
.title-xylex{display:block;color:var(--g1);position:relative;animation:title-appear .6s ease .3s both}
@keyframes title-appear{from{opacity:0;transform:translateY(-20px) skewX(-5deg)}to{opacity:1;transform:none}}

.title-xylex .char{display:inline-block;animation:char-drop .5s ease both}
.title-xylex .char:nth-child(1){animation-delay:.4s}
.title-xylex .char:nth-child(2){animation-delay:.5s}
.title-xylex .char:nth-child(3){animation-delay:.6s}
.title-xylex .char:nth-child(4){animation-delay:.7s}
.title-xylex .char:nth-child(5){animation-delay:.8s}
@keyframes char-drop{0%{opacity:0;transform:translateY(-40px) scaleY(1.4);filter:blur(8px)}60%{opacity:1;transform:translateY(4px) scaleY(.95)}100%{transform:none;filter:none}}

/* glitch layers */
.title-xylex::before,.title-xylex::after{content:'XYLEX';position:absolute;top:0;left:0;right:0;font-family:'Orbitron',sans-serif;font-size:inherit;font-weight:900;pointer-events:none}
.title-xylex::before{color:var(--teal);animation:glitch-1 4s infinite;clip-path:polygon(0 20%,100% 20%,100% 35%,0 35%)}
.title-xylex::after{color:#ff003c;animation:glitch-2 4s infinite;clip-path:polygon(0 60%,100% 60%,100% 75%,0 75%)}
@keyframes glitch-1{0%,90%,100%{transform:none;opacity:0}91%{transform:translateX(-4px);opacity:.7}92%{transform:translateX(4px);opacity:.5}93%{transform:translateX(-2px);opacity:.8}94%,100%{transform:none;opacity:0}}
@keyframes glitch-2{0%,88%,100%{transform:none;opacity:0}89%{transform:translateX(4px);opacity:.6}90%{transform:translateX(-4px);opacity:.4}91%{transform:none;opacity:0}}

/* neon glow pulse on XYLEX */
.title-xylex{text-shadow:0 0 20px rgba(0,255,100,0.8),0 0 60px rgba(0,255,100,0.4),0 0 120px rgba(0,255,100,0.15);animation:title-appear .6s ease .3s both,neon-breathe 3s ease-in-out 1.5s infinite}
@keyframes neon-breathe{0%,100%{text-shadow:0 0 20px rgba(0,255,100,0.8),0 0 60px rgba(0,255,100,0.4),0 0 120px rgba(0,255,100,0.15)}50%{text-shadow:0 0 40px rgba(0,255,100,1),0 0 80px rgba(0,255,100,0.6),0 0 160px rgba(0,255,100,0.25),0 0 240px rgba(0,229,255,0.1)}}

/* TWEAKS word */
.title-tweaks{display:block;color:var(--white);letter-spacing:8px;animation:tweaks-appear .7s ease .9s both;position:relative}
@keyframes tweaks-appear{from{opacity:0;letter-spacing:32px;filter:blur(12px)}to{opacity:1;letter-spacing:8px;filter:none}}

/* underscore blink */
.title-cursor{display:inline-block;color:var(--g1);animation:blink .9s step-end infinite;margin-left:4px}
@keyframes blink{0%,100%{opacity:1}50%{opacity:0}}

/* scan line sweep on title */
.title-scanwipe{position:absolute;inset:0;background:linear-gradient(to bottom,transparent 0%,rgba(0,255,100,0.08) 50%,transparent 100%);height:60px;animation:scan-wipe 3s ease 1s both}
@keyframes scan-wipe{from{top:-60px;opacity:1}to{top:120%;opacity:0}}

.hero-sub{font-size:15px;color:var(--text-dim);max-width:480px;margin:24px auto 40px;font-weight:300;line-height:1.8;position:relative;z-index:3;animation:fadein-up .8s ease 1.2s both}
.hero-sub span{color:var(--g2);font-weight:500}

.hero-ctas{display:flex;gap:14px;flex-wrap:wrap;justify-content:center;margin-bottom:56px;position:relative;z-index:3;animation:fadein-up .8s ease 1.4s both}
.btn-primary{font-family:'JetBrains Mono',monospace;font-size:12px;font-weight:600;letter-spacing:2px;text-transform:uppercase;background:var(--g1);color:#020805;padding:14px 32px;border-radius:3px;border:none;box-shadow:0 0 24px rgba(0,255,100,0.4),inset 0 1px 0 rgba(255,255,255,0.2);cursor:none;transition:box-shadow .2s,transform .1s;position:relative;overflow:hidden}
.btn-primary::before{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(255,255,255,0.1) 0%,transparent 60%)}
.btn-primary:hover{box-shadow:0 0 40px rgba(0,255,100,0.7),inset 0 1px 0 rgba(255,255,255,0.2);transform:translateY(-1px)}
.btn-secondary{font-family:'JetBrains Mono',monospace;font-size:12px;font-weight:500;letter-spacing:2px;text-transform:uppercase;background:transparent;color:var(--g2);padding:14px 32px;border-radius:3px;border:1px solid var(--border-glow);cursor:none;transition:background .2s,box-shadow .2s}
.btn-secondary:hover{background:rgba(0,255,100,0.05);box-shadow:0 0 20px rgba(0,255,100,0.15)}

.hero-stats{display:flex;gap:0;border:1px solid var(--border);border-radius:4px;overflow:hidden;background:var(--panel);position:relative;z-index:3;animation:fadein-up .8s ease 1.6s both}
.hstat{padding:16px 32px;text-align:center;border-right:1px solid var(--border);position:relative}
.hstat:last-child{border-right:none}
.hstat-num{font-family:'Orbitron',sans-serif;font-size:28px;font-weight:700;color:var(--g1);display:block;line-height:1;text-shadow:0 0 20px rgba(0,255,100,0.4)}
.hstat-lbl{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--text-dim);letter-spacing:1.5px;text-transform:uppercase;margin-top:4px;display:block}

/* floating energy orbs */
.orb{position:absolute;border-radius:50%;pointer-events:none;filter:blur(1px)}
.orb-1{width:6px;height:6px;background:var(--g1);box-shadow:0 0 12px var(--g1),0 0 24px rgba(0,255,100,0.5);animation:orb-float-1 7s ease-in-out infinite}
.orb-2{width:4px;height:4px;background:var(--teal);box-shadow:0 0 10px var(--teal);animation:orb-float-2 5s ease-in-out infinite}
.orb-3{width:5px;height:5px;background:var(--g2);box-shadow:0 0 10px var(--g2);animation:orb-float-3 9s ease-in-out infinite}
.orb-4{width:3px;height:3px;background:var(--teal);box-shadow:0 0 8px var(--teal);animation:orb-float-4 6s ease-in-out infinite}
.orb-5{width:5px;height:5px;background:var(--g1);box-shadow:0 0 12px var(--g1);animation:orb-float-5 8s ease-in-out infinite}
.orb-6{width:4px;height:4px;background:#ff003c;box-shadow:0 0 8px #ff003c;animation:orb-float-6 11s ease-in-out infinite}

@keyframes orb-float-1{0%{transform:translate(0,0)}25%{transform:translate(80px,-120px)}50%{transform:translate(-40px,-200px)}75%{transform:translate(120px,-80px)}100%{transform:translate(0,0)}}
@keyframes orb-float-2{0%{transform:translate(0,0)}33%{transform:translate(-100px,-80px)}66%{transform:translate(60px,-160px)}100%{transform:translate(0,0)}}
@keyframes orb-float-3{0%{transform:translate(0,0)}20%{transform:translate(140px,-60px)}60%{transform:translate(-80px,-180px)}100%{transform:translate(0,0)}}
@keyframes orb-float-4{0%{transform:translate(0,0)}40%{transform:translate(-120px,-100px)}70%{transform:translate(40px,-140px)}100%{transform:translate(0,0)}}
@keyframes orb-float-5{0%{transform:translate(0,0)}30%{transform:translate(100px,-140px)}65%{transform:translate(-60px,-80px)}100%{transform:translate(0,0)}}
@keyframes orb-float-6{0%{transform:translate(0,0)}45%{transform:translate(-80px,-200px)}80%{transform:translate(60px,-60px)}100%{transform:translate(0,0)}}

/* corner decorations */
.corner{position:absolute;width:60px;height:60px;pointer-events:none}
.corner-tl{top:80px;left:40px;border-top:2px solid rgba(0,255,100,0.4);border-left:2px solid rgba(0,255,100,0.4);animation:corner-pulse 3s ease-in-out infinite}
.corner-tr{top:80px;right:40px;border-top:2px solid rgba(0,229,255,0.4);border-right:2px solid rgba(0,229,255,0.4);animation:corner-pulse 3s ease-in-out infinite .5s}
.corner-bl{bottom:80px;left:40px;border-bottom:2px solid rgba(0,255,100,0.3);border-left:2px solid rgba(0,255,100,0.3);animation:corner-pulse 3s ease-in-out infinite 1s}
.corner-br{bottom:80px;right:40px;border-bottom:2px solid rgba(0,229,255,0.3);border-right:2px solid rgba(0,229,255,0.3);animation:corner-pulse 3s ease-in-out infinite 1.5s}
@keyframes corner-pulse{0%,100%{opacity:.4}50%{opacity:1}}
/* corner dots */
.corner::before,.corner::after{content:'';position:absolute;width:5px;height:5px;border-radius:50%;background:currentColor}
.corner-tl::before{top:-2px;left:-2px;color:var(--g1);box-shadow:0 0 8px var(--g1)}
.corner-tl::after{bottom:0;right:0;color:var(--g1);width:3px;height:3px}
.corner-tr::before{top:-2px;right:-2px;color:var(--teal);box-shadow:0 0 8px var(--teal)}
.corner-tr::after{bottom:0;left:0;color:var(--teal);width:3px;height:3px}
.corner-bl::before{bottom:-2px;left:-2px;color:var(--g2);box-shadow:0 0 8px var(--g2)}
.corner-br::before{bottom:-2px;right:-2px;color:var(--teal2);box-shadow:0 0 8px var(--teal2)}

/* side lines */
.side-line{position:absolute;pointer-events:none}
.side-line-l{left:80px;top:20%;bottom:20%;width:1px;background:linear-gradient(to bottom,transparent,rgba(0,255,100,0.2),transparent);animation:side-glow 4s ease-in-out infinite}
.side-line-r{right:80px;top:20%;bottom:20%;width:1px;background:linear-gradient(to bottom,transparent,rgba(0,229,255,0.15),transparent);animation:side-glow 4s ease-in-out infinite .8s}
@keyframes side-glow{0%,100%{opacity:.4}50%{opacity:1}}

/* data stream particles — canvas handles these */

/* scroll hint */
.scroll-hint{position:absolute;bottom:32px;left:50%;transform:translateX(-50%);display:flex;flex-direction:column;align-items:center;gap:6px;font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:2px;color:var(--text-dim);text-transform:uppercase;animation:fade-bounce 2.5s ease-in-out infinite}
@keyframes fade-bounce{0%,100%{opacity:.4;transform:translateX(-50%) translateY(0)}50%{opacity:1;transform:translateX(-50%) translateY(6px)}}
.scroll-line{width:1px;height:40px;background:linear-gradient(to bottom,var(--g1),transparent)}

/* ═══════════ REST OF PAGE ═══════════ */
section{position:relative;z-index:2;padding:80px 48px;max-width:1200px;margin:0 auto}
.section-label{display:flex;align-items:center;gap:14px;margin-bottom:48px}
.section-label::before,.section-label::after{content:'';flex:1;height:1px}
.section-label::before{background:linear-gradient(to right,transparent,var(--border))}
.section-label::after{background:linear-gradient(to left,transparent,var(--border))}
.section-label-text{font-family:'JetBrains Mono',monospace;font-size:11px;letter-spacing:3px;color:var(--g2);text-transform:uppercase;white-space:nowrap;display:flex;align-items:center;gap:8px}
.section-label-text::before{content:'//';color:var(--text-dim)}

.tweak-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(320px,1fr));gap:12px}
.tweak-card{background:var(--panel);border:1px solid var(--border);border-radius:4px;padding:20px 22px;position:relative;overflow:hidden;transition:border-color .25s,transform .2s,box-shadow .25s}
.tweak-card::before{content:'';position:absolute;top:0;left:0;width:2px;height:100%;background:var(--g1);box-shadow:0 0 12px var(--g1);opacity:0;transition:opacity .25s}
.tweak-card:hover{border-color:var(--border-glow);transform:translateY(-2px);box-shadow:0 8px 32px rgba(0,0,0,0.4),0 0 24px rgba(0,255,100,0.06)}
.tweak-card:hover::before{opacity:1}
.tweak-card::after{content:'';position:absolute;top:0;right:0;width:60px;height:60px;background:radial-gradient(circle at top right,rgba(0,255,100,0.06),transparent 70%);pointer-events:none}

.impact-chip{display:inline-flex;align-items:center;gap:5px;font-family:'JetBrains Mono',monospace;font-size:9px;font-weight:600;letter-spacing:1.5px;text-transform:uppercase;padding:3px 9px;border-radius:2px;margin-bottom:10px}
.chip-high{background:rgba(0,255,100,0.12);color:var(--g1);border:1px solid rgba(0,255,100,0.2)}
.chip-med{background:rgba(255,200,0,0.1);color:#ffc800;border:1px solid rgba(255,200,0,0.2)}
.chip-ping{background:rgba(0,229,255,0.1);color:var(--teal);border:1px solid rgba(0,229,255,0.2)}

.tc-title{font-family:'Orbitron',sans-serif;font-size:13px;font-weight:600;color:var(--white);margin-bottom:8px;letter-spacing:.5px}
.tc-desc{font-size:12.5px;color:var(--text-dim);line-height:1.55}
.tc-desc code{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--g2);background:rgba(0,196,79,0.08);padding:1px 5px;border-radius:2px}

.code-showcase{background:#010604;border:1px solid var(--border);border-radius:6px;overflow:hidden;margin-top:40px}
.code-topbar{display:flex;align-items:center;gap:10px;padding:12px 18px;border-bottom:1px solid var(--border);background:var(--panel)}
.dot-r{width:10px;height:10px;border-radius:50%;background:#ff5f57}
.dot-y{width:10px;height:10px;border-radius:50%;background:#febc2e}
.dot-g{width:10px;height:10px;border-radius:50%;background:var(--g2)}
.code-filename{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--text-dim);margin-left:8px;letter-spacing:1px}
.code-body-main{padding:24px 28px;font-family:'JetBrains Mono',monospace;font-size:12.5px;line-height:1.9;color:var(--text);overflow-x:auto;white-space:pre}
.code-body-main .cm{color:#3a5c40}.code-body-main .ck{color:var(--g2)}.code-body-main .cv{color:var(--g1);text-shadow:0 0 8px rgba(0,255,100,0.3)}.code-body-main .ln{color:#1e3325;margin-right:20px;user-select:none}

.settings-wrap{border:1px solid var(--border);border-radius:6px;overflow:hidden}
.settings-wrap table{width:100%;border-collapse:collapse}
.settings-wrap th{font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--text-dim);padding:10px 18px;text-align:left;background:var(--panel2);border-bottom:1px solid var(--border)}
.settings-wrap td{padding:11px 18px;font-size:13px;border-bottom:1px solid rgba(0,255,100,0.04);vertical-align:middle}
.settings-wrap tr:last-child td{border-bottom:none}.settings-wrap tr:hover td{background:rgba(0,255,100,0.025)}
.td-name{color:var(--white);font-weight:500}.td-val{font-family:'JetBrains Mono',monospace;font-size:12px}
.val-on{color:var(--g1)}.val-off{color:#ff4757}.val-mid{color:#ffc800}.td-note{color:var(--text-dim);font-size:12px}

.info-row{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:12px;margin-top:48px}
.info-card{background:var(--panel);border:1px solid var(--border);border-radius:4px;padding:22px 20px;text-align:center;transition:border-color .25s,box-shadow .25s}
.info-card:hover{border-color:var(--border-glow);box-shadow:0 0 24px rgba(0,255,100,0.07)}
.info-icon{font-size:28px;margin-bottom:12px;display:block}
.info-num{font-family:'Orbitron',sans-serif;font-size:32px;font-weight:800;color:var(--g1);display:block;line-height:1;text-shadow:0 0 20px rgba(0,255,100,0.35)}
.info-label{font-family:'JetBrains Mono',monospace;font-size:10px;color:var(--text-dim);letter-spacing:1.5px;text-transform:uppercase;margin-top:6px;display:block}

.note-block{display:flex;gap:14px;align-items:flex-start;background:rgba(0,229,255,0.04);border:1px solid rgba(0,229,255,0.15);border-radius:4px;padding:16px 18px;margin:20px 0}
.note-icon{font-size:18px;flex-shrink:0;margin-top:1px}
.note-text{font-size:13px;color:rgba(0,229,255,0.8);line-height:1.55}
.note-text strong{color:var(--teal)}
.warn-block{display:flex;gap:14px;align-items:flex-start;background:rgba(255,200,0,0.04);border:1px solid rgba(255,200,0,0.18);border-radius:4px;padding:16px 18px;margin:20px 0}
.warn-text{font-size:13px;color:rgba(255,200,0,0.8);line-height:1.55}
.warn-text strong{color:#ffc800}

footer{position:relative;z-index:2;border-top:1px solid var(--border);padding:32px 48px;display:flex;align-items:center;justify-content:space-between}
.footer-logo{font-family:'Orbitron',sans-serif;font-size:14px;font-weight:800;color:var(--g1);letter-spacing:3px;text-shadow:0 0 16px rgba(0,255,100,0.4)}
.footer-note{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--text-dim);letter-spacing:1px}

.section-divider{position:relative;z-index:2;max-width:1200px;margin:0 auto;padding:0 48px}
.divider-line{height:1px;background:linear-gradient(90deg,transparent,var(--border) 20%,var(--border) 80%,transparent)}

.checklist{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:8px}
.cl-item{display:flex;align-items:center;gap:10px;font-size:13px;color:var(--text);background:var(--panel);border:1px solid var(--border);border-radius:3px;padding:10px 14px;transition:border-color .2s}
.cl-item:hover{border-color:var(--border-glow)}
.cl-box{width:18px;height:18px;border:1.5px solid var(--g3);border-radius:3px;display:flex;align-items:center;justify-content:center;font-size:10px;color:var(--g1);flex-shrink:0;box-shadow:0 0 6px rgba(0,255,100,0.2)}

.tag-row{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
.tag{font-family:'JetBrains Mono',monospace;font-size:10px;padding:4px 10px;border:1px solid var(--border);border-radius:2px;color:var(--text-dim);letter-spacing:1px;transition:all .2s}
.tag:hover{color:var(--g1);border-color:var(--border-glow);background:rgba(0,255,100,0.05)}

@media(max-width:768px){nav{padding:0 20px}.nav-links{display:none}section{padding:60px 20px}footer{flex-direction:column;gap:12px;text-align:center}.checklist{grid-template-columns:1fr}}
</style>
</head>
<body>

<div class="grid-bg"></div>
<div class="scanlines"></div>
<div id="cursor-dot"></div>
<div id="cursor-ring"></div>
<canvas id="trail-canvas"></canvas>

<!-- NAV -->
<nav>
  <div class="nav-logo"><div class="logo-dot"></div>XYLEX TWEAKS</div>
  <ul class="nav-links">
    <li><a href="#tweaks">Tweaks</a></li>
    <li><a href="#ingame">In-Game</a></li>
    <li><a href="#network">Network</a></li>
    <li><a href="#config">Config</a></li>
  </ul>
  <a class="nav-badge" href="#tweaks">Get Started</a>
</nav>

<!-- ════════════════════ HERO ════════════════════ -->
<section class="hero" style="max-width:100%;padding-left:48px;padding-right:48px" id="home">
  <!-- VFX canvas for hero only -->
  <canvas id="vfx-canvas"></canvas>

  <!-- Orbiting rings -->
  <div class="ring ring-1"></div>
  <div class="ring ring-2"></div>
  <div class="ring ring-3"></div>
  <div class="ring ring-4"></div>

  <!-- Central glow -->
  <div class="hero-glow-core"></div>

  <!-- Corner decorations -->
  <div class="corner corner-tl"></div>
  <div class="corner corner-tr"></div>
  <div class="corner corner-bl"></div>
  <div class="corner corner-br"></div>

  <!-- Side lines -->
  <div class="side-line side-line-l"></div>
  <div class="side-line side-line-r"></div>

  <!-- Floating orbs -->
  <div class="orb orb-1" style="left:15%;top:30%"></div>
  <div class="orb orb-2" style="right:18%;top:25%"></div>
  <div class="orb orb-3" style="left:25%;top:65%"></div>
  <div class="orb orb-4" style="right:22%;top:60%"></div>
  <div class="orb orb-5" style="left:8%;top:50%"></div>
  <div class="orb orb-6" style="right:10%;top:45%"></div>

  <!-- Tag -->
  <div class="hero-tag">⚡ Fortnite PC Optimization Suite v2</div>

  <!-- ANIMATED TITLE -->
  <h1 class="hero-title">
    <span class="title-xylex">
      <div class="title-scanwipe"></div>
      <span class="char">X</span><span class="char">Y</span><span class="char">L</span><span class="char">E</span><span class="char">X</span>
    </span>
    <span class="title-tweaks">TWEAKS<span class="title-cursor">_</span></span>
  </h1>

  <p class="hero-sub">Max your FPS. Kill your ping. <span>Zero stutter.</span><br>Every tweak you need — Windows, GPU, config, and beyond.</p>

  <div class="hero-ctas">
    <a class="btn-primary" href="#tweaks">Explore Tweaks</a>
    <a class="btn-secondary" href="#config">Config File</a>
  </div>

  <div class="hero-stats">
    <div class="hstat"><span class="hstat-num">40+</span><span class="hstat-lbl">Tweaks</span></div>
    <div class="hstat"><span class="hstat-num">6</span><span class="hstat-lbl">Categories</span></div>
    <div class="hstat"><span class="hstat-num">0ms</span><span class="hstat-lbl">Target Delay</span></div>
    <div class="hstat"><span class="hstat-num">∞</span><span class="hstat-lbl">Max FPS</span></div>
  </div>

  <div class="scroll-hint"><div class="scroll-line"></div>Scroll</div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- WINDOWS TWEAKS -->
<section id="tweaks">
  <div class="section-label"><span class="section-label-text">Windows System Tweaks</span></div>
  <div class="warn-block">
    <span class="note-icon">⚠️</span>
    <div class="warn-text"><strong>Before anything:</strong> Create a System Restore Point — search "Create a restore point" in Start. Some tweaks touch system files; this keeps you safe.</div>
  </div>
  <div class="tweak-grid">
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">High Performance Power Plan</div><div class="tc-desc">Open Admin PowerShell and run:<br><br><code>powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c</code><br><br>Stops Windows from throttling your CPU frequency mid-game.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Hardware GPU Scheduling (HAGS)</div><div class="tc-desc">Settings → System → Display → Graphics → <code>Hardware-accelerated GPU scheduling</code> → On. Reduces CPU-to-GPU command latency. Reboot after enabling.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Disable Xbox Game Bar &amp; DVR</div><div class="tc-desc">Settings → Gaming → Xbox Game Bar → Off. Then Gaming → Captures → Off. Background recording eats GPU memory bandwidth and spikes frame time.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Disable Fullscreen Optimizations</div><div class="tc-desc">Right-click <code>FortniteClient-Win64-Shipping.exe</code> → Properties → Compatibility → check both <em>Disable fullscreen optimizations</em> and <em>Run as administrator</em>.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Set Process Priority to High</div><div class="tc-desc">After launching Fortnite: Task Manager → Details tab → right-click <code>FortniteClient-Win64-Shipping.exe</code> → Set Priority → <em>High</em>. More CPU time for your game.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Strip Windows Visual Effects</div><div class="tc-desc">Search <code>Adjust the appearance and performance of Windows</code> → select <em>Adjust for best performance</em>. Eliminates animations consuming CPU during gameplay.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Kill Startup Programs</div><div class="tc-desc">Task Manager → Startup tab → disable everything non-essential. Discord, Spotify, OneDrive, Teams — all eating RAM before you even load in.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Enable XMP / EXPO in BIOS</div><div class="tc-desc">Restart → DEL or F2 → find <em>XMP</em> (Intel) or <em>EXPO</em> (AMD) → Enable. Runs RAM at rated speed (e.g. 3200MHz instead of 2133MHz). Massive Fortnite FPS gain.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Block Auto-Updates During Gaming</div><div class="tc-desc">Settings → Windows Update → Advanced Options → Active Hours → set to your gaming window. Prevents update downloads from spiking CPU and disk mid-match.</div></div>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- IN-GAME SETTINGS -->
<section id="ingame">
  <div class="section-label"><span class="section-label-text">In-Game Settings</span></div>
  <div class="settings-wrap">
    <table>
      <thead><tr><th>Setting</th><th>Value</th><th>Reason</th></tr></thead>
      <tbody>
        <tr><td class="td-name">Window Mode</td><td class="td-val val-on">Fullscreen</td><td class="td-note">Exclusive fullscreen = minimum input lag vs. borderless</td></tr>
        <tr><td class="td-name">Resolution</td><td class="td-val val-on">Native (1920×1080)</td><td class="td-note">Match monitor native — sharpest image</td></tr>
        <tr><td class="td-name">Frame Rate Limit</td><td class="td-val val-on">Match monitor Hz</td><td class="td-note">Set to 144, 240, or Unlimited</td></tr>
        <tr><td class="td-name">3D Resolution</td><td class="td-val val-on">100%</td><td class="td-note">Never lower — blurs everything and hurts visibility</td></tr>
        <tr><td class="td-name">View Distance</td><td class="td-val val-mid">Near / Medium</td><td class="td-note">Biggest FPS gain. Near is fully viable competitively</td></tr>
        <tr><td class="td-name">Shadows</td><td class="td-val val-off">Off</td><td class="td-note">Largest single GPU drain. Off = cleaner + more FPS</td></tr>
        <tr><td class="td-name">Anti-Aliasing</td><td class="td-val val-off">Off</td><td class="td-note">Off = max FPS on sharp monitors; Epic if you want TSR</td></tr>
        <tr><td class="td-name">Textures</td><td class="td-val val-mid">Medium</td><td class="td-note">Low VRAM impact; medium looks fine</td></tr>
        <tr><td class="td-name">Effects Quality</td><td class="td-val val-off">Low</td><td class="td-note">Particle effects destroy FPS in fights — always Low</td></tr>
        <tr><td class="td-name">Post Processing</td><td class="td-val val-off">Low</td><td class="td-note">Removes bloom, depth of field, and film grain</td></tr>
        <tr><td class="td-name">Motion Blur</td><td class="td-val val-off">Off</td><td class="td-note">Adds latency and obscures targets</td></tr>
        <tr><td class="td-name">Rendering Mode</td><td class="td-val val-on">DirectX 12</td><td class="td-note">Better multi-threaded GPU use on modern hardware</td></tr>
        <tr><td class="td-name">NVIDIA Reflex</td><td class="td-val val-on">Enabled + Boost</td><td class="td-note">Single biggest latency reduction available in-game</td></tr>
        <tr><td class="td-name">VSync</td><td class="td-val val-off">Off</td><td class="td-note">Adds 1–2 frames of delay. Never use without G-Sync</td></tr>
        <tr><td class="td-name">Show FPS</td><td class="td-val val-on">On</td><td class="td-note">Always monitor your actual performance</td></tr>
      </tbody>
    </table>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- NVIDIA -->
<section>
  <div class="section-label"><span class="section-label-text">NVIDIA Control Panel</span></div>
  <div class="note-block">
    <span class="note-icon">💡</span>
    <div class="note-text"><strong>AMD Users:</strong> Radeon Software → Gaming → Fortnite: Anti-Lag = Enabled, Chill = Off, Image Sharpening = On, Texture Filtering = Performance.</div>
  </div>
  <div class="settings-wrap">
    <table>
      <thead><tr><th>Setting (3D Settings → Manage 3D Settings)</th><th>Value</th></tr></thead>
      <tbody>
        <tr><td class="td-name">Image Sharpening</td><td class="td-val val-on">On — Sharpening 0.50, Ignore Film Grain 0.17</td></tr>
        <tr><td class="td-name">Low Latency Mode</td><td class="td-val val-on">Ultra</td></tr>
        <tr><td class="td-name">Max Frame Rate</td><td class="td-val val-on">Set to your monitor's Hz</td></tr>
        <tr><td class="td-name">Power Management Mode</td><td class="td-val val-on">Prefer Maximum Performance</td></tr>
        <tr><td class="td-name">Texture Filtering — Quality</td><td class="td-val val-on">High Performance</td></tr>
        <tr><td class="td-name">Threaded Optimization</td><td class="td-val val-on">On</td></tr>
        <tr><td class="td-name">Vertical Sync</td><td class="td-val val-off">Off</td></tr>
        <tr><td class="td-name">Triple Buffering</td><td class="td-val val-off">Off</td></tr>
        <tr><td class="td-name">Antialiasing — FXAA</td><td class="td-val val-off">Off</td></tr>
        <tr><td class="td-name">Antialiasing — Mode</td><td class="td-val val-mid">Application-controlled</td></tr>
      </tbody>
    </table>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- CONFIG -->
<section id="config">
  <div class="section-label"><span class="section-label-text">GameUserSettings.ini Config</span></div>
  <p style="color:var(--text-dim);font-size:13px;margin-bottom:8px">Navigate to the path below, open in Notepad, paste these values, then right-click → Properties → <strong style="color:var(--g2)">check Read-Only</strong>.</p>
  <div class="code-showcase">
    <div class="code-topbar"><div class="dot-r"></div><div class="dot-y"></div><div class="dot-g"></div><span class="code-filename">%LOCALAPPDATA%\FortniteGame\Saved\Config\WindowsClient\GameUserSettings.ini</span></div>
    <div class="code-body-main"><span class="ln">01</span><span class="cm">; ─── Frame Rate Control ───────────────────</span>
<span class="ln">02</span><span class="ck">bSmoothFrameRate</span>=<span class="cv">False</span>
<span class="ln">03</span><span class="ck">FrameRateLimit</span>=<span class="cv">0.000000</span>         <span class="cm">; 0 = uncapped</span>
<span class="ln">04</span><span class="ck">bUseVSync</span>=<span class="cv">False</span>
<span class="ln">05</span><span class="ck">bUseDynamicResolution</span>=<span class="cv">False</span>
<span class="ln">06</span>
<span class="ln">07</span><span class="cm">; ─── Fullscreen / Resolution ──────────────</span>
<span class="ln">08</span><span class="ck">FullscreenMode</span>=<span class="cv">1</span>               <span class="cm">; 1 = exclusive fullscreen</span>
<span class="ln">09</span><span class="ck">LastConfirmedResolutionSizeX</span>=<span class="cv">1920</span>
<span class="ln">10</span><span class="ck">LastConfirmedResolutionSizeY</span>=<span class="cv">1080</span>
<span class="ln">11</span>
<span class="ln">12</span><span class="cm">; ─── Quality (Competitive / Max FPS) ─────</span>
<span class="ln">13</span><span class="ck">sg.ShadowQuality</span>=<span class="cv">0</span>
<span class="ln">14</span><span class="ck">sg.GlobalIlluminationQuality</span>=<span class="cv">0</span>
<span class="ln">15</span><span class="ck">sg.ReflectionQuality</span>=<span class="cv">0</span>
<span class="ln">16</span><span class="ck">sg.PostProcessQuality</span>=<span class="cv">0</span>
<span class="ln">17</span><span class="ck">sg.TextureQuality</span>=<span class="cv">1</span>          <span class="cm">; 0=Low 1=Med 2=High 3=Epic</span>
<span class="ln">18</span><span class="ck">sg.EffectsQuality</span>=<span class="cv">0</span>
<span class="ln">19</span><span class="ck">sg.ViewDistanceQuality</span>=<span class="cv">1</span>
<span class="ln">20</span><span class="ck">sg.AntiAliasingQuality</span>=<span class="cv">0</span></div>
  </div>
  <div class="warn-block" style="margin-top:16px"><span class="note-icon">⚠️</span><div class="warn-text"><strong>Read-Only is critical.</strong> Fortnite overwrites this file on every launch unless you protect it. Right-click → Properties → tick Read-Only → Apply.</div></div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- NETWORK -->
<section id="network">
  <div class="section-label"><span class="section-label-text">Network &amp; Ping Optimization</span></div>
  <div class="tweak-grid">
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Ethernet Over Wi-Fi</div><div class="tc-desc">Wired = consistent 1–5ms latency. Wi-Fi = variable 20–80ms with spikes. If wiring isn't possible, use Wi-Fi 6 on the 5GHz band exclusively.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-ping">🌐 Ping Fix</div><div class="tc-title">Switch DNS to 1.1.1.1</div><div class="tc-desc">Network Adapter Settings → IPv4 → Custom DNS → <code>1.1.1.1</code> primary, <code>1.0.0.1</code> secondary. Cloudflare DNS is faster than ISP default for most regions.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-ping">🌐 Ping Fix</div><div class="tc-title">Disable Network Throttling</div><div class="tc-desc">Run in Admin PowerShell:<br><code>Set-NetTCPSetting -SettingName internet -AutoTuningLevelLocal disabled</code></div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Close Bandwidth Hogs</div><div class="tc-desc">Before queuing: close browser, Discord video, OneDrive/Dropbox sync, Steam/Epic downloads. All compete for your upload during matches.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Select Nearest Fortnite Server</div><div class="tc-desc">Manually select <em>Recommended Region</em> in matchmaking rather than Auto. Prevents routing to a distant server during off-peak hours.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-ping">🌐 Ping Fix</div><div class="tc-title">Router QoS — Prioritize Gaming</div><div class="tc-desc">In your router settings, enable QoS and set your PC's MAC address as highest priority. Game packets win the bandwidth race against other devices.</div></div>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- HARDWARE -->
<section>
  <div class="section-label"><span class="section-label-text">Hardware &amp; Maintenance</span></div>
  <div class="tweak-grid">
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Install Fortnite on NVMe SSD</div><div class="tc-desc">HDD causes mid-match loading stutters as assets stream in. An NVMe SSD eliminates these entirely. SATA SSD is an acceptable middle ground.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-high">🔥 High Impact</div><div class="tc-title">Keep GPU Drivers Current</div><div class="tc-desc">Use GeForce Experience (Nvidia) or Radeon Software (AMD). Outdated GPU drivers are one of the most common causes of random crashes and frame spikes.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Clear Fortnite Shader Cache</div><div class="tc-desc">Delete: <code>%LOCALAPPDATA%\FortniteGame\Saved\Cache</code>. Corrupt shader cache = stutters every time a new visual effect appears. Let it rebuild clean.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Confirm Monitor at Max Hz</div><div class="tc-desc">Settings → System → Display → Advanced Display → verify your monitor shows its correct refresh rate. Windows resets to 60Hz after driver updates — even on 240Hz panels.</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Disable Mouse Acceleration</div><div class="tc-desc">Settings → Mouse → Additional Settings → Pointer Options → uncheck <em>Enhance pointer precision</em>. Consistent 1:1 tracking at low DPI (400–800).</div></div>
    <div class="tweak-card"><div class="impact-chip chip-med">⚡ Medium</div><div class="tc-title">Clean PC &amp; Repaste CPU/GPU</div><div class="tc-desc">Dust causes thermal throttling — CPU and GPU reduce frequency to protect themselves. Clean every 3–6 months and reapply thermal paste annually.</div></div>
  </div>
  <div class="info-row">
    <div class="info-card"><span class="info-icon">⚡</span><span class="info-num">40+</span><span class="info-label">Total Tweaks</span></div>
    <div class="info-card"><span class="info-icon">🎯</span><span class="info-num">~30%</span><span class="info-label">Avg FPS Boost</span></div>
    <div class="info-card"><span class="info-icon">🌐</span><span class="info-num">&lt;5ms</span><span class="info-label">Target Ping</span></div>
    <div class="info-card"><span class="info-icon">🔧</span><span class="info-num">0</span><span class="info-label">Cost</span></div>
  </div>
</section>

<div class="section-divider"><div class="divider-line"></div></div>

<!-- CHECKLIST -->
<section>
  <div class="section-label"><span class="section-label-text">Pre-Game Session Checklist</span></div>
  <div class="checklist">
    <div class="cl-item"><div class="cl-box">✓</div>Close all background apps before launching</div>
    <div class="cl-item"><div class="cl-box">✓</div>Ethernet plugged in or 5GHz Wi-Fi confirmed</div>
    <div class="cl-item"><div class="cl-box">✓</div>Monitor confirmed running at max Hz</div>
    <div class="cl-item"><div class="cl-box">✓</div>Process priority set to High after launch</div>
    <div class="cl-item"><div class="cl-box">✓</div>NVIDIA Reflex → Enabled + Boost active</div>
    <div class="cl-item"><div class="cl-box">✓</div>GameUserSettings.ini still set to Read-Only</div>
    <div class="cl-item"><div class="cl-box">✓</div>No Windows Update actively downloading</div>
    <div class="cl-item"><div class="cl-box">✓</div>Power plan set to High Performance</div>
  </div>
  <div class="tag-row" style="margin-top:20px">
    <span class="tag">DirectX 12</span><span class="tag">NVIDIA Reflex</span><span class="tag">XMP Enabled</span>
    <span class="tag">Shadows Off</span><span class="tag">Effects Low</span><span class="tag">Exclusive Fullscreen</span>
    <span class="tag">VSync Off</span><span class="tag">Read-Only Config</span><span class="tag">Wired Connection</span><span class="tag">1.1.1.1 DNS</span>
  </div>
</section>

<footer>
  <div class="footer-logo">XYLEX TWEAKS</div>
  <div class="footer-note">Built for Fortnite players who want every frame. · Free forever.</div>
</footer>

<script>
/* ═══════════════════════════════════════
   CURSOR
═══════════════════════════════════════ */
const dot = document.getElementById('cursor-dot');
const ring = document.getElementById('cursor-ring');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{mx=e.clientX;my=e.clientY;dot.style.left=mx+'px';dot.style.top=my+'px'});
(function rl(){rx+=(mx-rx)*.14;ry+=(my-ry)*.14;ring.style.left=rx+'px';ring.style.top=ry+'px';requestAnimationFrame(rl)})();
document.querySelectorAll('a,button,.tweak-card,.info-card,.cl-item,.tag').forEach(el=>{
  el.addEventListener('mouseenter',()=>{dot.style.width='16px';dot.style.height='16px';ring.style.width='48px';ring.style.height='48px';ring.style.borderColor='rgba(0,229,255,0.6)'});
  el.addEventListener('mouseleave',()=>{dot.style.width='8px';dot.style.height='8px';ring.style.width='28px';ring.style.height='28px';ring.style.borderColor='rgba(0,255,100,0.5)'});
});

/* ═══════════════════════════════════════
   TRAIL CANVAS
═══════════════════════════════════════ */
const tCanvas=document.getElementById('trail-canvas');
const tCtx=tCanvas.getContext('2d');
function resizeTCanvas(){tCanvas.width=window.innerWidth;tCanvas.height=window.innerHeight}
resizeTCanvas();window.addEventListener('resize',resizeTCanvas);
const tParticles=[];
class TParticle{constructor(x,y){this.x=x;this.y=y;this.life=1;this.size=Math.random()*3.5+1;this.speed=Math.random()*.8+.2;this.vx=(Math.random()-.5)*1.2;this.vy=(Math.random()-.5)*1.2;this.hue=175+Math.random()*20}
update(){this.x+=this.vx;this.y+=this.vy;this.life-=.022*this.speed;this.size*=.98;this.hue+=.5}
draw(c){c.save();c.globalAlpha=this.life*.85;c.shadowBlur=8;c.shadowColor=`hsl(${this.hue},100%,60%)`;c.fillStyle=`hsl(${this.hue},100%,60%)`;c.beginPath();c.arc(this.x,this.y,this.size,0,Math.PI*2);c.fill();c.restore()}}
const tPoints=[];let lx=0,ly=0;
document.addEventListener('mousemove',e=>{
  const x=e.clientX,y=e.clientY;
  tPoints.push({x,y,age:1});if(tPoints.length>60)tPoints.shift();
  const d=Math.hypot(x-lx,y-ly);
  if(d>4){const c=Math.min(3,Math.floor(d/5));for(let i=0;i<c;i++)tParticles.push(new TParticle(x,y));if(tParticles.length>120)tParticles.splice(0,tParticles.length-120);lx=x;ly=y}
});
function drawTrail(){
  tCtx.clearRect(0,0,tCanvas.width,tCanvas.height);
  if(tPoints.length>2){tCtx.save();tCtx.lineCap='round';tCtx.lineJoin='round';
    for(let i=1;i<tPoints.length;i++){const t=i/tPoints.length,p=tPoints[i],pp=tPoints[i-1];
      const hue=175+(1-t)*25,alpha=t*.7,width=t*2.5;
      tCtx.beginPath();tCtx.strokeStyle=`hsla(${hue},100%,60%,${alpha})`;tCtx.lineWidth=width;tCtx.shadowBlur=10;tCtx.shadowColor=`hsla(${hue},100%,70%,${alpha*.6})`;tCtx.moveTo(pp.x,pp.y);tCtx.lineTo(p.x,p.y);tCtx.stroke()}
    tCtx.restore()}
  for(let i=tParticles.length-1;i>=0;i--){const p=tParticles[i];p.update();p.draw(tCtx);if(p.life<=0||p.size<.2)tParticles.splice(i,1)}
  for(let i=tPoints.length-1;i>=0;i--){tPoints[i].age-=.02;if(tPoints[i].age<=0)tPoints.splice(i,1)}
  requestAnimationFrame(drawTrail)}
drawTrail();

/* ═══════════════════════════════════════
   HERO VFX CANVAS
═══════════════════════════════════════ */
const vCanvas=document.getElementById('vfx-canvas');
const vCtx=vCanvas.getContext('2d');
const hero=document.querySelector('.hero');
function resizeVCanvas(){vCanvas.width=hero.offsetWidth;vCanvas.height=hero.offsetHeight}
resizeVCanvas();window.addEventListener('resize',resizeVCanvas);
const W=()=>vCanvas.width,H=()=>vCanvas.height;

/* ── DATA RAIN ── */
const COLS=Math.floor(window.innerWidth/22);
const drops=Array.from({length:COLS},()=>Math.random()*-100);
const CHARS='01XYLEX⚡FPS0MS10240';

/* ── LIGHTNING BOLTS ── */
class Lightning{
  constructor(){this.reset()}
  reset(){this.x=Math.random()*W();this.y=0;this.segs=[];this.alpha=0;this.maxAlpha=.5+Math.random()*.5;this.life=0;this.maxLife=20+Math.random()*15;this.color=Math.random()<.6?'0,255,100':'0,229,255';
    let cx=this.x,cy=0;for(let i=0;i<8+Math.random()*6;i++){cx+=(Math.random()-.5)*80;cy+=Math.random()*60+20;this.segs.push({x:cx,y:cy})}}
  update(){this.life++;if(this.life<4)this.alpha=this.life/4*this.maxAlpha;else if(this.life>this.maxLife-4)this.alpha=(this.maxLife-this.life)/4*this.maxAlpha;else this.alpha=this.maxAlpha}
  draw(c){if(this.life>=this.maxLife)return;c.save();c.strokeStyle=`rgba(${this.color},${this.alpha})`;c.lineWidth=1.5;c.shadowBlur=12;c.shadowColor=`rgba(${this.color},${this.alpha*.5})`;c.beginPath();c.moveTo(this.x,0);for(const s of this.segs)c.lineTo(s.x,s.y);c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

/* ── SCAN LINES ── */
let scanY=0;

/* ── HEX NODES ── */
class HexNode{
  constructor(){this.reset()}
  reset(){this.x=Math.random()*W();this.y=Math.random()*H();this.r=20+Math.random()*20;this.alpha=0;this.life=0;this.maxLife=120+Math.random()*80;this.color=Math.random()<.7?'0,255,100':'0,229,255'}
  update(){this.life++;if(this.life<20)this.alpha=this.life/20*.3;else if(this.life>this.maxLife-20)this.alpha=(this.maxLife-this.life)/20*.3;else this.alpha=.3}
  draw(c){c.save();c.strokeStyle=`rgba(${this.color},${this.alpha*.5})`;c.lineWidth=1;c.shadowBlur=6;c.shadowColor=`rgba(${this.color},${this.alpha*.3})`;c.beginPath();for(let i=0;i<6;i++){const a=i*Math.PI/3,nx=this.x+this.r*Math.cos(a),ny=this.y+this.r*Math.sin(a);i===0?c.moveTo(nx,ny):c.lineTo(nx,ny)}c.closePath();c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

/* ── ENERGY RINGS ── */
class EnergyRing{
  constructor(){this.x=W()/2;this.y=H()/2;this.r=0;this.life=0;this.maxLife=80+Math.random()*40;this.color=Math.random()<.6?'0,255,100':'0,229,255'}
  update(){this.life++;this.r=this.life*(W()*.007)}
  draw(c){const alpha=(1-this.life/this.maxLife)*.4;c.save();c.strokeStyle=`rgba(${this.color},${alpha})`;c.lineWidth=1;c.shadowBlur=8;c.shadowColor=`rgba(${this.color},${alpha*.5})`;c.beginPath();c.arc(this.x,this.y,this.r,0,Math.PI*2);c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

/* ── GRID PULSE LINES ── */
class GridPulse{
  constructor(){this.isH=Math.random()<.5;this.pos=Math.random()*(this.isH?H():W());this.life=0;this.maxLife=60+Math.random()*40;this.color=Math.random()<.7?'0,255,100':'0,229,255'}
  update(){this.life++}
  draw(c){const alpha=(1-this.life/this.maxLife)*.2;c.save();c.strokeStyle=`rgba(${this.color},${alpha})`;c.lineWidth=1;c.shadowBlur=6;c.shadowColor=`rgba(${this.color},${alpha*.5})`;c.beginPath();if(this.isH){c.moveTo(0,this.pos);c.lineTo(W(),this.pos)}else{c.moveTo(this.pos,0);c.lineTo(this.pos,H())}c.stroke();c.restore()}
  done(){return this.life>=this.maxLife}}

const lightnings=[];
const hexNodes=Array.from({length:8},()=>new HexNode());
const energyRings=[new EnergyRing()];
const gridPulses=[];
let frame=0;

function drawVFX(){
  vCtx.clearRect(0,0,W(),H());
  frame++;

  /* DATA RAIN */
  vCtx.font='13px JetBrains Mono,monospace';
  for(let i=0;i<COLS;i++){
    const ch=CHARS[Math.floor(Math.random()*CHARS.length)];
    const x=i*22,y=drops[i]*22;
    const alpha=Math.random()*.15+.03;
    vCtx.fillStyle=`rgba(0,255,100,${alpha})`;
    if(y>0&&y<H())vCtx.fillText(ch,x,y);
    drops[i]+=.3;
    if(drops[i]*22>H()&&Math.random()>.97)drops[i]=0;
  }

  /* LIGHTNING — spawn every ~120 frames */
  if(frame%120===0&&Math.random()<.7)lightnings.push(new Lightning());
  for(let i=lightnings.length-1;i>=0;i--){lightnings[i].update();lightnings[i].draw(vCtx);if(lightnings[i].done())lightnings.splice(i,1)}

  /* HEX NODES */
  for(let i=0;i<hexNodes.length;i++){hexNodes[i].update();hexNodes[i].draw(vCtx);if(hexNodes[i].done())hexNodes[i]=new HexNode()}

  /* ENERGY RINGS — spawn every 90 frames */
  if(frame%90===0)energyRings.push(new EnergyRing());
  for(let i=energyRings.length-1;i>=0;i--){energyRings[i].update();energyRings[i].draw(vCtx);if(energyRings[i].done())energyRings.splice(i,1)}

  /* GRID PULSES — spawn every 70 frames */
  if(frame%70===0)gridPulses.push(new GridPulse());
  for(let i=gridPulses.length-1;i>=0;i--){gridPulses[i].update();gridPulses[i].draw(vCtx);if(gridPulses[i].done())gridPulses.splice(i,1)}

  /* HORIZONTAL SCAN LINE */
  scanY=(scanY+1.2)%H();
  const sg=vCtx.createLinearGradient(0,scanY-30,0,scanY+30);
  sg.addColorStop(0,'rgba(0,255,100,0)');
  sg.addColorStop(.5,'rgba(0,255,100,0.06)');
  sg.addColorStop(1,'rgba(0,255,100,0)');
  vCtx.fillStyle=sg;vCtx.fillRect(0,scanY-30,W(),60);

  requestAnimationFrame(drawVFX)}
drawVFX();

/* ═══════════════════════════════════════
   SCROLL REVEAL
═══════════════════════════════════════ */
const obs=new IntersectionObserver(entries=>{
  entries.forEach((e,i)=>{if(e.isIntersecting){setTimeout(()=>{e.target.style.opacity='1';e.target.style.transform='translateY(0)'},i*60);obs.unobserve(e.target)}})
},{threshold:.1});
document.querySelectorAll('.tweak-card,.info-card,.cl-item').forEach(el=>{el.style.opacity='0';el.style.transform='translateY(20px)';el.style.transition='opacity .4s ease,transform .4s ease';obs.observe(el)});
</script>
</body>
</html>
