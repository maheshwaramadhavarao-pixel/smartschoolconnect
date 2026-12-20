<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>SmartSchoolConnect</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f4f6fb;--card:#fff;--tx:#1b2333;--mu:#5d6b82;--pr:#2f5bea;--prt:#fff;--bd:#dde3ef;--ok:#14804a;--bad:#c62828;--warn:#b26a00;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#10141f;--card:#1a2030;--tx:#e8ecf6;--mu:#9aa6bf;--pr:#6c8cff;--prt:#0b1020;--bd:#2c3550;--ok:#4cc58a;--bad:#ff7b7b;--warn:#f0b24a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#10141f;--card:#1a2030;--tx:#e8ecf6;--mu:#9aa6bf;--pr:#6c8cff;--prt:#0b1020;--bd:#2c3550;--ok:#4cc58a;--bad:#ff7b7b;--warn:#f0b24a;color-scheme:dark}
*{box-sizing:border-box}html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--tx);font:15px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
header{background:var(--card);border-bottom:1px solid var(--bd);padding:10px 16px;display:flex;gap:12px;align-items:center;flex-wrap:wrap;position:sticky;top:env(safe-area-inset-top,0px);z-index:5}
header b{font-size:17px;color:var(--pr)}header .sp{flex:1}
nav{display:flex;gap:4px;overflow-x:auto;padding:8px 16px;background:var(--card);border-bottom:1px solid var(--bd)}
nav button{background:none;border:0;padding:8px 14px;border-radius:8px;color:var(--mu);font:inherit;cursor:pointer;white-space:nowrap}
nav button.on{background:var(--pr);color:var(--prt)}
main{max-width:1000px;margin:0 auto;padding:16px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:16px;margin-bottom:16px}
h2{margin:0 0 12px;font-size:19px}h3{margin:0 0 10px;font-size:16px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px}
.stat{background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:14px}.stat b{display:block;font-size:26px}.stat span{color:var(--mu);font-size:13px}
input,select{font:inherit;padding:9px 10px;border:1px solid var(--bd);border-radius:8px;background:var(--bg);color:var(--tx);min-width:0}
input:focus,select:focus,button:focus-visible{outline:2px solid var(--pr);outline-offset:1px}
label{display:flex;flex-direction:column;gap:4px;font-size:13px;color:var(--mu)}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:end;margin-bottom:12px}.row>*{flex:1 1 140px}.row>button{flex:0 0 auto}
button.b{background:var(--pr);color:var(--prt);border:0;padding:9px 16px;border-radius:8px;font:inherit;cursor:pointer}
button.g{background:none;color:var(--tx);border:1px solid var(--bd);padding:7px 12px;border-radius:8px;font:inherit;cursor:pointer}
button.d{color:var(--bad)}
.tw{overflow-x:auto}table{width:100%;border-collapse:collapse;min-width:520px}
th,td{text-align:left;padding:9px 8px;border-bottom:1px solid var(--bd);vertical-align:middle}th{font-size:12px;color:var(--mu);text-transform:uppercase}
.pill{padding:2px 9px;border-radius:99px;font-size:12px;border:1px solid currentColor}.ok{color:var(--ok)}.bad{color:var(--bad)}.warn{color:var(--warn)}
.seg{display:flex;gap:4px}.seg button{padding:6px 12px;border:1px solid var(--bd);background:none;color:var(--tx);border-radius:8px;cursor:pointer;font:inherit}
.seg .P.on{background:var(--ok);color:#fff}.seg .A.on{background:var(--bad);color:#fff}.seg .L.on{background:var(--warn);color:#fff}
.login{max-width:380px;margin:8vh auto}.mu{color:var(--mu);font-size:13px}.err{color:var(--bad);min-height:20px}
#toast{position:fixed;left:50%;bottom:calc(20px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);background:var(--tx);color:var(--bg);padding:10px 16px;border-radius:8px;opacity:0;transition:opacity .2s;pointer-events:none}
#toast.on{opacity:1}
</style>
</head>
<body>
<div id="app"></div><div id="toast" role="status"></div>
<script>
const K='ssc_db_v2',SS='ssc_sess',PASS=40,IDLE=15*60000;
let db,user=null,tab='dash',fails=0,lock=0,idle=0;
const today=()=>new Date().toISOString().slice(0,10);
let st={date:today(),cls:'',exam:'',edit:null};
const $=s=>document.querySelector(s),app=$('#app');
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const uid=()=>Math.random().toString(36).slice(2,10);
const save=()=>{try{localStorage.setItem(K,JSON.stringify(db))}catch(e){toast('Could not save data')}};
function toast(t){const e=$('#toast');e.textContent=t;e.classList.add('on');clearTimeout(toast.t);toast.t=setTimeout(()=>e.classList.remove('on'),2200)}
async function hash(p,salt){const e=new TextEncoder(),k=await crypto.subtle.importKey('raw',e.encode(p),'PBKDF2',false,['deriveBits']);const b=await crypto.subtle.deriveBits({name:'PBKDF2',salt:e.encode(salt),iterations:100000,hash:'SHA-256'},k,256);return[...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('')}
async function mkUser(id,name,pw,role,sid){const salt=uid()+uid();return{id,name,role,sid,salt,hash:await hash(pw,salt)}}
async function init(){
 try{db=JSON.parse(localStorage.getItem(K))}catch(e){}
 if(!db){db={students:[],att:{},marks:[],users:[await mkUser('owner','School Owner','SSCdemo2026!','owner'),await mkUser('teacher1','Teacher One','TeacherDemo1!','teacher')]};save()}
 if(!db.parentSeeded){db.parentSeeded=1;if(!db.users.some(u=>u.id==='parent1')){let s=db.students[0];if(!s){s={id:uid(),name:'Demo Student',cls:'8-A',roll:'1',par:'Demo Parent',ph:''};db.students.push(s);db.marks.push({id:uid(),sid:s.id,exam:'Term 1',subject:'Maths',score:72,max:100},{id:uid(),sid:s.id,exam:'Term 1',subject:'Science',score:35,max:100});[0,1,2,3].forEach(i=>db.att[new Date(Date.now()-i*864e5).toISOString().slice(0,10)+'|'+s.id]=i==2?'A':'P')}db.users.push(await mkUser('parent1','Demo Parent','ParentDemo1!','parent',s.id))}save()}
 try{const s=sessionStorage.getItem(SS);if(s)user=db.users.find(u=>u.id===s)||null}catch(e){}
 render()}
const classes=()=>[...new Set(db.students.map(s=>s.cls).filter(Boolean))].sort();
const stu=id=>db.students.find(s=>s.id===id);
const own=()=>user.role==='owner';
function stats(s){const m=db.marks.filter(x=>x.sid===s.id);const avg=m.length?m.reduce((a,x)=>a+x.score/x.max*100,0)/m.length:null;
 const ks=Object.keys(db.att).filter(k=>k.endsWith('|'+s.id));const pr=ks.filter(k=>db.att[k]!=='A').length;
 return{avg,att:ks.length?pr/ks.length*100:null,n:m.length}}
const pc=v=>v==null?'–':v.toFixed(1)+'%';
function csv(name,rows){const q=v=>{v=String(v??'');if(/^[=+\-@]/.test(v))v="'"+v;return'"'+v.replace(/"/g,'""')+'"'};
 const b=new Blob(['\ufeff'+rows.map(r=>r.map(q).join(',')).join('\n')],{type:'text/csv'});dl(b,name)}
function dl(b,n){const a=document.createElement('a');a.href=URL.createObjectURL(b);a.download=n;document.body.appendChild(a);a.click();a.remove()}
function render(){
 if(!user){app.innerHTML=`<div class="card login"><h2>SmartSchoolConnect</h2><p class="mu">Sign in to manage your school.</p>
 <div class="row"><label>User ID<input id="lu" autocomplete="username"></label></div>
 <div class="row"><label>Password<input id="lp" type="password" autocomplete="current-password"></label></div>
 <div class="err" id="le"></div><button class="b" data-a="login" style="width:100%">Sign in</button>
 <p class="mu" style="margin-top:14px">Demo: owner / SSCdemo2026! · teacher1 / TeacherDemo1! · parent1 / ParentDemo1!<br>Prototype only: do not enter real student data.</p></div>`;return}
 if(user.role==='parent')tab='me';else if(tab==='me')tab='dash';const T=user.role==='parent'?[['me','My child']]:[['dash','Dashboard'],['stu','Students'],['att','Attendance'],['mk','Marks'],['rep','Reports']];if(own())T.push(['adm','Admin']);
 app.innerHTML=`<header><b>🎓 SmartSchoolConnect</b><span class="sp"></span><span class="mu">${esc(user.name)} · ${user.role}</span><button class="g" data-a="out">Sign out</button></header>
 <nav>${T.map(t=>`<button class="${tab===t[0]?'on':''}" data-a="tab" data-id="${t[0]}">${t[1]}</button>`).join('')}</nav><main>${V[tab]()}</main>`}
const clsOpts=(sel,all)=>(all?`<option value="">All classes</option>`:'')+classes().map(c=>`<option ${c===sel?'selected':''}>${esc(c)}</option>`).join('');
const V={
me(){const s=stu(user.sid);if(!s)return'<div class="card">No student is linked to this account.</div>';
 const r=stats(s),ks=Object.keys(db.att).filter(k=>k.endsWith('|'+s.id)).sort().reverse().slice(0,30),M=db.marks.filter(m=>m.sid===s.id),lb={P:'Present',L:'Late',A:'Absent'},cl={P:'ok',L:'warn',A:'bad'};
 return`<h2>${esc(s.name)}</h2><p class="mu">Class ${esc(s.cls)} · Roll ${esc(s.roll)}</p><div class="grid"><div class="stat"><b>${pc(r.avg)}</b><span>Average marks</span></div><div class="stat"><b>${r.avg==null?'–':r.avg>=PASS?'Pass':'Fail'}</b><span>Result</span></div><div class="stat"><b>${pc(r.att)}</b><span>Attendance</span></div></div>
 <div class="card" style="margin-top:16px"><h3>Marks</h3><div class="tw"><table><tr><th>Exam</th><th>Subject</th><th>Score</th></tr>${M.map(m=>`<tr><td>${esc(m.exam)}</td><td>${esc(m.subject)}</td><td>${m.score}/${m.max} <span class="pill ${m.score/m.max*100>=PASS?'ok':'bad'}">${m.score/m.max*100>=PASS?'Pass':'Fail'}</span></td></tr>`).join('')||'<tr><td colspan="3" class="mu">No marks yet.</td></tr>'}</table></div></div>
 <div class="card"><h3>Recent attendance</h3><div class="tw"><table><tr><th>Date</th><th>Status</th></tr>${ks.map(k=>`<tr><td>${esc(k.split('|')[0])}</td><td><span class="pill ${cl[db.att[k]]}">${lb[db.att[k]]}</span></td></tr>`).join('')||'<tr><td colspan="2" class="mu">No attendance recorded yet.</td></tr>'}</table></div></div>`},
dash(){const d=today(),ks=Object.keys(db.att).filter(k=>k.startsWith(d+'|')),p=ks.filter(k=>db.att[k]!=='A').length;
 const all=db.students.map(stats).filter(x=>x.avg!=null),av=all.length?all.reduce((a,x)=>a+x.avg,0)/all.length:null;
 return`<h2>Dashboard</h2><div class="grid"><div class="stat"><b>${db.students.length}</b><span>Students</span></div><div class="stat"><b>${ks.length?(p/ks.length*100).toFixed(0)+'%':'–'}</b><span>Attendance today</span></div><div class="stat"><b>${pc(av)}</b><span>Average marks</span></div><div class="stat"><b>${db.users.filter(u=>u.role!=='parent').length}</b><span>Staff accounts</span></div></div>
 ${db.students.length?'':'<div class="card" style="margin-top:16px">No students yet. Open <b>Students</b> to add your first record.</div>'}`},
stu(){const e=db.students.find(s=>s.id===st.edit)||{};
 return`<h2>Students</h2><div class="card"><h3>${e.id?'Edit student':'Add student'}</h3><div class="row">
 <label>Name<input id="f_name" value="${esc(e.name)}"></label><label>Class<input id="f_cls" value="${esc(e.cls)}" placeholder="e.g. 8-A"></label><label>Roll no.<input id="f_roll" value="${esc(e.roll)}"></label>
 <label>Parent name<input id="f_par" value="${esc(e.par)}"></label><label>Parent phone<input id="f_ph" inputmode="tel" value="${esc(e.ph)}"></label>
 <button class="b" data-a="sstu">${e.id?'Update':'Add'}</button>${e.id?'<button class="g" data-a="cstu">Cancel</button>':''}</div></div>
 <div class="card"><div class="row"><label>Search<input id="q" placeholder="Name or roll no."></label><label>Class<select data-f="cls">${clsOpts(st.cls,1)}</select></label></div>
 <div class="tw"><table><tr><th>Roll</th><th>Name</th><th>Class</th><th>Parent</th><th></th></tr>
 ${db.students.filter(s=>!st.cls||s.cls===st.cls).sort((a,b)=>(a.cls+a.roll).localeCompare(b.cls+b.roll,0,{numeric:true})).map(s=>`<tr data-q="${esc((s.name+' '+s.roll).toLowerCase())}"><td>${esc(s.roll)}</td><td>${esc(s.name)}</td><td>${esc(s.cls)}</td><td>${esc(s.par)} <span class="mu">${esc(s.ph)}</span></td><td><button class="g" data-a="estu" data-id="${s.id}">Edit</button> ${own()?`<button class="g d" data-a="dstu" data-id="${s.id}">Delete</button>`:''}</td></tr>`).join('')||'<tr><td colspan="5" class="mu">No students.</td></tr>'}</table></div></div>`},
att(){const L=db.students.filter(s=>!st.cls||s.cls===st.cls);
 return`<h2>Attendance</h2><div class="card"><div class="row"><label>Date<input type="date" data-f="date" value="${st.date}" max="${today()}"></label><label>Class<select data-f="cls">${clsOpts(st.cls,1)}</select></label>
 <button class="g" data-a="allp">Mark all present</button></div><div class="tw"><table><tr><th>Student</th><th>Status</th></tr>
 ${L.map(s=>{const v=db.att[st.date+'|'+s.id];return`<tr><td>${esc(s.name)} <span class="mu">${esc(s.cls)}</span></td><td><div class="seg">${[['P','Present'],['L','Late'],['A','Absent']].map(o=>`<button class="${o[0]} ${v===o[0]?'on':''}" data-a="mark" data-id="${s.id}" data-v="${o[0]}">${o[1]}</button>`).join('')}</div></td></tr>`}).join('')||'<tr><td colspan="2" class="mu">No students.</td></tr>'}</table></div></div>`},
mk(){const M=db.marks.filter(m=>(!st.exam||m.exam===st.exam)&&stu(m.sid)),ex=[...new Set(db.marks.map(m=>m.exam))];
 return`<h2>Exam marks</h2><div class="card"><div class="row"><label>Student<select id="m_s">${db.students.map(s=>`<option value="${s.id}">${esc(s.name)} (${esc(s.cls)})</option>`).join('')}</select></label>
 <label>Exam<input id="m_e" list="exl" placeholder="Term 1"></label><datalist id="exl">${ex.map(e=>`<option value="${esc(e)}">`).join('')}</datalist><label>Subject<input id="m_sub"></label>
 <label>Marks<input id="m_sc" type="number" min="0" step="any"></label><label>Out of<input id="m_mx" type="number" min="1" value="100"></label><button class="b" data-a="smk">Add</button></div></div>
 <div class="card"><div class="row"><label>Filter exam<select data-f="exam"><option value="">All</option>${ex.map(e=>`<option ${e===st.exam?'selected':''}>${esc(e)}</option>`).join('')}</select></label></div><div class="tw"><table><tr><th>Student</th><th>Exam</th><th>Subject</th><th>Score</th><th></th></tr>
 ${M.map(m=>`<tr><td>${esc(stu(m.sid).name)}</td><td>${esc(m.exam)}</td><td>${esc(m.subject)}</td><td>${m.score}/${m.max} <span class="pill ${m.score/m.max*100>=PASS?'ok':'bad'}">${m.score/m.max*100>=PASS?'Pass':'Fail'}</span></td><td><button class="g d" data-a="dmk" data-id="${m.id}">Delete</button></td></tr>`).join('')||'<tr><td colspan="5" class="mu">No marks yet.</td></tr>'}</table></div></div>`},
rep(){const L=db.students.filter(s=>!st.cls||s.cls===st.cls).map(s=>({s,...stats(s)}));
 return`<h2>Reports</h2><div class="card"><div class="row"><label>Class<select data-f="cls">${clsOpts(st.cls,1)}</select></label><button class="b" data-a="xrep">Export CSV</button></div>
 <p class="mu">Pass mark: ${PASS}% average. Late counts as present for attendance.</p><div class="tw"><table><tr><th>Student</th><th>Class</th><th>Average</th><th>Result</th><th>Attendance</th></tr>
 ${L.map(r=>`<tr><td>${esc(r.s.name)}</td><td>${esc(r.s.cls)}</td><td>${pc(r.avg)}</td><td>${r.avg==null?'–':`<span class="pill ${r.avg>=PASS?'ok':'bad'}">${r.avg>=PASS?'Pass':'Fail'}</span>`}</td><td class="${r.att!=null&&r.att<75?'bad':''}">${pc(r.att)}</td></tr>`).join('')||'<tr><td colspan="5" class="mu">No data.</td></tr>'}</table></div></div>`},
adm(){return`<h2>Admin</h2><div class="card"><h3>Add teacher account</h3><div class="row"><label>User ID<input id="t_id"></label><label>Name<input id="t_n"></label><label>Password (8+ chars)<input id="t_p" type="password" autocomplete="new-password"></label><button class="b" data-a="atch">Add</button></div></div>
 <div class="card"><h3>Add parent account</h3><div class="row"><label>Student<select id="p_s">${db.students.map(s=>`<option value="${s.id}">${esc(s.name)} (${esc(s.cls)})</option>`).join('')}</select></label><label>User ID<input id="p_id"></label><label>Password (8+ chars)<input id="p_p" type="password" autocomplete="new-password"></label><button class="b" data-a="apar">Add</button></div><p class="mu">A parent can see only the one student linked to their account.</p></div>
 <div class="card"><h3>Accounts</h3><div class="tw"><table><tr><th>ID</th><th>Name</th><th>Role</th><th></th></tr>${db.users.map(u=>`<tr><td>${esc(u.id)}</td><td>${esc(u.name)}</td><td>${u.role}${u.sid&&stu(u.sid)?' of '+esc(stu(u.sid).name):''}</td><td>${u.role==='owner'?'':`<button class="g" data-a="rpw" data-id="${u.id}">Reset password</button> <button class="g d" data-a="dusr" data-id="${u.id}">Remove</button>`}</td></tr>`).join('')}</table></div></div>
 <div class="card"><h3>Backup</h3><p class="mu">Data lives only in this browser. Download a backup regularly.</p><div class="row"><button class="g" data-a="bk">Download backup (JSON)</button><label>Restore<input type="file" accept=".json" data-f="restore"></label></div></div>`}};
const val=id=>($('#'+id)||{}).value?.trim()||'';
const A={
async login(){if(Date.now()<lock){$('#le').textContent='Too many attempts. Wait '+Math.ceil((lock-Date.now())/1000)+'s.';return}
 const id=val('lu').toLowerCase(),u=db.users.find(x=>x.id===id),pw=$('#lp').value;
 if(u&&await hash(pw,u.salt)===u.hash){user=u;fails=0;try{sessionStorage.setItem(SS,u.id)}catch(e){}tab='dash';render()}
 else{if(++fails>=5){lock=Date.now()+30000;fails=0}$('#le').textContent='Incorrect ID or password.'}},
out(){user=null;try{sessionStorage.removeItem(SS)}catch(e){}render()},
tab(id){tab=id;st.edit=null;render()},
sstu(){const o={name:val('f_name'),cls:val('f_cls'),roll:val('f_roll'),par:val('f_par'),ph:val('f_ph')};if(!o.name||!o.cls)return toast('Name and class are required');
 if(st.edit)Object.assign(stu(st.edit),o);else db.students.push({id:uid(),...o});st.edit=null;save();render();toast('Saved')},
cstu(){st.edit=null;render()},estu(id){st.edit=id;render();scrollTo(0,0)},
dstu(id){if(!own()||!confirm('Delete this student and all their marks and attendance?'))return;db.students=db.students.filter(s=>s.id!==id);db.marks=db.marks.filter(m=>m.sid!==id);db.users=db.users.filter(u=>u.sid!==id);for(const k in db.att)if(k.endsWith('|'+id))delete db.att[k];save();render()},
mark(id,v){const k=st.date+'|'+id;db.att[k]===v?delete db.att[k]:db.att[k]=v;save();render()},
allp(){db.students.filter(s=>!st.cls||s.cls===st.cls).forEach(s=>db.att[st.date+'|'+s.id]='P');save();render()},
smk(){const sid=val('m_s'),sc=parseFloat(val('m_sc')),mx=parseFloat(val('m_mx'));if(!sid||!val('m_e')||!val('m_sub')||isNaN(sc)||!(mx>0)||sc<0||sc>mx)return toast('Check the exam, subject and marks');
 db.marks.push({id:uid(),sid,exam:val('m_e'),subject:val('m_sub'),score:sc,max:mx});save();render();toast('Marks added')},
dmk(id){db.marks=db.marks.filter(m=>m.id!==id);save();render()},
xrep(){csv('report.csv',[['Name','Class','Roll','Average %','Result','Attendance %'],...db.students.filter(s=>!st.cls||s.cls===st.cls).map(s=>{const r=stats(s);return[s.name,s.cls,s.roll,r.avg==null?'':r.avg.toFixed(1),r.avg==null?'':r.avg>=PASS?'Pass':'Fail',r.att==null?'':r.att.toFixed(1)]})])},
async atch(){const id=val('t_id').toLowerCase(),p=$('#t_p').value;if(!/^[a-z0-9_]{3,20}$/.test(id))return toast('ID: 3–20 letters, numbers or _');if(p.length<8)return toast('Password needs 8+ characters');if(db.users.some(u=>u.id===id))return toast('ID already exists');
 db.users.push(await mkUser(id,val('t_n')||id,p,'teacher'));save();render();toast('Teacher added')},
async apar(){const id=val('p_id').toLowerCase(),p=$('#p_p').value,sid=val('p_s');if(!sid||!stu(sid))return toast('Add a student first');if(!/^[a-z0-9_]{3,20}$/.test(id))return toast('ID: 3–20 letters, numbers or _');if(p.length<8)return toast('Password needs 8+ characters');if(db.users.some(u=>u.id===id))return toast('ID already exists');
 db.users.push(await mkUser(id,'Parent of '+stu(sid).name,p,'parent',sid));save();render();toast('Parent account added')},
async rpw(id){const p=prompt('New password (8+ characters)');if(!p||p.length<8)return;const i=db.users.findIndex(u=>u.id===id);const o=db.users[i];db.users[i]=await mkUser(id,o.name,p,o.role,o.sid);save();toast('Password reset')},
dusr(id){if(confirm('Remove this account?')){db.users=db.users.filter(u=>u.id!==id);save();render()}},
bk(){dl(new Blob([JSON.stringify({...db,users:db.users})],{type:'application/json'}),'ssc-backup-'+today()+'.json')}};
document.addEventListener('click',e=>{const b=e.target.closest('[data-a]');if(!b||!A[b.dataset.a])return;if(user&&user.role==='parent'&&b.dataset.a!=='out')return;
 b.dataset.v?A[b.dataset.a](b.dataset.id,b.dataset.v):A[b.dataset.a](b.dataset.id)});
document.addEventListener('change',e=>{const f=e.target.dataset.f;if(!f)return;
 if(f==='restore'){const r=new FileReader();r.onload=()=>{try{const d=JSON.parse(r.result);if(!Array.isArray(d.students)||!Array.isArray(d.users)||!d.users.some(u=>u.role==='owner'))throw 0;db=d;save();render();toast('Backup restored')}catch(x){toast('Invalid backup file')}};r.readAsText(e.target.files[0]);return}
 st[f]=e.target.value;render()});
document.addEventListener('input',e=>{if(e.target.id!=='q')return;const q=e.target.value.toLowerCase();document.querySelectorAll('tr[data-q]').forEach(r=>r.hidden=!r.dataset.q.includes(q))});
document.addEventListener('keydown',e=>{if(e.key==='Enter'&&(e.target.id==='lp'||e.target.id==='lu'))A.login()});
['click','keydown','touchstart'].forEach(t=>document.addEventListener(t,()=>idle=Date.now(),{passive:true}));
setInterval(()=>{if(user&&idle&&Date.now()-idle>IDLE){A.out();toast('Signed out after inactivity')}},30000);
init();
</script>
</body>
</html>
