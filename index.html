'use strict';
/* SUPERMARKET 3D - isometric canvas supermarket simulator */
const $=i=>document.getElementById(i),cv=$('c'),g=cv.getContext('2d');
const H=9,KEY='supermarket3d_save_v1',TW=96,TH=48,WL=21,BND=[0,11,16,21];
const PR=[['🍎','Apples','Fruits',6],['🥤','Soda','Drinks',5],['🍫','Chocolate','Snacks',5],['🍞','Bread','Food',7],
['🥕','Carrots','Veg',5],['🍌','Bananas','Fruits',6],['🧃','Juice','Drinks',7],['🍿','Popcorn','Snacks',6],
['🧀','Cheese','Food',11],['🥦','Broccoli','Veg',8],['🍇','Grapes','Fruits',10],['🥛','Milk','Drinks',8]];
const CC={Fruits:'#ff6b6b',Drinks:'#38b6ff',Snacks:'#ffb02e',Food:'#c98b5b',Veg:'#3fcf7a'};
const SL=PR.map((p,i)=>({e:p[0],n:p[1],c:p[2],p:p[3],k:i>>2,x:3+5*(i>>2)+(i&1)*2,y:((i>>1)&1)?5:2}));
const SEC=['FRESH MARKET','TASTY AISLE','GOURMET ZONE'],WC=['#ff8fab','#ffb84d','#5fd39a'];
const FONT='system-ui,"Apple Color Emoji","Segoe UI Emoji",sans-serif';

let S,state='menu',from='play',custs=[],floats=[],q=[],pl,sp=1,T=0,dm=0,hint='',asv=0,W,Hh,Z=1,dpr=1,cx=0,cy=0,lastL=1,mute=false,lastHint='';
const coarse=matchMedia('(pointer:coarse)').matches;
const fresh=()=>({money:150,sold:0,rev:0,served:0,sec:1,st:[8,8,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1],cap:8,cash:0,rep:5});
const lvl=()=>1+Math.floor(Math.sqrt(S.sold/6));
const cols=()=>6+5*S.sec,cost=i=>100+i*45,ucost=i=>Math.ceil(SL[i].p*.4);
const dk=(h,f)=>'#'+[1,3,5].map(i=>Math.round(parseInt(h.substr(i,2),16)*f).toString(16).padStart(2,'0')).join('');

/* ---------- audio ---------- */
let AC;
const SFX={pop:[[520,.07,'sine',.15]],coin:[[880,.08,'square',.07],[1320,.16,'square',.07]],beep:[[660,.06,'square',.06]],
buy:[[392,.1,'triangle',.2],[523,.1,'triangle',.2],[784,.18,'triangle',.2]],err:[[160,.2,'sawtooth',.09]],click:[[600,.04,'sine',.12]],
over:[[300,.25,'sawtooth',.1],[220,.25,'sawtooth',.1],[140,.5,'sawtooth',.1]],
lvl:[[523,.1,'triangle',.2],[659,.1,'triangle',.2],[784,.1,'triangle',.2],[1046,.3,'triangle',.2]],rest:[[300,.05,'sine',.15],[450,.09,'sine',.15]]};
function sfx(k){if(mute)return;try{AC=AC||new(window.AudioContext||window.webkitAudioContext)();if(AC.state==='suspended')AC.resume();
let t=AC.currentTime;for(const[f,d,ty,v]of SFX[k]){const o=AC.createOscillator(),n=AC.createGain();o.type=ty;o.frequency.value=f;
n.gain.setValueAtTime(v,t);n.gain.exponentialRampToValueAtTime(.001,t+d);o.connect(n);n.connect(AC.destination);o.start(t);o.stop(t+d);t+=d*.8}}catch(e){}}
function setSnd(){['bSnd','mSnd','pSnd'].forEach(i=>$(i).textContent=i==='bSnd'?(mute?'🔇':'🔊'):'Sound: '+(mute?'off':'on'))}

