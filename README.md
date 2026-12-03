<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Bloom — Organize sua vida</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#FCF7EE;--fg:#222222;--card:#fff;--mut:#6b665e;--line:#e8e0d0;--nav:#222222;--navfg:#FCF7EE;--ink:#222222;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1b1a19;--fg:#f5efe4;--card:#262422;--mut:#a9a296;--line:#3a3733;--nav:#0d0d0c}}
:root[data-theme="dark"]{--bg:#1b1a19;--fg:#f5efe4;--card:#262422;--mut:#a9a296;--line:#3a3733;--nav:#0d0d0c}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--fg);font-family:Inter,system-ui,sans-serif;font-size:16px;line-height:1.4;padding-bottom:96px}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--bg);z-index:10}
#app{max-width:640px;margin:0 auto;padding:20px 18px}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;border:0;background:none;padding:0}
:focus-visible{outline:3px solid #7a4fd0;outline-offset:2px}
h1{font-size:34px;line-height:1.1;font-weight:800;letter-spacing:-.02em;margin:6px 0 4px}
h2{font-size:19px;font-weight:700;margin:26px 0 10px}
.mut{color:var(--mut);font-size:14px}
.top{display:flex;justify-content:space-between;align-items:flex-start;gap:12px}
.avatar{width:44px;height:44px;border-radius:50%;background:#DCC5F4;color:var(--ink);font-weight:700}
.card{background:var(--card);border-radius:24px;padding:16px;margin-bottom:12px;border:1px solid var(--line)}
.hero{background:linear-gradient(135deg,#F5B5D6,#FFB394 55%,#DCC5F4);color:var(--ink);border:0;display:flex;align-items:center;gap:16px}
.ring{width:84px;height:84px;border-radius:50%;display:grid;place-items:center;font-weight:800;font-size:20px;background:conic-gradient(var(--ink) calc(var(--p)*1%),rgba(255,255,255,.55) 0);position:relative;flex:none}
.ring span{background:#fff;color:var(--ink);width:64px;height:64px;border-radius:50%;display:grid;place-items:center}
.chips{display:flex;gap:8px;overflow-x:auto;padding:4px 0 8px;scrollbar-width:none}
.chip{flex:none;min-height:44px;padding:0 16px;border-radius:22px;border:1.5px solid var(--line);background:var(--card);font-weight:500}
.chip[aria-pressed="true"],.chip[aria-selected="true"]{background:var(--ink);color:#FCF7EE;border-color:var(--ink)}
.row{display:flex;align-items:center;gap:12px;background:var(--card);border:1px solid var(--line);border-radius:20px;padding:12px;margin-bottom:8px;min-height:60px}
.bar{width:6px;align-self:stretch;border-radius:3px;flex:none}
.grow{flex:1;min-width:0;text-align:left}
.t{font-weight:600;overflow-wrap:anywhere}
.done .t{text-decoration:line-through;color:var(--mut)}
.chk{width:44px;height:44px;border-radius:50%;border:2px solid var(--mut);display:grid;place-items:center;flex:none;font-weight:800}
.chk[aria-checked="true"]{background:#C6DDA6;border-color:#222;color:#222}
.badge{display:inline-block;font-size:12px;font-weight:700;padding:2px 8px;border-radius:10px;background:#FFE08A;color:#222;margin-right:6px}
.badge.late{background:#FFB394}
.cal{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;text-align:center}
.cal .h{font-size:12px;color:var(--mut);padding:4px 0}
.d{height:44px;border-radius:50%;font-weight:500;position:relative;margin:0 auto;width:44px}
.d.today{border:2px solid var(--fg)}
.d[aria-pressed="true"]{background:var(--ink);color:#FCF7EE}
.d i{position:absolute;bottom:4px;left:50%;width:6px;height:6px;margin-left:-3px;border-radius:50%;background:#F5B5D6;outline:1px solid var(--ink)}
.nav{position:fixed;left:50%;transform:translateX(-50%);bottom:calc(14px + env(safe-area-inset-bottom,0px));width:min(92vw,520px);background:var(--nav);color:var(--navfg);border-radius:32px;display:flex;justify-content:space-around;align-items:center;padding:6px;z-index:5}
.nav button{color:var(--navfg);min-height:52px;min-width:56px;border-radius:26px;font-size:12px;display:grid;place-items:center;opacity:.75}
.nav button[aria-current="page"]{opacity:1;background:rgba(255,255,255,.16);font-weight:700}
.nav .plus{background:#F5B5D6;color:#222;opacity:1;font-size:28px;font-weight:500;width:56px;height:56px;border-radius:50%}
.btn{min-height:48px;padding:0 20px;border-radius:24px;background:var(--ink);color:#FCF7EE;font-weight:700}
.btn.alt{background:transparent;color:var(--fg);border:1.5px solid var(--line)}
.btn.warn{background:#FFB394;color:#222}
#sheet{position:fixed;inset:0;background:rgba(0,0,0,.45);z-index:20;display:none;align-items:flex-end;justify-content:center}
#sheet.on{display:flex}
.panel{background:var(--bg);width:min(100%,640px);max-height:92vh;overflow:auto;border-radius:28px 28px 0 0;padding:20px 18px calc(24px + env(safe-area-inset-bottom,0px))}
label{display:block;font-size:14px;font-weight:600;margin:12px 0 4px}
input[type=text],input[type=date],input[type=time],select,textarea{width:100%;min-height:48px;border-radius:14px;border:1.5px solid var(--line);background:var(--card);padding:8px 12px}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.sw{display:flex;gap:8px;flex-wrap:wrap}
.sw button{width:44px;height:44px;border-radius:50%;border:3px solid transparent}
.sw button[aria-pressed="true"]{border-color:var(--fg)}
.empty{text-align:center;padding:28px 12px;color:var(--mut)}
.toast{position:fixed;left:50%;transform:translateX(-50%);bottom:calc(100px + env(safe-area-inset-bottom,0px));background:var(--fg);color:var(--bg);padding:10px 16px;border-radius:20px;z-index:30;display:flex;gap:12px;align-items:center}
.toast button{color:#F5B5D6;font-weight:700;min-height:44px}
.note{background:#B8DDF4;color:#222;border-radius:16px;padding:12px;font-size:14px;margin:8px 0}
@media (prefers-reduced-motion:no-preference){.panel{animation:up .2s ease-out}@keyframes up{from{transform:translateY(24px);opacity:.6}}}
</style>
</head>
<body>
<div id="app"></div>
<nav class="nav" id="nav" aria-label="Navegação principal"></nav>
<div id="sheet" role="dialog" aria-modal="true"></div>
<div id="toast"></div>
<script>
const $=s=>document.querySelector(s),K='bloom.v1';
const COL=['#F5B5D6','#FFE08A','#B8DDF4','#C6DDA6','#FFB394','#DCC5F4'],ICO=['💗','🎉','🎤','📚','📌','🌿','✈️','🛍️'];
const WD=['seg','ter','qua','qui','sex','sáb','dom'],MN=['janeiro','fevereiro','março','abril','maio','junho','julho','agosto','setembro','outubro','novembro','dezembro'];
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const pad=n=>String(n).padStart(2,'0'),iso=d=>d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate());
const fd=s=>s?s.split('-').reverse().join('/'):'';const uid=()=>Math.random().toString(36).slice(2,10);
const TD=()=>iso(new Date());const dt=s=>new Date(s+'T00:00:00');
const addD=(s,n)=>{const d=dt(s);d.setDate(d.getDate()+n);return iso(d)};
const mins=t=>{const[a,b]=t.split(':');return +a*60+ +b};
let S,V={m:new Date(),sel:TD(),cat:'',tab:'hoje',area:null};
function seed(){const c=[['Namorado',COL[0],'💗'],['Festas',COL[4],'🎉'],['Shows',COL[5],'🎤'],['Estudos',COL[2],'📚'],['Compromissos',COL[1],'📌'],['Saúde',COL[3],'🌿']].map((x,i)=>({id:'c'+i,name:x[0],color:x[1],icon:x[2],desc:''}));
const t=TD(),m=(n,o)=>({id:uid(),demo:1,cat:c[n].id,...o});
return{view:'home',theme:'auto',cats:c,items:[
m(0,{type:'event',title:'Jantar a dois',date:t,start:'20:00',end:'22:30',rec:'none',remind:60}),
m(4,{type:'event',title:'Consulta de rotina',date:t,start:'21:30',end:'22:00',rec:'none',remind:30}),
m(3,{type:'event',title:'Aula de cálculo',date:t,start:'08:00',end:'09:30',rec:'weekly',remind:15}),
m(2,{type:'event',title:'Show da banda favorita',date:addD(t,9),start:'21:00',end:'01:00',rec:'none',remind:1440}),
m(1,{type:'event',title:'Festa de aniversário',date:addD(t,4),allDay:1,rec:'none'}),
m(3,{type:'task',title:'Entregar trabalho de história',date:t,prio:'alta',done:0}),
m(0,{type:'task',title:'Comprar presente de aniversário',date:addD(t,-1),prio:'média',done:0}),
m(5,{type:'task',title:'Agendar dentista',date:'',prio:'baixa',done:0}),
m(1,{type:'task',title:'Confirmar lista de convidados',date:addD(t,2),prio:'média',done:0})]}}
function load(){try{S=JSON.parse(localStorage.getItem(K))}catch(e){}if(!S||!S.cats)S=seed()}
function save(){try{localStorage.setItem(K,JSON.stringify(S))}catch(e){}}
const cat=id=>S.cats.find(c=>c.id===id);
const cname=id=>cat(id)?cat(id).name:'Sem categoria',ccol=id=>cat(id)?cat(id).color:'#d9d2c3';
function occ(it,ds){if(it.type!=='event')return it.date===ds;if(ds<it.date)return false;const n=Math.round((dt(ds)-dt(it.date))/864e5);
if(it.rec==='daily')return true;if(it.rec==='weekly')return n%7===0;if(it.rec==='monthly')return dt(ds).getDate()===dt(it.date).getDate();return ds===it.date}
const onDay=(ds,c)=>S.items.filter(i=>(!c||i.cat===c)&&occ(i,ds)).sort((a,b)=>(a.start||'')<(b.start||'')?-1:1);
function span(i){if(i.allDay||!i.start)return null;let a=mins(i.start),b=i.end?mins(i.end):a+60;if(b<=a)b+=1440;return[a,b]}
function conflicts(list){const s=new Set,ev=list.filter(i=>i.type==='event'&&span(i));for(let x=0;x<ev.length;x++)for(let y=x+1;y<ev.length;y++){const p=span(ev[x]),q=span(ev[y]);if(p[0]<q[1]&&q[0]<p[1]){s.add(ev[x].id);s.add(ev[y].id)}}return s}
const REM={0:'No horário',5:'5 min antes',15:'15 min antes',30:'30 min antes',60:'1 h antes',120:'2 h antes',1440:'1 dia antes',10080:'7 dias antes'};
function row(i,ds,cf){const late=i.type==='task'&&!i.done&&i.date&&i.date<TD();let when='';
if(i.type==='event'){const sp=i.allDay?'Dia inteiro':(i.start+(i.end?'–'+i.end:''));when=sp+(i.end&&i.start&&i.end<=i.start?' (termina no dia seguinte)':'')}else when=(i.date?fd(i.date):'Sem data')+(i.start?' '+i.start:'');
return`<div class="row ${i.done?'done':''}">${i.type==='task'?`<button class="chk" role="checkbox" aria-checked="${!!i.done}" aria-label="Concluir ${esc(i.title)}" data-a="tog" data-id="${i.id}">${i.done?'✓':''}</button>`:`<span class="bar" style="background:${ccol(i.cat)}"></span>`}
<button class="grow" data-a="edit" data-id="${i.id}"><div class="t">${esc(i.title)}</div><div class="mut">${when} · ${esc(cname(i.cat))}${i.rec&&i.rec!=='none'?' · repete':''}${i.remind!=null&&i.remind!==''?' · 🔔 '+REM[i.remind]:''}</div>
${late?'<span class="badge late">Atrasada</span>':''}${cf&&cf.has(i.id)?'<span class="badge">Conflito de horário</span>':''}${i.prio==='alta'?'<span class="badge">Prioridade alta</span>':''}</button></div>`}
const list=(a,ds,msg,cta)=>a.length?a.map(i=>row(i,ds,conflicts(a))).join(''):`<div class="empty">${msg}<br><br>${cta?`<button class="btn" data-a="new" data-t="${cta}">${cta==='task'?'Criar tarefa':'Criar evento'}</button>`:''}</div>`;
const chipsCat=()=>`<div class="chips" role="group" aria-label="Filtrar por categoria"><button class="chip" aria-pressed="${!V.cat}" data-a="fc" data-id="">Todas</button>${S.cats.map(c=>`<button class="chip" aria-pressed="${V.cat===c.id}" data-a="fc" data-id="${c.id}">${c.icon} ${esc(c.name)}</button>`).join('')}</div>`;
const tasks=()=>S.items.filter(i=>i.type==='task');
const open=()=>tasks().filter(i=>!i.done);
function home(){const t=TD(),tt=tasks().filter(i=>i.date===t),dn=tt.filter(i=>i.done).length,p=tt.length?Math.round(dn/tt.length*100):0,late=open().filter(i=>i.date&&i.date<t);
const ev=[];for(let n=0;n<14&&ev.length<4;n++){const d=addD(t,n);onDay(d).filter(i=>i.type==='event').forEach(i=>ev.length<4&&ev.push([d,i]))}
const h=new Date().getHours(),g=h<12?'Bom dia':h<18?'Boa tarde':'Boa noite';
return`<div class="top"><div><div class="mut">${WD[(new Date().getDay()+6)%7]}, ${fd(t)}</div><h1>${g}!</h1></div><button class="avatar" data-a="nav" data-v="profile" aria-label="Perfil e configurações">⚙</button></div>
<div class="card hero"><div class="ring" style="--p:${p}" role="img" aria-label="${p}% das tarefas de hoje concluídas"><span>${p}%</span></div><div><b>Progresso de hoje</b><div>${tt.length?dn+' de '+tt.length+' tarefas concluídas':'Nenhuma tarefa prevista para hoje'}</div></div></div>
${late.length?`<button class="card" style="width:100%;text-align:left;background:#FFB394;color:#222" data-a="nav" data-v="tasks" data-tab="atrasadas"><b>${late.length} ${late.length>1?'tarefas atrasadas':'tarefa atrasada'}</b><br>Toque para rever e reagendar</button>`:''}
<h2>Próximos eventos</h2>${ev.length?ev.map(([d,i])=>`<div class="mut" style="margin:8px 4px 2px">${d===t?'Hoje':fd(d)}</div>`+row(i,d)).join(''):`<div class="empty">Nenhum evento nos próximos 14 dias.<br><br><button class="btn" data-a="new" data-t="event">Criar evento</button></div>`}
<h2>Atalhos</h2><div class="chips" style="flex-wrap:wrap"><button class="chip" data-a="new" data-t="task">+ Tarefa</button><button class="chip" data-a="new" data-t="event">+ Evento</button><button class="chip" data-a="nav" data-v="areas">Minhas áreas</button></div>`}
function agenda(){const y=V.m.getFullYear(),m=V.m.getMonth(),off=(new Date(y,m,1).getDay()+6)%7,n=new Date(y,m+1,0).getDate();let c=WD.map(w=>`<div class="h">${w}</div>`).join('')+'<div></div>'.repeat(off);
for(let d=1;d<=n;d++){const ds=y+'-'+pad(m+1)+'-'+pad(d),has=onDay(ds,V.cat).length;c+=`<button class="d ${ds===TD()?'today':''}" aria-pressed="${ds===V.sel}" aria-label="${d} de ${MN[m]}${has?', '+has+' itens':''}" data-a="day" data-d="${ds}">${d}${has?'<i></i>':''}</button>`}
const a=onDay(V.sel,V.cat);
return`<div class="top"><h1>Agenda</h1></div>${chipsCat()}<div class="card"><div class="top" style="align-items:center;margin-bottom:8px"><button class="chip" data-a="mo" data-n="-1" aria-label="Mês anterior">‹</button><b>${MN[m]} de ${y}</b><button class="chip" data-a="mo" data-n="1" aria-label="Próximo mês">›</button></div><div class="cal">${c}</div></div>
<h2>${V.sel===TD()?'Hoje':fd(V.sel)}</h2>${list(a,V.sel,'Nada marcado para este dia.','event')}`}
function tasksV(){const t=TD(),T=V.cat?tasks().filter(i=>i.cat===V.cat):tasks(),o=T.filter(i=>!i.done);
const F={inbox:o.filter(i=>!i.date),hoje:o.filter(i=>i.date===t),proximas:o.filter(i=>i.date>t),atrasadas:o.filter(i=>i.date&&i.date<t),concluidas:T.filter(i=>i.done)};
const L={inbox:'Caixa de entrada',hoje:'Hoje',proximas:'Próximas',atrasadas:'Atrasadas',concluidas:'Concluídas'};
const M={inbox:'Sem tarefas soltas. Tudo com data!',hoje:'Nada previsto para hoje.',proximas:'Nenhuma tarefa futura.',atrasadas:'Nenhuma tarefa atrasada.',concluidas:'Nenhuma tarefa concluída ainda.'};
return`<h1>Tarefas</h1>${chipsCat()}<div class="chips" role="tablist">${Object.keys(L).map(k=>`<button class="chip" role="tab" aria-selected="${V.tab===k}" data-a="tab" data-k="${k}">${L[k]} (${F[k].length})</button>`).join('')}</div>${list(F[V.tab].sort((a,b)=>(a.date||'9')<(b.date||'9')?-1:1),null,M[V.tab],V.tab==='concluidas'?'':'task')}`}
function areas(){if(V.area&&cat(V.area))return areaD(cat(V.area));
return`<div class="top"><h1>Áreas</h1><button class="btn" data-a="catnew">+ Nova</button></div>${S.cats.length?S.cats.map(c=>{const it=S.items.filter(i=>i.cat===c.id);return`<button class="card" style="width:100%;text-align:left;background:${c.color};color:#222;display:block" data-a="area" data-id="${c.id}"><div style="font-size:28px">${c.icon}</div><b style="font-size:19px">${esc(c.name)}</b><div>${it.filter(i=>i.type==='event').length} eventos · ${it.filter(i=>i.type==='task'&&!i.done).length} tarefas abertas</div></button>`}).join(''):'<div class="empty">Você ainda não tem áreas. Crie a primeira.</div>'}`}
function areaD(c){const t=TD(),it=S.items.filter(i=>i.cat===c.id),evs=[];for(let n=0;n<60&&evs.length<6;n++){const d=addD(t,n);onDay(d,c.id).filter(i=>i.type==='event').forEach(i=>evs.push(row(i,d)))}
return`<button class="chip" data-a="area" data-id="">‹ Áreas</button><div class="top"><h1>${c.icon} ${esc(c.name)}</h1><button class="btn alt" data-a="catedit" data-id="${c.id}">Editar</button></div>${c.desc?`<p class="mut">${esc(c.desc)}</p>`:''}
<h2>Próximos eventos</h2>${evs.join('')||'<div class="empty">Nenhum evento próximo.</div>'}<h2>Tarefas abertas</h2>${it.filter(i=>i.type==='task'&&!i.done).map(i=>row(i)).join('')||'<div class="empty">Nenhuma tarefa aberta.</div>'}<h2>Histórico</h2>${it.filter(i=>i.done).map(i=>row(i)).join('')||'<div class="empty">Sem itens concluídos.</div>'}`}
function profile(){return`<button class="chip" data-a="nav" data-v="home">‹ Início</button><h1>Configurações</h1>
<div class="card"><b>Tema</b><div class="chips">${[['auto','Sistema'],['light','Claro'],['dark','Escuro']].map(([k,l])=>`<button class="chip" aria-pressed="${S.theme===k}" data-a="theme" data-k="${k}">${l}</button>`).join('')}</div></div>
<div class="card"><b>Notificações</b><div class="note">Esta versão web guarda o aviso de cada item, mas não dispara notificações nativas nem alarmes. Isso depende do app mobile (Expo) e de teste em aparelho real.</div></div>
<div class="card"><b>Dados</b><p class="mut">Tudo fica salvo neste navegador. Sincronização, exportação ICS, anexos, notas e hábitos ainda não existem nesta versão.</p><div class="chips" style="flex-wrap:wrap">${S.items.some(i=>i.demo)?'<button class="btn alt" data-a="rmdemo">Remover dados de exemplo</button>':''}<button class="btn warn" data-a="wipe">Apagar tudo</button></div></div>`}
function nav(){const N=[['home','Início','⌂'],['agenda','Agenda','▦'],['new','+'],['tasks','Tarefas','✓'],['areas','Áreas','◍']];
$('#nav').innerHTML=N.map(n=>n[0]==='new'?`<button class="plus" data-a="new" aria-label="Criar novo item">+</button>`:`<button data-a="nav" data-v="${n[0]}" ${S.view===n[0]?'aria-current="page"':''}><span aria-hidden="true" style="font-size:20px">${n[2]}</span>${n[1]}</button>`).join('')}
function render(){const r=document.documentElement;S.theme==='auto'?r.removeAttribute('data-theme'):r.setAttribute('data-theme',S.theme);$('#app').innerHTML=({home,agenda,tasks:tasksV,areas,profile}[S.view])();nav();save()}
function sheet(h){const s=$('#sheet');s.innerHTML=`<div class="panel">${h}</div>`;s.classList.add('on');const f=s.querySelector('input,button');f&&f.focus()}
const close=()=>{$('#sheet').classList.remove('on');$('#sheet').innerHTML=''};
function sure(msg,fn){sheet(`<h2 style="margin-top:0">${msg}</h2><div class="two"><button class="btn alt" data-a="close">Cancelar</button><button class="btn warn" id="yes">Confirmar</button></div>`);$('#yes').onclick=()=>{close();fn();render()}}
function toast(msg,undo){const t=$('#toast');t.innerHTML=`<div class="toast" role="status">${msg}${undo?'<button id="un">Desfazer</button>':''}</div>`;if(undo)$('#un').onclick=()=>{undo();t.innerHTML='';render()};clearTimeout(toast.h);toast.h=setTimeout(()=>t.innerHTML='',4500)}
const catOpts=sel=>`<option value="">Sem categoria</option>`+S.cats.map(c=>`<option value="${c.id}" ${c.id===sel?'selected':''}>${c.icon} ${esc(c.name)}</option>`).join('');
function form(it,type){const e=!!it.id,ev=type==='event';
sheet(`<h2 style="margin-top:0">${e?'Editar':'Novo'} ${ev?'evento':'tarefa'}</h2>
${e?'':`<div class="chips"><button class="chip" aria-pressed="${!ev}" data-a="new" data-t="task">Tarefa</button><button class="chip" aria-pressed="${ev}" data-a="new" data-t="event">Evento</button><button class="chip" disabled style="opacity:.55" title="Em breve">Lembrete (em breve)</button><button class="chip" disabled style="opacity:.55">Nota (em breve)</button><button class="chip" disabled style="opacity:.55">Hábito (em breve)</button></div>`}
<label for="f-t">Título</label><input type="text" id="f-t" value="${esc(it.title)}" maxlength="120"><div id="err" class="mut" role="alert" style="color:#b3261e"></div>
<label for="f-c">Categoria</label><select id="f-c">${catOpts(it.cat)}</select>
<div class="two"><div><label for="f-d">Data${ev?'':' (opcional)'}</label><input type="date" id="f-d" value="${it.date||''}"></div><div><label for="f-p">${ev?'Repetição':'Prioridade'}</label>${ev?`<select id="f-r">${[['none','Não repete'],['daily','Todo dia'],['weekly','Toda semana'],['monthly','Todo mês']].map(([k,l])=>`<option value="${k}" ${it.rec===k?'selected':''}>${l}</option>`).join('')}</select>`:`<select id="f-p">${['baixa','média','alta'].map(k=>`<option ${it.prio===k?'selected':''}>${k}</option>`).join('')}</select>`}</div></div>
${ev?`<label><input type="checkbox" id="f-ad" ${it.allDay?'checked':''}> Dia inteiro</label>`:''}
<div class="two"><div><label for="f-s">${ev?'Início':'Horário (opcional)'}</label><input type="time" id="f-s" value="${it.start||''}"></div>${ev?`<div><label for="f-e">Fim</label><input type="time" id="f-e" value="${it.end||''}"></div>`:'<div></div>'}</div>
<label for="f-m">Aviso (guardado, ainda não dispara)</label><select id="f-m"><option value="">Sem aviso</option>${Object.entries(REM).map(([k,l])=>`<option value="${k}" ${String(it.remind)===k?'selected':''}>${l}</option>`).join('')}</select>
<div class="two" style="margin-top:18px"><button class="btn alt" data-a="close">Cancelar</button><button class="btn" id="ok">Salvar</button></div>
${e?`<div class="two" style="margin-top:10px"><button class="btn alt" id="dup">Duplicar</button><button class="btn warn" id="rm">Excluir</button></div>`:''}`);
$('#ok').onclick=()=>{const t=$('#f-t').value.trim();if(!t){$('#err').textContent='Digite um título para salvar.';return}
const o={...it,type,title:t,cat:$('#f-c').value,date:$('#f-d').value,start:$('#f-s').value,remind:$('#f-m').value===''?null:+$('#f-m').value};
if(ev){if(!o.date){$('#err').textContent='Eventos precisam de uma data.';return}o.end=$('#f-e').value;o.rec=$('#f-r').value;o.allDay=$('#f-ad').checked?1:0}else{o.prio=$('#f-p').value;o.done=it.done||0}
if(!e){o.id=uid();S.items.push(o)}else S.items=S.items.map(x=>x.id===o.id?o:x);
if(ev&&o.date)V.sel=o.date,V.m=dt(o.date);close();render();toast('Salvo')};
if(e){$('#dup').onclick=()=>{S.items.push({...it,id:uid(),demo:0,title:it.title+' (cópia)'});close();render();toast('Item duplicado')};
$('#rm').onclick=()=>sure('Excluir “'+esc(it.title)+'”? Isso não pode ser desfeito.',()=>{S.items=S.items.filter(x=>x.id!==it.id)})}}
function catForm(c){const e=!!c.id;let col=c.color||COL[0],ic=c.icon||ICO[0];
sheet(`<h2 style="margin-top:0">${e?'Editar':'Nova'} área</h2><label for="k-n">Nome</label><input type="text" id="k-n" value="${esc(c.name)}" maxlength="40"><div id="err" role="alert" style="color:#b3261e"></div>
<label for="k-d">Descrição (opcional)</label><input type="text" id="k-d" value="${esc(c.desc)}"><label>Cor</label><div class="sw" id="sw">${COL.map(x=>`<button style="background:${x}" data-c="${x}" aria-label="Cor ${x}" aria-pressed="${x===col}"></button>`).join('')}</div>
<label>Ícone</label><div class="sw" id="ic">${ICO.map(x=>`<button class="chip" data-i="${x}" aria-pressed="${x===ic}">${x}</button>`).join('')}</div>
<div class="two" style="margin-top:18px"><button class="btn alt" data-a="close">Cancelar</button><button class="btn" id="ok">Salvar</button></div>${e?'<button class="btn warn" id="rm" style="margin-top:10px;width:100%">Excluir área</button>':''}`);
$('#sw').onclick=x=>{const b=x.target.closest('[data-c]');if(!b)return;col=b.dataset.c;$('#sw').querySelectorAll('button').forEach(y=>y.setAttribute('aria-pressed',y===b))};
$('#ic').onclick=x=>{const b=x.target.closest('[data-i]');if(!b)return;ic=b.dataset.i;$('#ic').querySelectorAll('button').forEach(y=>y.setAttribute('aria-pressed',y===b))};
$('#ok').onclick=()=>{const n=$('#k-n').value.trim();if(!n){$('#err').textContent='Digite um nome para a área.';return}const o={...c,name:n,desc:$('#k-d').value,color:col,icon:ic};
if(e)S.cats=S.cats.map(x=>x.id===o.id?o:x);else{o.id='c'+uid();S.cats.push(o)}close();render();toast('Área salva')};
if(e)$('#rm').onclick=()=>sure('Excluir a área “'+esc(c.name)+'”? Os itens continuam salvos, sem categoria.',()=>{S.items.forEach(i=>{if(i.cat===c.id)i.cat=''});S.cats=S.cats.filter(x=>x.id!==c.id);V.area=null})}
document.addEventListener('click',e=>{if(e.target.id==='sheet'){close();return}const b=e.target.closest('[data-a]');if(!b)return;const a=b.dataset.a,d=b.dataset;
if(a==='close')close();
else if(a==='nav'){S.view=d.v;V.area=null;if(d.tab)V.tab=d.tab;render()}
else if(a==='new')form({title:'',cat:V.cat||'',date:S.view==='agenda'?V.sel:(d.t==='event'||!d.t?TD():''),rec:'none',prio:'média',remind:null},d.t||(S.view==='agenda'?'event':'task'));
else if(a==='edit'){const i=S.items.find(x=>x.id===d.id);form(i,i.type)}
else if(a==='tog'){const i=S.items.find(x=>x.id===d.id);i.done=i.done?0:1;render();toast(i.done?'Tarefa concluída':'Conclusão desfeita',()=>{i.done=i.done?0:1})}
else if(a==='day'){V.sel=d.d;render()}
else if(a==='mo'){V.m=new Date(V.m.getFullYear(),V.m.getMonth()+ +d.n,1);render()}
else if(a==='fc'){V.cat=d.id;render()}
else if(a==='tab'){V.tab=d.k;render()}
else if(a==='area'){V.area=d.id||null;render()}
else if(a==='catnew')catForm({name:'',desc:''});
else if(a==='catedit')catForm(cat(d.id));
else if(a==='theme'){S.theme=d.k;render()}
else if(a==='rmdemo')sure('Remover os dados de exemplo?',()=>{S.items=S.items.filter(i=>!i.demo)});
else if(a==='wipe')sure('Apagar todos os dados deste app?',()=>{S={view:'home',theme:S.theme,cats:[],items:[]}})});
document.addEventListener('keydown',e=>{if(e.key==='Escape')close()});
load();render();
</script>
</body>
</html>