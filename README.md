<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Ehsani Z. · Pixel World 1-1</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&family=VT323&display=swap" rel="stylesheet">
<style>
:root{--bg:#dfe9ff;--panel:#fff;--ink:#1b1740;--mut:#4d4780;--line:#1b1740;--acc:#0a9c8b;--gold:#ffb52e;color-scheme:light dark;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#15122e;--panel:#241f4a;--ink:#f6f1ff;--mut:#b9b0e0;--line:#0a0818;--acc:#1fc8b4}}
:root[data-theme="dark"]{--bg:#15122e;--panel:#241f4a;--ink:#f6f1ff;--mut:#b9b0e0;--line:#0a0818;--acc:#1fc8b4}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:'VT323',ui-monospace,Menlo,monospace;font-size:22px;line-height:1.25}
.px{font-family:'Press Start 2P',ui-monospace,Menlo,monospace;line-height:1.5}
main{max-width:960px;margin:0 auto;padding:16px}
.hud{display:flex;flex-wrap:wrap;gap:8px 24px;justify-content:space-between;font-size:13px;padding:14px 18px;background:#000;color:#fff;border:4px solid var(--line);border-bottom:0}
.hud b{display:block;color:#fff;font-weight:400;margin-bottom:8px}.coin{display:inline-block;width:12px;height:16px;background:#ffc21a;border:2px solid #8a5a00;border-radius:50%;margin-right:6px;vertical-align:-3px}
.screen{border:4px solid var(--line);box-shadow:6px 6px 0 var(--line);background:#4aa8e8;line-height:0}
canvas{width:100%;height:auto;aspect-ratio:16/9;image-rendering:pixelated;display:block;cursor:pointer}
.dialog{margin-top:20px;border:4px solid var(--line);background:var(--panel);padding:14px 16px;box-shadow:6px 6px 0 var(--line);min-height:92px}
.dialog h2{font-size:11px;margin:0 0 8px;color:var(--acc);font-weight:400}
.dialog p{margin:0;font-size:26px}
.ctl{display:flex;gap:10px;flex-wrap:wrap;margin-top:16px}
button,.btn{font:inherit;font-family:'Press Start 2P',ui-monospace,monospace;font-size:10px;color:var(--ink);background:var(--gold);border:4px solid var(--line);padding:10px 12px;box-shadow:4px 4px 0 var(--line);cursor:pointer;text-decoration:none;display:inline-block}
button:active,.btn:active{transform:translate(4px,4px);box-shadow:0 0 0 var(--line)}
button:focus-visible,.btn:focus-visible,a:focus-visible,canvas:focus-visible{outline:4px solid var(--acc);outline-offset:3px}
h2.sec{font-size:14px;margin:44px 0 16px;font-weight:400}
.levels{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:20px}
.lvl{border:4px solid var(--line);background:var(--panel);box-shadow:6px 6px 0 var(--line);padding:14px;display:flex;flex-direction:column;gap:8px}
.lvl small{font-family:'Press Start 2P',monospace;font-size:9px;color:var(--acc)}
.lvl h3{margin:0;font-size:24px;word-break:break-word}
.lvl p{margin:0;color:var(--mut)}
.lvl a{color:var(--ink);margin-top:auto}
.bars{display:grid;gap:14px;border:4px solid var(--line);background:var(--panel);box-shadow:6px 6px 0 var(--line);padding:16px}
.row{display:grid;grid-template-columns:110px 1fr 48px;gap:12px;align-items:center}
.bar{height:16px;background:color-mix(in srgb,var(--line) 20%,transparent)}
.bar i{display:block;height:100%;background:repeating-linear-gradient(90deg,var(--acc) 0 8px,transparent 8px 10px)}
footer{margin:44px 0 24px;display:flex;flex-wrap:wrap;gap:16px;justify-content:space-between;align-items:center}
footer p{margin:0;max-width:44ch;font-size:26px}
@media (max-width:520px){.row{grid-template-columns:80px 1fr 40px;font-size:18px}.dialog p{font-size:22px}}
</style>
</head>
<body>
<main>
  <div class="hud px">
    <div><b>SCORE</b><span id="sc">000000</span></div>
    <div><b>COINS</b><i class="coin"></i>×<span id="coins">00</span></div>
    <div><b>BUGS</b>×<span id="kills">00</span></div>
    <div><b>TIME</b><span id="tm">300</span></div>
    
  </div>

  <div class="screen"><canvas id="c" width="200" height="113" tabindex="0" aria-label="Animated pixel scene: a shark mascot runs, hits question blocks and eats a power-up"></canvas></div>

  <div class="dialog" aria-live="polite">
    <h2 class="px" id="ct">EHSANI Z. · FULL-STACK ENGINEER</h2>
    <p id="cp">Space or tap to jump, X to shoot. Hit the ? blocks and squash the bugs.</p>
  </div>

  <div class="ctl">
    <button id="pl" type="button">PAUSE</button>
    <button id="rs" type="button">RESTART</button>
    <a class="btn" href="https://github.com/ehsanidev">GITHUB</a>
    <a class="btn" href="https://sharknystudio.ir">WEBSITE</a>
  </div>

  <h2 class="sec px">SELECT LEVEL</h2>
  <div class="levels">
    <div class="lvl"><small class="px">1-1 · TypeScript · ★1</small><h3>browser-extensions-manager-ui</h3><p>Started 2025, updated 2026.</p><a href="https://github.com/ehsanidev/browser-extensions-manager-ui">Read the repository</a></div>
    <div class="lvl"><small class="px">1-2 · TypeScript · ★1</small><h3>Mobile-First-Login-Template</h3><p>Started 2026, updated 2026.</p><a href="https://github.com/ehsanidev/Mobile-First-Login-Template">Read the repository</a></div>
    <div class="lvl"><small class="px">1-3 · JavaScript · ★1</small><h3>sharkny-land</h3><p>Started 2025, updated 2026.</p><a href="https://github.com/ehsanidev/sharkny-land">Read the repository</a></div>
    <div class="lvl"><small class="px">1-4 · Open source · ★1</small><h3>ehsanidev</h3><p>Profile repository, 2023 to the present.</p><a href="https://github.com/ehsanidev/ehsanidev">Read the repository</a></div>
  </div>

  <h2 class="sec px">POWER METER</h2>
  <div class="bars" role="list">
    <div class="row" role="listitem"><span>TypeScript</span><div class="bar"><i style="width:77%"></i></div><span>77%</span></div>
    <div class="row" role="listitem"><span>JavaScript</span><div class="bar"><i style="width:11%"></i></div><span>11%</span></div>
    <div class="row" role="listitem"><span>CSS</span><div class="bar"><i style="width:10%"></i></div><span>10%</span></div>
    <div class="row" role="listitem"><span>HTML</span><div class="bar"><i style="width:2%"></i></div><span>2%</span></div>
    <div class="row" role="listitem"><span>Shell</span><div class="bar"><i style="width:1%"></i></div><span>1%</span></div>
  </div>

  <footer>
    <p>Let’s talk about the next build. Open to thoughtful teams and ambitious products. Building at Sharkny Studio, remote.</p>
    <a class="btn" href="https://github.com/ehsanidev">PLAY AGAIN</a>
  </footer>
</main>

<script>
const cv=document.getElementById('c'),x=cv.getContext('2d'),W=200,H=113,G=93;
const P={b:'#2b6fd6',l:'#7db3ff',w:'#f4f7ff',k:'#111827',t:'#1fc8b4',p:'#ff6fa5',q:'#d6336c',c:'#ff9ec0',m:'#7a1030',r:'#e4572e'};
const BODY=[
"......b.......",
".....bbb......",
"....bbbbb.....",
"..bbbbbbbbbb..",
".bbbbbbbbbkbbb",
"bbbbbbbbbbbbbb",
"bbbbbbbbbbwwbb",
".bwwwwwwwwwwb.",
"..wwwwwwwwww..",
"...bbbbbbbb..."];
const FEET=[["....bb.....bb.....","....bb.....bb.....","...kkk.....kkk...."],["...bb.......bb....","....bb.....bb.....","....kkk...kkk....."]];
const SHK=[".....b......pp.pp.","....bbb.....ppqpp.","...bbbbb..bbbbbbb.","b.bbbbbbbbbbbbbbb.","bbbbbbbbbbbbkwbbbb","bbbbbbbbbbbbkkbbbb","bbbbbbbbbbbccbbwww","b.bwwwwwwwwwwmmmw.","..bbwwwwwwwwwwwwb.","...bbbwwwwwwwwbb..","....bbbbbbbbbbb..."];
const BUG=["k....rrrr.","kk.rrrrrrr",".kkrrkrrkr",".kkrrrrrrr","..krrrrrrr"],LEGA="..k.k.k.k.",LEGB=".k.k.k.k..";
const MUSH=["..tttttt..",".tttwwttt.","tttwwwtttt","tttttttttt","ttwwwwwwtt","..wwwwww..","..wkwwkw..","..wwwwww.."];
const QM=[".###.","#...#","....#","..##.","..#..",".....","..#.."];
const MSG=[
["REPOSITORIES","6 public repositories. Building and sharing work in public."],
["STARS","4 stars. TypeScript, JavaScript and CSS."],
["CONTRIBUTIONS","86 contributions across 29 active days."],
["FOLLOWERS","170 followers on GitHub."],
["POWER-UP BLOCK","Something is coming out of the block..."]];
let sc,fy,vy,px,big,blocks,mush,coins,fr,n,flash,done,want,bugs,arrows,puffs,cool,kills,shoot,acc=0,last=0,run=!matchMedia('(prefers-reduced-motion: reduce)').matches;
const $=id=>document.getElementById(id);
function reset(){sc=0;fy=G;vy=0;px=54;big=false;mush=null;coins=[];fr=0;n=0;flash=0;done=0;want=false;bugs=[205,300,395,470,560,640].map(v=>({x:v,dead:false}));arrows=[];puffs=[];cool=0;kills=0;shoot=false;
 blocks=[150,240,330,420,510].map((v,i)=>({x:v,hit:false,bump:0,power:i==4}));
 $('coins').textContent=0;$('kills').textContent=0;$('ct').textContent='EHSANI Z. · FULL-STACK ENGINEER';$('cp').textContent='Space or tap to jump, X to shoot. Hit the ? blocks and squash the bugs.'}
function say(t,p){$('ct').textContent=t;$('cp').textContent=p}
function kill(bx){kills++;puffs.push({x:bx+sc,l:14});if(!done)say('BUG SQUASHED','Beetle '+kills+' down. Clean builds only.')}
function hud(){const set=(id,v)=>{const e=$(id);if(e.textContent!==v)e.textContent=v};set('sc',String(n*100+kills*200).padStart(6,'0'));set('coins',String(n).padStart(2,'0'));set('kills',String(kills).padStart(2,'0'));set('tm',String(Math.max(0,300-(fr/60|0))).padStart(3,'0'))}
function spr(m,X,Y,s,col,ol){for(let p=ol?0:1;p<2;p++)for(let j=0;j<m.length;j++)for(let i=0;i<m[j].length;i++){const c=m[j][i];if(c==='.')continue;const a=Math.round(X+i*s),b=Math.round(Y+j*s);if(p==0){x.fillStyle=ol;[[-1,0],[1,0],[0,-1],[0,1]].forEach(d=>x.fillRect(a+d[0]*s,b+d[1]*s,s,s))}else{x.fillStyle=col||P[c];x.fillRect(a,b,s,s)}}}
function hill(cx,w,h){for(let p=0;p<2;p++){x.fillStyle=p?'#62c23c':'#2f7d1f';for(let j=0;j<h;j+=2){const hw=(w/2)*Math.sqrt(1-(1-j/h)**2)-p*2;x.fillRect(Math.round(cx-hw),G-h+j+p*2,Math.round(hw*2),2)}}}
function cloud(X,Y){const R=[[6,0,12,4],[2,3,20,4],[0,6,24,4]];x.fillStyle='#3b82d6';R.forEach(r=>x.fillRect(X+r[0]-1,Y+r[1]-1,r[2]+2,r[3]+2));x.fillStyle='#fff';R.forEach(r=>x.fillRect(X+r[0],Y+r[1],r[2],r[3]));x.fillStyle='#bfe2ff';x.fillRect(X+3,Y+8,18,2);x.fillRect(X+9,Y+2,2,2);x.fillRect(X+15,Y+5,2,2)}
function pipe(X,h){const t=G-h;x.fillStyle='#0b3d0e';x.fillRect(X-1,t-1,22,9);x.fillRect(X+1,t+8,18,h-8);x.fillStyle='#2ca02c';x.fillRect(X,t,20,7);x.fillRect(X+2,t+8,16,h-8);x.fillStyle='#8fe36a';x.fillRect(X+2,t+1,3,5);x.fillRect(X+4,t+8,3,h-8);x.fillStyle='#1b7a1b';x.fillRect(X+14,t+8,3,h-8)}
function bush(X){x.fillStyle='#1f7a1f';x.fillRect(X-1,G-10,26,10);x.fillStyle='#4cc22e';x.fillRect(X,G-6,24,6);x.fillRect(X+3,G-9,8,3);x.fillRect(X+13,G-10,8,4);x.fillStyle='#8fe36a';x.fillRect(X+4,G-9,3,1);x.fillRect(X+14,G-10,3,1)}
function bricks(X,Y){for(let i=0;i<4;i++){const a=Math.round(X+i*11);x.fillStyle='#7a3b10';x.fillRect(a,Y,11,11);x.fillStyle='#e0883a';x.fillRect(a+1,Y+1,9,9);x.fillStyle='#f2b266';x.fillRect(a+1,Y+1,9,1)}}
function step(){
 const spd=mush?0:1;sc+=spd;fr++;
 const ph=(big?28:14),pw=(big?36:18),tgt=big?46:54;
 if(fy>=G&&vy>=0&&(want||blocks.some(b=>!b.hit&&b.x-sc>=56&&b.x-sc<60&&!mush))){vy=-4.6;want=false}
 vy+=.25;fy+=vy;if(fy>=G){fy=G;vy=0}
 if(mush&&fy>=G&&mush.x-sc>px+pw-6)px+=.8;else if(!mush&&px>tgt)px-=.5;else if(!mush&&px<tgt)px+=.5;
 const top=fy-ph;
 for(const b of blocks){if(b.bump>0)b.bump--;const sx=b.x-sc;
  if(!b.hit&&vy<0&&top<=G-40&&top>G-52&&sx<px+pw&&sx+16>px){b.hit=true;b.bump=8;vy=1;fy=G-40+ph;
   const i=blocks.indexOf(b);coins.push({x:b.x+6,y:G-60,vy:-3,l:34});
   if(b.power){mush={x:b.x+4,y:G-56,vy:0,bx:b.x};say(MSG[4][0],MSG[4][1])}else{n++;$('coins').textContent=n;say(MSG[i][0],MSG[i][1])}}}
 if(mush){mush.x+=.6;mush.vy+=.2;mush.y+=mush.vy;
  const land=(mush.x+8>mush.bx&&mush.x<mush.bx+16)?G-56:G;if(mush.y>=land){mush.y=land;mush.vy=0}
  const mx=mush.x-sc;
  if(mx<px+pw&&mx+10>px&&mush.y>fy-ph&&mush.y-8<fy){mush=null;big=true;flash=30;done=1;say('POWER UP!','Open to thoughtful teams, ambitious products and useful engineering work. Let’s talk about the next build.')}}
 coins.forEach(c=>{c.vy+=.12;c.y+=c.vy;c.l--});coins=coins.filter(c=>c.l>0);
 cool>0&&cool--;
 const sz=big?2:1,tb=bugs.find(b=>!b.dead&&b.x-sc>px+pw+4&&b.x-sc<px+pw+90);
 if(cool==0&&((tb&&fy>=G)||shoot)){arrows.push({x:px+pw+2,y:fy-(big?10:7)});cool=36}
 shoot=false;
 for(const a of arrows){a.x+=3.2;for(const b of bugs){const bx=b.x-sc;if(!b.dead&&a.x+8>bx&&a.x<bx+10&&Math.abs(a.y-(G-3))<9){b.dead=true;a.x=999;kill(bx)}}}
 arrows=arrows.filter(a=>a.x<W);
 for(const b of bugs){if(b.dead)continue;b.x-=.3;if(b.x-sc<px+pw*.5){b.dead=true;kill(b.x-sc)}}
 puffs.forEach(p=>p.l--);puffs=puffs.filter(p=>p.l>0);
 if(flash>0)flash--;
 hud();if(done&&++done>420)reset();
}
function draw(){
 x.fillStyle='#2fa8ee';x.fillRect(0,0,W,H);
 const o2=(sc*.2)%120;for(let k=-1;k<3;k++)cloud(k*120+30-o2,18+(k&1)*14);
 const o=(sc*.4)%160;for(let k=-1;k<3;k++)hill(k*160+80-o,96,36);
 const o3=(sc*.7)%200;for(let k=-1;k<3;k++){const X=k*200+120-o3;bush(X-60);pipe(X,k&1?32:24);bush(X+40);bricks(X-20,G-76)}
 for(const b of blocks){const sx=Math.round(b.x-sc);if(sx<-20||sx>W+4)continue;
  const dy=b.bump?-Math.round(Math.sin(b.bump/8*Math.PI)*4):0,y=G-56+dy;
  x.fillStyle='#5a2a00';x.fillRect(sx,y,16,16);x.fillStyle=b.hit?'#9a5a2a':'#ffb52e';x.fillRect(sx+1,y+1,14,14);
  if(!b.hit){x.fillStyle='#ffe08a';x.fillRect(sx+1,y+1,14,2);spr(QM,sx+5,y+4,1,'#5a2a00')}}
 if(mush)spr(MUSH,Math.round(mush.x-sc),Math.round(mush.y-8),1);
 coins.forEach(c=>{x.fillStyle='#ffd23f';x.fillRect(Math.round(c.x-sc),Math.round(c.y),4,7);x.fillStyle='#fff3a0';x.fillRect(Math.round(c.x-sc),Math.round(c.y),1,7)});
 const s=big?2:1,air=fy<G,mv=!air&&(sc>0),ft=FEET[mv&&((fr>>3)&1)?1:0];
 bugs.forEach(b=>{if(b.dead)return;const bx=Math.round(b.x-sc);if(bx<-12||bx>W+4)return;spr(BUG.concat([(fr>>3)&1?LEGB:LEGA]),bx,G-6,1)});
 puffs.forEach(p=>{const bx=Math.round(p.x-sc),r=Math.round((14-p.l)/2);x.fillStyle=p.l%4<2?'#fff':'#ffd23f';[[-1,-1],[1,-1],[-1,1],[1,1]].forEach(d=>x.fillRect(bx+4+d[0]*r,G-4+d[1]*r,2,2))});
 spr(SHK.concat(ft),px,fy-14*s,s,null,'#143a82');
 {const bw=px+17*s,by=fy-(big?10:7);x.fillStyle='#d9a066';x.fillRect(bw+2*s,by-2*s,s,4*s);x.fillRect(bw+s,by-3*s,s,s);x.fillRect(bw+s,by+2*s,s,s);x.fillStyle='#fff';x.fillRect(bw,by-3*s,1,6*s);
  if(cool==0){x.fillStyle='#e8d6a6';x.fillRect(bw,by,4*s,1)}}
 arrows.forEach(a=>{const ax=Math.round(a.x),ay=Math.round(a.y);x.fillStyle='#e8d6a6';x.fillRect(ax,ay,7,1);x.fillStyle='#fff';x.fillRect(ax+7,ay-1,1,3);x.fillStyle='#e4572e';x.fillRect(ax,ay-1,2,3)});
 x.fillStyle='#c77a2b';x.fillRect(0,G,W,H-G);x.fillStyle='#e9a24d';x.fillRect(0,G+1,W,3);x.fillStyle='#5a2a00';x.fillRect(0,G,W,1);x.fillRect(0,G+4,W,1);
 const off=sc%16;
 for(let i=0;i<46;i++){const sx=(((i*53)%W-Math.round(sc))%W+W)%W;x.fillStyle=i%3?'#9a5a1e':'#e0a060';x.fillRect(sx,G+6+((i*29)%(H-G-8)),2,1)}
 if(flash&&(flash>>2)%2){x.fillStyle='rgba(255,255,255,.55)';x.fillRect(0,0,W,H)}
}
function loop(t){if(run){acc+=Math.min(t-last,100);while(acc>=16.67){step();acc-=16.67}}last=t;draw();requestAnimationFrame(loop)}
addEventListener('keydown',e=>{if(e.code==='Space'||e.code==='ArrowUp'){e.preventDefault();want=true}if(e.code==='KeyX')shoot=true});
cv.addEventListener('pointerdown',()=>{want=true});
const pl=$('pl');function lab(){pl.textContent=run?'PAUSE':'PLAY'}
pl.onclick=()=>{run=!run;lab()};$('rs').onclick=()=>{reset();run=true;lab()};
reset();lab();requestAnimationFrame(loop);
</script>
</body>
</html>