/* ---------- save / ui ---------- */
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}};
const load=()=>{try{return JSON.parse(localStorage.getItem(KEY))}catch(e){return null}};
function toast(t){const e=$('toast');e.textContent=t;e.classList.remove('show');void e.offsetWidth;e.classList.add('show')}
const SCR=['menu','pause','shop','over','help'];
const show=id=>SCR.forEach(s=>$(s).classList.toggle('hidden',s!==id));
function UI(){$('hud').classList.toggle('hidden',state==='menu'||state==='help'||state==='over');
$('touch').classList.toggle('hidden',state!=='play'||!coarse)}
function reset(){custs=[];floats=[];q=[];pl={x:2.5,y:4.5,mv:0};dm=S.money;lastL=lvl();sp=1;cx=(pl.x-pl.y)*TW/2*Z;cy=(pl.x+pl.y)*TH/2*Z}
function play(){state='play';show('');UI()}
function newGame(){S=fresh();reset();save();play()}
function cont(){const d=load();if(!d)return;S=Object.assign(fresh(),d);reset();play()}
function pause(){if(state!=='play')return;state='pause';save();show('pause');UI()}
function resume(){state='play';show('');UI()}
function toMenu(){if(state!=='over')save();state='menu';show('menu');$('mCont').disabled=!load();UI()}
function gameOver(){state='over';sfx('over');try{localStorage.removeItem(KEY)}catch(e){}
$('ovStats').innerHTML=`<div>🧾 Revenue: $${S.rev}</div><div>👥 Customers served: ${S.served}</div><div>📦 Items sold: ${S.sold}</div><div>⭐ Store level: ${lvl()}</div>`;show('over');UI()}
function openShop(f){from=f;state='shop';renderShop();show('shop');UI()}
function closeShop(){state=from;show(from==='pause'?'pause':'');UI()}

/* ---------- shop ---------- */
function row(ic,t,d,price,fn,dis){const r=document.createElement('div');r.className='row';
r.innerHTML=`<span class="ic">${ic}</span><div><b>${t}</b><small>${d}</small></div>`;
const b=document.createElement('button');b.className='btn sm g';b.textContent='$'+price;b.disabled=!!dis||S.money<price;
b.onclick=()=>{S.money-=price;fn();sfx('buy');save();renderShop()};r.append(b);$('shopList').append(r)}
function renderShop(){const L=$('shopList');L.innerHTML='';$('shopMoney').textContent='$'+Math.floor(S.money);
if(S.sec<3)row('🏗️','Expand store','Unlock section '+(S.sec+1)+' with 4 new shelf spots',S.sec==1?700:2000,()=>{S.sec++;toast('🎉 New section unlocked!')});
SL.forEach((s,i)=>{if(s.k<S.sec&&S.st[i]<0)row(s.e,'New shelf: '+s.n,s.c+', sells for $'+s.p+' each',cost(i),()=>{S.st[i]=S.cap})});
if(!S.cash)row('🧑‍💼','Hire cashier','Checks out customers automatically',500,()=>{S.cash=1});
if(S.cap<24)row('📦','Bigger shelves','+4 capacity on every shelf (now '+S.cap+')',S.cap*40,()=>{S.cap+=4});
let tot=0;SL.forEach((s,i)=>{if(S.st[i]>=0)tot+=(S.cap-S.st[i])*ucost(i)});
row('🚚','Restock everything','Refill every shelf in one go',tot,()=>{SL.forEach((s,i)=>{if(S.st[i]>=0)S.st[i]=S.cap})},tot===0)}

