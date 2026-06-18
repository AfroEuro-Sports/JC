# JC
Jordan Gimsay Training 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Jordan Gimsay · Winger Trial Preparation 2026 · AfroEuro Services</title>
<style>
/* ─── Reset & Tokens ─────────────────────────────── */
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --y:#F0C800;--b:#000;--w:#fff;
  --c1:rgba(255,255,255,.03);--c2:rgba(255,255,255,.06);
  --gb:rgba(240,200,0,.14);--gbh:rgba(240,200,0,.45);
  --glow:0 0 24px rgba(240,200,0,.25);
  --glow2:0 0 40px rgba(240,200,0,.4),0 0 80px rgba(240,200,0,.12);
  --r:14px;
  --f:'Segoe UI','Inter','Helvetica Neue',Helvetica,sans-serif;
}
html{scroll-behavior:smooth;overflow-x:hidden}
body{background:#000;color:#fff;font-family:var(--f);min-height:100vh;overflow-x:hidden}
::selection{background:var(--y);color:#000}
::-webkit-scrollbar{width:4px}
::-webkit-scrollbar-track{background:#050505}
::-webkit-scrollbar-thumb{background:#252525;border-radius:2px}

/* ─── Keyframes ─────────────────────────────────── */
@keyframes fadeUp{from{opacity:0;transform:translateY(28px)}to{opacity:1;transform:translateY(0)}}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
@keyframes glowPulse{0%,100%{text-shadow:0 0 20px rgba(240,200,0,0)}50%{text-shadow:0 0 35px rgba(240,200,0,.6)}}
@keyframes shimmer{0%{background-position:-200% 0}100%{background-position:200% 0}}
@keyframes floatBob{0%,100%{transform:translateY(0) rotate(0deg)}40%{transform:translateY(-10px) rotate(.8deg)}70%{transform:translateY(-5px) rotate(-.5deg)}}
@keyframes borderSpin{0%{border-color:rgba(240,200,0,.08)}50%{border-color:rgba(240,200,0,.45)}100%{border-color:rgba(240,200,0,.08)}}
@keyframes rippleOut{0%{transform:scale(0);opacity:.7}100%{transform:scale(3.5);opacity:0}}
@keyframes scanMove{0%{top:-8%}100%{top:108%}}
@keyframes tabSlide{from{opacity:0;transform:translateX(16px)}to{opacity:1;transform:translateX(0)}}
@keyframes progressRing{from{stroke-dashoffset:283}to{stroke-dashoffset:var(--d,200)}}
@keyframes countBounce{0%{transform:scale(.8);opacity:0}60%{transform:scale(1.08)}100%{transform:scale(1);opacity:1}}
@keyframes cursorBlink{0%,100%{opacity:1}50%{opacity:0}}
@keyframes cardsIn{from{opacity:0;transform:translateY(20px) scale(.97)}to{opacity:1;transform:translateY(0) scale(1)}}
@keyframes lineGrow{from{width:0}to{width:100%}}

/* ─── Scroll bar ───────────────────────────────── */
#sbar{position:fixed;top:0;left:0;height:2px;background:linear-gradient(90deg,var(--y),rgba(240,200,0,.4));z-index:999;width:0;transition:width .12s}

/* ─── Canvases ─────────────────────────────────── */
#cvPitch,#cvPart{position:fixed;inset:0;pointer-events:none}
#cvPitch{z-index:0;opacity:.85}
#cvPart{z-index:1}
.scan{position:fixed;inset:0;pointer-events:none;z-index:2;overflow:hidden}
.scan::after{content:'';position:absolute;left:0;right:0;height:50px;background:linear-gradient(transparent,rgba(240,200,0,.012),transparent);animation:scanMove 9s linear infinite}

/* ─── Layout ───────────────────────────────────── */
.wrap{position:relative;z-index:10}
.mx{max-width:1200px;margin:0 auto;padding:0 22px}

/* ═══ HERO ════════════════════════════════════════ */
.hero{min-height:100vh;display:flex;align-items:center;padding:90px 22px 70px;position:relative;overflow:hidden;background:radial-gradient(ellipse 90% 70% at 65% 45%,rgba(240,200,0,.04) 0%,transparent 70%)}
.hero::before{content:'';position:absolute;inset:0;background:linear-gradient(180deg,rgba(240,200,0,.025) 0%,transparent 40%,rgba(240,200,0,.015) 100%)}
.hero-inner{max-width:1200px;margin:0 auto;width:100%;display:grid;grid-template-columns:1fr 280px;gap:50px;align-items:center}
@media(max-width:900px){.hero-inner{grid-template-columns:1fr;}.hero-rings{display:none!important}}
/* Logo */
.logo-row{display:flex;align-items:center;gap:18px;margin-bottom:44px;animation:fadeUp .6s ease both}
.logo-svg{animation:floatBob 8s ease-in-out infinite;flex-shrink:0}
.logo-txt .ln{font-size:26px;font-weight:900}
.logo-txt .ln span:first-child{color:var(--y)}
.logo-txt .lt{font-size:9px;color:#444;letter-spacing:.22em;text-transform:uppercase;display:block;margin-top:3px}

/* Hero copy */
.h-ey{font-size:10px;letter-spacing:.28em;color:var(--y);text-transform:uppercase;font-weight:700;margin-bottom:12px;animation:fadeUp .55s .1s ease both;opacity:0}
.h-nm{font-size:clamp(22px,3vw,30px);font-weight:900;color:var(--y);letter-spacing:.04em;text-transform:uppercase;margin-bottom:6px;animation:fadeUp .55s .15s ease both;opacity:0;animation:glowPulse 4s 1.5s ease-in-out infinite,fadeUp .55s .15s ease both;text-shadow:0 0 30px rgba(240,200,0,.35)}
.h-ttl{font-size:clamp(46px,8vw,96px);font-weight:900;line-height:.95;letter-spacing:-.025em;margin-bottom:10px;animation:fadeUp .55s .2s ease both;opacity:0}
.h-ttl em{color:var(--y);font-style:normal}
.h-sub{font-size:14px;color:#3a3a3a;margin-bottom:38px;animation:fadeUp .55s .3s ease both;opacity:0}

/* Pills */
.pills{display:flex;flex-wrap:wrap;gap:10px;margin-bottom:42px;animation:fadeUp .55s .4s ease both;opacity:0}
.pill{display:flex;align-items:center;gap:9px;padding:8px 18px;border-radius:50px;background:rgba(240,200,0,.06);border:1px solid rgba(240,200,0,.18);transition:all .25s;cursor:default;backdrop-filter:blur(8px)}
.pill:hover{background:rgba(240,200,0,.12);border-color:rgba(240,200,0,.4);box-shadow:var(--glow)}
.pl{font-size:8px;color:var(--y);font-weight:700;text-transform:uppercase;letter-spacing:.14em}
.pv{font-size:14px;font-weight:800}

/* Countdown */
.cd-wrap{animation:fadeUp .55s .5s ease both;opacity:0}
.cd-title{font-size:8px;color:#2a2a2a;text-transform:uppercase;letter-spacing:.22em;font-weight:700;margin-bottom:12px}
.cd{display:inline-flex;align-items:stretch;gap:3px;background:rgba(255,255,255,.025);border:1px solid rgba(240,200,0,.14);border-radius:12px;padding:18px 22px;backdrop-filter:blur(14px)}
.cu{text-align:center;min-width:66px}
.cn{font-size:40px;font-weight:900;color:var(--y);line-height:1;letter-spacing:-.04em;font-variant-numeric:tabular-nums;text-shadow:0 0 18px rgba(240,200,0,.35)}
.cl{font-size:7px;color:#2e2e2e;text-transform:uppercase;letter-spacing:.18em;font-weight:700;margin-top:4px}
.cs{font-size:36px;font-weight:900;color:#141414;display:flex;align-items:center;padding:0 2px 14px}

/* Progress Rings */
.hero-rings{display:grid;grid-template-columns:1fr 1fr;gap:14px;opacity:0;animation:fadeIn .8s .9s ease both}
.rc{background:rgba(255,255,255,.025);border:1px solid rgba(240,200,0,.1);border-radius:12px;padding:16px;text-align:center;transition:all .35s;backdrop-filter:blur(8px);cursor:pointer}
.rc:hover{border-color:rgba(240,200,0,.4);box-shadow:var(--glow);transform:translateY(-3px)}
.rc svg{overflow:visible;display:block;margin:0 auto}
.rb{fill:none;stroke:#111;stroke-width:6}
.rf{fill:none;stroke:var(--y);stroke-width:6;stroke-linecap:round;stroke-dasharray:283;stroke-dashoffset:283;transform-origin:50% 50%;transform:rotate(-90deg);transition:stroke-dashoffset 1.6s cubic-bezier(.4,0,.2,1)}
.rn{font-size:9px;color:#3a3a3a;font-weight:700;text-transform:uppercase;letter-spacing:.1em;margin-top:8px}
.rp{font-size:20px;font-weight:900;color:var(--y);margin-top:2px}

/* ═══ TIMELINE ════════════════════════════════════ */
.tl-sec{padding:64px 22px;background:radial-gradient(ellipse 70% 50% at 50% 50%,rgba(240,200,0,.025),transparent)}
.sec-hd{text-align:center;margin-bottom:44px}
.sec-ey{font-size:9px;color:var(--y);letter-spacing:.28em;text-transform:uppercase;font-weight:700;display:block;margin-bottom:10px}
.sec-ti{font-size:clamp(28px,4vw,48px);font-weight:900;letter-spacing:-.02em}

.tl{display:grid;grid-template-columns:repeat(4,1fr);max-width:1100px;margin:0 auto;position:relative}
.tl::before{content:'';position:absolute;top:40px;left:12.5%;right:12.5%;height:2px;background:linear-gradient(90deg,transparent,rgba(240,200,0,.5),rgba(240,200,0,.9),rgba(240,200,0,.5),transparent)}
.tli{text-align:center;padding:0 10px;position:relative}
.tld{width:80px;height:80px;border-radius:50%;background:rgba(240,200,0,.07);border:2px solid rgba(240,200,0,.25);display:flex;align-items:center;justify-content:center;margin:0 auto 16px;font-size:26px;position:relative;cursor:pointer;transition:all .4s cubic-bezier(.4,0,.2,1)}
.tld:hover,.tld.on{background:rgba(240,200,0,.18);border-color:var(--y);box-shadow:var(--glow2);transform:scale(1.1)}
.tld::after{content:'';position:absolute;inset:-5px;border-radius:50%;border:1px solid rgba(240,200,0,.12);animation:borderSpin 4s ease-in-out infinite}
.tlw{font-size:9px;color:var(--y);font-weight:700;letter-spacing:.15em;text-transform:uppercase;margin-bottom:4px}
.tlth{font-size:14px;font-weight:800;margin-bottom:4px}
.tldt{font-size:10px;color:#3a3a3a;margin-bottom:10px}
.tltags{display:flex;gap:4px;justify-content:center;flex-wrap:wrap}
.ttag{font-size:8px;padding:2px 8px;border-radius:20px;font-weight:700;letter-spacing:.06em}
.ttag.p{background:rgba(50,180,50,.14);color:#50C050;border:1px solid rgba(50,180,50,.22)}
.ttag.g{background:rgba(240,200,0,.1);color:var(--y);border:1px solid rgba(240,200,0,.28)}

/* ═══ WEEK NAV ════════════════════════════════════ */
.wn{position:sticky;top:0;z-index:50;background:rgba(0,0,0,.92);border-bottom:1px solid rgba(255,255,255,.04);backdrop-filter:blur(22px);-webkit-backdrop-filter:blur(22px)}
.wni{max-width:1200px;margin:0 auto;display:flex;overflow-x:auto;scrollbar-width:none}
.wni::-webkit-scrollbar{display:none}
.wtab{flex:0 0 auto;padding:16px 22px;border:none;background:transparent;color:#2e2e2e;font-family:var(--f);font-weight:800;font-size:11px;letter-spacing:.14em;text-transform:uppercase;cursor:pointer;white-space:nowrap;position:relative;overflow:hidden;transition:color .2s;min-width:110px}
.wtab::after{content:'';position:absolute;bottom:0;left:50%;right:50%;height:2px;background:var(--y);transition:all .3s cubic-bezier(.4,0,.2,1)}
.wtab:hover{color:#777}
.wtab.on{color:var(--y)}
.wtab.on::after{left:0;right:0}
.wtab .tr{display:block;font-size:8px;font-weight:500;opacity:.45;margin-top:2px;letter-spacing:.04em}

/* ═══ WEEK PANELS ═════════════════════════════════ */
.main{max-width:1200px;margin:0 auto;padding:32px 22px 70px}
.wp{display:none}
.wp.on{display:block;animation:cardsIn .32s ease both}

/* Week banner */
.wb{position:relative;height:224px;border-radius:var(--r);overflow:hidden;margin-bottom:28px;background:#050505;border:1px solid rgba(255,255,255,.04)}
.wb-img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;filter:brightness(.22) saturate(.65);transition:transform .5s ease}
.wb:hover .wb-img{transform:scale(1.04)}
.wb-sheen{position:absolute;inset:0;background:linear-gradient(108deg,transparent 30%,rgba(240,200,0,.07) 50%,transparent 70%);animation:shimmer 5s ease-in-out infinite;background-size:200%;pointer-events:none}
.wb-content{position:absolute;inset:0;padding:26px 30px;display:flex;flex-direction:column;justify-content:flex-end}
.wb-ey{font-size:9px;color:var(--y);letter-spacing:.22em;text-transform:uppercase;font-weight:700;margin-bottom:8px}
.wb-title{font-size:clamp(30px,5vw,52px);font-weight:900;line-height:1.0;letter-spacing:-.02em}
.wb-sub{color:rgba(255,255,255,.35);font-size:13px;margin-top:5px}
.wb-line{position:absolute;bottom:0;left:0;right:0;height:3px;background:linear-gradient(90deg,var(--y),transparent)}

/* Progress row */
.wm{display:flex;justify-content:space-between;align-items:center;margin-bottom:22px;flex-wrap:wrap;gap:12px}
.pdots{display:flex;gap:8px;align-items:center}
.pd{height:6px;border-radius:3px;background:#0e0e0e;transition:all .42s cubic-bezier(.4,0,.2,1)}
.pd.on{background:var(--y);width:26px!important}
.pd.dn{background:rgba(240,200,0,.28)}
.wsc{font-size:10px;color:#1e1e1e;font-weight:600}

/* Session grid */
.sg{display:grid;grid-template-columns:repeat(auto-fill,minmax(265px,1fr));gap:18px;margin-bottom:26px}

/* 3D flip card */
.fc{height:470px;cursor:pointer;perspective:1000px;transform-style:preserve-3d}
.fci{width:100%;height:100%;position:relative;transform-style:preserve-3d;transition:transform .68s cubic-bezier(.4,0,.2,1)}
.fc.flip .fci{transform:rotateY(180deg)}
.face{position:absolute;inset:0;border-radius:var(--r);overflow:hidden;backface-visibility:hidden;-webkit-backface-visibility:hidden}
.back-face{transform:rotateY(180deg)}

/* Front face */
.ff{display:flex;flex-direction:column;background:rgba(255,255,255,.026);border:1px solid rgba(255,255,255,.06);backdrop-filter:blur(14px);transition:border-color .3s,box-shadow .3s}
.fc:hover .ff{border-color:rgba(240,200,0,.32);box-shadow:0 22px 60px rgba(0,0,0,.5),0 0 28px rgba(240,200,0,.08)}
.ff.gy{background:rgba(240,200,0,.028);border:1px solid rgba(240,200,0,.18)}
.fc:hover .ff.gy{border-color:rgba(240,200,0,.5);box-shadow:0 22px 60px rgba(0,0,0,.5),var(--glow)}

/* Card image strip */
.ci{position:relative;height:158px;overflow:hidden;flex-shrink:0}
.ci img{width:100%;height:100%;object-fit:cover;filter:brightness(.28) saturate(.55);transition:filter .4s,transform .4s}
.fc:hover .ci img{filter:brightness(.38) saturate(.75);transform:scale(1.06)}
.cio{position:absolute;inset:0;padding:13px;display:flex;flex-direction:column;justify-content:space-between}
.cib{display:flex;justify-content:space-between;align-items:flex-start}
.bt{padding:4px 11px;border-radius:6px;font-size:9px;font-weight:800;letter-spacing:.12em}
.bt.pi{background:rgba(255,255,255,.12);color:#fff}
.bt.gy2{background:var(--y);color:#000}
.bd{background:rgba(0,0,0,.72);color:#777;padding:4px 9px;border-radius:6px;font-size:9px;backdrop-filter:blur(4px)}
.cdy{font-size:11px;color:var(--y);font-weight:700;letter-spacing:.08em;margin-bottom:3px}
.ctt{font-size:16px;font-weight:900;line-height:1.15;text-shadow:0 2px 10px rgba(0,0,0,.9)}

/* Card body */
.cb{padding:15px;flex:1;display:flex;flex-direction:column;gap:9px}
.cbm{display:flex;justify-content:space-between;align-items:center}
.cf2{font-size:9px;font-weight:700;text-transform:uppercase;letter-spacing:.14em}
.ch{font-size:9px;color:#1e1e1e}
.dps{}
.dp{display:flex;gap:9px;align-items:flex-start;padding:7px 0;border-bottom:1px solid rgba(255,255,255,.04)}
.dp:last-child{border-bottom:none}
.dn{min-width:20px;height:20px;border-radius:4px;background:rgba(240,200,0,.09);display:flex;align-items:center;justify-content:center;font-size:9px;font-weight:900;color:var(--y);flex-shrink:0;margin-top:1px}
.dt{flex:1;font-size:11px;color:#484848;line-height:1.4}
.dt b{color:rgba(255,255,255,.68);display:block;font-size:11px;margin-bottom:1px}
.cm{text-align:center;font-size:10px;color:#181818;padding-top:6px}

/* Back face */
.bf{height:100%;background:rgba(0,0,0,.96);border:1px solid rgba(240,200,0,.28);border-radius:var(--r);padding:17px;overflow-y:auto;display:flex;flex-direction:column;backdrop-filter:blur(20px)}
.bf::-webkit-scrollbar{width:3px}
.bf::-webkit-scrollbar-thumb{background:#2a2a2a;border-radius:2px}
.bfh{margin-bottom:13px;padding-bottom:11px;border-bottom:1px solid rgba(255,255,255,.05)}
.bfday{font-size:9px;color:var(--y);font-weight:700;letter-spacing:.12em;margin-bottom:4px}
.bftit{font-size:17px;font-weight:900;line-height:1.2}
.bfsub{font-size:10px;color:#3a3a3a;margin-top:3px;font-style:italic}
.bblk{font-size:8px;color:var(--y);font-weight:800;letter-spacing:.18em;text-transform:uppercase;padding:7px 0 4px;border-bottom:1px solid rgba(240,200,0,.14);margin-bottom:5px;margin-top:9px}
.bblk:first-child{margin-top:0}
.bdr{display:flex;gap:9px;align-items:flex-start;padding:6px 0;border-bottom:1px solid rgba(255,255,255,.03)}
.bdr:last-child{border-bottom:none}
.bdn{min-width:22px;height:22px;border-radius:5px;background:rgba(240,200,0,.1);display:flex;align-items:center;justify-content:center;font-size:9px;font-weight:900;color:var(--y);flex-shrink:0;margin-top:1px}
.bdd{flex:1}
.bdn2{font-size:11.5px;font-weight:700;color:#fff;margin-bottom:2px}
.bdr2{font-size:10px;color:var(--y);font-weight:600;margin-bottom:2px}
.bdd2{font-size:10px;color:#4a4a4a;line-height:1.45}
.btip{margin-top:13px;padding:10px 13px;background:rgba(240,200,0,.05);border-left:3px solid var(--y);border-radius:0 8px 8px 0;flex-shrink:0}
.btiplab{font-size:8px;color:var(--y);font-weight:800;letter-spacing:.12em;margin-bottom:4px}
.btiptxt{font-size:11px;color:#999;line-height:1.55;font-style:italic}
.bclose{text-align:center;font-size:9px;color:#1e1e1e;font-weight:600;letter-spacing:.1em;text-transform:uppercase;margin-top:11px;flex-shrink:0}

/* Week stats bar */
.ws{background:rgba(255,255,255,.02);border:1px solid rgba(255,255,255,.05);border-radius:12px;padding:20px 24px;display:flex;flex-wrap:wrap;gap:28px;align-items:center;margin-bottom:26px;backdrop-filter:blur(8px)}
.wsv{font-size:32px;font-weight:900;line-height:1}
.wsl{font-size:8px;color:#1e1e1e;text-transform:uppercase;letter-spacing:.16em;font-weight:700;margin-top:3px}
.wss{flex:1}
.wsm{font-size:11px;color:#1a1a1a;text-align:right}
.wsm.tp{color:#22c55e;font-weight:800;font-size:13px}

/* Day strip */
.ds{background:rgba(255,255,255,.02);border:1px solid rgba(255,255,255,.04);border-radius:12px;padding:17px;margin-bottom:42px}
.dsl{font-size:8px;color:#1e1e1e;text-transform:uppercase;letter-spacing:.18em;font-weight:700;margin-bottom:12px}
.dsc{display:flex;gap:6px}
.dc{flex:1;min-width:38px;text-align:center;border-radius:8px;padding:10px 4px;border:1px solid #080808;transition:all .3s}
.dc.pi{background:rgba(8,20,8,.9);border-color:rgba(20,50,20,.9)}
.dc.gy{background:rgba(20,15,0,.9);border-color:rgba(100,85,0,.6)}
.dc.rs{background:rgba(6,6,6,.7)}
.dcd{font-size:9px;font-weight:800;letter-spacing:.1em}
.dc.pi .dcd{color:#4ab84a}
.dc.gy .dcd{color:var(--y)}
.dc.rs .dcd{color:#181818}
.dct{font-size:8px;margin-top:4px;font-weight:600}
.dc.pi .dct{color:#1a401a}
.dc.gy .dct{color:#504400}
.dc.rs .dct{color:#111}

/* ═══ NUTRITION ════════════════════════════════════ */
.sec2{max-width:1200px;margin:0 auto;padding:0 22px 64px}
.sec-hd2{margin-bottom:26px}
.ng{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:14px}
.nc{background:rgba(255,255,255,.025);border:1px solid rgba(255,255,255,.05);border-radius:12px;padding:18px;transition:all .3s;backdrop-filter:blur(8px)}
.nc:hover{transform:translateY(-4px);border-color:rgba(240,200,0,.3);box-shadow:var(--glow)}
.nc-ic{font-size:26px;margin-bottom:10px}
.nc-ti{font-size:13px;font-weight:700;margin-bottom:4px}
.nc-su{font-size:10px;color:var(--y);font-weight:600;margin-bottom:6px}
.nc-tx{font-size:11px;color:#383838;line-height:1.55}

/* ═══ CHECKLIST ════════════════════════════════════ */
.cg{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:16px}
.cc{background:rgba(255,255,255,.02);border:1px solid rgba(255,255,255,.05);border-radius:12px;overflow:hidden;backdrop-filter:blur(8px)}
.cch{background:rgba(240,200,0,.07);border-bottom:1px solid rgba(240,200,0,.14);padding:14px 18px;display:flex;justify-content:space-between;align-items:center}
.ccht{font-size:9px;color:var(--y);font-weight:800;letter-spacing:.18em;text-transform:uppercase}
.cchp{font-size:9px;color:#2a2a2a}
.cci{padding:14px 18px}
.item{display:flex;align-items:flex-start;gap:11px;padding:9px 0;border-bottom:1px solid rgba(255,255,255,.03);cursor:pointer;border-radius:6px;transition:background .15s;user-select:none;position:relative;overflow:hidden}
.item:last-child{border-bottom:none}
.item:hover{background:rgba(255,255,255,.02)}
.ibox{width:18px;height:18px;border:1.5px solid #1e1e1e;border-radius:4px;flex-shrink:0;margin-top:2px;display:flex;align-items:center;justify-content:center;transition:all .25s cubic-bezier(.4,0,.2,1)}
.item.ok .ibox{background:var(--y);border-color:var(--y);box-shadow:0 0 10px rgba(240,200,0,.4)}
.itick{font-size:11px;color:#000;font-weight:900;transform:scale(0);transition:transform .22s cubic-bezier(.4,0,.2,1)}
.item.ok .itick{transform:scale(1)}
.itxt{font-size:12px;color:#3e3e3e;line-height:1.45;flex:1;transition:color .2s}
.item.ok .itxt{color:#222;text-decoration:line-through;text-decoration-color:#1a1a1a}
.rip{position:absolute;border-radius:50%;background:rgba(240,200,0,.18);pointer-events:none;animation:rippleOut .5s ease forwards;width:40px;height:40px;transform-origin:center}

/* ═══ MOTIVATION ═══════════════════════════════════ */
.mot{max-width:1200px;margin:0 auto;padding:0 22px 64px}
.motb{position:relative;border:2px solid rgba(240,200,0,.22);border-radius:20px;padding:50px 42px;text-align:center;background:radial-gradient(ellipse 80% 60% at 50% 50%,rgba(240,200,0,.035),rgba(0,0,0,0));overflow:hidden}
.motb::before{content:'';position:absolute;inset:0;background:linear-gradient(45deg,transparent,rgba(240,200,0,.025),transparent);animation:shimmer 5s ease infinite;background-size:200%;pointer-events:none}
.mq{font-size:clamp(18px,2.5vw,26px);font-weight:700;font-style:italic;line-height:1.6;position:relative;min-height:100px}
.mq em{color:var(--y);font-style:normal;text-shadow:0 0 18px rgba(240,200,0,.35)}
.cur{display:inline-block;width:2px;height:.9em;background:var(--y);animation:cursorBlink 1s step-end infinite;vertical-align:text-bottom;margin-left:2px}
.ctrs{display:flex;flex-wrap:wrap;gap:14px;justify-content:center;margin-top:38px}
.ctb{background:rgba(240,200,0,.04);border:1px solid rgba(240,200,0,.14);border-radius:12px;padding:22px 30px;text-align:center;min-width:120px;transition:all .3s}
.ctb:hover{border-color:rgba(240,200,0,.4);box-shadow:var(--glow);transform:translateY(-3px)}
.ctn{font-size:40px;font-weight:900;color:var(--y);font-variant-numeric:tabular-nums;text-shadow:0 0 14px rgba(240,200,0,.28)}
.ctl{font-size:8px;color:#2a2a2a;text-transform:uppercase;letter-spacing:.2em;font-weight:700;margin-top:5px}

/* ═══ FOOTER ═══════════════════════════════════════ */
.footer{border-top:1px solid rgba(255,255,255,.04);padding:34px 22px;text-align:center;background:rgba(0,0,0,.85)}
.fbr{font-size:18px;font-weight:900;margin-bottom:6px}
.fbr span:first-child{color:var(--y)}
.fsu{font-size:11px;color:#1a1a1a;line-height:1.7}

/* ═══ REVEAL ═══════════════════════════════════════ */
.rv{opacity:0;transform:translateY(20px);transition:opacity .6s ease,transform .6s ease}
.rv.vis{opacity:1;transform:none}
.rv.d1{transition-delay:.06s}.rv.d2{transition-delay:.12s}.rv.d3{transition-delay:.18s}
.rv.d4{transition-delay:.24s}.rv.d5{transition-delay:.30s}.rv.d6{transition-delay:.36s}
</style>
</head>
<body>
<div id="sbar"></div>
<canvas id="cvPitch"></canvas>
<canvas id="cvPart"></canvas>
<div class="scan"></div>
<div class="wrap">

<!-- HERO -->
<section class="hero">
  <div class="hero-inner">
    <div>
      <div class="logo-row">
        <div class="logo-svg">
          <svg width="62" height="62" viewBox="0 0 100 100">
            <circle cx="50" cy="50" r="46" fill="none" stroke="#F0C800" stroke-width="4.5"/>
            <path d="M50 4A46 46 0 0 1 96 50L50 50Z" fill="#F0C800"/>
            <path d="M4 50A46 46 0 0 1 50 4L50 50Z" fill="#F0C800" opacity=".3"/>
            <path d="M50 50L96 50A46 46 0 0 1 50 96Z" fill="#fff"/>
            <path d="M50 96A46 46 0 0 1 4 50L50 50Z" fill="#fff" opacity=".4"/>
            <text x="50" y="58" text-anchor="middle" font-family="Arial" font-weight="900" font-size="20" fill="#000" letter-spacing="1">AES</text>
          </svg>
        </div>
        <div class="logo-txt">
          <div class="ln"><span>Afro</span><span>Euro Services</span></div>
          <span class="lt">Premier Sports Management</span>
        </div>
      </div>
      <div class="h-ey">One-on-One Winger Trial Preparation Programme · 2026</div>
      <div class="h-nm">Jordan Gimsay</div>
      <h1 class="h-ttl">Winger<br>Trial <em>Prep</em></h1>
      <p class="h-sub">23 June – 18 July 2026 &nbsp;·&nbsp; Tue / Wed / Thu / Fri Pitch &nbsp;·&nbsp; Saturday GYM</p>
      <div class="pills">
        <div class="pill"><span class="pl">Position</span><span class="pv">Winger</span></div>
        <div class="pill"><span class="pl">Age</span><span class="pv">18 Years</span></div>
        <div class="pill"><span class="pl">Sessions</span><span class="pv">20 Total</span></div>
        <div class="pill"><span class="pl">Duration</span><span class="pv">4 Weeks</span></div>
        <div class="pill"><span class="pl">GYM Day</span><span class="pv">Saturday</span></div>
      </div>
      <div class="cd-wrap">
        <div class="cd-title">⏱ TRIAL COUNTDOWN — 18 JULY 2026</div>
        <div class="cd">
          <div class="cu"><div class="cn" id="cD">30</div><div class="cl">Days</div></div>
          <div class="cs">:</div>
          <div class="cu"><div class="cn" id="cH">00</div><div class="cl">Hours</div></div>
          <div class="cs">:</div>
          <div class="cu"><div class="cn" id="cM">00</div><div class="cl">Mins</div></div>
          <div class="cs">:</div>
          <div class="cu"><div class="cn" id="cS">00</div><div class="cl">Secs</div></div>
        </div>
      </div>
    </div>
    <div class="hero-rings" id="hRings"></div>
  </div>
</section>

<!-- TIMELINE -->
<section class="tl-sec rv">
  <div class="sec-hd"><span class="sec-ey">Programme Structure</span><h2 class="sec-ti">4-Week Journey</h2></div>
  <div class="tl" id="tlEl"></div>
</section>

<!-- WEEK NAV -->
<nav class="wn"><div class="wni" id="wTabs"></div></nav>

<!-- PANELS -->
<div class="main" id="wPanels"></div>

<!-- NUTRITION -->
<section class="sec2 rv">
  <div class="sec-hd2"><span class="sec-ey">Player Guide</span><h2 class="sec-ti">Nutrition &amp; Recovery</h2></div>
  <div class="ng" id="nutGrid"></div>
</section>

<!-- CHECKLIST -->
<section class="sec2 rv">
  <div class="sec-hd2"><span class="sec-ey">Jordan Gimsay</span><h2 class="sec-ti">⭐ Trial Day Checklist</h2></div>
  <div class="cg" id="chkGrid"></div>
</section>

<!-- MOTIVATION -->
<section class="mot rv">
  <div class="motb">
    <p class="mq" id="mq"><span class="cur"></span></p>
    <div class="ctrs">
      <div class="ctb rv d1"><div class="ctn" data-t="20">0</div><div class="ctl">Sessions Total</div></div>
      <div class="ctb rv d2"><div class="ctn" data-t="16">0</div><div class="ctl">Pitch Sessions</div></div>
      <div class="ctb rv d3"><div class="ctn" data-t="4">0</div><div class="ctl">GYM Saturdays</div></div>
      <div class="ctb rv d4"><div class="ctn" data-t="26">0</div><div class="ctl">Training Days</div></div>
    </div>
  </div>
</section>

<footer class="footer">
  <div class="fbr"><span>Afro</span><span>Euro Services</span></div>
  <div class="fsu">Premier Sports Management &nbsp;·&nbsp; Jordan Gimsay &nbsp;·&nbsp; Winger Trial Preparation Plan 2026<br>Prepared exclusively for Jordan Gimsay. All sessions subject to coach review and adaptation.</div>
</footer>
</div>

<script>
// ═══ DATA ═══════════════════════════════════════════════════
const IMG={pitch:"https://images.unsplash.com/photo-1579952363873-27f3bade9f55?w=800&q=70",sprint:"https://images.unsplash.com/photo-1461896836934-ffe607ba8211?w=800&q=70",gym:"https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=800&q=70",tac:"https://images.unsplash.com/photo-1574629810360-7efbbe195018?w=800&q=70",match:"https://images.unsplash.com/photo-1518604666860-9ed391f76460?w=800&q=70",agil:"https://images.unsplash.com/photo-1552674605-db6ffd4facb5?w=800&q=70"};

const WKS=[
 {id:0,lbl:"WEEK 1",rng:"Jun 23–27",theme:"FOUNDATIONS",sub:"Technical Base · Movement Patterns · Strength Foundation",img:IMG.pitch,pct:25,taper:false,
  days:[{d:"MON",t:"rs"},{d:"TUE",t:"pi"},{d:"WED",t:"pi"},{d:"THU",t:"pi"},{d:"FRI",t:"pi"},{d:"SAT",t:"gy"},{d:"SUN",t:"rs"}],
  sess:[
   {day:"TUE",dt:"23 June",type:"PITCH",dur:"90 min",foc:"Technical",img:IMG.pitch,tit:"Technical Mastery I",sub:"First Touch, Ball Control & 1v1 Introduction",
    blk:[{n:"WARM-UP",t:"15 min",d:[{n:"Dynamic Mobility",r:"5 min",dd:"Hip circles, leg swings, ankle rotations, torso twists"},{n:"Progressive Runs",r:"5 min",dd:"Jog → stride → 80% → full sprint over 40m progressions"},{n:"Ball Activation",r:"5 min",dd:"Juggling, toe touches, drag backs, sharp turns on the ball"}]},
     {n:"BLOCK 1 — First Touch Excellence",t:"25 min",d:[{n:"Instep Control",r:"2×20 reps",dd:"Partner pass, receive clean on instep, lay off with purpose"},{n:"Outside Foot Receiving",r:"2×20 reps",dd:"Receive across body on outside foot, open up and drive forward"},{n:"Chest Control to Pass",r:"2×15 reps",dd:"High ball on chest, controlled lay-off into next action"},{n:"Thigh Control to Turn",r:"2×15 reps",dd:"Receive on thigh, quarter-turn away from pressure, drive into space"}]},
     {n:"BLOCK 2 — Ball Mastery Circuits",t:"25 min",d:[{n:"5-Cone Dribbling Circuit",r:"6 laps",dd:"Inside cut, outside cut, heel turn between cones 2m apart"},{n:"Maradona Turn",r:"5 slow + 10 full speed",dd:"Walk-through ×5 to build movement, then game-speed ×10 each side"},{n:"Step-Over to Burst",r:"3×10 each side",dd:"Dummy right, accelerate left — and vice versa. Explosive takeoff"},{n:"Cruyff Turn",r:"3×10 reps",dd:"Fake forward, pull behind standing leg, drive away quickly"}]},
     {n:"BLOCK 3 — 1v1 Introduction",t:"20 min",d:[{n:"1v1 vs Passive Defender",r:"10 reps each side",dd:"Ball played in, winger attacks, defender not fully pressing"},{n:"1v1 vs Semi-Active",r:"8 reps each side",dd:"Defender engages but does not fully commit to the tackle"},{n:"Full 1v1 Live",r:"6 reps each side",dd:"Fully active defender. Must beat before reaching crossing zone"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Light Jog + Stretch",r:"5 min",dd:"Quads, hamstrings, hip flexors, calves — 30s each muscle group"}]}],
    tip:"First touch sets the tempo. Three touches maximum before the next decisive action."},
   {day:"WED",dt:"24 June",type:"PITCH",dur:"90 min",foc:"Physical",img:IMG.sprint,tit:"Speed & Movement Foundations",sub:"Sprint Mechanics, Agility & Winger-Specific Runs",
    blk:[{n:"WARM-UP",t:"15 min",d:[{n:"Marching Series",r:"2×20m each",dd:"A-march, A-skip, B-skip, high-knee fast leg — progressively faster"},{n:"Stride Progressions",r:"4×40m",dd:"60%→75%→90%→100% effort. Controlled acceleration throughout"},{n:"Dynamic Mobility",r:"5 min",dd:"Hip flexor lunge, groin, hamstring — all dynamic holds"}]},
     {n:"BLOCK 1 — Sprint Mechanics",t:"25 min",d:[{n:"Drive Phase (0-10m)",r:"8 reps",dd:"Low angle start, powerful drive, high knee, aggressive arm pump. Rest 90s"},{n:"Max Velocity (10-30m)",r:"6 reps",dd:"Tall posture, cycling action behind, relaxed face and hands. Rest 2 min"},{n:"Decel to Change Direction",r:"6 reps",dd:"Sprint 20m, decelerate controlled, sharp change and re-accelerate"},{n:"Reaction Starts",r:"8 reps",dd:"Visual cue from coach: sprint 15m. Vary start position each rep"}]},
     {n:"BLOCK 2 — Agility",t:"25 min",d:[{n:"Agility Ladder Complex",r:"3 sets each",dd:"2 feet in, icky shuffle, lateral run, crossover step — fresh pattern each set"},{n:"T-Drill",r:"6 reps (60s rest)",dd:"4-cone T-shape: sprint forward, shuffle left/right, back-pedal. Full effort"},{n:"Diamond Agility",r:"4×1 min",dd:"4 cones in diamond, continuous directional changes. Rest 90s"},{n:"Ball-Reactive Agility",r:"10 reps",dd:"Coach throws ball randomly: react, sprint, control, return"}]},
     {n:"BLOCK 3 — Winger Movement Patterns",t:"20 min",d:[{n:"Wide Run to Receive",r:"10 reps each side",dd:"Ball into feet, first touch opens up, burst wide into channel"},{n:"Cut Inside from Wide",r:"10 reps each side",dd:"Receive wide, diagonal cut inside onto strong foot, shoot or pass"},{n:"Overlap & Underlap Timing",r:"8 reps each",dd:"Overlap: sprint behind; underlap: sprint through tight space inside"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Walk + Full Body Stretch",r:"5 min",dd:"All major muscles: legs, hips, back — hold each 25-30 seconds"}]}],
    tip:"Speed is built on mechanics first. Perfect technique at lower speed before maximum effort."},
   {day:"THU",dt:"25 June",type:"PITCH",dur:"90 min",foc:"Attacking",img:IMG.match,tit:"Crossing & Finishing",sub:"Wide Delivery, Movement to Cross, Finishing from Wide",
    blk:[{n:"WARM-UP",t:"15 min",d:[{n:"Dynamic Warm-Up",r:"8 min",dd:"Full body mobility circuit — leg swings, hip circles, lunges with twist"},{n:"Ball Warm-Up",r:"7 min",dd:"Juggling, dribble at pace, toe touches, sharp stops and turns"}]},
     {n:"BLOCK 1 — Crossing Mastery",t:"25 min",d:[{n:"Driven Cross (Near Post)",r:"15 reps each side",dd:"45° approach, plant foot beside ball, drive across low and fast"},{n:"Whipped Cross (Far Post)",r:"15 reps each side",dd:"Inside foot contact, wrap around ball, curl to far post area"},{n:"Cut-Back Delivery",r:"12 reps each side",dd:"Run to byline, cut back firm and low — penalty spot target zone"},{n:"Lofted Cross",r:"12 reps",dd:"Get under ball at delivery, high follow-through, hang time for striker"}]},
     {n:"BLOCK 2 — Finishing from Wide",t:"25 min",d:[{n:"Near Post Finish",r:"10 reps",dd:"Time the run, first-time finish at low cross — no touch prior"},{n:"Far Post Arrival",r:"10 reps",dd:"Arrive late to far post, header or volley from lofted delivery"},{n:"Cut Inside and Shoot",r:"15 reps",dd:"Receive wide, cut diagonally onto strong foot, driven finish low corner"},{n:"1v1 vs Keeper",r:"8 reps",dd:"Beat last defender, take on goalkeeper — finish confidently"}]},
     {n:"BLOCK 3 — Full Attacking Sequence",t:"20 min",d:[{n:"Full Sequence",r:"12 reps each side",dd:"Receive from MF, 1 touch, beat mannequin, deliver quality cross"},{n:"Counter-Attack Wide Run",r:"10 reps",dd:"Receive at halfway, run with ball 40m, cross before reaching corner"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Light Jog + Stretch",r:"5 min",dd:"2 min jog, static stretch focusing on hip flexors and quads"}]}],
    tip:"10 perfect crosses beat 30 rushed ones. Pick your target zone before you look up to deliver."},
   {day:"FRI",dt:"26 June",type:"PITCH",dur:"90 min",foc:"Combination",img:IMG.tac,tit:"Combination Play & Set Pieces",sub:"Rondo Patterns, Team Combinations, Corner & Free Kick Delivery",
    blk:[{n:"WARM-UP",t:"15 min",d:[{n:"4v1 Rondo",r:"2×5 min",dd:"Two-touch max, quick release, movement to new space after every pass"},{n:"Dynamic Mobility",r:"5 min",dd:"Hip circles, lateral lunges, calf raises, ankle circles — keep moving"}]},
     {n:"BLOCK 1 — Combination Play",t:"30 min",d:[{n:"Wall Pass Combination",r:"3×12 reps",dd:"Play 1-2 with mannequin/coach, receive return, burst into wide space"},{n:"Third-Man Running",r:"3×10 reps",dd:"A→B, B→C, A makes third-man run into space behind the play"},{n:"Give-and-Go at Pace",r:"3×10 reps",dd:"Pass and immediately sprint into space — receive back at pace"},{n:"Overlap Combination",r:"2×8 reps each",dd:"Receive, lay off, overlap run behind, receive into crossing position"}]},
     {n:"BLOCK 2 — Set Piece Delivery",t:"25 min",d:[{n:"Inswinging Corner",r:"15 reps",dd:"3 target zones: near post flick-on, 6-yard box, far post — vary"},{n:"Outswinging Corner",r:"15 reps",dd:"Goalkeeper weak areas targeted. Height and pace variation is key"},{n:"Short Corner Routines",r:"5 reps each play",dd:"3 set plays: near-post run, far-post overlap, cut-back option"},{n:"Direct Free Kicks",r:"12 reps",dd:"Around wall shots from various angles — low driven vs dipping"}]},
     {n:"BLOCK 3 — Pressing & Transition",t:"15 min",d:[{n:"Press Trigger Counter",r:"8 reps",dd:"Initiate press, win ball, immediate outlet to wide player, attack"},{n:"Wide Breakaway Decision",r:"10 reps",dd:"Receive in channel with space: cross, cut inside, or hold up"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Full Body Stretch",r:"5 min",dd:"Easy movement then complete static stretch sequence to close session"}]}],
    tip:"Your movement after passing creates the combination. Stand still and the play dies — keep moving."},
   {day:"SAT",dt:"27 June",type:"GYM",dur:"75 min",foc:"Strength",img:IMG.gym,tit:"Foundation Strength",sub:"Lower Body Base, Core Stability, Explosive Introduction",
    blk:[{n:"WARM-UP",t:"10 min",d:[{n:"Cardio Activation",r:"5 min",dd:"Rowing machine or bike at easy effort (60-65% max HR)"},{n:"Mobility Circuit",r:"5 min",dd:"Glute bridge, band clam, calf raise, hip circle, thoracic rotation — 10 each"}]},
     {n:"BLOCK 1 — Lower Body Strength",t:"28 min",d:[{n:"Goblet Squat",r:"4×12 reps",dd:"Bodyweight or light KB. Full depth, tall chest, knees tracking over toes"},{n:"Romanian Deadlift",r:"3×10 reps",dd:"Moderate weight. Feel hamstring tension. Neutral spine throughout"},{n:"Walking Lunges",r:"3×12 each leg",dd:"Upright torso, knee not past toe, control the full descent"},{n:"Hip Thrust",r:"3×12 reps",dd:"Full hip extension at top, 1-second pause and squeeze at top"}]},
     {n:"BLOCK 2 — Upper Body & Core",t:"22 min",d:[{n:"DB Bench Press",r:"3×12 reps",dd:"Full range, control the descent. Builds shielding and aerial strength"},{n:"Lat Pulldown",r:"3×12 reps",dd:"Wide grip, pull to upper chest, squeeze lats at bottom of movement"},{n:"Plank Hold",r:"4×45 seconds",dd:"Neutral spine, engaged glutes. Do not let hips sag or rise"},{n:"Dead Bug",r:"3×10 each side",dd:"Lower back pressed to floor. Slow and controlled, breathe normally"}]},
     {n:"POWER FINISHER",t:"8 min",d:[{n:"Box Jump",r:"3×6 reps",dd:"Soft landing, absorb force, reset fully before next jump"},{n:"Broad Jump",r:"3×5 reps",dd:"Maximum horizontal distance, stick the landing, hold 2 seconds"}]},
     {n:"COOL-DOWN",t:"7 min",d:[{n:"Foam Roll + Static Stretch",r:"7 min",dd:"Quads, hamstrings, glutes, calves — 45s each. Hip flexor, hamstring"}]}],
    tip:"Technique is everything in Week 1. Leave the ego at the door — perfect form builds the foundation."}
  ]},
 {id:1,lbl:"WEEK 2",rng:"Jun 30–Jul 4",theme:"DEVELOPMENT",sub:"Explosive Capacity · Tactical Expansion · Power Development",img:IMG.sprint,pct:50,taper:false,
  days:[{d:"MON",t:"rs"},{d:"TUE",t:"pi"},{d:"WED",t:"pi"},{d:"THU",t:"pi"},{d:"FRI",t:"pi"},{d:"SAT",t:"gy"},{d:"SUN",t:"rs"}],
  sess:[
   {day:"TUE",dt:"30 June",type:"PITCH",dur:"90 min",foc:"Explosive",img:IMG.sprint,tit:"Explosive Acceleration",sub:"Starting Positions, Max Velocity, Winger Bursts",
    blk:[{n:"WARM-UP",t:"15 min",d:[{n:"Wicket Runs",r:"3×20m",dd:"Low hurdles, fast feet, minimal ground contact, explosive throughput"},{n:"Sprint Drills",r:"Full series",dd:"A-skip×2, B-skip×2 increasing to 90% intensity. Prime the system"},{n:"Stride Outs",r:"4×40m",dd:"Build 70%→100% effort progressively during each rep"}]},
     {n:"BLOCK 1 — Explosive Starts",t:"25 min",d:[{n:"Standing Sprint 10m/20m",r:"6 reps each",dd:"Pure acceleration from still. Drive phase emphasis. Full recovery"},{n:"Rolling Start Sprint 20m",r:"8 reps",dd:"Moving at jog pace, hit full acceleration on signal. Explosive transition"},{n:"Cross-Step to Sprint",r:"8 reps each",dd:"Side-shuffle, plant foot, explosive sprint forward — wide winger break"},{n:"Back-Pedal to Sprint",r:"6 reps",dd:"Back-pedal 5m, react to signal, turn and sprint 15m. Winger transition"}]},
     {n:"BLOCK 2 — Dribble at Pace",t:"25 min",d:[{n:"Run with Ball at Speed",r:"10×40m",dd:"3 touches max over 40m at 90% pace. Smooth ball-to-run transition"},{n:"Beat Mannequin at Full Pace",r:"10 reps each",dd:"Approach at full speed, beat with one decisive movement. No slowing"},{n:"Touch-and-Go",r:"12 reps",dd:"Receive, 1 touch in direction of run, immediately burst at full pace"}]},
     {n:"BLOCK 3 — Repeated Sprints",t:"20 min",d:[{n:"Sprint Circuit 30m",r:"8 reps, 45s rest",dd:"Full effort every single rep. Times recorded. Max effort from rep 1"},{n:"35m Curve Run",r:"6 reps each side",dd:"Curved sprint path mimicking overlapping run. Full pace curved approach"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Walk + Lower Body Stretch",r:"5 min",dd:"Hip flexors and quads after heavy sprint work — 30s per stretch"}]}],
    tip:"Maximum effort every sprint rep. Your trial opposition will be faster than training. Train ahead of that standard."},
   {day:"WED",dt:"1 July",type:"PITCH",dur:"90 min",foc:"Technical",img:IMG.pitch,tit:"Technical Mastery II",sub:"Advanced Skills, Weak Foot Development, 1v1 Escalation",
    blk:[{n:"WARM-UP",t:"15 min",d:[{n:"5v2 Rondo",r:"2×5 min",dd:"One-touch only. Penalty for losers: 5 press-ups. Intensity elevated from Week 1"},{n:"Individual Ball Work",r:"5 min",dd:"Personal mastery: 3 min on the skill move you find hardest right now"}]},
     {n:"BLOCK 1 — Weak Foot Programme",t:"25 min",d:[{n:"Weak Foot Only Passing",r:"3×5 min",dd:"All passes and controls with non-dominant foot only. Zero exceptions"},{n:"Weak Foot Finishing",r:"2×12 reps",dd:"Shots from 10-15 yards — driven, not placed. Build the power methodically"},{n:"Weak Foot Crossing",r:"10 reps each",dd:"Full crossing technique on weak side: low driven, lofted and cut-back"}]},
     {n:"BLOCK 2 — Advanced Ball Mastery",t:"25 min",d:[{n:"Roulette (360 Turn)",r:"3×10 reps",dd:"Sole and instep rotation 360 degrees, exit at pace. Execute on signal"},{n:"Fake Shot Feint",r:"3×10 each side",dd:"Shape to shoot, pull back, drive new direction. Fully commit the fake"},{n:"Full Body Fake",r:"3×8 each side",dd:"Drop shoulder one way, explode opposite. Head must sell the deception"},{n:"Elastico",r:"3×8 each side",dd:"Outside push, quick instep snap. Master the precise timing and snap"}]},
     {n:"BLOCK 3 — 1v1 Escalation",t:"20 min",d:[{n:"1v1 in Tight Channel",r:"8 reps each",dd:"Narrow 3m channel. Must use skill to create space before accelerating"},{n:"1v1 with Recovery Run",r:"8 reps each",dd:"Beat defender, sprint to crossing zone, deliver cross immediately"},{n:"1v1 Shoot After Beat",r:"8 reps",dd:"Beat defender in final third, shoot first-time immediately after"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Jog + Full Body Stretch",r:"5 min",dd:"Reduce intensity gradually then complete full body static stretch sequence"}]}],
    tip:"The weak foot session is not optional. Scouts will test both feet. Surprise them on the left."},
   {day:"THU",dt:"2 July",type:"PITCH",dur:"90 min",foc:"Tactical",img:IMG.tac,tit:"Tactical Intelligence",sub:"Wide Positioning, Off-Ball Movement, Pressing from Wide",
    blk:[{n:"WARM-UP",t:"15 min",d:[{n:"Possession Rondo 6v2",r:"2×6 min",dd:"Two-touch max. The winger must make runs even when not receiving the ball"},{n:"Positional Walk-Through",r:"3 min",dd:"Walk the positions at half pace: wide start, inside cut, overlap path"}]},
     {n:"BLOCK 1 — Positional Principles",t:"25 min",d:[{n:"Wide Position vs Compact Defense",r:"8 sequences",dd:"Start wide, read the block, decide: hold width or cut inside. React"},{n:"High Winger Pinning",r:"8 sequences",dd:"Stay high and wide when team has ball deep. Pin the fullback down"},{n:"Inside Cut Timing",r:"10 reps",dd:"Wait for fullback to step out, burst inside diagonally. Timing is everything"},{n:"False 9 Movement",r:"8 sequences",dd:"Drift centrally, draw centre-back, free space for overlapping fullback"}]},
     {n:"BLOCK 2 — Off-Ball Runs",t:"25 min",d:[{n:"Diagonal Run to Feet",r:"10 reps each",dd:"Start centrally, angle run to receive in wide area, body open to play forward"},{n:"Underlap Run Timing",r:"8 reps each",dd:"Tight run between defender and touchline as fullback overlaps outside"},{n:"Third-Man Late Run",r:"8 reps",dd:"Arrive late into penalty area from wide position — unseen by defence"},{n:"Decoy Run",r:"8 reps",dd:"Run specifically to create space for teammate. No expectation of receiving ball"}]},
     {n:"BLOCK 3 — Pressing from Wide",t:"20 min",d:[{n:"Pressing Angle & Trigger",r:"10 reps",dd:"Approach to cut off backward pass option. Trigger: back foot or hesitation"},{n:"Recovery Positioning",r:"8 reps",dd:"After press attempt, recover quickly to maintain defensive team shape"},{n:"Counter-Press on Turnover",r:"8 reps",dd:"Immediately press after losing ball. Window: 3-5 seconds only to act"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Full Body Stretch",r:"5 min",dd:"Complete mobility and static stretch sequence to close session properly"}]}],
    tip:"The best winger is invisible until the ball arrives. Your movement without the ball is your greatest weapon."},
   {day:"FRI",dt:"3 July",type:"PITCH",dur:"90 min",foc:"Game Scenarios",img:IMG.match,tit:"Game Situations & Transitions",sub:"Counter-Attack, Defensive Transitions, Scenario-Based Play",
    blk:[{n:"WARM-UP",t:"15 min",d:[{n:"High Tempo Possession",r:"2×5 min",dd:"5v2. One-touch with immediate movement. Stop moving and you get punished"},{n:"Activation Drills",r:"5 min",dd:"Dynamic stretch, short sprints, ball contacts to prepare for game intensity"}]},
     {n:"BLOCK 1 — Counter-Attack",t:"25 min",d:[{n:"Win-Ball Wide Outlet",r:"10 reps each",dd:"Ball won centrally, immediate pass to wide player, receive and run"},{n:"Deep Receive to Break",r:"10 reps",dd:"Receive ball dropped in behind midfield, turn quickly, carry and deliver"},{n:"2v1 Counter Attack",r:"8 reps each",dd:"Winger + striker vs 1 defender. Create and convert. Quick decisive action"},{n:"Long Ball Counter Wide",r:"8 reps",dd:"Win the long ball race, first touch controlled, quality immediate delivery"}]},
     {n:"BLOCK 2 — Defensive Transition",t:"25 min",d:[{n:"Immediate Press After Loss",r:"10 reps",dd:"Sprint toward ball as soon as possession is lost. Time window: 3 seconds"},{n:"Tracking Back Run",r:"8 reps",dd:"Sprint from wide attack position to defensive channel position at race pace"},{n:"1v2 Defensive Hold",r:"8 reps",dd:"Hold and delay against 2 attackers. Force inside until help arrives"}]},
     {n:"BLOCK 3 — Scenario Game",t:"20 min",d:[{n:"Attack vs Defense Scenario",r:"6 rounds 3 min",dd:"Winger + 2 players vs 3 defenders. Realistic game-speed decision making"},{n:"End Zone Dribbling Game",r:"Rest 60s",dd:"Score by dribbling into end zone. Forces direct 1v1 play throughout game"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Jog + Stretch",r:"5 min",dd:"Very light movement then full static stretch sequence. Note tight areas"}]}],
    tip:"Scenarios should feel uncomfortable. Discomfort in training creates comfort on trial day. Embrace the pressure."},
   {day:"SAT",dt:"4 July",type:"GYM",dur:"75 min",foc:"Power",img:IMG.gym,tit:"Power Development",sub:"Sprint-Specific Strength, Explosive Plyometrics, Conditioning",
    blk:[{n:"WARM-UP",t:"10 min",d:[{n:"Bike Warm-Up",r:"5 min moderate",dd:"Steady pace to raise core temperature and increase blood flow"},{n:"Dynamic Mobility",r:"5 min",dd:"Hip 90-90, leg swing, ankle mobility, thoracic rotation — full sequence"}]},
     {n:"BLOCK 1 — Sprint-Specific Strength",t:"28 min",d:[{n:"Hip Thrust (Progressive Load)",r:"4×10 reps",dd:"Add weight from Week 1. Full hip extension, 1-second squeeze at top"},{n:"Trap Bar Deadlift",r:"4×6 reps",dd:"Explosive concentric, controlled eccentric. Weight allows full speed"},{n:"Single Leg Press",r:"3×12 each",dd:"One leg at a time. Develops lateral force production for winger movement"},{n:"Nordic Hamstring Curl",r:"3×6 reps",dd:"Eccentric only: slow descent 4-5 sec, catch at bottom. Injury prevention"}]},
     {n:"BLOCK 2 — Plyometric Power",t:"22 min",d:[{n:"Depth Jump to Sprint",r:"4×6 reps",dd:"Step off box, land, immediately sprint 10m. Minimise ground contact time"},{n:"Lateral Bound",r:"3×8 each side",dd:"Explosive single-leg jump laterally, land on opposite leg, stick 2s"},{n:"Resisted Sprint",r:"4×20m",dd:"Use resistance band or sled at 70% effort. Develops drive phase strength"}]},
     {n:"CORE COMPLEX",t:"8 min",d:[{n:"Copenhagen Plank",r:"3×30s each side",dd:"Side plank with top leg on bench. Adductor and core activation"},{n:"Anti-Rotation Press",r:"3×12 each side",dd:"Pallof press with cable or band. Resists rotation. Core for sprinting"}]},
     {n:"COOL-DOWN",t:"7 min",d:[{n:"Full Foam Roll + Stretch",r:"7 min",dd:"Quads, hamstrings, IT band, glutes, calves. 45-60 seconds each area"}]}],
    tip:"Nordic curls are non-negotiable — they prevent hamstring injuries that end trials. Execute every rep perfectly."}
  ]},
 {id:2,lbl:"WEEK 3",rng:"Jul 7–11",theme:"INTENSITY",sub:"Maximum Output · Match Sharpness · Physical Peak",img:IMG.agil,pct:75,taper:false,
  days:[{d:"MON",t:"rs"},{d:"TUE",t:"pi"},{d:"WED",t:"pi"},{d:"THU",t:"pi"},{d:"FRI",t:"pi"},{d:"SAT",t:"gy"},{d:"SUN",t:"rs"}],
  sess:[
   {day:"TUE",dt:"7 July",type:"PITCH",dur:"90 min",foc:"High Intensity",img:IMG.sprint,tit:"Pressing, Duels & High Intensity",sub:"Maximum Pressing, Winning Ball, Repeated High Efforts",
    blk:[{n:"WARM-UP",t:"15 min",d:[{n:"High-Press Rondo",r:"2×6 min",dd:"6v3: the 3 press aggressively. Losers sprint touchline and back immediately"},{n:"Sprint Activation",r:"3 min",dd:"4×40m at 95% to fully prime the nervous system for maximum intensity"}]},
     {n:"BLOCK 1 — Pressing Mechanics",t:"25 min",d:[{n:"Trigger Identification",r:"10 reps",dd:"Watch for: back foot, head down, slow control. Sprint on the moment you see it"},{n:"Pressing Angles",r:"10 reps",dd:"Approach from correct angle to cut off backward pass. Show one option only"},{n:"Counterpressing Window",r:"8 reps",dd:"5-second window to win ball back after losing possession. Execute immediately"},{n:"High Block Scenario",r:"8 reps",dd:"Full team press from wide. Coordinate with striker and other winger role"}]},
     {n:"BLOCK 2 — 1v1 Maximum Intensity",t:"25 min",d:[{n:"Full Pace 1v1 Duels",r:"8 reps each side",dd:"Both players at 100% effort. No passive defending allowed from this week"},{n:"1v1 in Tight Space",r:"8 reps each side",dd:"2m wide channel. Must use skill in confined space — no room to go around"},{n:"1v1 After Sprint",r:"8 reps",dd:"Sprint 25m before receiving ball, then immediately beat defender. Full fatigue"}]},
     {n:"BLOCK 3 — Repeated Sprint Test",t:"20 min",d:[{n:"Repeated Sprint Set",r:"10×30m, 30s rest",dd:"Record all times. Consistency of speed across all 10 reps is the measure"},{n:"High-Intensity Interval",r:"4×3 min work/90s rest",dd:"30s sprint, 30s active recovery within each 3-min block. Replicate match load"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Active Recovery + Stretch",r:"5 min",dd:"Easy jog, ice on any concern areas, full body stretch for recovery"}]}],
    tip:"The team that presses hardest in the first 15 minutes controls the game. Condition your body to start at maximum."},
   {day:"WED",dt:"8 July",type:"PITCH",dur:"90 min",foc:"Match Sharpness",img:IMG.match,tit:"Complex Match Scenarios",sub:"Full Tactical Situations, Advanced Combination Plays",
    blk:[{n:"WARM-UP",t:"15 min",d:[{n:"Possession with Transition",r:"10 min",dd:"5v5+1. On turnover, immediate counter. Game speed and decision making from start"},{n:"Individual Activation",r:"5 min",dd:"3 minutes personal weakness focus, then 2 min stride outs at full pace"}]},
     {n:"BLOCK 1 — Advanced Tactical Patterns",t:"25 min",d:[{n:"Overload Wide Scenario",r:"8 sequences",dd:"2v1 wide: winger + fullback vs single defender. When to keep vs go alone"},{n:"Switch of Play Attack",r:"8 sequences",dd:"Ball switched to winger in space. First touch, burst, cross in 4 touches max"},{n:"Half-Space Threat",r:"8 sequences",dd:"Receive in half-space between lines, turn quickly, drive at defence"},{n:"Link to Striker Sequence",r:"8 sequences",dd:"Lay off to striker, overlap, receive return, low cross for striker run"}]},
     {n:"BLOCK 2 — Set Play from Match Situations",t:"25 min",d:[{n:"Full Corner Routine Practice",r:"5 reps each option",dd:"3 options: inswing near post, outswing far post, short corner to shoot"},{n:"Free Kick Combination Plays",r:"4 reps each play",dd:"3 set plays from different positions: wide left, wide right, central"},{n:"Throw-In Combinations",r:"8 sequences",dd:"Long throw option, short combination, decoy movement. Winger as primary outlet"}]},
     {n:"BLOCK 3 — Full Game Scenario",t:"20 min",d:[{n:"Full Position Match Play",r:"20 min continuous",dd:"Game speed and rules. Coach pauses only to highlight winger decisions specifically"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Debrief Walk + Stretch",r:"5 min",dd:"Walk through coach feedback while static stretching. Mental and physical recovery"}]}],
    tip:"Every pause in match play is a teaching moment. Listen, absorb and apply it immediately in the very next sequence."},
   {day:"THU",dt:"9 July",type:"PITCH",dur:"90 min",foc:"Fitness Peak",img:IMG.agil,tit:"Physical Peak Session",sub:"Maximum Output Tests, Fitness Benchmarks, Game Endurance",
    blk:[{n:"WARM-UP",t:"15 min",d:[{n:"Full Sprint Primer",r:"Complete sequence",dd:"A-skips, B-skips, wicket runs, 4 stride outs at 100% — fully prime the system"},{n:"Dynamic Stretch",r:"5 min",dd:"Full body dynamic sequence. No static holds in warm-up — stay dynamic"}]},
     {n:"BLOCK 1 — Speed Benchmarks",t:"20 min",d:[{n:"10m Acceleration Test",r:"3 attempts, best recorded",dd:"Standing start, drive phase only. This is your trial start speed benchmark"},{n:"30m Sprint Test",r:"3 attempts, best recorded",dd:"Flying start from 10m. Max velocity zone. Compare to Week 1 baseline"},{n:"5-10-5 Agility Test",r:"3 attempts",dd:"Standard agility: 5m right, 10m left, 5m right. Change of direction speed"}]},
     {n:"BLOCK 2 — Game Conditioning",t:"30 min",d:[{n:"High Intensity Interval ×6",r:"6×4 min, 90s rest",dd:"Each 4 min: 30s all-out sprint, 30s active recovery. Replicate match load"},{n:"Winger-Specific Runs",r:"2×15 min",dd:"Wide run patterns at match pace: overlap, underlap, sprint, recover, repeat"}]},
     {n:"BLOCK 3 — Technical Under Fatigue",t:"20 min",d:[{n:"Crossing Under Fatigue",r:"15 reps each side",dd:"Sprint 30m before each crossing attempt. Tests delivery quality when tired"},{n:"1v1 Under Fatigue",r:"8 reps",dd:"Beat defender after 20m sprint. Tests composure and technique under physical stress"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Active Recovery",r:"5 min",dd:"Very light jog, ice if available. Priority: begin recovery for tomorrow session"}]}],
    tip:"Note your benchmark times. These are your targets for trial week — exceed them under trial-day adrenaline."},
   {day:"FRI",dt:"10 July",type:"PITCH",dur:"90 min",foc:"Attacking",img:IMG.match,tit:"Advanced Attacking Combinations",sub:"Intricate Link-Up, Advanced Set Plays, Full Attack Sequences",
    blk:[{n:"WARM-UP",t:"15 min",d:[{n:"Possession to Attack",r:"2×6 min",dd:"Possession to attack combo: 8v4, on winning ball immediate attack at goal"},{n:"Activation",r:"3 min",dd:"Short sharp sprint series to activate nervous system before attacking work"}]},
     {n:"BLOCK 1 — Combination Attack",t:"25 min",d:[{n:"Full Width Attack Sequence",r:"10 sequences",dd:"Ball builds through midfield to winger, combinations, cross, finish — full sequence"},{n:"Interchange with Striker",r:"8 sequences",dd:"Winger drops, striker runs wide, winger penetrates centrally. Fluid interchange"},{n:"Double Overlap",r:"8 sequences",dd:"Fullback overlaps, winger underlaps or cuts inside. Creates 3v2 on one flank"}]},
     {n:"BLOCK 2 — Advanced Crossing",t:"25 min",d:[{n:"Cutback to Late Runner",r:"10 reps each",dd:"Run beyond ball to byline, cut back to penalty spot for player arriving late"},{n:"Disguised Cross",r:"10 reps each",dd:"Shape to cut inside, disguise the cross, open up and deliver. Sell the fake"},{n:"First-Time Cross",r:"10 reps",dd:"Receive pass and cross first time — no control touch. Tests pure technique"}]},
     {n:"BLOCK 3 — Sustained Attack Game",t:"20 min",d:[{n:"Continuous Attack Game",r:"4×5 min",dd:"Attack keeps possession until score or turnover. Winger constantly involved"},{n:"Wide Overload Game",r:"2×5 min",dd:"Teams overloaded wide. Forces direct wide play and crossing decisions for all"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Cooldown + Review",r:"5 min",dd:"Light stretch while coach reviews 3 best moments from Jordan this session"}]}],
    tip:"Trust your combinations. The sequences you practice here become pure instinct under trial pressure."},
   {day:"SAT",dt:"11 July",type:"GYM",dur:"75 min",foc:"Peak Power",img:IMG.gym,tit:"Peak Power & Conditioning",sub:"Maximum Strength Output, Complex Training, Match Conditioning",
    blk:[{n:"WARM-UP",t:"10 min",d:[{n:"CNS Activation",r:"5 min",dd:"Bike then 5 jump squats + 5 clap push-ups — system is fully primed"},{n:"Full Mobility Flow",r:"5 min",dd:"Hip 90-90, couch stretch, ankle mobility, thoracic rotation — 60s each"}]},
     {n:"BLOCK 1 — Complex Training",t:"28 min",d:[{n:"Clean Pull",r:"4×5 reps",dd:"Explosive pull from floor to hip. Maximum intent on every single rep. Rest 2 min"},{n:"Depth Jump to Sprint (Complex)",r:"4×6 reps",dd:"After each set of clean pulls, immediately perform 6 depth jumps to sprint"},{n:"Bulgarian Split Squat",r:"4×8 each",dd:"Heaviest in programme. Single leg development for lateral force and balance"}]},
     {n:"BLOCK 2 — Power Finisher",t:"22 min",d:[{n:"Trap Bar Deadlift (Heavy)",r:"3×4 reps",dd:"Heaviest load in the entire programme. Explosive lift. Full recovery between"},{n:"Reactive Agility + Jump",r:"4×8 reps",dd:"Agility ladder into immediate broad jump. Reaction speed into power transfer"},{n:"Med Ball Rotational Throw",r:"3×8 each side",dd:"Rotational power for crossing and shooting. Maximum velocity every release"}]},
     {n:"CONDITIONING CIRCUIT",t:"8 min",d:[{n:"6×40m Conditioning Shuttle",r:"Full recovery each",dd:"Record all times. Final 2 should not drop below 80% of first rep pace"}]},
     {n:"COOL-DOWN",t:"7 min",d:[{n:"Complete Foam Roll + Ice",r:"7 min",dd:"Full lower body foam roll plus ice any joints as needed. Manage next week recovery"}]}],
    tip:"This is the last heavy gym day of the programme. Next week we preserve power — do not miss this session under any circumstances."}
  ]},
 {id:3,lbl:"WEEK 4",rng:"Jul 14–18",theme:"TRIAL PREPARATION",sub:"Polish · Sharpening · Mental Readiness · Trial-Day Peak",img:IMG.tac,pct:100,taper:true,
  days:[{d:"MON",t:"rs"},{d:"TUE",t:"pi"},{d:"WED",t:"pi"},{d:"THU",t:"pi"},{d:"FRI",t:"pi"},{d:"SAT",t:"gy"},{d:"SUN",t:"rs"}],
  sess:[
   {day:"TUE",dt:"14 July",type:"PITCH",dur:"90 min",foc:"Game Speed",img:IMG.match,tit:"Full Match Simulation",sub:"Trial-Intensity Game Play, Decision Under Pressure",
    blk:[{n:"WARM-UP",t:"15 min",d:[{n:"Full Dynamic Sequence",r:"8 min",dd:"Complete match warm-up protocol. Exactly what Jordan will do on trial day"},{n:"Game Activation",r:"7 min",dd:"5v2 rondo at maximum intensity to fully activate decision speed and sharpness"}]},
     {n:"BLOCK 1 — Full Match Simulation",t:"45 min",d:[{n:"Full 11v11 or Positional Game",r:"45 min",dd:"Full match speed. No coaching interruptions. Jordan performs at maximum throughout"}]},
     {n:"BLOCK 2 — Targeted Review",t:"15 min",d:[{n:"Coach Review Session",r:"10 min",dd:"3 moments replayed: 1 great decision, 1 to improve, 1 technical highlight to build on"},{n:"Immediate Re-Application",r:"5 min",dd:"Take the improvement moment from review and practice that specific action ×10"}]},
     {n:"FITNESS FINISHER",t:"10 min",d:[{n:"6×30m Trial Sprints",r:"Full recovery each",dd:"Maximum effort each rep. This is Jordan's trial speed. Know this exact number"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Active Recovery + Ice Protocol",r:"5 min",dd:"Light walking, ice quads and hips, begin protein nutrition window immediately"}]}],
    tip:"This simulation is the trial. Every action, sprint, and decision — perform at exactly the level scouts need to see."},
   {day:"WED",dt:"15 July",type:"PITCH",dur:"75 min",foc:"Precision",img:IMG.pitch,tit:"Technical Polish",sub:"Sharpen Every Technical Element, Remove Rough Edges",
    blk:[{n:"WARM-UP",t:"12 min",d:[{n:"Dynamic Sequence",r:"7 min",dd:"Full dynamic warm-up at lower intensity. Body primed not fatigued today"},{n:"Ball Work",r:"5 min",dd:"Juggling, toe touches, light dribbling to reconnect with the ball"}]},
     {n:"BLOCK 1 — First Touch Polish",t:"20 min",d:[{n:"Perfect First Touch Drill",r:"3×20 each surface",dd:"Instep, outside foot, chest, thigh. Every single touch must be perfect. Zero errors"},{n:"Pressure Receive",r:"20 reps",dd:"Receive with defender arriving. Must turn and drive in one movement under pressure"}]},
     {n:"BLOCK 2 — Crossing & Finishing Polish",t:"25 min",d:[{n:"15 Perfect Crosses Each Side",r:"15 reps each",dd:"No rushing. Perfect approach, perfect contact, perfect delivery. Count only the perfect ones"},{n:"10 Finishing Runs Each Type",r:"10 reps each",dd:"Near post, far post, cut-inside shot. Every finish counts — miss one, do one extra"}]},
     {n:"BLOCK 3 — 1v1 Confidence",t:"13 min",d:[{n:"1v1 Dominance Set",r:"10 reps each side",dd:"Jordan must win every rep. Select the move that works specifically best for Jordan"}]},
     {n:"COOL-DOWN",t:"5 min",d:[{n:"Stretch + Positive Review",r:"5 min",dd:"While stretching, Jordan verbally states 3 strengths from today — build the mindset"}]}],
    tip:"Polish what you already own. No new skills today — exit this session knowing your best attributes deeply."},
   {day:"THU",dt:"16 July",type:"PITCH",dur:"60 min",foc:"Strategy",img:IMG.tac,tit:"Strategy & Sharpness",sub:"Game Plan Rehearsal, Light Technical Work, Mental Programming",
    blk:[{n:"ACTIVATION",t:"12 min",d:[{n:"Light Dynamic Warm-Up",r:"7 min",dd:"Full body mobility at low intensity. Keep energy up but do not pre-fatigue body"},{n:"Activation Strides",r:"4×20m at 80%",dd:"Feel the speed without spending energy reserves needed for Friday and Saturday"}]},
     {n:"BLOCK 1 — Game Plan Rehearsal",t:"20 min",d:[{n:"Trial Format Walk-Through",r:"Coach 10 min",dd:"Discuss expected format, opposition type, scoring opportunities for wide players"},{n:"Key Scenarios",r:"10 min",dd:"Walk through 5 key scenarios Jordan will face: set plays, counter, press, wide space"}]},
     {n:"BLOCK 2 — Light Technical",t:"18 min",d:[{n:"Quality Crossing",r:"10 reps each",dd:"Light effort, high quality. Pick the target. No fatigue, no rushing. Pure technique"},{n:"Finishing Confidence",r:"10 reps",dd:"Place kicks from wide. Light but accurate. End on 5 consecutive perfect finishes"}]},
     {n:"MENTAL PREPARATION",t:"10 min",d:[{n:"Breathing & Visualisation",r:"5 min",dd:"Box breathing (4-4-4-4). Visualise walking onto trial pitch feeling completely ready"},{n:"Positive Affirmations",r:"5 min",dd:"Jordan states aloud: top 5 attributes, best training moment, exact goal for trial day"}]}],
    tip:"Your body is 95% ready. This session finishes what the body needs. From here, the mind takes over. Trust all the work done."},
   {day:"FRI",dt:"17 July",type:"PITCH",dur:"45 min",foc:"Readiness",img:IMG.match,tit:"Final Touch & Mental Preparation",sub:"Light Touch Work, Mental Programming, Trial Eve Preparation",
    blk:[{n:"LIGHT ACTIVATION",t:"20 min",d:[{n:"Easy Ball Work",r:"10 min",dd:"Juggling, easy passing, light dribbling. Reconnect with the ball with zero pressure"},{n:"10 Perfect Touches Each Side",r:"10 reps each",dd:"10 crosses each side. Pick the spot. No timer, no pressure — just quality"},{n:"5×15m Strides",r:"5 reps at 75%",dd:"Feel the speed without spending anything. Remind the body what fast feels like"}]},
     {n:"MENTAL PREPARATION",t:"15 min",d:[{n:"Trial Day Visualisation",r:"8 min guided",dd:"Eyes closed: arrive, warm up, first touch, first run, first cross, first goal. Feel it all"},{n:"Confidence Affirmations",r:"5 min",dd:"Coach and Jordan review every skill perfected this month and every session completed"},{n:"Breathing Protocol",r:"2 min",dd:"4-7-8 breathing pattern: In 4, hold 7, out 8. Activates calm focus state for the trial"}]},
     {n:"PREPARATION PROTOCOL",t:"10 min",d:[{n:"Kit Check & Pack",r:"Tonight",dd:"Boots cleaned, kit pressed, water filled, nutrition prepared, bag completely ready"},{n:"Nutrition Plan Review",r:"With coach",dd:"Tonight: carb-loaded meal. Morning: familiar breakfast 2-3 hrs before. No new foods"}]}],
    tip:"You have done everything asked. Every session, every sprint, every rep of this plan. Go out and show them who you are."},
   {day:"SAT",dt:"18 July",type:"GYM",dur:"45 min",foc:"Activation",img:IMG.gym,tit:"⭐ Trial Day Activation",sub:"CNS Prime, Light Movement, Final Mental Readiness",
    blk:[{n:"LIGHT WARM-UP",t:"12 min",d:[{n:"Easy Walk + Mobility",r:"5 min",dd:"Gentle walk, light hip circles and ankle rotations only. Do not raise heart rate high"},{n:"Band Activation",r:"7 min",dd:"Band clam ×15 each, glute bridge ×15, banded walk ×10m each direction"}]},
     {n:"CNS ACTIVATION",t:"13 min",d:[{n:"Ankle Hop Series",r:"3×20 hops",dd:"Light, fast, minimal ground contact. Prime the fast-twitch fibres gently before trial"},{n:"Skater Hops",r:"3×8 each side",dd:"Lateral bounding — light. Feel the lateral power without depleting reserves"},{n:"Vertical Jump ×5",r:"5 maximal jumps",dd:"5 maximal jumps to activate CNS fully. Soft landing. Final activation of the body"}]},
     {n:"MENTAL FINALISATION",t:"15 min",d:[{n:"Final Visualisation",r:"10 min",dd:"Complete trial performance from start to final whistle. Every highlight moment felt"},{n:"Final Affirmation",r:"5 min",dd:"Jordan stands tall: states name, position, 3 strengths, and the exact goal for today"}]},
     {n:"TRIAL PROTOCOL",t:"5 min",d:[{n:"Pre-Trial Nutrition",r:"2-3 hrs before",dd:"Familiar carb + protein meal. Chicken and rice or porridge with banana. Zero risk"},{n:"Arrive Early",r:"45 min before",dd:"Be the first to arrive. Set the tone. Own the environment before anyone else does"}]}],
    tip:"TRIAL DAY. Everything you have trained for is in your body right now. Jordan Gimsay is ready. Go and dominate."}
  ]}
];

const NUTR=[
 {ic:"🥩",ti:"Protein",su:"1.6–2.0g per kg bodyweight daily",tx:"Chicken, eggs, fish, Greek yogurt, legumes. Spread across 4-5 meals every single day."},
 {ic:"🍚",ti:"Carbohydrates",su:"High on training days",tx:"Oats, rice, pasta, sweet potato. Moderate on rest days. Fuel the engine for every session."},
 {ic:"💧",ti:"Hydration",su:"2.5L min + 500ml/hr training",tx:"Drink from waking. Add electrolytes on high-intensity days. Urine should be pale yellow."},
 {ic:"😴",ti:"Sleep",su:"8–9 hours — non-negotiable",tx:"The most powerful recovery tool available. Consistent sleep time each night. No screens 1hr before."},
 {ic:"🥚",ti:"Post-Session",su:"Within 45 minutes",tx:"Protein shake + banana, or eggs on toast. This window is critical for muscle repair and adaptation."},
 {ic:"🚶",ti:"Rest Days",su:"Light movement only",tx:"Never fully inactive. 20-30 min easy movement promotes blood flow and speeds recovery significantly."},
];
const CHKLST=[
 {ti:"NIGHT BEFORE",items:["Training kit and boots cleaned and packed","Water bottles filled and packed ready","Carb-loaded familiar dinner (chicken + rice)","Target 9 hours sleep — alarm set with buffer","Visualise your best 5 training moments","No social media or screens after 8:30pm","Review the game plan one final time","Confirm arrival time and travel route clearly"]},
 {ti:"MORNING OF TRIAL",items:["Familiar carb + protein breakfast 2-3 hrs before","Hydrate with 500ml water upon waking","Arrive at venue 45 minutes before kick-off","Dynamic warm-up before any team session","Introduce yourself confidently to all staff","Stay calm and positive — you have done the work","Trust your training: every session prepared you","Positive self-talk only — back yourself fully"]},
 {ti:"ON THE PITCH",items:["Show your pace and direct play in first 5 minutes","Win every 1v1 — be decisive, no hesitation","Deliver at least 2 quality crosses per half","Track back without complaint every single time","Stay vocal — communicate with all teammates","Positive body language at all times even if tired","After a mistake: reset in 3 seconds, move forward","Be the most impactful winger on that pitch today"]},
];

// ═══ CANVAS: PITCH ══════════════════════════════════════
(function(){
 const cv=document.getElementById('cvPitch'),ctx=cv.getContext('2d');
 function rs(){cv.width=innerWidth;cv.height=innerHeight}
 rs(); window.addEventListener('resize',rs);
 function draw(){
  ctx.clearRect(0,0,cv.width,cv.height);
  const W=cv.width,H=cv.height;
  ctx.save();
  ctx.strokeStyle='rgba(240,200,0,0.025)';
  ctx.lineWidth=1;
  // Centre circle
  ctx.beginPath();ctx.arc(W/2,H/2,H*.22,0,Math.PI*2);ctx.stroke();
  // Centre spot
  ctx.beginPath();ctx.arc(W/2,H/2,3,0,Math.PI*2);ctx.fillStyle='rgba(240,200,0,0.04)';ctx.fill();
  // Halfway line
  ctx.beginPath();ctx.moveTo(0,H/2);ctx.lineTo(W,H/2);ctx.stroke();
  // Penalty boxes
  const bw=W*.38,bh=H*.28,bx=(W-bw)/2;
  ctx.strokeRect(bx,H*.02,bw,bh);
  ctx.strokeRect(bx,H-H*.02-bh,bw,bh);
  // Goal areas
  const gw=W*.18,gh=H*.1,gx=(W-gw)/2;
  ctx.strokeRect(gx,H*.02,gw,gh);
  ctx.strokeRect(gx,H-H*.02-gh,gw,gh);
  // Outer boundary
  ctx.strokeRect(W*.04,H*.02,W*.92,H*.96);
  ctx.restore();
 }
 draw();
 window.addEventListener('resize',draw);
})();
// ═══ CANVAS: PARTICLES ══════════════════════════════════
(function(){
 const cv=document.getElementById('cvPart'),ctx=cv.getContext('2d');
 let W,H,pts;
 function rs(){W=cv.width=innerWidth;H=cv.height=innerHeight}
 function mkPts(){pts=Array.from({length:50},()=>({x:Math.random()*W,y:Math.random()*H,vx:(Math.random()-.5)*.3,vy:(Math.random()-.5)*.3,r:Math.random()*1.8+.4,a:Math.random()*.18+.04}))}
 rs();mkPts();
 window.addEventListener('resize',()=>{rs();mkPts()});
 function frame(){
  ctx.clearRect(0,0,W,H);
  pts.forEach(p=>{
   p.x+=p.vx;p.y+=p.vy;
   if(p.x<0||p.x>W)p.vx*=-1;
   if(p.y<0||p.y>H)p.vy*=-1;
   ctx.globalAlpha=p.a;
   ctx.fillStyle='#F0C800';
   ctx.beginPath();ctx.arc(p.x,p.y,p.r,0,Math.PI*2);ctx.fill();
  });
  for(let i=0;i<pts.length;i++)for(let j=i+1;j<pts.length;j++){
   const dx=pts[i].x-pts[j].x,dy=pts[i].y-pts[j].y,dist=Math.sqrt(dx*dx+dy*dy);
   if(dist<110){ctx.globalAlpha=(1-dist/110)*.07;ctx.strokeStyle='#F0C800';ctx.lineWidth=.5;ctx.beginPath();ctx.moveTo(pts[i].x,pts[i].y);ctx.lineTo(pts[j].x,pts[j].y);ctx.stroke()}
  }
  ctx.globalAlpha=1;
  requestAnimationFrame(frame);
 }
 frame();
})();

// ═══ SCROLL BAR ═════════════════════════════════════════
window.addEventListener('scroll',()=>{
 const pct=(scrollY/(document.body.scrollHeight-innerHeight))*100;
 document.getElementById('sbar').style.width=pct+'%';
});

// ═══ COUNTDOWN ══════════════════════════════════════════
function tick(){
 const t=new Date('2026-07-18T23:59:59')-new Date();
 if(t<=0){['cD','cH','cM','cS'].forEach(id=>document.getElementById(id).textContent='00');return}
 const d=Math.floor(t/86400000),h=Math.floor(t%86400000/3600000),m=Math.floor(t%3600000/60000),s=Math.floor(t%60000/1000);
 document.getElementById('cD').textContent=String(d).padStart(2,'0');
 document.getElementById('cH').textContent=String(h).padStart(2,'0');
 document.getElementById('cM').textContent=String(m).padStart(2,'0');
 document.getElementById('cS').textContent=String(s).padStart(2,'0');
}
tick();setInterval(tick,1000);

// ═══ HERO RINGS ═════════════════════════════════════════
const hR=document.getElementById('hRings');
[{w:"Week 1",t:"Foundations",p:25},{w:"Week 2",t:"Development",p:50},{w:"Week 3",t:"Intensity",p:75},{w:"Week 4",t:"Trial Prep",p:100}].forEach((r,i)=>{
 const dash=283*(1-r.p/100);
 hR.innerHTML+=`<div class="rc" onclick="switchWeek(${i})"><svg width="70" height="70" class="ring-svg"><circle cx="35" cy="35" r="30" class="rb"/><circle cx="35" cy="35" r="30" class="rf" id="rf${i}" style="--d:${dash}"/></svg><div class="rn">${r.w}</div><div class="rp">${r.t}</div></div>`;
});
setTimeout(()=>{document.querySelectorAll('.rf').forEach(r=>{r.style.strokeDashoffset=r.style.getPropertyValue('--d')})},600);

// ═══ TIMELINE ═══════════════════════════════════════════
const TL_DATA=[
 {em:"⚡",w:"Week 1",th:"Foundations",dt:"Jun 23–27",tags:[{l:"4 Pitch",t:"p"},{l:"1 GYM",t:"g"}]},
 {em:"💥",w:"Week 2",th:"Development",dt:"Jun 30–Jul 4",tags:[{l:"4 Pitch",t:"p"},{l:"1 GYM",t:"g"}]},
 {em:"🔥",w:"Week 3",th:"Intensity",dt:"Jul 7–11",tags:[{l:"4 Pitch",t:"p"},{l:"1 GYM",t:"g"}]},
 {em:"🏆",w:"Week 4",th:"Trial Prep",dt:"Jul 14–18",tags:[{l:"4 Pitch",t:"p"},{l:"1 GYM",t:"g"}]},
];
document.getElementById('tlEl').innerHTML=TL_DATA.map((t,i)=>`<div class="tli"><div class="tld" onclick="switchWeek(${i})">${t.em}</div><div class="tlw">${t.w}</div><div class="tlth">${t.th}</div><div class="tldt">${t.dt}</div><div class="tltags">${t.tags.map(tg=>`<span class="ttag ${tg.t}">${tg.l}</span>`).join('')}</div></div>`).join('');

// ═══ WEEK TABS & PANELS ═════════════════════════════════
let curWk=0;
const wTabs=document.getElementById('wTabs'),wPanels=document.getElementById('wPanels');

function buildCard(s,wi,si){
 const isGym=s.type==='GYM';
 const prev=s.blk.flatMap(b=>b.d).slice(0,3);
 const more=s.blk.flatMap(b=>b.d).length-3;
 const backDrills=s.blk.map(b=>`<div class="bblk">${b.n} <span style="color:#444;font-weight:500">· ${b.t}</span></div>${b.d.map((d,i)=>`<div class="bdr"><div class="bdn">${i+1}</div><div class="bdd"><div class="bdn2">${d.n}</div><div class="bdr2">${d.r}</div><div class="bdd2">${d.dd}</div></div></div>`).join('')}`).join('');
 return`<div class="fc" onclick="this.classList.toggle('flip')" data-wi="${wi}" data-si="${si}">
  <div class="fci">
   <div class="face">
    <div class="ff${isGym?' gy':''}">
     <div class="ci"><img src="${s.img}" loading="lazy" alt="${s.tit}"><div class="cio"><div class="cib"><span class="bt ${isGym?'gy2':'pi'}">${s.type}</span><span class="bd">${s.dur}</span></div><div><div class="cdy">${s.day} · ${s.dt}</div><div class="ctt">${s.tit}</div></div></div></div>
     <div class="cb"><div class="cbm"><span class="cf2" style="color:${isGym?'var(--y)':'#666'}">${s.foc}</span><span class="ch">tap to flip</span></div>
     <div class="dps">${prev.map((d,i)=>`<div class="dp"><div class="dn">${i+1}</div><div class="dt"><b>${d.n}</b>${d.dd}</div></div>`).join('')}</div>
     ${more>0?`<div class="cm">+ ${more} more drills</div>`:''}</div>
    </div>
   </div>
   <div class="face back-face">
    <div class="bf">
     <div class="bfh"><div class="bfday">${s.day} · ${s.dt} · ${s.type} · ${s.dur}</div><div class="bftit">${s.tit}</div><div class="bfsub">${s.sub}</div></div>
     <div class="bblk-wrap">${backDrills}</div>
     <div class="btip"><div class="btiplab">💡 COACH TIP</div><div class="btiptxt">${s.tip}</div></div>
     <div class="bclose">↩ tap to flip back</div>
    </div>
   </div>
  </div>
 </div>`;
}

function buildPanel(wk,wi){
 const pitch=wk.sess.filter(s=>s.type==='PITCH').length;
 const gym=wk.sess.filter(s=>s.type==='GYM').length;
 const drills=wk.sess.reduce((a,s)=>a+s.blk.flatMap(b=>b.d).length,0);
 const dots=WKS.map((_,i)=>`<div class="pd${i===wi?' on':i<wi?' dn':''}" style="width:${i===wi?'26px':'6px'}"></div>`).join('');
 const days=wk.days.map(d=>`<div class="dc ${d.t==='rs'?'rs':d.t==='pi'?'pi':'gy'}"><div class="dcd">${d.d}</div><div class="dct">${d.t==='pi'?'PITCH':d.t==='gy'?'GYM':'REST'}</div></div>`).join('');
 return`<div class="wp${wi===0?' on':''}" id="wp${wi}">
  <div class="wb"><img class="wb-img" src="${wk.img}" alt="${wk.theme}" loading="lazy"><div class="wb-sheen"></div>
   <div class="wb-content"><div class="wb-ey">${wk.taper?'⭐ Trial Week':wk.lbl} · ${wk.rng}</div><div class="wb-title">${wk.theme}</div><div class="wb-sub">${wk.sub}</div></div><div class="wb-line"></div></div>
  <div class="wm"><div class="pdots">${dots}</div><div class="wsc">${wk.sess.length} sessions · tap any card to flip</div></div>
  <div class="sg">${wk.sess.map((s,si)=>buildCard(s,wi,si)).join('')}</div>
  <div class="ws">
   <div><div class="wsv">${pitch}</div><div class="wsl">Pitch Sessions</div></div>
   <div><div class="wsv" style="color:var(--y)">${gym}</div><div class="wsl">GYM Sessions</div></div>
   <div><div class="wsv">${drills}</div><div class="wsl">Total Drills</div></div>
   <div class="wss"></div>
   <div class="wsm${wk.taper?' tp':''}">${wk.taper?'⭐ Trial Week — Jordan Gimsay Is Ready':'Click any card to reveal full drill details'}</div>
  </div>
  <div class="ds"><div class="dsl">Week Schedule</div><div class="dsc">${days}</div></div>
 </div>`;
}

WKS.forEach((wk,i)=>{
 const btn=document.createElement('button');
 btn.className='wtab'+(i===0?' on':'');
 btn.innerHTML=`${wk.lbl}<span class="tr">${wk.rng}</span>`;
 btn.onclick=()=>switchWeek(i);
 wTabs.appendChild(btn);
 wPanels.innerHTML+=buildPanel(wk,i);
});

function switchWeek(wi){
 if(wi===curWk)return;
 document.querySelectorAll('.wtab').forEach((t,i)=>t.classList.toggle('on',i===wi));
 document.querySelectorAll('.wp').forEach(p=>p.classList.remove('on'));
 const panel=document.getElementById('wp'+wi);
 panel.classList.add('on');
 panel.style.animation='none';
 requestAnimationFrame(()=>panel.style.animation='');
 // Update timeline dots
 document.querySelectorAll('.tld').forEach((d,i)=>d.classList.toggle('on',i===wi));
 curWk=wi;
}

// ═══ MOUSE TILT ON CARDS ════════════════════════════════
document.addEventListener('mousemove',e=>{
 document.querySelectorAll('.fc:not(.flip)').forEach(c=>{
  const r=c.getBoundingClientRect();
  if(e.clientX>=r.left&&e.clientX<=r.right&&e.clientY>=r.top&&e.clientY<=r.bottom){
   const x=(e.clientX-r.left)/r.width-.5;
   const y=(e.clientY-r.top)/r.height-.5;
   c.style.transform=`perspective(1000px) rotateY(${x*8}deg) rotateX(${-y*8}deg)`;
  }else if(c.style.transform&&!c.classList.contains('flip')){
   c.style.transform='';
  }
 });
});

// ═══ NUTRITION ══════════════════════════════════════════
document.getElementById('nutGrid').innerHTML=NUTR.map((n,i)=>`<div class="nc rv d${(i%6)+1}"><div class="nc-ic">${n.ic}</div><div class="nc-ti">${n.ti}</div><div class="nc-su">${n.su}</div><div class="nc-tx">${n.tx}</div></div>`).join('');
// ═══ CHECKLIST ══════════════════════════════════════════
document.getElementById('chkGrid').innerHTML=CHKLST.map(col=>`<div class="cc rv"><div class="cch"><span class="ccht">${col.ti}</span><span class="cchp" id="cp${CHKLST.indexOf(col)}">0/${col.items.length}</span></div><div class="cci">${col.items.map(item=>`<div class="item" onclick="toggleItem(this,event)"><div class="ibox"><span class="itick">✓</span></div><div class="itxt">${item}</div></div>`).join('')}</div></div>`).join('');

function toggleItem(el,e){
 el.classList.toggle('ok');
 // Ripple
 const r=document.createElement('div');r.className='rip';
 const rect=el.getBoundingClientRect();
 r.style.left=e.clientX-rect.left+'px';r.style.top=e.clientY-rect.top+'px';
 el.appendChild(r);setTimeout(()=>r.remove(),500);
 // Update counter
 const col=el.closest('.cc');
 const total=col.querySelectorAll('.item').length;
 const done=col.querySelectorAll('.item.ok').length;
 const idx=Array.from(document.querySelectorAll('.cc')).indexOf(col);
 document.getElementById('cp'+idx).textContent=done+'/'+total;
}

// ═══ TYPING QUOTE ═══════════════════════════════════════
const Q='"Every elite winger on this planet put in the 1-on-1 reps first. Jordan, <em>this month you did the same.</em>"';
const mqEl=document.getElementById('mq');
let qi=0,inTag=false,tagBuf='';
function typeQ(){
 if(qi>=Q.length)return;
 const ch=Q[qi];
 if(ch==='<'){inTag=true;tagBuf='<';qi++;typeQ();return}
 if(inTag){tagBuf+=ch;if(ch==='>'){mqEl.innerHTML=mqEl.innerHTML.replace('<span class="cur"></span>','')+tagBuf+'<span class="cur"></span>';inTag=false;tagBuf=''}qi++;setTimeout(typeQ,10);return}
 mqEl.innerHTML=mqEl.innerHTML.replace('<span class="cur"></span>','')+ch+'<span class="cur"></span>';
 qi++;setTimeout(typeQ,26);
}

// ═══ COUNTER ANIMATION ══════════════════════════════════
function animCount(el,target){
 let v=0;const step=target/40;
 const t=setInterval(()=>{v=Math.min(v+step,target);el.textContent=Math.round(v);if(v>=target)clearInterval(t)},28);
}

// ═══ INTERSECTION OBSERVER ══════════════════════════════
const obs=new IntersectionObserver(entries=>{
 entries.forEach(e=>{
  if(!e.isIntersecting)return;
  e.target.classList.add('vis');
  const ct=e.target.querySelector('[data-t]');
  if(ct&&!ct._done){ct._done=true;animCount(ct,parseInt(ct.dataset.t))}
  obs.unobserve(e.target);
 });
},{threshold:.15});
document.querySelectorAll('.rv').forEach(el=>obs.observe(el));

// Trigger typing when motivation section visible
const mObs=new IntersectionObserver(entries=>{
 if(entries[0].isIntersecting){typeQ();mObs.disconnect()}
},{threshold:.3});
const motBox=document.querySelector('.motb');
if(motBox)mObs.observe(motBox);

// Ring observer
const rObs=new IntersectionObserver(entries=>{
 if(entries[0].isIntersecting){
  document.querySelectorAll('.rf').forEach((r,i)=>{setTimeout(()=>{const dash=283*(1-WKS[i].pct/100);r.style.strokeDashoffset=dash},i*150)});
  rObs.disconnect();
 }
},{threshold:.4});
const heroR=document.querySelector('.hero-rings');
if(heroR)rObs.observe(heroR);
</script>
</body>
</html>
