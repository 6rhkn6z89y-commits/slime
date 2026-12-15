[니ㅣ.html](https://github.com/user-attachments/files/36361602/default.html)
<!doctype html>
<html lang="ko"><head><meta charset="utf-8">
<title>슬라임 만들기</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#fff3f9;--card:#fff;--ink:#3a2740;--mut:#8a7593;--ac:#ff4f9e;--line:#f4d8e8;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root{--bg:#1c1522;--card:#2a2032;--ink:#f6e9fb;--mut:#b7a3c2;--line:#43344d;color-scheme:dark}}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.4 system-ui,-apple-system,"Apple SD Gothic Neo","Noto Sans KR",sans-serif}
.wrap{max-width:520px;margin:0 auto;padding:0 12px 30px}
h1{font-size:19px;margin:10px 2px 8px}
#stage{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;height:clamp(250px,42vh,400px);border-radius:20px;overflow:hidden;box-shadow:0 6px 24px rgba(200,80,150,.28);background:#fdeef7}
#cv{width:100%;height:100%;display:block;touch-action:none}
#say{position:absolute;left:8px;top:8px;max-width:calc(100% - 16px);background:rgba(255,255,255,.9);color:#3a2740;padding:4px 11px;border-radius:999px;font-size:13px;font-weight:600;pointer-events:none}
.row{display:flex;gap:6px;margin:10px 0;flex-wrap:wrap;align-items:center}
button{flex:1;min-width:0;padding:9px 6px;border:1px solid var(--line);border-radius:12px;background:var(--card);color:var(--ink);font:inherit;font-weight:600;cursor:pointer}
button.on{background:var(--ac);color:#fff;border-color:var(--ac)}
button:focus-visible,input:focus-visible{outline:3px solid var(--ac);outline-offset:2px}
.card{background:var(--card);border-radius:18px;padding:12px 14px;margin-top:10px;border:1px solid var(--line)}
.hd{font-weight:700;font-size:16px}.hd small{color:var(--mut);font-weight:400;font-size:12px;margin-left:6px}
.ing{padding:6px 0;border-bottom:1px solid var(--line)}
.t{display:flex;justify-content:space-between;font-weight:600}
.ing input{width:100%;accent-color:var(--ac);margin:2px 0 0}
.sw{flex:0 0 32px;width:32px;height:32px;padding:0;border-radius:50%;border:3px solid var(--card);box-shadow:0 0 0 1px var(--line)}
#pc{flex:0 0 40px;width:40px;height:34px;padding:0;border:0;background:none}
.m{display:grid;grid-template-columns:58px 1fr;gap:8px;align-items:center;font-size:13px;margin:6px 0;color:var(--mut)}
.m i{height:9px;border-radius:9px;background:var(--line);overflow:hidden}
.m b{display:block;height:100%;width:0;background:var(--ac);transition:width .25s}
</style></head><body>
<div class="wrap">
<h1>🫧 슬라임 만들기</h1>
<div id="stage"><canvas id="cv"></canvas><div id="say"></div></div>
<div class="row"><button id="mPress" class="on">👆 손가락 (누르기)</button><button id="mGrab">🖐 집어서 당기기</button><button id="bMix">🥣 섞기</button><button id="bSnd" aria-label="소리">🔊</button></div>
<div class="card">
<div class="hd">재료 넣기<small>양에 따라 촉감이 달라져요</small></div>
<div class="row"><button id="gC" class="on">투명풀</button><button id="gW">흰풀</button></div>
<div id="ings"></div>
<div class="row" id="sw"></div>
</div>
<div class="card"><div class="hd">슬라임 상태</div><div id="mt"></div>
<div class="row"><button id="bReset">🔄 처음부터 다시</button></div></div>
</div>
<script>
(()=>{
const $=s=>document.querySelector(s),clamp=(v,a,b)=>Math.max(a,Math.min(b,v)),R=Math.random;
const cv=$('#cv'),ctx=cv.getContext('2d');
const ING=[['g','풀',10,'스푼'],['w','물',10,'스푼'],['a','활성제 (붕사물)',10,'방울'],['b','베이킹소다',6,'꼬집'],['f','쉐이빙폼',10,'펌프'],['c','말랑 클레이',10,'조각'],['o','로션 · 오일',8,'펌프'],['t','글리터',10,'스푼'],['s','스프링클',10,'스푼'],['d','색소',10,'방울']];
const DEF={g:4,w:0,a:2,b:0,f:0,c:0,o:0,t:0,s:0,d:3};
let A={...DEF},clearGlue=true,dye='#ff6fb1',mode='press',sndOn=true;
let W=0,H=0,dpr=1,S=1,GW=0,GH=0,F,Hh,NZ,img,bg,floorY;const CELL=2,T=1.2,EW=.3;
let P=[],links=[],grab=[],ptr={x:0,y:0,px:0,py:0,down:false,sp:0,drag:0},Pr={},tgtN=84,mixT=0,popAcc=0;
let fx=0,fy=0,fvx=0,fvy=0,fa=false,fr=0,contactN=0,wasC=false,sNow=0;
const off=document.createElement('canvas'),octx=off.getContext('2d');
ING.forEach(([id,nm,mx,u])=>{const d=document.createElement('div');d.className='ing';
d.innerHTML=`<div class="t"><span>${nm}</span><span><b id="v_${id}">${A[id]}</b> ${u}</span></div><input type="range" min="0" max="${mx}" step="1" value="${A[id]}" id="r_${id}" aria-label="${nm}">`;
$('#ings').appendChild(d);
$('#r_'+id).addEventListener('input',e=>{initAudio();resume();A[id]=+e.target.value;$('#v_'+id).textContent=A[id];calc();ingSnd(id)})});
['#ff6fb1','#ff9a5c','#ffd84d','#7be07b','#2ec4b6','#5aa9ff','#a77bff','#f4f4f4'].forEach(c=>{const b=document.createElement('button');b.className='sw';b.style.background=c;b.setAttribute('aria-label','색소 '+c);
b.onclick=()=>{dye=c;$('#pc').value=c;if(A.d==0){A.d=3;$('#r_d').value=3;$('#v_d').textContent=3}calc();initAudio();resume();blup(.2,160)};$('#sw').appendChild(b)});
$('#sw').insertAdjacentHTML('beforeend','<input type="color" id="pc" value="#ff6fb1" aria-label="색소 직접 고르기">');
$('#pc').oninput=e=>{dye=e.target.value;calc()};
$('#mt').innerHTML=['끈적함','쫀득함','늘어남','폭신함','투명함'].map((n,i)=>`<div class="m"><span>${n}</span><i><b id="m_${i}"></b></i></div>`).join('');
const setMode=m=>{mode=m;fa=false;grab=[];$('#mGrab').classList.toggle('on',m==='grab');$('#mPress').classList.toggle('on',m==='press')};
$('#mGrab').onclick=()=>setMode('grab');$('#mPress').onclick=()=>setMode('press');
$('#gC').onclick=()=>{clearGlue=true;$('#gC').classList.add('on');$('#gW').classList.remove('on');calc()};
$('#gW').onclick=()=>{clearGlue=false;$('#gW').classList.add('on');$('#gC').classList.remove('on');calc()};
$('#bMix').onclick=()=>{initAudio();resume();mixT=1.4;nz(1.3,250,700,.35,1.5)};
$('#bSnd').onclick=()=>{initAudio();resume();sndOn=!sndOn;$('#bSnd').textContent=sndOn?'🔊':'🔇';if(mg)mg.gain.value=sndOn?.9:0};
$('#bReset').onclick=()=>{A={...DEF};$('#gC').click();ING.forEach(([id])=>{$('#r_'+id).value=A[id];$('#v_'+id).textContent=A[id]});calc()};
const hex=h=>[1,3,5].map(i=>parseInt(h.substr(i,2),16));
function calc(){
const{g,w,a,b,f,c,o,d}=A;
const k=g>0?(a+b*.35)/(g*.5):0,dil=w/(g+w+.3);
const bell=Math.exp(-(((k-1)/.45)**2)),stiff=clamp((k-1.15)/.8,0,1);
const good=g>0?bell*(1-dil*.6):0,fluff=clamp(f/(f+g+c+.5)*1.5,0,.9);
const coh=g>0?clamp(.12+.55*Math.min(k,1)+.5*stiff-dil*.3,.08,1.2):.03;
const rng=g>0?clamp(1.9+1.5*good+o*.04-c*.04-stiff*.3,1.7,3.5):1.4;
const visc=g>0?clamp(.2+.5*Math.min(k,1.2)+.3*stiff-dil*.4+c*.03,.05,1):.05;
const sticky=g>0?clamp(1.05-k*.55+dil*.4-o*.07-c*.05-stiff*.4,.05,1.1):.15;
const gloss=clamp(.85-f*.1-c*.07+o*.03-stiff*.15,.05,1);
const opa=clamp((clearGlue?.28:.8)+f*.08+c*.12+d*.03,.28,1);
const nat=(clearGlue&&!f&&!c)?[228,242,250]:[252,250,250],dm=clamp(d/5,0,1),dc=hex(dye);
Pr={k,coh,rng,visc,sticky,gloss,opa,fluff,stiff,dil,col:nat.map((v,i)=>v+(dc[i]-v)*dm)};
tgtN=clamp(Math.round(60+(g+w*.5+a*.4+f*1.4+c+o*.2)*5),70,200);
[sticky/1.1,coh/1.2,(rng-1.7)/1.8,fluff/.9,(1-opa)/.72].forEach((v,i)=>$('#m_'+i).style.width=clamp(v,.03,1)*100+'%');
let m;
if(g<=0)m='🧴 풀이 없어요! 풀을 넣어야 슬라임이 돼요';
else if(dil>.5)m='💦 물이 너무 많아서 줄줄 흘러요';
else if(k<.45)m='🥛 너무 질어요 — 활성제를 더 넣어요';
else if(k<.8)m='🍯 말랑하고 아주 끈적해요';
else if(k<=1.25)m=fluff>.35?'☁️ 폭신폭신 버터슬라임!':c>2?'🧁 말랑쫀득 클레이 슬라임':(clearGlue&&!f&&!c)?'✨ 맑고 쭈우욱 늘어나는 투명 슬라임':o>3?'🫧 보들보들 부드러운 슬라임':'😍 딱 좋은 슬라임이에요!';
else if(k<1.8)m='😮‍💨 조금 뻑뻑해요 — 로션이나 물을 넣어줘요';
else m='🪨 딱딱해서 뚝뚝 끊겨요 (활성제 과다)';
$('#say').textContent=m}
let AC,mg,nb,bp,ng,lastS=0;
function initAudio(){if(AC)return;try{AC=new(window.AudioContext||window.webkitAudioContext)()}catch(e){return}
mg=AC.createGain();mg.gain.value=sndOn?.9:0;mg.connect(AC.destination);
nb=AC.createBuffer(1,AC.sampleRate*2,AC.sampleRate);const d=nb.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=R()*2-1;
const s=AC.createBufferSource();s.buffer=nb;s.loop=true;bp=AC.createBiquadFilter();bp.type='bandpass';bp.Q.value=1.5;ng=AC.createGain();ng.gain.value=0;s.connect(bp);bp.connect(ng);ng.connect(mg);s.start()}
function resume(){if(AC&&AC.state==='suspended')AC.resume()}
function blup(v=.15,f=180+R()*260){if(!AC||!sndOn)return;const t=AC.currentTime,o=AC.createOscillator(),g=AC.createGain();o.type='sine';o.frequency.setValueAtTime(f,t);o.frequency.exponentialRampToValueAtTime(f*2.3,t+.05);g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.001,t+.09);o.connect(g);g.connect(mg);o.start(t);o.stop(t+.1)}
function nz(dur,f0,f1,v,q=1,type='bandpass'){if(!AC||!sndOn)return;const t=AC.currentTime,s=AC.createBufferSource();s.buffer=nb;const fl=AC.createBiquadFilter();fl.type=type;fl.Q.value=q;fl.frequency.setValueAtTime(f0,t);fl.frequency.exponentialRampToValueAtTime(f1,t+dur);const g=AC.createGain();g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.001,t+dur);s.connect(fl);fl.connect(g);g.connect(mg);s.start(t,R());s.stop(t+dur)}
const tick=v=>nz(.012,3500+R()*3000,3000,v,1,'highpass');
function ingSnd(id){const n=performance.now();if(n-lastS<110)return;lastS=n;
if(id==='w'||id==='a'||id==='o')nz(.3,500,900,.35,3);
else if(id==='g'){nz(.35,300,600,.4,2);blup(.12,120)}
else if(id==='f')nz(.35,5000,1500,.25,.7,'highpass');
else if(id==='t')for(let i=0;i<4;i++)setTimeout(()=>blup(.05,2500+R()*1500),i*45);
else if(id==='s')for(let i=0;i<4;i++)setTimeout(()=>tick(.25),i*45);
else blup(.2,150+R()*100)}
function audioUpd(dt){if(!AC||!sndOn)return;const t=AC.currentTime,s=sNow;
ng.gain.setTargetAtTime(clamp(s*.00022*(.35+Pr.sticky),0,.32)*(1-Pr.fluff*.4),t,.04);
bp.frequency.setTargetAtTime(260+Math.min(s,1200)*.5+Pr.fluff*600+A.w*50,t,.05);bp.Q.value=.8+Pr.visc*1.5;
if(s>0){popAcc+=s*dt*(.004+.012*Pr.sticky+A.w*.002);while(popAcc>1){popAcc-=1;blup(.06+R()*.1,130+R()*300*(1-Pr.fluff))}
if(Pr.fluff>.1&&R()<s*dt*.06*Pr.fluff)tick(.1+Pr.fluff*.12)}}
const mk=(x,y,vx,vy)=>({x,y,vx,vy,r:R(),r2:R(),sx:(R()-.5)*16*S,sy:(R()-.5)*16*S});
function init(){P=[];for(let i=0;i<tgtN;i++)P.push(mk(W/2+(R()-.5)*90*S,floorY-R()*70*S,0,0))}
function sim(dt){
const d0=14*S*(1+Pr.fluff*.15),Rl=d0*Pr.rng,Rl2=Rl*Rl,grav=420*S*(1-.45*Pr.fluff);
const kr=9000,ka=4200*Pr.coh,cd=2+7*Pr.visc,drag=1+2.2*Pr.visc,fr2=2+16*Pr.sticky,Rc=30*S;
const n=P.length;contactN=0;
if(n<tgtN){for(let i=0;i<Math.min(3,tgtN-n);i++)P.push(mk(W/2+(R()-.5)*50*S,16*S,0,60))}
else if(n>tgtN){const q=P.pop();grab=grab.filter(g=>g.q!==q)}
let cx=0,cy=0;if(mixT>0){mixT-=dt;for(const p of P){cx+=p.x;cy+=p.y}cx/=P.length;cy/=P.length}
for(let it=0;it<2;it++){const h=dt/2;links.length=0;
for(const p of P)p.vy+=grav*h;
for(let i=0;i<P.length;i++){const a=P[i];for(let j=i+1;j<P.length;j++){const b=P[j];
const dx=b.x-a.x,dy=b.y-a.y,r2=dx*dx+dy*dy;if(r2>Rl2||r2<1e-4)continue;
const r=Math.sqrt(r2),nx=dx/r,ny=dy/r;let f;
if(r<d0)f=-kr*(1-r/d0);else{const u=r/Rl;f=ka*(r-d0)/d0*(u<.7?1:(1-u)/.3);if(r>d0*1.9)links.push(i,j,r)}
a.vx+=nx*f*h;a.vy+=ny*f*h;b.vx-=nx*f*h;b.vy-=ny*f*h;
if(r<Rl*.8){const c=((b.vx-a.vx)*nx+(b.vy-a.vy)*ny)*cd*h*(1-r/Rl);a.vx+=nx*c;a.vy+=ny*c;b.vx-=nx*c;b.vy-=ny*c}}}
const dg=Math.exp(-drag*h),vm=1400*S;
for(const p of P){p.vx*=dg;p.vy*=dg;
if(mixT>0){p.vx+=-(p.y-cy)*10*h+(R()-.5)*300*h;p.vy+=(p.x-cx)*10*h-R()*500*h}
const v=Math.hypot(p.vx,p.vy);if(v>vm){p.vx*=vm/v;p.vy*=vm/v}}
if(ptr.down&&mode==='grab')for(const g of grab){const q=g.q;q.vx=(ptr.x+g.ox-q.x)*.3/h;q.vy=(ptr.y+g.oy-q.y)*.3/h}
for(const p of P){p.x+=p.vx*h;p.y+=p.vy*h;
if(fa){const dx=p.x-fx,dy=p.y-fy,d=Math.hypot(dx,dy);
if(d<Rc){contactN++;const nx=d>.01?dx/d:0,ny=d>.01?dy/d:-1;p.x=fx+nx*Rc;p.y=fy+ny*Rc;const vn=(p.vx-fvx)*nx+(p.vy-fvy)*ny;if(vn<0){p.vx-=vn*nx;p.vy-=vn*ny}}
else if(d<Rc+12*S){const k=Math.min(1,Pr.sticky*6*h);p.vx+=(fvx-p.vx)*k;p.vy+=(fvy-p.vy)*k}}
if(p.x<10*S){p.x=10*S;p.vx=0}else if(p.x>W-10*S){p.x=W-10*S;p.vx=0}
if(p.y<6){p.y=6;p.vy=0}
if(p.y>floorY){p.y=floorY;p.vy=0;p.vx*=Math.exp(-fr2*h)}}}}
function splat(x,y,Rp,amp){const cx=x/CELL,cy=y/CELL,r=Rp/CELL,r2=r*r;
const x0=Math.max(0,Math.floor(cx-r)),x1=Math.min(GW-1,Math.ceil(cx+r)),y0=Math.max(0,Math.floor(cy-r)),y1=Math.min(GH-1,Math.ceil(cy+r));
for(let j=y0;j<=y1;j++){const dy=j+.5-cy,dy2=dy*dy,row=j*GW;for(let i=x0;i<=x1;i++){const dx=i+.5-cx,q=1-(dx*dx+dy2)/r2;if(q>0)F[row+i]+=amp*q*q}}}
const LX=-.45,LY=-.65,LZ=.62,HX=-.25,HY=-.36,HZ=.9,BC=['#ff5d73','#ffd23f','#ff9ecd','#ffffff','#6ec6ff'],GC=['#ffffff','#ffe9a8','#b8f3ff','#ffc8f0'];
const inside=(x,y)=>{const i=(x/CELL)|0,j=(y/CELL)|0;return i>=0&&j>=0&&i<GW&&j<GH&&F[j*GW+i]>T+.5};
function star(x,y,r){ctx.beginPath();ctx.moveTo(x,y-r);ctx.quadraticCurveTo(x,y,x+r,y);ctx.quadraticCurveTo(x,y,x,y+r);ctx.quadraticCurveTo(x,y,x-r,y);ctx.quadraticCurveTo(x,y,x,y-r);ctx.fill()}
function draw(tm){
F.fill(0);const d0=14*S*(1+Pr.fluff*.15),KR=d0*2.1,Rl=d0*Pr.rng;
for(const p of P)splat(p.x,p.y,KR,1.6);
for(let i=0;i<links.length;i+=3){const a=P[links[i]],b=P[links[i+1]],r=links[i+2];if(!a||!b)continue;
const w=clamp(1.15-(r-d0*1.9)/(Rl-d0*1.9+1e-3)*.8,.35,1);
if(r>d0*2.5){splat(a.x+(b.x-a.x)/3,a.y+(b.y-a.y)/3,KR*.6,1.4*w);splat(a.x+(b.x-a.x)*2/3,a.y+(b.y-a.y)*2/3,KR*.6,1.4*w)}
else splat((a.x+b.x)/2,(a.y+b.y)/2,KR*.6,1.4*w)}
const N=GW*GH;for(let k=0;k<N;k++){const f=F[k];Hh[k]=f>T?Math.sqrt(f-T):0}
const px=img.data,{col,opa,gloss,fluff}=Pr,cr=col[0],cg=col[1],cb=col[2],SH=14+40*gloss;
for(let j=1;j<GH-1;j++)for(let i=1;i<GW-1;i++){const k=j*GW+i,o=k*4,f=F[k];
if(f<=T){px[o+3]=0;continue}
let nx=(Hh[k-1]-Hh[k+1])*2,ny=(Hh[k-GW]-Hh[k+GW])*2;
if(fluff){nx+=NZ[k]*fluff*.9;ny+=NZ[(k*7+13)%N]*fluff*.9}
const nz=1/Math.sqrt(nx*nx+ny*ny+1);nx*=nz;ny*=nz;
const dif=Math.max(0,nx*LX+ny*LY+nz*LZ),edge=1-nz,hs=nx*HX+ny*HY+nz*HZ;
const sp=hs>.8?Math.pow(hs,SH)*gloss:0,sh=.62+.5*dif-.22*edge,al=Math.min(1,(f-T)/EW);
const a=al*(opa+(1-opa)*Math.min(1,edge*2.4+Hh[k]*.12))+sp*.9;
px[o]=cr*sh+sp*255;px[o+1]=cg*sh+sp*255;px[o+2]=cb*sh+sp*255;px[o+3]=Math.min(255,a*255)}
octx.putImageData(img,0,0);
ctx.drawImage(bg,0,0,W,H);
ctx.save();ctx.imageSmoothingEnabled=true;ctx.imageSmoothingQuality='high';ctx.shadowColor='rgba(120,40,90,.28)';ctx.shadowBlur=14*S*dpr;ctx.shadowOffsetY=7*S*dpr;ctx.drawImage(off,0,0,GW*CELL,GH*CELL);ctx.restore();
const gt=A.t*.09,bt=A.s*.05,bub=opa<.5&&!A.f;
if(gt||bt||bub)for(let i=0;i<P.length;i++){const p=P[i];
if(bub&&i%3===0){const bx=p.x+p.sx*.5,by=p.y+p.sy*.5;if(inside(bx,by)){ctx.strokeStyle='rgba(255,255,255,.7)';ctx.lineWidth=1;ctx.beginPath();ctx.arc(bx,by,(.8+p.r*2.2)*S,0,7);ctx.stroke()}}
if(p.r2<bt){const bx=p.x+p.sx,by=p.y+p.sy;if(inside(bx,by)){ctx.fillStyle=BC[(p.r*97|0)%5];ctx.beginPath();ctx.arc(bx,by,3.2*S,0,7);ctx.fill();ctx.fillStyle='rgba(255,255,255,.75)';ctx.beginPath();ctx.arc(bx-S,by-S,S,0,7);ctx.fill()}}
if(p.r<gt){const o=[[p.sx,p.sy],[p.sy,-p.sx*.8],[-p.sx*.7,-p.sy*.6]];
for(let q=0;q<3;q++){const x=p.x+o[q][0],y=p.y+o[q][1];if(!inside(x,y))continue;const tw=Math.sin(tm*3+p.r*50+q*2);
if(tw>.6){ctx.fillStyle='#fff';star(x,y,(tw-.6)*9*S)}else{ctx.fillStyle=GC[(p.r2*40+q|0)%4];ctx.beginPath();ctx.arc(x,y,1.2*S,0,7);ctx.fill()}}}}
if(fa){const r=26*S;ctx.beginPath();ctx.arc(fx,fy,r,0,7);ctx.fillStyle='rgba(255,214,196,.9)';ctx.fill();ctx.strokeStyle='rgba(190,130,110,.7)';ctx.lineWidth=1.5;ctx.stroke();
ctx.beginPath();ctx.arc(fx-r*.3,fy-r*.3,r*.35,0,7);ctx.fillStyle='rgba(255,255,255,.45)';ctx.fill()}
else if(ptr.down){ctx.beginPath();ctx.arc(ptr.x,ptr.y,16*S,0,7);ctx.fillStyle='rgba(255,255,255,.35)';ctx.fill();ctx.strokeStyle='rgba(255,255,255,.9)';ctx.lineWidth=2;ctx.stroke()}}
function mkBg(){bg=document.createElement('canvas');bg.width=W*dpr;bg.height=H*dpr;const b=bg.getContext('2d');b.scale(dpr,dpr);
let g=b.createLinearGradient(0,0,0,H);g.addColorStop(0,'#fdeef7');g.addColorStop(1,'#e6f0ff');b.fillStyle=g;b.fillRect(0,0,W,H);
b.fillStyle='rgba(240,110,170,.22)';for(let y=12,r=0;y<floorY;y+=24,r++)for(let x=(r%2?12:0);x<W;x+=24){b.beginPath();b.arc(x,y,2.6,0,7);b.fill()}
const my=floorY+8*S;g=b.createLinearGradient(0,my,0,H);g.addColorStop(0,'#ffffff');g.addColorStop(1,'#f3d3e6');b.fillStyle=g;b.fillRect(0,my,W,H-my);
b.fillStyle='rgba(180,90,140,.25)';b.fillRect(0,my,W,1.5)}
function resize(){const r=$('#stage').getBoundingClientRect();if(!r.width||!r.height)return;W=r.width;H=r.height;dpr=Math.min(devicePixelRatio||1,2);
cv.width=W*dpr;cv.height=H*dpr;ctx.setTransform(dpr,0,0,dpr,0,0);S=clamp(W/380,.8,1.3);
GW=Math.ceil(W/CELL);GH=Math.ceil(H/CELL);F=new Float32Array(GW*GH);Hh=new Float32Array(GW*GH);NZ=new Float32Array(GW*GH).map(()=>R()-.5);
off.width=GW;off.height=GH;img=octx.createImageData(GW,GH);floorY=H-38*S;mkBg();
if(!P.length)init();else P.forEach(p=>{p.x=clamp(p.x,10,W-10);p.y=Math.min(p.y,floorY)})}
const pos=e=>{const r=cv.getBoundingClientRect();return{x:e.clientX-r.left,y:e.clientY-r.top}};
cv.addEventListener('pointerdown',e=>{initAudio();resume();cv.setPointerCapture(e.pointerId);const p=pos(e);
ptr={x:p.x,y:p.y,px:p.x,py:p.y,down:true,sp:0,drag:0};grab=[];
if(mode==='press'){fa=true;fx=p.x;fy=Math.max(14,p.y-70*S);fvx=0;fvy=0;fr=0}
else{const GR=34*S;for(const q of P){const dx=q.x-p.x,dy=q.y-p.y;if(dx*dx+dy*dy<GR*GR)grab.push({q,ox:dx*.85,oy:dy*.85})}
if(!grab.length){let best=null,bd=(70*S)**2;for(const q of P){const d=(q.x-p.x)**2+(q.y-p.y)**2;if(d<bd){bd=d;best=q}}if(best)grab.push({q:best,ox:0,oy:0})}
if(grab.length){nz(.18,700,250,.5,2);blup(.2,150)}}
e.preventDefault()});
cv.addEventListener('pointermove',e=>{if(!ptr.down)return;const p=pos(e);ptr.x=p.x;ptr.y=p.y});
const up=()=>{if(ptr.down&&mode==='grab'&&ptr.drag>70*S&&grab.length)nz(.1,1500,300,.4,2);ptr.down=false;grab=[]};
cv.addEventListener('pointerup',up);cv.addEventListener('pointercancel',up);
let last=performance.now();
function frame(now){const dt=clamp((now-last)/1000,.001,.033);last=now;
if(W){let sp;
if(mode==='press'){let tx=fx,ty=fy;
if(ptr.down){fa=true;tx=ptr.x;ty=ptr.y;fr=0}else if(fa){fr+=dt;ty=fy-300*S;if(fr>.45)fa=false}
if(fa){const dx=tx-fx,dy=ty-fy,d=Math.hypot(dx,dy),lim=(ptr.down?700*S*(1.25-.6*Pr.visc):900*S)*dt,m=d>lim?lim/d:1,ox=fx,oy=fy;fx+=dx*m;fy+=dy*m;fvx+=((fx-ox)/dt-fvx)*.4;fvy+=((fy-oy)/dt-fvy)*.4}else{fvx=0;fvy=0}
sp=Math.hypot(fvx,fvy)}
else{const d=Math.hypot(ptr.x-ptr.px,ptr.y-ptr.py);ptr.px=ptr.x;ptr.py=ptr.y;ptr.drag+=d;ptr.sp+=(d/dt-ptr.sp)*.25;sp=ptr.sp}
sim(dt);
if(contactN&&!wasC){nz(.18,700,250,.5,2);blup(.2,150)}else if(!contactN&&wasC&&Pr.sticky>.3)nz(.12,1400,350,.3,2);
wasC=contactN>0;
sNow=mode==='press'?(contactN?sp:0):(ptr.down?sp:0);
draw(now/1000);audioUpd(dt)}requestAnimationFrame(frame)}
calc();new ResizeObserver(resize).observe($('#stage'));resize();requestAnimationFrame(frame);
})();
</script></body></html>