/* ---------- gameplay ---------- */
const flt=(x,y,t,c)=>floats.push({x,y,t,c,a:0});
function nearShelf(){let b=-1,bd=2.1;SL.forEach((s,i)=>{if(s.k<S.sec&&S.st[i]>=0&&S.st[i]<S.cap){const d=Math.hypot(pl.x-s.x-.5,pl.y-s.y-.5);if(d<bd){bd=d;b=i}}});return b}
const nearCounter=()=>Math.hypot(pl.x-1.6,pl.y-2.6)<3;
function act(){if(state!=='play')return;const f=q[0];
if(f&&f.s==='q'&&f.arr&&nearCounter()){f.s='pay';f.pt=.5;sfx('beep');return}
const b=nearShelf();if(b<0){sfx('err');return}
const n=Math.min(S.cap-S.st[b],Math.floor(S.money/ucost(b)));
if(n<=0){toast('💸 Not enough money to restock');sfx('err');return}
S.st[b]+=n;S.money-=n*ucost(b);sfx('rest');flt(SL[b].x+.5,SL[b].y+.5,'-$'+n*ucost(b),'#d9480f')}
function spawn(){const own=SL.map((s,i)=>i).filter(i=>S.st[i]>=0&&SL[i].k<S.sec);if(!own.length)return;
const n=Math.min(own.length,1+Math.floor(Math.random()*Math.min(4,2+lvl()/2)));
custs.push({x:.6,y:8.6,s:'shop',want:own.sort(()=>Math.random()-.5).slice(0,n),cart:[],tot:0,w:0,pat:28,qt:0,aw:0,
col:['#ff6b9d','#ffa94d','#69db7c','#b197fc','#4dabf7','#f06595'][Math.random()*6|0],hair:['#2b2118','#6b3f1d','#d9a441','#222'][Math.random()*4|0]})}
function mv(c,tx,ty,dt,v){const dx=tx-c.x,dy=ty-c.y,d=Math.hypot(dx,dy);if(d<.05){c.mv=0;return true}
const s=Math.min(d,v*dt);c.x+=dx/d*s;c.y+=dy/d*s;c.mv=1;return d-s<.05}
function upC(c,dt){
if(c.s==='shop'){const i=c.want[0];
 if(i===undefined){if(c.cart.length){c.s='q';c.qt=T}else{S.rep=Math.max(0,S.rep-.5);toast('😠 A customer left empty-handed');sfx('err');c.s='leave'}return}
 if(mv(c,SL[i].x+.5,SL[i].y+1.5,dt,2)){c.w+=dt;if(c.w>.9){c.w=0;c.want.shift();if(S.st[i]>0){S.st[i]--;c.cart.push(SL[i].e);c.tot+=SL[i].p;sfx('pop')}}}
}else if(c.s==='q'||c.s==='pay'){
 c.arr=mv(c,1.6,3.5+q.indexOf(c)*.85,dt,2);
 if(c.s==='q'){c.pat-=dt;
  if(c.pat<=0){S.rep=Math.max(0,S.rep-1);toast('😡 A customer waited too long');sfx('err');c.s='leave';return}
  if(S.cash&&c===q[0]&&c.arr&&(c.aw+=dt)>1.2){c.s='pay';c.pt=.5;sfx('beep')}
 }else if((c.pt-=dt)<=0){S.money+=c.tot;S.rev+=c.tot;S.sold+=c.cart.length;S.served++;S.rep=Math.min(5,S.rep+.15);
  flt(c.x,c.y,'+$'+c.tot,'#1fa94b');sfx('coin');c.s='leave'}
}else if(mv(c,.6,8.6,dt,2.2))c.gone=1}
const blocked=(x,y)=>{if(x<.3||y<.3||x>cols()-.3||y>H-.3)return true;
if(x>.6&&x<2.7&&y>1.5&&y<2.75)return true;
return SL.some((s,i)=>s.k<S.sec&&S.st[i]>=0&&x>s.x-.2&&x<s.x+1.2&&y>s.y-.2&&y<s.y+1.1)};
const K={};let jv={x:0,y:0};
function update(dt){
let ix=(K.KeyD||K.ArrowRight?1:0)-(K.KeyA||K.ArrowLeft?1:0)+jv.x,iy=(K.KeyS||K.ArrowDown?1:0)-(K.KeyW||K.ArrowUp?1:0)+jv.y;
const m=Math.min(1,Math.hypot(ix,iy));pl.mv=0;
if(m>.08){const wx=ix+iy,wy=-ix+iy,l=Math.hypot(wx,wy),vx=wx/l*4.4*m*dt,vy=wy/l*4.4*m*dt;
 if(!blocked(pl.x+vx,pl.y))pl.x+=vx;if(!blocked(pl.x,pl.y+vy))pl.y+=vy;pl.mv=1}
sp-=dt;if(sp<=0){sp=Math.max(2,7-lvl()*.6-SL.filter((s,i)=>S.st[i]>=0).length*.25)*(.7+Math.random()*.6);
 if(custs.filter(c=>c.s!=='leave').length<Math.min(4+lvl(),12))spawn()}
q=custs.filter(c=>c.s==='q'||c.s==='pay').sort((a,b)=>a.qt-b.qt);
custs.forEach(c=>upC(c,dt));custs=custs.filter(c=>!c.gone);
floats.forEach(f=>f.a+=dt);floats=floats.filter(f=>f.a<1.3);
if(lvl()>lastL){lastL=lvl();toast('⭐ Level up! Store level '+lastL);sfx('lvl')}
if(S.rep<=0)return gameOver();
const f=q[0],b=nearShelf();
hint=f&&f.s==='q'&&f.arr&&nearCounter()&&!S.cash?'E · Check out $'+f.tot:b>=0?'E · Restock '+SL[b].n+' ($'+(S.cap-S.st[b])*ucost(b)+')':'';
if((asv+=dt)>5){asv=0;save()}}

