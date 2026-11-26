<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Inventory Management Software — Lantern Login</title>
<style>

*{box-sizing:border-box;margin:0;padding:0}
:root{color-scheme:light dark;--bg:#efe9fb;--surface:#ffffff;--text:#2b2145;--dim:#7c739e;--border:#e2d9f7;--accent:#7c3aed}
@media (prefers-color-scheme:dark){:root{--bg:#17102b;--surface:#241a40;--text:#f2edff;--dim:#b3a8d9;--border:#3d2f66;--accent:#a78bfa}}
body{font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;background:var(--bg);color:var(--text)}
button{cursor:pointer;font-family:inherit}
input,select,textarea{font-family:inherit}
@keyframes sway{0%,100%{transform:rotate(-4deg)}50%{transform:rotate(4deg)}}
@keyframes glowPulse{0%,100%{opacity:.55;transform:scale(1)}50%{opacity:1;transform:scale(1.18)}}
@keyframes flicker{0%,100%{filter:brightness(1)}42%{filter:brightness(1.25)}58%{filter:brightness(.92)}74%{filter:brightness(1.18)}}
@keyframes floatUp{0%{transform:translateY(0) scale(1);opacity:0}10%{opacity:.9}100%{transform:translateY(-110vh) scale(.6);opacity:0}}
@keyframes successFlash{0%{filter:brightness(1)}30%{filter:brightness(2.2) saturate(1.4)}100%{filter:brightness(1.35)}}
/* ---------- Lantern login ---------- */
.night{min-height:100vh;position:relative;overflow:hidden;background:#150a2e;color:#fff;display:flex;align-items:center;justify-content:center;padding:24px 0}
.night-bg{position:absolute;inset:0;background:radial-gradient(ellipse at 50% -10%,#6d28d9 0%,#2e1065 42%,#150a2e 78%)}
.stars{position:absolute;inset:0;opacity:.7}
.stars span{position:absolute;border-radius:9999px;background:#fff}
.embers{position:absolute;inset:0;pointer-events:none}
.ember{position:absolute;border-radius:9999px;background:radial-gradient(circle,#fde68a,#f97316);animation:floatUp linear infinite}
.night-inner{position:relative;z-index:2;width:86vw;max-width:380px;margin:0 auto}
.lantern-row{display:flex;justify-content:center;gap:12px;padding-top:4px}
@media(min-width:640px){.lantern-row{gap:24px}}
.lantern-wrap{display:flex;flex-direction:column;align-items:center;transform-origin:top center;animation:sway 4.5s ease-in-out infinite}
.lan-string{width:2px;background:linear-gradient(to bottom,rgba(253,230,138,.2),#fbbf24)}
.lan-cap{width:32px;height:8px;background:#7f1d1d;border-radius:2px;border:1px solid rgba(217,119,6,.6)}
.lantern-body{position:relative;border-radius:46%;border:2px solid #991b1b;display:grid;place-items:center;transition:all .7s;background:radial-gradient(ellipse at center,#fef3c7 0%,#fbbf24 40%,#b45309 75%,#7f1d1d 100%);box-shadow:0 0 14px 4px rgba(251,191,36,.35)}
.lantern-body .mark{font-size:10px;font-weight:700;color:rgba(127,29,29,.8);letter-spacing:.2em;writing-mode:vertical-rl}
.lantern-body .glowring{position:absolute;inset:0;border-radius:46%;background:rgba(252,211,77,.3);animation:glowPulse 2.6s ease-in-out infinite;display:none}
.lit .lantern-body{background:radial-gradient(ellipse at center,#fff7cc 0%,#fde68a 35%,#f59e0b 68%,#dc2626 100%);box-shadow:0 0 34px 14px rgba(251,191,36,.85),0 0 80px 34px rgba(249,115,22,.4);animation:flicker 2.2s ease-in-out infinite}
.lit .lantern-body .glowring{display:block}
.lan-tassels{display:flex;gap:4px;margin-top:2px}
.lan-tassels i{width:2px;height:12px;background:rgba(239,68,68,.8);display:block}
.login-title{text-align:center;margin-top:12px}
.login-title h1{font-size:22px;font-weight:800;color:#ede9fe;text-shadow:0 0 24px rgba(167,139,250,.8);line-height:1.25}
@media(min-width:640px){.login-title h1{font-size:26px}}
.login-title p{font-size:13px;color:rgba(221,214,254,.85);margin-top:4px}
.glass{width:100%;max-width:380px;margin:16px auto 0;border-radius:24px;border:1px solid rgba(196,181,253,.35);background:rgba(255,255,255,.08);backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);padding:16px;box-shadow:0 20px 60px rgba(0,0,0,.5)}
.tabs{display:flex;gap:6px;flex-wrap:wrap}
.tabs button{flex:1;border:0;border-radius:9999px;padding:8px;font-size:12px;font-weight:700;white-space:nowrap;background:rgba(255,255,255,.1);color:rgba(255,255,255,.8);transition:background .2s ease,transform .2s ease}
.tabs button.on{background:linear-gradient(135deg,#8b5cf6,#6d28d9);color:#fff;box-shadow:0 0 18px rgba(139,92,246,.65)}
.msg-ok{margin-top:16px;border-radius:12px;background:rgba(52,211,153,.2);border:1px solid rgba(110,231,183,.4);color:#d1fae5;padding:10px 14px;font-size:13px;font-weight:500}
.msg-err{margin-top:16px;border-radius:12px;background:rgba(239,68,68,.2);border:1px solid rgba(252,165,165,.4);color:#fee2e2;padding:10px 14px;font-size:13px}
.lform{margin-top:16px;display:flex;flex-direction:column;gap:14px}
.lbl{display:block;font-size:12px;font-weight:600;color:rgba(221,214,254,.92);margin-bottom:6px;letter-spacing:.02em}
.inp{width:100%;border-radius:12px;border:1px solid rgba(255,255,255,.2);background:rgba(255,255,255,.1);padding:12px 16px;font-size:15px;color:#fff;outline:none}
.inp::placeholder{color:rgba(255,255,255,.5)}
.inp:focus{border-color:#a78bfa;background:rgba(255,255,255,.15)}
.pw-wrap{position:relative}
.pw-toggle{position:absolute;right:8px;top:50%;transform:translateY(-50%);border:0;font-size:12px;background:rgba(255,255,255,.15);color:#fff;border-radius:9999px;padding:4px 10px}
.btn-primary{width:100%;border:0;border-radius:12px;background:linear-gradient(to right,#8b5cf6,#6d28d9);color:#fff;padding:14px;font-weight:800;font-size:16px;box-shadow:0 0 24px rgba(139,92,246,.55)}
.btn-primary:disabled{opacity:.6}
.btn-amber{width:100%;border:0;border-radius:12px;background:#a78bfa;color:#2e1065;padding:12px;font-weight:800;font-size:15px}
.btn-amber:disabled{opacity:.6}
.btn-gmail{width:100%;border:0;border-radius:12px;background:#fff;color:#1f2937;padding:12px;font-weight:700;font-size:15px;display:flex;align-items:center;justify-content:center;gap:8px}
.btn-gmail-big{padding:14px;font-weight:800}
.divider{display:flex;align-items:center;gap:12px;color:rgba(255,255,255,.5);font-size:11px}
.divider span{flex:1;height:1px;background:rgba(255,255,255,.15)}
.link-row{display:flex;justify-content:space-between;font-size:12px}
.linklike{background:none;border:0;color:#c4b5fd;text-decoration:underline;font-size:12px;padding:0}
.small-note{text-align:center;font-size:12px;color:rgba(255,255,255,.6)}
.small-note .linklike{font-weight:700}
.fineprint{text-align:center;font-size:11px;color:rgba(255,255,255,.4);margin:16px auto 0;max-width:100%;line-height:1.6}
.fineprint2{font-size:11px;color:rgba(255,255,255,.5);text-align:center;line-height:1.6}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.found-id{border-radius:12px;background:rgba(139,92,246,.22);border:1px solid rgba(196,181,253,.55);padding:16px;text-align:center}
.found-id .uid{font-size:22px;font-weight:800;font-family:ui-monospace,monospace;margin-top:4px}
.gmail-hero{text-align:center;padding:4px 0}
.gmail-hero .big{font-size:42px}
.gmail-hero p{font-size:13px;color:rgba(255,255,255,.75);margin-top:4px;line-height:1.6}
.desc{font-size:13px;color:rgba(255,255,255,.75);line-height:1.6}
.success-screen{animation:successFlash 1.1s ease forwards}
/* ---------- Inventory app ---------- */
/* ---------- App shell: sidebar layout (reference design) ---------- */
.app{display:flex;align-items:stretch;min-height:100dvh;background:linear-gradient(165deg,#ddd0fb 0%,#f0eafd 46%,#e2d6fc 100%)}
@media (prefers-color-scheme:dark){.app{background:linear-gradient(165deg,#120b24 0%,#17102b 55%,#140c28 100%)}}
.sidebar{display:none}
@media(min-width:640px){.sidebar{display:flex;flex-direction:column;width:76px;flex-shrink:0;position:sticky;top:0;height:100dvh;background:linear-gradient(180deg,#9d6bf5 0%,#7c3aed 58%,#5b21b6 100%);color:#fff;padding:20px 12px;z-index:30}}
@media(min-width:1024px){.sidebar{width:248px;padding:20px 16px}}
.sb-profile{display:flex;flex-direction:column;align-items:center;text-align:center}
@media(min-width:1024px){.sb-profile{align-items:flex-start;text-align:left}}
.sb-avatar{width:48px;height:48px;border-radius:9999px;background:#fff;color:#6d28d9;display:grid;place-items:center;font-weight:800;font-size:16px;border:2px solid rgba(255,255,255,.5);flex-shrink:0}
@media(min-width:1024px){.sb-avatar{width:56px;height:56px}}
.sb-who{display:none;margin-top:10px;min-width:0;width:100%}
@media(min-width:1024px){.sb-who{display:block}}
.sb-who .nm{font-weight:700;font-size:15px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.sb-who .em{font-size:11.5px;color:rgba(255,255,255,.65);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.sb-who .uid{font-size:11px;color:rgba(255,255,255,.5);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.sb-nav{margin-top:28px;display:flex;flex-direction:column;gap:6px}
.sb-btn{display:flex;align-items:center;gap:12px;border:0;border-radius:9999px;padding:10px 12px;font-size:14px;font-weight:600;background:transparent;color:rgba(255,255,255,.85);justify-content:center;width:100%;text-align:left;cursor:pointer;transition:background .2s ease,transform .2s ease,color .2s ease}
@media(min-width:1024px){.sb-btn{justify-content:flex-start;padding:10px 16px}}
.sb-btn:hover{background:rgba(255,255,255,.14);transform:translateX(2px)}
.sb-btn.on{background:#fff;color:#5b21b6;box-shadow:0 4px 14px rgba(0,0,0,.25)}
.sb-btn.cloud-on{background:#065f46;color:#d1fae5}
.sb-btn .ic{font-size:17px;line-height:1;flex-shrink:0}
.sb-btn .tx{display:none;flex:1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
@media(min-width:1024px){.sb-btn .tx{display:block}}
.sb-badge{display:none;background:#ef4444;color:#fff;font-size:11px;font-weight:700;border-radius:9999px;padding:1px 8px}
@media(min-width:1024px){.sb-badge{display:inline-block}}
.sb-actions{margin-top:20px;padding-top:16px;border-top:1px solid rgba(255,255,255,.15);display:flex;flex-direction:column;gap:6px}
.sb-bottom{margin-top:auto;padding-top:16px}
.maincol{flex:1;min-width:0;display:flex;flex-direction:column;padding-bottom:96px}
@media(min-width:640px){.maincol{padding-bottom:40px}}
.topbar{display:flex;align-items:center;gap:12px;background:linear-gradient(180deg,#8b5cf6,#6d28d9);color:#fff;padding:12px 16px;position:sticky;top:0;z-index:30}
@media(min-width:640px){.topbar{display:none}}
.topbar .who{flex:1;min-width:0}
.topbar .nm{font-size:13.5px;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;line-height:1.3}
.topbar .nm span{font-weight:400;color:rgba(255,255,255,.6);font-size:11px}
.topbar .em{font-size:11px;color:rgba(255,255,255,.6);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.pill-btn{flex-shrink:0;border:0;border-radius:9999px;background:rgba(255,255,255,.15);color:#fff;padding:6px 12px;font-size:12px;font-weight:600}
.pill-btn.light{background:#fff;color:#5b21b6;font-weight:700}
.head{padding:20px 16px 0;display:flex;flex-wrap:wrap;align-items:center;gap:12px;width:100%}
@media(min-width:640px){.head{padding:20px 24px 0}}
@media(min-width:1024px){.head{padding:20px 32px 0}}
.head .greet{margin-right:auto;min-width:170px}
.head h1{font-size:22px;font-weight:800;line-height:1.25;color:#4c1d95}
@media (prefers-color-scheme:dark){.head h1{color:var(--text)}}
.head .sub{font-size:12.5px;color:var(--dim);margin-top:1px}
.hsearch{position:relative;flex:1;min-width:190px;max-width:460px;order:3;width:100%}
@media(min-width:640px){.hsearch{order:0;width:auto}}
.hsearch .sic{position:absolute;left:14px;top:50%;transform:translateY(-50%);font-size:14px;color:var(--dim)}
.hsearch input{width:100%;border-radius:9999px;border:1px solid var(--border);background:var(--surface);box-shadow:0 8px 24px rgba(124,58,237,.12);padding:10px 16px 10px 38px;font-size:14.5px;color:var(--text);outline:none}
.hsearch input:focus{border-color:#7c3aed}
.add-btn{display:none}
@media(min-width:640px){.add-btn{display:inline-flex;flex-shrink:0;border:0;border-radius:9999px;background:linear-gradient(135deg,#8b5cf6,#6d28d9);color:#fff;padding:10px 16px;font-size:13.5px;font-weight:700;box-shadow:0 6px 16px rgba(124,58,237,.35);align-items:center;gap:6px;cursor:pointer}}
.bell-btn{position:relative;flex-shrink:0;width:40px;height:40px;border:0;border-radius:9999px;background:var(--surface);box-shadow:0 8px 24px rgba(124,58,237,.12);display:grid;place-items:center;font-size:16px;cursor:pointer;transition:transform .2s ease}
.bell-btn:hover{transform:translateY(-2px)}
.bell-btn .bdg{position:absolute;top:-4px;right:-4px;background:#ef4444;color:#fff;font-size:10px;font-weight:700;border-radius:9999px;min-width:17px;height:17px;display:grid;place-items:center;padding:0 3px}
.page{padding:0 16px;margin-top:16px;width:100%}
@media(min-width:640px){.page{padding:0 24px}}
@media(min-width:1024px){.page{padding:0 32px}}
.sec-title{font-weight:700;font-size:15px;color:#4c1d95}
@media (prefers-color-scheme:dark){.sec-title{color:var(--text)}}
.ov-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:10px}
@media(min-width:1280px){.ov-grid{grid-template-columns:repeat(4,1fr)}}
.ov-card{border-radius:24px;background:var(--surface);box-shadow:0 10px 30px rgba(124,58,237,.10);padding:16px;display:flex;align-items:center;gap:12px;border:1px solid transparent;text-align:left;width:100%;color:var(--text)}
.ov-card.warn{border-color:#fde68a}
.ov-ic{width:44px;height:44px;border-radius:16px;display:grid;place-items:center;font-size:20px;flex-shrink:0}
.ov-num{font-size:24px;font-weight:800;line-height:1}
.ov-cap{font-size:12px;color:var(--dim);margin-top:4px}
.mini-line{font-size:12.5px;color:var(--dim);margin-top:12px}
.mini-line b{color:var(--text)}
.chart-grid{display:grid;gap:16px;margin-top:16px}
@media(min-width:1024px){.chart-grid{grid-template-columns:2fr 3fr}}
.chart-card{border-radius:24px;background:var(--surface);box-shadow:0 10px 30px rgba(124,58,237,.10);padding:20px}
.chart-card h3{font-weight:700;font-size:14.5px;color:#4c1d95}
@media (prefers-color-scheme:dark){.chart-card h3{color:var(--text)}}
.donut-row{display:flex;align-items:center;gap:16px;margin-top:12px;flex-wrap:wrap}
.donut{width:132px;height:132px;border-radius:9999px;flex-shrink:0;display:grid;place-items:center}
.donut-hole{width:88px;height:88px;border-radius:9999px;background:var(--surface);display:grid;place-items:center;text-align:center}
.donut-hole .n{font-size:23px;font-weight:800;line-height:1}
.donut-hole .c{font-size:9.5px;color:var(--dim)}
.legend{flex:1;min-width:130px;display:flex;flex-direction:column;gap:6px;font-size:12.5px}
.legend .li{display:flex;align-items:center;gap:8px}
.legend .sw{width:12px;height:12px;border-radius:4px;flex-shrink:0}
.legend .lb{flex:1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.bar-row{display:flex;align-items:center;gap:12px;font-size:12.5px;margin-top:10px}
.bar-row .lb{width:96px;flex-shrink:0;color:var(--dim);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.bar-track{flex:1;height:13px;border-radius:9999px;background:var(--bg);overflow:hidden}
.bar-fill{height:100%;border-radius:9999px;background:#7c3aed}
.status-chips{display:flex;flex-wrap:wrap;gap:6px;margin-top:10px}
.status-chips span{font-size:11.5px;font-weight:600;padding:4px 10px;border-radius:9999px}
.recent-grid{display:grid;gap:12px;margin-top:10px}
@media(min-width:640px){.recent-grid{grid-template-columns:1fr 1fr}}
.bottomnav{position:fixed;bottom:0;left:0;right:0;z-index:40;background:var(--surface);border-top:1px solid var(--border);display:grid;grid-template-columns:repeat(5,1fr);padding-bottom:env(safe-area-inset-bottom)}
@media(min-width:640px){.bottomnav{display:none}}
.bottomnav button{position:relative;border:0;background:none;display:flex;flex-direction:column;align-items:center;gap:2px;padding:8px 0 7px;font-size:10.5px;font-weight:600;color:var(--dim);cursor:pointer}
.bottomnav button.on{color:#7c3aed}
.bottomnav .ic{font-size:19px;line-height:1}
.bottomnav .bdg{position:absolute;top:4px;right:22%;background:#ef4444;color:#fff;font-size:9px;font-weight:700;border-radius:9999px;min-width:15px;height:15px;display:grid;place-items:center;padding:0 3px}
.csv-m{display:inline-block}
@media(min-width:640px){.csv-m{display:none}}

.section{margin-top:2px}
.search-inp,.f-inp{width:100%;border-radius:8px;border:1px solid var(--border);background:var(--surface);padding:10px 12px;font-size:15px;color:var(--text);outline:none}
.search-inp:focus,.f-inp:focus{border-color:#7c3aed}
.chips{display:flex;gap:8px;overflow-x:auto;padding:10px 0 4px}
.chips button{flex-shrink:0;border-radius:9999px;padding:8px 14px;font-size:13px;font-weight:500;border:1px solid var(--border);background:var(--surface);color:var(--text);white-space:nowrap}
.chips button.on{background:#7c3aed;color:#fff;border-color:#7c3aed}
.filter-row{display:flex;gap:8px;margin-top:10px}
.filter-row select{flex:1;border-radius:8px;border:1px solid var(--border);background:var(--surface);padding:8px;font-size:13px;color:var(--text)}
.cat-summary{display:flex;flex-wrap:wrap;gap:6px;margin-top:10px}
.cat-summary span{font-size:11px;background:var(--surface);border:1px solid var(--border);border-radius:9999px;padding:4px 8px}
.list-wrap{margin-top:12px;display:flex;flex-direction:column;gap:10px}
.card{background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:16px;text-align:left;width:100%;color:var(--text)}
.card-top{display:flex;align-items:flex-start;gap:12px;background:none;border:0;width:100%;text-align:left;color:var(--text);padding:0}
.icon-tile{width:44px;height:44px;border-radius:12px;background:#f5f0ff;border:1px solid #e4dbfc;display:grid;place-items:center;font-size:22px;flex-shrink:0}
@media (prefers-color-scheme:dark){.icon-tile{background:#241543;border-color:#38225e}}
.card-main{flex:1;min-width:0}
.name-row{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.asset-name{font-weight:700;font-size:15px}
.status-pill{font-size:10px;font-weight:600;padding:2px 8px;border-radius:9999px}
.card-sub{font-size:12px;color:var(--dim);margin-top:2px}
.sn-chip{font-family:ui-monospace,monospace;font-size:12px;margin-top:4px;background:var(--bg);border-radius:6px;padding:4px 8px;display:inline-block;max-width:100%;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.meta-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:12px;font-size:11px}
.meta-grid .k{color:var(--dim)}
.meta-grid .v{font-weight:500;font-size:12px;margin-top:2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.wbadge{margin-top:10px;font-size:11px;font-weight:500;padding:6px 10px;border-radius:8px;border:1px solid;display:inline-block}
.wb-green{background:#d1fae5;color:#065f46;border-color:#a7f3d0}
.wb-amber{background:#fef3c7;color:#78350f;border-color:#fcd34d}
.wb-red{background:#fee2e2;color:#991b1b;border-color:#fecaca}
.wb-gray{background:#f3f4f6;color:#4b5563;border-color:#e5e7eb}
@media (prefers-color-scheme:dark){.wb-green{background:#064e3b;color:#a7f3d0;border-color:#065f46}.wb-amber{background:#451a03;color:#fcd34d;border-color:#92400e}.wb-red{background:#450a0a;color:#fca5a5;border-color:#7f1d1d}.wb-gray{background:#1f2937;color:#d1d5db;border-color:#374151}}
.card-actions{display:flex;gap:8px;margin-top:12px;padding-top:12px;border-top:1px solid var(--border)}
.card-actions button{border-radius:8px;font-weight:600;font-size:13px;padding:8px 12px;border:1px solid var(--border);background:var(--bg);color:var(--text)}
.card-actions .edit{flex:1;background:rgba(124,58,237,.1);color:#4c1d95;border-color:transparent}
@media (prefers-color-scheme:dark){.card-actions .edit{color:#5eead4}}
.card-actions .svc{flex:1}
.card-actions .del{background:#fef2f2;color:#b91c1c;border-color:#fee2e2}
@media (prefers-color-scheme:dark){.card-actions .del{background:#450a0a;color:#fca5a5;border-color:#7f1d1d}}
.empty{border-radius:16px;background:var(--surface);border:1px dashed var(--border);padding:32px;text-align:center}
.empty .big{font-size:48px}
.empty h3{font-weight:700;margin-top:12px;font-size:16px}
.empty p{font-size:13px;color:var(--dim);margin-top:4px;line-height:1.6}
.empty button{margin-top:16px;background:#7c3aed;color:#fff;border:0;border-radius:9999px;padding:10px 20px;font-weight:600;font-size:14px}
.alert-note{text-align:center;font-size:12px;color:#92400e;background:#fffbeb;border:1px solid #fde68a;border-radius:8px;padding:8px 12px}
@media (prefers-color-scheme:dark){.alert-note{background:#451a03;color:#fcd34d;border-color:#92400e}}
.fab{position:fixed;bottom:84px;right:16px;z-index:40;background:#7c3aed;color:#fff;border:0;border-radius:9999px;padding:14px 20px 14px 16px;box-shadow:0 10px 25px rgba(0,0,0,.3);font-weight:700;font-size:15px;display:flex;align-items:center;gap:6px}
.alert-card{display:flex;gap:12px;align-items:flex-start;width:100%;text-align:left}
.alert-card .ic{font-size:24px}
.recent-item{border-radius:12px;background:var(--surface);border:1px solid var(--border);padding:12px 14px;display:flex;justify-content:space-between;gap:12px}
.recent-item .t{font-weight:500;font-size:14px}
.recent-item .d{font-size:12px;color:var(--dim)}
.recent-item .c{font-weight:600;font-size:13px;flex-shrink:0}
.h2{font-weight:700;font-size:15px;padding-top:12px}
/* ---------- Modals ---------- */
.overlay{position:fixed;inset:0;z-index:50;background:rgba(0,0,0,.5);display:flex;align-items:flex-end;justify-content:center}
@media(min-width:640px){.overlay{align-items:center}}
.sheet{background:var(--surface);color:var(--text);width:100%;max-height:92vh;overflow-y:auto;border-radius:24px 24px 0 0;padding:20px}
@media(min-width:640px){.sheet{border-radius:24px;max-width:720px}}
@media(min-width:640px){.sheet.form-sheet{max-width:520px;margin-left:16px;margin-right:16px}}
.sheet-head{display:flex;align-items:center;justify-content:space-between;gap:12px}
.sheet-head h2{font-weight:700;font-size:18px}
.x-btn{width:36px;height:36px;border-radius:9999px;background:var(--bg);border:0;display:grid;place-items:center;font-size:16px;color:var(--text);flex-shrink:0}
.aform{margin-top:16px;display:flex;flex-direction:column;gap:14px}
.f-lbl{display:block;font-size:13px;font-weight:500;color:var(--dim);margin-bottom:4px}
.warr-box{border-radius:12px;background:#f5f0ff;border:1px solid #e4dbfc;padding:12px;display:flex;flex-direction:column;gap:12px}
@media (prefers-color-scheme:dark){.warr-box{background:#221543;border-color:#5b21b6}}
.warr-box .t{font-size:12px;font-weight:700;color:#5b21b6}
@media (prefers-color-scheme:dark){.warr-box .t{color:#5eead4}}
.warr-end{font-size:12px;color:#6d28d9}
@media (prefers-color-scheme:dark){.warr-end{color:#99f6e4}}
.form-err{font-size:13px;color:#dc2626;background:#fef2f2;border:1px solid #fee2e2;border-radius:8px;padding:8px 12px}
@media (prefers-color-scheme:dark){.form-err{background:#450a0a;border-color:#7f1d1d;color:#fca5a5}}
.btn-save{width:100%;background:#7c3aed;color:#fff;border:0;border-radius:12px;padding:14px;font-weight:700;font-size:15px}
.btn-save:disabled{opacity:.6}
.detail-head{display:flex;gap:12px}
.detail-head .icon-tile{width:48px;height:48px;font-size:26px}
.detail-head h2{font-weight:700;font-size:17px;line-height:1.3}
.detail-head p{font-size:12px;color:var(--dim)}
.warr-panel{margin-top:12px;border-radius:12px;border:1px solid;padding:12px}
.warr-panel .r1{display:flex;justify-content:space-between;font-size:13px;font-weight:600}
.warr-panel .r2{font-size:12px;margin-top:4px;opacity:.8}
.wbar{height:8px;background:rgba(0,0,0,.1);border-radius:9999px;margin-top:8px;overflow:hidden}
.wbar i{display:block;height:100%;border-radius:9999px}
.wp-green{background:#ecfdf5;border-color:#a7f3d0}.wp-amber{background:#fffbeb;border-color:#fde68a}.wp-red{background:#fef2f2;border-color:#fecaca}
@media (prefers-color-scheme:dark){.wp-green{background:#022c22}.wp-amber{background:#451a03}.wp-red{background:#450a0a}}
.dl{display:grid;grid-template-columns:1fr 1fr;gap:10px 16px;margin-top:16px;font-size:13px}
.dl dt{color:var(--dim);font-size:11px}
.dl dd{font-weight:500}
.dl .mono{font-family:ui-monospace,monospace;word-break:break-all}
.detail-actions{display:flex;gap:8px;margin-top:16px}
.detail-actions .edit{flex:1;background:#7c3aed;color:#fff;border:0;border-radius:8px;padding:10px;font-weight:600;font-size:13px}
.detail-actions .del{background:#fef2f2;color:#b91c1c;border:1px solid #fee2e2;border-radius:8px;padding:10px 16px;font-weight:600;font-size:13px}
@media (prefers-color-scheme:dark){.detail-actions .del{background:#450a0a;color:#fca5a5;border-color:#7f1d1d}}
.maint-item{display:flex;gap:12px;align-items:flex-start;border-radius:12px;border:1px solid var(--border);padding:10px 12px}
.maint-item .t{font-size:13px;font-weight:600}
.maint-item .d{font-size:12px;color:var(--dim)}
.maint-item .x{color:#ef4444;background:none;border:0;font-size:14px;padding:4px 8px}
.maint-form{margin-top:12px;border-radius:12px;background:var(--bg);border:1px solid var(--border);padding:12px;display:flex;flex-direction:column;gap:10px}
.maint-form .t{font-size:12px;font-weight:700}
.btn-teal-sm{width:100%;background:#7c3aed;color:#fff;border:0;border-radius:8px;padding:10px;font-weight:600;font-size:13px}
.confirm-overlay{position:fixed;inset:0;z-index:60;background:rgba(0,0,0,.6);display:grid;place-items:center;padding:0 16px}
.confirm-box{background:var(--surface);color:var(--text);border-radius:16px;padding:20px;width:100%;max-width:384px}
.confirm-box h3{font-weight:700;font-size:16px}
.confirm-box p{font-size:13px;color:var(--dim);margin-top:6px;line-height:1.6}
.confirm-box .row{display:flex;gap:8px;margin-top:16px}
.confirm-box .cancel{flex:1;border-radius:8px;border:1px solid var(--border);background:var(--surface);color:var(--text);padding:10px;font-weight:600;font-size:14px}
.confirm-box .yes{flex:1;border-radius:8px;border:0;background:#dc2626;color:#fff;padding:10px;font-weight:600;font-size:14px}
.loading-note{text-align:center;padding:40px 0;color:var(--dim)}
/* ---------- Online database (cloud sync) ---------- */
.cloud-btn{flex-shrink:0;border:0;border-radius:9999px;background:rgba(255,255,255,.15);color:#fff;padding:6px 12px;font-size:12px;font-weight:600}
.cloud-btn.on{background:#065f46;color:#d1fae5}
.cloud-login-row{text-align:center;margin:14px auto 0}
.cloud-login-row button{background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.2);color:#ddd6fe;border-radius:9999px;padding:8px 16px;font-size:12px;font-weight:700}
.cloud-login-row span{display:block;margin-top:6px;font-size:11px;color:rgba(255,255,255,.55)}
.sync-note{font-size:12px;border-radius:8px;padding:8px 12px;margin-top:10px;line-height:1.6}
.sync-ok{background:#ecfdf5;color:#065f46;border:1px solid #a7f3d0}
.sync-off{background:#fffbeb;color:#92400e;border:1px solid #fde68a}
.sync-err{background:#fef2f2;color:#991b1b;border:1px solid #fecaca}
@media (prefers-color-scheme:dark){.sync-ok{background:#022c22;color:#a7f3d0;border-color:#065f46}.sync-off{background:#451a03;color:#fcd34d;border-color:#92400e}.sync-err{background:#450a0a;color:#fca5a5;border-color:#7f1d1d}}
.sql-box{width:100%;border-radius:8px;border:1px solid var(--border);background:#0b1026;color:#a7f3d0;font-family:ui-monospace,monospace;font-size:11px;padding:10px;min-height:110px}
.steps{font-size:13px;line-height:1.7;color:var(--text);padding-left:18px}
.steps b{color:var(--text)}
.btn-cloud{width:100%;background:#065f46;color:#fff;border:0;border-radius:12px;padding:13px;font-weight:700;font-size:14px}
.btn-cloud:disabled{opacity:.6}
.btn-ghost{width:100%;background:var(--surface);color:var(--text);border:1px solid var(--border);border-radius:12px;padding:11px;font-weight:600;font-size:13px}
/* ---------- Hero card + dashboard animations ---------- */
@keyframes fadeUp{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:translateY(0)}}
@keyframes floaty{0%,100%{transform:translateY(0) rotate(-3deg)}50%{transform:translateY(-10px) rotate(4deg)}}
@keyframes growBar{from{width:0}}
@keyframes drawLine{to{stroke-dashoffset:0}}
@keyframes donutSweep{from{transform:rotate(-30deg) scale(.82);opacity:0}to{transform:rotate(0) scale(1);opacity:1}}
.page{animation:fadeUp .38s cubic-bezier(.22,.8,.32,1) both}
.hero{position:relative;overflow:hidden;border-radius:28px;padding:22px 20px;color:#fff;background:linear-gradient(120deg,#a78bfa 0%,#8b5cf6 45%,#7c3aed 100%);box-shadow:0 14px 34px rgba(124,58,237,.30);animation:fadeUp .45s cubic-bezier(.22,.8,.32,1) both}
@media (prefers-color-scheme:dark){.hero{background:linear-gradient(120deg,#5b21b6 0%,#6d28d9 55%,#4c1d95 100%)}}
.hero h2{font-size:21px;font-weight:800;line-height:1.25;position:relative;z-index:2}
@media(min-width:640px){.hero h2{font-size:25px}}
.hero p{font-size:13.5px;color:rgba(255,255,255,.88);margin-top:6px;line-height:1.55;position:relative;z-index:2;max-width:520px}
.hero-btn{position:relative;z-index:2;margin-top:14px;border:0;border-radius:9999px;background:#fff;color:#6d28d9;padding:11px 20px;font-weight:800;font-size:14px;box-shadow:0 8px 20px rgba(46,16,101,.35);cursor:pointer;transition:transform .2s ease}
.hero-btn:hover{transform:translateY(-2px)}
.hero-shapes{position:absolute;inset:0;pointer-events:none;z-index:1}
.hero-shapes .sh{position:absolute;animation:floaty 5.5s ease-in-out infinite}
.hero-shapes .blob{border-radius:9999px;background:rgba(255,255,255,.16)}
.ov-card,.chart-card,.card{transition:transform .22s ease,box-shadow .22s ease}
.ov-card:hover,.chart-card:hover{transform:translateY(-3px);box-shadow:0 16px 38px rgba(124,58,237,.18)}
.bar-fill{animation:growBar .9s cubic-bezier(.22,.8,.32,1) both}
.donut{animation:donutSweep .8s cubic-bezier(.22,.8,.32,1) both}
.line-draw{stroke-dasharray:1;stroke-dashoffset:1;animation:drawLine 1.15s .15s ease forwards}
.line-area{animation:fadeUp 1s .4s ease both}
@media (prefers-reduced-motion: reduce){
.page,.hero,.bar-fill,.donut,.line-area{animation:none!important}
.line-draw{animation:none!important;stroke-dashoffset:0!important}
.hero-shapes .sh{animation:none!important}
.ov-card,.chart-card,.card,.sb-btn,.bell-btn,.hero-btn{transition:none!important}
}
/* ---------- Bring-my-ID (cross-device) panel on the login screen ---------- */
.bring-box{width:100%;max-width:380px;margin:14px auto 0;border-radius:20px;border:1px dashed rgba(196,181,253,.55);background:rgba(139,92,246,.14);padding:14px 16px;text-align:left}
.bring-box .bt{font-size:13.5px;font-weight:800;color:#ede9fe}
.bring-box .bd{font-size:12px;color:rgba(237,233,254,.78);line-height:1.6;margin-top:4px}
.bring-box .row{display:flex;gap:8px;margin-top:10px}
.bring-box input{flex:1;min-width:0;border-radius:10px;border:1px solid rgba(255,255,255,.25);background:rgba(255,255,255,.1);padding:10px 12px;font-size:13.5px;color:#fff;outline:none}
.bring-box input::placeholder{color:rgba(255,255,255,.5)}
.bring-box input:focus{border-color:#a78bfa}
.bring-box .bb{flex-shrink:0;border:0;border-radius:10px;background:linear-gradient(135deg,#8b5cf6,#6d28d9);color:#fff;padding:10px 14px;font-weight:800;font-size:13px}
.bring-box .bb:disabled{opacity:.6}
.bring-note{font-size:12px;margin-top:8px;line-height:1.55}
.cp-note{border-radius:12px;background:rgba(139,92,246,.16);border:1px solid rgba(196,181,253,.4);padding:10px 12px;font-size:12px;line-height:1.6;color:rgba(237,233,254,.9)}
/* ---------- Responsive grids & full-page layout ---------- */
html,body{width:100%}
.night{min-height:100dvh}
@media(min-width:640px){.fab{bottom:24px}}
@media(min-width:768px){
.list-wrap{display:grid;grid-template-columns:1fr 1fr;align-items:start}
.list-wrap>p,.list-wrap>.h2,.list-wrap>.empty,.list-wrap>.alert-note{grid-column:1/-1}
}
@media(min-width:1280px){
.list-wrap{grid-template-columns:repeat(3,1fr)}
}

</style></head><body>
<div id="root"></div><div id="modalRoot"></div>
<script>window.__SEED__={"assets":[{"assetTag":"com-01","assignedTo":"Laxman","brand":"HP","category":"Computer","condition":"Good","createdAt":"2026-11-24T10:37:26.829Z","department":"IT","id":1,"location":"Area Office, Chandpur","model":"HP Prodesk 400","name":"HP Prodesk 400","notes":"","purchaseDate":"2026-11-02","purchasePrice":95000,"serialNumber":"4CE02536","status":"In Stock","vendor":"Star Tech","warrantyDaysLeft":1072,"warrantyEndDate":"2029-11-02","warrantyMonths":36,"warrantyStatus":"Active"}],"logs":[]};window.__CLOUD__={"projectId":"inventory-management-75f2d"};</script>
<script>

var SEED = window.__SEED__ || { assets: [], logs: [] };
var CATS = [["All","📦"],["Computer","🖥️"],["Laptop","💻"],["Printer","🖨️"],["Monitor","🖥️"],["Scanner","📠"],["UPS","🔋"],["Network","🌐"],["Projector","📽️"],["Other","🧩"]];
var CATI = { Computer: "🖥️", Laptop: "💻", Printer: "🖨️", Monitor: "🖥️", Scanner: "📠", UPS: "🔋", Network: "🌐", Projector: "📽️", Other: "🧩" };
var STAT = { "In Use": ["#065f46","#d1fae5"], "In Stock": ["#1e40af","#dbeafe"], "Under Repair": ["#92400e","#fef3c7"], "Retired": ["#374151","#e5e7eb"], "Damaged": ["#991b1b","#fee2e2"] };
var MTYPES = ["Service","Repair","Upgrade","Inspection","Warranty Claim","Other"];
function $(id){ return document.getElementById(id); }
function esc(s){ return String(s == null ? "" : s).replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;"); }
function load(k, d){ try { var v = localStorage.getItem(k); return v ? JSON.parse(v) : d; } catch(e){ return d; } }
function store(k, v){ try { localStorage.setItem(k, JSON.stringify(v)); } catch(e){} }
var users = load("inv2_users", []);
var assets = load("inv2_assets", null);
var logs = load("inv2_logs", null);
if (!assets) { assets = SEED.assets || []; store("inv2_assets", assets); }
if (!logs) { logs = SEED.logs || []; store("inv2_logs", logs); }
var cur = ""; try { cur = localStorage.getItem("inv2_cur") || ""; } catch(e){}
function saveAll(){ store("inv2_users", users); store("inv2_assets", assets); store("inv2_logs", logs); try { localStorage.setItem("inv2_cur", cur); } catch(e){} scheduleCloudPush(); }
/* ---------------- Online database (Firebase Firestore cloud sync) ----------------
   Data lives in Cloud Firestore collection "inventory_store" (documents
   "users", "assets", "logs"), so the same file opened from any device or
   domain reads and writes the SAME cloud data after a one-time connect.
   The config is only the Firebase Project ID (e.g. inventory-app-psd-rudra)
   and can be baked into the file (window.__CLOUD__ = { projectId }) before
   uploading to GitHub — then every visitor connects automatically — or
   entered once per browser in the Online Database settings. No SDK and no
   API-key auth: plain Firestore REST. The Firebase account password is
   NEVER needed or entered here. */
/* Default: the owner's real Firebase project, created under
   psd.rudra@gmail.com — "Inventory Management", inventory-management-75f2d.
   Files downloaded from the app carry this ID baked in; it is also the
   fallback here so the file always opens already linked to that project. */
var DEFAULT_PROJECT_ID = "inventory-management-75f2d";
var bakedCloud = window.__CLOUD__ || { projectId: "" };
if (!bakedCloud.projectId) bakedCloud = { projectId: DEFAULT_PROJECT_ID };
var cloudCfg = load("inv2_cloud", null);
/* Discard any legacy URL/key-shaped cloud config from the old backend. */
if (cloudCfg && !cloudCfg.projectId) cloudCfg = null;
/* A stored config the user deliberately set in this panel — for the baked
   project or a different one, connected or disconnected — is respected.
   The baked-in default project is used only when this browser has no
   stored cloud config yet. */
if (!cloudCfg) cloudCfg = { projectId: bakedCloud.projectId, enabled: true };
var syncState = cloudCfg.enabled ? "idle" : "off"; /* idle | syncing | ok | err | off | locked | nocrypto */
var cloudTimer = null, cloudPushing = false, cloudDirty = false;
function cloudOn(){ return !!(cloudCfg.enabled && cloudCfg.projectId); }
function cloudBase(){ return "https://firestore.googleapis.com/v1/projects/" + encodeURIComponent(cloudCfg.projectId) + "/databases/(default)/documents/inventory_store"; }
function cloudHeaders(){ return { "Content-Type": "application/json" }; }
function renderSync(){
  var label = "☁️ Local only", cls = "cloud-btn", note = "";
  if (cloudOn()){
    if (syncState === "syncing"){ label = "☁️ Syncing…"; note = "Syncing with the online database…"; }
    else if (syncState === "locked"){ label = "☁️ Locked 🔒"; note = "Online database is encrypted — open ☁️ Online Database and enter your Cloud Password on this device to unlock sync."; }
    else if (syncState === "nocrypto"){ label = "☁️ Needs HTTPS"; note = "Encryption is not available in this context, so nothing was uploaded. Open this file over HTTPS (GitHub Pages is HTTPS), localhost, or as a local file in a modern browser to sync."; }
    else if (syncState === "err"){ label = "☁️ Sync error"; note = "Could not reach the online database — changes are saved on this device and will sync when the connection works."; }
    else { label = "☁️ Online DB ✓"; cls = "cloud-btn on"; note = "Online database connected & encrypted — your data is available from every device."; }
  } else { note = "Local only — data stays in this browser. Connect the online database to get it from everywhere."; }
  var b = $("cloudBtn"); if (b){ var tx = $("cloudTx"); if (tx){ tx.textContent = label.replace("☁️ ", ""); b.className = "sb-btn" + (cls === "cloud-btn on" ? " cloud-on" : ""); } else { b.textContent = label; b.className = cls; } }
  var n = $("cloudLoginNote"); if (n) n.textContent = note;
  var s = $("cloudSyncNote"); if (s){ s.textContent = note; s.className = "sync-note " + (cloudOn() ? (syncState === "err" ? "sync-err" : (syncState === "ok" || syncState === "idle") ? "sync-ok" : "sync-off") : "sync-off"); }
}
function cloudPullOne(id){
  return fetch(cloudBase() + "/" + encodeURIComponent(id), { headers: cloudHeaders() }).then(function(r){
    if (r.status === 404) return null;
    if (!r.ok) throw new Error("HTTP " + r.status);
    return r.json();
  }).then(function(doc){
    if (!doc || !doc.fields || !doc.fields.data || typeof doc.fields.data.stringValue !== "string") return null;
    var env;
    try { env = JSON.parse(doc.fields.data.stringValue); } catch(e){ throw new Error("plain"); }
    return decryptData(env);
  });
}
function cloudPull(){
  if (!cloudOn()) return Promise.resolve(false);
  syncState = "syncing"; renderSync();
  var ids = ["users", "assets", "logs"];
  var results = {};
  var chain = Promise.resolve();
  ids.forEach(function(id){
    chain = chain.then(function(){
      return cloudPullOne(id).then(function(data){ results[id] = data; });
    });
  });
  return chain.then(function(){
    var got = false;
    if (Array.isArray(results.users)){ users = results.users; got = true; }
    if (Array.isArray(results.assets)){ assets = results.assets; got = true; }
    if (Array.isArray(results.logs)){ logs = results.logs; got = true; }
    return migrateUsers().then(function(){
      store("inv2_users", users); store("inv2_assets", assets); store("inv2_logs", logs);
      syncState = "ok"; renderSync();
      return got;
    });
  }).catch(function(e){
    syncState = (e && (e.message === "locked" || e.message === "plain" || e.name === "OperationError")) ? "locked" : "err";
    renderSync();
    return false;
  });
}
function cloudPushOne(id, data){
  return encryptData(data).then(function(env){
    /* Firestore rejects deeply nested maps, so the encrypted envelope is
       stored as a JSON string in a stringValue field named "data". */
    var body = { fields: { data: { stringValue: JSON.stringify(env) }, updated_at: { timestampValue: new Date().toISOString() } } };
    var url = cloudBase() + "/" + encodeURIComponent(id) + "?updateMask.fieldPaths=data&updateMask.fieldPaths=updated_at";
    return fetch(url, { method: "PATCH", headers: cloudHeaders(), body: JSON.stringify(body) });
  }).then(function(r){ if (!r.ok) throw new Error("HTTP " + r.status); });
}
function cloudPushAll(){
  if (!cloudOn()) return Promise.resolve(false);
  if (cloudOn() && !cloudPass){ syncState = "locked"; renderSync(); return Promise.resolve(false); }
  if (cloudPushing){ cloudDirty = true; return Promise.resolve(false); }
  cloudPushing = true; syncState = "syncing"; renderSync();
  return migrateUsers().then(function(){ return cloudPushOne("users", users); }).then(function(){ return cloudPushOne("assets", assets); }).then(function(){ return cloudPushOne("logs", logs); }).then(function(){
    cloudPushing = false; syncState = "ok"; renderSync();
    if (cloudDirty){ cloudDirty = false; return cloudPushAll(); }
    return true;
  }).catch(function(e){ cloudPushing = false; syncState = (e && e.message === "no-crypto") ? "nocrypto" : (e && e.message === "locked") ? "locked" : "err"; renderSync(); return false; });
}
function scheduleCloudPush(){ if (!cloudOn()) return; if (cloudTimer) clearTimeout(cloudTimer); cloudTimer = setTimeout(function(){ cloudPushAll(); }, 700); }
/* ---- Password hashing + end-to-end encryption of cloud data ----
   Passwords are NEVER stored or synced in plaintext: they are SHA-256
   hashed on this device first. And before anything is uploaded, the whole
   dataset is AES-GCM encrypted with a key derived (PBKDF2) from a Cloud
   Password the user sets in the Online Database settings and enters once
   per device. Firestore therefore only ever holds ciphertext plus
   password hashes — reading the database (or this file) reveals neither the
   inventory data nor any password. */
var cloudPass = ""; try { cloudPass = localStorage.getItem("inv2_cloudpass") || ""; } catch(e){}
function setCloudPass(p){ cloudPass = p || ""; try { if (cloudPass) localStorage.setItem("inv2_cloudpass", cloudPass); else localStorage.removeItem("inv2_cloudpass"); } catch(e){} }
function b64enc(buf){ var bytes = new Uint8Array(buf); var s = ""; for (var i = 0; i < bytes.length; i += 8192){ s += String.fromCharCode.apply(null, bytes.subarray(i, i + 8192)); } return btoa(s); }
function b64dec(s){ var bin = atob(s); var bytes = new Uint8Array(bin.length); for (var i = 0; i < bin.length; i++) bytes[i] = bin.charCodeAt(i); return bytes; }
function hashPw(pw){
  var s = "inv-cloud::" + pw;
  if (window.crypto && crypto.subtle && crypto.subtle.digest){
    return crypto.subtle.digest("SHA-256", new TextEncoder().encode(s)).then(function(buf){ return "sha256:" + b64enc(buf); });
  }
  var h1 = 0xdeadbeef, h2 = 0x41c6ce57;
  for (var i = 0; i < s.length; i++){ var ch = s.charCodeAt(i); h1 = Math.imul(h1 ^ ch, 2654435761); h2 = Math.imul(h2 ^ ch, 1597334677); }
  h1 = Math.imul(h1 ^ (h1 >>> 16), 2246822507) ^ Math.imul(h2 ^ (h2 >>> 13), 3266489909);
  h2 = Math.imul(h2 ^ (h2 >>> 16), 2246822507) ^ Math.imul(h1 ^ (h1 >>> 13), 3266489909);
  return Promise.resolve("cyrb:" + (h2 >>> 0).toString(16) + (h1 >>> 0).toString(16));
}
function migrateUsers(){
  var chain = Promise.resolve();
  users.forEach(function(u){
    if (u.password){
      var plain = u.password; delete u.password;
      if (!u.passwordHash){ chain = chain.then(function(){ return hashPw(plain).then(function(h){ u.passwordHash = h; }); }); }
    }
  });
  return chain.then(function(){ store("inv2_users", users); });
}
function deriveKey(salt){
  return crypto.subtle.importKey("raw", new TextEncoder().encode(cloudPass), "PBKDF2", false, ["deriveKey"]).then(function(base){
    return crypto.subtle.deriveKey({ name: "PBKDF2", salt: salt, iterations: 100000, hash: "SHA-256" }, base, { name: "AES-GCM", length: 256 }, false, ["encrypt", "decrypt"]);
  });
}
function encryptData(data){
  /* Fail closed: without a Cloud Password or without WebCrypto (the file
     must be opened over HTTPS, localhost, or as a local file in a modern
     browser), NOTHING is uploaded — never plaintext. */
  if (!cloudPass) return Promise.reject(new Error("locked"));
  if (!window.crypto || !crypto.subtle || !crypto.subtle.encrypt) return Promise.reject(new Error("no-crypto"));
  var salt = crypto.getRandomValues(new Uint8Array(16));
  var iv = crypto.getRandomValues(new Uint8Array(12));
  return deriveKey(salt).then(function(key){
    return crypto.subtle.encrypt({ name: "AES-GCM", iv: iv }, key, new TextEncoder().encode(JSON.stringify(data)));
  }).then(function(ct){ return { enc: 1, salt: b64enc(salt), iv: b64enc(iv), ct: b64enc(ct) }; });
}
function decryptData(env){
  /* Fail closed on read too: unencrypted cloud rows are refused, so data
     can never silently flow in plaintext form either. */
  if (!env || env.enc !== 1) return Promise.reject(new Error("plain"));
  if (!cloudPass || !window.crypto || !crypto.subtle) return Promise.reject(new Error("locked"));
  return deriveKey(b64dec(env.salt)).then(function(key){
    return crypto.subtle.decrypt({ name: "AES-GCM", iv: b64dec(env.iv) }, key, b64dec(env.ct));
  }).then(function(buf){ return JSON.parse(new TextDecoder().decode(buf)); });
}
function nextId(arr){ var m = 0; for (var i = 0; i < arr.length; i++) if (arr[i].id > m) m = arr[i].id; return m + 1; }
function todayStr(){ return new Date().toISOString().slice(0,10); }
function fmtDate(s){ if (!s) return "—"; var d = new Date(s + "T00:00:00"); if (isNaN(d.getTime())) return s; return d.toLocaleDateString("en-US", { day: "numeric", month: "short", year: "numeric" }); }
function fmtMoney(n){ if (n == null || n === "") return "—"; return "৳" + Number(n).toLocaleString("en-IN"); }
function addMonths(ds, m){ var d = new Date(ds + "T00:00:00"); if (isNaN(d.getTime())) return ds; d.setMonth(d.getMonth() + m); return d.toISOString().slice(0,10); }
function winfo(a){ var end = addMonths(a.purchaseDate, Number(a.warrantyMonths) || 0); var t = new Date(); t.setHours(0,0,0,0); var ed = new Date(end + "T00:00:00"); var days = Math.round((ed.getTime() - t.getTime()) / 86400000); var st = "Active"; if (!a.warrantyMonths || Number(a.warrantyMonths) <= 0) st = "No Warranty"; else if (days < 0) st = "Expired"; else if (days <= 30) st = "Expiring Soon"; return { end: end, days: days, status: st }; }
function wbadge(a){ var w = winfo(a); if (w.status === "Active") return { label: "Warranty Active • " + w.days + " days left", cls: "wb-green" }; if (w.status === "Expiring Soon") return { label: "⚠ Expires in " + w.days + " days", cls: "wb-amber" }; if (w.status === "Expired") return { label: "Warranty Expired • " + Math.abs(w.days) + " days ago", cls: "wb-red" }; return { label: "No Warranty", cls: "wb-gray" }; }
function findUser(idOrEmail){ var k = String(idOrEmail || "").trim().toLowerCase(); for (var i = 0; i < users.length; i++) if (users[i].userId === k || users[i].email === k) return users[i]; return null; }
function currentUser(){ for (var i = 0; i < users.length; i++) if (users[i].userId === cur) return users[i]; return null; }

/* ---------------- Lantern login ---------------- */
var loginMode = "login", loginLit = false, loginMsg = "", loginErr = "", foundId = "";
var bringMsg = "", bringErr = "", bringBusy = false;
function starsHTML(){ var h = ""; for (var i = 0; i < 36; i++){ var s = (i % 3) + 1; h += '<span style="width:' + s + 'px;height:' + s + 'px;left:' + ((i * 27) % 100) + '%;top:' + ((i * 13) % 55) + '%;opacity:' + (0.35 + (i % 5) * 0.12) + '"></span>'; } return h; }
function lanternHTML(delay, size){ var sh = 28 + size * 0.4; return '<div class="lantern-wrap" style="animation-delay:' + delay + '"><div class="lan-string" style="height:' + sh + 'px"></div><div class="lan-cap"></div><div class="lantern-body" style="width:' + size + 'px;height:' + Math.round(size * 1.18) + 'px"><span class="mark">✦</span><div class="glowring"></div></div><div class="lan-cap"></div><div class="lan-tassels"><i></i><i></i><i></i></div></div>'; }
function embersHTML(){ var h = ""; for (var i = 0; i < 18; i++){ var s = 5 + (i % 4); h += '<span class="ember" style="width:' + s + 'px;height:' + s + 'px;left:' + (8 + (i * 5) % 84) + '%;bottom:0;animation-duration:' + (2.2 + (i % 5) * 0.5) + 's;animation-delay:' + (i * 0.12) + 's"></span>'; } return h; }
function tabBtn(m, label){ return '<button onclick="setMode(\'' + m + '\')" class="' + (loginMode === m ? "on" : "") + '">' + label + '</button>'; }
function showLogin(){
  var h = '<div class="night' + (loginLit ? " lit success-screen" : "") + '"><div class="night-bg"></div><div class="stars">' + starsHTML() + '</div>';
  if (loginLit) h += '<div class="embers">' + embersHTML() + '</div>';
  h += '<div class="night-inner"><div class="lantern-row">' + lanternHTML("0s", 34) + lanternHTML("0.7s", 44) + lanternHTML("0.3s", 54) + lanternHTML("1s", 44) + lanternHTML("0.5s", 34) + '</div>';
  h += '<div class="login-title"><h1>🏮 Inventory Management</h1><p>A secure login by lantern light — it lights up the moment you sign in</p></div>';
  h += '<div class="glass"><div class="tabs">' + tabBtn("login", "🔑 Log In") + tabBtn("register", "✨ Create ID") + tabBtn("gmail", "Gmail") + tabBtn("forgotId", "Forgot ID") + tabBtn("forgotPass", "Forgot Pass") + '</div>';
  if (loginMsg) h += '<div class="msg-ok">' + esc(loginMsg) + '</div>';
  if (loginErr) h += '<div class="msg-err">' + esc(loginErr) + '</div>';
  if (loginMode === "login"){
    h += '<form class="lform" onsubmit="return doLogin(event)"><div><label class="lbl" for="li-id">USER ID / GMAIL</label><input class="inp" id="li-id" placeholder="Your User ID or Gmail" autocomplete="username"></div>';
    h += '<div><label class="lbl" for="li-pw">PASSWORD</label><div class="pw-wrap"><input class="inp" id="li-pw" type="password" placeholder="••••••••" autocomplete="current-password"><button type="button" class="pw-toggle" onclick="togglePw()">Show</button></div></div>';
    h += '<button class="btn-primary" type="submit">🏮 Log In — Light It Up</button>';
    h += '<div class="divider"><span></span>or<span></span></div>';
    h += '<button type="button" class="btn-gmail" onclick="setMode(\'gmail\')"><b><span style="color:#4285F4">G</span><span style="color:#EA4335">m</span><span style="color:#FBBC05">a</span><span style="color:#4285F4">i</span><span style="color:#34A853">l</span></b> — Log In Directly</button>';
    h += '<div class="link-row"><button type="button" class="linklike" onclick="setMode(\'forgotId\')">Forgot User ID?</button><button type="button" class="linklike" onclick="setMode(\'forgotPass\')">Forgot password?</button></div>';
    h += "<p class=small-note>Don't have an account? <button type=button class=linklike onclick=\"setMode('register')\">Create a New ID →</button></p></form>";
  } else if (loginMode === "register"){
    h += '<form class="lform" onsubmit="return doRegister(event)">';
    h += '<div><label class="lbl" for="rg-name">Your name *</label><input class="inp" id="rg-name" placeholder="e.g. Rudra"></div>';
    h += '<div><label class="lbl" for="rg-id">New USER ID * (3+ characters)</label><input class="inp" id="rg-id" placeholder="e.g. rudra01" autocomplete="username"></div>';
    h += '<div><label class="lbl" for="rg-email">GMAIL / EMAIL *</label><input class="inp" id="rg-email" type="email" placeholder="you@gmail.com"></div>';
    h += '<div class="grid2"><div><label class="lbl" for="rg-pw">Password *</label><input class="inp" id="rg-pw" type="password" placeholder="At least 6 characters" autocomplete="new-password"></div><div><label class="lbl" for="rg-pw2">Password again *</label><input class="inp" id="rg-pw2" type="password" placeholder="Same password" autocomplete="new-password"></div></div>';
    h += '<div class="cp-note">☁️ <b>One ID, every device:</b> create a <b>Cloud Password</b> below and your new ID is saved to the online database automatically — the same User ID + password will then work on any phone or computer, anywhere. On each new device, enter this <b>same Cloud Password once</b> in the “Already have an ID from another device?” box on the Log In tab. It is <b>NOT</b> your login password and <b>NOT</b> your Gmail/Firebase password — and do not forget it: without it, the encrypted online data cannot be opened.</div>';
    h += '<div class="grid2"><div><label class="lbl" for="rg-cp">Cloud Password *</label><input class="inp" id="rg-cp" type="password" placeholder="At least 6 characters" autocomplete="new-password"></div><div><label class="lbl" for="rg-cp2">Cloud Password again *</label><input class="inp" id="rg-cp2" type="password" placeholder="Same Cloud Password" autocomplete="new-password"></div></div>';
    h += '<button class="btn-primary" type="submit">✨ Create ID — works on every device</button></form>';
  } else if (loginMode === "gmail"){
    h += '<form class="lform" onsubmit="return doGmail(event)"><div class="gmail-hero"><div class="big">📧</div><p>Just enter your Gmail address and you will be logged in directly.<br>If it is a new Gmail, an ID will be created automatically — no password needed.</p></div>';
    h += '<div><label class="lbl" for="gm-email">GMAIL ADDRESS *</label><input class="inp" id="gm-email" type="email" placeholder="you@gmail.com"></div>';
    h += '<div><label class="lbl" for="gm-name">Name (for a new account)</label><input class="inp" id="gm-name" placeholder="Your name"></div>';
    h += '<button class="btn-gmail btn-gmail-big" type="submit">🔴 Log in with Gmail</button>';
    h += '<p class="fineprint2">To use real Google OAuth on your own domain, create a Client ID in Google Cloud Console and connect it to this Gmail button.</p></form>';
  } else if (loginMode === "forgotId"){
    h += '<form class="lform" onsubmit="return doFindId(event)"><p class="desc">Forgot your User ID? Enter your account Gmail/Email and we will show you your User ID.</p>';
    h += '<div><label class="lbl" for="fi-email">GMAIL / EMAIL</label><input class="inp" id="fi-email" type="email" placeholder="you@gmail.com"></div>';
    h += '<button class="btn-amber" type="submit">🔍 Find my User ID</button>';
    if (foundId) h += '<div class="found-id"><p style="font-size:12px;color:#ddd6fe">Your User ID is</p><p class="uid">' + esc(foundId) + '</p><button type="button" class="linklike" style="margin-top:8px" onclick="useFoundId()">Log in with this ID →</button></div>';
    h += '</form>';
  } else if (loginMode === "forgotPass"){
    h += '<form class="lform" onsubmit="return doReset(event)"><p class="desc">Forgot your password? If your User ID and Email match, you can set a new password.</p>';
    h += '<div><label class="lbl" for="fp-id">USER ID</label><input class="inp" id="fp-id" placeholder="Your User ID"></div>';
    h += '<div><label class="lbl" for="fp-email">GMAIL / EMAIL</label><input class="inp" id="fp-email" type="email" placeholder="you@gmail.com"></div>';
    h += '<div><label class="lbl" for="fp-pw">New password (At least 6 characters)</label><input class="inp" id="fp-pw" type="password" placeholder="New password" autocomplete="new-password"></div>';
    h += '<button class="btn-amber" type="submit">🔑 Reset password</button></form>';
  }
  h += '</div>';
  if (loginMode === "login"){
    h += '<div class="bring-box"><p class="bt">📱 Already have an ID from another device?</p><p class="bd">You created your ID on another phone or computer? Enter the <b>Cloud Password</b> you set when you created it — your ID and all your data will come to this device, and then the same User ID + password logs you in here. One time only on this device.</p><div class="row"><input id="br-cp" type="password" placeholder="Your Cloud Password" autocomplete="off" aria-label="Cloud Password"><button type="button" class="bb" id="br-btn" onclick="doBringId()"' + (bringBusy ? " disabled" : "") + '>' + (bringBusy ? "Bringing…" : "☁️ Bring my ID") + '</button></div>';
    if (bringMsg) h += '<p class="bring-note" style="color:#bbf7d0">' + esc(bringMsg) + '</p>';
    if (bringErr) h += '<p class="bring-note" style="color:#fecaca">' + esc(bringErr) + '</p>';
    h += '</div>';
  }
  h += '<div class="cloud-login-row"><button type="button" onclick="openCloud()">☁️ Online Database — Get Your Data From Everywhere</button><span id="cloudLoginNote"></span></div><p class="fineprint">🏮 The lantern system: when your login succeeds, all the lanterns flare up bright together — that is the sign you have entered successfully.</p></div></div>';
  setTimeout(renderSync, 0);
  $("root").innerHTML = h;
}
function setMode(m){ loginMode = m; loginErr = ""; foundId = ""; showLogin(); }
function togglePw(){ var p = $("li-pw"); if (p) p.type = p.type === "password" ? "text" : "password"; }
function celebrate(user, msg){ loginLit = true; loginMsg = msg; loginErr = ""; showLogin(); setTimeout(function(){ cur = user.userId; saveAll(); loginLit = false; loginMsg = ""; if (cloudOn()){ cloudPull().then(function(){ showApp(); }); } else { showApp(); } }, 1100); }
function attemptLogin(u, pw){ hashPw(pw).then(function(h){ var ok = u.passwordHash ? (h === u.passwordHash) : (pw === u.password); if (!ok){ loginErr = "Wrong password — please try again or use Forgot Password"; showLogin(); return; } if (!u.passwordHash){ u.passwordHash = h; delete u.password; saveAll(); } celebrate(u, "✨ Welcome, " + u.displayName + "! The lantern has lit up 🏮"); }); }
function doLogin(e){ e.preventDefault(); var id = $("li-id").value.trim(); var pw = $("li-pw").value; if (!id){ loginErr = "Enter your User ID"; showLogin(); return false; } if (!pw){ loginErr = "Enter your password"; showLogin(); return false; } var u = findUser(id);
  if (u){ if (u.provider === "gmail" && !u.passwordHash && !u.password){ loginErr = "This account was created with Gmail — please log in with the Gmail button"; showLogin(); return false; } attemptLogin(u, pw); return false; }
  /* Not on this device — the account may live in the online database. If
     this device already knows the Cloud Password, pull and retry instead
     of just erroring; otherwise point at the one-step Bring-my-ID box. */
  if (cloudOn() && cloudPass){
    loginErr = ""; loginMsg = "☁️ Not on this device — checking the online database for your ID…"; showLogin();
    cloudPull().then(function(){
      loginMsg = "";
      var u2 = findUser(id);
      if (u2){ attemptLogin(u2, pw); return; }
      if (syncState === "locked"){ loginErr = "Your online data is locked — the Cloud Password saved on this device does not match the one used to protect it. Enter the correct one in 'Already have an ID from another device?' below."; }
      else { loginErr = "User ID not found — it is not on this device and not in the online database. Check the ID, or create a new ID."; }
      showLogin();
    });
    return false;
  }
  loginErr = "User ID not found on this device. If you created this ID on another phone or computer, use 'Already have an ID from another device?' below — enter your Cloud Password once and this same ID will work here too. Otherwise, create a new ID.";
  showLogin(); return false;
}
function doBringId(){
  var cpEl = $("br-cp"); var cp = cpEl ? cpEl.value : "";
  if (!cp){ bringErr = "Enter your Cloud Password first — the one you set when you created your ID."; bringMsg = ""; showLogin(); return; }
  bringBusy = true; bringErr = ""; bringMsg = "☁️ Connecting to the online database…"; showLogin();
  setCloudPass(cp);
  if (!cloudCfg.projectId) cloudCfg.projectId = DEFAULT_PROJECT_ID;
  cloudCfg.enabled = true; store("inv2_cloud", cloudCfg);
  cloudPull().then(function(got){
    bringBusy = false;
    if (syncState === "locked"){ bringErr = "That Cloud Password could not open the online data — it must be exactly the Cloud Password you set when you created your ID."; bringMsg = ""; showLogin(); return; }
    if (syncState === "err"){ bringErr = "Could not reach the online database — check your internet connection and try again."; bringMsg = ""; showLogin(); return; }
    if (!got || !users.length){ bringErr = "No accounts were found in the online database with this Cloud Password yet. Create your ID on your first device with a Cloud Password — or check that this is the same Cloud Password."; bringMsg = ""; showLogin(); return; }
    bringErr = ""; bringMsg = "✅ Done! Your ID and data are now on this device — log in above with your usual User ID + password. You won't need to do this again on this device.";
    showLogin();
  });
}
function doRegister(e){ e.preventDefault(); var n = $("rg-name").value.trim(); var id = $("rg-id").value.trim().toLowerCase(); var em = $("rg-email").value.trim().toLowerCase(); var pw = $("rg-pw").value; var pw2 = $("rg-pw2").value; var cpEl = $("rg-cp"), cp2El = $("rg-cp2"); var cp = cpEl ? cpEl.value : ""; var cp2 = cp2El ? cp2El.value : ""; if (!n || !id || !em || pw.length < 6){ loginErr = "Fill in all fields — password must be at least 6 characters"; showLogin(); return false; } if (!/^[a-zA-Z0-9_.-]+$/.test(id) || id.length < 3){ loginErr = "Use only letters, numbers, _ . - in the User ID (3+ characters)"; showLogin(); return false; } if (pw !== pw2){ loginErr = "The two passwords do not match"; showLogin(); return false; } if (cp.length < 6){ loginErr = "Set a Cloud Password of at least 6 characters — it is what carries your ID to your other devices"; showLogin(); return false; } if (cp !== cp2){ loginErr = "The two Cloud Passwords do not match"; showLogin(); return false; }
  /* Save the account to the online database right away, so this one ID
     works on every device. First pull with the new Cloud Password: if
     online data already exists under a DIFFERENT Cloud Password, stop
     instead of overwriting it; if the ID already exists online, point
     the user at Bring-my-ID instead of creating a duplicate. */
  setCloudPass(cp);
  if (!cloudCfg.projectId) cloudCfg.projectId = DEFAULT_PROJECT_ID;
  cloudCfg.enabled = true; store("inv2_cloud", cloudCfg);
  loginErr = ""; loginMsg = "☁️ Creating your ID and saving it online…"; showLogin();
  cloudPull().then(function(){
    loginMsg = "";
    if (syncState === "locked"){ loginErr = "There is already online data protected by a different Cloud Password. If that data is yours, go to the Log In tab and use 'Already have an ID from another device?' with the correct Cloud Password."; showLogin(); return; }
    if (findUser(id) || findUser(em)){ loginErr = "This User ID or Email already exists — if it is yours, log in, or use 'Already have an ID from another device?' on the Log In tab"; showLogin(); return; }
    hashPw(pw).then(function(h){ var u = { userId: id, email: em, displayName: n, passwordHash: h, provider: "password" }; users.push(u); saveAll();
      cloudPushAll().then(function(ok){
        celebrate(u, ok ? "🎉 ID created & saved online! Welcome, " + n + " — User ID: " + id + ". This same ID now works on every device with your Cloud Password." : "🎉 ID created! Welcome, " + n + " — User ID: " + id + ". (Online save did not finish — open ☁️ Online Database and tap Sync Now.)");
      });
    });
  });
  return false;
}
function doGmail(e){ e.preventDefault(); var em = $("gm-email").value.trim().toLowerCase(); var nm = $("gm-name").value.trim(); if (!em || em.indexOf("@") < 0){ loginErr = "Please enter a valid Gmail address"; showLogin(); return false; } var u = null; for (var i = 0; i < users.length; i++) if (users[i].email === em) u = users[i]; var isNew = false; if (!u){ isNew = true; var base = em.split("@")[0].replace(/[^a-z0-9_.-]/g, "").slice(0, 30) || "user"; var cand = base; var n2 = 1; while (findUser(cand)){ n2++; cand = base + n2; } u = { userId: cand, email: em, displayName: nm || em.split("@")[0], passwordHash: "", provider: "gmail" }; users.push(u); saveAll(); } celebrate(u, isNew ? "🎉 New account created with Gmail! User ID: " + u.userId : "✨ Welcome via Gmail, " + u.displayName + "!"); return false; }
function doFindId(e){ e.preventDefault(); var em = $("fi-email").value.trim().toLowerCase(); var u = null; for (var i = 0; i < users.length; i++) if (users[i].email === em) u = users[i]; if (!u){ loginErr = "No account found with this Email/Gmail"; foundId = ""; } else { loginErr = ""; foundId = u.userId; loginLit = true; } showLogin(); return false; }
function useFoundId(){ loginMode = "login"; loginLit = false; showLogin(); var el = $("li-id"); if (el) el.value = foundId; }
function doReset(e){ e.preventDefault(); var id = $("fp-id").value.trim().toLowerCase(); var em = $("fp-email").value.trim().toLowerCase(); var pw = $("fp-pw").value; var u = findUser(id); if (!u || u.userId !== id){ loginErr = "User ID not found"; showLogin(); return false; } if (u.email !== em){ loginErr = "Email does not match — enter the Gmail/Email used on the account"; showLogin(); return false; } if (pw.length < 6){ loginErr = "New password must be at least 6 characters"; showLogin(); return false; } hashPw(pw).then(function(h){ u.passwordHash = h; delete u.password; u.provider = "password"; saveAll(); loginMode = "login"; loginErr = ""; loginMsg = "✅ Password changed — log in with your new password"; showLogin(); var el = $("li-id"); if (el) el.value = id; }); return false; }
function doLogout(){ cur = ""; saveAll(); loginMode = "login"; loginLit = false; loginMsg = ""; loginErr = ""; showLogin(); }


/* ---------------- Inventory app ---------------- */
var view = "dashboard", q = "", catF = "All", statusF = "All", warrantyF = "All", detailId = null;
function stats(){ var s = { total: assets.length, inUse: 0, inStock: 0, underRepair: 0, retired: 0, expiringSoon: 0, expired: 0, totalValue: 0, byCat: {} }; for (var i = 0; i < assets.length; i++){ var a = assets[i]; var w = winfo(a); if (a.status === "In Use") s.inUse++; if (a.status === "In Stock") s.inStock++; if (a.status === "Under Repair") s.underRepair++; if (a.status === "Retired") s.retired++; if (w.status === "Expiring Soon") s.expiringSoon++; if (w.status === "Expired") s.expired++; s.totalValue += Number(a.purchasePrice) || 0; s.byCat[a.category] = (s.byCat[a.category] || 0) + 1; } return s; }
function alertAssets(){ var out = []; for (var i = 0; i < assets.length; i++){ var w = winfo(assets[i]); if (w.status === "Expiring Soon" || w.status === "Expired") out.push(assets[i]); } return out; }
function assetById(id){ for (var i = 0; i < assets.length; i++) if (assets[i].id === id) return assets[i]; return null; }
function showApp(){
  var u = currentUser(); if (!u){ showLogin(); return; }
  var initials = u.displayName.trim().split(/s+/).map(function(w){ return w[0]; }).slice(0, 2).join("").toUpperCase();
  function navBtn(v, ic, tx){ return '<button class="sb-btn" id="nav-' + v + '" onclick="setView(\'' + v + '\')"><span class="ic">' + ic + '</span><span class="tx">' + tx + '</span>' + (v === "alerts" ? '<span class="sb-badge" id="navAlertBadge"></span>' : '') + '</button>'; }
  function bnBtn(v, ic, tx){ return '<button id="bn-' + v + '" onclick="setView(\'' + v + '\')"><span class="ic">' + ic + '</span>' + tx + (v === "alerts" ? '<span class="bdg" id="bnAlertBadge"></span>' : '') + '</button>'; }
  var h = '<div class="app"><aside class="sidebar"><div class="sb-profile"><div class="sb-avatar">' + esc(initials) + '</div><div class="sb-who"><div class="nm">Hi, ' + esc(u.displayName.split(" ")[0]) + '! 👋</div><div class="em">' + esc(u.email) + '</div><div class="uid">@' + esc(u.userId) + ' • ' + (u.provider === "gmail" ? "Gmail Login" : "ID Login") + '</div></div></div>';
  h += '<nav class="sb-nav">' + navBtn("dashboard", "🏠", "Dashboard") + navBtn("list", "🖥️", "Inventory") + navBtn("alerts", "🔔", "Warranty Alerts") + navBtn("service", "🔧", "Service History") + '</nav>';
  h += '<div class="sb-actions"><button class="sb-btn" id="cloudBtn" onclick="openCloud()"><span class="ic">☁️</span><span class="tx" id="cloudTx">Local only</span></button><button class="sb-btn" onclick="exportCSV()"><span class="ic">⬇</span><span class="tx">Export CSV</span></button></div>';
  h += '<div class="sb-bottom"><button class="sb-btn" onclick="doLogout()"><span class="ic">⎋</span><span class="tx">Logout</span></button></div></aside>';
  h += '<div class="maincol"><div class="topbar"><span style="font-size:20px">🏮</span><div class="who"><div class="nm">' + esc(u.displayName) + ' <span>• @' + esc(u.userId) + '</span></div><div class="em">' + esc(u.email) + '</div></div><button class="pill-btn light" onclick="openCloud()">☁️ DB</button><button class="pill-btn" onclick="doLogout()">Log Out</button></div>';
  h += '<header class="head"><div class="greet"><h1 id="pageTitle">Dashboard</h1><p class="sub">Computers • Printers • Monitors • Scanners &amp; all IT assets</p></div><div class="hsearch"><span class="sic">🔍</span><input id="hdrSearch" aria-label="Search devices" placeholder="Search devices…" value="' + esc(q) + '" oninput="setQ(this.value)"></div><button class="add-btn" onclick="openForm(0)">＋ New Device</button><button class="bell-btn" onclick="setView(\'alerts\')" aria-label="Warranty Alerts">🔔<span class="bdg" id="bellBadge"></span></button></header>';
  h += '<div id="mainWrap"></div></div>';
  h += '<nav class="bottomnav">' + bnBtn("dashboard", "🏠", "Home") + bnBtn("list", "🖥️", "Inventory") + bnBtn("alerts", "🔔", "Alerts") + bnBtn("service", "🔧", "Service") + '<button onclick="openCloud()"><span class="ic">☁️</span>Online DB</button></nav>';
  h += '<button class="fab" onclick="openForm(0)">＋ New Device</button></div>';
  $("root").innerHTML = h;
  updateStats(); updateMain(); renderSync();
}
var VIEW_TITLES = { dashboard: "Dashboard", list: "Inventory", alerts: "Warranty Alerts", service: "Service History" };
function updateStats(){
  var pt = $("pageTitle"); if (pt) pt.textContent = VIEW_TITLES[view] || "Dashboard";
  var n = alertAssets().length;
  ["navAlertBadge", "bnAlertBadge", "bellBadge"].forEach(function(id){ var el = $(id); if (el){ el.textContent = n; el.style.display = n > 0 ? "" : "none"; } });
  ["dashboard", "list", "alerts", "service"].forEach(function(v){
    var a = $("nav-" + v); if (a) a.className = "sb-btn" + (view === v ? " on" : "");
    var b = $("bn-" + v); if (b) b.className = view === v ? "on" : "";
  });
}
function setView(v){ view = v; updateStats(); updateMain(); }
function setQ(v){ q = v; if (view !== "list"){ view = "list"; updateStats(); updateMain(); } else { updateCards(); } }
function setCat(c){ catF = c; updateMain(); }
function setStatusF(v){ statusF = v; updateCards(); }
function setWarrantyF(v){ warrantyF = v; updateCards(); }
function filtered(){ var out = []; var needle = q.trim().toLowerCase(); for (var i = 0; i < assets.length; i++){ var a = assets[i]; if (needle){ var hay = [a.name, a.brand, a.model, a.serialNumber, a.assetTag, a.location, a.assignedTo, a.vendor].join(" ").toLowerCase(); if (hay.indexOf(needle) < 0) continue; } if (catF !== "All" && a.category !== catF) continue; if (statusF !== "All" && a.status !== statusF) continue; if (warrantyF !== "All" && winfo(a).status !== warrantyF) continue; out.push(a); } return out; }
var CHARTC = ["#7c3aed", "#a78bfa", "#f472b6", "#f59e0b", "#38bdf8", "#34d399", "#c084fc", "#fb7185", "#818cf8", "#facc15"];
function monthlyCosts(){
  var out = []; var now = new Date();
  for (var i = 5; i >= 0; i--){
    var d = new Date(now.getFullYear(), now.getMonth() - i, 1);
    var key = d.getFullYear() + "-" + ("0" + (d.getMonth() + 1)).slice(-2);
    var v = 0; for (var j = 0; j < logs.length; j++) if (logs[j].date.indexOf(key) === 0) v += Number(logs[j].cost) || 0;
    out.push({ label: d.toLocaleDateString("en-US", { month: "short" }), value: v });
  }
  return out;
}
function lineChartSVG(data){
  var W = 640, H = 190, PL = 8, PR = 8, PT = 22, PB = 26;
  var max = 1; data.forEach(function(d){ if (d.value > max) max = d.value; });
  function X(i){ return PL + i * (W - PL - PR) / Math.max(1, data.length - 1); }
  function Y(v){ return PT + (1 - v / max) * (H - PT - PB); }
  var pts = data.map(function(d, i){ return X(i) + "," + Y(d.value); }).join(" ");
  var h = '<svg viewBox="0 0 ' + W + ' ' + H + '" style="width:100%;height:auto" role="img" aria-label="Service cost by month chart">';
  [0.25, 0.5, 0.75, 1].forEach(function(f){ h += '<line x1="' + PL + '" x2="' + (W - PR) + '" y1="' + Y(max * f) + '" y2="' + Y(max * f) + '" stroke="var(--border)" stroke-width="1" stroke-dasharray="3 4"/>'; });
  h += '<polygon class="line-area" points="' + PL + ',' + (H - PB) + ' ' + pts + ' ' + (W - PR) + ',' + (H - PB) + '" fill="#7c3aed" opacity="0.10"/>';
  h += '<polyline class="line-draw" pathLength="1" points="' + pts + '" fill="none" stroke="#7c3aed" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"/>';
  data.forEach(function(d, i){
    h += '<circle cx="' + X(i) + '" cy="' + Y(d.value) + '" r="4" fill="#fff" stroke="#7c3aed" stroke-width="2.5"/>';
    if (d.value > 0) h += '<text x="' + X(i) + '" y="' + (Y(d.value) - 9) + '" text-anchor="middle" font-size="11" font-weight="700" fill="var(--text)">৳' + (d.value >= 1000 ? (Math.round(d.value / 100) / 10) + "k" : d.value) + '</text>';
    h += '<text x="' + X(i) + '" y="' + (H - 8) + '" text-anchor="middle" font-size="11" fill="var(--dim)">' + d.label + '</text>';
  });
  return h + '</svg>';
}
function greetWord(){ var hr = new Date().getHours(); return hr < 12 ? "Good Morning" : hr < 17 ? "Good Afternoon" : "Good Evening"; }
function heroHTML(s){
  var u = currentUser(); var first = u ? u.displayName.split(" ")[0] : "there";
  var alerts = s.expiringSoon + s.expired;
  var line;
  if (!s.total) line = "Your inventory is empty — add your first computer, printer, monitor or scanner and it will show up here.";
  else if (alerts > 0) line = "You have " + alerts + " device" + (alerts === 1 ? "" : "s") + " needing warranty attention, out of " + s.total + " devices in your inventory.";
  else line = "All " + s.total + " devices are in good shape — no warranty needs attention right now.";
  var h = '<section class="hero"><div class="hero-shapes"><span class="sh" style="font-size:34px;right:20px;top:10px">📊</span><span class="sh" style="font-size:25px;right:78px;top:54px;animation-delay:.8s">🪙</span><span class="sh blob" style="width:96px;height:96px;right:-26px;bottom:-38px"></span><span class="sh blob" style="width:46px;height:46px;right:128px;top:-16px;animation-delay:1.4s"></span><span class="sh" style="font-size:21px;right:38px;bottom:12px;animation-delay:2s">💜</span></div>';
  h += '<h2>' + greetWord() + ', ' + esc(first) + '! 👋</h2><p>' + esc(line) + '</p><button class="hero-btn" onclick="openForm(0)">＋ Add New Device</button></section>';
  return h;
}
function animateCounts(){
  if (!document.querySelectorAll) return;
  var reduce = false; try { reduce = window.matchMedia && window.matchMedia("(prefers-reduced-motion: reduce)").matches; } catch(e){}
  var els = document.querySelectorAll(".count");
  for (var i = 0; i < els.length; i++){
    (function(el){
      var target = Number(el.getAttribute("data-n")) || 0;
      if (reduce || !window.requestAnimationFrame){ el.textContent = target; return; }
      var t0 = null, dur = 850;
      function tick(t){ if (!t0) t0 = t; var p = Math.min(1, Math.max(0, (t - t0) / dur)); el.textContent = Math.round(target * (1 - Math.pow(1 - p, 3))); if (p < 1) window.requestAnimationFrame(tick); }
      window.requestAnimationFrame(tick);
    })(els[i]);
  }
}
function dashHTML(){
  var s = stats();
  var h = heroHTML(s);
  h += '<h2 class="sec-title" style="margin-top:20px">Overview</h2><div class="ov-grid">';
  h += '<div class="ov-card"><span class="ov-ic" style="background:#ede9fe">🖥️</span><span><span class="ov-num count" data-n="' + s.total + '">' + s.total + '</span><span class="ov-cap" style="display:block">Total Devices</span></span></div>';
  h += '<div class="ov-card"><span class="ov-ic" style="background:#e0f2fe">🧑‍💻</span><span><span class="ov-num count" data-n="' + s.inUse + '">' + s.inUse + '</span><span class="ov-cap" style="display:block">In Use / Assigned</span></span></div>';
  h += '<div class="ov-card"><span class="ov-ic" style="background:#fef3c7">📦</span><span><span class="ov-num count" data-n="' + s.inStock + '">' + s.inStock + '</span><span class="ov-cap" style="display:block">Available / In Stock</span></span></div>';
  h += '<button class="ov-card warn" onclick="setView(\'alerts\')"><span class="ov-ic" style="background:#ffe4e6">⚠️</span><span><span class="ov-num count" data-n="' + (s.expiringSoon + s.expired) + '">' + (s.expiringSoon + s.expired) + '</span><span class="ov-cap" style="display:block">Warranty Alerts • ' + s.expiringSoon + ' expiring, ' + s.expired + ' expired</span></span></button>';
  h += '</div><p class="mini-line">Under repair: <b>' + s.underRepair + '</b> • Retired: <b>' + s.retired + '</b> • Total inventory value: <b>' + fmtMoney(s.totalValue) + '</b></p>';
  if (!s.total){
    h += '<div class="empty" style="margin-top:16px"><div class="big">🖥️🖨️</div><h3>Your inventory is empty</h3><p>Add your first computer, printer, monitor or scanner — serial number, purchase date and warranty, everything in one place.</p><button onclick="openForm(0)">+ Add Device</button></div>';
    return h;
  }
  var keys = Object.keys(s.byCat).sort(function(a, b){ return s.byCat[b] - s.byCat[a]; });
  var grad = "", acc = 0;
  keys.forEach(function(k, i){ var f = s.byCat[k] / s.total * 100; grad += (i ? "," : "") + CHARTC[i % CHARTC.length] + " " + acc + "% " + (acc + f) + "%"; acc += f; });
  h += '<div class="chart-grid"><section class="chart-card"><h3>Inventory Values</h3><div class="donut-row"><div class="donut" style="background:conic-gradient(' + grad + ')"><div class="donut-hole"><div><div class="n">' + s.total + '</div><div class="c">devices</div></div></div></div><div class="legend">';
  keys.forEach(function(k, i){ h += '<div class="li"><span class="sw" style="background:' + CHARTC[i % CHARTC.length] + '"></span><span class="lb">' + esc(k) + '</span><b>' + s.byCat[k] + '</b></div>'; });
  h += '</div></div></section>';
  h += '<section class="chart-card"><h3>Devices by Category</h3>';
  var max = 1; keys.forEach(function(k){ if (s.byCat[k] > max) max = s.byCat[k]; });
  keys.forEach(function(k){ h += '<div class="bar-row"><span class="lb">' + esc(k) + '</span><span class="bar-track"><span class="bar-fill" style="display:block;width:' + (s.byCat[k] / max * 100) + '%"></span></span><b>' + s.byCat[k] + '</b></div>'; });
  h += '<h3 style="margin-top:22px">By Status</h3><div class="status-chips">';
  ["In Use", "In Stock", "Under Repair", "Damaged", "Retired"].forEach(function(st){ var n = 0; assets.forEach(function(a){ if (a.status === st) n++; }); if (n) h += '<span style="color:' + STAT[st][0] + ';background:' + STAT[st][1] + '">' + st + ': ' + n + '</span>'; });
  h += '</div></section></div>';
  var mc = monthlyCosts(); var hasCost = mc.some(function(m){ return m.value > 0; });
  h += '<section class="chart-card" style="margin-top:16px"><div style="display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;align-items:baseline"><h3>Service Cost vs Repairs</h3><span style="font-size:12px;color:var(--dim)">Last 6 months • from your service records</span></div>';
  h += hasCost ? '<div style="margin-top:8px">' + lineChartSVG(mc) + '</div>' : '<p style="font-size:13px;color:var(--dim);margin-top:12px;line-height:1.6">No service costs recorded in the last 6 months yet. When you add a service record with a cost (open any device → Service History), it will appear here month by month.</p>';
  h += '</section>';
  h += '<div style="display:flex;justify-content:space-between;align-items:baseline;gap:12px;margin-top:20px"><h3 class="sec-title">Recent Service &amp; Repairs</h3><button class="linklike" style="color:#7c3aed;font-weight:600" onclick="setView(\'service\')">View all →</button></div>';
  var recent = logs.slice(0, 8);
  if (!recent.length) h += '<p style="font-size:13px;color:var(--dim);margin-top:8px">No service records yet. Tap any device to add its service history.</p>';
  else { h += '<div class="recent-grid">'; recent.forEach(function(l){ var an = assetById(l.assetId); h += '<div class="recent-item"><div><div class="t">' + esc(an ? an.name : "Unknown") + '</div><div class="d">' + esc(l.type) + ' • ' + fmtDate(l.date) + ' — ' + esc(l.description) + '</div></div>' + (l.cost != null ? '<div class="c">' + fmtMoney(l.cost) + '</div>' : '') + '</div>'; }); h += '</div>'; }
  return h;
}
function serviceHTML(){
  var h = '<h2 class="sec-title">🔧 Service History</h2><p style="font-size:13px;color:var(--dim);margin-top:6px">Every service, repair and upgrade recorded across all devices, newest first. Tap a record to open that device.</p>';
  if (!logs.length){ h += '<div class="empty" style="margin-top:14px"><div class="big">🔧</div><h3>No service records yet</h3><p>Open any device from Inventory and add its first service record.</p></div>'; return h; }
  h += '<div class="recent-grid">';
  logs.slice(0, 50).forEach(function(l){ var an = assetById(l.assetId); h += '<button class="recent-item" style="text-align:left;width:100%;background:var(--surface);cursor:pointer;font-family:inherit" onclick="openDetail(' + l.assetId + ')"><span style="flex:1;min-width:0"><span class="t" style="display:block">' + esc(an ? an.name : "Unknown") + '</span><span class="d" style="display:block">' + esc(l.type) + ' • ' + fmtDate(l.date) + ' — ' + esc(l.description) + (l.vendor ? ' • ' + esc(l.vendor) : '') + '</span></span>' + (l.cost != null ? '<span class="c">' + fmtMoney(l.cost) + '</span>' : '') + '</button>'; });
  return h + '</div>';
}
function updateMain(){
  var el = $("mainWrap"); if (!el) return;
  if (view === "dashboard"){ el.innerHTML = '<div class="page">' + dashHTML() + '</div>'; animateCounts(); return; }
  if (view === "alerts"){ el.innerHTML = '<div class="page">' + alertsHTML() + '</div>'; return; }
  if (view === "service"){ el.innerHTML = '<div class="page">' + serviceHTML() + '</div>'; return; }
  var s = stats(); var h = '<div class="page"><div class="section"><div style="display:flex;align-items:baseline;justify-content:space-between;gap:12px"><h2 class="sec-title">🖥️ Inventory <span style="font-size:13px;color:var(--dim)">(' + filtered().length + ' shown)</span></h2><button class="pill-btn csv-m" style="background:#7c3aed" onclick="exportCSV()">⬇ CSV</button></div>';
  h += '<div class="chips">'; for (var i = 0; i < CATS.length; i++){ h += '<button class="' + (catF === CATS[i][0] ? "on" : "") + '" onclick="setCat(\'' + CATS[i][0] + '\')">' + CATS[i][1] + ' ' + CATS[i][0] + '</button>'; } h += '</div>';
  h += '<div class="filter-row"><select aria-label="Status filter" onchange="setStatusF(this.value)">' + selOpts(["All","In Use","In Stock","Under Repair","Damaged","Retired"], statusF, "All Statuses") + '</select><select aria-label="Warranty filter" onchange="setWarrantyF(this.value)">' + selOpts(["All","Active","Expiring Soon","Expired","No Warranty"], warrantyF, "All Warranties") + '</select></div>';
  var keys = Object.keys(s.byCat); if (keys.length){ h += '<div class="cat-summary">'; for (var j = 0; j < keys.length; j++) h += '<span>' + (CATI[keys[j]] || "🧩") + ' ' + esc(keys[j]) + ': ' + s.byCat[keys[j]] + '</span>'; h += '</div>'; }
  h += '</div><div class="list-wrap" id="cardsWrap"></div></div>';
  el.innerHTML = h; updateCards();
}
function selOpts(list, cur2, allLabel){ var h = ""; for (var i = 0; i < list.length; i++){ var v = list[i]; var lbl = v === "All" ? allLabel : (v === "Expiring Soon" ? "Expiring Soon (30 days)" : v); h += '<option value="' + v + '"' + (cur2 === v ? " selected" : "") + '>' + lbl + '</option>'; } return h; }
function cardHTML(a){
  var st = STAT[a.status] || STAT["In Stock"]; var wb = wbadge(a); var w = winfo(a);
  var h = '<div class="card"><button class="card-top" onclick="openDetail(' + a.id + ')"><span class="icon-tile">' + (CATI[a.category] || "🧩") + '</span><span class="card-main"><span class="name-row"><span class="asset-name">' + esc(a.name) + '</span><span class="status-pill" style="color:' + st[0] + ';background:' + st[1] + '">' + esc(a.status) + '</span></span><span class="card-sub" style="display:block">' + esc(a.category) + ' • ' + esc(a.brand) + ' ' + esc(a.model) + '</span><span class="sn-chip">S/N: ' + esc(a.serialNumber || "—") + (a.assetTag ? " • Tag: " + esc(a.assetTag) : "") + '</span></span></button>';
  h += '<div class="meta-grid"><div><div class="k">Purchase date</div><div class="v">' + fmtDate(a.purchaseDate) + '</div></div><div><div class="k">Price</div><div class="v">' + fmtMoney(a.purchasePrice) + '</div></div><div><div class="k">Location / Assigned To</div><div class="v">' + esc(a.assignedTo || a.location || "—") + '</div></div></div>';
  h += '<span class="wbadge ' + wb.cls + '">' + wb.label + ' • Ends: ' + fmtDate(w.end) + '</span>';
  h += '<div class="card-actions"><button class="edit" onclick="openForm(' + a.id + ')">✏️ Edit</button><button class="svc" onclick="openDetail(' + a.id + ')">🔧 Service</button><button class="del" onclick="confirmDelete(' + a.id + ')">Delete</button></div></div>';
  return h;
}
function updateCards(){
  var el = $("cardsWrap"); if (!el) return; var list = filtered();
  if (!list.length){ el.innerHTML = '<div class="empty"><div class="big">🖥️🖨️</div><h3>No devices found</h3><p>Tap the + button below to add your first computer, printer, monitor or scanner. Serial number, purchase date and warranty — everything in one place.</p><button onclick="openForm(0)">+ Add Device</button></div>'; return; }
  var h = ""; for (var i = 0; i < list.length; i++) h += cardHTML(list[i]);
  var al = alertAssets(); if (al.length && catF === "All") h += '<p class="alert-note">🔔 ' + al.length + ' devices have a warranty alert — check the Warranty Alerts tab above.</p>';
  el.innerHTML = h;
}
function alertsHTML(){
  var list = alertAssets(); var h = '<div class="list-wrap"><p style="font-size:13px;color:var(--dim)">Devices whose warranty ends within 30 days or has already expired — arrange service or renewal now.</p>';
  if (!list.length){ h += '<div class="empty"><div class="big">✅</div><h3>All warranties are in good shape</h3><p>No device warranty is expiring soon.</p></div>'; }
  for (var i = 0; i < list.length; i++){ var a = list[i]; var wb = wbadge(a); var w = winfo(a); h += '<button class="card alert-card" style="border-color:' + (w.status === "Expired" ? "#fecaca" : "#fde68a") + '" onclick="openDetail(' + a.id + ')"><span class="ic">' + (CATI[a.category] || "🧩") + '</span><span class="card-main"><span class="asset-name" style="display:block">' + esc(a.name) + '</span><span class="card-sub" style="display:block;font-family:ui-monospace,monospace">' + esc(a.serialNumber || "No serial number") + '</span><span class="wbadge ' + wb.cls + '">' + wb.label + '</span><span class="card-sub" style="display:block;margin-top:4px">Ends: ' + fmtDate(w.end) + ' • ' + esc(a.location || "—") + '</span></span></button>'; }
  h += '<h2 class="h2">Recent Service &amp; Repairs</h2>';
  var recent = logs.slice(0, 8);
  if (!recent.length) h += '<p style="font-size:13px;color:var(--dim)">No service records yet. Tap any device to add its service history.</p>';
  for (var j = 0; j < recent.length; j++){ var l = recent[j]; var an = assetById(l.assetId); h += '<div class="recent-item"><div><div class="t">' + esc(an ? an.name : "Unknown") + '</div><div class="d">' + esc(l.type) + ' • ' + fmtDate(l.date) + ' — ' + esc(l.description) + '</div></div>' + (l.cost != null ? '<div class="c">' + fmtMoney(l.cost) + '</div>' : '') + '</div>'; }
  return h + '</div>';
}
/* ---------------- Modals ---------------- */
function openModal(html, cls){ $("modalRoot").innerHTML = '<div class="overlay" onclick="if(event.target===this)closeModal()"><div class="sheet' + (cls ? " " + cls : "") + '">' + html + '</div></div>'; }
function closeModal(){ $("modalRoot").innerHTML = ""; detailId = null; }
/* ---------------- Online database setup (Firebase) ---------------- */
var FIRESTORE_RULES = ["rules_version = '2';", "service cloud.firestore {", "  match /databases/{database}/documents {", "    match /inventory_store/{docId} {", "      allow read, write: if true;", "    }", "  }", "}"].join(String.fromCharCode(10));
function openCloud(){
  var h = '<div class="sheet-head"><h2>☁️ Online Database — Firebase</h2><button class="x-btn" onclick="closeModal()" aria-label="Close online database settings">✕</button></div>';
  h += '<div class="sync-note sync-off" id="cloudSyncNote"></div>';
  h += '<p style="font-size:13px;line-height:1.7;margin-top:12px">This file is <b>already linked to your Firebase project</b> — <b>Inventory Management</b> (<span style="font-family:ui-monospace,monospace">inventory-management-75f2d</span>, account <b>psd.rudra@gmail.com</b>, free Spark plan, Firestore database created). With it, this software reads and writes the <b>same data from every phone, computer and domain</b> — home, office, anywhere. <b>Your Firebase account password is NOT needed and must never be entered here</b> — only the Project ID below is used, and it is already filled in.</p>';
  h += '<ol class="steps" style="margin-top:10px"><li><b>One thing to confirm in the Firebase Console:</b> the <span style="font-family:ui-monospace,monospace">inventory_store</span> rule below must be published for this app to read/write the database — open <b>console.firebase.google.com → Inventory Management → Build → Firestore Database → Rules</b>, paste the rules below, and click <b>Publish</b>. If it is already published there, you are done — publishing it again does no harm.</li><li>Set a <b>Cloud Password</b> below and tap <b>Connect &amp; Sync</b>. Your data is encrypted with it before upload, and login passwords are only ever stored as hashes — so Firestore never holds readable data or passwords. <b>Creating a new ID now asks for a Cloud Password and uploads the account automatically</b>, and on a new device the Log In tab has an <b>“Already have an ID from another device?”</b> box — enter the same Cloud Password there once and your ID and data arrive. The Project ID is already in the file, nothing to paste.</li></ol>';
  h += '<div style="margin-top:12px">' + fLbl("Firestore rules — paste this once in Firestore → Rules") + '<textarea class="sql-box" id="cloud-sql" readonly>' + esc(FIRESTORE_RULES) + '</textarea><button type="button" class="btn-ghost" style="margin-top:8px" onclick="copyCloudSql()">📋 Copy Rules</button></div>';
  h += '<div style="margin-top:12px"><div>' + fLbl("Firebase Project ID") + fInp("cloud-project", cloudCfg.projectId, "inventory-management-75f2d") + '</div>';
  h += '<div style="margin-top:10px">' + fLbl("CLOUD PASSWORD — encrypts your data; use the same one on every device") + '<input class="f-inp" id="cloud-pass" type="password" placeholder="' + (cloudPass ? "•••••••• — set on this device (type only to change it)" : "Choose a Cloud Password") + '"></div></div>';
  h += '<p class="form-err" id="cloud-msg" style="display:none;margin-top:10px"></p>';
  h += '<button type="button" class="btn-cloud" id="cloud-connect" style="margin-top:12px" onclick="connectCloud()">☁️ Connect &amp; Sync</button>';
  if (cloudOn()){ h += '<button type="button" class="btn-ghost" style="margin-top:8px" onclick="syncNowCloud()">🔄 Sync Now — Reload Cloud Data</button><button type="button" class="btn-ghost" style="margin-top:8px" onclick="disconnectCloud()">Disconnect (back to local only)</button>'; }
  h += '<p style="font-size:11px;color:var(--dim);margin-top:10px;line-height:1.6">🔒 Security: everything is AES-GCM encrypted with your Cloud Password before it leaves this device, and account passwords are stored only as SHA-256 hashes — Firestore holds ciphertext and hashes only, so even someone who somehow read the database could not see your inventory or passwords. The open Firestore rule above is needed because this single-file app has no server to sign requests; the encryption is what keeps the data private, so use a strong Cloud Password and keep a local/CSV backup. Do not forget the Cloud Password: without it the encrypted cloud data cannot be opened (your local copy on a device where you are logged in still works).</p>';
  openModal(h); renderSync();
}
function copyCloudSql(){ var t = $("cloud-sql"); if (!t) return; t.select(); try { navigator.clipboard.writeText(FIRESTORE_RULES); } catch(e){ try { document.execCommand("copy"); } catch(e2){} } }
function cloudMsg(t){ var m = $("cloud-msg"); if (m){ m.textContent = t; m.style.display = "block"; } }
function connectCloud(){
  var pidEl = $("cloud-project"); var pid = pidEl ? pidEl.value.trim() : "";
  if (!pid || /\s|\//.test(pid)){ cloudMsg("Paste your Firebase Project ID first (Project settings → General in the Firebase console, signed in as psd.rudra@gmail.com)."); return; }
  var passEl = $("cloud-pass"); var newPass = passEl ? passEl.value : "";
  if (newPass) setCloudPass(newPass);
  if (!cloudPass){ cloudMsg("Set a Cloud Password first — it encrypts your data in the cloud. Use the same Cloud Password on every device."); return; }
  var btn = $("cloud-connect"); if (btn){ btn.disabled = true; btn.textContent = "Connecting…"; }
  cloudCfg = { projectId: pid, enabled: true }; store("inv2_cloud", cloudCfg); syncState = "idle";
  cloudPull().then(function(got){
    if (syncState === "locked"){ cloudMsg("Connected, but the cloud data could not be decrypted — the Cloud Password on this device does not match the one used to encrypt it. Enter the correct Cloud Password and try again."); if (btn){ btn.disabled = false; btn.textContent = "☁️ Connect & Sync"; } return; }
    if (syncState === "err"){ cloudMsg("Could not connect. Check the Project ID, and make sure you created the Firestore database and published the rules above first — then try again."); if (btn){ btn.disabled = false; btn.textContent = "☁️ Connect & Sync"; } return; }
    if (!got){
      cloudPushAll().then(function(ok){
        if (!ok){ cloudMsg("Connected, but the first upload failed — check your connection and tap Sync Now."); return; }
        finishConnect("✅ Connected! This device's data was uploaded — it is now your online data, available everywhere.");
      });
    } else {
      finishConnect("✅ Connected! The online data was loaded — you now see the same data on every connected device.");
    }
  });
}
function finishConnect(msg){ saveAll(); if (currentUser()){ closeModal(); showApp(); } else { closeModal(); showLogin(); } setTimeout(function(){ alert(msg); }, 50); }
function syncNowCloud(){ var passEl = $("cloud-pass"); if (passEl && passEl.value) setCloudPass(passEl.value); cloudPull().then(function(){ if (syncState === "locked"){ cloudMsg("Could not decrypt the cloud data — enter the correct Cloud Password above and try again."); return; } if (syncState === "err"){ cloudMsg("Sync failed — check your internet connection and the Project ID."); return; } closeModal(); if (currentUser()) showApp(); else showLogin(); }); }
function disconnectCloud(){ cloudCfg.enabled = false; store("inv2_cloud", cloudCfg); syncState = "off"; closeModal(); renderSync(); if (currentUser()) showApp(); else showLogin(); }
function fLbl(t){ return '<label class="f-lbl">' + t + '</label>'; }
function fInp(id, val, ph, extra){ return '<input class="f-inp" id="' + id + '" value="' + esc(val == null ? "" : val) + '" placeholder="' + esc(ph || "") + '"' + (extra || "") + '>'; }
function fSel(id, opts, val){ var h = '<select class="f-inp" id="' + id + '">'; for (var i = 0; i < opts.length; i++) h += '<option value="' + opts[i] + '"' + (opts[i] === val ? " selected" : "") + '>' + opts[i] + '</option>'; return h + '</select>'; }
function openForm(id){
  var a = id ? assetById(id) : null; detailId = null;
  var v = a || { name: "", category: "Computer", brand: "", model: "", serialNumber: "", assetTag: "", purchaseDate: todayStr(), purchasePrice: "", vendor: "", warrantyMonths: 12, location: "", assignedTo: "", department: "", status: "In Stock", condition: "Good", notes: "" };
  var catOpts = []; for (var i = 1; i < CATS.length; i++) catOpts.push(CATS[i][0]);
  var h = '<div class="sheet-head"><h2>' + (a ? "Edit Device" : "Add a New Device") + '</h2><button class="x-btn" onclick="closeModal()" aria-label="Close form">✕</button></div><form class="aform" onsubmit="return saveForm(event,' + (a ? a.id : 0) + ')">';
  h += '<div>' + fLbl("Device name *") + fInp("f-name", v.name, "e.g. HP ProDesk 400 G9") + '</div>';
  h += '<div class="grid2"><div>' + fLbl("Category *") + fSel("f-cat", catOpts, v.category) + '</div><div>' + fLbl("Status") + fSel("f-status", ["In Stock","In Use","Under Repair","Damaged","Retired"], v.status) + '</div></div>';
  h += '<div class="grid2"><div>' + fLbl("Brand") + fInp("f-brand", v.brand, "HP / Dell / Canon") + '</div><div>' + fLbl("Model") + fInp("f-model", v.model, "ProDesk 400 G9") + '</div></div>';
  h += '<div class="grid2"><div>' + fLbl("Serial number") + fInp("f-serial", v.serialNumber, "SN-XXXXXXX") + '</div><div>' + fLbl("Asset Tag / ID") + fInp("f-tag", v.assetTag, "IT-001") + '</div></div>';
  h += '<div class="warr-box"><p class="t">🛡️ Purchase &amp; Warranty</p><div class="grid2"><div>' + fLbl("Purchase date *") + '<input class="f-inp" id="f-pdate" type="date" value="' + esc(v.purchaseDate) + '" oninput="warrPreview()">' + '</div><div>' + fLbl("Warranty (months)") + '<input class="f-inp" id="f-warr" type="number" min="0" max="120" value="' + esc(v.warrantyMonths) + '" oninput="warrPreview()">' + '</div></div><div class="grid2"><div>' + fLbl("Purchase Price (৳)") + '<input class="f-inp" id="f-price" type="number" min="0" value="' + esc(v.purchasePrice == null ? "" : v.purchasePrice) + '" placeholder="55000">' + '</div><div>' + fLbl("Vendor / Shop") + fInp("f-vendor", v.vendor, "Star Tech / Ryans") + '</div></div><p class="warr-end" id="f-warrend"></p></div>';
  h += '<div class="grid2"><div>' + fLbl("Location / Room") + fInp("f-loc", v.location, "Office, Room 201") + '</div><div>' + fLbl("Condition") + fSel("f-cond", ["New","Good","Fair","Poor"], v.condition) + '</div></div>';
  h += '<div class="grid2"><div>' + fLbl("Assigned To") + fInp("f-assigned", v.assignedTo, "Name of the user") + '</div><div>' + fLbl("Department") + fInp("f-dept", v.department, "Accounts / HR") + '</div></div>';
  h += '<div>' + fLbl("Notes") + '<textarea class="f-inp" id="f-notes" rows="2" placeholder="Additional information…">' + esc(v.notes) + '</textarea></div>';
  h += '<p class="form-err" id="f-err" style="display:none"></p><button class="btn-save" type="submit">' + (a ? "Update" : "✓ Add Device") + '</button></form>';
  openModal(h, "form-sheet"); warrPreview();
}
function warrPreview(){ var pd = $("f-pdate"), wm = $("f-warr"), out = $("f-warrend"); if (!pd || !out) return; if (!pd.value){ out.textContent = ""; return; } var end = addMonths(pd.value, Number(wm.value) || 0); var d = new Date(end + "T00:00:00"); out.innerHTML = "Warranty ends: <b>" + d.toLocaleDateString("en-US", { day: "numeric", month: "long", year: "numeric" }) + "</b>"; }
function saveForm(e, id){ e.preventDefault(); var name = $("f-name").value.trim(); var pdate = $("f-pdate").value; var err = $("f-err"); if (!name){ err.textContent = "Device name is required"; err.style.display = "block"; return false; } if (!pdate){ err.textContent = "Purchase date is required"; err.style.display = "block"; return false; } var price = $("f-price").value === "" ? null : Number($("f-price").value); var data = { name: name, category: $("f-cat").value, status: $("f-status").value, brand: $("f-brand").value.trim(), model: $("f-model").value.trim(), serialNumber: $("f-serial").value.trim(), assetTag: $("f-tag").value.trim(), purchaseDate: pdate, warrantyMonths: Number($("f-warr").value) || 0, purchasePrice: price, vendor: $("f-vendor").value.trim(), location: $("f-loc").value.trim(), condition: $("f-cond").value, assignedTo: $("f-assigned").value.trim(), department: $("f-dept").value.trim(), notes: $("f-notes").value.trim() }; if (id){ var a = assetById(id); for (var k in data) a[k] = data[k]; } else { data.id = nextId(assets); assets.unshift(data); } saveAll(); closeModal(); updateStats(); updateMain(); return false; }
function openDetail(id){
  var a = assetById(id); if (!a) return; detailId = id; var w = winfo(a); var wb = wbadge(a);
  var pct = a.warrantyMonths > 0 ? Math.max(0, Math.min(100, (w.days / (Number(a.warrantyMonths) * 30.44)) * 100)) : 0;
  var wpCls = w.status === "Expired" ? "wp-red" : (w.status === "Expiring Soon" ? "wp-amber" : "wp-green");
  var barColor = w.status === "Expired" ? "#ef4444" : (w.status === "Expiring Soon" ? "#f59e0b" : "#10b981");
  var h = '<div class="sheet-head"><div class="detail-head"><span class="icon-tile">' + (CATI[a.category] || "🧩") + '</span><div><h2>' + esc(a.name) + '</h2><p>' + esc(a.category) + ' • ' + esc(a.brand) + ' ' + esc(a.model) + '</p></div></div><button class="x-btn" onclick="closeModal()" aria-label="Close Details">✕</button></div>';
  h += '<div class="warr-panel ' + wpCls + '"><div class="r1"><span>🛡️ Warranty</span><span>' + (w.status === "Expired" ? "Expired" : (w.status === "No Warranty" ? "None" : w.days + " days left")) + '</span></div><div class="r2">Purchased: ' + fmtDate(a.purchaseDate) + ' • Term: ' + a.warrantyMonths + ' months • Ends: ' + fmtDate(w.end) + '</div><div class="wbar"><i style="width:' + pct + '%;background:' + barColor + '"></i></div></div>';
  h += '<dl class="dl"><div><dt>Serial number</dt><dd class="mono">' + esc(a.serialNumber || "—") + '</dd></div><div><dt>Asset Tag</dt><dd class="mono">' + esc(a.assetTag || "—") + '</dd></div><div><dt>Status</dt><dd>' + esc(a.status) + '</dd></div><div><dt>Condition</dt><dd>' + esc(a.condition) + '</dd></div><div><dt>Purchase Price</dt><dd>' + fmtMoney(a.purchasePrice) + '</dd></div><div><dt>Vendor</dt><dd>' + esc(a.vendor || "—") + '</dd></div><div><dt>Location</dt><dd>' + esc(a.location || "—") + '</dd></div><div><dt>User / Department</dt><dd>' + esc(a.assignedTo || "—") + (a.department ? " • " + esc(a.department) : "") + '</dd></div>' + (a.notes ? '<div style="grid-column:1/-1"><dt>Notes</dt><dd>' + esc(a.notes) + '</dd></div>' : '') + '</dl>';
  h += '<div class="detail-actions"><button class="edit" onclick="openForm(' + a.id + ')">✏️ Edit</button><button class="del" onclick="confirmDelete(' + a.id + ')">Delete</button></div>';
  h += '<h3 style="font-weight:700;margin-top:24px;margin-bottom:8px;font-size:15px">🔧 Service / Repair History</h3><div style="display:flex;flex-direction:column;gap:8px">';
  var mine = []; for (var i = 0; i < logs.length; i++) if (logs[i].assetId === id) mine.push(logs[i]);
  if (!mine.length) h += '<p style="font-size:13px;color:var(--dim);background:var(--bg);border-radius:8px;padding:10px 12px">No service records yet.</p>';
  for (var j = 0; j < mine.length; j++){ var l = mine[j]; h += '<div class="maint-item"><div style="flex:1"><div class="t">' + esc(l.type) + ' • ' + fmtDate(l.date) + (l.cost != null ? ' • ' + fmtMoney(l.cost) : '') + '</div><div class="d">' + esc(l.description) + (l.vendor ? ' — ' + esc(l.vendor) : '') + '</div></div><button class="x" onclick="delMaint(' + l.id + ',' + id + ')" aria-label="Delete service record">✕</button></div>'; }
  h += '</div><form class="maint-form" onsubmit="return addMaint(event,' + id + ')"><p class="t">Add a New Service</p><div class="grid2"><input class="f-inp" id="m-date" type="date" value="' + todayStr() + '" aria-label="Service date"><select class="f-inp" id="m-type" aria-label="Service type">' + selOpts(MTYPES, "Service", "") + '</select></div><input class="f-inp" id="m-desc" placeholder="What work was done…" aria-label="Service description"><div class="grid2"><input class="f-inp" id="m-cost" type="number" min="0" placeholder="Cost (৳)" aria-label="Cost"><input class="f-inp" id="m-vendor" placeholder="Service center" aria-label="Service center"></div><p class="form-err" id="m-err" style="display:none"></p><button class="btn-teal-sm" type="submit">+ Add Service</button></form>';
  openModal(h);
}
function addMaint(e, assetId){ e.preventDefault(); var desc = $("m-desc").value.trim(); var err = $("m-err"); if (!desc){ err.textContent = "Please write a description"; err.style.display = "block"; return false; } logs.unshift({ id: nextId(logs), assetId: assetId, date: $("m-date").value || todayStr(), type: $("m-type").value, description: desc, cost: $("m-cost").value === "" ? null : Number($("m-cost").value), vendor: $("m-vendor").value.trim() }); logs.sort(function(x, y){ return x.date < y.date ? 1 : -1; }); saveAll(); openDetail(assetId); if (view === "alerts") updateMain(); return false; }
function delMaint(logId, assetId){ var out = []; for (var i = 0; i < logs.length; i++) if (logs[i].id !== logId) out.push(logs[i]); logs = out; saveAll(); openDetail(assetId); }
function confirmDelete(id){ var a = assetById(id); if (!a) return; $("modalRoot").innerHTML = '<div class="confirm-overlay"><div class="confirm-box"><h3>Delete this device?</h3><p><b style="color:var(--text)">' + esc(a.name) + '</b> (' + esc(a.serialNumber || "No serial number") + ') and all of its service records will be permanently deleted.</p><div class="row"><button class="cancel" onclick="cancelDelete(' + id + ')">Cancel</button><button class="yes" onclick="doDelete(' + id + ')">Yes, delete</button></div></div></div>'; }
function cancelDelete(id){ if (detailId === id) openDetail(id); else closeModal(); }
function doDelete(id){ var out = []; for (var i = 0; i < assets.length; i++) if (assets[i].id !== id) out.push(assets[i]); assets = out; var lo = []; for (var j = 0; j < logs.length; j++) if (logs[j].assetId !== id) lo.push(logs[j]); logs = lo; saveAll(); closeModal(); updateStats(); updateMain(); }
function exportCSV(){
  var header = "Name,Category,Brand,Model,Serial Number,Asset Tag,Purchase Date,Price,Vendor,Warranty Months,Warranty End,Location,Assigned To,Department,Status,Condition,Notes";
  function e2(v){ return '"' + String(v == null ? "" : v).replace(/"/g, '""') + '"'; }
  var lines = [header]; for (var i = 0; i < assets.length; i++){ var a = assets[i]; lines.push([a.name, a.category, a.brand, a.model, a.serialNumber, a.assetTag, a.purchaseDate, a.purchasePrice == null ? "" : a.purchasePrice, a.vendor, a.warrantyMonths, winfo(a).end, a.location, a.assignedTo, a.department, a.status, a.condition, a.notes].map(e2).join(",")); }
  var blob = new Blob([lines.join(String.fromCharCode(10))], { type: "text/csv;charset=utf-8" }); var url = URL.createObjectURL(blob); var link = document.createElement("a"); link.href = url; link.download = "inventory.csv"; link.click(); URL.revokeObjectURL(url);
}
function boot(){
  migrateUsers(); /* upgrade any legacy plaintext passwords to hashes */
  if (cur && currentUser()) showApp(); else showLogin();
  if (cloudOn()){
    /* Online database connected: pull the cloud copy so this device shows
       the same accounts, devices and service records as everywhere else. */
    cloudPull().then(function(){ if (cur && currentUser()) showApp(); renderSync(); });
  }
}
boot();

</script>
</body></html>
