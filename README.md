# LakayHost
hébergement site web 

<!doctype html>
<html lang="ht">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#070B18">
<meta name="description" content="LakayHost — ebèjman pa ou. Gratis, san watermark.">
<title>LakayHost — Ebèjman pa ou</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
<style>
/* ══════════ PALETTE & BAZ ══════════ */
:root{
  --bg:#070B18; --bg2:#0C1226; --surface:#111A33; --surface2:#162142;
  --line:rgba(148,170,255,.14); --line2:rgba(148,170,255,.26);
  --blue:#4F6BFF; --violet:#8B5CF6; --cyan:#39D6FF; --magenta:#FF5CD0;
  --red:#FF4D6D; --green:#3DF08C; --amber:#FFB454;
  --text:#EAF0FF; --muted:#9AA7CF; --warm:#FFE9C7;
  --grad:linear-gradient(120deg,var(--blue),var(--violet) 55%,var(--magenta));
  --grad2:linear-gradient(120deg,var(--cyan),var(--blue) 50%,var(--violet));
  --r:14px; --shadow:0 18px 50px -18px rgba(3,6,20,.9);
  --disp:"Space Grotesk",system-ui,-apple-system,"Segoe UI",sans-serif;
  --mono:"JetBrains Mono",ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:86px}
body{background:var(--bg);color:var(--text);font-family:var(--disp);font-size:15px;line-height:1.55;min-height:100dvh;overflow-x:hidden}
::selection{background:rgba(79,107,255,.45);color:#fff}
a{color:var(--cyan);text-decoration:none}
a:hover{text-decoration:underline}
button{font-family:inherit;color:inherit}
:focus-visible{outline:2px solid var(--cyan);outline-offset:2px;border-radius:6px}
/* scrollbar nan langaj vizyèl app la */
*{scrollbar-width:thin;scrollbar-color:var(--blue) var(--bg2)}
::-webkit-scrollbar{width:10px;height:10px}
::-webkit-scrollbar-track{background:var(--bg2)}
::-webkit-scrollbar-thumb{background:linear-gradient(180deg,var(--blue),var(--violet));border-radius:8px;border:2px solid var(--bg2)}
::-webkit-scrollbar-thumb:hover{background:linear-gradient(180deg,var(--cyan),var(--violet))}
::-webkit-scrollbar-corner{background:var(--bg2)}

/* ══════════ FON ANIME ══════════ */
.bg{position:fixed;inset:0;z-index:-2;background:
  radial-gradient(1100px 600px at 85% -10%,rgba(139,92,246,.16),transparent 60%),
  radial-gradient(900px 500px at -10% 30%,rgba(57,214,255,.10),transparent 60%),
  linear-gradient(180deg,var(--bg),var(--bg2) 60%,var(--bg))}
.aurora{position:fixed;inset:0;z-index:-1;overflow:hidden;pointer-events:none}
.aurora i{position:absolute;border-radius:50%;filter:blur(90px);opacity:.5;mix-blend-mode:screen}
.aurora i:nth-child(1){width:520px;height:520px;left:-140px;top:-120px;background:radial-gradient(circle,rgba(79,107,255,.55),transparent 70%);animation:drift1 26s ease-in-out infinite alternate}
.aurora i:nth-child(2){width:460px;height:460px;right:-120px;top:20%;background:radial-gradient(circle,rgba(255,92,208,.35),transparent 70%);animation:drift2 32s ease-in-out infinite alternate}
.aurora i:nth-child(3){width:420px;height:420px;left:30%;bottom:-180px;background:radial-gradient(circle,rgba(57,214,255,.35),transparent 70%);animation:drift3 38s ease-in-out infinite alternate}
@keyframes drift1{to{transform:translate(120px,90px) scale(1.15)}}
@keyframes drift2{to{transform:translate(-100px,120px) scale(.9)}}
@keyframes drift3{to{transform:translate(90px,-110px) scale(1.2)}}
.gridlines{position:fixed;inset:0;z-index:-1;pointer-events:none;
  background:linear-gradient(rgba(148,170,255,.05) 1px,transparent 1px),linear-gradient(90deg,rgba(148,170,255,.05) 1px,transparent 1px);
  background-size:64px 64px;mask-image:radial-gradient(900px 600px at 50% 0%,#000 30%,transparent 80%)}
.grain{position:fixed;inset:0;z-index:60;pointer-events:none;opacity:.05;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2'/%3E%3C/filter%3E%3Crect width='160' height='160' filter='url(%23n)'/%3E%3C/svg%3E")}

/* ══════════ KONTWÒL JENERAL ══════════ */
.btn{display:inline-flex;align-items:center;gap:8px;border:1px solid var(--line2);background:var(--surface);
  color:var(--text);padding:9px 16px;border-radius:11px;font-size:14px;font-weight:600;cursor:pointer;
  transition:transform .15s,box-shadow .2s,border-color .2s,background .2s;white-space:nowrap}
.btn:hover{transform:translateY(-1px);border-color:var(--blue);box-shadow:0 6px 22px -8px rgba(79,107,255,.55)}
.btn:active{transform:translateY(0) scale(.98)}
.btn.primary{background:var(--grad);border-color:transparent;color:#fff;box-shadow:0 8px 26px -10px rgba(139,92,246,.8)}
.btn.primary:hover{box-shadow:0 12px 32px -10px rgba(139,92,246,.95);filter:brightness(1.08)}
.btn.ghost{background:transparent}
.btn.danger{border-color:rgba(255,77,109,.5);color:var(--red)}
.btn.danger:hover{background:rgba(255,77,109,.12);border-color:var(--red);box-shadow:0 6px 22px -8px rgba(255,77,109,.5)}
.btn.small{padding:6px 12px;font-size:13px;border-radius:9px}
.btn.icon{padding:8px;border-radius:9px}
.btn[disabled]{opacity:.55;pointer-events:none}
.btn svg{width:16px;height:16px;flex:none}
.chip{display:inline-flex;align-items:center;gap:6px;padding:6px 13px;border-radius:99px;border:1px solid var(--line);
  background:rgba(17,26,51,.7);color:var(--muted);font-size:13px;font-weight:600;cursor:pointer;transition:.2s}
.chip:hover{color:var(--text);border-color:var(--line2)}
.chip.on{color:#fff;background:linear-gradient(120deg,rgba(79,107,255,.35),rgba(139,92,246,.35));border-color:var(--blue)}
.chip .n{font-size:11px;background:rgba(255,255,255,.1);padding:1px 7px;border-radius:99px}
select,input[type=text],input[type=password],textarea{font-family:inherit;font-size:14px;color:var(--text);
  background:var(--bg2);border:1px solid var(--line2);border-radius:10px;padding:9px 12px;transition:border-color .2s,box-shadow .2s}
select:focus,input:focus,textarea:focus{outline:none;border-color:var(--blue);box-shadow:0 0 0 3px rgba(79,107,255,.22)}
select{cursor:pointer}
label.f{display:flex;flex-direction:column;gap:6px;font-size:13px;font-weight:600;color:var(--muted)}
.switch{position:relative;display:inline-flex;align-items:center;gap:8px;cursor:pointer;font-size:13px;font-weight:600;color:var(--muted);user-select:none}
.switch input{position:absolute;opacity:0;width:0}
.switch i{width:36px;height:20px;border-radius:99px;background:var(--surface2);border:1px solid var(--line2);transition:.2s;flex:none;position:relative}
.switch i::after{content:"";position:absolute;left:2px;top:2px;width:14px;height:14px;border-radius:50%;background:var(--muted);transition:.2s}
.switch input:checked+i{background:linear-gradient(120deg,var(--blue),var(--violet));border-color:transparent}
.switch input:checked+i::after{left:18px;background:#fff}
.switch input:focus-visible+i{outline:2px solid var(--cyan);outline-offset:2px}
input[type=range]{-webkit-appearance:none;appearance:none;width:110px;height:4px;border-radius:4px;background:var(--surface2);cursor:pointer;border:0;padding:0}
input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;width:15px;height:15px;border-radius:50%;background:var(--grad);border:2px solid #fff2;box-shadow:0 0 10px rgba(79,107,255,.8)}
input[type=range]::-moz-range-thumb{width:13px;height:13px;border-radius:50%;background:var(--violet);border:2px solid #fff2}
.badge{display:inline-flex;align-items:center;gap:6px;font-size:11.5px;font-weight:700;padding:3px 10px;border-radius:99px;letter-spacing:.3px}
.badge.live{color:var(--green);background:rgba(61,240,140,.1);border:1px solid rgba(61,240,140,.35)}
.badge.draft{color:var(--amber);background:rgba(255,180,84,.1);border:1px solid rgba(255,180,84,.35)}
.badge.demo{color:var(--cyan);background:rgba(57,214,255,.08);border:1px solid rgba(57,214,255,.3)}
.dot{width:7px;height:7px;border-radius:50%;flex:none}
.dot.live{background:var(--green);box-shadow:0 0 0 0 rgba(61,240,140,.6);animation:pulse 2s infinite}
.dot.draft{background:var(--amber)}
@keyframes pulse{70%{box-shadow:0 0 0 7px rgba(61,240,140,0)}100%{box-shadow:0 0 0 0 rgba(61,240,140,0)}}

/* ══════════ TOPBAR ══════════ */
.topbar{position:sticky;top:0;z-index:50;display:flex;align-items:center;gap:14px;padding:12px 22px;
  background:rgba(7,11,24,.78);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);border-bottom:1px solid var(--line)}
.brand{display:flex;align-items:center;gap:10px;font-weight:700;font-size:18px;color:var(--text)}
.brand:hover{text-decoration:none}
.brand .mark{width:34px;height:34px;border-radius:10px;background:var(--grad);display:grid;place-items:center;box-shadow:0 4px 18px -4px rgba(139,92,246,.9)}
.brand .mark svg{width:19px;height:19px;color:#fff}
.brand em{font-style:normal;background:var(--grad2);-webkit-background-clip:text;background-clip:text;color:transparent}
.navlinks{display:flex;gap:4px;margin-left:6px}
.navlinks a,.navlinks button{padding:7px 12px;border-radius:9px;font-size:13.5px;font-weight:600;color:var(--muted);background:none;border:0;cursor:pointer}
.navlinks a:hover,.navlinks button:hover{color:var(--text);background:rgba(148,170,255,.08);text-decoration:none}
.navlinks .active{color:#fff;background:linear-gradient(120deg,rgba(79,107,255,.3),rgba(139,92,246,.3))}
.search{flex:1;max-width:420px;margin-left:auto;position:relative}
.search svg{position:absolute;left:11px;top:50%;transform:translateY(-50%);width:15px;height:15px;color:var(--muted);pointer-events:none}
.search input{width:100%;padding-left:34px;border-radius:99px}
.search kbd{position:absolute;right:11px;top:50%;transform:translateY(-50%);font-family:var(--mono);font-size:11px;color:var(--muted);border:1px solid var(--line2);border-radius:5px;padding:1px 6px;pointer-events:none}
.topactions{display:flex;gap:8px;align-items:center}

/* ══════════ HERO ══════════ */
.wrap{max-width:1280px;margin:0 auto;padding:0 22px}
.hero{padding:44px 0 10px;display:grid;grid-template-columns:1.4fr 1fr;gap:30px;align-items:end}
.hero h1{font-size:clamp(30px,4.4vw,52px);line-height:1.06;font-weight:700;letter-spacing:-.5px}
.hero h1 em{font-style:normal;background:linear-gradient(110deg,var(--cyan),var(--violet) 45%,var(--red));-webkit-background-clip:text;background-clip:text;color:transparent}
.hero p{color:var(--muted);margin-top:12px;max-width:52ch;font-size:15.5px}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
.stat{background:linear-gradient(160deg,rgba(22,33,66,.85),rgba(12,18,38,.85));border:1px solid var(--line);border-radius:var(--r);padding:14px 14px 12px;position:relative;overflow:hidden}
.stat::before{content:"";position:absolute;inset:0 auto 0 0;width:3px;background:var(--sc,var(--blue))}
.stat b{display:block;font-size:24px;font-weight:700;font-family:var(--mono);color:var(--text)}
.stat span{font-size:11.5px;color:var(--muted);font-weight:600;letter-spacing:.4px;text-transform:uppercase}
.hint{margin:22px 0 0;display:flex;gap:12px;align-items:center;background:linear-gradient(120deg,rgba(57,214,255,.08),rgba(139,92,246,.08));border:1px solid rgba(57,214,255,.25);border-radius:var(--r);padding:12px 16px;font-size:13.5px;color:var(--text)}
.hint svg{width:18px;height:18px;color:var(--cyan);flex:none}
.hint button{margin-left:auto}

/* ══════════ TABLO SIT ══════════ */
.section-h{display:flex;align-items:center;gap:12px;margin:34px 0 14px;flex-wrap:wrap}
.section-h h2{font-size:20px;font-weight:700}
.toolbar{display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:16px}
.toolbar .right{margin-left:auto;display:flex;gap:8px;align-items:center}
.viewsrow{display:flex;gap:8px;flex-wrap:wrap;margin:-6px 0 14px}
.viewsrow .chip{border-style:dashed}
.viewsrow .chip b{font-weight:700}
.viewsrow .chip .x{margin-left:2px;opacity:.7;font-weight:700}
.bulkbar{display:flex;align-items:center;gap:10px;background:linear-gradient(120deg,rgba(79,107,255,.16),rgba(139,92,246,.16));border:1px solid var(--blue);border-radius:var(--r);padding:10px 14px;margin-bottom:16px}
.bulkbar b{font-family:var(--mono)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(300px,1fr));gap:18px;padding-bottom:30px}
.card{background:linear-gradient(170deg,var(--surface),rgba(12,18,38,.9));border:1px solid var(--line);border-radius:16px;overflow:visible;position:relative;cursor:pointer;transition:transform .2s,border-color .2s,box-shadow .25s;animation:up .5s both;animation-delay:calc(var(--i)*60ms)}
@keyframes up{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:none}}
.card:hover{transform:translateY(-4px);border-color:var(--acc,var(--blue));box-shadow:0 16px 40px -14px color-mix(in srgb,var(--acc,var(--blue)) 55%,transparent)}
.card.dragging{opacity:.45;border-style:dashed}
.card.picked{border-color:var(--cyan);box-shadow:0 0 0 2px rgba(57,214,255,.4)}
.thumb{height:190px;border-radius:15px 15px 0 0;overflow:hidden;position:relative;background:var(--bg2);border-bottom:1px solid var(--line)}
.thumb iframe{width:400%;height:400%;border:0;transform:scale(.25);transform-origin:0 0;pointer-events:none;background:#fff}
.thumb .ph{position:absolute;inset:0;display:grid;place-items:center;color:var(--muted);font-size:12px;font-family:var(--mono)}
.thumb .tbadge{position:absolute;top:10px;left:10px}
.thumb::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,transparent 65%,rgba(7,11,24,.55));pointer-events:none}
.pick{position:absolute;top:8px;right:8px;z-index:2;display:none}
.selmode .pick{display:block}
.pick input{width:19px;height:19px;accent-color:var(--blue);cursor:pointer}
.card-b{padding:14px 16px 15px}
.card-top{display:flex;align-items:flex-start;gap:8px}
.card-top h3{font-size:16.5px;font-weight:700;flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.card-top h3::before{content:"";display:inline-block;width:9px;height:9px;border-radius:3px;background:var(--acc,var(--blue));margin-right:8px;box-shadow:0 0 8px var(--acc,var(--blue))}
.url{display:block;font-family:var(--mono);font-size:12px;color:var(--cyan);margin:5px 0 9px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
span.url{color:var(--muted)}
.meta{display:flex;align-items:center;gap:7px;font-size:12.5px;color:var(--muted);flex-wrap:wrap}
.card-actions{display:flex;gap:8px;margin-top:12px}
.menu{position:relative}
.menu summary{list-style:none;cursor:pointer;padding:4px 9px;border-radius:8px;color:var(--muted);font-weight:700;border:1px solid transparent}
.menu summary::-webkit-details-marker{display:none}
.menu summary:hover{color:var(--text);border-color:var(--line2);background:var(--surface2)}
.menu .items{position:absolute;right:0;top:calc(100% + 6px);z-index:20;min-width:170px;background:var(--surface2);border:1px solid var(--line2);border-radius:12px;padding:6px;box-shadow:var(--shadow);display:flex;flex-direction:column}
.menu .items button{text-align:left;background:none;border:0;padding:8px 11px;border-radius:8px;font-size:13.5px;font-weight:600;cursor:pointer;color:var(--text);display:flex;gap:9px;align-items:center}
.menu .items button:hover{background:rgba(148,170,255,.1)}
.menu .items button.red{color:var(--red)}
.menu .items svg{width:15px;height:15px;color:var(--muted)}
.menu .items button.red svg{color:var(--red)}
.empty{border:1.5px dashed var(--line2);border-radius:20px;padding:60px 24px;text-align:center;color:var(--muted)}
.empty svg{width:64px;height:64px;color:var(--violet);margin-bottom:14px}
.empty h3{color:var(--text);font-size:19px;margin-bottom:6px}
footer{border-top:1px solid var(--line);margin-top:20px;padding:20px 22px;display:flex;gap:14px;align-items:center;flex-wrap:wrap;color:var(--muted);font-size:13px}
footer .pill{font-family:var(--mono);font-size:12px;border:1px solid var(--line2);border-radius:99px;padding:4px 12px;background:var(--bg2)}
footer .sp{flex:1}

/* ══════════ DIALOG ══════════ */
dialog{border:0;padding:0;background:transparent;color:var(--text);max-width:none;max-height:none}
dialog::backdrop{background:rgba(4,6,14,.72);backdrop-filter:blur(6px)}
dialog.modal{margin:auto;width:min(680px,calc(100vw - 28px))}
dialog.modal .sheet{background:linear-gradient(170deg,var(--surface),var(--bg2));border:1px solid var(--line2);border-radius:20px;box-shadow:var(--shadow);max-height:min(86dvh,860px);display:flex;flex-direction:column;overflow:hidden}
dialog[open].modal .sheet{animation:pop .22s cubic-bezier(.2,.9,.3,1.2)}
dialog.closing .sheet{animation:popout .16s forwards}
@keyframes pop{from{opacity:0;transform:translateY(14px) scale(.97)}to{opacity:1;transform:none}}
@keyframes popout{to{opacity:0;transform:translateY(10px) scale(.97)}}
.sheet-h{display:flex;align-items:center;gap:12px;padding:16px 20px;border-bottom:1px solid var(--line)}
.sheet-h h3{font-size:17px;font-weight:700;flex:1}
.sheet-b{padding:18px 20px;overflow-y:auto}
.sheet-f{padding:14px 20px;border-top:1px solid var(--line);display:flex;gap:10px;justify-content:flex-end;align-items:center}
.tabs{display:flex;gap:6px;margin-bottom:16px;background:var(--bg2);border:1px solid var(--line);border-radius:12px;padding:5px}
.tabs button{flex:1;padding:8px;border:0;border-radius:9px;background:none;color:var(--muted);font-weight:700;font-size:13.5px;cursor:pointer;transition:.2s}
.tabs button.on{background:var(--grad);color:#fff;box-shadow:0 4px 14px -4px rgba(139,92,246,.8)}
.tabpane{display:none}
.tabpane.on{display:block;animation:up .3s both}
.fieldrow{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:12px}
.note{font-size:12.5px;color:var(--muted);background:rgba(57,214,255,.06);border:1px solid rgba(57,214,255,.2);border-radius:10px;padding:10px 13px;margin-top:12px;line-height:1.5}
.note.warn{background:rgba(255,180,84,.07);border-color:rgba(255,180,84,.3)}
.note.err{background:rgba(255,77,109,.08);border-color:rgba(255,77,109,.4);color:#FFC2CE}
.note.ok{background:rgba(61,240,140,.07);border-color:rgba(61,240,140,.35);color:#C9FFE2}
.swatches{display:flex;gap:9px}
.swatches label{cursor:pointer}
.swatches input{position:absolute;opacity:0}
.swatches i{display:block;width:26px;height:26px;border-radius:8px;background:var(--c);border:2px solid transparent;transition:.15s}
.swatches input:checked+i{border-color:#fff;transform:scale(1.12);box-shadow:0 0 12px var(--c)}
.drop{border:1.5px dashed var(--line2);border-radius:14px;padding:34px;text-align:center;color:var(--muted);cursor:pointer;transition:.2s}
.drop:hover,.drop.over{border-color:var(--cyan);background:rgba(57,214,255,.06);color:var(--text)}
.code-in{width:100%;min-height:180px;font-family:var(--mono);font-size:13px;line-height:1.5;resize:vertical}
.spin{width:15px;height:15px;border:2px solid #fff4;border-top-color:#fff;border-radius:50%;animation:rot .7s linear infinite;flex:none}
@keyframes rot{to{transform:rotate(360deg)}}
.kit{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:12px}
.linkcard{display:flex;gap:12px;align-items:center;border:1px solid var(--line2);border-radius:12px;padding:13px 15px;margin-bottom:10px;color:var(--text);transition:.2s}
.linkcard:hover{border-color:var(--blue);background:rgba(79,107,255,.07);text-decoration:none;transform:translateX(3px)}
.linkcard b{display:block;font-size:14.5px}
.linkcard small{color:var(--muted);font-size:12.5px}
.linkcard svg{width:22px;height:22px;color:var(--cyan);flex:none}
.helpsec{margin-bottom:16px}
.helpsec h4{font-size:14.5px;margin-bottom:6px;color:var(--cyan)}
.helpsec ol{padding-left:20px;color:var(--muted);font-size:13.5px;display:grid;gap:5px}
.helpsec code{font-family:var(--mono);font-size:12px;background:var(--bg2);border:1px solid var(--line);padding:1px 6px;border-radius:6px;color:var(--warm)}

/* ══════════ STUDIO (EDITÈ) ══════════ */
dialog#studio{width:100vw;height:100dvh;margin:0}
dialog#studio .studio{width:100%;height:100%;background:var(--bg);display:grid;grid-template-rows:auto auto 1fr auto}
dialog[open]#studio .studio{animation:studioIn .28s cubic-bezier(.2,.9,.3,1)}
@keyframes studioIn{from{opacity:0;transform:translateY(26px)}to{opacity:1;transform:none}}
.st-head{display:flex;align-items:center;gap:12px;padding:10px 16px;border-bottom:1px solid var(--line);background:rgba(12,18,38,.9)}
.st-head .name{font-size:16px;font-weight:700;background:transparent;border:1px solid transparent;border-radius:9px;padding:6px 10px;min-width:60px;width:min(320px,38vw)}
.st-head .name:hover{border-color:var(--line2)}
.st-head .slug{font-family:var(--mono);font-size:12px;color:var(--muted)}
.st-head .sp{flex:1}
input[type=color]{width:30px;height:30px;border:1px solid var(--line2);border-radius:9px;background:var(--bg2);padding:2px;cursor:pointer}
.st-tools{display:flex;align-items:center;gap:14px;padding:9px 16px;border-bottom:1px solid var(--line);background:rgba(7,11,24,.85);overflow-x:auto;flex-wrap:nowrap}
.st-tools .grp{display:flex;align-items:center;gap:8px;flex:none}
.st-tools .sep{width:1px;height:22px;background:var(--line2);flex:none}
.st-tools .lbl{font-size:11.5px;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:.4px}
.edtabs{display:flex;background:var(--bg2);border:1px solid var(--line);border-radius:10px;padding:3px}
.edtabs button{border:0;background:none;color:var(--muted);font-family:var(--mono);font-size:12.5px;font-weight:600;padding:5px 13px;border-radius:7px;cursor:pointer}
.edtabs button.on{background:var(--grad);color:#fff}
.panes{display:grid;grid-template-columns:var(--split,52%) 7px 1fr;min-height:0}
.edpane{display:flex;min-width:0;min-height:0;background:var(--bg2)}
.gutter{font-family:var(--mono);font-size:var(--edfs,14px);line-height:1.55;padding:12px 10px 12px 0;text-align:right;color:#5A6796;user-select:none;overflow:hidden;min-width:3.2ch;border-right:1px solid var(--line);white-space:pre}
#code{flex:1;min-width:0;border:0;border-radius:0;background:transparent;font-family:var(--mono);font-size:var(--edfs,14px);line-height:1.55;padding:12px 14px;resize:none;white-space:pre;overflow:auto;caret-color:var(--cyan);tab-size:2;box-shadow:none}
#code:focus{box-shadow:none;border:0}
#code.wrap{white-space:pre-wrap;word-break:break-word}
.studio[data-edtheme=light] .edpane{background:#F2F5FF}
.studio[data-edtheme=light] #code{color:#1A2140;caret-color:var(--blue)}
.studio[data-edtheme=light] .gutter{color:#8A94C4;border-color:#D8DEF5}
.split{cursor:col-resize;background:var(--line);transition:background .2s;touch-action:none}
.split:hover,.split.on{background:var(--grad)}
.pvpane{display:flex;flex-direction:column;min-width:0;min-height:0;background:
  radial-gradient(700px 400px at 70% 0%,rgba(139,92,246,.08),transparent 60%),var(--bg)}
.pvwrap{flex:1;display:flex;justify-content:center;padding:18px;min-height:0;overflow:auto}
.device{width:100%;height:100%;background:#fff;border-radius:12px;overflow:hidden;border:1px solid var(--line2);box-shadow:0 20px 60px -20px rgba(0,0,0,.8);transition:width .35s cubic-bezier(.2,.9,.3,1),border-radius .35s;position:relative}
.device.telefon{width:390px;max-width:100%;border-radius:26px;border:5px solid #1B2450}
.device.tablet{width:820px;max-width:100%;border-radius:18px;border:5px solid #1B2450}
.device iframe{width:100%;height:100%;border:0;background:#fff}
.st-status{display:flex;align-items:center;gap:16px;padding:7px 16px;border-top:1px solid var(--line);font-family:var(--mono);font-size:12px;color:var(--muted);background:rgba(12,18,38,.9);flex-wrap:wrap}
.st-status .save.ok{color:var(--green)}
.st-status .save.busy{color:var(--amber)}
.st-status .sp{flex:1}
.paneswitch{display:none}

/* ══════════ TOAST ══════════ */
#toasts{position:fixed;right:18px;bottom:18px;z-index:120;display:flex;flex-direction:column;gap:10px;max-width:min(380px,calc(100vw - 30px))}
.toast{background:linear-gradient(160deg,var(--surface2),var(--surface));border:1px solid var(--line2);border-left:4px solid var(--tc,var(--blue));border-radius:13px;padding:12px 15px;box-shadow:var(--shadow);display:flex;align-items:center;gap:11px;font-size:13.5px;animation:tin .3s cubic-bezier(.2,.9,.3,1.2);position:relative;overflow:hidden}
.toast.ok{--tc:var(--green)}.toast.err{--tc:var(--red)}.toast.warn{--tc:var(--amber)}.toast.info{--tc:var(--cyan)}
.toast .tmsg{flex:1}
.toast button{flex:none}
.toast .bar{position:absolute;left:0;bottom:0;height:2px;background:var(--tc,var(--blue));animation:tbar linear forwards}
@keyframes tin{from{opacity:0;transform:translateX(30px)}to{opacity:1;transform:none}}
.toast.bye{animation:tout .2s forwards}
@keyframes tout{to{opacity:0;transform:translateX(30px)}}
@keyframes tbar{from{width:100%}to{width:0}}
#confetti{position:fixed;inset:0;z-index:130;pointer-events:none}

/* ══════════ RESPONSIVE ══════════ */
@media (max-width:980px){
  .hero{grid-template-columns:1fr}
  .navlinks{display:none}
  .panes{grid-template-columns:1fr;grid-template-rows:1fr}
  .split{display:none}
  .paneswitch{display:flex;background:var(--bg2);border:1px solid var(--line);border-radius:10px;padding:3px}
  .paneswitch button{border:0;background:none;color:var(--muted);font-weight:700;font-size:12.5px;padding:5px 12px;border-radius:7px;cursor:pointer}
  .paneswitch button.on{background:var(--grad);color:#fff}
  .panes[data-pane=kod] .pvpane{display:none}
  .panes[data-pane=apesi] .edpane{display:none}
}
@media (max-width:640px){
  .topbar{flex-wrap:wrap;padding:10px 14px;gap:10px}
  .search{order:3;flex-basis:100%;max-width:none}
  .search kbd{display:none}
  .wrap{padding:0 14px}
  .stats{grid-template-columns:repeat(2,1fr)}
  .fieldrow{grid-template-columns:1fr}
  .st-head .slug{display:none}
  .kit{grid-template-columns:1fr}
  .btn .bt{display:none}
}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation-duration:.01ms !important;animation-iteration-count:1 !important;transition-duration:.01ms !important}
  html{scroll-behavior:auto}
}
</style>
</head>
<body>
<div class="bg"></div>
<div class="aurora" aria-hidden="true"><i></i><i></i><i></i></div>
<div class="gridlines" aria-hidden="true"></div>
<div class="grain" aria-hidden="true"></div>

<!-- SVG sprite -->
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <symbol id="i-logo" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4.5 16.5c-1.5 1.26-2 5-2 5s3.74-.5 5-2c.71-.84.7-2.13-.09-2.91a2.18 2.18 0 0 0-2.91-.09z"/><path d="M12 15l-3-3a22 22 0 0 1 2-3.95A12.88 12.88 0 0 1 22 2c0 2.72-.78 7.5-6 11a22.35 22.35 0 0 1-4 2z"/><path d="M9 12H4s.55-3.03 2-4c1.62-1.08 5 0 5 0"/><path d="M12 15v5s3.03-.55 4-2c1.08-1.62 0-5 0-5"/></symbol>
  <symbol id="i-plus" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></symbol>
  <symbol id="i-up" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><path d="M17 8l-5-5-5 5"/><path d="M12 3v12"/></symbol>
  <symbol id="i-dl" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><path d="M7 10l5 5 5-5"/><path d="M12 15V3"/></symbol>
  <symbol id="i-gh" viewBox="0 0 24 24" fill="currentColor"><path d="M12 .5C5.65.5.5 5.65.5 12c0 5.08 3.29 9.39 7.86 10.91.58.11.79-.25.79-.56 0-.27-.01-1.17-.02-2.12-3.2.7-3.87-1.36-3.87-1.36-.52-1.33-1.28-1.68-1.28-1.68-1.04-.71.08-.7.08-.7 1.15.08 1.76 1.19 1.76 1.19 1.03 1.76 2.69 1.25 3.35.96.1-.75.4-1.25.72-1.54-2.55-.29-5.24-1.28-5.24-5.69 0-1.26.45-2.28 1.19-3.09-.12-.29-.52-1.46.11-3.05 0 0 .97-.31 3.17 1.18a11 11 0 0 1 5.78 0c2.2-1.49 3.17-1.18 3.17-1.18.63 1.59.23 2.76.11 3.05.74.81 1.19 1.83 1.19 3.09 0 4.42-2.7 5.39-5.27 5.68.41.36.78 1.06.78 2.14 0 1.54-.01 2.79-.01 3.17 0 .31.21.68.8.56A10.52 10.52 0 0 0 23.5 12C23.5 5.65 18.35.5 12 .5z"/></symbol>
  <symbol id="i-search" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="M21 21l-4.3-4.3"/></symbol>
  <symbol id="i-x" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round"><path d="M18 6L6 18M6 6l12 12"/></symbol>
  <symbol id="i-trash" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 6h18"/><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6"/><path d="M8 6V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/></symbol>
  <symbol id="i-copy" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/></symbol>
  <symbol id="i-ext" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/><path d="M15 3h6v6"/><path d="M10 14L21 3"/></symbol>
  <symbol id="i-edit" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.5 2.5a2.12 2.12 0 0 1 3 3L12 15l-4 1 1-4z"/></symbol>
  <symbol id="i-refresh" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M23 4v6h-6"/><path d="M1 20v-6h6"/><path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"/></symbol>
  <symbol id="i-star" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 21l-7-5-7 5V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2z"/></symbol>
  <symbol id="i-check" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6L9 17l-5-5"/></symbol>
  <symbol id="i-info" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="10"/><path d="M12 16v-4M12 8h.01"/></symbol>
  <symbol id="i-back" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M19 12H5M12 19l-7-7 7-7"/></symbol>
  <symbol id="i-box" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/><path d="M3.27 6.96L12 12.01l8.73-5.05M12 22.08V12"/></symbol>
</svg>

<header class="topbar" id="top">
  <a class="brand" href="#top"><span class="mark"><svg><use href="#i-logo"/></svg></span>Lakay<em>Host</em></a>
  <nav class="navlinks" aria-label="Navigasyon">
    <a href="#top" data-spy="top" class="active">Tablo</a>
    <a href="#sites" data-spy="sites">Sit yo</a>
    <button type="button" id="navHelp">Gid</button>
  </nav>
  <div class="search">
    <svg><use href="#i-search"/></svg>
    <input type="text" id="q" placeholder="Chèche yon sit…" aria-label="Chèche yon sit">
    <kbd>/</kbd>
  </div>
  <div class="topactions">
    <button class="btn ghost" id="btnInstall" hidden><svg><use href="#i-dl"/></svg><span class="bt">Enstale</span></button>
    <button class="btn ghost" id="btnImport"><svg><use href="#i-up"/></svg><span class="bt">Enpòte</span></button>
    <button class="btn primary" id="btnNew"><svg><use href="#i-plus"/></svg><span class="bt">Nouvo sit</span></button>
  </div>
</header>

<main class="wrap">
  <section class="hero" aria-label="Rezime">
    <div>
      <h1>Ou se mèt <em>sèvè a.</em><br>Gratis. San watermark.</h1>
      <p>Kreye, modifye epi publiye sit HTML ou yo dirèkteman depi navigatè a. Done ou rete sou aparèy ou — epi lè ou pare, yon sèl klik mete yo an liy sou GitHub Pages.</p>
    </div>
    <div class="stats">
      <div class="stat" style="--sc:var(--blue)"><b id="stSites">0</b><span>Sit</span></div>
      <div class="stat" style="--sc:var(--green)"><b id="stLive">0</b><span>An liy</span></div>
      <div class="stat" style="--sc:var(--cyan)"><b id="stKB">0</b><span>KB itilize</span></div>
      <div class="stat" style="--sc:var(--magenta)"><b id="stLast" style="font-size:15px;padding-top:6px">—</b><span>Dènye aktivite</span></div>
    </div>
  </section>

  <div class="hint" id="hint">
    <svg><use href="#i-info"/></svg>
    <span><b>Kòman sa mache :</b> tout bagay sove lokalman sou aparèy ou. Pou mete yon sit an liy vrèman, klike <b>Publiye</b> → GitHub Pages (gratis, san badge).</span>
    <button class="btn small ghost" id="hintX" aria-label="Fèmen"><svg><use href="#i-x"/></svg></button>
  </div>

  <section id="sites" aria-label="Sit yo">
    <div class="section-h">
      <h2>Sit ou yo</h2>
      <span class="badge demo" id="dragHint" hidden>✥ Trennen kat yo pou reyòdone</span>
    </div>
    <div class="toolbar">
      <button class="chip on" data-filter="all">Tout <span class="n" id="nAll">0</span></button>
      <button class="chip" data-filter="published">An liy <span class="n" id="nLive">0</span></button>
      <button class="chip" data-filter="draft">Bouyon <span class="n" id="nDraft">0</span></button>
      <div class="right">
        <select id="sort" aria-label="Triye">
          <option value="manual">Òd pa mwen</option>
          <option value="recent">Pi resan</option>
          <option value="name">Non A → Z</option>
          <option value="size">Pi gwo</option>
        </select>
        <button class="btn small ghost" id="btnSaveView" title="Sove filt + tri sa a"><svg><use href="#i-star"/></svg><span class="bt">Sove vi a</span></button>
        <button class="btn small ghost" id="btnSelect"><svg><use href="#i-check"/></svg><span class="bt">Chwazi</span></button>
      </div>
    </div>
    <div class="viewsrow" id="viewsRow" hidden></div>
    <div class="bulkbar" id="bulkBar" hidden>
      <b id="bulkN">0</b><span>chwazi</span>
      <button class="btn small ghost" id="bulkAll">Tout</button>
      <button class="btn small ghost" id="bulkNone">Okenn</button>
      <span style="flex:1"></span>
      <button class="btn small" id="bulkDl"><svg><use href="#i-dl"/></svg>Telechaje</button>
      <button class="btn small danger" id="bulkDel"><svg><use href="#i-trash"/></svg>Efase</button>
      <button class="btn small ghost" id="bulkX">Fèmen</button>
    </div>
    <div class="grid" id="grid"></div>
    <div class="empty" id="empty" hidden>
      <svg><use href="#i-box"/></svg>
      <h3 id="emptyT">Pa gen sit isit la toujou</h3>
      <p id="emptyP">Kreye premye sit ou — oswa enpòte yon fichye HTML / yon repo GitHub.</p>
      <p style="margin-top:16px"><button class="btn primary" id="emptyNew"><svg><use href="#i-plus"/></svg>Kreye yon sit</button></p>
    </div>
  </section>
</main>

<footer>
  <span class="brand" style="font-size:14px"><span class="mark" style="width:24px;height:24px;border-radius:7px"><svg style="width:13px;height:13px"><use href="#i-logo"/></svg></span>LakayHost</span>
  <span>Fèt an Ayiti 🇭🇹 — done ou rete lakay ou.</span>
  <span class="sp"></span>
  <span class="pill" id="storagePill">0 KB / ~5 MB</span>
  <button class="btn small danger" id="btnReset">Reyinisyalize</button>
</footer>

<!-- ══════════ STUDIO ══════════ -->
<dialog id="studio" aria-label="Editè sit">
  <div class="studio" data-edtheme="dark">
    <div class="st-head">
      <button class="btn small ghost" id="stBack"><svg><use href="#i-back"/></svg><span class="bt">Retou</span></button>
      <input class="name" id="stName" type="text" aria-label="Non sit la" maxlength="60">
      <span class="slug" id="stSlug"></span>
      <span id="stStatus"></span>
      <span class="sp"></span>
      <input type="color" id="stColor" title="Koulè sit la" aria-label="Koulè sit la">
      <button class="btn small ghost" id="stExt" title="Ouvri nan yon nouvo ong"><svg><use href="#i-ext"/></svg></button>
      <button class="btn small primary" id="stPublish"><svg><use href="#i-logo"/></svg>Publiye</button>
    </div>
    <div class="st-tools">
      <div class="grp edtabs" role="tablist">
        <button data-tab="html" class="on">HTML</button>
        <button data-tab="css">CSS</button>
        <button data-tab="js">JS</button>
      </div>
      <div class="sep"></div>
      <div class="grp"><span class="lbl">Aparèy</span>
        <select id="pvDevice"><option value="pc">Òdinatè</option><option value="tablet">Tablèt</option><option value="telefon">Telefòn</option></select>
      </div>
      <div class="grp"><span class="lbl">Zoom</span><input type="range" id="pvZoom" min="0.5" max="1.5" step="0.05" value="1"></div>
      <div class="sep"></div>
      <div class="grp"><span class="lbl">Lèt</span><input type="range" id="edFs" min="11" max="22" step="1" value="14"></div>
      <label class="switch"><input type="checkbox" id="edWrap"><i></i>Retou liy</label>
      <label class="switch"><input type="checkbox" id="edLines" checked><i></i>Nimewo</label>
      <div class="sep"></div>
      <label class="switch"><input type="checkbox" id="pvLive" checked><i></i>Apèsi live</label>
      <label class="switch"><input type="checkbox" id="edTheme"><i></i>Tèm klè</label>
      <button class="btn small ghost" id="pvRefresh" title="Rafrechi apèsi"><svg><use href="#i-refresh"/></svg></button>
      <button class="btn small ghost" id="stCopy" title="Kopye kòd onglet la"><svg><use href="#i-copy"/></svg></button>
      <div class="sep"></div>
      <div class="paneswitch" id="paneSwitch">
        <button data-pane="kod" class="on">Kòd</button>
        <button data-pane="apesi">Apèsi</button>
      </div>
      <button class="btn small" id="stSave"><svg><use href="#i-check"/></svg>Sove</button>
    </div>
    <div class="panes" id="panes" data-pane="kod">
      <div class="edpane">
        <pre class="gutter" id="gutter" aria-hidden="true">1</pre>
        <textarea id="code" spellcheck="false" autocapitalize="off" autocomplete="off" aria-label="Kòd"></textarea>
      </div>
      <div class="split" id="split" title="Trennen pou chanje gwosè"></div>
      <div class="pvpane">
        <div class="pvwrap"><div class="device" id="device"><iframe id="preview" title="Apèsi sit la" sandbox="allow-scripts allow-forms allow-modals allow-popups"></iframe></div></div>
      </div>
    </div>
    <div class="st-status">
      <span id="stPos">Ln 1, Col 1</span>
      <span id="stChars">0 ch</span>
      <span id="stSize">0 KB</span>
      <span class="save ok" id="stSaved">✓ Sove</span>
      <span class="sp"></span>
      <span>Ctrl+S pou sove · apèsi lokal izole</span>
    </div>
  </div>
</dialog>

<!-- ══════════ NOUVO SIT ══════════ -->
<dialog class="modal" id="mNew">
  <div class="sheet">
    <div class="sheet-h"><h3>Nouvo sit</h3><button class="btn small ghost" data-close aria-label="Fèmen"><svg><use href="#i-x"/></svg></button></div>
    <div class="sheet-b">
      <div class="fieldrow">
        <label class="f">Non sit la<input type="text" id="nwName" placeholder="Egzanp: Boutik Mwen" maxlength="60" autofocus></label>
        <label class="f">Slug (adres la)<input type="text" id="nwSlug" placeholder="boutik-mwen" maxlength="40"></label>
      </div>
      <label class="f" style="margin-bottom:12px">Modèl
        <select id="nwTpl">
          <option value="blank">Kòmanse vid</option>
          <option value="portfolio">Pòtfolyo</option>
          <option value="landing">Landing biznis</option>
          <option value="invite">Envitasyon</option>
        </select>
      </label>
      <label class="f">Koulè
        <span class="swatches" id="nwColors"></span>
      </label>
    </div>
    <div class="sheet-f"><button class="btn ghost" data-close>Anile</button><button class="btn primary" id="nwCreate"><svg><use href="#i-plus"/></svg>Kreye</button></div>
  </div>
</dialog>

<!-- ══════════ ENPÒTE ══════════ -->
<dialog class="modal" id="mImport">
  <div class="sheet">
    <div class="sheet-h"><h3>Enpòte yon sit</h3><button class="btn small ghost" data-close aria-label="Fèmen"><svg><use href="#i-x"/></svg></button></div>
    <div class="sheet-b">
      <div class="tabs" id="impTabs">
        <button data-t="paste" class="on">Kole kòd</button><button data-t="file">Fichye</button><button data-t="gh">GitHub</button>
      </div>
      <div class="tabpane on" data-p="paste">
        <label class="f" style="margin-bottom:12px">Non<input type="text" id="impName" placeholder="Sit mwen enpòte a" maxlength="60"></label>
        <label class="f">Kòd HTML<textarea class="code-in" id="impCode" placeholder="<!doctype html>…"></textarea></label>
        <p style="margin-top:14px;text-align:right"><button class="btn primary" id="impPasteBtn"><svg><use href="#i-up"/></svg>Enpòte kòd la</button></p>
      </div>
      <div class="tabpane" data-p="file">
        <div class="drop" id="drop">
          <svg style="width:38px;height:38px;color:var(--cyan)"><use href="#i-up"/></svg>
          <p style="margin-top:10px;font-weight:600">Glise yon fichye <b>.html</b> isit la</p>
          <p style="font-size:12.5px;margin-top:4px">oswa klike pou chwazi l</p>
        </div>
        <input type="file" id="fileIn" accept=".html,.htm,.txt" hidden>
      </div>
      <div class="tabpane" data-p="gh">
        <div class="fieldrow">
          <label class="f">Repo piblik (itilizatè/repo)<input type="text" id="impRepo" placeholder="octocat/Hello-World"></label>
          <label class="f">Branch<input type="text" id="impBranch" value="main"></label>
        </div>
        <label class="f" style="margin-bottom:12px">Chemen fichye a<input type="text" id="impPath" value="index.html"></label>
        <label class="switch"><input type="checkbox" id="impAssets" checked><i></i>Eseye pran style.css ak script.js tou</label>
        <div class="note" id="impGhMsg" hidden></div>
        <p style="margin-top:14px;text-align:right"><button class="btn primary" id="impGhBtn"><svg><use href="#i-gh"/></svg>Enpòte depi GitHub</button></p>
      </div>
    </div>
  </div>
</dialog>

<!-- ══════════ PUBLIYE ══════════ -->
<dialog class="modal" id="mPublish">
  <div class="sheet">
    <div class="sheet-h"><h3>Publiye — <span id="pubName" style="color:var(--cyan)"></span></h3><button class="btn small ghost" data-close aria-label="Fèmen"><svg><use href="#i-x"/></svg></button></div>
    <div class="sheet-b">
      <div class="tabs" id="pubTabs">
        <button data-t="files" class="on">Fichye</button><button data-t="gh">GitHub Pages</button><button data-t="other">Lòt chemen</button>
      </div>

      <div class="tabpane on" data-p="files">
        <p style="color:var(--muted);font-size:13.5px;margin-bottom:14px">Telechaje sit la kòm yon fichye HTML konplè (CSS + JS ladan l). Ou ka upload li sou nenpòt host.</p>
        <div style="display:flex;gap:10px;flex-wrap:wrap">
          <button class="btn primary" id="dlIndex"><svg><use href="#i-dl"/></svg>Telechaje index.html</button>
          <button class="btn ghost" id="cpIndex"><svg><use href="#i-copy"/></svg>Kopye kòd la</button>
        </div>
        <div style="margin-top:18px;padding-top:16px;border-top:1px solid var(--line)">
          <label class="switch"><input type="checkbox" id="pwaToggle"><i></i>Fè l tounen yon PWA (aplikasyon enstalab)</label>
          <div id="pwaKit" hidden>
            <div class="kit">
              <button class="btn small" data-kit="manifest"><svg><use href="#i-dl"/></svg>manifest.json</button>
              <button class="btn small" data-kit="sw"><svg><use href="#i-dl"/></svg>sw.js</button>
              <button class="btn small" data-kit="i192"><svg><use href="#i-dl"/></svg>icon-192.png</button>
              <button class="btn small" data-kit="i512"><svg><use href="#i-dl"/></svg>icon-512.png</button>
            </div>
            <div class="note">Mete <b>tout 5 fichye yo</b> nan menm repo/foldè a. PWA mache sèlman sou <b>HTTPS</b> — GitHub Pages bay sa gratis.</div>
          </div>
        </div>
      </div>

      <div class="tabpane" data-p="gh">
        <label class="f" style="margin-bottom:12px">Token GitHub (klasik, scope <b style="color:var(--warm)">repo</b>)
          <input type="password" id="ghToken" placeholder="ghp_…" autocomplete="off">
        </label>
        <div class="fieldrow">
          <label class="f">Non itilizatè GitHub<input type="text" id="ghOwner" placeholder="nonou"></label>
          <label class="f">Repo<input type="text" id="ghRepo" placeholder="boutik-mwen"></label>
        </div>
        <div class="fieldrow">
          <label class="f">Branch<input type="text" id="ghBranch" value="main"></label>
          <label class="f">Chemen<input type="text" id="ghPath" value="index.html"></label>
        </div>
        <div style="display:flex;gap:18px;flex-wrap:wrap">
          <label class="switch"><input type="checkbox" id="ghCreate" checked><i></i>Kreye repo a si li pa egziste</label>
          <label class="switch"><input type="checkbox" id="ghRemember"><i></i>Sonje token sou aparèy sa a</label>
        </div>
        <div class="note" id="ghMsg" hidden></div>
        <div class="note warn">🔐 Token an rete <b>nan navigatè ou sèlman</b> — li pa janm ale lòt kote. Kreye youn sou <a href="https://github.com/settings/tokens" target="_blank" rel="noopener">github.com/settings/tokens</a>.</div>
        <p style="margin-top:14px;text-align:right"><button class="btn primary" id="ghGo"><svg><use href="#i-logo"/></svg>Publiye kounye a</button></p>
      </div>

      <div class="tabpane" data-p="other">
        <a class="linkcard" href="https://app.netlify.com/drop" target="_blank" rel="noopener">
          <svg><use href="#i-up"/></svg><span><b>Netlify Drop</b><small>Glise fichye a — men depi out 2026 gen yon badge "Powered by Netlify" sou plan Free.</small></span>
        </a>
        <a class="linkcard" href="https://dash.cloudflare.com/" target="_blank" rel="noopener">
          <svg><use href="#i-ext"/></svg><span><b>Cloudflare Pages</b><small>Konekte repo GitHub ou — gratis, san badge, 500 build pa mwa.</small></span>
        </a>
        <a class="linkcard" href="https://github.com/new" target="_blank" rel="noopener">
          <svg><use href="#i-gh"/></svg><span><b>GitHub Pages (manyèl)</b><small>Kreye yon repo, upload index.html, epi aktive Pages nan Settings.</small></span>
        </a>
      </div>
    </div>
  </div>
</dialog>

<!-- ══════════ SOVE VI ══════════ -->
<dialog class="modal" id="mView" style="width:min(420px,calc(100vw - 28px))">
  <div class="sheet">
    <div class="sheet-h"><h3>Sove vi sa a</h3><button class="btn small ghost" data-close aria-label="Fèmen"><svg><use href="#i-x"/></svg></button></div>
    <div class="sheet-b"><label class="f">Non vi a<input type="text" id="vwName" placeholder="Egzanp: Bouyon yo" maxlength="30" autofocus></label></div>
    <div class="sheet-f"><button class="btn ghost" data-close>Anile</button><button class="btn primary" id="vwSave">Sove</button></div>
  </div>
</dialog>

<!-- ══════════ GID ══════════ -->
<dialog class="modal" id="mHelp">
  <div class="sheet">
    <div class="sheet-h"><h3>Gid rapid</h3><button class="btn small ghost" data-close aria-label="Fèmen"><svg><use href="#i-x"/></svg></button></div>
    <div class="sheet-b">
      <div class="helpsec"><h4>1 · Mete yon sit an liy (gratis, san watermark)</h4>
        <ol><li>Kreye yon kont sou <a href="https://github.com" target="_blank" rel="noopener">github.com</a>.</li>
        <li>Kreye yon token klasik ak scope <code>repo</code>.</li>
        <li>Nan LakayHost : <b>Publiye → GitHub Pages</b>, kole token an, klike <b>Publiye kounye a</b>.</li>
        <li>Premye fwa a, aktive Pages nan <code>Settings → Pages</code> repo a si yo mande w.</li></ol>
      </div>
      <div class="helpsec"><h4>2 · PWA (enstale sou telefòn)</h4>
        <ol><li>Nan <b>Publiye → Fichye</b>, aktive switch PWA a.</li>
        <li>Telechaje 5 fichye yo epi mete yo tout nan repo a.</li>
        <li>Sou HTTPS, telefòn nan ap pwopoze "Enstale".</li></ol>
      </div>
      <div class="helpsec"><h4>3 · Sa pou konnen (onèt)</h4>
        <ol><li>Done yo sove nan <b>localStorage</b> navigatè sa a — si w efase done navigatè a, yo pèdi. Telechaje backup.</li>
        <li>"San limit" pa egziste okenn kote : GitHub Pages gen limit itilizasyon rezonab, men pou sit pèsonèl li laj anpil.</li>
        <li>Depi <b>19 out 2026</b>, nouvo pwojè Netlify Free montre yon badge ; GitHub Pages pa mete anyen sou sit ou.</li>
        <li>Sove fichye LakayHost la sou òdinatè ou pou l travay san entènèt.</li></ol>
      </div>
    </div>
  </div>
</dialog>

<!-- ══════════ KONFIME ══════════ -->
<dialog class="modal" id="mConfirm" style="width:min(420px,calc(100vw - 28px))">
  <div class="sheet">
    <div class="sheet-h"><h3>Konfimasyon</h3></div>
    <div class="sheet-b"><p id="cfMsg" style="color:var(--muted)"></p></div>
    <div class="sheet-f"><button class="btn ghost" id="cfNo">Anile</button><button class="btn danger" id="cfYes">Wi, kontinye</button></div>
  </div>
</dialog>

<div id="toasts" aria-live="polite"></div>
<noscript><p style="padding:20px;text-align:center">LakayHost bezwen JavaScript pou mache.</p></noscript>

<script>
'use strict';
(function(){
/* ═══════════ UTIL ═══════════ */
const $=s=>document.querySelector(s), $$=s=>[...document.querySelectorAll(s)];
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const uid=()=>(crypto.randomUUID?crypto.randomUUID():'id-'+Date.now()+'-'+Math.random().toString(36).slice(2,9));
const kb=n=>(n/1024).toFixed(1);
const sleep=ms=>new Promise(r=>setTimeout(r,ms));
const debounce=(fn,ms)=>{let t;return(...a)=>{clearTimeout(t);t=setTimeout(()=>fn(...a),ms)}};
const slugify=s=>s.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'').replace(/[^a-z0-9]+/g,'-').replace(/^-+|-+$/g,'').slice(0,40)||'sit';
const b64=s=>{const b=new TextEncoder().encode(s);let r='';for(let i=0;i<b.length;i+=8192)r+=String.fromCharCode.apply(null,b.subarray(i,i+8192));return btoa(r)};
const COLORS=['#4F6BFF','#8B5CF6','#39D6FF','#FF5CD0','#FF4D6D','#FFB454','#3DF08C'];
function relTime(t){const d=Date.now()-t;if(d<45e3)return'kounye a';if(d<36e5)return Math.floor(d/6e4)+' minit pase';if(d<864e5)return Math.floor(d/36e5)+' èdtan pase';if(d<6048e5)return Math.floor(d/864e5)+' jou pase';const x=new Date(t);return x.getDate()+'/'+(x.getMonth()+1)+'/'+x.getFullYear()}
function download(name,content,mime){const a=document.createElement('a');const b=new Blob([content],{type:mime||'text/plain;charset=utf-8'});a.href=URL.createObjectURL(b);a.download=name;document.body.appendChild(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(a.href),3e4)}
function downloadData(name,dataURL){const a=document.createElement('a');a.href=dataURL;a.download=name;document.body.appendChild(a);a.click();a.remove()}

/* ═══════════ MODÈL SIT (seed reyèl) ═══════════ */
const TPL={
blank:`<!doctype html>
<html lang="ht">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Nouvo sit</title>
<style>
  body{font-family:system-ui,sans-serif;display:grid;place-items:center;min-height:100vh;margin:0;background:#0C1226;color:#EAF0FF}
  h1{font-size:2.2rem}
</style>
</head>
<body>
  <main style="text-align:center">
    <h1>Bonjou 🌍</h1>
    <p>Kòmanse bati sit ou isit la.</p>
  </main>
</body>
</html>`,
portfolio:`<!doctype html>
<html lang="ht">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Widline Joseph — Devlopè Web</title>
<style>
  *{margin:0;box-sizing:border-box}
  body{font-family:system-ui,sans-serif;background:#0B1020;color:#EAF0FF;line-height:1.6}
  header{padding:70px 24px 50px;text-align:center;background:radial-gradient(600px 300px at 50% 0%,rgba(79,107,255,.35),transparent)}
  .av{width:84px;height:84px;border-radius:50%;background:linear-gradient(135deg,#4F6BFF,#FF5CD0);display:inline-grid;place-items:center;font-size:32px;font-weight:800;margin-bottom:16px}
  h1{font-size:2.3rem}
  .role{color:#39D6FF;font-weight:600;margin-top:6px}
  .chips{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin-top:18px}
  .chips span{border:1px solid #2A3560;border-radius:99px;padding:5px 14px;font-size:.85rem;color:#9AA7CF}
  main{max-width:760px;margin:0 auto;padding:34px 24px}
  h2{font-size:1.2rem;margin-bottom:14px;color:#FFB454}
  .proj{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:14px}
  .p{background:#111A33;border:1px solid #2A3560;border-radius:14px;padding:18px}
  .p b{display:block;margin-bottom:6px}
  .p small{color:#9AA7CF}
  .cta{display:inline-block;margin-top:26px;background:linear-gradient(120deg,#4F6BFF,#8B5CF6);color:#fff;padding:12px 26px;border-radius:12px;text-decoration:none;font-weight:700}
  footer{text-align:center;color:#5A6796;padding:30px;font-size:.85rem}
</style>
</head>
<body>
<header>
  <div class="av">W</div>
  <h1>Widline Joseph</h1>
  <p class="role">Devlopè Web · Pòtoprens, Ayiti</p>
  <div class="chips"><span>HTML</span><span>CSS</span><span>JavaScript</span><span>Kali Linux</span></div>
</header>
<main>
  <h2>Pwojè mwen yo</h2>
  <div class="proj">
    <div class="p"><b>LakayHost</b><small>Yon mini platfòm ebèjman pèsonèl.</small></div>
    <div class="p"><b>Kafe Lakay</b><small>Sit vitrin pou yon kafe ayisyen.</small></div>
    <div class="p"><b>Memwa</b><small>Yon ti jwèt memwa an JavaScript.</small></div>
  </div>
  <a class="cta" href="mailto:widline@example.com">Kontakte m →</a>
</main>
<footer>© 2026 Widline — Fèt ak ❤ an Ayiti</footer>
</body>
</html>`,
landing:`<!doctype html>
<html lang="ht">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Kafe Lakay — Kafe 100% Ayisyen</title>
<style>
  *{margin:0;box-sizing:border-box}
  body{font-family:Georgia,serif;background:#1A120B;color:#FFE9C7;line-height:1.6}
  header{padding:80px 24px;text-align:center;background:radial-gradient(700px 320px at 50% 0%,rgba(255,180,84,.22),transparent)}
  h1{font-size:2.8rem;color:#FFB454}
  .sub{margin-top:10px;font-style:italic;color:#D9BFA0}
  .menu{max-width:560px;margin:40px auto;padding:0 24px}
  .menu h2{text-align:center;font-size:1.3rem;margin-bottom:20px;letter-spacing:2px}
  .item{display:flex;justify-content:space-between;border-bottom:1px dashed #5A4630;padding:13px 4px}
  .item b{color:#FFE9C7}
  .item span{color:#FFB454;font-weight:700}
  .cta{display:block;width:max-content;margin:34px auto;background:#FFB454;color:#1A120B;padding:14px 34px;border-radius:99px;font-weight:700;text-decoration:none;font-family:system-ui}
  footer{text-align:center;color:#8A6F52;padding:30px;font-size:.85rem;font-family:system-ui}
</style>
</head>
<body>
<header>
  <h1>☕ Kafe Lakay</h1>
  <p class="sub">Kafe ki soti nan mòn Baptiste — griye chak semèn.</p>
</header>
<section class="menu">
  <h2>— MENI —</h2>
  <div class="item"><b>Espresso klasik</b><span>150 HTG</span></div>
  <div class="item"><b>Kafe o lèt ak kannèl</b><span>225 HTG</span></div>
  <div class="item"><b>Kafe frèt siwo myèl</b><span>275 HTG</span></div>
  <div class="item"><b>Chokola cho lakay</b><span>200 HTG</span></div>
</section>
<a class="cta" href="tel:+50900000000">Kòmande kounye a</a>
<footer>Ri Kapwa #12, Jakmèl · Ouvri 7am – 7pm</footer>
</body>
</html>`,
invite:`<!doctype html>
<html lang="ht">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Mari & Jòj — Envitasyon</title>
<style>
  *{margin:0;box-sizing:border-box}
  body{font-family:Georgia,serif;background:#FDF6EC;color:#3A2E2A;display:grid;place-items:center;min-height:100vh;text-align:center;padding:30px}
  .card{max-width:520px;background:#fff;border:1px solid #EAD9C2;border-radius:20px;padding:50px 34px;box-shadow:0 24px 60px -30px rgba(90,60,30,.4)}
  .top{letter-spacing:4px;font-size:.8rem;color:#B08D57;text-transform:uppercase}
  h1{font-size:2.6rem;margin:16px 0;color:#8C5A3C}
  .date{font-size:1.15rem;margin:14px 0;font-weight:700}
  p{color:#7A6A5E;line-height:1.7}
  .rsvp{display:inline-block;margin-top:24px;background:#8C5A3C;color:#fff;padding:12px 30px;border-radius:99px;text-decoration:none;font-family:system-ui;font-weight:600}
  .fl{font-size:1.6rem;margin-bottom:8px}
</style>
</head>
<body>
<div class="card">
  <div class="fl">🕊️ ✨ 🕊️</div>
  <p class="top">N ap marye!</p>
  <h1>Mari &amp; Jòj</h1>
  <p class="date">Samdi 14 Fevriye 2027 · 4:00 PM</p>
  <p>Legliz Sen Jozèf, Pòtoprens<br>Resepsyon : Jardine Lakay</p>
  <p style="margin-top:14px">Prezans ou se pi bèl kado nou ka resevwa.</p>
  <a class="rsvp" href="mailto:mari@example.com?subject=RSVP">Konfime prezans ou</a>
</div>
</body>
</html>`
};

/* ═══════════ ETA & PÈSISTANS ═══════════ */
const KEY='lakayhost.v1';
let memOnly=false;
let state={sites:[],views:[],settings:{},gh:{}};
function seed(){
  const now=Date.now();
  return [
    {id:uid(),name:'Pòtfolyo Widline',slug:'potfolyo-widline',html:TPL.portfolio,css:'',js:'',color:'#4F6BFF',status:'published',demo:true,url:'https://demo.github.io/potfolyo-widline/',repoUrl:null,createdAt:now-864e5*6,updatedAt:now-36e5*2,publishedAt:now-864e5*2},
    {id:uid(),name:'Kafe Lakay',slug:'kafe-lakay',html:TPL.landing,css:'',js:'',color:'#FFB454',status:'draft',demo:true,url:null,repoUrl:null,createdAt:now-864e5*3,updatedAt:now-36e5*7},
    {id:uid(),name:'Envitasyon Mari & Jòj',slug:'envitasyon',html:TPL.invite,css:'',js:'',color:'#FF5CD0',status:'draft',demo:true,url:null,repoUrl:null,createdAt:now-864e5,updatedAt:now-6e4*40}
  ];
}
function load(){
  try{const raw=localStorage.getItem(KEY);if(raw){const d=JSON.parse(raw);state={sites:d.sites||[],views:d.views||[],settings:d.settings||{},gh:d.gh||{}};return}}catch(e){memOnly=true}
  state.sites=seed();persist();
}
function persist(){
  try{localStorage.setItem(KEY,JSON.stringify(state))}
  catch(e){if(!memOnly){memOnly=true;toast('⚠️ Stokaj lokal pa disponib — done ap rete nan memwa sèlman pou sesyon sa a.','warn',null,7000)}}
  updateStoragePill();
}
function updateStoragePill(){
  let size=0;try{size=new Blob([JSON.stringify(state)]).size}catch(e){size=JSON.stringify(state).length}
  $('#storagePill').textContent=kb(size)+' KB / ~5 MB'+(memOnly?' (memwa)':'');
}
const getSite=id=>state.sites.find(s=>s.id===id);

/* ═══════════ KONPOZE DOKIMAN ═══════════ */
function compose(s){
  let h=s.html||'';
  const css=(s.css||'').trim(),js=(s.js||'').trim();
  const styleTag=css?'<style>\n'+css.replace(/<\/style/gi,'<\\/style')+'\n</style>':'';
  const scriptTag=js?'<script>\n'+js.replace(/<\/script/gi,'<\\/script')+'\n<\/script>':'';
  if(!h.trim()&&(css||js))h='<!doctype html><html lang="ht"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>'+esc(s.name)+'</title></head><body></body></html>';
  if(styleTag)h=/<\/head>/i.test(h)?h.replace(/<\/head>/i,styleTag+'\n</head>'):styleTag+h;
  if(scriptTag)h=/<\/body>/i.test(h)?h.replace(/<\/body>/i,scriptTag+'\n</body>'):h+scriptTag;
  return h;
}
function composeExport(s,pwa){
  let h=compose(s);
  if(!pwa)return h;
  const head='<link rel="manifest" href="manifest.json">\n<meta name="theme-color" content="'+esc(s.color||'#4F6BFF')+'">\n<link rel="apple-touch-icon" href="icon-192.png">';
  const reg='<script>if("serviceWorker" in navigator){addEventListener("load",function(){navigator.serviceWorker.register("./sw.js")})}<\/script>';
  h=/<\/head>/i.test(h)?h.replace(/<\/head>/i,head+'\n</head>'):head+h;
  h=/<\/body>/i.test(h)?h.replace(/<\/body>/i,reg+'\n</body>'):h+reg;
  return h;
}
function siteSize(s){return compose(s).length}

/* ═══════════ TOAST ═══════════ */
function toast(msg,type,action,dur){
  dur=dur||(action?6500:3800);
  const t=document.createElement('div');t.className='toast '+(type||'info');
  t.innerHTML='<span class="tmsg">'+msg+'</span>'+(action?'<button class="btn small">'+esc(action.label)+'</button>':'')+'<span class="bar" style="animation-duration:'+dur+'ms"></span>';
  $('#toasts').appendChild(t);
  let gone=false;const bye=()=>{if(gone)return;gone=true;t.classList.add('bye');setTimeout(()=>t.remove(),200)};
  if(action)t.querySelector('button').addEventListener('click',()=>{action.fn();bye()});
  setTimeout(bye,dur);
  t.addEventListener('click',e=>{if(e.target===t||e.target.classList.contains('tmsg'))bye()});
}

/* ═══════════ DIALOG ═══════════ */
function openD(d){if(d.open)return;if(d.showModal)d.showModal();else d.setAttribute('open','')}
function closeD(d){if(!d.open)return;d.classList.add('closing');setTimeout(()=>{d.classList.remove('closing');if(d.close)d.close();else d.removeAttribute('open')},150)}
$$('dialog').forEach(d=>{
  d.addEventListener('cancel',e=>{e.preventDefault();closeD(d)});
  d.addEventListener('click',e=>{if(e.target===d&&d.classList.contains('modal'))closeD(d)});
});
$$('[data-close]').forEach(b=>b.addEventListener('click',()=>closeD(b.closest('dialog'))));
function confirmD(msg){
  return new Promise(res=>{
    $('#cfMsg').textContent=msg;openD($('#mConfirm'));
    const done=v=>{closeD($('#mConfirm'));$('#cfYes').onclick=$('#cfNo').onclick=null;res(v)};
    $('#cfYes').onclick=()=>done(true);$('#cfNo').onclick=()=>done(false);
  });
}

/* ═══════════ FILT / TRI / VI ═══════════ */
let q='',filter='all',sort='manual',selMode=false,selected=new Set();
function visibleSites(){
  let arr=[...state.sites];
  if(filter!=='all')arr=arr.filter(s=>s.status===filter);
  if(q){const t=q.toLowerCase();arr=arr.filter(s=>s.name.toLowerCase().includes(t)||s.slug.includes(t))}
  if(sort==='recent')arr.sort((a,b)=>b.updatedAt-a.updatedAt);
  else if(sort==='name')arr.sort((a,b)=>a.name.localeCompare(b.name,'fr'));
  else if(sort==='size')arr.sort((a,b)=>siteSize(b)-siteSize(a));
  return arr;
}
const canDrag=()=>sort==='manual'&&!q&&filter==='all'&&!selMode;

/* ═══════════ RANN TABLO ═══════════ */
let thumbIO=null;
function renderAll(){renderStats();renderCounts();renderViews();renderGrid();updateStoragePill()}
function renderCounts(){
  $('#nAll').textContent=state.sites.length;
  $('#nLive').textContent=state.sites.filter(s=>s.status==='published').length;
  $('#nDraft').textContent=state.sites.filter(s=>s.status==='draft').length;
}
let statsDone=false;
function renderStats(){
  const live=state.sites.filter(s=>s.status==='published').length;
  const totalKB=state.sites.reduce((a,s)=>a+siteSize(s),0)/1024;
  const last=state.sites.length?Math.max(...state.sites.map(s=>s.updatedAt)):null;
  const set=(id,val)=>{const el=$(id);if(!statsDone&&typeof val==='number'){countUp(el,val)}else el.textContent=typeof val==='number'?(Number.isInteger(val)?val:val.toFixed(1)):val};
  set('#stSites',state.sites.length);set('#stLive',live);set('#stKB',+totalKB.toFixed(1));
  $('#stLast').textContent=last?relTime(last):'—';
  statsDone=true;
}
function countUp(el,to){
  const t0=performance.now(),dur=800;
  const step=t=>{const p=Math.min(1,(t-t0)/dur);el.textContent=Math.round(to*(1-Math.pow(1-p,3)));if(p<1)requestAnimationFrame(step)};
  requestAnimationFrame(step);
}
function renderViews(){
  const row=$('#viewsRow');row.innerHTML='';row.hidden=!state.views.length;
  state.views.forEach(v=>{
    const c=document.createElement('button');c.className='chip';
    c.innerHTML='★ <b>'+esc(v.name)+'</b> <span class="x" data-x="'+v.id+'">×</span>';
    c.addEventListener('click',e=>{
      if(e.target.dataset.x){state.views=state.views.filter(x=>x.id!==v.id);persist();renderViews();return}
      q=v.q;filter=v.filter;sort=v.sort;$('#q').value=q;$('#sort').value=sort;
      $$('.toolbar [data-filter]').forEach(b=>b.classList.toggle('on',b.dataset.filter===filter));
      renderGrid();toast('Vi « '+esc(v.name)+' » aplike.','info');
    });
    row.appendChild(c);
  });
}
function renderGrid(){
  const grid=$('#grid');grid.classList.toggle('selmode',selMode);
  if(thumbIO){thumbIO.disconnect();thumbIO=null}
  const arr=visibleSites();
  $('#dragHint').hidden=!canDrag()||arr.length<2;
  $('#empty').hidden=arr.length>0;
  if(!arr.length){
    const none=!state.sites.length;
    $('#emptyT').textContent=none?'Pa gen sit isit la toujou':'Okenn rezilta';
    $('#emptyP').textContent=none?'Kreye premye sit ou — oswa enpòte yon fichye HTML / yon repo GitHub.':'Eseye yon lòt rechèch oswa retire filt la.';
    $('#emptyNew').style.display=none?'':'none';
  }
  grid.innerHTML=arr.map((s,i)=>{
    const live=s.status==='published';
    const urlTxt=s.url||(s.slug+'.github.io ( poko publiye )');
    const urlHtml=s.url&&!s.demo?'<a class="url" href="'+esc(s.url)+'" target="_blank" rel="noopener">'+esc(s.url)+'</a>':'<span class="url" title="'+(s.demo?'Sit egzanp — publiye pou gen yon vrè lyen':'')+'">'+esc(urlTxt)+'</span>';
    return '<article class="card'+(selected.has(s.id)?' picked':'')+'" data-id="'+s.id+'" style="--acc:'+esc(s.color||'#4F6BFF')+';--i:'+Math.min(i,8)+'" '+(canDrag()?'draggable="true"':'')+' tabindex="0" aria-label="'+esc(s.name)+'">'
    +'<div class="thumb"><div class="ph">apèsi…</div>'
    +'<span class="tbadge badge '+(live?'live':'draft')+'"><span class="dot '+(live?'live':'draft')+'"></span>'+(live?'An liy':'Bouyon')+'</span>'
    +'<label class="pick"><input type="checkbox" data-pick="'+s.id+'" '+(selected.has(s.id)?'checked':'')+' aria-label="Chwazi"></label></div>'
    +'<div class="card-b"><div class="card-top"><h3>'+esc(s.name)+'</h3>'
    +'<details class="menu"><summary aria-label="Meni">⋯</summary><div class="items">'
    +'<button data-act="open"><svg><use href="#i-edit"/></svg>Ouvri editè</button>'
    +'<button data-act="dup"><svg><use href="#i-copy"/></svg>Diplike</button>'
    +'<button data-act="dl"><svg><use href="#i-dl"/></svg>Telechaje</button>'
    +'<button data-act="pub"><svg><use href="#i-logo"/></svg>Publiye</button>'
    +'<button data-act="del" class="red"><svg><use href="#i-trash"/></svg>Efase</button>'
    +'</div></details></div>'
    +urlHtml
    +'<div class="meta">'+(s.demo?'<span class="badge demo">Egzanp</span>':'')+'<span>'+kb(siteSize(s))+' KB</span><span>·</span><span>'+relTime(s.updatedAt)+'</span></div>'
    +'<div class="card-actions"><button class="btn small" data-act="open"><svg><use href="#i-edit"/></svg>Ouvri</button>'
    +'<button class="btn small ghost" data-act="pub"><svg><use href="#i-logo"/></svg>Publiye</button>'
    +(s.url&&!s.demo?'<a class="btn small ghost" href="'+esc(s.url)+'" target="_blank" rel="noopener" title="Wè sit la"><svg><use href="#i-ext"/></svg></a>':'')
    +'</div></div></article>';
  }).join('');
  // Thumbnails paresseux (IntersectionObserver)
  thumbIO=new IntersectionObserver(entries=>{
    entries.forEach(en=>{
      if(!en.isIntersecting)return;
      const th=en.target;thumbIO.unobserve(th);
      if(th.dataset.loaded)return;th.dataset.loaded='1';
      const s=getSite(th.closest('.card').dataset.id);if(!s)return;
      const f=document.createElement('iframe');
      f.setAttribute('sandbox','allow-scripts');f.setAttribute('loading','lazy');f.title='Apèsi '+s.name;
      f.srcdoc=compose(s);
      th.querySelector('.ph')?.remove();th.prepend(f);
    });
  },{rootMargin:'120px'});
  $$('#grid .thumb').forEach(th=>thumbIO.observe(th));
  renderBulk();
}
function renderBulk(){
  $('#bulkBar').hidden=!selMode;
  $('#bulkN').textContent=selected.size;
  $('#btnSelect').classList.toggle('primary',selMode);
}

/* ═══════════ AKSYON SIT ═══════════ */
let undoSnap=null;
function snapshot(){undoSnap=state.sites.map(s=>s)}
function undo(){if(!undoSnap)return;state.sites=undoSnap;undoSnap=null;persist();renderAll();toast('↩️ Restabli.','ok')}
function delSite(id){
  const s=getSite(id);if(!s)return;snapshot();
  state.sites=state.sites.filter(x=>x.id!==id);selected.delete(id);
  persist();renderAll();
  toast('🗑️ « '+esc(s.name)+' » efase.','warn',{label:'Anile',fn:undo});
}
function dupSite(id){
  const s=getSite(id);if(!s)return;
  const c={...s,id:uid(),name:s.name+' (kopi)',slug:slugify(s.slug+'-kopi'),status:'draft',demo:false,url:null,repoUrl:null,createdAt:Date.now(),updatedAt:Date.now(),publishedAt:null};
  state.sites.splice(state.sites.indexOf(s)+1,0,c);persist();renderAll();
  toast('📋 Kopi kreye.','ok',{label:'Ouvri',fn:()=>openStudio(c.id)});
}
function dlSite(s){download(s.slug+'.html',composeExport(s,false),'text/html;charset=utf-8');toast('⬇️ '+esc(s.slug)+'.html telechaje.','ok')}

/* ═══════════ EVÈNMAN GRID ═══════════ */
const grid=$('#grid');
grid.addEventListener('click',e=>{
  const actBtn=e.target.closest('[data-act]');
  const card=e.target.closest('.card');if(!card)return;
  const id=card.dataset.id,s=getSite(id);if(!s)return;
  if(actBtn){
    e.preventDefault();card.querySelector('details')?.removeAttribute('open');
    const a=actBtn.dataset.act;
    if(a==='open')openStudio(id);else if(a==='dup')dupSite(id);else if(a==='dl')dlSite(s);
    else if(a==='pub')openPublish(id);else if(a==='del')delSite(id);
    return;
  }
  if(e.target.closest('.menu')||e.target.closest('a')||e.target.closest('.pick'))return;
  if(selMode){togglePick(id);return}
  openStudio(id);
});
grid.addEventListener('keydown',e=>{if(e.key==='Enter'&&e.target.classList.contains('card')){selMode?togglePick(e.target.dataset.id):openStudio(e.target.dataset.id)}});
grid.addEventListener('change',e=>{const p=e.target.dataset.pick;if(p)togglePick(p)});
function togglePick(id){selected.has(id)?selected.delete(id):selected.add(id);const c=grid.querySelector('.card[data-id="'+id+'"]');c?.classList.toggle('picked',selected.has(id));const cb=c?.querySelector('[data-pick]');if(cb)cb.checked=selected.has(id);renderBulk()}
document.addEventListener('click',e=>{$$('details.menu[open]').forEach(d=>{if(!d.contains(e.target))d.open=false})});

/* Drag reyòdone */
let dragEl=null;
grid.addEventListener('dragstart',e=>{
  const c=e.target.closest('.card');if(!c||!canDrag()){e.preventDefault();return}
  dragEl=c;c.classList.add('dragging');e.dataTransfer.effectAllowed='move';
  try{e.dataTransfer.setData('text/plain',c.dataset.id)}catch(_){}
});
grid.addEventListener('dragover',e=>{
  if(!dragEl)return;e.preventDefault();
  const t=e.target.closest('.card');if(!t||t===dragEl)return;
  const r=t.getBoundingClientRect();
  const before=(e.clientY<r.top+r.height/2);
  grid.insertBefore(dragEl,before?t:t.nextSibling);
});
grid.addEventListener('dragend',()=>{
  if(!dragEl)return;dragEl.classList.remove('dragging');dragEl=null;
  const order=[...grid.querySelectorAll('.card')].map(c=>c.dataset.id);
  state.sites.sort((a,b)=>order.indexOf(a.id)-order.indexOf(b.id));
  persist();toast('↕️ Òd sove.','info',null,1800);
});

/* ═══════════ TOOLBAR ═══════════ */
$('#q').addEventListener('input',debounce(e=>{q=e.target.value.trim();renderGrid()},150));
$$('.toolbar [data-filter]').forEach(b=>b.addEventListener('click',()=>{
  filter=b.dataset.filter;$$('.toolbar [data-filter]').forEach(x=>x.classList.toggle('on',x===b));renderGrid();
}));
$('#sort').addEventListener('change',e=>{sort=e.target.value;renderGrid()});
$('#btnSelect').addEventListener('click',()=>{selMode=!selMode;selected.clear();renderGrid()});
$('#bulkX').addEventListener('click',()=>{selMode=false;selected.clear();renderGrid()});
$('#bulkAll').addEventListener('click',()=>{visibleSites().forEach(s=>selected.add(s.id));renderGrid()});
$('#bulkNone').addEventListener('click',()=>{selected.clear();renderGrid()});
$('#bulkDel').addEventListener('click',()=>{
  if(!selected.size)return;snapshot();
  const n=selected.size;state.sites=state.sites.filter(s=>!selected.has(s.id));selected.clear();selMode=false;
  persist();renderAll();toast('🗑️ '+n+' sit efase.','warn',{label:'Anile',fn:undo});
});
$('#bulkDl').addEventListener('click',async()=>{
  const arr=[...selected].map(getSite).filter(Boolean);if(!arr.length)return;
  for(const s of arr){dlSite(s);await sleep(400)}
});
$('#btnSaveView').addEventListener('click',()=>{
  if(!q&&filter==='all'&&sort==='manual'){toast('Ajoute yon rechèch, filt oswa tri anvan pou sove yon vi.','info');return}
  $('#vwName').value='';openD($('#mView'));
});
$('#vwSave').addEventListener('click',()=>{
  const name=$('#vwName').value.trim();if(!name){$('#vwName').focus();return}
  state.views.push({id:uid(),name,q,filter,sort});persist();renderViews();closeD($('#mView'));toast('★ Vi sove.','ok');
});

/* ═══════════ NOUVO SIT ═══════════ */
let nwColor=COLORS[0],slugTouched=false;
$('#nwColors').innerHTML=COLORS.map((c,i)=>'<label><input type="radio" name="nwc" value="'+c+'" '+(i===0?'checked':'')+'><i style="--c:'+c+'"></i></label>').join('');
$('#nwColors').addEventListener('change',e=>{nwColor=e.target.value});
$('#nwName').addEventListener('input',e=>{if(!slugTouched)$('#nwSlug').value=slugify(e.target.value)});
$('#nwSlug').addEventListener('input',()=>{slugTouched=true});
function openNew(){nwColor=COLORS[0];slugTouched=false;$('#nwName').value='';$('#nwSlug').value='';$('#nwTpl').value='blank';$('#nwColors').querySelector('input').checked=true;openD($('#mNew'))}
$('#btnNew').addEventListener('click',openNew);
$('#emptyNew').addEventListener('click',openNew);
$('#nwCreate').addEventListener('click',()=>{
  const name=$('#nwName').value.trim();if(!name){$('#nwName').focus();toast('Bay sit la yon non.','warn');return}
  const slug=slugify($('#nwSlug').value||name);
  const s={id:uid(),name,slug,html:TPL[$('#nwTpl').value],css:'',js:'',color:nwColor,status:'draft',demo:false,url:null,repoUrl:null,createdAt:Date.now(),updatedAt:Date.now()};
  state.sites.unshift(s);persist();renderAll();closeD($('#mNew'));openStudio(s.id);
  toast('✨ « '+esc(name)+' » kreye.','ok');
});

/* ═══════════ ENPÒTE ═══════════ */
$('#btnImport').addEventListener('click',()=>{switchTabs($('#mImport'),'paste');$('#impGhMsg').hidden=true;openD($('#mImport'))});
function switchTabs(root,key){
  root.querySelectorAll('.tabs button').forEach(b=>b.classList.toggle('on',b.dataset.t===key));
  root.querySelectorAll('.tabpane').forEach(p=>p.classList.toggle('on',p.dataset.p===key));
}
$('#impTabs').addEventListener('click',e=>{const b=e.target.closest('button');if(b)switchTabs($('#mImport'),b.dataset.t)});
$('#pubTabs').addEventListener('click',e=>{const b=e.target.closest('button');if(b)switchTabs($('#mPublish'),b.dataset.t)});
function createImported(name,html,css,js){
  const s={id:uid(),name:name||'Sit enpòte',slug:slugify(name||'sit-enpote'),html,css:css||'',js:js||'',color:COLORS[Math.floor(Math.random()*COLORS.length)],status:'draft',demo:false,url:null,repoUrl:null,createdAt:Date.now(),updatedAt:Date.now()};
  state.sites.unshift(s);persist();renderAll();closeD($('#mImport'));openStudio(s.id);
  toast('📥 « '+esc(s.name)+' » enpòte.','ok');
}
$('#impPasteBtn').addEventListener('click',()=>{
  const code=$('#impCode').value;if(!code.trim()){toast('Kole kèk kòd HTML anvan.','warn');return}
  createImported($('#impName').value.trim(),code);$('#impCode').value='';$('#impName').value='';
});
const drop=$('#drop'),fileIn=$('#fileIn');
drop.addEventListener('click',()=>fileIn.click());
drop.addEventListener('dragover',e=>{e.preventDefault();drop.classList.add('over')});
drop.addEventListener('dragleave',()=>drop.classList.remove('over'));
drop.addEventListener('drop',e=>{e.preventDefault();drop.classList.remove('over');const f=e.dataTransfer.files[0];if(f)readFile(f)});
fileIn.addEventListener('change',()=>{if(fileIn.files[0])readFile(fileIn.files[0]);fileIn.value=''});
function readFile(f){
  if(f.size>2e6){toast('Fichye a twò gwo (max 2 MB).','err');return}
  const r=new FileReader();
  r.onload=()=>createImported(f.name.replace(/\.(html?|txt)$/i,''),String(r.result));
  r.onerror=()=>toast('Pa t ka li fichye a.','err');
  r.readAsText(f);
}
$('#impGhBtn').addEventListener('click',async()=>{
  const btn=$('#impGhBtn'),msg=$('#impGhMsg');
  let repo=$('#impRepo').value.trim().replace(/^https?:\/\/github\.com\//i,'').replace(/\.git$/,'').replace(/\/+$/,'');
  const branch=$('#impBranch').value.trim()||'main',path=($('#impPath').value.trim()||'index.html').replace(/^\/+/,'');
  if(!/^[\w.-]+\/[\w.-]+$/.test(repo)){msg.hidden=false;msg.className='note err';msg.textContent='Fòma repo a : itilizatè/repo (egzanp: octocat/Hello-World).';return}
  btn.disabled=true;btn.innerHTML='<span class="spin"></span>Ap chèche…';msg.hidden=true;
  try{
    const base='https://raw.githubusercontent.com/'+repo+'/'+branch+'/';
    const r=await fetch(base+path.split('/').map(encodeURIComponent).join('/'));
    if(!r.ok)throw new Error(r.status===404?'Fichye a pa jwenn (verifye repo, branch ak chemen an).':'GitHub reponn ak erè '+r.status+'.');
    const html=await r.text();let css='',js='';
    if($('#impAssets').checked){
      const dir=path.includes('/')?path.slice(0,path.lastIndexOf('/')+1):'';
      try{const c=await fetch(base+dir+'style.css');if(c.ok)css=await c.text()}catch(_){}
      try{const j=await fetch(base+dir+'script.js');if(j.ok)js=await j.text()}catch(_){}
    }
    createImported(repo.split('/')[1],html,css,js);
  }catch(err){msg.hidden=false;msg.className='note err';msg.textContent='⚠️ '+esc(err.message||'Erè rezo.')}
  finally{btn.disabled=false;btn.innerHTML='<svg><use href="#i-gh"/></svg>Enpòte depi GitHub'}
});

/* ═══════════ STUDIO ═══════════ */
const studio=$('#studio'),codeEl=$('#code'),gutter=$('#gutter'),preview=$('#preview'),device=$('#device');
let ed={id:null,tab:'html',live:true};
const edSite=()=>getSite(ed.id);
function openStudio(id){
  const s=getSite(id);if(!s)return;
  ed.id=id;ed.tab='html';
  $('#stName').value=s.name;$('#stSlug').textContent='/'+s.slug;$('#stColor').value=s.color||'#4F6BFF';
  $('#stStatus').innerHTML=s.status==='published'?'<span class="badge live"><span class="dot live"></span>An liy</span>':'<span class="badge draft"><span class="dot draft"></span>Bouyon</span>';
  $$('.edtabs button').forEach(b=>b.classList.toggle('on',b.dataset.tab==='html'));
  codeEl.value=s.html;updateGutter();updateStatus();refreshPreview();
  $('#stSaved').textContent='✓ Sove';$('#stSaved').className='save ok';
  openD(studio);setTimeout(()=>codeEl.focus(),80);
}
function saveNow(quiet){
  const s=edSite();if(!s)return;
  s[ed.tab]=codeEl.value;s.updatedAt=Date.now();persist();
  $('#stSaved').textContent='✓ Sove';$('#stSaved').className='save ok';
  if(!quiet)toast('✓ Sove.','ok',null,1500);
}
const autoSave=debounce(()=>saveNow(true),700);
const livePreview=debounce(()=>{if(ed.live)refreshPreview()},450);
codeEl.addEventListener('input',()=>{
  $('#stSaved').textContent='● Ap sove…';$('#stSaved').className='save busy';
  updateGutter();updateStatus();autoSave();livePreview();
});
codeEl.addEventListener('keyup',updateStatus);
codeEl.addEventListener('click',updateStatus);
codeEl.addEventListener('scroll',()=>{gutter.scrollTop=codeEl.scrollTop});
codeEl.addEventListener('keydown',e=>{
  if(e.key==='Tab'){e.preventDefault();insertAtCursor('  ')}
  else if(e.key==='Enter'){ // oto-endentasyon
    e.preventDefault();
    const pos=codeEl.selectionStart,before=codeEl.value.slice(0,pos);
    const line=before.slice(before.lastIndexOf('\n')+1);
    const indent=(line.match(/^\s*/)||[''])[0];
    insertAtCursor('\n'+indent);
  }
  else if((e.ctrlKey||e.metaKey)&&e.key.toLowerCase()==='s'){e.preventDefault();saveNow()}
});
function insertAtCursor(txt){
  const st=codeEl.selectionStart,en=codeEl.selectionEnd;
  codeEl.value=codeEl.value.slice(0,st)+txt+codeEl.value.slice(en);
  codeEl.selectionStart=codeEl.selectionEnd=st+txt.length;
  codeEl.dispatchEvent(new Event('input'));
}
function updateGutter(){
  if($('#edWrap').checked){gutter.style.display='none';return}
  gutter.style.display='';
  const n=codeEl.value.split('\n').length;
  let out='';for(let i=1;i<=n;i++)out+=i+'\n';
  gutter.textContent=out;gutter.scrollTop=codeEl.scrollTop;
}
function updateStatus(){
  const v=codeEl.value,pos=codeEl.selectionStart||0;
  const before=v.slice(0,pos),ln=before.split('\n').length,col=pos-before.lastIndexOf('\n');
  $('#stPos').textContent='Ln '+ln+', Col '+col;
  $('#stChars').textContent=v.length+' ch';
  const s=edSite();if(s)$('#stSize').textContent=kb(compose({...s,[ed.tab]:v}).length)+' KB';
}
function refreshPreview(){
  const s=edSite();if(!s)return;
  preview.srcdoc=compose({...s,[ed.tab]:codeEl.value});
}
$$('.edtabs button').forEach(b=>b.addEventListener('click',()=>{
  const s=edSite();if(!s)return;
  s[ed.tab]=codeEl.value; // sove onglet aktyèl anvan switch
  ed.tab=b.dataset.tab;
  $$('.edtabs button').forEach(x=>x.classList.toggle('on',x===b));
  codeEl.value=s[ed.tab]||'';updateGutter();updateStatus();codeEl.focus();
}));
$('#stName').addEventListener('input',e=>{const s=edSite();if(!s)return;s.name=e.target.value.slice(0,60)||'San non';s.updatedAt=Date.now();autoSave()});
$('#stColor').addEventListener('input',e=>{const s=edSite();if(!s)return;s.color=e.target.value;autoSave()});
$('#stBack').addEventListener('click',()=>closeD(studio));
$('#stSave').addEventListener('click',()=>saveNow());
$('#stPublish').addEventListener('click',()=>{saveNow(true);openPublish(ed.id)});
$('#stExt').addEventListener('click',()=>{
  const s=edSite();if(!s)return;
  const blob=new Blob([compose({...s,[ed.tab]:codeEl.value})],{type:'text/html'});
  const u=URL.createObjectURL(blob);window.open(u,'_blank','noopener');
  setTimeout(()=>URL.revokeObjectURL(u),6e4);
});
$('#stCopy').addEventListener('click',async()=>{
  try{await navigator.clipboard.writeText(codeEl.value);toast('📋 Kòd kopye.','ok',null,1600)}
  catch(_){codeEl.select();document.execCommand('copy');toast('📋 Kòd kopye.','ok',null,1600)}
});
$('#pvRefresh').addEventListener('click',refreshPreview);
$('#pvLive').addEventListener('change',e=>{ed.live=e.target.checked;if(ed.live)refreshPreview()});
$('#pvDevice').addEventListener('change',e=>{device.className='device'+(e.target.value!=='pc'?' '+e.target.value:'')});
$('#pvZoom').addEventListener('input',e=>{device.style.zoom=e.target.value});
$('#edFs').addEventListener('input',e=>{studio.querySelector('.studio').style.setProperty('--edfs',e.target.value+'px');updateGutter()});
$('#edWrap').addEventListener('change',e=>{codeEl.classList.toggle('wrap',e.target.checked);$('#edLines').disabled=e.target.checked;updateGutter()});
$('#edLines').addEventListener('change',e=>{gutter.style.display=e.target.checked&&!$('#edWrap').checked?'':'none'});
$('#edTheme').addEventListener('change',e=>{studio.querySelector('.studio').dataset.edtheme=e.target.checked?'light':'dark'});
$('#paneSwitch').addEventListener('click',e=>{
  const b=e.target.closest('button');if(!b)return;
  $('#panes').dataset.pane=b.dataset.pane;
  $$('#paneSwitch button').forEach(x=>x.classList.toggle('on',x===b));
  if(b.dataset.pane==='apesi')refreshPreview();
});
studio.addEventListener('close',()=>{if(ed.id){saveNow(true);ed.id=null;renderAll()}});
studio.addEventListener('cancel',e=>{e.preventDefault();closeD(studio)});
/* Splitter */
const split=$('#split'),panes=$('#panes');
split.addEventListener('pointerdown',e=>{
  e.preventDefault();split.classList.add('on');split.setPointerCapture(e.pointerId);
  const move=ev=>{const r=panes.getBoundingClientRect();const p=Math.min(75,Math.max(25,(ev.clientX-r.left)/r.width*100));panes.style.setProperty('--split',p+'%')};
  const up=()=>{split.classList.remove('on');split.removeEventListener('pointermove',move);split.removeEventListener('pointerup',up);split.removeEventListener('pointercancel',up)};
  split.addEventListener('pointermove',move);split.addEventListener('pointerup',up);split.addEventListener('pointercancel',up);
});

/* ═══════════ PUBLIYE ═══════════ */
let pubId=null;
function openPublish(id){
  const s=getSite(id);if(!s)return;pubId=id;
  $('#pubName').textContent=s.name;
  switchTabs($('#mPublish'),'files');
  $('#pwaToggle').checked=false;$('#pwaKit').hidden=true;
  $('#ghOwner').value=state.gh.owner||'';$('#ghRepo').value=s.slug;$('#ghToken').value=state.gh.token||'';
  $('#ghRemember').checked=!!state.gh.token;$('#ghMsg').hidden=true;
  openD($('#mPublish'));
}
const pubSite=()=>getSite(pubId);
$('#dlIndex').addEventListener('click',()=>{const s=pubSite();if(!s)return;download('index.html',composeExport(s,$('#pwaToggle').checked),'text/html;charset=utf-8');toast('⬇️ index.html telechaje.','ok')});
$('#cpIndex').addEventListener('click',async()=>{const s=pubSite();if(!s)return;try{await navigator.clipboard.writeText(composeExport(s,$('#pwaToggle').checked));toast('📋 Kòd konplè kopye.','ok')}catch(_){toast('Navigatè a pa pèmèt kopi — telechaje fichye a.','warn')}});
$('#pwaToggle').addEventListener('change',e=>{$('#pwaKit').hidden=!e.target.checked});
/* Ikòn PWA jenere ak canvas */
function iconDataURL(s,size){
  const c=document.createElement('canvas');c.width=c.height=size;const x=c.getContext('2d');
  const g=x.createLinearGradient(0,0,size,size);g.addColorStop(0,s.color||'#4F6BFF');g.addColorStop(1,'#8B5CF6');
  const r=size*.2;
  x.beginPath();x.moveTo(r,0);x.arcTo(size,0,size,size,r);x.arcTo(size,size,0,size,r);x.arcTo(0,size,0,0,r);x.arcTo(0,0,size,0,r);x.closePath();
  x.fillStyle=g;x.fill();
  x.fillStyle='rgba(255,255,255,.95)';x.font='700 '+size*.52+'px "Space Grotesk",system-ui,sans-serif';
  x.textAlign='center';x.textBaseline='middle';
  x.fillText((s.name||'L').trim().charAt(0).toUpperCase(),size/2,size*.54);
  return c.toDataURL('image/png');
}
function manifestJSON(s){
  return JSON.stringify({name:s.name,short_name:s.name.slice(0,12),start_url:'./',scope:'./',display:'standalone',background_color:'#0C1226',theme_color:s.color||'#4F6BFF',icons:[{src:'icon-192.png',sizes:'192x192',type:'image/png',purpose:'any'},{src:'icon-512.png',sizes:'512x512',type:'image/png',purpose:'any maskable'}]},null,2);
}
function swJS(s){
  return `// Service worker — ${s.name} (jenere pa LakayHost)
const CACHE = 'lh-${s.slug}-v1';
const CORE = ['./', './index.html', './manifest.json', './icon-192.png', './icon-512.png'];
self.addEventListener('install', e => {
  e.waitUntil(caches.open(CACHE).then(c => c.addAll(CORE)).then(() => self.skipWaiting()));
});
self.addEventListener('activate', e => {
  e.waitUntil(caches.keys().then(keys => Promise.all(keys.filter(k => k !== CACHE).map(k => caches.delete(k)))).then(() => self.clients.claim()));
});
self.addEventListener('fetch', e => {
  if (e.request.method !== 'GET' || new URL(e.request.url).origin !== location.origin) return;
  e.respondWith(
    caches.match(e.request).then(hit => hit || fetch(e.request).then(res => {
      const copy = res.clone();
      caches.open(CACHE).then(c => c.put(e.request, copy));
      return res;
    }).catch(() => caches.match('./index.html')))
  );
});
`;
}
$('#pwaKit').addEventListener('click',e=>{
  const b=e.target.closest('[data-kit]');if(!b)return;const s=pubSite();if(!s)return;
  const k=b.dataset.kit;
  if(k==='manifest')download('manifest.json',manifestJSON(s),'application/manifest+json');
  else if(k==='sw')download('sw.js',swJS(s),'text/javascript');
  else if(k==='i192')downloadData('icon-192.png',iconDataURL(s,192));
  else if(k==='i512')downloadData('icon-512.png',iconDataURL(s,512));
  toast('⬇️ '+k+' telechaje.','ok',null,1600);
});
/* GitHub API */
async function gh(path,{method='GET',token,body}={}){
  const ctrl=new AbortController();const to=setTimeout(()=>ctrl.abort(),2e4);
  try{
    const r=await fetch('https://api.github.com'+path,{method,signal:ctrl.signal,
      headers:{'Accept':'application/vnd.github+json','X-GitHub-Api-Version':'2022-11-28',...(token?{'Authorization':'Bearer '+token}:{}),...(body?{'Content-Type':'application/json'}:{})},
      body:body?JSON.stringify(body):undefined});
    let data=null;try{data=await r.json()}catch(_){}
    return{ok:r.ok,status:r.status,data};
  }finally{clearTimeout(to)}
}
function ghErr(r){
  const m={401:'Token pa bon oswa li ekspire.',403:'Token manke pèmisyon (scope "repo") oswa limit API rive.',404:'Repo oswa chemen pa jwenn.',409:'Repo a vid toujou — reseye nan kèk segond.',422:'GitHub refize demann nan : '+((r.data&&r.data.message)||'verifye branch/chemen an.')};
  return new Error(m[r.status]||('Erè GitHub '+r.status));
}
$('#ghGo').addEventListener('click',async()=>{
  const s=pubSite();if(!s)return;
  const token=$('#ghToken').value.trim(),owner=$('#ghOwner').value.trim(),repo=$('#ghRepo').value.trim(),
        branch=$('#ghBranch').value.trim()||'main',path=($('#ghPath').value.trim()||'index.html').replace(/^\/+/,'');
  const msg=$('#ghMsg'),btn=$('#ghGo');
  const fail=t=>{msg.hidden=false;msg.className='note err';msg.textContent='⚠️ '+t};
  if(!token||!owner||!repo){fail('Ranpli token, non itilizatè ak repo a.');return}
  btn.disabled=true;btn.innerHTML='<span class="spin"></span>Ap publiye…';msg.hidden=true;
  try{
    let r=await gh('/repos/'+owner+'/'+repo,{token});
    if(r.status===404){
      if(!$('#ghCreate').checked)throw new Error('Repo a pa egziste. Tcheke "Kreye repo a" oswa kreye l sou GitHub.');
      const c=await gh('/user/repos',{method:'POST',token,body:{name:repo,private:false,auto_init:true,description:'Publiye depi LakayHost'}});
      if(!c.ok)throw ghErr(c);
      await sleep(1800);
    }else if(!r.ok)throw ghErr(r);
    let sha;
    const f=await gh('/repos/'+owner+'/'+repo+'/contents/'+path.split('/').map(encodeURIComponent).join('/')+'?ref='+encodeURIComponent(branch),{token});
    if(f.ok&&f.data&&f.data.sha)sha=f.data.sha;else if(f.status!==404)throw ghErr(f);
    const content=b64(composeExport(s,$('#pwaToggle').checked));
    let put;
    for(let i=0;i<3;i++){
      put=await gh('/repos/'+owner+'/'+repo+'/contents/'+path.split('/').map(encodeURIComponent).join('/'),{method:'PUT',token,body:{message:'LakayHost · '+s.name,content,branch,...(sha?{sha}:{})}});
      if(put.status!==409)break;await sleep(1600);
    }
    if(!put.ok)throw ghErr(put);
    const pg=await gh('/repos/'+owner+'/'+repo+'/pages',{method:'POST',token,body:{source:{branch,path:'/'}}});
    const url=repo.toLowerCase()===owner.toLowerCase()+'.github.io'?'https://'+owner+'.github.io/':'https://'+owner+'.github.io/'+repo+'/';
    s.status='published';s.demo=false;s.url=url;s.repoUrl='https://github.com/'+owner+'/'+repo;s.publishedAt=Date.now();s.updatedAt=Date.now();
    state.gh.owner=owner;
    if($('#ghRemember').checked)state.gh.token=token;else delete state.gh.token;
    persist();renderAll();confetti();
    msg.hidden=false;msg.className='note ok';
    const pagesOk=pg.ok||pg.status===409;
    msg.innerHTML='🚀 <b>An liy!</b> <a href="'+esc(url)+'" target="_blank" rel="noopener">'+esc(url)+'</a><br>'
      +(pagesOk?'Premye deploy la ka pran 1–2 minit.':'⚠️ Aktive Pages yon sèl fwa : <a href="https://github.com/'+esc(owner)+'/'+esc(repo)+'/settings/pages" target="_blank" rel="noopener">Settings → Pages</a> (chwazi branch <b>'+esc(branch)+'</b>).');
    toast('🚀 « '+esc(s.name)+' » publiye!','ok',{label:'Wè',fn:()=>window.open(url,'_blank','noopener')});
    if(ed.id===s.id)$('#stStatus').innerHTML='<span class="badge live"><span class="dot live"></span>An liy</span>';
  }catch(err){fail(err.name==='AbortError'?'Tan an depase — verifye koneksyon ou.':esc(err.message||'Erè enkoni.'))}
  finally{btn.disabled=false;btn.innerHTML='<svg><use href="#i-logo"/></svg>Publiye kounye a'}
});
/* Konfeti */
function confetti(){
  if(matchMedia('(prefers-reduced-motion: reduce)').matches)return;
  const c=document.createElement('canvas');c.id='confetti';document.body.appendChild(c);
  const x=c.getContext('2d');c.width=innerWidth;c.height=innerHeight;
  const ps=Array.from({length:90},()=>({x:c.width/2,y:c.height*.35,vx:(Math.random()-.5)*11,vy:-Math.random()*11-3,s:Math.random()*7+4,r:Math.random()*Math.PI,vr:(Math.random()-.5)*.3,col:COLORS[Math.floor(Math.random()*COLORS.length)]}));
  const t0=performance.now();
  const loop=t=>{
    const el=t-t0;x.clearRect(0,0,c.width,c.height);
    ps.forEach(p=>{p.x+=p.vx;p.y+=p.vy;p.vy+=.32;p.r+=p.vr;x.save();x.translate(p.x,p.y);x.rotate(p.r);x.fillStyle=p.col;x.globalAlpha=Math.max(0,1-el/1300);x.fillRect(-p.s/2,-p.s/2,p.s,p.s*.6);x.restore()});
    if(el<1300)requestAnimationFrame(loop);else c.remove();
  };
  requestAnimationFrame(loop);
}

/* ═══════════ DIVÈS ═══════════ */
$('#navHelp').addEventListener('click',()=>openD($('#mHelp')));
$('#hintX').addEventListener('click',()=>{$('#hint').hidden=true;state.settings.hintX=1;persist()});
$('#btnReset').addEventListener('click',async()=>{
  if(await confirmD('Sa ap efase TOUT sit, vi ak paramèt sou aparèy sa a. Ou pa ka anile. Kontinye?')){
    try{localStorage.removeItem(KEY)}catch(_){}
    location.reload();
  }
});
document.addEventListener('keydown',e=>{
  const typing=e.target.matches('input,textarea,select,[contenteditable]');
  const anyDialog=$$('dialog[open]').length>0;
  if(e.key==='/'&&!typing&&!anyDialog){e.preventDefault();$('#q').focus()}
  if(e.key.toLowerCase()==='n'&&!typing&&!anyDialog&&!e.ctrlKey&&!e.metaKey){e.preventDefault();openNew()}
});
/* Scroll spy */
const spy=new IntersectionObserver(es=>{
  es.forEach(en=>{if(en.isIntersecting){$$('.navlinks a[data-spy]').forEach(a=>a.classList.toggle('active',a.dataset.spy===en.target.id))}});
},{rootMargin:'-40% 0px -50% 0px'});
spy.observe($('#top'));spy.observe($('#sites'));
/* Enstalasyon PWA (si navigatè a ofri l) */
let deferredPrompt=null;
addEventListener('beforeinstallprompt',e=>{e.preventDefault();deferredPrompt=e;$('#btnInstall').hidden=false});
$('#btnInstall').addEventListener('click',async()=>{
  if(!deferredPrompt)return;deferredPrompt.prompt();
  const r=await deferredPrompt.userChoice;deferredPrompt=null;$('#btnInstall').hidden=true;
  if(r.outcome==='accepted')toast('📲 LakayHost enstale!','ok');
});
addEventListener('appinstalled',()=>{$('#btnInstall').hidden=true;toast('📲 Enstalasyon fini.','ok')});
/* Manifest app la (jenere) */
try{
  const fake={name:'LakayHost',slug:'lakayhost',color:'#4F6BFF'};
  const man={name:'LakayHost',short_name:'LakayHost',start_url:'./',display:'standalone',background_color:'#070B18',theme_color:'#070B18',icons:[{src:iconDataURL(fake,192),sizes:'192x192',type:'image/png'},{src:iconDataURL(fake,512),sizes:'512x512',type:'image/png'}]};
  const l=document.createElement('link');l.rel='manifest';l.href='data:application/manifest+json;base64,'+b64(JSON.stringify(man));document.head.appendChild(l);
}catch(_){}

/* ═══════════ DEMARE ═══════════ */
load();
if(state.settings.hintX)$('#hint').hidden=true;
renderAll();
setInterval(()=>{if(!$$('dialog[open]').length)renderStats()},6e4); // rafrechi "x minit pase"
})();
</script>
</body>
</html>