/* ---------- rendering ---------- */
const P=(x,y,z=0)=>[(x-y)*TW/2*Z-cx+W/2,(x+y)*TH/2*Z-z*Z-cy+Hh/2];
function poly(p,f,s){g.beginPath();p.forEach((a,i)=>i?g.lineTo(a[0],a[1]):g.moveTo(a[0],a[1]));g.closePath();g.fillStyle=f;g.fill();if(s){g.strokeStyle=s;g.lineWidth=1.5;g.stroke()}}
function box(x,y,w,d,h,t,l,r,z=0){poly([P(x,y+d,z),P(x+w,y+d,z),P(x+w,y+d,z+h),P(x,y+d,z+h)],l);
poly([P(x+w,y,z),P(x+w,y+d,z),P(x+w,y+d,z+h),P(x+w,y,z+h)],r);poly([P(x,y,z+h),P(x+w,y,z+h),P(x+w,y+d,z+h),P(x,y+d,z+h)],t)}
function txt(s,x,y,sz,col='#fff'){g.font=`800 ${sz*Z}px ${FONT}`;g.textAlign='center';g.textBaseline='middle';g.fillStyle=col;g.fillText(s,x,y)}
function pill(s,x,y,bg,fg='#fff',sz=12){g.font=`800 ${sz*Z}px ${FONT}`;const w=g.measureText(s).width+10*Z,h=(sz+6)*Z;
g.beginPath();g.roundRect(x-w/2,y-h/2,w,h,h/2);g.fillStyle=bg;g.fill();txt(s,x,y+.5,sz,fg)}
function person(o,col,hair,tag){const[x,y]=P(o.x,o.y),b=o.mv?Math.abs(Math.sin(T*11))*3*Z:0,z=Z;
g.fillStyle='rgba(0,0,0,.2)';g.beginPath();g.ellipse(x,y,13*z,6*z,0,0,7);g.fill();
g.fillStyle='#34406b';g.fillRect(x-7*z,y-12*z,5*z,12*z-b);g.fillRect(x+2*z,y-12*z,5*z,12*z-(3*z-b));
g.fillStyle=col;g.beginPath();g.roundRect(x-10*z,y-36*z-b,20*z,26*z,8*z);g.fill();
g.fillStyle='#ffd7b5';g.beginPath();g.arc(x,y-44*z-b,9*z,0,7);g.fill();
g.fillStyle=hair;g.beginPath();g.arc(x,y-46*z-b,9*z,Math.PI,0);g.fill();
return[x,y-58*z-b]}
function shelf(s,i){const n=S.st[i];
if(n<0){poly([P(s.x+.1,s.y+.1),P(s.x+.9,s.y+.1),P(s.x+.9,s.y+.9),P(s.x+.1,s.y+.9)],'rgba(255,255,255,.75)','#38b6ff');
 const p=P(s.x+.5,s.y+.5,4);txt('+',p[0],p[1]-5*Z,24,'#38b6ff');txt('$'+cost(i),p[0],p[1]+10*Z,12,'#1c6fb5');return}
const c=CC[s.c];
box(s.x+.05,s.y+.08,.9,.22,76,c,'#eef1fb','#d5dcf0');
box(s.x+.05,s.y+.3,.9,.62,40,'#fff',c,dk(c,.72));
const k=Math.ceil(8*n/S.cap);for(let j=0;j<k;j++){const p=P(s.x+.22+(j%4)*.19,s.y+.46+((j/4)|0)*.27,45);txt(s.e,p[0],p[1],15)}
const p=P(s.x+.5,s.y+.93,18);pill(n?String(n):'EMPTY',p[0],p[1],n?'rgba(25,35,70,.85)':'#ff3b3b')}
function counter(){box(.7,1.7,1.8,.9,32,'#fff','#ff8fab','#d9647f');box(1.0,1.85,.55,.5,12,'#3a4468','#2c3558','#222a47',32);
const p=P(1.28,2.1,50);txt('💳',p[0],p[1],16);
if(S.cash){const a={x:1.8,y:1.25,mv:0};person(a,'#ff8fab','#222')}}
function cust(c){const t=person(c,c.col,c.hair);
if(c.s==='shop'&&c.want.length&&c.w>=0){pill(SL[c.want[0]].e,t[0],t[1]-4*Z,'#fff','#000',16)}
else if(c.s==='q'){const w=34*Z;g.fillStyle='#0003';g.fillRect(t[0]-w/2,t[1],w,5*Z);g.fillStyle=c.pat>10?'#3fcf7a':'#ff4d4d';g.fillRect(t[0]-w/2,t[1],w*Math.max(0,c.pat)/28,5*Z);
 pill(c.cart.join('')+' $'+c.tot,t[0],t[1]-10*Z,'#fff','#23325c',12)}
else if(c.s==='pay')pill('💳 $'+c.tot,t[0],t[1]-4*Z,'#2fc15f')}
function draw(){
g.setTransform(dpr,0,0,dpr,0,0);const gr=g.createLinearGradient(0,0,0,Hh);gr.addColorStop(0,'#8fd3ff');gr.addColorStop(1,'#d6f3ff');g.fillStyle=gr;g.fillRect(0,0,W,Hh);
const tx=(pl.x-pl.y)*TW/2*Z,ty=(pl.x+pl.y)*TH/2*Z;cx+=(tx-cx)*.1;cy+=(ty-cy)*.1;
const C=cols();
for(let x=0;x<WL;x++)for(let y=0;y<H;y++){const l=x>=C,a=(x+y)&1;poly([P(x,y),P(x+1,y),P(x+1,y+1),P(x,y+1)],l?(a?'#9aa6c4':'#a8b3cf'):(a?'#e3ecff':'#f8fbff'))}
poly([P(.2,7.6),P(1.6,7.6),P(1.6,8.9),P(.2,8.9)],'#ff6b6b');
poly([P(0,0),P(WL,0),P(WL,0,120),P(0,0,120)],'#f3f6ff');
for(let k=0;k<3;k++)poly([P(BND[k],0,84),P(BND[k+1],0,84),P(BND[k+1],0,120),P(BND[k],0,120)],WC[k]);
poly([P(0,0),P(WL,0),P(WL,0,10),P(0,0,10)],'#c9d3ee');
poly([P(0,0),P(0,H),P(0,H,120),P(0,0,120)],'#e4ebff');poly([P(0,0,84),P(0,H,84),P(0,H,120),P(0,0,120)],'#ff8fab');
poly([P(0,7.6),P(0,8.9),P(0,8.9,92),P(0,7.6,92)],'#8fdcff','#fff');
for(let k=0;k<S.sec;k++){const p=P(BND[k]+.8,0,102);g.save();g.setTransform(dpr*Z,dpr*.5*Z,0,dpr*Z,p[0]*dpr,p[1]*dpr);
 g.font=`800 24px ${FONT}`;g.fillStyle='#fff';g.textAlign='left';g.textBaseline='middle';g.fillText(SEC[k],0,0);g.restore()}
if(S.sec<3){poly([P(C,0),P(WL,0),P(WL,0,120),P(C,0,120)],'rgba(25,35,80,.5)');
 const p=P(C+2.5,4.5);txt('🔒 Expand store in the shop',p[0],p[1],20,'#fff')}
const ob=[];
SL.forEach((s,i)=>{if(s.k<S.sec)ob.push({d:s.x+s.y+(S.st[i]<0?0:1),f:()=>shelf(s,i)})});
ob.push({d:3.8,f:counter});
custs.forEach(c=>ob.push({d:c.x+c.y,f:()=>cust(c)}));
ob.push({d:pl.x+pl.y,f:()=>{const[x,y]=P(pl.x,pl.y);g.strokeStyle='#ffd23f';g.lineWidth=3*Z;g.beginPath();g.ellipse(x,y,17*Z,8*Z,0,0,7);g.stroke();
 const t=person(pl,'#3b82f6','#5b3a1e');g.fillStyle='#e03131';g.beginPath();g.arc(x,y-48*Z,9*Z,Math.PI,0);g.fill();pill('YOU',t[0],t[1]+6*Z,'#ffd23f','#23325c',11)}});
ob.sort((a,b)=>a.d-b.d).forEach(o=>o.f());
floats.forEach(f=>{const p=P(f.x,f.y,60+f.a*50);g.globalAlpha=Math.max(0,1-f.a/1.3);txt(f.t,p[0],p[1],20,f.c);g.globalAlpha=1})}

