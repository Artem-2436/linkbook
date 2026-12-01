<!DOCTYPE html>
<html lang="ru"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover"><title>Linkbook</title>
<script>
const API_URL = "https://linkbook-api.artem-ovsyankin33.workers.dev";
</script>
<style>
:root{--bg:#000;--c:#16181c;--b:#2f3336;--t:#e7e9ea;--m:#71767b;--a:#1d9bf0;--cy:#00f0ff}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--t);font:15px/1.4 system-ui,sans-serif}
a{color:var(--a);cursor:pointer;text-decoration:none}input,textarea,select,button{font:inherit;color:var(--t)}
input,textarea,select{background:#000;border:1px solid var(--b);border-radius:10px;padding:10px;width:100%;outline:0}
input:focus,textarea:focus{border-color:var(--a)}
.btn{background:var(--a);border:0;border-radius:99px;padding:9px 18px;font-weight:700;cursor:pointer;color:#fff}.btn.g{background:none;border:1px solid var(--b)}
#app{display:grid;grid-template-columns:230px minmax(0,600px) 310px;justify-content:center;min-height:100vh}
nav{position:sticky;top:0;height:100vh;padding:12px;display:flex;flex-direction:column;gap:2px}
nav a{color:var(--t);padding:11px 14px;border-radius:99px;font-size:17px;display:flex;gap:12px}nav a:hover,nav a.on{background:var(--c)}nav a.on{font-weight:700}
.logo{font-size:24px;font-weight:800;padding:10px 14px;color:var(--cy)}
main{border:solid var(--b);border-width:0 1px;min-height:100vh;padding-bottom:80px}
aside{padding:12px;position:sticky;top:0;height:100vh;overflow:auto}
.hd{position:sticky;top:0;z-index:5;background:#000d;backdrop-filter:blur(10px);padding:12px 16px;border-bottom:1px solid var(--b);display:flex;justify-content:space-between;align-items:center;font-size:19px;font-weight:700}
.card{background:var(--c);border-radius:16px;padding:12px;margin-bottom:12px}
.post,.it{padding:12px 16px;border-bottom:1px solid var(--b)}.post:hover{background:#080808}
.row{display:flex;gap:10px}.fx{flex:1;min-width:0}.m{color:var(--m)}.h{display:flex;gap:5px;align-items:center;flex-wrap:wrap}
.av{width:40px;height:40px;border-radius:50%;display:grid;place-items:center;font-weight:700;flex:none;color:#000}
.tx{white-space:pre-wrap;word-break:break-word;margin:3px 0}.im{max-width:100%;max-height:420px;border-radius:14px;border:1px solid var(--b);margin-top:6px}
.acts{display:flex;justify-content:space-between;max-width:340px;margin-top:8px}.acts a{color:var(--m)}.acts .on{color:var(--a)}.acts .r{color:#f91880}.acts .g{color:#00ba7c}
.org{display:inline-grid;place-items:center;width:15px;height:15px;background:#e8b923;color:#000;border-radius:3px;font-size:10px;font-weight:800}
.poll{margin-top:8px}.opt{position:relative;border:1px solid var(--b);border-radius:8px;padding:8px 12px;margin-bottom:6px;display:flex;justify-content:space-between;overflow:hidden;cursor:pointer}
.opt i{position:absolute;left:0;top:0;bottom:0;background:#1d9bf033}.opt span,.opt b{position:relative}.opt.my{border-color:var(--a)}
.bub{max-width:78%;padding:8px 12px;border-radius:16px;margin:4px 0;word-break:break-word}.me{background:var(--a);margin-left:auto;border-bottom-right-radius:4px}.th{background:var(--c);border-bottom-left-radius:4px}
.bub small{display:block;font-size:11px;opacity:.7;text-align:right}
#ov{position:fixed;inset:0;background:#000c;display:grid;place-items:center;z-index:50;padding:16px}#ov .card{width:100%;max-width:400px;margin:0;border:1px solid var(--b)}
#toast{position:fixed;bottom:80px;left:50%;transform:translateX(-50%);background:var(--a);padding:8px 16px;border-radius:99px;z-index:99}
.po{margin-top:6px}.hid{opacity:.15;font-size:12px;cursor:pointer;display:block;margin:30px 16px}
@media(max-width:1000px){#app{grid-template-columns:1fr}aside,.dsk,.lb{display:none}main{border:0}
nav{position:fixed;bottom:0;left:0;right:0;height:auto;flex-direction:row;background:#000e;border-top:1px solid var(--b);z-index:9;justify-content:space-around;padding:4px 4px calc(4px + env(safe-area-inset-bottom))}nav a{padding:10px 14px}}
</style></head><body>
<div id="app"><nav id="nav"></nav><main id="main"></main><aside id="side"></aside></div>
<script>
const OFFLINE = API_URL.includes("YOUR_SUBDOMAIN");
const $=s=>document.querySelector(s),esc=s=>String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const S={me:null,view:"home",arg:"",img:"",poll:false,tmr:null};
const ago=t=>{const s=(Date.now()-t)/1000|0;return s<60?s+"с":s<3600?(s/60|0)+"м":s<86400?(s/3600|0)+"ч":new Date(t).toLocaleDateString("ru")};
const hm=t=>new Date(t).toLocaleTimeString("ru",{hour:"2-digit",minute:"2-digit"});
const tx=s=>esc(s).replace(/#([\p{L}\d_]+)/gu,'<a data-a="tag" data-id="$1">#$1</a>');
const toast=m=>{const e=document.createElement("div");e.id="toast";e.textContent=m;document.body.append(e);setTimeout(()=>e.remove(),2500)};
function bdg(u){const b=u.badge;if(!b||b=="none")return"";const c=b=="gold"?"#e8b923":b=="founder"?"#00f0ff":"#1d9bf0";
return`<svg viewBox="0 0 24 24" width="17" height="17"><circle cx="12" cy="12" r="11" fill="${c}"/><path d="M7 12.5l3.2 3.2L17 9" fill="none" stroke="#000" stroke-width="2.6"/></svg>`+(b=="gold"?`<span class="org">${esc((u.org||u.name||"?")[0])}</span>`:"")}
const av=u=>`<div class="av" data-a="user" data-id="${esc(u.username)}" style="background:hsl(${[...u.username].reduce((a,c)=>a+c.charCodeAt(0)*7,0)%360} 70% 60%)">${esc((u.name||"?")[0].toUpperCase())}</div>`;
const nm=u=>`<a data-a="user" data-id="${esc(u.username)}"><b style="color:var(--t)">${esc(u.name)}</b></a>${bdg(u)}<span class="m">@${esc(u.username)}</span>`;

/* ---------- API (сервер или localStorage) ---------- */
async function api(p,b){
  if(OFFLINE)return LOCAL(p,b);
  const r=await fetch(API_URL+"/api/"+p,{method:b?"POST":"GET",headers:{"Content-Type":"application/json",Authorization:"Bearer "+(localStorage.lb_tok||"")},body:b?JSON.stringify(b):undefined});
  const d=await r.json();if(!r.ok)throw new Error(d.error||"Ошибка");return d}
const D=()=>JSON.parse(localStorage.lb_db||"null")||seed(),save=d=>localStorage.lb_db=JSON.stringify(d);
function seed(){const d={u:[{id:1,email:"hello@xcortex.dev",username:"xcortex",name:"Xcortex",badge:"gold",org:"X"},{id:2,email:"team@linkbook.app",username:"linkbook",name:"Linkbook",badge:"gold",org:"L"}],
p:[{id:3,uid:1,text:"Добро пожаловать в #Linkbook — соцсеть от студии Xcortex! 🚀",image:"",poll:null,created:Date.now()}],c:[],m:[],r:[],v:[],l:[],n:3};save(d);return d}
function LOCAL(path,b){
  const u=new URL(path,"http://x/"),r=u.pathname.slice(1),q=u.searchParams,d=D(),me=d.u.find(x=>"u"+x.id==localStorage.lb_tok),E=m=>{throw new Error(m)};b=b||{};
  if(r!="login"&&r!="verify"&&!me)E("Нужен вход");
  const id=+(b.id||q.get("id")||0),slim=x=>({username:x.username,name:x.name,badge:x.badge,org:x.org});
  const pv=p=>{const a=d.u.find(x=>x.id==p.uid),R=k=>d.r.filter(x=>x.p==p.id&&x.k==k);
    return{...p,...slim(a),likes:R("like").length,reposts:R("repost").length,comments:d.c.filter(x=>x.p==p.id).length,mine:d.r.filter(x=>x.p==p.id&&x.u==me.id).map(x=>x.k),
    votes:p.poll?{counts:p.poll.map((_,i)=>d.v.filter(x=>x.p==p.id&&x.o==i).length),my:(d.v.find(x=>x.p==p.id&&x.u==me.id)||{}).o??null}:null}};
  const other=n=>d.u.find(x=>x.username==n);
  if(r=="login"){const email=(b.email||"").trim().toLowerCase();if(!/^\S+@\S+\.\S+$/.test(email))E("Неверный email");
    const ex=d.u.find(x=>x.email==email),name=(b.name||"").trim(),un=(b.username||"").trim().replace(/^@/,"").toLowerCase();
    if(!ex){if(!name||!un)return{need:"register"};if(!/^[a-z0-9_]{3,15}$/.test(un))E("Username: 3–15 латинских букв, цифр или _");if(other(un))E("Username занят")}
    const t=Math.random().toString(36).slice(2)+Date.now().toString(36);d.l.push({t,email,name,un,exp:Date.now()+9e5,used:0});save(d);
    return{link:location.origin+location.pathname+"?token="+t,dev:true}}
  if(r=="verify"){const l=d.l.find(x=>x.t==b.token&&!x.used&&x.exp>Date.now());if(!l)E("Ссылка недействительна или устарела");l.used=1;
    let x=d.u.find(y=>y.email==l.email);if(!x){x={id:++d.n,email:l.email,username:l.un,name:l.name,badge:"none",org:""};d.u.push(x)}save(d);return{session:"u"+x.id,user:x}}
  if(r=="me")return{user:me};
  if(r=="feed"){const s=(q.get("q")||"").toLowerCase();let l=d.p.slice().reverse();
    if(s)l=l.filter(p=>p.text.toLowerCase().includes(s)||d.u.find(x=>x.id==p.uid).username.includes(s));
    if(q.get("u"))l=l.filter(p=>d.u.find(x=>x.id==p.uid).username==q.get("u"));
    if(q.get("bm"))l=l.filter(p=>d.r.some(x=>x.p==p.id&&x.u==me.id&&x.k=="bookmark"));
    return l.slice(0,50).map(pv)}
  if(r=="post"){const t=(b.text||"").trim().slice(0,280),pl=Array.isArray(b.poll)?b.poll.slice(0,4):null;if(!t&&!b.image)E("Пустой пост");
    d.p.push({id:++d.n,uid:me.id,text:t,image:b.image||"",poll:pl&&pl.length>1?pl:null,created:Date.now()});save(d);return{ok:1}}
  if(r=="react"){const i=d.r.findIndex(x=>x.p==id&&x.u==me.id&&x.k==b.kind);i>=0?d.r.splice(i,1):d.r.push({p:id,u:me.id,k:b.kind,created:Date.now()});save(d);return{ok:1}}
  if(r=="vote"){if(!d.v.some(x=>x.p==id&&x.u==me.id))d.v.push({p:id,u:me.id,o:+b.opt});save(d);return{ok:1}}
  if(r=="comments")return{post:pv(d.p.find(x=>x.id==id)),comments:d.c.filter(x=>x.p==id).map(c=>({...c,...slim(d.u.find(x=>x.id==c.u))}))};
  if(r=="comment"){const t=(b.text||"").trim().slice(0,280);if(!t)E("Пусто");d.c.push({id:++d.n,p:id,u:me.id,text:t,created:Date.now()});save(d);return{ok:1}}
  if(r=="users"){const s=(q.get("q")||"").replace(/^@/,"").toLowerCase();return d.u.filter(x=>x.username.includes(s)||x.name.toLowerCase().includes(s)).slice(0,10).map(slim)}
  if(r=="user")return other(q.get("u"))?slim(other(q.get("u"))):{};
  if(r=="notifs"){const mine=d.p.filter(p=>p.uid==me.id).map(p=>p.id),o=[];
    d.r.filter(x=>mine.includes(x.p)&&x.u!=me.id&&x.k!="bookmark").forEach(x=>o.push({t:x.k,...slim(d.u.find(y=>y.id==x.u)),post_id:x.p,text:d.p.find(p=>p.id==x.p).text,created:x.created}));
    d.c.filter(c=>mine.includes(c.p)&&c.u!=me.id).forEach(c=>o.push({t:"comment",...slim(d.u.find(y=>y.id==c.u)),post_id:c.p,text:c.text,created:c.created}));
    return o.sort((a,b)=>b.created-a.created)}
  if(r=="chats"){const s=new Map();d.m.forEach(m=>{if(m.f==me.id||m.to==me.id){const o=m.f==me.id?m.to:m.f;s.set(o,m)}});
    return[...s].map(([o,m])=>({...slim(d.u.find(x=>x.id==o)),text:m.text,created:m.created,unread:d.m.filter(x=>x.f==o&&x.to==me.id&&!x.read).length})).sort((a,b)=>b.created-a.created)}
  if(r=="msgs"){const o=other(q.get("with"));if(!o)E("Пользователь не найден");d.m.forEach(m=>{if(m.f==o.id&&m.to==me.id)m.read=1});save(d);
    return{user:slim(o),msgs:d.m.filter(m=>(m.f==me.id&&m.to==o.id)||(m.f==o.id&&m.to==me.id)).map(m=>({...m,mine:m.f==me.id}))}}
  if(r=="send"){const o=other(b.to),t=(b.text||"").trim();if(!o||!t)E("Ошибка");d.m.push({id:++d.n,f:me.id,to:o.id,text:t,created:Date.now(),read:0});
    if(o.id<3)setTimeout(()=>{const e=D();e.m.push({id:++e.n,f:o.id,to:me.id,text:"Привет! Это автоответ демо-режима 👋",created:Date.now(),read:0});save(e)},1500);save(d);return{ok:1}}
  if(r=="admin/badge"){if(b.secret!=="admin")E("Неверный секретный пароль (в демо-режиме: admin)");const x=other((b.username||"").replace(/^@/,"").toLowerCase());if(!x)E("Пользователь не найден");x.badge=b.badge;x.org=b.org||"";save(d);return{ok:1}}
  E("Not found")}

/* ---------- UI ---------- */
function modal(h){const o=document.createElement("div");o.id="ov";o.innerHTML=`<div class="card">${h}</div>`;o.onclick=e=>{if(e.target==o&&S.me)o.remove()};document.body.append(o)}
function loginUI(note=""){modal(`<h2 style="margin:0 0 4px;color:var(--cy)">Linkbook</h2><p class="m" style="margin:0 0 12px">Вход без пароля — по ссылке из письма${OFFLINE?" (демо-режим: данные в вашем браузере)":""}</p>
<input id="em" type="email" placeholder="Email" style="margin-bottom:8px"><div id="rg" style="display:none"><input id="nmI" placeholder="Имя" style="margin-bottom:8px"><input id="unI" placeholder="@username (латиница)" style="margin-bottom:8px"></div>
<button class="btn" style="width:100%" id="lg">Отправить ссылку для входа</button><div id="ln" style="margin-top:10px">${note}</div>`);
$("#lg").onclick=async()=>{try{const d=await api("login",{email:$("#em").value,name:$("#nmI").value,username:$("#unI").value,origin:location.origin+location.pathname});
  if(d.need){$("#rg").style.display="block";$("#ln").innerHTML='<span class="m">Вы у нас впервые — введите имя и @username</span>'}
  else if(d.link)$("#ln").innerHTML=`Тестовая ссылка (письмо не отправлялось): <br><a href="${esc(d.link)}">Нажмите, чтобы войти</a>`;
  else $("#ln").textContent="Письмо отправлено! Проверьте почту (и спам)."}catch(e){$("#ln").innerHTML=`<span style="color:#f4212e">${esc(e.message)}</span>`}}}
function nav(){const I=[["home","🏠","Главная"],["search","🔍","Поиск"],["new","➕","Пост"],["notifs","🔔","Уведомления"],["dm","✉️","Сообщения"],["bm","🔖","Закладки","dsk"],["profile","👤","Профиль","dsk"]];
$("#nav").innerHTML='<div class="logo lb">Linkbook</div>'+I.map(i=>`<a class="${i[3]||""} ${S.view==i[0]?"on":""}" data-a="go" data-id="${i[0]}"><span>${i[1]}</span><span class="lb">${i[2]}</span></a>`).join("")}
function go(v,a=""){S.view=v;S.arg=a;clearInterval(S.tmr);nav();render();scrollTo(0,0)}
const hdr=(t,back)=>`<div class="hd"><span>${back?'<a data-a="back">←</a> ':""}${t}</span><span class="av" data-a="go" data-id="profile" style="width:32px;height:32px;background:var(--a)">${esc(S.me.name[0])}</span></div>`;
function post(p){const m=p.mine||[],on=k=>m.includes(k);
return`<div class="post"><div class="row">${av(p)}<div class="fx"><div class="h">${nm(p)}<span class="m">· ${ago(p.created)}</span></div>
<div class="tx" data-a="open" data-id="${p.id}">${tx(p.text)}</div>${p.image?`<img class="im" src="${esc(p.image)}" onerror="this.remove()">`:""}${p.poll?pollH(p):""}
<div class="acts"><a data-a="open" data-id="${p.id}">💬 ${p.comments}</a><a data-a="react" data-k="repost" data-id="${p.id}" class="${on("repost")?"g":""}">🔁 ${p.reposts}</a>
<a data-a="react" data-k="like" data-id="${p.id}" class="${on("like")?"r":""}">${on("like")?"❤️":"🤍"} ${p.likes}</a><a data-a="react" data-k="bookmark" data-id="${p.id}" class="${on("bookmark")?"on":""}">🔖</a></div></div></div></div>`}
function pollH(p){const c=p.votes.counts,t=c.reduce((a,b)=>a+b,0);return`<div class="poll">${p.poll.map((o,i)=>`<div class="opt ${p.votes.my===i?"my":""}" data-a="vote" data-id="${p.id}" data-i="${i}"><i style="width:${t?c[i]/t*100:0}%"></i><span>${esc(o)}</span><b>${t?Math.round(c[i]/t*100):0}%</b></div>`).join("")}<div class="m">${t} голосов</div></div>`}
const composer=()=>`<div class="post"><div class="row">${av(S.me)}<div class="fx"><textarea id="tx" maxlength="280" rows="2" placeholder="Что происходит?" style="border:0;resize:none;font-size:18px"></textarea>
<div id="pl" style="display:${S.poll?"block":"none"}">${[1,2,3,4].map(i=>`<input class="po" placeholder="Вариант ${i}${i>2?" (необязательно)":""}">`).join("")}</div><div id="pv">${S.img?`<img class="im" src="${esc(S.img)}">`:""}</div>
<div class="h" style="justify-content:space-between;margin-top:8px"><span><a data-a="imgurl" title="Картинка по URL">🔗</a> &nbsp;<a data-a="imgfile" title="Загрузить">🖼</a> &nbsp;<a data-a="pollt" title="Опрос">📊</a><input type="file" id="fi" accept="image/*" hidden></span>
<span><span class="m" id="cnt">280</span> <button class="btn" data-a="doPost">Опубликовать</button></span></div></div></div></div>`;
async function render(){
  const v=S.view,M=$("#main");let h="";
  if(v=="new"){S.view="home";nav();return render().then(()=>$("#tx")?.focus())}
  if(v=="home")h=hdr("Главная")+composer()+'<div id="box"></div>';
  else if(v=="search")h=hdr("Поиск")+`<div style="padding:12px 16px"><input id="sq" placeholder="Поиск постов и людей" value="${esc(S.arg)}"></div><div id="box"></div>`;
  else if(v=="tag"||v=="bm"||v=="notifs"||v=="profile"||v=="post")h=hdr({tag:"#"+S.arg,bm:"Закладки",notifs:"Уведомления",profile:"@"+(S.arg||S.me.username),post:"Пост"}[v],v=="tag"||v=="post"||(v=="profile"&&S.arg))+'<div id="box"></div>';
  else if(v=="dm")h=S.arg?hdr('<span id="ct">Чат</span>',1)+'<div id="box" style="padding:8px 16px 90px"></div><div style="position:fixed;bottom:60px;display:flex;gap:8px;padding:8px;background:#000;width:min(100%,598px)"><input id="mi" placeholder="Сообщение"><button class="btn" data-a="send">➤</button></div>'
    :hdr("Сообщения")+'<div style="padding:12px 16px"><input id="du" placeholder="Найти по @username"></div><div id="box"></div>';
  M.innerHTML=h;if(v=="home")$("#tx").oninput=e=>$("#cnt").textContent=280-e.target.value.length;
  await load();clearInterval(S.tmr);S.tmr=setInterval(()=>{if(!document.activeElement||!["INPUT","TEXTAREA"].includes(document.activeElement.tagName)||v=="dm")load()},v=="dm"?3000:6000);side()}
async function load(){const b=$("#box");if(!b)return;const v=S.view;try{
  if(v=="home")b.innerHTML=(await api("feed")).map(post).join("");
  else if(v=="search"){const q=$("#sq").value.trim();S.arg=q;if(!q){b.innerHTML='<p class="m" style="padding:16px">Введите запрос или #хэштег</p>';return}
    const [u,p]=await Promise.all([api("users?q="+encodeURIComponent(q)),api("feed?q="+encodeURIComponent(q))]);b.innerHTML=u.map(userRow).join("")+p.map(post).join("")||"Ничего не найдено"}
  else if(v=="tag")b.innerHTML=(await api("feed?q="+encodeURIComponent("#"+S.arg))).map(post).join("");
  else if(v=="bm")b.innerHTML=(await api("feed?bm=1")).map(post).join("")||'<p class="m" style="padding:16px">Закладок пока нет</p>';
  else if(v=="notifs")b.innerHTML=(await api("notifs")).map(n=>`<div class="it" data-a="open" data-id="${n.post_id}"><b>${esc(n.name)}</b> ${{like:"❤️ лайкнул(а) ваш пост",repost:"🔁 сделал(а) репост",comment:"💬 ответил(а): "+esc(n.text)}[n.t]} <span class="m">· ${ago(n.created)}</span>${n.t!="comment"?`<div class="m">${esc(n.text.slice(0,80))}</div>`:""}</div>`).join("")||'<p class="m" style="padding:16px">Пока тихо…</p>';
  else if(v=="profile"){const un=S.arg||S.me.username,u=await api("user?u="+un),p=await api("feed?u="+un);
    b.innerHTML=`<div class="it"><div class="row">${av(u)}<div><div class="h" style="font-size:19px"><b>${esc(u.name)}</b>${bdg(u)}</div><div class="m">@${esc(u.username)}</div></div></div>${un==S.me.username?'<div style="margin-top:10px"><button class="btn g" data-a="logout">Выйти</button></div>':`<div style="margin-top:10px"><button class="btn" data-a="chat" data-id="${un}">✉️ Написать</button></div>`}</div>`+p.map(post).join("")+(un==S.me.username?'<a class="hid" data-a="admin">Админ-панель галочек</a>':"")}
  else if(v=="post"){const d=await api("comments?id="+S.arg);b.innerHTML=post(d.post)+`<div class="it"><div class="row"><input id="ci" placeholder="Ваш ответ"><button class="btn" data-a="comment" data-id="${S.arg}">Ответить</button></div></div>`+d.comments.map(c=>`<div class="post"><div class="row">${av(c)}<div><div class="h">${nm(c)}<span class="m">· ${ago(c.created)}</span></div><div class="tx">${tx(c.text)}</div></div></div></div>`).join("")}
  else if(v=="dm"&&!S.arg){const q=$("#du")?.value.trim();b.innerHTML=q?(await api("users?q="+encodeURIComponent(q))).map(userRow).join(""):(await api("chats")).map(c=>`<div class="it row" data-a="chat" data-id="${c.username}">${av(c)}<div class="fx"><div class="h">${nm(c)}<span class="m">· ${ago(c.created)}</span></div><div class="m">${esc(c.text.slice(0,60))}</div></div>${c.unread?`<b style="color:var(--a)">●${c.unread}</b>`:""}</div>`).join("")||'<p class="m" style="padding:16px">Чатов нет — найдите человека по @username</p>'}
  else if(v=="dm"){const d=await api("msgs?with="+S.arg),was=b.scrollHeight;$("#ct").innerHTML=nm(d.user);
    b.innerHTML=d.msgs.map(m=>`<div class="bub ${m.mine?"me":"th"}">${esc(m.text)}<small>${hm(m.created)} ${m.mine?(m.read?"✓✓":"✓"):""}</small></div>`).join("")||'<p class="m">Напишите первое сообщение</p>';if(b.scrollHeight!=was)scrollTo(0,1e9)}
}catch(e){if(/вход/.test(e.message))logout();else toast(e.message)}}
const userRow=u=>`<div class="it row" data-a="user" data-id="${esc(u.username)}">${av(u)}<div class="h">${nm(u)}</div></div>`;
async function side(){try{const p=await api("feed"),t={};p.forEach(x=>(x.text.match(/#[\p{L}\d_]+/gu)||[]).forEach(h=>t[h]=(t[h]||0)+1));
$("#side").innerHTML=`<div class="card"><input id="sq2" placeholder="Поиск"></div><div class="card"><b style="font-size:18px">Тренды</b>${Object.entries(t).sort((a,b)=>b[1]-a[1]).slice(0,6).map(([h,n])=>`<div style="margin-top:8px"><a data-a="tag" data-id="${esc(h.slice(1))}">${esc(h)}</a><div class="m">${n} постов</div></div>`).join("")||'<div class="m">Пока нет</div>'}</div><div class="m" style="font-size:12px">Linkbook · 𝕏ℂ𝕆ℝ𝕋𝔼𝕏</div>`}catch(e){}}
function logout(){localStorage.removeItem("lb_tok");S.me=null;clearInterval(S.tmr);$("#main").innerHTML="";loginUI()}
function pickImg(f){const r=new FileReader();r.onload=()=>{const i=new Image();i.onload=()=>{const k=Math.min(1,900/i.width),c=document.createElement("canvas");c.width=i.width*k;c.height=i.height*k;c.getContext("2d").drawImage(i,0,0,c.width,c.height);S.img=c.toDataURL("image/jpeg",.72);$("#pv").innerHTML=`<img class="im" src="${S.img}">`};i.src=r.result};r.readAsDataURL(f)}

document.addEventListener("click",async e=>{const t=e.target.closest("[data-a]");if(!t)return;const a=t.dataset.a,id=t.dataset.id;
try{
 if(a=="go")go(id);else if(a=="back")history.length&&(S.view=="dm"?go("dm"):go("home"));
 else if(a=="user")go("profile",id==S.me.username?"":id);else if(a=="tag")go("tag",id);else if(a=="open")go("post",id);else if(a=="chat")go("dm",id);
 else if(a=="react"){await api("react",{id:+id,kind:t.dataset.k});load()}
 else if(a=="vote"){await api("vote",{id:+id,opt:+t.dataset.i});load()}
 else if(a=="imgurl"){const u=prompt("URL картинки:");if(u){S.img=u;$("#pv").innerHTML=`<img class="im" src="${esc(u)}">`}}
 else if(a=="imgfile")$("#fi").click();else if(a=="pollt"){S.poll=!S.poll;$("#pl").style.display=S.poll?"block":"none"}
 else if(a=="doPost"){const text=$("#tx").value.trim(),poll=S.poll?[...document.querySelectorAll(".po")].map(i=>i.value.trim()).filter(Boolean):null;
  if(!text&&!S.img)return;if(poll&&poll.length<2)return toast("В опросе минимум 2 варианта");await api("post",{text,image:S.img,poll});S.img="";S.poll=false;render()}
 else if(a=="comment"){const v=$("#ci").value;if(v.trim()){await api("comment",{id:+id,text:v});load()}}
 else if(a=="send"){const i=$("#mi"),v=i.value.trim();if(v){i.value="";await api("send",{to:S.arg,text:v});await load();scrollTo(0,1e9)}}
 else if(a=="logout")logout();
 else if(a=="admin")modal(`<h3 style="margin-top:0">Админ-панель галочек</h3><input id="as" type="password" placeholder="Секретный пароль (ADMIN_SECRET)" style="margin-bottom:8px"><input id="au" placeholder="@username" style="margin-bottom:8px"><select id="ab" style="margin-bottom:8px"><option value="blue">Синяя ✔</option><option value="gold">Золотая + бейдж корпорации</option><option value="founder">Founder</option><option value="none">Снять галочку</option></select><input id="ao" placeholder="Буква бейдж-корпорации (для gold)" maxlength="2" style="margin-bottom:8px"><button class="btn" style="width:100%" id="ag">Выдать</button>`)||($("#ag").onclick=async()=>{try{await api("admin/badge",{secret:$("#as").value,username:$("#au").value,badge:$("#ab").value,org:$("#ao").value});$("#ov").remove();toast("Готово ✔");load()}catch(x){toast(x.message)}})
}catch(x){toast(x.message)}});
document.addEventListener("change",e=>{if(e.target.id=="fi"&&e.target.files[0])pickImg(e.target.files[0])});
document.addEventListener("input",e=>{if(e.target.id=="sq")load();if(e.target.id=="du")load();if(e.target.id=="sq2")go("search")});
document.addEventListener("keydown",e=>{if(e.key=="Enter"&&e.target.id=="mi")document.querySelector('[data-a=send]').click();if(e.key=="Enter"&&e.target.id=="em")$("#lg").click()});

(async()=>{const tk=new URLSearchParams(location.search).get("token");
 if(tk){try{const d=await api("verify",{token:tk});localStorage.lb_tok=d.session;history.replaceState(null,"",location.pathname)}catch(e){history.replaceState(null,"",location.pathname);loginUI(`<span style="color:#f4212e">${esc(e.message)}</span>`);return}}
 if(!localStorage.lb_tok)return loginUI();
 try{S.me=(await api("me")).user;nav();render()}catch(e){loginUI()}})();
</script></body></html>
