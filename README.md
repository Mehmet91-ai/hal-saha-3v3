<!doctype html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Halı Saha 3v3</title>
<meta name="claude:search" content="Üstten görünümlü 3v3 futbol oyunu. Bir oyuncuyu joystick ya da klavyeyle yönetip pas ve şut atarak bilgisayara karşı iki dakikalık maç yaparsın. Halı saha görünümlü, mobil uyumlu arcade oyun.">
<style>
:root{--bg:#dfe8e2;--ink:#10251a;--card:#fff;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0e1b14;--ink:#eaf5ee;--card:#1c3327;color-scheme:dark}}
:root[data-theme=dark]{--bg:#0e1b14;--ink:#eaf5ee;--card:#1c3327;color-scheme:dark}
html,body{height:100%;margin:0;scroll-padding-top:env(safe-area-inset-top,0px)}
body{background:var(--bg);color:var(--ink);font:700 16px system-ui,sans-serif;display:flex;flex-direction:column;align-items:center;user-select:none;-webkit-user-select:none;overflow:hidden}
header{display:flex;gap:16px;padding:8px;align-items:center;font-size:20px;font-variant-numeric:tabular-nums}
main{flex:1;min-height:0;width:100%;display:flex;justify-content:center}
canvas{height:100%;max-width:100%;object-fit:contain;touch-action:none}
nav{display:flex;justify-content:space-between;align-items:center;width:min(100%,460px);padding:8px 6px;box-sizing:border-box;touch-action:none}
#joy{width:110px;height:110px;border-radius:50%;background:var(--card);position:relative;touch-action:none}
#knob{position:absolute;width:46px;height:46px;border-radius:50%;background:var(--ink);left:32px;top:32px;pointer-events:none}
button{font:inherit;border:0;border-radius:50%;width:74px;height:74px;background:var(--card);color:var(--ink);touch-action:none}
#shot{background:#e8432e;color:#fff;margin-left:12px}
#menu,#tour{position:fixed;inset:0;background:var(--bg);display:flex;flex-direction:column;justify-content:safe center;align-items:center;gap:10px;z-index:2;overflow:auto}
#menu[hidden],#tour[hidden]{display:none}
#tl{display:flex;flex-direction:column;align-items:center;gap:6px;text-align:center}
#menu button,#menu input,#menu select,#tour button,#tour input{flex:none;width:250px;height:48px;border-radius:12px;margin:0;font:inherit;box-sizing:border-box;border:0;background:var(--card);color:var(--ink);text-align:center}
nav button{width:56px;height:56px;margin:3px;font-size:13px}
#pad{display:grid;grid-template-columns:repeat(4,auto)}
#home{width:auto;height:auto;border-radius:8px;padding:4px 10px}
@media(orientation:landscape){
header{padding:2px}
nav{position:fixed;left:0;bottom:0;width:100%;align-items:flex-end;pointer-events:none;padding-left:max(6px,env(safe-area-inset-left));padding-right:max(6px,env(safe-area-inset-right))}
nav>div{pointer-events:auto;opacity:.8}
#pad{grid-template-columns:repeat(2,auto)}
}
#menu{justify-content:flex-start;background:radial-gradient(circle at 50% 0,#2f8a4a,#08170f 70%);color:#fff;padding:env(safe-area-inset-top,0px) 0 env(safe-area-inset-bottom,0px)}
#menu .wrap{width:min(94%,420px);margin:auto;display:flex;flex-direction:column;gap:10px;padding:12px 0}
#menu h1{margin:0;text-align:center;font-size:30px;font-style:italic}
#menu h1 b{color:#ffe14d}
#menu fieldset{border:1px solid #ffffff44;border-radius:14px;padding:8px;margin:0;min-width:0;flex:1;display:flex;flex-direction:column;gap:6px;background:#00000040}
#menu .vs,#menu .row{display:flex;gap:8px;align-items:center}
#menu .vs strong{color:#ffe14d}
#menu select,#menu input,#menu button{width:100%;min-width:0;height:44px;background:#fff;color:#10251a}
#menu .row>*{flex:1}
#menu .play{height:56px;background:#ffe14d;font-size:18px}
#fl .row{justify-content:space-between}
#menu #fl button{flex:0 0 100px;height:36px}
#menu .mid{background:#f57c1f;color:#10251a}
#menu .hard{background:#e8432e;color:#fff}
#intro{position:fixed;inset:0;z-index:4;display:flex;flex-direction:column;justify-content:center;align-items:center;background:radial-gradient(circle,#2f8a4a,#04100a 75%);color:#fff;text-align:center;overflow:hidden;transition:opacity .5s}
#intro.bye{opacity:0;pointer-events:none}
#intro[hidden]{display:none}
#intro .ball{font-size:90px;animation:roll 1.2s cubic-bezier(.2,1.4,.4,1) both}
#intro h1{font-size:46px;font-style:italic;margin:8px;animation:pop .6s 1s both}
#intro h1 b{color:#ffe14d}
#intro p{animation:pop .6s 1.6s both}
#intro small{opacity:.7;margin-top:24px}
@keyframes roll{from{transform:translateX(-70vw) rotate(-720deg)}}
@keyframes pop{from{opacity:0;transform:scale(2.5)}}
header .mini{width:auto;height:auto;border-radius:8px;padding:4px 8px}
#tv .row{justify-content:space-between}
#menu #tv button{flex:0 0 70px;height:36px}
#lig,#shop,#rank{position:fixed;inset:0;z-index:3;overflow:auto;background:#08170f;color:#fff;text-align:center;padding:env(safe-area-inset-top,0px) 10px 20px}
#lig[hidden],#shop[hidden],#rank[hidden]{display:none}
#rank input,#rank button{margin:4px;width:min(100%,280px);height:42px;border:0;border-radius:12px;background:#fff;color:#10251a;font:inherit;box-sizing:border-box;padding:0 8px}
#lig button,#shop button,#lig select{margin:4px;width:min(100%,280px);height:42px;border:0;border-radius:12px;background:#fff;color:#10251a;font:inherit}
#lig table{margin:8px auto;border-collapse:collapse;font-size:13px}
#lig td{padding:3px 6px;text-align:left}
#lig tr.me{background:#ffe14d;color:#10251a}
#fx{position:absolute;right:8px;top:calc(env(safe-area-inset-top,0px) + 8px);width:auto;height:36px;border-radius:10px;padding:0 12px}
#fx[hidden]{display:none}
#kar{text-align:center;white-space:pre-line}
nav.big button{width:64px;height:64px;font-size:14px}
nav.left{flex-direction:row-reverse}
#simo{text-align:center;line-height:1.7}
#simo:empty{display:none}
#fk{position:fixed;inset:0;z-index:3;background:#06140d;display:flex;justify-content:center;align-items:center}
#fk[hidden]{display:none}
#fc{height:100%;width:100%;object-fit:contain;touch-action:none}
header{width:100%;box-sizing:border-box;justify-content:center;gap:5px;padding:6px 4px;font-size:15px}
header>*{white-space:nowrap}
header>span{min-width:0;overflow:hidden;text-overflow:ellipsis}
header>#t,header>button{flex:none}
header button,#home{padding:4px 7px}
html,body{overscroll-behavior:none}
main,header,#fk{touch-action:none;-webkit-touch-callout:none}
#menu,#tour,#lig{overscroll-behavior:contain;touch-action:pan-y}
#menu details{display:flex;flex-direction:column;text-align:center}
#menu details select{margin-top:6px}
@media(orientation:landscape){header{padding:1px;font-size:13px}nav button{opacity:.85}}
@media(orientation:landscape){
main{position:fixed;inset:0}
canvas{width:100%;height:100%;max-width:none}
header{position:fixed;top:env(safe-area-inset-top,0px);left:50%;transform:translateX(-50%);width:auto;max-width:96%;z-index:1;background:#000a;border-radius:0 0 12px 12px;color:#fff}
header button,#home{color:#fff;background:#ffffff22}
nav{z-index:1;padding-bottom:6px}
#pad{display:block;position:relative;width:216px;height:206px}
#pad button,nav.big #pad button{position:absolute;margin:0;width:50px;height:50px;font-size:11px;background:#0008;color:#fff;border:2px solid #fff8;padding:0}
#pad [data-act=shot],nav.big #pad [data-act=shot]{right:0;bottom:0;width:82px;height:82px;font-size:18px;background:#e8432ecc}
#pad [data-act=pass],nav.big #pad [data-act=pass]{right:90px;bottom:0;width:66px;height:66px;font-size:15px;background:#2357d9cc}
#pad [data-act=thru],nav.big #pad [data-act=thru]{right:6px;bottom:90px;width:62px;height:62px;background:#178a45cc}
#pad [data-act=skill]{right:78px;bottom:74px}
#pad [data-act=tackle]{right:162px;bottom:6px}
#pad [data-act=super]{right:80px;bottom:130px}
#pad [data-act=jump]{right:162px;bottom:64px}
#pad [data-act=clear]{right:8px;bottom:158px}
}
#keys{display:none}
@media(min-width:760px){
#menu .wrap{width:min(96%,860px);display:grid;grid-template-columns:1fr 1fr;align-items:start}
#menu h1,#menu .vs,#menu #info{grid-column:1/-1}
}
@media(min-width:700px) and (min-height:600px) and (pointer:coarse){
#joy{transform:scale(1.4);transform-origin:bottom left}
#pad{transform:scale(1.35);transform-origin:bottom right}
nav{min-height:300px;align-items:flex-end;padding-bottom:20px}
header{font-size:22px}
}
@media(hover:hover) and (pointer:fine){
nav{display:none}
#keys{display:block;position:fixed;bottom:4px;left:0;right:0;text-align:center;font-size:13px;pointer-events:none}
}
</style>
</head>
<body>
<div id="intro" role="button" tabindex="0"><div class="ball">⚽</div><h1>HALI <b>SAHA</b></h1><p>Galatasaray 🆚 Fenerbahçe</p><small>Geçmek için dokun</small></div>
<div id="fk" hidden><button id="fx">✕ Çık</button><canvas id="fc" width="400" height="500"></canvas></div>
<div id="lig" hidden></div>
<div id="err" hidden style="position:fixed;bottom:0;left:0;right:0;z-index:9;background:#e8432e;color:#fff;font-size:12px;padding:6px"></div>
<div id="shop" hidden></div>
<div id="rank" hidden></div>
<div id="menu">
<div class="wrap">
<h1>HALI <b>SAHA</b></h1>
<div class="vs">
<fieldset><legend>Sen</legend><select id="lg" aria-label="Senin ligin"></select><select id="tk" aria-label="Senin takımın"></select></fieldset>
<strong>VS</strong>
<fieldset><legend>Rakip</legend><select id="lg2" aria-label="Rakip ligi"></select><select id="tk2" aria-label="Rakip takım"></select></fieldset>
</div>
<div class="row"><select id="mode" aria-label="Mod"><option value="n">Normal</option><option value="g">Altın gol</option><option value="t">Turbo</option><option value="6">Online: herkes tek oyuncu</option></select><select id="size" aria-label="Takım boyutu"><option value="3">3v3</option><option value="5">5v5</option><option value="8">8v8</option><option value="11">11v11</option></select>
<select id="ofs" aria-label="Ofsayt"><option value="1">Ofsayt: açık</option><option value="">Ofsayt: kapalı</option></select></div>
<select id="ctrl" aria-label="Kontrol"><option value="1">Kontrol: sadece kendi adamım</option><option value="">Kontrol: pası alana geç</option></select>
<div class="row"><button class="play" data-go="easy">▶ Kolay maç</button><button class="play mid" data-go="mid">▶ Orta</button><button class="play hard" data-go="hard">▶ Zor maç</button></div>
<button id="seeb">👀 Maçı izle</button>
<button id="simb">📺 Maçı simüle et</button>
<div id="simo" role="status"></div>
<fieldset><legend>🌍 Online insanlarla oyna</legend><button id="rnd" class="play">🔎 Rakip bul</button></fieldset>
<fieldset><legend>Arkadaşlarla online</legend><input id="code" placeholder="Oda kodu (ör. kanka7)" maxlength="12" autocapitalize="off">
<div class="row"><button data-go="host">Oda kur</button><button data-go="join">Odaya katıl</button></div></fieldset>
<fieldset><legend>Profil ve arkadaşlar</legend><div class="row"><input id="pn" placeholder="Oyuncu adın" maxlength="12"><button id="psave">Kaydet</button></div><div id="fl" role="status"></div></fieldset>
<div class="row"><select id="dur" aria-label="Süre"><option value="60">1 dk</option><option value="120" selected>2 dk</option><option value="300">5 dk</option></select><select id="sky" aria-label="Hava"><option value="">☀️ Güneşli</option><option value="rain">🌧 Yağmurlu</option><option value="night">🌙 Gece</option></select></div>
<div id="kar"></div>
<fieldset><legend>📺 Halısaha TV</legend><div id="tv" role="status">Şu an canlı maç yok.</div></fieldset>
<fieldset><legend>🎯 Antrenman</legend><div class="row"><button data-tr="shot">Şut</button><button data-tr="pen">Penaltı</button><button data-tr="free">Serbest vuruş</button></div></fieldset>
<button id="lgb">📊 Lig modu</button>
<div class="row"><button id="rndt">🎲 Rastgele takım</button><button id="swp">⇄ Takım değiştir</button></div>
<details><summary>⚙️ Ekstra ayarlar</summary><select id="bc"><option value="#ffffff">Top: beyaz</option><option value="#ffe14d">Top: sarı</option><option value="#ff6a00">Top: turuncu</option></select><select id="pit"><option value="0">Zemin: çim</option><option value="1">Zemin: toprak</option><option value="2">Zemin: karlı</option></select><select id="wind"><option value="0">Rüzgâr: yok</option><option value="60">Rüzgâr: sağa</option><option value="-60">Rüzgâr: sola</option></select><select id="head"><option value="1">Oyuncular: normal</option><option value="1.35">Koca kafa</option></select><select id="bsize"><option value="1">Top: normal boy</option><option value="1.6">Dev top</option></select><select id="spd"><option value="1">Hız: normal</option><option value=".75">Hız: yavaş</option><option value="1.25">Hız: hızlı</option></select><select id="pw"><option value="1">Güçler: açık</option><option value="">Güçler: kapalı</option></select><select id="crd"><option value="1">Kartlar: açık</option><option value="">Kartlar: kapalı</option></select><select id="big"><option value="">Butonlar: normal</option><option value="big">Butonlar: büyük</option></select><select id="hand"><option value="">Joystick: solda</option><option value="left">Joystick: sağda</option></select></details>
<details><summary>❓ Nasıl oynanır</summary><p>Joystick ile koş. Şut butonunu basılı tutarsan sert vurur. Ara pası boşa atar, Çalım hızlandırır, Kay top kapar (dikkat, faul olur), Sıçra ve Uzaklaştır kaleci içindir. Vuruş ekranında toptan kaleye çizgi çek.</p></details>
<button id="shb">🛍️ Dükkân</button>
<button id="rpb">🚩 Şikayet et</button>
<button id="rkb">🏆 Sıralama ve kulüp</button>
<select id="lang" aria-label="Language"><option value="tr">Türkçe</option><option value="en">English</option><option value="es">Español</option><option value="fr">Français</option><option value="it">Italiano</option><option value="ru">Русский</option></select>
<button id="tbtn">🏆 Turnuva</button>
<div id="info" role="status"></div>
</div>
</div>
<div id="tour" hidden>
<h2>Turnuva</h2>
<input id="tn" placeholder="Adın" maxlength="10">
<input id="tc" placeholder="Turnuva kodu" maxlength="8" autocapitalize="off">
<button id="tkur">Turnuva kur</button>
<button id="tgir">Turnuvaya katıl</button>
<div id="tl" role="status"></div>
<button id="tback">Ana menü</button>
</div>
<header><button id="home">Menü</button><button id="pz" class="mini">⏸</button><button id="snd" class="mini">🔊</button><span><i id="na">Sen</i> <b id="a">0</b></span><span id="t">2:00</span><span><b id="b">0</b> <i id="nb">Rakip</i></span></header>
<div id="keys">WASD/oklar: koş · Boşluk (basılı tut): şut · K pas · L ara pası · J çalım · I süper · U kay · O sıçra · H uzaklaştır</div>
<main><canvas id="c" width="480" height="660"></canvas></main>
<nav><div id="joy"><div id="knob"></div></div><div id="pad"><button data-act="skill">Çalım</button><button data-act="thru">Ara pası</button><button data-act="super" id="sup">Süper</button><button data-act="pass">Pas</button><button data-act="tackle">Kay</button><button data-act="clear">Uzaklaştır</button><button data-act="jump">Sıçra</button><button data-act="shot" id="shot">Şut</button></div></nav>
<script>
const $=i=>document.getElementById(i),g=$('c').getContext('2d');
let P,ball,owner,score,time,wait,msg,last,over,jx=0,jy=0,keys={},ctl,cool,mode='n',net='off',level='easy',room,q=[],seq=0,seen=0,sent=0,met=false,myT=0,slot=0,sl=[],seenBy={},inp=[];
const hyp=Math.hypot;
function kickoff(team){
  const spot=[[200,400],[110,470],[290,470],[200,500],[70,380],[330,380],[200,340],[200,440],[120,300],[280,300]].slice(0,N-1);
  P=[0,1].flatMap(t=>[...spot,[200,565]].map(([x,y],i)=>[t,t?400-x:x,t?600-y:y,i===N-1?1:0])).map(([t,x,y,k])=>({t,x,y,k,hx:x,hy:y,dx:0,dy:t?1:-1,cd:0}));
  ball={x:200,y:300,vx:0,vy:0,sup:0};owner=null;box=0;off=[];ctl=[P[0],P[N]];
  P[team?N:0].x=200;P[team?N:0].y=team?285:315;owner=P[team?N:0];owner.cd=1.5;santra=true;
}
function reset(){scorers=[];pos=[0,0];banner=null;half=false;special=shot=null;$('fk').hidden=true;pen=-1;item=null;next=6;boost=[0,0];ice=[0,0];score=[0,0];time=+$('dur').value;shots=[0,0];fouls=[0,0];cards=[];ban=[];paused=false;over=false;msg='Başla!';wait=1;cool=[0,0];kickoff(0)}
let shots=[0,0],fouls=[0,0],cards=[],ban=[],paused=false,mute=false,trail=[],fix=true,N=3,santra=false,off=[],ofs=true,pen=-1,fly=0,ac,heard='';
function tone(f,d,type,at){
  if(!ac||mute)return;
  const o=ac.createOscillator(),v=ac.createGain(),s=ac.currentTime+(at||0);
  o.type=type||'sine';o.frequency.value=f;v.gain.setValueAtTime(.15,s);v.gain.exponentialRampToValueAtTime(.001,s+d);
  o.connect(v).connect(ac.destination);o.start(s);o.stop(s+d);
}
addEventListener('pointerdown',()=>{try{ac=ac||new AudioContext();ac.resume()}catch(e){}});
const wide=()=>innerWidth>innerHeight;
const f_=()=>myT===1;
const scr=(x,y,f)=>wide()?(f?[y+30,440-x-cam]:[630-y,x+40-cam]):(f?[440-x,630-y]:[x+40,y+30]);
let cam=0,fanWide,half=false,scorers=[],pos=[0,0],lk=0,banner=null,beep=0,goals=0,cheer=0,hum,fanImg,item=null,next=6,boost=[0,0],ice=[0,0];
function powers(dt){
  for(const t of [0,1]){boost[t]-=dt;ice[t]-=dt}
  next-=dt;
  if(!item){if(next<=0)item={x:40+Math.random()*320,y:130+Math.random()*340,k:Math.random()*3|0};return}
  const p=P.find(q=>hyp(q.x-item.x,q.y-item.y)<24);
  if(!p)return;
  if(item.k===0)boost[p.t]=5;else if(item.k===1)cool[p.t]=0;else ice[1-p.t]=2;
  item=null;next=8;
}
const fans=[];
for(let x=6;x<480;x+=11)for(let y=6;y<660;y+=11)if(x<38||x>442||y<28||y>632)fans.push([x,y,['#e8432e','#2357d9','#ffe14d','#fff','#35c9e0'][Math.random()*5|0],Math.random()*7]);
function crowd(){
  if(!ac)return;
  if(!hum){
    const b=ac.createBuffer(1,ac.sampleRate*2,ac.sampleRate),d=b.getChannelData(0);
    for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;
    const src=ac.createBufferSource(),f=ac.createBiquadFilter();hum=ac.createGain();
    src.buffer=b;src.loop=true;f.type='bandpass';f.frequency.value=600;f.Q.value=.7;
    src.connect(f).connect(hum).connect(ac.destination);src.start();
  }
  hum.gain.value=$('menu').hidden&&!mute&&!paused?(cheer>Date.now()?.5:.06+.02*Math.sin(Date.now()/700)):0;
}
function shout(){
  cheer=Date.now()+3000;
  try{navigator.vibrate&&navigator.vibrate([200,80,400])}catch(e){}
  [523,659,784,1047].forEach((f,i)=>tone(f,.35,'square',i*.12));
  if(!mute)try{const u=new SpeechSynthesisUtterance('Goooooooooool!');u.lang='tr-TR';u.pitch=1.4;u.rate=.8;speechSynthesis.speak(u)}catch(e){}
}
function scored(i,t){
  const k=KADRO[kit(i<N?0:1)[0]],j=i%N,n=(k&&k[j===N-1?7:j<7?j:8])||'Oyuncu '+(j+1),x=n+((i<N?0:1)!==t?' (k.k.)':'');
  scorers.push(x);const say=['Harika gol','Ağlar sarsıldı','Kaleci çaresiz','Müthiş vuruş'];banner=[say[Math.random()*say.length|0]+': '+x,Date.now()+3000];
}
function sounds(){
  if(!half&&!over&&pen<0&&$('menu').hidden&&time<=+$('dur').value/2){half=true;banner=['⏱ İkinci yarı başladı!',Date.now()+2500];tone(2100,.3,'square')}
  const left=Math.ceil(time);if($('menu').hidden&&!over&&left<=10&&left>0&&left!==beep&&pen<0){beep=left;tone(880,.1,'square')}
  const total=score[0]+score[1];
  if(total>goals)shout();goals=total;
  const n=over?'son':msg;
  if(n===heard)return;heard=n;
  if(n==='son'&&net!=='off'&&!watch&&!(mode==='6'&&slot<0)&&score[0]!==score[1])cupResult(score[myT]>score[1-myT]);
  if(n==='son'&&!auto){save();if(lgm){lgm=false;week(score[0],score[1])}}
  if(n&&n!=='GOOOL!'){tone(2100,.18,'square');if(n==='son')tone(2100,.5,'square',.25)}
}
function setPen(){
  const t=pen%2,s=P[t*N],k=P[(1-t)*N+N-1];
  P.forEach((p,i)=>{p.x=30+i*340/(P.length-1);p.y=300;p.jump=p.jr=p.slide=p.dash=0});
  Object.assign(k,{x:200,y:t?565:35});Object.assign(s,{x:200,y:t?450:150,dx:0,dy:t?1:-1,cd:1.2});
  owner=s;ctl[t]=s;Object.assign(ball,{x:200,y:s.y+s.dy*16,vx:0,vy:0,sup:0});
  msg='Penaltı';wait=1;box=99;off=[];fly=0;
}
function penStep(dt){
  if(net==='off'&&!auto){special={t:pen%2,pen:true,shoot:true};return}
  const t=pen%2,s=P[t*N],i=(1-t)*N+N-1,k=P[i],six=mode==='6';
  const man=six&&(i===0||!!sl[i]),bot=six?!man:net==='off'&&k.t===1;
  s.cd-=dt;k.jump-=dt;k.jr-=dt;
  if(k.jump>0)k.x+=k.jd*330*dt;
  else if(man){const v=i?inp[i]||[0,0]:input();k.x+=v[0]*120*dt}
  else if(!owner)move(k,ball.x,k.y,70,dt);
  k.x=Math.max(140,Math.min(260,k.x));
  if(owner){
    const human=!auto&&(six?t*N===0||!!sl[t*N]:t===0||net==='host');
    if(!human&&s.cd<=0)kick(s,145+Math.random()*110,t?600:0,520);
    return;
  }
  fly+=dt;ball.x+=ball.vx*dt;ball.y+=ball.vy*dt;
  if(bot&&Math.abs(ball.y-k.y)<80&&Math.abs(ball.x-k.x)>18)jumpK(k,5);
  const saved=hyp(k.x-ball.x,k.y-ball.y)<(k.jump>0?34:23),goal=(ball.y<8||ball.y>592)&&ball.x>140&&ball.x<260;
  if(!saved&&!goal&&fly<2)return;
  const scored=goal&&!saved;
  if(scored)score[t]++;
  pen++;
  if(pen>=6&&pen%2===0&&score[0]!==score[1]){over=true;return}
  setPen();msg=scored?'GOOOL!':'Kaçtı!';wait=1.5;
}
const far=(t,o)=>t?600-o.y:o.y,line=t=>P.filter(q=>q.t!==t).map(q=>far(t,q)).sort((a,b)=>a-b)[1];
function kick(p,tx,ty,s){
  const l=line(p.t);
  off=box>0||!ofs?[]:P.filter(q=>q.t===p.t&&q!==p&&far(p.t,q)<l-5&&far(p.t,q)<far(p.t,ball)&&far(p.t,q)<300);
  lt=p.t;lk=P.indexOf(p);if(ty<=0||ty>=600)banner=['💨 Şut hızı: '+Math.round(s*.18)+' km/sa',Date.now()+1200];if(ty<=0||ty>=600)shots[p.t]++;
  const d=hyp(tx-p.x,ty-p.y)||1;
  ball.vx=(tx-p.x)/d*s;ball.vy=(ty-p.y)/d*s;owner=null;p.cd=.4;
}
function act(me,a,x,w){
  if(over){reset();return}
  if(wait>0)return;
  if(santra){if(me!==owner||(a!=='pass'&&a!=='thru'&&a!=='shot'))return;santra=false}
  if(pen>=0&&a!=='shot'&&a!=='jump')return;
  const t=me.t,six=mode==='6',goal=t?600:0,mates=P.filter(p=>p.t===t&&p!==me);
  const aim=p=>((p.x-me.x)*x[0]+(p.y-me.y)*x[1])/(hyp(p.x-me.x,p.y-me.y)||1)-(p.k?.5:0);
  if(a==='jump'){const k=six?(me.k&&me):P[t*N+N-1];if(k)jumpK(k);return}
  if(a==='clear'){if(owner&&owner.k&&owner.t===me.t)kick(owner,200+x[0]*150,owner.t?420:180,520);return}
  if(a==='tackle'){if(owner!==me&&!(me.tr>0)){me.dash=me.slide=.25;me.tr=1.5}return}
  if(a==='skill'){if(!(me.rest>0)){me.dash=.25;me.safe=.6;me.rest=1.5}return}
  if(owner!==me){if(fix&&!six&&a==='pass'&&owner&&owner.t===t){kick(owner,me.x,me.y,390);return}
  if(!fix&&!six&&(a==='pass'||a==='thru'))ctl[t]=mates.filter(p=>!p.k).sort((a,b)=>hyp(a.x-ball.x,a.y-ball.y)-hyp(b.x-ball.x,b.y-ball.y))[0];return}
  if(a==='shot'&&net==='off'&&!auto&&t===0&&far(t,me)<230){special={t:0,pen:false,open:true,sx:Math.max(60,Math.min(340,me.x))};return}
  if(a==='shot')kick(me,200+x[0]*75,goal,300+420*(w||0));
  else if(a==='super'){if(cool[t]<=0){cool[t]=15;kick(me,200+x[0]*55,goal,850);ball.sup=.7}}
  else{
    const m=mates.sort((a,b)=>aim(b)-aim(a))[0],lead=a==='thru'?110:15;
    kick(me,m.x+x[0]*20,Math.max(30,Math.min(570,m.y+(t?lead:-lead))),a==='thru'?340:390);
    if(!fix&&!six&&!m.k)ctl[t]=m;
  }
}
const score2=0;
function jumpK(k,r){
  if(k.jr>0)return;
  const t=!owner&&Math.abs(ball.vy)>50?Math.min(1,Math.abs((k.y-ball.y)/ball.vy)):0;
  k.jd=Math.sign(ball.x+(t?ball.vx*t:0)-k.x)||1;k.jump=.3;k.jr=r||2;
}
function input(){
  const x=(keys.d||keys.arrowright?1:0)-(keys.a||keys.arrowleft?1:0),y=(keys.s||keys.arrowdown?1:0)-(keys.w||keys.arrowup?1:0),f=myT?-1:1;
  return wide()?[(y||jy)*f,-(x||jx)*f]:[(x||jx)*f,(y||jy)*f];
}
let remote=[0,0],lt=0,box=0,t0=0;
function restart(text,team,x,y,p){
  const d=q=>hyp(q.x-x,q.y-y);
  p=p||P.filter(q=>q.t===team&&!q.k).sort((a,b)=>d(a)-d(b))[0];
  p.x=x;p.y=y;const l=hyp(200-x,300-y)||1;p.dx=(200-x)/l;p.dy=(300-y)/l;
  owner=p;Object.assign(ball,{x,y,vx:0,vy:0,sup:0});p.cd=.8;p.safe=2.5;p.slide=0;off=[];msg=text;wait=1;
  for(const q of P)if(q.t!==team&&!q.k&&d(q)<60){const n=d(q)||1;q.x=Math.max(14,Math.min(386,x+(q.x-x)/n*60+p.dx*20));q.y=Math.max(14,Math.min(586,y+(q.y-y)/n*60+p.dy*20))}
}
function move(p,tx,ty,s,dt){
  const x=tx-p.x,y=ty-p.y,d=hyp(x,y);
  if(d>2){const v=Math.min(s*dt,d);p.x+=x/d*v;p.y+=y/d*v;p.dx=x/d;p.dy=y/d}
}
function update(dt){
  if(over)return;
  if(wait>0){wait-=dt;return}
  if(santra){
    msg='Santra: Pas ya da Şut';
    const t=owner.t,man=!auto&&(mode==='6'?t===0||!!sl[N]:t===0||net==='host');
    if(!man&&(owner.cd-=dt)<=0){santra=false;const m=P[t*N+1];kick(owner,m.x,m.y,370)}
    return;
  }
  msg='';if(pen>=0)return penStep(dt);time-=dt;box-=dt;if($('pw').value)powers(dt);cool[0]-=dt;cool[1]-=dt;ball.sup-=dt;
  if(mode==='g')time=Math.max(time,1);
  if(time<=0){time=0;if(score[0]===score[1]&&!lgm){pen=0;setPen();return}over=true;return}
  const six=mode==='6';
  if(owner&&!six&&!fix)ctl[owner.t]=owner;
  const mine=input(),turbo=mode==='t'?1.35:1;
  const human=p=>!auto&&(six?P.indexOf(p)===0||!!sl[P.indexOf(p)]:(p.t===0||net==='host')&&p===ctl[p.t]);
  const chaser=[0,1].map(t=>P.filter(p=>p.t===t&&!p.k&&!human(p)).sort((a,b)=>hyp(a.x-ball.x,a.y-ball.y)-hyp(b.x-ball.x,b.y-ball.y))[0]);
  for(const p of P){
    p.cd-=dt;p.dash-=dt;p.safe-=dt;p.rest-=dt;p.jump-=dt;p.jr-=dt;p.slide-=dt;p.tr-=dt;const id=P.indexOf(p);if(ban[id]>0){ban[id]-=dt;p.x=14;p.y=300;continue}if(ice[p.t]>0)continue;
    const dir=p.t?1:-1,goalY=p.t?600:0,bot=!six&&net==='off'&&(auto||p.t===1),sp=turbo*(p.dash>0?2.6:1)*(boost[p.t]>0?1.4:1)*(owner===p&&p.x>90&&p.x<310&&far(p.t,p)<100?.65:1)*(1+(power(kit(p.t)[0])-power(kit(1-p.t)[0]))*.006)*(bot?(level==='hard'?1.2:level==='mid'?1.05:.9):1);
    if(p.jump>0){p.x+=p.jd*330*dt}else if(human(p)){
      const i=P.indexOf(p);let [x,y]=six?(i?inp[i]||[0,0]:mine):p.t?remote:mine;
      if(!x&&!y&&p.dash>0){x=p.dx;y=p.dy}
      const l=hyp(x,y);
      if(l){const v=150*sp*dt/Math.max(1,l);p.x+=x*v;p.y+=y*v;p.dx=x/l;p.dy=y/l}
    }else if(p.k){
      if((six||bot)&&!owner&&(p.t?ball.vy<-250:ball.vy>250)&&Math.abs(ball.y-p.y)<130&&Math.abs(ball.x-p.x)>18)jumpK(p,bot&&level==='easy'?5:bot&&level==='mid'?3.5:2);
      const get=!owner&&ball.x>90&&ball.x<310&&Math.abs(ball.y-p.hy)<75&&hyp(ball.vx,ball.vy)<150;
      move(p,get?ball.x:Math.max(140,Math.min(260,ball.x)),get?ball.y:p.hy,(bot&&level==='easy'?85:bot&&level==='mid'?97:110)*turbo,dt);
      p.hold=owner===p?(p.hold||0)+dt:0;
      if(owner===p&&p.cd<=0&&(auto||!(p.t===0||net==='host')||p.hold>6)){const m=P.find(o=>o.t===p.t&&!o.k);kick(p,m.x,m.y,400)}
    }else if(owner===p&&box>0&&(p.x<60||p.x>340)){
      if(p.cd<=0)kick(p,200,p.y<300?65:535,380);
    }else if(owner===p){
      move(p,p.hx<200?140:260,goalY,115*sp,dt);
      const pressed=P.some(o=>o.t!==p.t&&hyp(o.x-p.x,o.y-p.y)<35);
      if(p.cd<=0){
        if(Math.abs(goalY-p.y)<190)kick(p,150+Math.random()*100,goalY,470);
        else if(pressed){const m=P.find(o=>o.t===p.t&&o!==p&&!o.k);kick(p,m.x,m.y,370)}
      }
    }else if(owner&&owner.t===p.t){
      const td=Math.max(80,ofs?line(p.t)+5:80,Math.min(520,far(p.t,owner)-100+(N>3?(far(p.t,{y:p.hy})-430)*.9:0)));
      move(p,N>3?p.hx:owner.x>200?owner.x-130:owner.x+130,p.t?600-td:td,120*sp,dt);
    }else if(p===chaser[p.t]){
      move(p,ball.x,ball.y,125*sp,dt);
      if(owner&&owner.t!==p.t&&!(p.tr>0)&&hyp(p.x-ball.x,p.y-ball.y)<40&&Math.random()<dt*.7){p.dash=p.slide=.25;p.tr=3}
    }
    else if(owner&&far(owner.t,owner)<250)move(p,(p.hx+ball.x)/2,p.t?100:500,130*sp,dt);
    else move(p,(p.hx+ball.x)/2,(ball.y+(p.t?70:530))/2,110*sp,dt);
    p.x=Math.max(14,Math.min(386,p.x));p.y=Math.max(14,Math.min(586,p.y));
    if(owner&&owner.k&&owner.t!==p.t&&!p.k&&(owner.t?p.y<250:p.y>350))p.y+=(owner.t?1:-1)*280*dt;
    if(p.slide>0&&owner&&owner.t!==p.t&&!owner.k&&!(owner.safe>0)){
      if(hyp(p.x-ball.x,p.y-ball.y)<18){owner.cd=.6;owner=null;lt=p.t;ball.vx=p.dx*220;ball.vy=p.dy*220;p.slide=0;p.cd=.2}
      else if(hyp(p.x-owner.x,p.y-owner.y)<22){p.slide=0;p.dash=0;restart('Faul!',owner.t,owner.x,owner.y,owner);const i=P.indexOf(p);fouls[p.t]++;cards[i]=(cards[i]||0)+($('crd').value?1:0);
        if(cards[i]>1){cards[i]=0;ban[i]=10;msg='Kırmızı kart! 10 sn'}else msg=$('crd').value?'Faul! Sarı kart':'Faul!';if(net==='off'&&!auto)special={t:owner.t,pen:far(owner.t,owner)<100&&owner.x>90&&owner.x<310}}
    }
  }
  if(owner){
    lt=owner.t;lk=P.indexOf(owner);pos[owner.t]+=dt;
    ball.x=owner.x+owner.dx*16;ball.y=owner.y+owner.dy*16;
    const thief=P.find(o=>o.t!==owner.t&&o.cd<=0&&hyp(o.x-ball.x,o.y-ball.y)<16);
    if(thief&&!owner.k&&!(owner.safe>0)&&Math.random()<dt*(thief.dash>0?30:human(thief)?6:2.5)){owner.cd=.6;owner=thief;thief.cd=.3}
  }else{
    ball.vx+=(+$('wind').value||0)*dt;ball.x+=ball.vx*dt;ball.y+=ball.vy*dt;
    const f=Math.pow($('sky').value==='rain'?.6:.35,dt);ball.vx*=f;ball.vy*=f;
    const got=P.find(p=>p.cd<=0&&(ball.sup<=0||p.k)&&hyp(p.x-ball.x,p.y-ball.y)<(p.jump>0?34:p.k?23:19));
    if(got){
      if(off.includes(got))restart('Ofsayt!',1-got.t,got.x,got.y);
      else if(ball.sup>0&&Math.random()<.5){got.cd=1;lt=got.t}
      else{off=[];owner=got;ball.sup=0;got.cd=got.k?1.8:.25}
    }
  }
  const inGoal=ball.x>140&&ball.x<260;
  if(inGoal&&(ball.y<8||ball.y>592)){
    const t=ball.y<8?0:1;
    score[t]++;scored(lk,t);
    if(mode==='g'){over=true;return}
    kickoff(1-t);msg='GOOOL!';wait=1.5;return;
  }
  if(ball.x<8||ball.x>392){ball.vx*=-.8;ball.x=Math.max(8,Math.min(392,ball.x))}
  if(!inGoal&&(ball.y<8||ball.y>592)){
    const e=ball.y<8?1:0,left=ball.x<200;
    if(lt===e){
      restart('Korner!',1-e,left?14:386,e?14:586);box=4;
      P.filter(q=>!q.k&&q!==owner).forEach((q,i)=>{q.x=120+(i%5)*40;q.y=e?55+i%2*30:545-i%2*30});
    }else restart('Aut',e,200,e?50:550,P[e*N+N-1]);
  }
}
function dot(x,y,r,c){g.beginPath();g.arc(x,y,r,0,7);g.fillStyle=c;g.fill()}
function draw(){
  sounds();
  const w=wide(),W=w?660:480,H=w?Math.min(480,Math.round(660*($('c').clientHeight||480)/($('c').clientWidth||660))):660;
  if($('c').width!==W||$('c').height!==H){$('c').width=W;$('c').height=H}
  if(w){const by=f_()?440-ball.x:ball.x+40;cam+=(Math.max(0,Math.min(480-H,by-H/2))-cam)*.12}else cam=0;
  g.fillStyle='#3a4450';g.fillRect(0,0,W,H);
  const up=cheer>Date.now();
  if(up)for(const [a,b,c,ph] of fans){const x=w?b:a,y=(w?a:b)-cam;dot(x,y-Math.abs(Math.sin(Date.now()/90+ph))*5,4,c)}
  else{
    if(!fanImg||fanWide!==w){fanWide=w;fanImg=document.createElement('canvas');fanImg.width=W;fanImg.height=w?480:H;const f=fanImg.getContext('2d');for(const [a,b,c] of fans){const x=w?b:a,y=w?a:b;f.fillStyle=c;f.beginPath();f.arc(x,y,4,0,7);f.fill()}}
    g.drawImage(fanImg,0,-cam);
  }
  const f=myT===1,my=myT,me=mode==='6'?P[slot]:ctl[my];
  g.save();if(w)g.setTransform(...(f?[0,-1,1,0,30,440-cam]:[0,1,-1,0,630,40-cam]));else g.setTransform(...(f?[-1,0,0,-1,440,630]:[1,0,0,1,40,30]));
  for(let i=0;i<10;i++){g.fillStyle=[['#2f8a4a','#2a7d43'],['#a8794a','#9a6d40'],['#dfe9ee','#d0dde4'],['#1d3f7a','#19376b'],['#5b2a86','#512577']][+$('pit').value||0][i%2];g.fillRect(0,i*60,400,60)}
  g.strokeStyle='#ffffffcc';g.lineWidth=3;
  g.strokeRect(4,4,392,592);g.strokeRect(90,4,220,90);g.strokeRect(90,506,220,90);
  g.beginPath();g.moveTo(4,300);g.lineTo(396,300);g.moveTo(260,300);g.arc(200,300,60,0,7);g.stroke();
  g.fillStyle='#fff';g.fillRect(140,0,120,9);g.fillRect(140,591,120,9);
  for(const p of P){
    if(p===me&&!auto){g.strokeStyle='#ffe14d';g.beginPath();g.arc(p.x,p.y,18,0,7);g.stroke()}
    const [,c1,c2]=kit(p.t),same=p.t!==my&&c1===kit(my)[1];
    dot(p.x,p.y,(p.jump>0?18:N>5?11:13)*(+$('head').value||1),p.k?(p.t?'#ff8ad0':'#35e0b0'):same?c2:c1);
    if(!p.k)dot(p.x,p.y,N>5?7:8,same?c1:c2);
    dot(p.x+p.dx*5,p.y+p.dy*5,5,'#f2c9a0');
  }
  trail=[...trail.slice(-7),[ball.x,ball.y]];
  trail.forEach(([x,y],i)=>dot(x,y,i*.7,'#ffffff30'));
  P.forEach((p,i)=>{if(cards[i]){g.fillStyle='#ffd21f';g.fillRect(p.x+8,p.y-16,7,10)}});
  if(me&&!auto){g.fillStyle='#ffe14d';g.beginPath();g.moveTo(me.x-7,me.y+32);g.lineTo(me.x+7,me.y+32);g.lineTo(me.x,me.y+22);g.fill();
    if(owner===me){g.strokeStyle='#ffffff88';g.beginPath();g.moveTo(me.x+me.dx*24,me.y+me.dy*24);g.lineTo(me.x+me.dx*60,me.y+me.dy*60);g.stroke()}}
  dot(ball.x,ball.y,7*(+$('bsize').value||1),$('bc').value||'#fff');dot(ball.x,ball.y,3,'#111');
  g.restore();
  const sky=$('sky').value;
  $('c').style.transform=up&&cheer-Date.now()>2200?`translate(${Math.random()*10-5}px,${Math.random()*10-5}px)`:'';
  if($('pit').value==='2'){g.fillStyle='#fff';for(let i=0;i<60;i++)g.fillRect((i*83+Date.now()/60)%W,(i*131+Date.now()/15)%H,3,3)}
  g.textAlign='center';g.save();if(w){const k=Math.max(.6,H/480);g.translate(W/2,H/2);g.scale(k,k);g.translate(-240,-330)}
  if(banner&&banner[1]>Date.now()){g.fillStyle='#000b';g.fillRect(90,240,300,34);g.fillStyle='#fff';g.font='bold 18px system-ui';g.fillText('⚽ '+banner[0],240,263)}
  if(over){const a=Math.round(100*pos[my]/((pos[0]+pos[1])||1));g.fillStyle='#000b';g.fillRect(40,366,400,82);g.fillStyle='#fff';g.font='bold 15px system-ui';g.fillText('Topla oynama %'+a+' - %'+(100-a),240,388);g.fillText(scorers.slice(-4).join(', '),240,412,390);const n={};for(const x of scorers)if(!x.endsWith('(k.k.)'))n[x]=(n[x]||0)+1;const best=Object.keys(n).sort((a,b)=>n[b]-n[a])[0];if(best)g.fillText('⭐ Maçın adamı: '+best,240,436)}
  if(sky==='night'){const l=g.createRadialGradient(W/2,H/2,60,W/2,H/2,400);l.addColorStop(0,'#00103000');l.addColorStop(1,'#001030b0');g.fillStyle=l;g.fillRect(0,0,W,H)}
  if(sky==='rain'){g.strokeStyle='#cfe6ff77';g.lineWidth=1;g.beginPath();for(let i=0;i<120;i++){const x=Math.random()*W,y=Math.random()*H;g.moveTo(x,y);g.lineTo(x-4,y+14)}g.stroke()}
  if(over||paused){g.fillStyle='#000a';g.fillRect(60,320,360,40);g.fillStyle='#fff';g.font='bold 18px system-ui';g.textAlign='center';g.fillText(paused?'Duraklatıldı':'Şut '+shots[my]+'-'+shots[1-my]+'  ·  Faul '+fouls[my]+'-'+fouls[1-my],240,346)}
  if(net==='off'){
    const ad=['Arda','Emre','Burak','Kerem','Can','Mert','Yusuf','Kaan','Efe','Ozan','Umut','Barış','Deniz','Onur','Selim','Tolga'];
    
    g.font='bold '+(N>5?10:12)+'px system-ui';g.textAlign='center';g.lineWidth=3;g.strokeStyle='#000';g.fillStyle='#fff';
    P.forEach((p,i)=>{const k=KADRO[kit(p.t)[0]],j=i%N,n=p===me&&!auto?me_||'SEN':k?k[j===N-1?7:j<7?j:8]||ad[i%16]:ad[i%16],[x,yy]=scr(p.x,p.y),y=yy-(N>5?14:17);g.strokeText(n,x,y);g.fillText(n,x,y)});
  }
  if(item&&pen<0){const [ix,iy]=scr(item.x,item.y,f);g.font='28px system-ui';g.textAlign='center';g.fillText(['⚡','🔥','🧊'][item.k]||'',ix,iy+10)}
  if(up&&kut){g.font='26px system-ui';for(let i=0;i<25;i++)g.fillText(kut,Math.random()*W-(w?90:0),Math.random()*H+(w?90:0))}
  else if(up)for(let i=0;i<70;i++){g.fillStyle=['#ffe14d','#fff','#35c9e0','#ff6ad5'][i%4];g.fillRect(Math.random()*W-(w?90:0),Math.random()*H+(w?90:0),6,9)}
  if(t0){g.fillStyle='#10251a';g.fillRect(140,w?520:590,200,14);g.fillStyle='#ffe14d';g.fillRect(142,w?522:592,196*Math.min(1,(Date.now()-t0)/700),10)}
  const end=score[my]>score[1-my]?'Kazandın! 🏆':score[my]<score[1-my]?'Kaybettin':'Berabere';
  const text=over?end+' (Şut: tekrar)':up&&msg==='GOOOL!'?'':msg;
  if(text){g.font='bold '+(over?28:40)+'px system-ui';g.textAlign='center';g.lineWidth=6;g.strokeStyle='#10251a';g.strokeText(text,240,300);g.fillStyle='#fff';g.fillText(text,240,300)}
  if(up){g.font='bold 64px system-ui';g.textAlign='center';g.fillStyle='#ffe14d';g.strokeStyle='#10251a';g.lineWidth=8;g.strokeText('GOOOOOOL!',240,220);g.fillText('GOOOOOOL!',240,220)}
  $('pz').hidden=net!=='off';
  g.restore();
  if(wide()){
    const rx=W/2-60,ry=H-84;g.fillStyle='#0009';g.fillRect(rx,ry,120,80);g.strokeStyle='#fff6';g.lineWidth=1;g.strokeRect(rx,ry,120,80);g.beginPath();g.moveTo(rx+60,ry);g.lineTo(rx+60,ry+80);g.stroke();
    const map=(x,y,r,c)=>dot(rx+(f?y:600-y)*.2,ry+(f?400-x:x)*.2,r,c);
    P.forEach(p=>map(p.x,p.y,p===me?4:3,p===me?'#ffe14d':p.t===my?'#4da3ff':'#ff5a4a'));map(ball.x,ball.y,2.5,'#fff');
  }
  if(net!=='join')contextButtons(me);
  const s=Math.ceil(time);$('t').textContent=mode==='g'?'Altın gol':Math.floor(s/60)+':'+String(s%60).padStart(2,'0');
  $('a').textContent=score[my];$('na').textContent=kit(my)[0].slice(0,11);$('nb').textContent=kit(1-my)[0].slice(0,11);$('b').textContent=score[1-my];
  $('sup').textContent=cool[my]>0?Math.ceil(cool[my]):tr('Süper');
}
const R=Math.round;
const clean=v=>Array.isArray(v)?[0,1].map(i=>Math.max(-1,Math.min(1,+v[i]||0))):[0,0];
function sync(now){
  if(!room)return;
  const all=room.peers(),mine=all.find(p=>p.sameTab);
  if(net==='host'){
    const g=all.filter(p=>!p.sameTab&&p.presence.r==='g'),six=mode==='6';
    sl=sl.map(id=>g.some(p=>p.peer===id)?id:null);
    for(const p of g){
      if(!sl.includes(p.peer)){const i=(six?Array.from({length:N-1},(_,n)=>[N+n,n+1]).flat().concat(2*N-1):[N]).find(i=>!sl[i]);if(i)sl[i]=p.peer}
      const i=sl.indexOf(p.peer);if(i<0)continue;
      if(!met){met=true;reset()}
      inp[i]=remote=clean(p.presence.i);if(i===N&&p.presence.k)kits[1]=String(p.presence.k).slice(0,40);
      for(const [n,a,x,w] of p.presence.q||[])if(n>(seenBy[p.peer]||0)){seenBy[p.peer]=n;act(six?P[i]:ctl[1],a,clean(x),Math.min(1,+w||0))}
    }
    if(!six&&met&&!g.length)return quit('Rakip çıktı.');
    if(!met){msg='Rakip bekleniyor…';return}
  }else{
    const h=all.find(p=>!p.sameTab&&p.presence.r==='h');
    if(!h){if(met)quit('Oda sahibi çıktı.');else msg='Oda bekleniyor…';return}
    const d=h.presence.s;
    if(d){
      N=d.p.length/2;P=d.p.map(([x,y,dx,dy,jump],i)=>({jump,x,y,dx:dx/100,dy:dy/100,t:i<N?0:1,k:i%N===N-1}));
      ball={x:d.b[0],y:d.b[1]};ctl=d.c.map(i=>P[i]);[score,time,cool,over,msg,mode]=[d.sc,d.tm,d.cl,d.o,d.m,d.md];
      item=d.it;if(d.st)[shots,fouls]=d.st;if(Array.isArray(d.kt))kits=d.kt;met=true;slot=d.sl.indexOf(mine&&mine.peer);myT=slot<0||slot>=N?1:0;
      if(slot<0){myT=0;msg=watch?'📺 Canlı':'Oda dolu, izliyorsun'}
    }
  }
  if(net==='host'&&hall&&now-tvt>2000){tvt=now;hall.presence({seek:null,tv:{c:$('code').value.trim().toLowerCase(),n:kit(0)[0]+' '+score[0]+'-'+score[1]+' '+kit(1)[0]}}).catch(()=>{})}
  if(now-sent>50){
    sent=now;
    room.presence(net==='host'?{r:'h',s:{p:P.map(p=>[R(p.x),R(p.y),R(p.dx*100),R(p.dy*100),p.jump>0?1:0]),b:[R(ball.x),R(ball.y)],c:ctl.map(p=>P.indexOf(p)),sc:score,tm:Math.ceil(time),cl:cool.map(Math.ceil),o:over,m:msg,md:mode,sl,it:item,kt:kits,st:[shots,fouls]}}:{r:watch?'s':'g',i:input(),q,k:$('tk').value}).catch(()=>{});
  }
}
function loop(now){
  requestAnimationFrame(loop);
  const dt=Math.min(.033,(now-(last||now))/1000);last=now;
  if($('menu').hidden){
    sync(now);
    if($('menu').hidden){if(special&&!shot)openFk();
    if(!paused&&!special&&(net==='off'||(net==='host'&&met)))update(dt*(net==='off'?+$('spd').value||1:1));draw()}
  }
  crowd();
}
function quit(text){
  auto=false;document.querySelector('nav').style.display='';
  if(hall)hall.presence({tv:null,seek:null}).catch(()=>{});
  if(room){room.leave().catch(()=>{});room=null}
  net='off';met=false;$('menu').hidden=false;$('info').textContent=text||'';
}
let auto=false,watch=false,tvt=0;
function tvList(){
  if(!hall)return;
  const box=$('tv');box.textContent='';
  for(const p of hall.peers()){
    const v=!p.sameTab&&p.presence.tv;
    if(!v||!v.c)continue;
    const d=document.createElement('div');d.className='row';
    const t=document.createElement('span');t.textContent=String(v.n).slice(0,60);d.append(t);
    for(const [label,go] of [['İzle','watch'],['Oyna','join']]){
      const b=document.createElement('button');b.textContent=label;b.onclick=()=>{$('code').value=String(v.c).slice(0,12);start(go)};d.append(b);
    }
    box.append(d);
  }
  if(!box.firstChild)box.textContent='Şu an canlı maç yok.';
}
async function start(go){
  document.querySelector('nav').className=$('big').value+' '+$('hand').value;auto=false;lgm=false;document.querySelector('nav').style.display='';watch=go==='watch';if(watch)go='join';
  mode=$('mode').value;fix=!!$('ctrl').value;kits=[$('tk').value,$('tk2').value];ofs=!!$('ofs').value;met=false;q=[];remote=[0,0];myT=0;slot=0;N=[3,5,8,11].includes(+$('size').value)?+$('size').value:3;sl=Array(2*N).fill(null);seenBy={};inp=[];
  if(go==='easy'||go==='mid'||go==='hard'){if(mode==='6')mode='n';net='off';level=go;reset();$('menu').hidden=true;return}
  const code=$('code').value.trim().toLowerCase().replace(/[^a-z0-9]/g,'');
  if(!code){$('info').textContent='Önce bir oda kodu yaz.';return}
  $('info').textContent='Bağlanıyor…';
  try{
    const lobby=window.claude&&await window.claude.use('room');
    if(!lobby)throw 0;
    room=await lobby.join('mac-'+code);
    await room.presence({r:go==='host'?'h':watch?'s':'g',s:null,i:null,q:null});
    net=go;level='easy';myT=go==='join'?1:0;reset();met=go==='host'&&mode==='6';$('menu').hidden=true;
  }catch(e){quit('Online bağlantı bu görünümde kurulamadı.')}
}
let lastCtx='';
function contextButtons(me){
  const has=owner===me||over||pen>=0,mate=!has&&owner&&owner.t===me.t,key=[has,mate,fix,owner===me,!!(owner&&owner.k&&owner.t===me.t),mode].join();
  if(key===lastCtx)return;lastCtx=key;
  const b=a=>document.querySelector('[data-act='+a+']'),show=(a,v)=>{const e=b(a);if(e)e.style.visibility=v?'':'hidden'};
  const sh=b('shot'),pa=b('pass');if(!sh||!pa)return;
  sh.dataset.alt=has?'':'1';sh.textContent=tr(has?'Şut':'Kay');
  pa.textContent=tr(has?'Pas':mate&&fix?'Pas iste':'Değiştir');
  show('pass',has||(fix&&mode!=='6'?mate:mode!=='6'));
  show('thru',has);show('super',has);show('tackle',false);show('skill',true);show('jump',!has);
  show('clear',!!(owner&&owner.k&&owner.t===me.t));
}
function fire(){if(t0){const w=Math.min(1,(Date.now()-t0)/700);t0=0;press('shot',w)}}
function press(a,w){
  if(auto&&!over)return;
  if(net==='join'){q=[...q,[Date.now(),a,input(),w]].slice(-4)}
  else if(net==='off'||met)act(mode==='6'?P[0]:ctl[0],a,input(),w);
}
document.querySelectorAll('[data-go]').forEach(b=>b.onclick=()=>start(b.dataset.go));
document.querySelectorAll('[data-act]').forEach(b=>{const a=b.dataset.act;b.onpointerdown=e=>{if(a==='shot'){if(b.dataset.alt){press('tackle');return}b.setPointerCapture(e.pointerId);t0=Date.now()}else press(a)};if(a==='shot'){b.onpointerup=fire;b.onpointercancel=()=>t0=0}});
$('home').onclick=()=>quit();
const joy=$('joy'),knob=$('knob');
function steer(e){
  const r=joy.getBoundingClientRect();
  let x=(e.clientX-r.left-r.width/2)/(r.width*.36),y=(e.clientY-r.top-r.height/2)/(r.height*.36);const l=Math.max(1,hyp(x,y));
  jx=x/l;jy=y/l;knob.style.transform=`translate(${jx*32}px,${jy*32}px)`;
}
joy.onpointerdown=e=>{joy.setPointerCapture(e.pointerId);steer(e)};
joy.onpointermove=e=>{if(joy.hasPointerCapture(e.pointerId))steer(e)};
joy.onpointerup=joy.onpointercancel=()=>{jx=jy=0;knob.style.transform=''};
onkeydown=e=>{if(!$('menu').hidden)return;const k=e.key.toLowerCase();keys[k]=1;const a={' ':'shot',k:'pass',l:'thru',j:'skill',i:'super',o:'jump',u:'tackle',h:'clear'}[k];if(a&&!e.repeat){if(a==='shot')t0=Date.now();else press(a)}if(k===' '||k.startsWith('arrow'))e.preventDefault()};
onkeyup=e=>{keys[e.key.toLowerCase()]=0;if(e.key===' ')fire()};
let cup=null,boss=false,T={n:[],w:{},go:false},cupCode='';
function say(text,click){
  const e=document.createElement(click?'button':'div');e.textContent=text;if(click)e.onclick=click;$('tl').append(e);
}
function tree(){
  if(!cup)return;
  const peers=cup.peers();
  if(boss&&!T.go){
    const before=String(T.n);
    T.n=[$('tn').value.trim(),...peers.filter(p=>!p.sameTab&&p.presence.n).map(p=>String(p.presence.n).slice(0,10))].slice(0,8);
    if(before!==String(T.n))cup.presence({T}).catch(()=>{});
  }
  const org=peers.find(p=>p.presence.T),d=boss?T:org&&org.presence.T;
  $('tl').textContent='';
  if(!d||!Array.isArray(d.n))return say('Turnuvayı kuran bekleniyor…');
  const names=d.n.slice(0,8).map(String),w=d.w||{};
  if(!d.go){
    say('Katılanlar ('+names.length+'/8): '+names.join(', '));
    if(boss&&names.length>1)say('Turnuvayı başlat',()=>{T.go=true;push()});
    return;
  }
  let size=2;while(size<names.length)size*=2;
  let pairs=[],k=0;
  for(let i=0;i<size/2;i++)pairs.push([names[i],names[i+size/2]||null]);
  while(pairs.length){
    const wins=pairs.map(([a,b])=>{
      if(b===null)return a;
      const id=++k,won=w[id]===0?a:w[id]===1?b:undefined;
      if(a&&b){
        say(a+' - '+b+(won?' ✅ '+won:' (maç kodu: '+cupCode+'m'+id+')'));
        if(boss&&!won){say(a+' kazandı',()=>{T.w[id]=0;push()});say(b+' kazandı',()=>{T.w[id]=1;push()})}
      }
      return won;
    });
    if(wins.length===1){if(wins[0])say('🏆 Şampiyon: '+wins[0]);break}
    pairs=[];for(let i=0;i<wins.length;i+=2)pairs.push([wins[i],wins[i+1]]);
  }
}
function push(){cup.presence({T}).catch(()=>{});tree()}
async function enter(isBoss){
  const n=$('tn').value.trim(),c=$('tc').value.toLowerCase().replace(/[^a-z0-9]/g,'');
  $('tl').textContent='';
  if(!n||!c)return say('Adını ve turnuva kodunu yaz.');
  try{
    const lobby=window.claude&&await window.claude.use('room');
    if(!lobby)throw 0;
    if(cup)await cup.leave();
    cup=await lobby.join('cup-'+c);cupCode=c;boss=isBoss;T={n:[],w:{},go:false};
    await cup.presence(boss?{T,n:null}:{n,T:null});
    cup.onPeers(tree);tree();
  }catch(e){say('Online bağlantı kurulamadı.')}
}
$('tbtn').onclick=()=>{$('tour').hidden=false};
$('tback').onclick=()=>{$('tour').hidden=true};
$('tkur').onclick=()=>enter(true);
$('tgir').onclick=()=>enter(false);
const L={
'Süper Lig':'Galatasaray ry,Fenerbahçe yn,Beşiktaş kw,Trabzonspor ms,Başakşehir on,Göztepe yr,Samsunspor rw,Çaykur Rizespor gs,Konyaspor gw,Kocaelispor gk,Alanyaspor og,Gaziantep FK rk,Kasımpaşa nw,Gençlerbirliği rk,Eyüpspor py,Erzurumspor bw,Amed SF gr,Çorum FK rk',
'1. Lig':'Antalyaspor rw,Kayserispor yr,Fatih Karagümrük rk,Bursaspor gw,Sivasspor rw,Bodrum FK gw,Esenler Erokspor gy,Iğdır FK gw,Sarıyer bw,Keçiörengücü pw,Bandırmaspor mw,İstanbulspor yk,Pendikspor rw,Batman Petrolspor rw,Muğlaspor gw,Mardin 1969 rn,Ümraniyespor rw,Boluspor rw,Manisa FK kw,Vanspor rk',
'Premier League':'Arsenal rw,Aston Villa ms,Bournemouth rk,Brentford rw,Brighton bw,Chelsea bw,Coventry sw,Crystal Palace br,Everton bw,Fulham wk,Hull City ok,Ipswich bw,Leeds wy,Liverpool rr,Man City sw,Man United rk,Newcastle kw,Nottingham Forest rw,Sunderland rw,Tottenham wn',
'La Liga':'Real Madrid wy,Barcelona mb,Atlético Madrid rw,Athletic Bilbao rw,Alavés bw,Real Betis gw,Celta sw,Deportivo bw,Elche wg,Espanyol bw,Getafe bn,Levante mb,Málaga sw,Osasuna rn,Racing Santander wg,Rayo wr,Real Sociedad bw,Sevilla wr,Valencia wk,Villarreal yn',
'Serie A':'Inter bk,Milan rk,Juventus kw,Napoli sw,Roma my,Lazio sw,Atalanta bk,Bologna mn,Cagliari mn,Como bw,Fiorentina pw,Frosinone yb,Genoa rn,Lecce yr,Monza rw,Parma wk,Sassuolo gk,Torino mw,Udinese wk,Venezia kg',
'Bundesliga':'Bayern Münih rw,Dortmund yk,Leverkusen rk,Leipzig wr,Stuttgart wr,Frankfurt kr,Freiburg rk,Hoffenheim bw,Mainz rw,Werder gw,Gladbach wg,Union Berlin ry,Augsburg wg,Köln wr,Hamburg wb,Schalke bw,Paderborn bk,Elversberg wk',
'Ligue 1':'PSG nr,Marseille ws,Lyon wb,Monaco rw,Lille rn,Lens yr,Rennes rk,Strasbourg bw,Nice rk,Brest rw,Toulouse pw,Auxerre wb,Angers kw,Le Havre sn,Lorient ok,Paris FC ns,Troyes bw,Le Mans ry'};
const HEX={r:'#d9232e',y:'#ffd21f',b:'#2357d9',n:'#14265c',g:'#178a45',w:'#f4f4f4',k:'#151515',o:'#f57c1f',p:'#7a3fb0',m:'#8a1538',s:'#6cc3f0'};
let kits=['Sen|br','Rakip|rw'];
const kit=t=>{const [n,c]=String(kits[t]).slice(0,40).split('|');return [n,HEX[c&&c[0]]||'#2357d9',HEX[c&&c[1]]||'#f4f4f4']};
const PW={'Amed SF':75,Galatasaray:82,'Fenerbahçe':82,'Beşiktaş':79,Trabzonspor:79,'Başakşehir':75,Samsunspor:74,'Göztepe':74,Arsenal:91,'Man City':90,Liverpool:89,Chelsea:86,'Man United':84,'Aston Villa':84,Tottenham:83,Newcastle:83,'Real Madrid':92,Barcelona:90,'Atlético Madrid':86,Inter:88,Napoli:85,Milan:84,Juventus:83,'Bayern Münih':92,Dortmund:84,Leverkusen:83,PSG:92,Marseille:81,Monaco:80};
const BASE={'Süper Lig':70,'1. Lig':62,'Premier League':78,'La Liga':75,'Serie A':75,Bundesliga:75,'Ligue 1':73};
const pc={},power=n=>pc[n]??=PW[n]||BASE[Object.keys(L).find(k=>L[k].split(',').some(x=>x.slice(0,x.lastIndexOf(' '))===n))]||70;
const opt=(v,t)=>{const o=document.createElement('option');o.value=v;o.textContent=t;return o};
for(const [l,t,d] of [['lg','tk','Süper Lig'],['lg2','tk2','Süper Lig']]){
  const fill=()=>{$(t).textContent='';for(const x of L[$(l).value].split(',')){const n=x.slice(0,x.lastIndexOf(' '));$(t).append(opt(n+'|'+x.slice(n.length+1),n+' · '+power(n)))}};
  for(const k in L)$(l).append(opt(k,k));
  $(l).value=d;$(l).onchange=fill;fill();
}
let me_='',friends=[],hall=null;
try{me_=localStorage.getItem('ad')||'';friends=JSON.parse(localStorage.getItem('ark'))||[]}catch(e){}
const keep=()=>{try{localStorage.setItem('ad',me_);localStorage.setItem('ark',JSON.stringify(friends))}catch(e){}};
function row(text,label,click){
  const d=document.createElement('div');d.className='row';
  const s=document.createElement('span');s.textContent=text;d.append(s);
  if(label){const b=document.createElement('button');b.textContent=label;b.onclick=click;d.append(b)}
  $('fl').append(d);
}
function pals(){
  tvList();
  $('fl').textContent='';
  if(!me_)return row('Adını yazıp kaydet.');
  if(!hall)return row('Kayıtlı: '+me_+' (çevrim içi liste şu an yok)');
  const on=hall.peers().filter(p=>!p.sameTab&&p.presence.pn).map(p=>({id:p.peer,n:String(p.presence.pn).slice(0,12),inv:p.presence.inv}));
  const mine=hall.peers().find(p=>p.sameTab);
  for(const o of on)if(o.inv&&mine&&o.inv.to===mine.peer)row(o.n+' seni maça çağırıyor','Katıl',()=>{$('code').value=String(o.inv.code).slice(0,12);start('join')});
  for(const f of friends){
    const o=on.find(o=>o.n===f);
    if(o)row('🟢 '+f,'Davet et',()=>{const code='d'+Math.random().toString(36).slice(2,8);$('code').value=code;hall.presence({inv:{to:o.id,code}}).catch(()=>{});start('host')});
    else row('⚪ '+f,'Sil',()=>{friends=friends.filter(x=>x!==f);keep();pals()});
  }
  for(const o of on)if(!friends.includes(o.n))row(o.n+' çevrim içi','Ekle',()=>{friends.push(o.n);keep();pals()});
  if(!on.length&&!friends.length)row('Şu an çevrim içi kimse yok.');
}
async function meet(){
  try{
    if(!hall){const r=window.claude&&await window.claude.use('room');if(r){hall=r;hall.onPeers(pals)}}
    if(hall&&me_)await hall.presence({pn:me_});
  }catch(e){hall=null}
  pals();
}
$('psave').onclick=()=>{me_=$('pn').value.trim().slice(0,12);keep();$('tn').value=me_.slice(0,10);meet()};
$('pn').value=me_;$('tn').value=me_.slice(0,10);meet();
const rec=()=>{try{return JSON.parse(localStorage.getItem('kar'))||[0,0,0]}catch(e){return[0,0,0]}};
const coins=()=>{try{return +localStorage.getItem('para')||0}catch(e){return 0}};
const get=(k,d)=>{try{return JSON.parse(localStorage.getItem(k))??d}catch(e){return d}},put=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}};
function extra(a,b){
  const today=new Date().toDateString(),streak=a>b?get('seri',0)+1:0,badges=get('rozet',[]);let bonus=0;
  put('seri',streak);
  if(streak>=3)bonus+=5;
  if(a>=2&&get('gorev','')!==today){put('gorev',today);bonus+=15}
  for(const [name,ok] of [['🥇 İlk galibiyet',a>b],['🧱 Gol yemeden kazan',a>b&&b===0],['🔥 3’te 3',streak>=3],['💥 5 gol attın',a>=5]])if(ok&&!badges.includes(name)){badges.push(name);bonus+=10}
  put('rozet',badges);put('para',get('para',0)+bonus);
}
const status=()=>'\nSeri: '+get('seri',0)+' · Günlük görev (bir maçta 2 gol): '+(get('gorev','')===new Date().toDateString()?'✅':'+15 🪙')+'\n'+get('rozet',[]).join(' · ');
const show=()=>{const [w,d,l]=rec();$('kar').textContent='Kariyer: '+w+' galibiyet · '+d+' beraberlik · '+l+' mağlubiyet · 🪙 '+coins()+status()};
function save(){const r=rec(),a=score[myT],b=score[1-myT];extra(a,b);r[a>b?0:a===b?1:2]++;try{localStorage.setItem('para',(+localStorage.getItem('para')||0)+(a>b?10:a===b?3:1))}catch(e){}try{localStorage.setItem('kar',JSON.stringify(r))}catch(e){}show()}
show();
$('pz').onclick=()=>{if(net!=='off')return;paused=!paused;$('pz').textContent=paused?'▶':'⏸'};
$('snd').onclick=()=>{mute=!mute;$('snd').textContent=mute?'🔇':'🔊';if(mute)try{speechSynthesis.cancel()}catch(e){}};
let special=null,shot=null;
const fc=$('fc').getContext('2d');
function openFk(){
  const mine=special.t===0;
  shot={sx:special.sx||(special.open?70+Math.random()*260:200),mine,pen:special.pen,t:0,path:[],fly:false,res:'',kx:200,ky:200,dive:null,aim:null,curl:0,last:performance.now()};
  if(!mine){shot.aim={x:75+Math.random()*250,y:125+Math.random()*110};if(Math.random()<.12)shot.aim.x=Math.random()<.5?30:370}
  $('fx').hidden=!special.train;$('fk').hidden=false;requestAnimationFrame(fkLoop);
}
function at(p){
  const a=shot.aim,u=1-p,cx=(shot.sx+a.x)/2+shot.curl*2,cy=(440+a.y)/2-60;
  return {x:u*u*shot.sx+2*u*p*cx+p*p*a.x,y:u*u*440+2*u*p*cy+p*p*a.y};
}
function fkPoint(e){const r=$('fc').getBoundingClientRect(),k=Math.min(r.width/400,r.height/500);return {x:(e.clientX-r.left-(r.width-400*k)/2)/k,y:(e.clientY-r.top-(r.height-500*k)/2)/k}}
$('fc').onpointerdown=e=>{
  if(!shot||shot.res)return;const q=fkPoint(e);
  if(shot.mine){if(!shot.fly){shot.path=[q];$('fc').setPointerCapture(e.pointerId)}}
  else if(!shot.dive){shot.path=[q];$('fc').setPointerCapture(e.pointerId)}
};
$('fc').onpointermove=e=>{if(shot&&!shot.fly&&shot.path.length&&shot.mine||shot&&!shot.mine&&!shot.dive&&shot.path.length)shot.path.push(fkPoint(e))};
$('fc').onpointerup=()=>{
  if(shot&&!shot.mine){
    if(!shot.dive&&shot.path.length&&!shot.res){const q=shot.path[shot.path.length-1];shot.dive={x:Math.max(85,Math.min(315,q.x)),y:Math.max(135,Math.min(230,q.y))}}
    return;
  }
  if(!shot||!shot.mine||shot.fly||!shot.path.length)return;
  const a=shot.path[0],b=shot.path[shot.path.length-1],m=shot.path[shot.path.length>>1];
  if(b.y>360){shot.path=[];return}
  shot.aim=b;shot.curl=Math.max(-90,Math.min(90,m.x-(a.x+b.x)/2));shot.fly=true;shot.t=0;
  const smart=Math.random()<(level==='hard'?.7:level==='mid'?.5:.3);
  shot.dive=smart?{x:b.x+Math.random()*50-25,y:b.y+Math.random()*40-20}:{x:80+Math.random()*240,y:130+Math.random()*100};
};
function man(x,y,c,s){fc.fillStyle=c;fc.fillRect(x-12*s,y-18*s,24*s,40*s);fc.beginPath();fc.arc(x,y-28*s,10*s,0,7);fc.fillStyle='#f2c9a0';fc.fill()}
function fkLoop(now){
  if(!shot)return;
  const s=shot,dt=Math.min(.033,(now-s.last)/1000);s.last=now;s.t+=dt;
  if(!s.mine&&!s.fly&&s.t>1.4){s.fly=true;s.t=0}
  const p=s.fly?Math.min(1,s.t/(s.mine?.8:1)):0,b=p?at(p):{x:s.sx,y:440};
  if(s.dive&&s.fly&&(!s.mine||p>.3)){const k=Math.min(1,dt*7);s.kx+=(s.dive.x-s.kx)*k;s.ky+=(s.dive.y-s.ky)*k}
  if(s.fly&&!s.res){
    if(s.mine&&!s.pen&&!special.open&&p>.4&&p<.55&&b.x>145&&b.x<255&&b.y>255){s.res='BARAJ!';s.t=0}
    else if(p>=1){
      const inside=b.x>62&&b.x<338&&b.y>112&&b.y<252;
      s.res=!inside?'AUT!':Math.hypot(b.x-s.kx,b.y-s.ky)<(s.mine?48:65)?'KURTARDI!':'GOOOL!';s.t=0;
    }
    s.end=b;
  }
  const d=s.res?s.end:b;
  fc.fillStyle='#0d2b4a';fc.fillRect(0,0,400,250);fc.fillStyle='#2a7d43';fc.fillRect(0,250,400,250);
  for(let i=0;i<160;i++){fc.fillStyle=['#e8432e','#ffe14d','#fff','#6cc3f0'][i%4];fc.fillRect((i*47)%400,(i*29)%90,5,5)}
  fc.strokeStyle='#ffffff55';fc.lineWidth=1;
  for(let x=60;x<=340;x+=20){fc.beginPath();fc.moveTo(x,110);fc.lineTo(x,250);fc.stroke()}
  fc.strokeStyle='#fff';fc.lineWidth=6;fc.strokeRect(60,110,280,142);
  const lean=(s.kx-200)/115*1.3;fc.save();fc.translate(s.kx,s.ky);fc.rotate(lean);man(0,8,'#35e0b0',1.3);fc.restore();
  if(!s.pen&&!special.open)for(let i=0;i<4;i++)man(160+i*27,300,kit(s.mine?1:0)[1],1.1);
  fc.beginPath();fc.arc(d.x,d.y,16-7*p,0,7);fc.fillStyle='#fff';fc.fill();fc.strokeStyle='#111';fc.lineWidth=2;fc.stroke();
  if(s.path.length>1&&!s.res&&(s.mine?!s.fly:!s.dive)){fc.strokeStyle='#ffe14d';fc.lineWidth=4;fc.beginPath();s.path.forEach(q=>fc.lineTo(q.x,q.y));fc.stroke()}
  fc.textAlign='center';fc.fillStyle='#fff';fc.font='bold 26px system-ui';
  fc.fillText(s.pen?'PENALTI':special.open?'ŞUT':'SERBEST VURUŞ',200,45);
  if(special.train){fc.font='bold 18px system-ui';fc.fillText('Gol: '+trn[0]+' / '+trn[1],200,72)}
  fc.font='bold 16px system-ui';fc.fillText(s.mine?'Toptan kaleye doğru parmağını kaydır':'Atlayacağın yöne doğru çizgi çek',200,480);
  if(s.res){fc.font='bold 48px system-ui';fc.fillStyle='#ffe14d';fc.fillText(s.res,200,370);if(s.t>1.4){closeFk(s.res==='GOOOL!');return}}
  requestAnimationFrame(fkLoop);
}
function closeFk(goal){
  const {t,shoot}=special;
  if(special.train){trn[0]+=goal?1:0;trn[1]++;shot=null;openFk();return}
  special=shot=null;$('fk').hidden=true;last=0;
  if(goal){score[t]++;scored(t?N:0,t)}
  if(goal&&mode==='g'&&!shoot){over=true;return}
  if(shoot){
    pen++;
    if(pen>=6&&pen%2===0&&score[0]!==score[1]){over=true;return}
    setPen();
  }else if(goal){kickoff(1-t);msg='GOOOL!';wait=1.5}
  else restart('Aut',1-t,200,t?550:50,P[(1-t)*N+N-1]);
}
const KADRO={'Başakşehir':'Selke,Shomurodov,Brnic,Kemen,Kaluzinski,Onur,Opoku,Muhammed'.split(','),'Göztepe':'Armstrong,Antunes,Miroshi,Matos,Cherni,Taha,Arda Okan,Luka'.split(','),Samsunspor:'Mouandilmadji,Emre Kılınç,Jarju,Celil,Makoumbou,Tomasson,Mendes,Okan'.split(','),'Çaykur Rizespor':'Sowe,Kutucu,Olawoyin,Laçi,Borrelli,Taylan,Mocsi,Fofana'.split(','),Konyaspor:'Muleka,Enis Destan,Dompé,Jevtovic,Melih,Adil,Masuaku,Bahadır'.split(','),Kocaelispor:'Petkovic,Agyei,Baku,Berkan,Susoho,Rivas,Dijksteel,Serhat'.split(','),Alanyaspor:'Hagi,Elia,Fernandes,Ruan,Makouta,Enes,Lima,Victor'.split(','),'Gaziantep FK':'Stewart,Maxim,Kozlowski,Sorescu,Ogün,Sylla,Abena,Tobiasz'.split(','),'Kasımpaşa':'Hajradinovic,Baldursson,Winck,Ilie,Jessen,Elson,Ayberk,Gianniotis'.split(','),'Gençlerbirliği':'Onyekuru,Koita,Csoboth,Hanousek,Oğulcan,Goutas,Pereira,Velho'.split(','),'Eyüpspor':'Pintor,Sabiri,Boutobba,Abdullahi,Massanga,El Yamiq,Jules,Moldovan'.split(','),Erzurumspor:'Eren Tozlu,Cardoso,Rodriguez,Owusu,Baiye,Gerxhaliu,Giorbelidze,Ertuğrul'.split(','),'Amed SF':'Orban,Saba,Sor,Lutin,Raveloson,Furkan,Dellova,Lafont'.split(','),'Çorum FK':'Ramirez,Kyziridis,Mahmic,Ramadani,Penetra,Çağlar,Borza,Felipe'.split(','),'Beşiktaş':['Vlahovic','Trossard','Orkun','Cerny','Olaitan','Salih','Agbadou','Nübel'],Trabzonspor:['Salah','Onuachu','Saviolo','Muçi','Ozan','Savic','Pina','Onana'],Galatasaray:['Osimhen','Barış Alper','Yunus','Sané','Sara','Torreira','Davinson','Uğurcan'],'Fenerbahçe':['Muriqi','Greenwood','Oğuz','Kanté','Guendouzi','Skriniar','Aké','Ederson']};
    for(const x of 'Arsenal:Havertz,Ødegaard,Madueke,Rice,Bruno G.,Saliba,Gabriel,Raya;Aston Villa:Jackson,McGinn,Manzambi,Alysson,Barkley,Kamara,Cash,Suzuki;Bournemouth:Evanilson,Kroupi,Rayan,Tavernier,Scott,Adams,Truffert,Petrovic;Brentford:Thiago,Damsgaard,Ouattara,Anthony,Janelt,Sangaré,Ajer,Valdimarsson;Brighton:Kostoulas,Gomez,De Cuyper,Hinshelwood,Gross,Kadıoğlu,Vuskovic,Verbruggen;Chelsea:João Pedro,Palmer,Rogers,Neto,Caicedo,Lavia,Colwill,Martínez;Coventry:Thomas-Asante,Rudoni,Yirenkyi,Hamer,Torp,Van Ewijk,Amenda,Rushworth;Crystal Palace:Nketiah,Pino,Osorio,Kamada,Wharton,McNeil,Richards,Henderson;Everton:Barry,Grealish,Dewsbury-Hall,Dibling,Hackney,Tarkowski,Branthwaite,Pickford;Fulham:Muniz,Iwobi,Cairney,Berge,Reed,Bassey,Castagne,Leno;Hull City:Ansah,Thomas,Belloumi,Crooks,Slater,Giles,Egan,Tzolakis;Ipswich:Emersonn,Fatawu,Enciso,Florentino,Lukic,Davis,O’Shea,Walton;Leeds:Calvert-Lewin,Wilson,Tanaka,Gruev,Longstaff,Bogle,Elvedi,Trafford;Liverpool:Isak,Gakpo,Wirtz,Barcola,Mac Allister,Szoboszlai,Kerkez,Alisson;Man City:Haaland,Doku,Ndiaye,Enzo,Anderson,Gvardiol,Guéhi,Donnarumma;Man United:Rashford,Bruno F.,Mbeumo,Mount,Mainoo,Maguire,Dalot,Lammens;Newcastle:Fernández-Pardo,Barnes,Joelinton,Murphy,Nico,Botman,Hall,Hornicek;Nottingham Forest:Delap,Gibbs-White,McAtee,Yates,Schlager,Williams,Milenković,Sels;Sunderland:Angulo,Diarra,Sadiki,Mukiele,Reinildo,Meunier,Danso,Roefs;Tottenham:Solanke,Kudus,Tel,Maddison,Tonali,Van de Ven,Porro,Kinský'.split(';')){const [t,v]=x.split(':');KADRO[t]=v.split(',')}
let simT;
$('seeb').onclick=()=>{if($('mode').value==='6')$('mode').value='n';start('mid');auto=true;document.querySelector('nav').style.display='none'};
$('simb').onclick=()=>{
  clearInterval(simT);
  const names=['tk','tk2'].map(id=>$(id).value.split('|')[0]),goals=[0,0],events=[];
  let m=0;
  while((m+=3+Math.random()*9|0)<=90){
    const t=Math.random()<1/(1+10**((power(names[1])-power(names[0]))/25))?0:1,k=KADRO[names[t]],who=k?k[Math.random()*5|0]:names[t],r=Math.random();
    const text=r<.3?'⚽ GOL! '+who:r<.5?'🧤 Kaleci kurtardı: '+who:r<.65?'🥅 Direk! '+who:r<.8?'🟨 Sarı kart: '+who:r<.9?'🚩 Korner: '+names[t]:'↗️ Aut: '+who;
    events.push([m,t,text,r<.3]);
  }
  $('simo').textContent='';
  const line=x=>{const d=document.createElement('div');d.textContent=x;$('simo').append(d);d.scrollIntoView({block:'nearest'})};
  const head=document.createElement('b');head.textContent=names[0]+' 0 - 0 '+names[1];$('simo').append(head);
  simT=setInterval(()=>{
    const v=events.shift();
    if(!v){clearInterval(simT);line('⏱ Maç bitti: '+(goals[0]===goals[1]?'Berabere':names[goals[0]>goals[1]?0:1]+' kazandı 🏆'));return}
    const [min,t,text,goal]=v;
    if(goal){goals[t]++;head.textContent=names[0]+' '+goals[0]+' - '+goals[1]+' '+names[1]}
    line(min+"' "+text);
  },700);
};
$('rnd').onclick=async()=>{
  await meet();
  if(!hall){$('info').textContent='Online bağlantı bu görünümde kurulamadı.';return}
  if($('mode').value==='6')$('mode').value='n';
  const o=hall.peers().find(p=>!p.sameTab&&p.presence.seek);
  const code=o?String(o.presence.seek).slice(0,12):'r'+Math.random().toString(36).slice(2,8);
  $('code').value=code;
  if(!o)hall.presence({seek:code}).catch(()=>{});
  start(o?'join':'host');
};
let lgm=false,LG=null;
try{LG=JSON.parse(localStorage.getItem('lig'))}catch(e){}
const names=l=>L[l].split(',').map(x=>x.slice(0,x.lastIndexOf(' ')));
function fixtures(){
  const a=names(LG.l);if(a.length%2)a.push(null);
  const n=a.length,rest=a.slice(1),r=LG.w%(n-1),row=[a[0],...rest.slice(r),...rest.slice(0,r)];
  return Array.from({length:n/2},(_,i)=>[row[i],row[n-1-i]]);
}
const goalsOf=(a,b)=>{const p=.45/(1+10**((power(b)-power(a))/25));let g=0;for(let i=0;i<7;i++)if(Math.random()<p)g++;return g};
function add(a,x,y){const r=LG.tb[a]||(LG.tb[a]=[0,0,0]);r[0]++;r[1]+=x-y;r[2]+=x>y?3:x===y?1:0}
function week(x,y){
  for(const [a,b] of fixtures()){
    if(!a||!b)continue;
    const mine=a===LG.me||b===LG.me,other=a===LG.me?b:a;
    const s=mine?[x??goalsOf(LG.me,other),y??goalsOf(other,LG.me)]:[goalsOf(a,b),goalsOf(b,a)];
    const [h,g]=mine?[LG.me,other]:[a,b];
    add(h,s[0],s[1]);add(g,s[1],s[0]);
    if(mine)LG.last=h+' '+s[0]+' - '+s[1]+' '+g;
  }
  LG.w++;keepLig();
}
const keepLig=()=>{try{localStorage.setItem('lig',JSON.stringify(LG))}catch(e){}};
function ligView(){
  const box=$('lig');box.textContent='';box.hidden=false;
  const el=(tag,text,click)=>{const e=document.createElement(tag);e.textContent=text;if(click)e.onclick=click;box.append(e);return e};
  el('h2','Lig modu');
  if(!LG){
    const l=el('select',''),t=el('select','');
    for(const k in L)l.append(opt(k,k));
    const fill=()=>{t.textContent='';for(const n of names(l.value))t.append(opt(n,n+' · '+power(n)))};l.onchange=fill;fill();
    el('button','Sezonu başlat',()=>{LG={l:l.value,me:t.value,w:0,last:'',tb:Object.fromEntries(names(l.value).map(n=>[n,[0,0,0]]))};keepLig();ligView()});
  }else{
    const n=names(LG.l).length,total=n%2?n:n-1;
    if(LG.last)el('div','Son maçın: '+LG.last);
    const rank=Object.entries(LG.tb).sort((a,b)=>b[1][2]-a[1][2]||b[1][1]-a[1][1]);
    if(LG.w>=total)el('h3','🏆 Şampiyon: '+rank[0][0]);
    else{
      const f=fixtures().find(p=>p.includes(LG.me)),o=f[0]===LG.me?f[1]:f[0];
      el('h3','Hafta '+(LG.w+1)+'/'+total+': '+(o?LG.me+' - '+o:'Bu hafta bay geçiyorsun'));
      if(o)el('button','▶ Maçımı oyna',()=>{
        for(const [a,b,name] of [['lg','tk',LG.me],['lg2','tk2',o]]){$(a).value=LG.l;$(a).onchange();$(b).value=[...$(b).options].find(x=>x.value.startsWith(name+'|')).value}
        $('mode').value='n';box.hidden=true;start('mid');lgm=true;
      });
      el('button','⏩ Haftayı simüle et',()=>{week();ligView()});
    }
    const table=el('table','');
    [['#','Takım','O','AV','P'],...rank.map(([name,r],i)=>[i+1,name,...r])].forEach(c=>{const tr=table.insertRow();if(c[1]===LG.me)tr.className='me';c.forEach(v=>tr.insertCell().textContent=v)});
    el('button','Sezonu sıfırla',()=>{LG=null;keepLig();ligView()});
  }
  el('button','Ana menü',()=>{box.hidden=true});
}
$('lgb').onclick=ligView;
let trn=[0,0];
document.querySelectorAll('[data-tr]').forEach(b=>b.onclick=()=>{const k=b.dataset.tr;trn=[0,0];level='mid';special={t:0,pen:k==='pen',open:k==='shot',train:true};openFk()});
$('fx').onclick=()=>{special=shot=null;$('fk').hidden=true};
$('fc').onpointercancel=()=>{if(shot&&(shot.mine?!shot.fly:!shot.dive))shot.path=[]};
for(const id of ['fk','c'])$(id).addEventListener('touchmove',e=>e.preventDefault(),{passive:false});
addEventListener('error',e=>{$('info').textContent='Hata: '+e.message+' ('+e.lineno+')';const d=$('err');d.textContent='Hata: '+e.message+' ('+e.lineno+')';d.hidden=false});
const ITEMS=[['b1','Pembe top',20,'bc','#ff5fb0'],['b2','Yeşil top',20,'bc','#7cff4f'],['b3','Altın top',60,'bc','#d4a514'],['p1','Gece mavisi zemin',40,'pit','3'],['p2','Mor zemin',40,'pit','4'],['k1','Yıldız kutlaması',30,'kut','⭐'],['k2','Ateş kutlaması',50,'kut','🔥'],['k3','Kupa kutlaması',100,'kut','🏆']];
let own=[],kut='';
try{own=JSON.parse(localStorage.getItem('dolap'))||[];kut=localStorage.getItem('kut')||''}catch(e){}
const unlock=([,name,,type,val])=>{if(type!=='kut')$(type).append(opt(val,(type==='bc'?'Top: ':'Zemin: ')+name))};
ITEMS.filter(i=>own.includes(i[0])).forEach(unlock);
function shopView(){
  const box=$('shop');box.textContent='';box.hidden=false;
  const el=(tag,text,click)=>{const e=document.createElement(tag);e.textContent=text;if(click)e.onclick=click;box.append(e)};
  el('h2','Dükkân · 🪙 '+coins());
  for(const item of ITEMS){
    const [id,name,price,type,val]=item,has=own.includes(id);
    el('button',name+(has?(type==='kut'&&kut===val?' ✅':' · Kullan'):' · 🪙 '+price),()=>{
      if(!has){
        if(coins()<price)return;
        const left=coins()-price;own.push(id);unlock(item);
        try{localStorage.setItem('para',left);localStorage.setItem('dolap',JSON.stringify(own))}catch(e){}
      }
      if(type==='kut'){kut=kut===val&&has?'':val;try{localStorage.setItem('kut',kut)}catch(e){}}
      else{$(type).value=val;$(type).onchange()}
      show();shopView();
    });
  }
  el('button','Ana menü',()=>{box.hidden=true});
}
$('shb').onclick=shopView;
const OPT=['mode','size','dur','sky','ofs','ctrl','bc','pit','wind','head','bsize','spd','pw','crd','big','hand'];
try{const v=JSON.parse(localStorage.getItem('ayar'))||{};for(const id of OPT)if(id in v)$(id).value=v[id]}catch(e){}
for(const id of OPT)$(id).onchange=()=>{try{localStorage.setItem('ayar',JSON.stringify(Object.fromEntries(OPT.map(i=>[i,$(i).value]))))}catch(e){}};
$('rndt').onclick=()=>{for(const [a,b] of [['lg','tk'],['lg2','tk2']]){const ks=Object.keys(L);$(a).value=ks[Math.random()*ks.length|0];$(a).onchange();const o=$(b).options;$(b).value=o[Math.random()*o.length|0].value}};
$('swp').onclick=()=>{const l=$('lg').value,t=$('tk').value,l2=$('lg2').value,t2=$('tk2').value;$('lg').value=l2;$('lg').onchange();$('tk').value=t2;$('lg2').value=l;$('lg2').onchange();$('tk2').value=t};
let lang='tr',cups=0,club='',db=null,uid=null,unsub=null;
try{lang=localStorage.getItem('dil')||'tr';cups=+localStorage.getItem('kupa')||0;club=localStorage.getItem('kulup')||''}catch(e){}
const D={'Şut':'Shoot|Tiro|Tir|Tiro|Удар','Pas':'Pass|Pase|Passe|Passa|Пас','Kay':'Slide|Entrada|Tacle|Scivolata|Подкат','Pas iste':'Call|Pídela|Appel|Chiama|Просить','Değiştir':'Switch|Cambiar|Changer|Cambia|Смена','Ara pası':'Through|Al hueco|Profondeur|Filtrante|Вразрез','Çalım':'Dribble|Regate|Dribble|Dribbling|Финт','Süper':'Super|Súper|Super|Super|Супер','Sıçra':'Dive|Estirada|Plongeon|Tuffo|Прыжок','Uzaklaştır':'Clear|Despejar|Dégager|Rinvia|Вынос','Sen':'You|Tú|Toi|Tu|Ты','Rakip':'Opponent|Rival|Adversaire|Avversario|Соперник','▶ Kolay maç':'▶ Easy|▶ Fácil|▶ Facile|▶ Facile|▶ Легко','▶ Orta':'▶ Medium|▶ Medio|▶ Moyen|▶ Medio|▶ Средне','▶ Zor maç':'▶ Hard|▶ Difícil|▶ Difficile|▶ Difficile|▶ Сложно','👀 Maçı izle':'👀 Watch|👀 Ver|👀 Regarder|👀 Guarda|👀 Смотреть','📺 Maçı simüle et':'📺 Simulate|📺 Simular|📺 Simuler|📺 Simula|📺 Симуляция','🔎 Rakip bul':'🔎 Find match|🔎 Buscar rival|🔎 Trouver|🔎 Cerca|🔎 Найти','Oda kur':'Create room|Crear sala|Créer|Crea stanza|Создать','Odaya katıl':'Join room|Unirse|Rejoindre|Entra|Войти','📊 Lig modu':'📊 League|📊 Liga|📊 Ligue|📊 Campionato|📊 Лига','🛍️ Dükkân':'🛍️ Shop|🛍️ Tienda|🛍️ Boutique|🛍️ Negozio|🛍️ Магазин','🏆 Turnuva':'🏆 Cup|🏆 Torneo|🏆 Tournoi|🏆 Torneo|🏆 Турнир','🏆 Sıralama ve kulüp':'🏆 Ranking & club|🏆 Ranking y club|🏆 Classement et club|🏆 Classifica e club|🏆 Рейтинг и клуб','Antrenman':'Training|Entrenamiento|Entraînement|Allenamento|Тренировка'};
const tr=x=>{const v=D[x];return lang==='tr'||!v?x:v.split('|')[['en','es','fr','it','ru'].indexOf(lang)]||x};
const translate=()=>document.querySelectorAll('#menu button,#menu legend,#pad button').forEach(e=>{e.dataset.o=e.dataset.o||e.textContent;e.textContent=tr(e.dataset.o)});
$('lang').value=lang;$('lang').onchange=()=>{lang=$('lang').value;try{localStorage.setItem('dil',lang)}catch(e){}lastCtx='';translate()};
translate();
const league=c=>c>=1000?'👑 Efsane':c>=600?'💎 Elmas':c>=300?'🥇 Altın':c>=100?'🥈 Gümüş':'🥉 Bronz';
const saveMe=()=>{if(db&&uid&&me_)db.doc('rank/'+uid).set({n:me_,cups,club}).catch(()=>{})};
const online=(async()=>{try{
  if(!window.claude)return;
  const user=await window.claude.use('user'),d=await window.claude.use('db');
  if(!user||!d)return;
  uid=await user.id();
  const snap=await d.doc('rank/'+uid).get();
  if(snap.exists){cups=+snap.data().cups||0;club=String(snap.data().club||'')}
  db=d;
}catch(e){}})();
async function cupResult(win){
  await online;cups=Math.max(0,cups+(win?30:-10));
  try{localStorage.setItem('kupa',cups)}catch(e){}
  banner=[(win?'+30':'-10')+' 🏆 ('+cups+')',Date.now()+4000];saveMe();
}
async function rankView(){
  const box=$('rank');box.textContent='';box.hidden=false;if(unsub){unsub();unsub=null}
  const el=(tag,text,click,to)=>{const e=document.createElement(tag);e.textContent=text;if(click)e.onclick=click;(to||box).append(e);return e};
  el('button','✕',()=>{box.hidden=true;if(unsub){unsub();unsub=null}});
  el('h2',league(cups)+' · 🏆 '+cups);
  el('div','Online galibiyet +30, mağlubiyet -10');
  if(!me_){el('div','Önce ana menüde oyuncu adını kaydet.');return}
  await online;
  if(!db){el('div','Sıralama ve kulüp bu görünümde açılamadı.');return}
  saveMe();
  el('h3','Sıralama');const list=el('div','Yükleniyor…');
  db.collection('rank').orderBy('cups','desc').limit(20).get().then(q=>{list.textContent='';q.docs.forEach((x,i)=>{const v=x.data();el('div',(i+1)+'. '+String(v.n).slice(0,12)+' · 🏆 '+(+v.cups||0)+(v.club?' · '+String(v.club).slice(0,12):''),null,list)})}).catch(()=>{list.textContent='Sıralama yüklenemedi.'});
  el('h3',club?'Kulüp: '+club:'Kulübün yok');
  const name=el('input','');name.placeholder='Kulüp adı';name.maxLength=12;
  el('button','Kulüp kur / katıl',()=>{const c=name.value.trim().toLowerCase().replace(/[^a-z0-9çğıöşü]/g,'');if(!c)return;club=c;try{localStorage.setItem('kulup',c)}catch(e){}saveMe();rankView()});
  if(!club)return;
  const chat=el('div','Henüz mesaj yok.'),msg=el('input',''),room='chat_'+club.replace(/[^a-z0-9]/g,c=>'x'+c.charCodeAt(0));
  msg.placeholder='Mesaj yaz';msg.maxLength=140;
  el('button','Gönder',()=>{const t=msg.value.trim();if(!t)return;msg.value='';db.doc(room+'/'+Date.now()+Math.random().toString(36).slice(2,6)).set({n:me_,text:t,t:Date.now()}).catch(()=>{msg.value=t;msg.placeholder='Gönderilemedi'})});
  unsub=db.collection(room).orderBy('t','desc').limit(30).onSnapshot(q=>{chat.textContent='';[...q.docs].reverse().forEach(x=>{const v=x.data();el('div',String(v.n).slice(0,12)+': '+String(v.text).slice(0,140),null,chat)})});
}
$('rkb').onclick=rankView;
async function reportView(){
  const box=$('rank');box.textContent='';box.hidden=false;if(unsub){unsub();unsub=null}
  const el=(tag,text,click,to)=>{const e=document.createElement(tag);e.textContent=text;if(click)e.onclick=click;(to||box).append(e);return e};
  el('button','✕',()=>{box.hidden=true});
  el('h2','🚩 Şikayet');
  const who=el('input','');who.placeholder='Kimi şikayet ediyorsun?';who.maxLength=12;
  const why=el('select','');why.style.cssText='width:min(100%,280px);height:42px';
  for(const r of ['Hile','Küfür / hakaret','Maçtan kaçma','Oyun hatası','Diğer'])why.append(opt(r,r));
  const note=el('input','');note.placeholder='Ne oldu?';note.maxLength=200;
  const info=el('div','');
  el('button','Gönder',async()=>{
    if(!note.value.trim()&&!who.value.trim()){info.textContent='İsim ya da açıklama yaz.';return}
    info.textContent='Gönderiliyor…';await online;
    try{
      if(!db)throw 0;
      await db.doc('report/'+uid).set({from:me_||'isimsiz',who:who.value.trim(),why:why.value,note:note.value.trim()});
      who.value=note.value='';info.textContent='Şikayetin iletildi ✅';
    }catch(e){info.textContent='Gönderilemedi.'}
  });
  await online;
  if(db)db.collection('report').limit(50).get().then(q=>{
    if(!q.docs.length)return;
    el('h3','Gelen şikayetler');
    q.docs.forEach(x=>{const v=x.data();el('div',String(v.why)+' · '+String(v.who||'?').slice(0,12)+' — '+String(v.note||'').slice(0,200)+' ('+String(v.from).slice(0,12)+')')});
  }).catch(()=>{});
}
$('rpb').onclick=reportView;
reset();$('tk2').selectedIndex=1;kits=[$('tk').value,$('tk2').value];const bye=()=>{$('intro').classList.add('bye');setTimeout(()=>{$('intro').hidden=true},500)};
const introT=setTimeout(bye,4500);
$('intro').onclick=()=>{clearTimeout(introT);try{ac=ac||new AudioContext();ac.resume();tone(2100,.5,'square')}catch(e){}bye()};
requestAnimationFrame(loop);
</script>
</body>
</html>
