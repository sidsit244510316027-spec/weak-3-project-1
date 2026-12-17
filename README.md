<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Task Manager</title>
<meta name="claude:search" content="A task manager and to-do list. Add, edit and delete tasks with due dates, and filter them by status: to do, in progress or done. A simple single-column checklist layout.">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,700&display=swap" rel="stylesheet">
<style>
:root{--ink:#182a4a;--paper:#e9f0ee;--card:#fff;--mark:#ffe45c;--alert:#b3261e;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--ink:#e4ebf7;--paper:#111a2b;--card:#1b2740;--mark:#8a7400;--alert:#ff9d94;color-scheme:dark}}
:root[data-theme="dark"]{--ink:#e4ebf7;--paper:#111a2b;--card:#1b2740;--mark:#8a7400;--alert:#ff9d94;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--paper);color:var(--ink);font-family:'Bricolage Grotesque',system-ui,sans-serif}
main{max-width:40rem;margin:auto;padding:2rem 1rem}
h1{margin:0 0 1rem}h2{font-size:1.15rem;margin:0}
h2,p{overflow-wrap:anywhere}p{white-space:pre-wrap}
form{display:grid;gap:.75rem}
input,textarea,select,button{font:inherit;color:inherit;padding:.5rem .7rem;border:1.5px solid var(--ink);border-radius:4px;background:var(--card);min-width:0}
button{cursor:pointer}button:disabled{opacity:.5}
.main{background:var(--ink);color:var(--paper)}
[aria-pressed="true"]{background:var(--mark)}
:focus-visible{outline:3px solid #2f6fed;outline-offset:2px}
.row{display:flex;flex-wrap:wrap;gap:.5rem;align-items:center}
nav{margin:1.5rem 0 1rem}
ul{list-style:none;padding:0}
li{background:var(--card);padding:1rem;margin-bottom:.5rem;border-left:6px solid var(--ink)}
li.doing{border-color:var(--mark)}li.done h2{text-decoration:line-through;opacity:.65}
li .row{margin-top:.75rem}
#msg{color:var(--alert)}
</style>
</head>
<body>
<main>
<h1>Your tasks</h1>
<form id="form">
<input id="title" aria-label="Title" placeholder="What needs doing?" maxlength="120" required>
<textarea id="desc" aria-label="Details" placeholder="Details (optional)" maxlength="1000"></textarea>
<div class="row"><input id="due" type="date" aria-label="Due date"><button class="main" id="save" disabled>Add task</button><button type="button" id="cancel" hidden>Cancel</button></div>
</form>
<p id="msg" role="alert"></p>
<nav class="row" id="filters"></nav>
<p id="empty">Loading tasks…</p>
<ul id="list"></ul>
<small id="where"></small>
</main>
<script>
const LABELS={all:'All',todo:'To do',doing:'In progress',done:'Done'};
const $=id=>document.getElementById(id);
let tasks=[],filter='all',editing=null,confirming=null,store;

function el(tag,text,props){const n=document.createElement(tag);if(text)n.textContent=text;return Object.assign(n,props)}
async function run(fn){try{$('msg').textContent='';await fn();return true}catch(e){$('msg').textContent='That change wasn’t saved. Try again.';return false}}

function render(){
  $('filters').replaceChildren(...Object.entries(LABELS).map(([k,l])=>{
    const b=el('button',l,{onclick:()=>{filter=k;render()}});b.setAttribute('aria-pressed',filter===k);return b}));
  const shown=tasks.filter(t=>filter==='all'||t.status===filter).sort((a,b)=>b.created-a.created);
  $('empty').textContent=shown.length?'':'No tasks here. Add one with the form.';
  $('list').replaceChildren(...shown.map(t=>{
    const li=el('li','',{className:t.status}),row=el('div','',{className:'row'});
    const sel=el('select','',{onchange:()=>run(()=>store.put({...t,status:sel.value}))});
    sel.setAttribute('aria-label','Status');
    for(const k of ['todo','doing','done'])sel.append(el('option',LABELS[k],{value:k}));
    sel.value=t.status;
    row.append(sel,
      el('button','Edit',{onclick:()=>{editing=t.id;$('title').value=t.title;$('desc').value=t.description;$('due').value=t.due;$('save').textContent='Save changes';$('cancel').hidden=false;$('title').focus()}}),
      el('button',confirming===t.id?'Confirm delete':'Delete',{onclick:()=>{
        if(confirming!==t.id){confirming=t.id;return render()}
        confirming=null;if(editing===t.id)reset();run(()=>store.remove(t.id))}}));
    li.append(el('h2',t.title));
    if(t.description)li.append(el('p',t.description));
    if(t.due)li.append(el('small','Due '+t.due));
    li.append(row);return li}));
}
function reset(){editing=null;$('form').reset();$('save').textContent='Add task';$('cancel').hidden=true}
$('cancel').onclick=reset;
$('form').onsubmit=async e=>{
  e.preventDefault();
  const old=tasks.find(t=>t.id===editing);
  const task={id:old?old.id:crypto.randomUUID(),status:old?old.status:'todo',created:old?old.created:Date.now(),
    title:$('title').value.trim(),description:$('desc').value,due:$('due').value};
  if(!task.title)return;
  $('save').disabled=true;
  if(await run(()=>store.put(task)))reset();
  $('save').disabled=false;
};

function localStore(){
  try{tasks=JSON.parse(localStorage.getItem('tasks'))||[]}catch(e){}
  const keep=next=>{localStorage.setItem('tasks',JSON.stringify(next));tasks=next;render()};
  store={put:async t=>keep([...tasks.filter(x=>x.id!==t.id),t]),remove:async id=>keep(tasks.filter(x=>x.id!==id))};
  $('where').textContent='Tasks are saved in this browser only.';
  $('save').disabled=false;render();
}

(async()=>{
  const slow=setTimeout(()=>$('empty').textContent='Still connecting. Your tasks will appear when it’s ready.',10000);
  const db=await window.claude?.use('db'),user=await window.claude?.use('user');
  const uid=await user?.id();
  clearTimeout(slow);
  if(!db||!uid)return localStore();
  const path='data/users/'+uid;
  store={put:t=>db.doc(path+'/'+t.id).set(t),remove:id=>db.doc(path+'/'+id).delete()};
  $('where').textContent='Tasks are saved privately to your Claude account.';
  db.collection(path).onSnapshot(snap=>{tasks=snap.docs.map(d=>d.data());$('save').disabled=false;render()},
    ()=>{$('msg').textContent='Couldn’t load your tasks. Reload the page to try again.'});
})();
</script>
</body>
</html>