function hud(){if(!S)return;dm+=(S.money-dm)*.15;
$('hMoney').textContent='$'+Math.round(dm);$('hSales').textContent='$'+S.rev;
$('hCust').textContent=custs.filter(c=>c.s!=='leave').length+' in store · '+S.served+' served';
const L=lvl(),a=6*(L-1)*(L-1),b=6*L*L;$('hLvl').textContent=L;$('hXp').style.width=Math.min(100,(S.sold-a)/(b-a)*100)+'%';
const r=Math.ceil(S.rep);$('hRep').textContent='❤️'.repeat(r)+'🖤'.repeat(5-r);
if(hint!==lastHint){lastHint=hint;$('hint').textContent=hint;$('hint').classList.toggle('hidden',!hint)}}
let last=0;
function loop(ts){const dt=Math.min(.05,(ts-last)/1000||0);last=ts;T+=dt;if(state==='play')update(dt);if(state!=='play'&&lastHint){hint='';}draw();hud();requestAnimationFrame(loop)}
function rs(){dpr=Math.min(2,devicePixelRatio||1);W=innerWidth;Hh=innerHeight;cv.width=W*dpr;cv.height=Hh*dpr;Z=Math.max(.55,Math.min(1.05,W/1000))}

/* ---------- input & wiring ---------- */
addEventListener('keydown',e=>{K[e.code]=1;if(['Space','ArrowUp','ArrowDown','ArrowLeft','ArrowRight'].includes(e.code))e.preventDefault();if(e.repeat)return;
if(['KeyE','Space','Enter'].includes(e.code))act();
if(e.code==='KeyB')state==='play'?openShop('play'):state==='shop'&&closeShop();
if(e.code==='KeyP'||e.code==='Escape')state==='play'?pause():state==='pause'?resume():state==='shop'&&closeShop()});
addEventListener('keyup',e=>K[e.code]=0);
addEventListener('blur',()=>{for(const k in K)K[k]=0;pause()});
addEventListener('beforeunload',()=>{if(state!=='over'&&state!=='menu')save()});
addEventListener('resize',rs);
const joy=$('joy'),knob=$('knob');let jid=null;
function jm(e){const r=joy.getBoundingClientRect();let dx=e.clientX-r.left-r.width/2,dy=e.clientY-r.top-r.height/2;const m=r.width*.35,d=Math.hypot(dx,dy);
if(d>m){dx*=m/d;dy*=m/d}jv={x:dx/m,y:dy/m};knob.style.transform=`translate(${dx}px,${dy}px)`}
joy.addEventListener('pointerdown',e=>{jid=e.pointerId;joy.setPointerCapture(jid);jm(e)});
joy.addEventListener('pointermove',e=>{if(e.pointerId===jid)jm(e)});
const je=e=>{if(e.pointerId===jid){jid=null;jv={x:0,y:0};knob.style.transform=''}};
joy.addEventListener('pointerup',je);joy.addEventListener('pointercancel',je);
$('bAct').addEventListener('pointerdown',e=>{e.preventDefault();act()});
$('hint').onclick=act;
const tgl=()=>{mute=!mute;setSnd();sfx('click')};
$('mCont').onclick=cont;$('mNew').onclick=newGame;$('mHelp').onclick=()=>show('help');$('hBack').onclick=()=>show('menu');
$('mSnd').onclick=$('pSnd').onclick=$('bSnd').onclick=tgl;
$('bPause').onclick=pause;$('bShop').onclick=()=>state==='play'&&openShop('play');
$('pRes').onclick=resume;$('pShop').onclick=()=>openShop('pause');$('pMenu').onclick=toMenu;$('sClose').onclick=closeShop;
$('oRetry').onclick=newGame;$('oMenu').onclick=toMenu;
document.querySelectorAll('.btn,.ib').forEach(b=>b.addEventListener('click',()=>sfx('click')));
S=fresh();pl={x:2.5,y:4.5,mv:0};rs();reset();setSnd();toMenu();requestAnimationFrame(loop);
