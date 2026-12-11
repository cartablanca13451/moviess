

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>APOCALYPSE: PROJECT DAWN</title>
<meta name="claude:search" content="A 4-minute animated browser film about a scientific apocalypse. Backgrounds change with each story line: polar base, laboratory, burning city, ruins, shelter, radio tower, and sunrise. Animated characters, camera zoom, rain, snow, ash, and sound effects.">
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Barlow:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--ink:#05080d;--amber:#e7a957;--paper:#f1ece2;--t:'Bebas Neue',Impact,sans-serif;--b:'Barlow',Arial,sans-serif}
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;background:var(--ink);color:var(--paper);font-family:var(--b);overflow:hidden}
#movie{position:fixed;inset:0;overflow:hidden}
#movie.p *{animation-play-state:paused!important}
#stage,#shk,#cam,.slot{position:absolute;inset:0}
#cam{transform-origin:50% 55%}
.slot{opacity:0;transition:opacity 1.05s}.slot.on{opacity:1}
.sky{position:absolute;inset:0}
.sun{position:absolute;border-radius:50%;transform:translate(-50%,-50%)}
.stars{position:absolute;inset:0 0 30%;background-image:radial-gradient(1.5px 1.5px at 10% 20%,#fff,#0000),radial-gradient(1.5px 1.5px at 30% 8%,#fff,#0000),radial-gradient(2px 2px at 55% 25%,#fff,#0000),radial-gradient(1.5px 1.5px at 72% 12%,#fff,#0000),radial-gradient(1.5px 1.5px at 88% 30%,#fff,#0000),radial-gradient(1px 1px at 42% 38%,#fff,#0000);animation:tw 3s infinite alternate}
@keyframes tw{to{opacity:.35}}
.far{position:absolute;left:-6%;width:112%;bottom:21%;height:64%;translate:calc(var(--px,0px)*-.5) 0}
.far.full{bottom:0;height:100%}
.gnd{position:absolute;left:0;right:0;bottom:0;height:24%;border-top:2px solid #0005}
.fm{transform-box:fill-box;transform-origin:50% 100%;animation:fm .25s infinite alternate}
@keyframes fm{to{transform:scale(.8,1.2) skewX(6deg)}}
.rr{fill:none;stroke:#ff3b30;stroke-width:3;transform-box:fill-box;transform-origin:center;animation:rr 2s infinite}@keyframes rr{from{transform:scale(1);opacity:.9}to{transform:scale(6);opacity:0}}
.blink{animation:blk 1.2s infinite}@keyframes blk{50%{opacity:.1}}
.rg{fill:none;stroke:#6ceaff;stroke-width:3;transform-box:fill-box;transform-origin:center;animation:rg 2.6s infinite}
@keyframes rg{from{transform:scale(1);opacity:.9}to{transform:scale(16);opacity:0}}
.scr{animation:scr 1.4s infinite alternate}@keyframes scr{to{opacity:.12}}
.orb{animation:orb 2s infinite alternate}@keyframes orb{to{opacity:.45}}
.gl{transform-box:fill-box;transform-origin:center;animation:sp 5s linear infinite}
@keyframes sp{50%{transform:scaleX(.15)}}
.col{animation:col 42s linear infinite}@keyframes col{from{transform:translateX(-400px)}to{transform:translateX(1900px)}}
/* personajes */
.ch{position:absolute;bottom:13%;width:80px;height:190px;margin-left:-40px;scale:var(--k,1);transform-origin:50% 100%;transition:left 3.6s linear,opacity .8s;z-index:5}
.ch.off{opacity:0}
.fig{position:absolute;inset:0;transform:scaleX(var(--d,1));transform-origin:50% 100%;transition:rotate .5s,translate .5s}
.fig i{position:absolute;display:block}
.sh{left:8px;bottom:-4px;width:64px;height:12px;background:#0008;border-radius:50%;filter:blur(3px)}
.leg{top:112px;width:20px;height:76px;background:var(--pa);border-radius:8px 8px 5px 5px;transform-origin:50% 8px}
.leg.l{left:20px}.leg.r{left:42px}
.leg:after{content:"";position:absolute;bottom:-3px;left:-3px;width:26px;height:10px;background:#151515;border-radius:6px 9px 3px 3px}
.tor{left:15px;top:46px;width:50px;height:72px;background:var(--top);border-radius:14px 14px 8px 8px;transform-origin:50% 100%;animation:br 3s ease-in-out infinite}
.vega .tor{height:88px}
.arm{top:52px;width:15px;height:64px;background:var(--top);border-radius:9px;transform-origin:50% 7px;transition:transform .5s}
.arm.l{left:4px;transform:rotate(7deg)}.arm.r{left:61px;transform:rotate(-7deg)}
.arm b{position:absolute;bottom:-4px;left:1px;width:13px;height:13px;border-radius:50%;background:var(--sk)}
.hd{left:20px;top:2px;width:40px;height:46px;background:var(--sk);border-radius:46% 46% 42% 42%;transform-origin:50% 100%;z-index:3;animation:hb 3s ease-in-out infinite;transition:rotate .5s}
.hr{left:-3px;top:-5px;width:46px;height:24px;background:var(--hr);border-radius:50% 50% 20% 20%}
.ey{top:20px;left:10px;width:5px;height:6px;background:#161616;border-radius:50%;box-shadow:17px 0 #161616;animation:bl 4.5s infinite}
.mo{top:33px;left:14px;width:12px;height:3px;background:#5a2c28;border-radius:0 0 8px 8px}
.bp{left:6px;top:54px;width:16px;height:54px;background:#6b553b;border-radius:5px}
.pt{left:-12px;top:6px;width:14px;height:36px;background:var(--hr);border-radius:50%;rotate:12deg}
.cp{left:-2px;top:-8px;width:44px;height:14px;background:#2e4a35;border-radius:20px 20px 3px 3px}
.bn{left:10px;top:-14px;width:20px;height:20px;background:var(--hr);border-radius:50%}
.tag{position:absolute;top:-24px;left:-10px;width:100px;text-align:center;font:14px var(--t);letter-spacing:2px;opacity:0;transition:opacity .4s;text-shadow:0 2px 6px #000}
.talk .tag{opacity:1}
@keyframes br{50%{transform:scaleY(1.025)}}@keyframes hb{50%{transform:translateY(-1.5px)}}
@keyframes bl{0%,92%,100%{transform:scaleY(1)}95%{transform:scaleY(.1)}}
.talk .mo{animation:mt .09s infinite alternate}@keyframes mt{from{height:3px}to{height:10px;border-radius:50%}}
.talk .hd{animation:nod .32s infinite alternate}@keyframes nod{from{transform:rotate(-3deg)}to{transform:rotate(3deg) translateY(-1px)}}
.talk .arm.r{animation:gest 1.2s infinite alternate ease-in-out}@keyframes gest{to{transform:rotate(-55deg)}}
.walk .leg.l{animation:lw .5s infinite alternate ease-in-out}.walk .leg.r{animation:lw .5s infinite alternate-reverse ease-in-out}
.walk .arm.l{animation:aw .5s infinite alternate}.walk .arm.r{animation:aw .5s infinite alternate-reverse}
.walk .tor,.walk .hd{animation:bob .25s infinite alternate}
.run .leg.l{animation:lw .22s infinite alternate}.run .leg.r{animation:lw .22s infinite alternate-reverse}
.run .arm.l{animation:aw .22s infinite alternate}.run .arm.r{animation:aw .22s infinite alternate-reverse}
.run .tor,.run .hd{animation:bob .09s infinite alternate}
@keyframes lw{from{transform:rotate(-26deg)}to{transform:rotate(26deg)}}
@keyframes aw{from{transform:rotate(-40deg)}to{transform:rotate(40deg)}}
@keyframes bob{to{transform:translateY(-4px)}}
.scared .fig{animation:tr .08s infinite alternate}@keyframes tr{to{translate:3px 0}}
.scared .arm.l{transform:rotate(120deg)}.scared .arm.r{transform:rotate(-120deg)}
.point .arm.r{animation:none!important;transform:rotate(-100deg)}
.hug .arm{animation:none!important;transform:rotate(-115deg)}
.look .hd{rotate:12deg}
.sil .fig{filter:brightness(0)}
.gn{left:54px;top:52px;width:72px;height:12px;background:linear-gradient(#5a5d62,#1b1b1b);border-radius:3px 7px 7px 3px;box-shadow:0 0 0 1px #000}
.gn:after{content:"";position:absolute;left:14px;top:10px;width:9px;height:15px;background:#222;border-radius:2px}
.mf{right:-26px;top:-9px;width:30px;height:30px;background:radial-gradient(circle,#fff,#ffd45a 40%,#0000 70%);opacity:0}
.shoot .mf{animation:mf .14s infinite}@keyframes mf{50%{opacity:1}}
.shoot .gn{animation:rc .14s infinite}@keyframes rc{50%{translate:-3px 0}}
.hl{left:-4px;top:-9px;width:48px;height:20px;background:#3d4a30;border-radius:24px 24px 4px 4px}
.sol .arm.l{transform:rotate(-70deg)}.sol .arm.r{animation:none!important;transform:rotate(-82deg)}
.sol.scared .arm.l{transform:rotate(120deg)}.sol.scared .arm.r{transform:rotate(-120deg)}
.zom .arm{animation:none!important;transform:rotate(-85deg)}
.zom .hd{rotate:14deg}.zom .tor{filter:saturate(.7)}
.zom .ey{background:#ff2a2a;box-shadow:17px 0 #ff2a2a}.zom .mo{background:#6b0f0f;height:8px}
.zom.walk .leg{animation-duration:.9s}.zom.run .leg{animation-duration:.3s}
.dead .fig{rotate:80deg;translate:0 14px}
.dead{opacity:0;transition:left 3.6s linear,opacity 1.6s 1.2s}
.sci .tor{height:88px}
.work .arm.r{animation:wk .35s infinite alternate}@keyframes wk{from{transform:rotate(-55deg)}to{transform:rotate(-82deg)}}.work .arm.l{transform:rotate(-60deg)}.work .hd{rotate:10deg}
.down .fig{rotate:88deg;translate:0 22px}.down .sh{background:#6a0a0a;width:96px;left:-4px;filter:blur(2px)}
.bite .hd{animation:bt .35s infinite alternate}@keyframes bt{from{transform:rotate(25deg) translateY(4px)}to{transform:rotate(48deg) translateY(14px)}}
.bite .tor{rotate:22deg}.bite .arm{transform:rotate(-55deg)}
.sk{transform-box:fill-box;transform-origin:50% 100%;animation:sk 5s ease-in-out infinite alternate}@keyframes sk{to{transform:scale(1.4,1.15) translateY(-20px);opacity:.3}}
.heli{position:absolute;left:-120px;width:100px;height:30px;animation:hf 7s linear forwards}
.heli i{position:absolute;left:10px;top:8px;width:56px;height:20px;background:#2a3328;border-radius:50% 40% 40% 50%}
.heli b{position:absolute;left:60px;top:12px;width:40px;height:5px;background:#2a3328}
.heli u{position:absolute;left:0;top:2px;width:80px;height:3px;background:#9aa;animation:rot .1s infinite alternate}
@keyframes hf{to{transform:translateX(calc(100vw + 240px))}}@keyframes rot{to{transform:scaleX(.3)}}
.pl{position:absolute;top:8%;left:-5%;width:120px;height:16px;background:#9aa4aa;border-radius:8px 30px 30px 8px;animation:pc 2.2s ease-in forwards}
.pl:before{content:"";position:absolute;left:40px;top:-16px;width:30px;height:48px;background:#7d878d;transform:skewX(-20deg)}
.pl:after{content:"";position:absolute;left:-80px;top:1px;width:90px;height:14px;background:linear-gradient(90deg,#0000,#ff7a1a,#ffd45a);border-radius:50%}
@keyframes pc{from{transform:translate(0,0) rotate(10deg)}to{transform:translate(58vw,52vh) rotate(38deg)}}
.bld{position:absolute;bottom:23%;width:90px;height:340px;margin-left:-45px;background:repeating-linear-gradient(0deg,#0000 0 18px,#ffcf7a55 18px 24px),#10161c;transform-origin:50% 100%;animation:bf 2.4s ease-in forwards}
@keyframes bf{0%{transform:rotate(0)}30%{transform:rotate(4deg)}100%{transform:rotate(75deg) translateY(40px);opacity:.2}}
.dst{position:absolute;bottom:20%;width:300px;height:160px;margin-left:-150px;border-radius:50%;background:radial-gradient(#8a8f92cc,#5a6064aa 50%,#0000 70%);animation:dst 2.4s forwards}
@keyframes dst{from{transform:scale(.2);opacity:.9}to{transform:scale(2.4);opacity:0}}
.trc{position:absolute;height:2px;width:70px;background:linear-gradient(90deg,#0000,#ffe9a0);animation:trc .4s linear forwards}
@keyframes trc{from{transform:translateX(0);opacity:1}to{transform:translateX(70vw);opacity:0}}
.veh{width:260px;height:130px;margin-left:-130px;bottom:12%}.truck{width:210px;height:100px;margin-left:-105px}.veh .tag{display:none}
.trk{left:10px;bottom:0;width:240px;height:36px;border-radius:18px;background:repeating-linear-gradient(90deg,#3a3d30 0 22px,#14160f 22px 26px);border:3px solid #0d0f09}
.hul{left:22px;bottom:30px;width:216px;height:36px;background:#4b5a3a;border-radius:6px 16px 4px 4px;border-bottom:4px solid #36432a}
.tur{left:78px;bottom:64px;width:96px;height:32px;background:#56673f;border-radius:16px 16px 4px 4px}
.brl{left:160px;bottom:74px;width:116px;height:10px;background:#2b3122;border-radius:2px}
.mf2{left:262px;bottom:62px;width:46px;height:36px;background:radial-gradient(circle,#fff,#ffb13b 40%,#0000 70%);opacity:0}
.shoot .mf2{animation:mf .3s infinite}.shoot .brl{animation:rc2 .3s infinite}.shoot .tgn{animation:rc .14s infinite}@keyframes rc2{50%{translate:-10px 0}}
.walk .trk,.run .trk{animation:trk .3s linear infinite}@keyframes trk{to{background-position:26px 0}}
.tbd{left:0;bottom:24px;width:210px;height:34px;background:#4b5a3a;border-radius:6px;border-bottom:4px solid #36432a}
.tcb{left:128px;bottom:56px;width:74px;height:34px;background:#56673f;border-radius:10px 16px 2px 2px}
.tw{left:38px;top:6px;width:28px;height:16px;background:#9cc7d8;opacity:.8;border-radius:3px}
.tst{left:50px;bottom:56px;width:8px;height:14px;background:#222}
.tgn{left:48px;bottom:68px;width:84px;height:10px;background:linear-gradient(#5a5d62,#1b1b1b);border-radius:2px}
.whl{bottom:0;width:42px;height:42px;border-radius:50%;background:#111;border:7px dashed #555}
.walk .whl,.run .whl{animation:wh .3s linear infinite}@keyframes wh{to{rotate:360deg}}
/* capas de cine */
#pc{position:absolute;inset:0;pointer-events:none}
#tint,#alarm,#vig,#ov{position:absolute;inset:0;pointer-events:none}
#tint{transition:background 2s}
#vig{background:radial-gradient(ellipse at center,#0000 50%,#000b 100%)}
#alarm{opacity:0;background:radial-gradient(circle,#0000 30%,#ff1a1a77);transition:opacity .5s}
#alarm.on{opacity:1;animation:al 1s infinite alternate}@keyframes al{from{filter:opacity(.3)}to{filter:opacity(1)}}
.fsh{position:absolute;inset:0;background:#fff;animation:fsh .8s forwards}.fsh.or{background:#ffa14a}.fsh.bl{background:#bcd8ff}
@keyframes fsh{0%{opacity:0}15%{opacity:.85}100%{opacity:0}}
.bm{position:absolute;left:50%;top:48%;width:200px;height:200px;margin:-100px;border-radius:50%;background:radial-gradient(circle,#fff7c8,#ffb13b 30%,#e34419 55%,#0000 72%);animation:bm 1.5s forwards}
@keyframes bm{0%{opacity:0;transform:scale(.1)}25%{opacity:1;transform:scale(2.5)}100%{opacity:0;transform:scale(7)}}
#shk.s{animation:shk .9s}@keyframes shk{10%{translate:-14px 6px}30%{translate:12px -8px}50%{translate:-9px 5px}70%{translate:6px -3px}100%{translate:0 0}}
.bar{position:absolute;left:0;right:0;height:7vh;background:#000;z-index:9}.bar.t{top:0}.bar.b{bottom:0}
#card{position:absolute;top:30%;left:0;right:0;text-align:center;font:clamp(34px,7vw,78px) var(--t);letter-spacing:.18em;opacity:0;z-index:10;text-shadow:0 4px 20px #000}
#card.go{animation:cin 4.5s forwards}@keyframes cin{0%{opacity:0;letter-spacing:.4em}25%,70%{opacity:1;letter-spacing:.18em}100%{opacity:0}}
#cap{position:absolute;z-index:12;bottom:9vh;left:8%;width:84%;text-align:center;text-shadow:0 3px 10px #000,0 0 3px #000}
#spk{font:20px var(--t);letter-spacing:4px;margin-bottom:6px}
#dlg{font-size:clamp(17px,2.4vw,28px);line-height:1.4;min-height:2.8em;font-weight:600;text-shadow:0 3px 12px #000,0 0 5px #000}
#top{position:absolute;z-index:15;top:calc(7vh + 6px);left:0;right:0;display:flex;justify-content:space-between;padding:0 22px;font:14px var(--t);letter-spacing:3px;opacity:.7}
#ctl{position:absolute;z-index:20;bottom:calc(env(safe-area-inset-bottom,0px) + 8px);right:16px;display:flex;gap:8px}
button{background:#0d1620cc;color:var(--paper);border:1px solid #82909a;padding:8px 14px;cursor:pointer;border-radius:4px;font:15px var(--t);letter-spacing:2px}
button:hover,button:focus-visible{background:#344b5c;outline:2px solid var(--amber)}
#prog{position:absolute;z-index:20;bottom:0;left:0;right:0;height:4px;background:#fff3}#bar{height:100%;width:0;background:var(--amber)}
#seekbar{position:absolute;z-index:21;left:16px;right:16px;bottom:48px;display:flex;align-items:center;gap:10px;
 padding:7px 12px;background:#05080dcc;border:1px solid #82909a66;border-radius:5px;backdrop-filter:blur(6px)}
#seekbar label{font:13px var(--t);letter-spacing:1px;color:var(--amber);white-space:nowrap}
#seek{width:100%;min-width:40px;accent-color:var(--amber);cursor:pointer}
#skipBtn{white-space:nowrap}
@media(max-width:560px){#seekbar{left:8px;right:8px;bottom:54px;gap:6px;padding:5px 7px}#seekbar label{font-size:11px}#ctl{right:8px;bottom:8px}button{padding:7px 9px;font-size:13px}}
.scr2{position:absolute;inset:0;z-index:30;background:radial-gradient(circle,#253747,#05080d 75%);display:flex;align-items:center;justify-content:center;flex-direction:column;text-align:center;padding:25px}
#ending,#pause{display:none}
h1{font:clamp(48px,10vw,110px) var(--t);letter-spacing:.1em;line-height:1}
.sub{color:#d2a66d;font:clamp(18px,3vw,28px) var(--t);letter-spacing:.4em;margin:14px}
.desc{max-width:600px;color:#c5cbd0;line-height:1.7;margin:12px}
.big{font-size:22px;padding:12px 34px;margin-top:20px}
.hint{font-size:13px;color:#8d98a0;margin-top:14px}

/* Refuerzo cinematográfico: profundidad, polvo, destellos y cámara más viva */
#cam{will-change:transform}
.slot.on{filter:saturate(1.12) contrast(1.06)}
#stage:after{content:"";position:absolute;inset:0;pointer-events:none;z-index:4;
 background:linear-gradient(180deg,#0007 0%,transparent 18%,transparent 72%,#0009 100%),
 radial-gradient(ellipse at center,transparent 48%,#0008 100%)}
#ov:after{content:"";position:absolute;inset:0;pointer-events:none;
 background:repeating-linear-gradient(0deg,#fff000 0 2px,#0000 2px 5px);opacity:.035}
@keyframes impactFlash{0%{opacity:.75}100%{opacity:0}}
.bm{filter:drop-shadow(0 0 24px #ff6b24)}
.heli.damaged{animation:heliFall 2.35s cubic-bezier(.45,.02,.85,.35) forwards!important}
@keyframes heliFall{0%{transform:translate(0,0) rotate(0)}35%{transform:translate(22vw,8vh) rotate(12deg)}
 70%{transform:translate(45vw,34vh) rotate(48deg)}100%{transform:translate(70vw,90vh) rotate(105deg);opacity:0}}
.heli.damaged:after{content:"";position:absolute;left:35px;top:25px;width:48px;height:34px;
 background:radial-gradient(ellipse,#ffb13b99,#ff4a1c55 45%,transparent 72%);filter:blur(5px)}

</style>
</head>
<body>
<div id="movie">
 <div id="stage"><div id="shk"><div id="cam"><div class="slot" id="sl0"></div><div class="slot" id="sl1"></div></div></div>
  <canvas id="pc"></canvas><div id="tint"></div><div id="alarm"></div><div id="vig"></div><div id="ov"></div>
 </div>
 <div class="bar t"></div><div class="bar b"></div>
 <div id="card"></div>
 <div id="top"><span>APOCALYPSE · PROJECT DAWN</span><span id="clock">00:00 / 04:40</span></div>
 <div id="cap"><div id="spk"></div><div id="dlg"></div></div>
 <div id="ctl"><button id="pauseBtn">PAUSE</button><button id="voiceBtn">VOICE</button><button id="soundBtn">SOUND</button><button id="skipBtn">⏩ +10 SEC</button></div>
 <div id="seekbar"><label for="seek">SEEK</label><input id="seek" type="range" min="0" max="330" step="1" value="0" aria-label="Skip forward or rewind the movie"></div>
 <div id="prog"><div id="bar"></div></div>
 <div class="scr2" id="start"><h1>APOCALYPSE</h1><div class="sub">PROJECT DAWN</div><p class="desc">Year 2035. A discovery beneath the ice will change the fate of humanity. A story of survival, family, and hope.</p><button class="big" id="startBtn">START MOVIE</button><p class="hint">Space: pause · Arrow keys: change scenes · SEEK bar or ⏩ +10 SEC: skip ahead · R: restart</p></div>
 <div class="scr2" id="pause"><h1>PAUSE</h1><p class="desc">The story is paused.</p><button class="big" id="resumeBtn">RESUME</button></div>
 <div class="scr2" id="ending"><h1 >THE END</h1><div class="sub">THE RESISTANCE CONTINUES</div><p class="desc">Underground, in small shelters, survivors wait for the day they can return to the surface.</p><button class="big" id="replayBtn">WATCH AGAIN</button></div>
</div>
<script>
const $=id=>document.getElementById(id);
let seed=1;const R=()=>(seed=seed*16807%2147483647)/2147483647;
/* ---------- background generators (SVG) ---------- */
const mount=(f,base,amp,n,sd=3)=>{seed=sd;let p='0,600 ',x=0;for(let i=0;i<=n;i++){p+=`${x},${base-R()*amp} `;x+=1600/n}return `<polygon points="${p}1600,600" fill="${f}"/>`};
const pines=(f,n,h)=>{seed=5;let s='';for(let i=0;i<n;i++){const x=R()*1600,k=h*(.6+R()*.8);s+=`<polygon points="${x},${600-k} ${x-k*.22},600 ${x+k*.22},600" fill="${f}"/>`}return s};
const city=(sd,f,n,lo,hi,wc,brk)=>{seed=sd;let s='',x=-20;const w=1640/n;for(let i=0;i<n;i++){const bw=w*(.7+R()*.6),h=lo+R()*(hi-lo),y=600-h;
 if(brk&&R()<.55){const a=R()*bw*.6;s+=`<polygon points="${x},600 ${x},${y+30} ${x+a},${y} ${x+bw*.55},${y+50} ${x+bw},${y+10} ${x+bw},600" fill="${f}"/>`}else s+=`<rect x="${x}" y="${y}" width="${bw}" height="${h}" fill="${f}"/>`;
 if(brk>1&&R()<.6){const fx=x+bw*.4,fy=y+20;s+=`<polygon class="fm" points="${fx},${fy+10} ${fx+10},${fy-40} ${fx+22},${fy-8} ${fx+34},${fy-52} ${fx+46},${fy+10}" fill="#ff8a1f"/><polygon class="fm" points="${fx+10},${fy+10} ${fx+22},${fy-24} ${fx+36},${fy+10}" fill="#ffd45a"/>`}
 for(let wy=y+18;wy<580;wy+=26)for(let wx=x+8;wx<x+bw-12;wx+=18)if(R()<(brk?.06:.2))s+=`<rect x="${wx}" y="${wy}" width="7" height="11" fill="${wc}" opacity=".75"/>`;
 x+=bw+4}return s};
const base=()=>`<g fill="#222d38"><rect x="880" y="410" width="300" height="100"/><rect x="940" y="370" width="120" height="50"/></g><g fill="#ffd27a"><rect x="900" y="430" width="30" height="16"/><rect x="950" y="430" width="30" height="16"/><rect x="1000" y="430" width="30" height="16"/><rect x="965" y="385" width="26" height="14"/></g>`;
const tower=sig=>`<path d="M1130 600 L1190 120 L1250 600 M1150 480 H1230 M1162 380 H1218 M1172 290 H1208 M1150 480 L1218 380 M1230 480 L1162 380 M1162 380 L1208 290 M1218 380 L1172 290" stroke="#0b0f14" stroke-width="5" fill="none"/><circle class="blink" cx="1190" cy="116" r="9" fill="#ff3b30"/>${sig?[0,.8,1.6].map(d=>`<circle class="rg" cx="1190" cy="116" r="10" style="animation-delay:${d}s"/>`).join(''):''}`;
const col=()=>`<g class="col" fill="#0b1210">${[0,1,2,3,4,5,6].map(i=>`<rect x="${i*34}" y="574" width="8" height="26"/><circle cx="${i*34+4}" cy="570" r="5"/>`).join('')}</g>`;
const room=(w,p,g,tube,lamp,holo)=>`<rect width="1600" height="600" fill="${w}"/><g fill="${p}">${[0,1,2,3,4,5,6,7].map(i=>`<rect x="${i*210-10}" y="50" width="190" height="400" opacity="${.45+i%2*.25}"/>`).join('')}</g><rect width="1600" height="50" fill="#0008"/><g fill="#0007">${[120,420,1100,1450].map(x=>`<rect x="${x}" width="22" height="300"/>`).join('')}</g>${[140,320,1170,1360].map(x=>`<rect x="${x}" y="240" width="130" height="86" fill="#091119" stroke="#3b4a55" stroke-width="4"/><rect class="scr" x="${x+8}" y="248" width="114" height="70" fill="${g}" opacity=".4"/>`).join('')}${tube?`<rect x="690" y="110" width="220" height="400" rx="40" fill="${g}" opacity=".2" stroke="#a9bfcc" stroke-width="6"/><ellipse class="orb" cx="800" cy="340" rx="40" ry="56" fill="${g}"/>`:''}${lamp?`<polygon points="760,0 840,0 1050,600 550,600" fill="#ffc46b" opacity=".11"/><circle cx="800" cy="28" r="15" fill="#ffe0a8"/>`:''}${holo?`<circle cx="800" cy="300" r="95" fill="none" stroke="${g}" stroke-width="3" opacity=".8"/><ellipse class="gl" cx="800" cy="300" rx="95" ry="95" fill="none" stroke="${g}" stroke-width="2"/><ellipse cx="800" cy="300" rx="95" ry="30" fill="none" stroke="${g}" stroke-width="2"/>`:''}`;
const smoke=()=>[300,700,1100,1400].map(x=>`<ellipse class="sk" cx="${x}" cy="300" rx="70" ry="160" fill="#140d0c" opacity=".6" style="animation-delay:${x%7}s"/>`).join('');
const CT=[[340,200],[200,210],[250,280],[400,440],[740,150],[765,175],[790,150],[900,130],[830,260],[770,320],[840,420],[1050,260],[1030,230],[1200,170],[1330,190],[1340,460]];
const mapSvg=n=>`<rect width="1600" height="600" fill="#070d14"/><g fill="#1b2a36" stroke="#2c4152" stroke-width="3"><polygon points="140,110 330,90 420,150 380,250 330,300 260,330 220,260 150,200"/><polygon points="330,340 400,330 440,400 400,520 350,530 330,430"/><polygon points="720,120 820,100 860,150 800,200 740,190"/><polygon points="740,230 860,220 900,320 850,460 790,470 740,340"/><polygon points="880,100 1250,90 1380,170 1300,290 1150,300 1000,260 900,200"/><polygon points="1230,400 1370,390 1400,470 1280,490"/></g>${CT.map(([x,y],i)=>i<n?`<circle cx="${x}" cy="${y}" r="9" fill="#ff3b30"/><circle class="rr" cx="${x}" cy="${y}" r="9" style="animation-delay:${i*.2}s"/>`:`<circle cx="${x}" cy="${y}" r="6" fill="#ffd27a"/>`).join('')}`;
const MP=n=>({s:['#070d14','#070d14'],full:1,meet:1,far:()=>mapSvg(n),g:['#0000','#0000'],fx:'',t:`rgba(255,40,30,${n/100})`,f:55+n});
const RM=c=>({s:['#0a0f14','#0a0f14'],full:1,fx:'',...c});
const ruinFar=(c1,c2,fog)=>city(21,c2,16,120,300,'#ffcf7a',1)+city(11,c1,12,180,440,'#ffcf7a',1)+(fog?`<rect y="230" width="1600" height="370" fill="#aab5ba" opacity=".28"/>`:'');
/* ---------- scenes ---------- */
const SETS={
ice:{s:['#050f22','#1f4468','#a9c4d8'],stars:1,sun:[76,30,'#f4f8ff',60,.55],far:()=>mount('#7f9fb8',350,170,8)+mount('#c9dbe8',430,110,11)+base(),g:['#dde9f1','#8aa2b4'],fx:'snow',t:'rgba(150,190,240,.08)',f:55},
lab:RM({far:()=>room('#0d1a24','#142836','#6ce9ff',0),g:['#1b252d','#0b1014'],t:'rgba(80,200,255,.06)',f:60}),
labglow:RM({far:()=>room('#0d1a24','#142836','#6dff9a',1),g:['#1b252d','#0b1014'],t:'rgba(80,255,150,.09)',f:70}),
labalarm:RM({far:()=>room('#1a0d10','#2c1519','#ff4b3a',1),g:['#2a1a1c','#100809'],t:'rgba(255,40,30,.10)',f:95}),
storm:{s:['#04070d','#142033','#3b4c63'],far:()=>mount('#1d2938',360,160,9)+mount('#2a3a4d',440,100,12)+base(),g:['#aebccb','#4d5c6c'],fx:'rain',t:'rgba(20,40,80,.28)',f:60},
city:{s:['#1c2a3f','#6c6272','#d08b5f'],sun:[25,45,'#ffb97a',90,.5],far:()=>city(21,'#27323f',18,140,330,'#ffcf7a',0)+city(11,'#141c25',12,200,460,'#ffd68a',0),g:['#3a3c40','#121517'],fx:'ash',t:'rgba(255,150,90,.06)',f:60},
cityburn:{s:['#2a0f10','#9a3a1c','#ff9a3c'],far:()=>city(21,'#3a1c1a',16,140,320,'#ffcf7a',1)+city(11,'#1a0d0d',12,200,460,'#ff9a3c',2)+smoke(),g:['#3a2a25','#120c0b'],fx:'ember',t:'rgba(255,80,20,.16)',f:75},
ruins:{s:['#121a26','#59646d','#9ba1a3'],far:()=>ruinFar('#1b2229','#2b343b'),g:['#3b3d3e','#111415'],fx:'ash',t:'rgba(100,120,130,.12)',f:50},
ruinsfog:{s:['#1f2a35','#7c898f','#bcc5c8'],far:()=>ruinFar('#2a343b','#4a565d',1),g:['#4a4c4d','#1a1d1e'],fx:'ash',t:'rgba(170,185,190,.2)',f:50},
apoc:{s:['#2a0508','#7a1a10','#e0601c'],sun:[50,50,'#ff5a1f',170,.9],far:()=>city(21,'#2a0f0f',16,140,320,'#ff9a3c',2)+city(11,'#120808',12,200,470,'#ff9a3c',2)+smoke(),g:['#2a1512','#0c0606'],fx:'ember',t:'rgba(255,60,20,.2)',f:90},
bunker:RM({far:()=>room('#14181c','#1c2228','#ffc46b',0,1),g:['#22262a','#0a0c0e'],t:'rgba(255,170,80,.1)',f:45}),
map1:MP(3),map2:MP(8),map3:MP(12),map4:MP(14),map5:MP(16),
road:{s:['#0b1220','#2a3550','#5a6a80'],stars:1,far:()=>city(33,'#141b25',10,90,220,'#ffcf7a',0)+mount('#18222c',420,60,12,9),g:['#3a3c40','#101214'],fx:'rain',t:'rgba(40,70,120,.2)',f:58},
hosp:RM({far:()=>room('#16222a','#1f3340','#9fe8ff',0),g:['#c9d3d8','#7a878f'],t:'rgba(160,230,255,.08)',f:58}),
dusk:{s:['#2a1b3d','#c25a4a','#ffb766'],sun:[50,54,'#ffd08b',130,1],far:()=>ruinFar('#1a1420','#3a2a38'),g:['#4a3a38','#171214'],fx:'dust',t:'rgba(255,140,80,.14)',f:65},
shelter:RM({far:()=>room('#1a1612','#261f19','#ffc46b',0,1),g:['#2a231d','#0e0c0a'],t:'rgba(255,180,90,.08)',f:50}),
holo:RM({far:()=>room('#101820','#18242f','#6ce9ff',0,0,1),g:['#1a232b','#0b1014'],t:'rgba(80,200,255,.10)',f:60}),
tower:{s:['#03060c','#0d1b2b','#27384a'],stars:1,far:()=>city(21,'#11171f',14,120,300,'#ffcf7a',1)+tower(0),g:['#2a2f33','#0b0d0f'],fx:'ash',t:'rgba(40,80,140,.16)',f:55},
towersig:{s:['#03060c','#0d2438','#2a4a66'],stars:1,far:()=>city(21,'#11171f',14,120,300,'#ffcf7a',1)+tower(1),g:['#2a2f33','#0b0d0f'],fx:'dust',t:'rgba(100,200,255,.14)',f:85},
dawn0:{s:['#16223a','#8a5b6a','#f0a35e'],stars:1,sun:[50,58,'#ffb15e',110,1],far:()=>mount('#2a3a3c',380,90,10)+pines('#18251f',40,150)+col(),g:['#2d3a2a','#121a14'],fx:'dust',t:'rgba(255,150,90,.10)',f:50},
dawn1:{s:['#35577e','#e0a086','#ffd08a'],sun:[50,48,'#ffd9a0',120,1],far:()=>mount('#3b5a4c',380,90,10)+pines('#1f3a2b',40,150)+col(),g:['#4a6a3a','#1c2e1e'],fx:'dust',t:'rgba(255,200,140,.10)',f:55},
dawn2:{s:['#5f9bd0','#f3c98b','#fff0c4'],sun:[50,38,'#fff3c6',140,1],far:()=>mount('#5b8a62',380,90,10)+pines('#2d5a3a',40,150)+col(),g:['#6a9a48','#2c4a2a'],fx:'dust',t:'rgba(255,230,160,.12)',f:60}
};
function build(s){return `<div class="sky" style="background:linear-gradient(${s.s.join(',')})"></div>${s.stars?'<div class="stars"></div>':''}${s.sun?`<div class="sun" style="left:${s.sun[0]}%;top:${s.sun[1]}%;width:${s.sun[3]}px;height:${s.sun[3]}px;background:${s.sun[2]};box-shadow:0 0 ${s.sun[3]*1.6}px ${s.sun[3]*.5}px ${s.sun[2]}88;opacity:${s.sun[4]}"></div>`:''}<svg class="far ${s.full?'full':''}" viewBox="0 0 1600 600" preserveAspectRatio="${s.meet?'xMidYMid meet':'xMidYMax slice'}">${s.far()}</svg><div class="gnd" style="background:linear-gradient(${s.g[0]},${s.g[1]})"></div>`}
/* ---------- personajes ---------- */
const TK=`<div class="fig"><i class="sh" style="left:20px;width:220px"></i><i class="trk"></i><i class="hul"></i><i class="tur"></i><i class="brl"></i><i class="mf2"></i></div>`,TR=`<div class="fig"><i class="sh" style="left:10px;width:190px"></i><i class="tbd"></i><i class="tcb"><i class="tw"></i></i><i class="tst"></i><i class="tgn"><i class="mf"></i></i><i class="whl" style="left:22px"></i><i class="whl" style="left:130px"></i></div>`;
const Cv=(t,h,n)=>({n,k:'civ',sk:'#c9946f',top:t,pa:'#3a3a48',hr:h,h:'',o:''});
const Zm=t=>({n:'',k:'zom',sk:'#8fa882',top:t,pa:'#2f3236',hr:'#1d1f1b',h:'',o:''}),So=n=>({n,k:'sol',sk:'#b98a66',top:'#4b5a3a',pa:'#3a4430',hr:'#2a2a24',h:'<i class="hl"></i>',o:'<i class="gn"><i class="mf"></i></i>'});
const CH={
mateo:{n:'MATEO',sk:'#c08a66',top:'#d77b38',pa:'#2f3b4a',hr:'#2a211e',h:'',o:'<i class="bp"></i>'},
luna:{n:'LUNA',sk:'#c9946f',top:'#2f66a8',pa:'#3a3340',hr:'#3a2418',h:'<i class="pt"></i>',o:''},
bruno:{n:'BRUNO',sk:'#a97855',top:'#3f6b4a',pa:'#2b2f2a',hr:'#1c1715',h:'<i class="cp"></i>',o:''},
vega:{n:'DR. VEGA',sk:'#d1a07f',top:'#e9ebe4',pa:'#4a4f5c',hr:'#bcbcbc',h:'<i class="bn"></i>',o:''},
sol1:So('SGT. RAMOS'),sol2:So('SOLDIER'),sol3:So('SOLDIER'),zom1:Zm('#4a4540'),zom2:Zm('#5a3a3a'),zom3:Zm('#3a4a5a'),zom4:Zm('#55503a'),zom5:Zm('#4a3a4a'),zom6:Zm('#4b5a3a'),
civ1:Cv('#c43b5a','#2a1a14','MARTHA'),civ2:Cv('#e0b73a','#5a3a20','ELIAS'),civ3:Cv('#3aa0a0','#111','ROSE'),
rojas:{n:'DR. ROJAS',k:'sci',sk:'#b88a6a',top:'#e9ebe4',pa:'#4a4f5c',hr:'#2a2a2a',h:'',o:''},kim:{n:'DR. KIM',k:'sci',sk:'#d9b08c',top:'#f4f4f0',pa:'#3a3f4c',hr:'#141414',h:'<i class="bn"></i>',o:''},paz:{n:'TECH. PAZ',k:'',sk:'#a97855',top:'#3a6ea5',pa:'#2b2f3a',hr:'#3a2a1a',h:'',o:''},
tank1:{n:'',k:'veh tank',v:TK},tank2:{n:'',k:'veh tank',v:TK},truck1:{n:'',k:'veh truck',v:TR},truck2:{n:'',k:'veh truck',v:TR}};
const COL={'DR. VEGA':'#9fe3ff',MATEO:'#ffb36b',LUNA:'#8fb8ff',BRUNO:'#9be28f',NARRATOR:'#f2c27a','DR. ROJAS':'#ffd27a','DR. KIM':'#c8a2ff','TECH. PAZ':'#9be2d0',MARTHA:'#ff9ab0',ELIAS:'#ffe07a',ROSE:'#8fe8e8',REPORTER:'#ff8a7a','SGT. RAMOS':'#d6e08a',SOLDIER:'#d6e08a'};
for(const id in CH){const c=CH[id];$('cam').insertAdjacentHTML('beforeend',`<div class="ch off ${id}" id="c_${id}" style="--sk:${c.sk};--top:${c.top};--pa:${c.pa};--hr:${c.hr}"><div class="tag" style="color:${COL[c.n]}">${c.n}</div><div class="fig"><i class="sh"></i><i class="leg l"></i><i class="leg r"></i>${c.o}<i class="arm l"><b></b></i><i class="tor"></i><i class="arm r"><b></b></i><i class="hd"><i class="hr"></i><i class="ey"></i><i class="mo"></i>${c.h}</i></div></div>`)}
for(const id in CH)if(CH[id].v)$('c_'+id).innerHTML=CH[id].v;
/* ---------- script: [second, speaker, dialogue, setting, options] ---------- */
const N='NARRATOR',V='DR. VEGA',M='MATEO',L='LUNA',B='BRUNO',RA='SGT. RAMOS';
const GW=['sol1','sol2','sol3','truck1','tank1','tank2'],SO=['sol1','sol2','sol3'],ZB=['zom1','zom2','zom3','zom4','zom5'];
const LC={civ1:[8,1],rojas:[17,1],vega:[27,1],kim:[66,-1],paz:[76,-1],civ2:[86,-1],civ3:[94,-1]},LW=['civ1','rojas','civ2','civ3','paz','kim'],SC={vega:'scared',rojas:'scared',kim:'scared',paz:'scared',civ1:'scared',civ2:'scared',civ3:'scared'};
const S=[
{t:'DAWN LABORATORY',cast:LC,work:LW,l:[
[0,'DR. VEGA','Year 2035. We are beneath the ice at Dawn Base, studying what the Earth has kept hidden for millennia.','ice',{c:[],cam:[1.25,-30,0]}],
[7,'DR. ROJAS','Six months ago, while drilling through the glacier, we extracted a sample containing an unknown microorganism.','lab',{cam:[1.05,0,0]}],
[15,'DR. KIM','It had been frozen for twelve thousand years. When it thawed, it began to move and multiply.','labglow',{cam:[1.3,-40,10]}],
[23,'DR. VEGA','We believed it could cure diseases. That is why we called it Project Dawn: a new beginning.','labglow',{cam:[1.5,-60,10],a:{vega:'look'}}]]},
{t:'THE SAMPLE',cast:LC,work:LW,l:[
[0,'DR. ROJAS','Look at the microscope. It enters a living cell and completely rewrites it.','lab',{cam:[1.1,0,0]}],
[7,'DR. KIM','It repairs damaged tissue and speeds up the heart. In mice, it cured every illness within hours.','labglow',{cam:[1.25,-30,0]}],
[15,'TECH. PAZ','But there is a problem. The revived cells lose consciousness. All that remains is hunger.','labglow',{cam:[1.3,40,0]}],
[23,'DR. VEGA','The subjects attack and bite. The infection spreads through saliva and blood.','labglow',{cam:[1.5,0,10],a:{vega:'scared'}}]]},
{t:'THE ALERT',cast:{...LC,bruno:[56,-1]},work:LW,l:[
[0,'BRUNO','Doctor, the containment unit is losing temperature. The storm knocked out the main power supply.','labalarm',{al:1,cam:[1.1,0,0],fx:'bolt'}],
[7,'DR. VEGA','Seal the containment unit! If the temperature rises, the microorganism will wake up!','labalarm',{al:1,fx:'shake',a:SC,cam:[1.2,0,0]}],
[15,'DR. KIM','The system is not responding! The glass is breaking! Evacuate the laboratory!','labalarm',{al:1,fx:'shake',a:SC,cam:[1.35,40,0]}],
[23,'BRUNO','Get out now! I will seal the door! Run! Move!','labalarm',{al:1,fx:'boom',a:SC,cam:[1.1,0,0]}]]},
{t:'THE OUTBREAK',cast:{vega:[30,1],rojas:[20,1],kim:[70,-1],zom1:[56,-1]},l:[
[0,'DR. VEGA','A technician was bitten. Ten minutes later, he was no longer himself.','labalarm',{al:1,a:{vega:'scared',rojas:'scared',kim:'scared'},m:{zom1:[64,-1]},cam:[1.2,0,0]}],
[7,'DR. ROJAS','He escaped the base before we could stop him and reached the nearest town.','road',{c:[],cam:[1.15,0,0],fx:'bolt'}],
[15,'DR. KIM','Within a week, the entire town was infected. Then they followed the highway into the cities.','hosp',{c:[],al:1,cam:[1.3,-30,0]}],
[23,'DR. VEGA','We called the army, but it was already too late to warn the world. It had all begun.','road',{c:[],cam:[1,0,0]}]]},
{t:'THE SOLDIERS ARRIVE',cast:{sol1:[8,1],sol2:[15,1],sol3:[21,1],truck1:[-30,1],tank1:[-60,1],tank2:[-90,1],zom1:[112,-1],zom2:[120,-1],zom3:[128,-1],zom4:[104,-1],zom5:[136,-1]},l:[
[0,RA,'Alpha convoy entering the city. Trucks up front, tanks covering the rear.','city',{c:GW,m:{truck1:[30,1],tank1:[52,1],tank2:[74,1]},cam:[1.05,0,0]}],
[7,'SOLDIER','Sergeant, thousands are coming down North Avenue. They keep coming even when we shoot them!','cityburn',{c:[...GW,...ZB],a:{tank1:'shoot',tank2:'shoot',truck1:'shoot'},m:{zom1:[96,-1],zom2:[102,-1],zom3:[108,-1],zom4:[90,-1],zom5:[114,-1]},fx:'barrage',cam:[1.2,-70,0]}],
[15,RA,'Tanks, open fire! Trucks, cover the flank! Do not let them through!','cityburn',{c:[...GW,...ZB],a:{sol1:'shoot',sol2:'shoot',sol3:'shoot',tank1:'shoot',tank2:'shoot',truck1:'shoot',zom4:'dead',zom5:'dead'},m:{zom1:[84,-1],zom2:[90,-1],zom3:[96,-1]},fx:'gun',cam:[1.3,-90,0]}],
[23,RA,'Hold the line! This city will not fall today! Do you hear me? It will not fall!','cityburn',{c:[...GW,...ZB],al:1,a:{sol1:'shoot',sol2:'scared',tank1:'shoot',tank2:'dead',zom1:'dead'},m:{zom2:[72,-1],zom3:[80,-1]},fx:'boom',cam:[1.4,-110,10]}]]},
{t:'THE TOWNS FALL',cast:{civ1:[22,1],civ2:[32,1],civ3:[42,1],sol1:[12,1],sol2:[62,1],zom1:[112,-1],zom2:[120,-1],zom3:[128,-1],zom4:[104,-1],zom5:[136,-1]},l:[
[0,'MARTHA','Do you hear that? They are coming down the road. Close the town gates!','cityburn',{c:['civ1','civ2','civ3'],a:{civ1:'run',civ2:'run',civ3:'run'},m:{civ1:[60,1],civ2:[70,1],civ3:[80,1]},fx:'heli',cam:[1.1,0,0]}],
[7,'ELIAS','There are hundreds of them! They keep coming no matter what we do! I have never seen anything like this!','apoc',{c:['civ1','civ2','civ3','zom1','zom2','zom3'],a:{civ1:'scared',civ2:'scared',civ3:'scared'},m:{zom1:[67,-1],zom2:[87,-1],zom3:[75,-1]},fx:'collapse',cam:[1.25,-50,0]}],
[15,'ROSE','Help! We are under attack! Get to the truck! Run!','apoc',{c:['civ1','civ2','civ3','zom1','zom2','zom3'],al:1,a:{civ1:'down',civ3:'down',civ2:'run',zom1:'bite',zom2:'bite',zom3:'bite'},m:{civ2:[-10,-1]},fx:'crash',cam:[1.45,-90,10]}],
[23,RA,'It is happening in every town! I have lost my men! We cannot stop them anymore!','apoc',{c:['sol1','sol2','zom1','zom3','zom4'],al:1,a:{sol1:'shoot',sol2:'down',zom1:'bite',zom3:'bite',zom4:'run'},m:{zom4:[40,-1]},fx:'gun+collapse',cam:[1.2,-30,0]}]]},
{t:'THE WORLD FALLS',cast:{},l:[
[0,'REPORTER','Breaking news: the infection has reached four continents. All airports are closed.','map1',{c:[],cam:[1,0,0]}],
[7,'REPORTER','London, Paris, and Berlin are calling for help. Hospitals have collapsed, and police are retreating.','map2',{c:[],cam:[1.6,0,60]}],
[15,'REPORTER','Across Asia, millions are fleeing toward the coast. Tokyo and Beijing are no longer responding by radio.','map3',{c:[],cam:[1.6,-380,40]}],
[23,'REPORTER','New York, Cairo, Sydney... infected people are in every major city in the world.','map4',{c:[],cam:[1,0,0],fx:'shake'}]]},
{t:'THE RESISTANCE',cast:{sol1:[8,1],sol2:[15,1],sol3:[21,1],truck1:[-30,1],tank1:[-60,1],tank2:[-90,1],zom1:[112,-1],zom2:[120,-1],zom3:[128,-1],zom4:[104,-1],zom5:[136,-1]},l:[
[0,RA,'Europe and Asia are holding out with us. The armies of the world are fighting together!','ruinsfog',{c:GW,m:{truck1:[30,1],tank1:[52,1],tank2:[74,1]},cam:[1.05,0,0]}],
[7,'SOLDIER','The tanks are destroying the bridges! That should slow them down!','cityburn',{c:[...GW,...ZB],a:{tank1:'shoot',tank2:'shoot',truck1:'shoot'},m:{zom1:[96,-1],zom2:[102,-1],zom3:[108,-1],zom4:[90,-1],zom5:[114,-1]},fx:'barrage',cam:[1.2,-70,0]}],
[15,RA,'Planes, tanks, missiles! Use everything we have! Do not hold back!','cityburn',{c:[...GW,...ZB],a:{sol1:'shoot',sol2:'shoot',sol3:'shoot',tank1:'shoot',tank2:'shoot',zom4:'dead'},m:{zom1:[82,-1],zom2:[88,-1],zom3:[94,-1],zom5:[100,-1]},fx:'gun',cam:[1.3,-90,0]}],
[23,'SOLDIER','We are out of ammo! They are surrounding us, Sergeant! Fall back! Fall back!','cityburn',{c:[...GW,...ZB],al:1,a:{sol1:'scared',sol2:'scared',tank1:'dead',tank2:'shoot',zom1:'dead'},m:{zom2:[64,-1],zom3:[72,-1]},fx:'boom',cam:[1.4,-110,10]}]]},
{t:'THE CAPITALS FALL',cast:{},l:[
[0,'REPORTER','Washington, Moscow, and Beijing have fallen. Governments are taking shelter underground.','map5',{c:[],cam:[1.1,0,0],fx:'shake'}],
[7,'REPORTER','The last armies are holding the coastlines, but they are running out of ammunition.','ruinsfog',{c:[],cam:[1.2,-30,0]}],
[15,'REPORTER','If anyone can hear us, find an underground shelter. It is our only hope.','tower',{c:[],cam:[1.3,-100,0]}],
[23,'REPORTER','This is our final transmission. May God protect you all.','ruins',{c:[],cam:[1,0,0]}]]},
{t:'THE SHELTERS',cast:{mateo:[14,1],luna:[24,1],civ1:[40,1],civ3:[56,-1],bruno:[68,-1],vega:[80,-1]},l:[
[0,'BRUNO','We are safe down here. The doors are made of steel, and we have not seen the sun in weeks.','shelter',{cam:[1.1,0,0]}],
[7,'MARTHA','There are forty of us in this bunker. We ration water, food, and power to survive.','shelter',{cam:[1.25,-30,0]}],
[15,'MATEO','The infected pound on the door every night, but they cannot get in. We have been here for three months.','bunker',{fx:'shake',a:{luna:'scared',civ3:'scared'},cam:[1.3,20,0]}],
[23,'LUNA','There are other small shelters all over the world. As long as even one remains, we will not give up.','bunker',{cam:[1.1,0,0]}]]},
{t:'SURVIVAL',cast:{mateo:[14,1],luna:[24,1],civ1:[40,1],civ3:[56,-1],bruno:[68,-1],vega:[80,-1]},l:[
[0,'DR. VEGA','I am studying the original sample. If we find a way to stop the infection, we may be able to take our world back.','holo',{a:{vega:'point'},cam:[1.25,0,0]}],
[7,'BRUNO','I will watch the entrance. Every night I count the knocks on the door, and every night there are more.','shelter',{fx:'shake',cam:[1.3,60,0]}],
[15,'MATEO','Luna, do not be afraid. As long as we stay together, we will make it through another day.','bunker',{a:{mateo:'hug',luna:'hug'},m:{mateo:[19,1],luna:[24,1]},cam:[1.6,-60,10]}],
[23,'LUNA','We will survive. No one knows for how long, but hope is still alive beneath the ground.','bunker',{a:{mateo:'hug',luna:'hug'},cam:[1,0,0]}]]}
];
/* ---------- state ---------- */
let el=0,play=false,pau=false,last=0,sc=-1,li=-1,snd=true,au,o1,o2,beatTimer=null,K=1,cz=1,cx=0,cy=0,tz=1,tx=0,ty=0,slot=0,cur='',pk='',parts=[],tok=0;
const cv=$('pc'),g2=cv.getContext('2d'),CNT={snow:160,rain:220,ash:120,ember:70,dust:80};
function rs(){cv.width=innerWidth;cv.height=innerHeight;K=Math.max(.6,Math.min(1.5,innerHeight/720));$('stage').style.setProperty('--k',K);$('cam').style.setProperty('--k',K)}
addEventListener('resize',rs);rs();
const mkp=()=>({x:Math.random()*cv.width,y:Math.random()*cv.height,z:Math.random(),p:Math.random()*6});
function ptick(dt,t){g2.clearRect(0,0,cv.width,cv.height);if(!pk)return;const W=cv.width,H=cv.height,s=t/1000;
 for(const p of parts){let a=.7;g2.fillStyle='#fff';
  if(pk==='snow'){p.y+=(40+60*p.z)*dt;p.x+=Math.sin(s+p.p)*20*dt;g2.beginPath();g2.arc(p.x,p.y,1+2*p.z,0,7);g2.fill()}
  else if(pk==='rain'){p.y+=900*dt;p.x-=140*dt;g2.strokeStyle='#bcd2ee88';g2.beginPath();g2.moveTo(p.x,p.y);g2.lineTo(p.x+4,p.y-16);g2.stroke()}
  else if(pk==='ash'){p.y+=(15+25*p.z)*dt;p.x+=(20+10*Math.sin(s+p.p))*dt;g2.globalAlpha=.5;g2.fillStyle='#c9cfd2';g2.fillRect(p.x,p.y,1+2*p.z,1+2*p.z);g2.globalAlpha=1}
  else if(pk==='ember'){p.y-=(30+60*p.z)*dt;p.x+=Math.sin(s*2+p.p)*18*dt;g2.fillStyle=p.z>.5?'#ffb13b':'#ff5a1f';g2.beginPath();g2.arc(p.x,p.y,1+2*p.z,0,7);g2.fill()}
  else{p.y-=6*dt;p.x+=10*dt;g2.globalAlpha=.3+.4*Math.abs(Math.sin(s+p.p));g2.fillStyle='#ffe2a0';g2.beginPath();g2.arc(p.x,p.y,1+2*p.z,0,7);g2.fill();g2.globalAlpha=1}
  if(p.y>H)p.y=-10;if(p.y<-10)p.y=H;if(p.x>W)p.x=0;if(p.x<0)p.x=W}}
function setBg(k){if(k===cur)return;cur=k;const s=SETS[k];slot^=1;const a=$('sl'+slot),b=$('sl'+(slot^1)),my=++tok;
 a.innerHTML=build(s);a.style.zIndex=2;b.style.zIndex=1;a.classList.add('on');
 setTimeout(()=>{if(my===tok)b.classList.remove('on')},1150);
 $('tint').style.background=s.t;pk=s.fx;parts=pk?Array.from({length:CNT[pk]},mkp):[];mood(s.f)}
function move(c,[x,d],mode){c.style.transitionDuration=(mode==='run'?'1.45s':'2.65s')+',.8s';c.style.left=x+'%';if(d)c.style.setProperty('--d',d);c.classList.add(mode);clearTimeout(c._t);c._t=setTimeout(()=>c.classList.remove(mode),mode==='run'?1550:2750)}
function scene(i){sc=i;li=-1;const s=S[i];
 for(const id in CH){const c=$('c_'+id);clearTimeout(c._t);c.style.transition='none';c.className='ch '+(CH[id].k||'')+' '+id+(s.cast[id]?'':' off');if(s.cast[id]){c.style.left=s.cast[id][0]+'%';c.style.setProperty('--d',s.cast[id][1])}void c.offsetWidth;c.style.transition='';c.style.transitionDuration=''}
 const cd=$('card');cd.textContent=s.t;cd.classList.remove('go');void cd.offsetWidth;cd.classList.add('go')}
function line(si,i){li=i;const s=S[si],[t,sp,,set,o={}]=s.l[i];
 $('spk').textContent=sp;$('spk').style.color=COL[sp]||'#f2c27a';setBg(set);speak(sp,s.l[i][2],(s.l[i+1]?s.l[i+1][0]:30)-t);
 const vis=o.c||Object.keys(s.cast);
 for(const id in CH){const c=$('c_'+id),a=o.a&&o.a[id],m=o.m&&o.m[id];
  c.classList.toggle('off',!vis.includes(id)||!s.cast[id]);
  c.classList.remove('talk','walk','run','scared','point','hug','look','sil','shoot','bite');
  if(m)move(c,m,a==='run'?'run':'walk');
  if(a&&a!=='run'&&a!=='walk')c.classList.add(a);if(['scared','down','bite'].includes(a))c.classList.add('panic');
  if(s.work&&s.work.includes(id)&&!a&&CH[id].n!==sp)c.classList.add('work');if(CH[id].n===sp)c.classList.add('talk')}
 [tz,tx,ty]=o.cam||[1,0,0];$('alarm').classList.toggle('on',!!o.al);if(o.fx)o.fx.split('+').forEach(fxo)}
function fxo(k){const add=(cls,ms)=>{const d=document.createElement('div');d.className=cls;$('ov').appendChild(d);setTimeout(()=>d.remove(),ms)};
 if(k==='flash')add('fsh',900);if(k==='shake')shk();
 const at=(cls,x,ms)=>{const d=document.createElement('div');d.className=cls;if(x!=null)d.style.left=x+'%';$('cam').insertBefore(d,$('cam').children[2]);setTimeout(()=>d.remove(),ms);return d};
 if(k==='heli'){
  const h=at('heli',null,7600);h.style.top=(12+Math.random()*12)+'%';
  h.innerHTML='<i></i><b></b><u></u><span class="smoke"></span>';
  setTimeout(()=>{if(!h.isConnected)return;h.classList.add('damaged');shk();hit();
    setTimeout(()=>{add('bm',1600);shk();hit()},2300)},1050);
}
 if(k==='crash'){at('pl',null,2400);setTimeout(()=>{add('bm',1600);shk();hit()},2100)}
 if(k==='collapse'){const x=12+Math.random()*70;const b=at('bld',x,3000);setTimeout(()=>{at('dst',x,2500);shk();hit();add('fsh or',700)},1450)}
 if(k==='barrage'){shk();for(let i=0;i<7;i++)setTimeout(()=>{const d=document.createElement('div');d.className='bm';d.style.left=(12+Math.random()*76)+'%';d.style.top=(34+Math.random()*22)+'%';d.style.scale='.5';$('ov').appendChild(d);setTimeout(()=>d.remove(),1700);hit()},i*450)}
 if(k==='gun')for(let i=0;i<16;i++)setTimeout(()=>{const d=document.createElement('div');d.className='trc';d.style.top=(52+Math.random()*16)+'%';d.style.left='28%';$('ov').appendChild(d);setTimeout(()=>d.remove(),500);if(i%4===0)hit()},i*140);
 if(k==='boom'){add('fsh or',900);add('bm',1600);shk();hit();setTimeout(()=>shk(),260)}
 if(k==='bolt'){[0,220,430].forEach(d=>setTimeout(()=>add('fsh bl',700),d));hit()}}
function shk(){const e=$('shk');e.classList.remove('s');void e.offsetWidth;e.classList.add('s')}
function update(){const si=Math.min(10,el/30|0);if(si!==sc)scene(si);
 const loc=el-si*30,L=S[si].l;let i=0;L.forEach((l,k)=>{if(loc>=l[0])i=k});if(i!==li)line(si,i);
 $('dlg').textContent=L[i][2].slice(0,Math.floor((loc-L[i][0])*(vOn&&window.speechSynthesis?23:36)));
 $('bar').style.width=(el/330*100)+'%';
 $('seek').value=Math.min(330,Math.floor(el));
 const m=el/60|0,s=el%60|0;$('clock').textContent=`${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')} / 04:40`;
 if(el>=330)finish()}
function loop(t){const dt=Math.min(.05,(t-(last||t))/1000);last=t;const run=play&&!pau;
 if(run){el+=dt*1.18;update();if(cur==='storm'&&Math.random()<dt*.35)fxo('bolt');if(/burn|apoc/.test(cur)&&Math.random()<dt*.1)fxo(['crash','heli','collapse'][Math.random()*3|0])}
 cz+=(tz-cz)*.02;cx+=(tx-cx)*.02;cy+=(ty-cy)*.02;const sw=Math.sin(t/3500)*5;
 $('cam').style.transform=`translate(${cx+sw}px,${cy}px) scale(${cz})`;$('stage').style.setProperty('--px',(cx+sw)+'px');
 ptick(run?dt:0,t);requestAnimationFrame(loop)}
/* ---------- audio ---------- */
function aStart(){if(!snd)return;try{au=new AudioContext();const m=au.createGain();m.gain.value=.13;m.connect(au.destination);const f=au.createBiquadFilter();f.type='lowpass';f.frequency.value=520;f.connect(m);
 o1=au.createOscillator();o2=au.createOscillator();o1.type='sawtooth';o2.type='sine';o1.frequency.value=55;o2.frequency.value=82;const g=au.createGain();g.gain.value=.5;o1.connect(g);o2.connect(g);g.connect(f);o1.start();o2.start();
 const lf=au.createOscillator(),lg=au.createGain();lf.frequency.value=.22;lg.gain.value=190;lf.connect(lg);lg.connect(f.frequency);lf.start();
  // Pulso grave tipo latido, sincronizado con la música de tensión.
  const pulse=()=>{if(!au||!snd)return;const o=au.createOscillator(),g=au.createGain();o.type='sine';o.frequency.value=48;g.gain.setValueAtTime(.0001,au.currentTime);g.gain.exponentialRampToValueAtTime(.28,au.currentTime+.035);g.gain.exponentialRampToValueAtTime(.0001,au.currentTime+.34);o.connect(g);g.connect(au.destination);o.start();o.stop(au.currentTime+.36)};
  beatTimer=setInterval(pulse,640);
}catch(e){}}
function stopAudio(){if(beatTimer){clearInterval(beatTimer);beatTimer=null}if(au){au.close();au=null;o1=o2=null}}
function mood(f){if(au&&o1){o1.frequency.setTargetAtTime(f,au.currentTime,1.1);o2.frequency.setTargetAtTime(f*1.5,au.currentTime,1.1);
  const intense=/burn|apoc|alarm|ruins/i.test(cur);au.destination;}}
function hit(){if(!au||!snd)return;try{const n=au.sampleRate*1.2,b=au.createBuffer(1,n,au.sampleRate),d=b.getChannelData(0);for(let i=0;i<n;i++)d[i]=(Math.random()*2-1)*Math.pow(1-i/n,3);
 const s=au.createBufferSource(),f=au.createBiquadFilter(),g=au.createGain();f.type='lowpass';f.frequency.value=700;g.gain.value=.5;s.buffer=b;s.connect(f);f.connect(g);g.connect(au.destination);s.start()}catch(e){}}
/* ---------- controls ---------- */
const FEM=['DR. VEGA','LUNA','DR. KIM','MARTHA','ROSE','REPORTER'],VP={'DR. ROJAS':.8,BRUNO:.5,MATEO:.95,'SGT. RAMOS':.45,SOLDIER:.7,'ELIAS':.65};
let vOn=true;

let cachedEnglishVoices=[];
function loadSpanishVoices(){
 if(!window.speechSynthesis)return;
 cachedEnglishVoices=speechSynthesis.getVoices().filter(v=>/^en([-_]|$)/i.test(v.lang));
}
if(window.speechSynthesis){
 loadSpanishVoices();
 speechSynthesis.onvoiceschanged=loadSpanishVoices;
}
function pickV(g){
 const vs=cachedEnglishVoices.length?cachedEnglishVoices:
  (window.speechSynthesis?speechSynthesis.getVoices().filter(v=>/^en/i.test(v.lang)):[]);
 if(!vs.length)return null;
 const female=/samantha|victoria|karen|aria|jenny|ava|zira|female|susan|emma|olivia/i;
 const male=/daniel|david|mark|james|guy|ryan|alex|male|george|thomas|liam/i;
 const preferred=g==='f'
  ? vs.find(v=>female.test(v.name))
  : vs.find(v=>male.test(v.name));
 return preferred||vs.find(v=>/google|microsoft|natural|neural/i.test(v.name))||vs[0];
}
function speak(sp,tx,win){
 if(!vOn||!window.speechSynthesis)return;
 speechSynthesis.cancel();
 const f=FEM.includes(sp),u=new SpeechSynthesisUtterance(tx),v=pickV(f?'f':'m');
 u.lang='en-US';
 if(v){u.voice=v;u.lang=v.lang}
 const basePitch=f?(sp==='LUNA'?1.18:sp==='REPORTER'?0.98:1.08):(VP[sp]||0.88);
 u.pitch=basePitch;
 // A little faster and clearer so each line fits its dialogue window.
 u.rate=Math.max(0.96,Math.min(1.42,tx.length/(win*11.2)));
 u.volume=1;
 speechSynthesis.speak(u);
}
function start(){['start','ending','pause'].forEach(i=>$(i).style.display='none');$('movie').classList.remove('p');
 el=0;sc=-1;li=-1;cur='';play=true;pau=false;stopAudio();aStart();if(window.speechSynthesis)speechSynthesis.cancel();$('pauseBtn').textContent='PAUSE'}
function finish(){play=false;if(window.speechSynthesis)speechSynthesis.cancel();$('ending').style.display='flex';stopAudio()}
function pause(){if(!play)return;pau=!pau;$('pause').style.display=pau?'flex':'none';$('movie').classList.toggle('p',pau);
 $('pauseBtn').textContent=pau?'RESUME':'PAUSE';if(au){pau?au.suspend():au.resume()}if(window.speechSynthesis){pau?speechSynthesis.pause():speechSynthesis.resume()}}
function jump(d){if(!play)return;seekTo(Math.max(0,Math.min(329,(Math.floor(el/30)+d)*30)))}
function seekTo(value){
 if(!play)return;
 el=Math.max(0,Math.min(329,Number(value)||0));
 // Rebuild the scene and restart the voice for the selected point.
 sc=-1;li=-1;
 if(window.speechSynthesis)speechSynthesis.cancel();
 update();
}
$('seek').addEventListener('change',e=>seekTo(e.target.value));
$('skipBtn').onclick=()=>seekTo(Math.min(329,el+10));
$('startBtn').onclick=start;$('replayBtn').onclick=start;$('pauseBtn').onclick=pause;$('resumeBtn').onclick=pause;
$('soundBtn').onclick=()=>{snd=!snd;$('soundBtn').textContent=snd?'SOUND':'MUTED';if(!snd)stopAudio();else if(play&&!pau)aStart()};
$('voiceBtn').onclick=()=>{vOn=!vOn;$('voiceBtn').textContent=vOn?'VOICE':'VOICE OFF';if(!vOn&&window.speechSynthesis)speechSynthesis.cancel()};
addEventListener('keydown',e=>{if(e.code==='Space'){e.preventDefault();pause()}if(e.key.toLowerCase()==='r')start();if(e.key==='ArrowRight')jump(1);if(e.key==='ArrowLeft')jump(-1)});
setBg('ice');requestAnimationFrame(loop);
</script>
</body>
</html>
