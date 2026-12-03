# MOV-TRACKING-V8
<!DOCTYPE html>
<html lang="ms">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MOV TRACKING RECORD V8 - SYNC</title>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif}
body{margin:0;background:#f0f2f5;padding:10px}
.header{background:#0b2a4a;color:white;padding:15px;border-radius:12px;text-align:center}
.header h1{margin:0;font-size:22px}
.header p{margin:5px 0 0;font-size:12px;opacity:.8}
.syncBar{background:#dcfce7;border:1px solid #16a34a;color:#166534;padding:8px;border-radius:8px;text-align:center;font-size:12px;font-weight:bold;margin:10px 0}
.syncBar.off{background:#fee2e2;border-color:#ef4444;color:#991b1b}
.syncBar.syncing{background:#fef9c3;border-color:#eab308;color:#854d0e}
.tabs{display:flex;gap:6px;margin:12px 0;overflow:auto}
.tab{flex:1;min-width:90px;padding:10px;border:none;border-radius:10px;background:white;font-weight:bold;cursor:pointer}
.tab.active{background:#0b2a4a;color:white}
.card{background:white;padding:12px;border-radius:12px;margin-bottom:12px}
h3{margin:0 0 10px;font-size:15px}
input,select,textarea{width:100%;padding:10px;margin:5px 0;border:1px solid #ddd;border-radius:8px}
.row{display:flex;gap:6px}.row>*{flex:1}
.btn{background:#16a34a;color:white;border:none;padding:12px;border-radius:8px;font-weight:bold;width:100%;cursor:pointer;margin-top:6px;font-size:14px}
.btnDark{background:#0b2a4a}
.team{display:flex;flex-wrap:wrap;gap:6px}
.person{background:#e0f2fe;padding:6px 10px;border-radius:20px;font-size:12px;font-weight:bold}
.person label{cursor:pointer;display:flex;gap:5px;align-items:center}
.pickBox{display:flex;flex-wrap:wrap;gap:6px;background:#f8fafc;border:1px solid #ddd;border-radius:8px;padding:8px;margin:5px 0}
.pickItem{background:white;border:1px solid #ddd;border-radius:20px;padding:6px 10px;font-size:12px;font-weight:bold;display:flex;gap:5px;align-items:center;cursor:pointer}
.pickItem input{width:auto;margin:0;accent-color:#16a34a}
.pickItem.checked{background:#dcfce7;border-color:#16a34a}
.graphRow{display:flex;gap:10px;margin-bottom:6px;align-items:center;font-size:12px}
.graphRow b{width:100px}
.barWrap{flex:1;background:#e2e8f0;height:22px;border-radius:10px;overflow:hidden}
.bar{height:100%;border-radius:10px;color:white;font-weight:bold;font-size:11px;display:flex;align-items:center;justify-content:center;min-width:30px}
.searchBox{display:flex;gap:6px;align-items:center;background:#fff7ed;border:2px solid #f59e0b;border-radius:10px;padding:8px}
.searchBox input{border:none;outline:none;font-size:14px;margin:0}
.searchBox button{width:90px;background:#f59e0b;color:white;border:none;border-radius:8px;padding:10px;font-weight:bold;cursor:pointer}
.board{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px}
.col{border-radius:10px;padding:8px;min-height:180px}.col h4{text-align:center;margin:8px 0;font-size:15px}
.complete{background:#dcfce7}.progress{background:#fef9c3}.noaction{background:#fee2e2}
.job{background:white;padding:0;border-radius:10px;margin-bottom:10px;font-size:12px;box-shadow:0 1px 3px rgba(0,0,0,.1);overflow:hidden;position:relative}
.job-top{display:flex;justify-content:space-between;align-items:flex-start;gap:6px;padding:12px 12px 0}
.job-top b{font-size:14px;line-height:1.3;flex:1}
.job-actions{display:flex;gap:4px;flex-shrink:0}
.iconBtn{width:32px;height:32px;border-radius:50%;border:1px solid #ddd;background:#f8fafc;cursor:pointer;font-size:16px;display:flex;align-items:center;justify-content:center}
.iconBtn:hover{background:#e2e8f0}
.dotMenu{position:relative}
.dotDrop{display:none;position:absolute;right:0;top:34px;background:white;border:1px solid #ddd;border-radius:10px;box-shadow:0 4px 15px rgba(0,0,0,.2);width:170px;z-index:99;overflow:hidden}
.dotDrop button{display:block;width:100%;text-align:left;border:none;background:white;padding:10px 12px;font-size:12px;font-weight:bold;cursor:pointer}
.dotDrop button:hover{background:#f1f5f9}
.dotDrop button.del{color:#ef4444}
.job-body{padding:0 12px 12px}
.job .detail{background:#f8fafc;padding:8px;border-left:3px solid #0b2a4a;margin:6px 0}
.job .detail b{font-size:12px;margin:4px 0 2px}
.job .meta{color:#888;font-size:11px;margin:8px 0}
.job .move{width:100%;padding:8px;font-size:12px;border:none;border-radius:6px;cursor:pointer;font-weight:bold;background:#0b2a4a;color:white}
.modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.6);z-index:999;overflow:auto;padding:15px}
.modalBox{background:white;max-width:650px;margin:20px auto;border-radius:12px;overflow:hidden}
.reportHead{background:#0b2a4a;color:white;padding:18px;text-align:center}
.reportHead h2{margin:0;font-size:18px}
.reportHead p{margin:5px 0 0;font-size:11px;opacity:.8}
.reportBody{padding:18px}
.reportBody table{width:100%;border-collapse:collapse;font-size:13px}
.reportBody td{border:1px solid #ddd;padding:10px;vertical-align:top}
.reportBody td:first-child{width:130px;background:#f8fafc;font-weight:bold}
.reportBtns{display:flex;gap:8px;padding:0 18px 18px}
.reportBtns button{flex:1;padding:11px;border:none;border-radius:8px;font-weight:bold;cursor:pointer}
@media(max-width:600px){.board{grid-template-columns:1fr}}
</style>
</head>
<body>
<div class="header"><h1>MOV TRACKING RECORD V8 - SYNC</h1><p>Team MOV • <span id="today"></span> • Semua Orang Sync Sama ✅</p></div>
<div class="syncBar" id="syncBar">🔄 Connecting to Cloud...</div>
<div class="tabs">
<button class="tab active" onclick="setTab(this,'E-Log Issue')">E-Log Issue</button>
<button class="tab" onclick="setTab(this,'Installation')">Installation</button>
<button class="tab" onclick="setTab(this,'Priority Job')">Priority Job</button>
<button class="tab" onclick="setTab(this,'Meeting')">Meeting</button>
</div>
<div class="card">
<h3>📊 Graph - <span id="graphTab">E-Log Issue</span></h3>
<div class="graphRow"><b>✅ Complete</b><div class="barWrap"><div class="bar" id="barC" style="background:#16a34a;width:10%">0</div></div><span id="numC">0</span></div>
<div class="graphRow"><b>🔄 In-Progress</b><div class="barWrap"><div class="bar" id="barP" style="background:#eab308;width:10%">0</div></div><span id="numP">0</span></div>
<div class="graphRow"><b>⛔ No Action</b><div class="barWrap"><div class="bar" id="barN" style="background:#ef4444;width:10%">0</div></div><span id="numN">0</span></div>
<p id="graphTotal" style="font-size:12px;color:#64748b;margin:6px 0 0;font-weight:bold">Total: 0 task</p>
</div>
<div class="card">
<h3>👥 Team Attend - <span id="tabName">E-Log Issue</span></h3>
<div class="team" id="teamList"></div>
<div class="row" style="margin-top:10px"><input id="newPerson" placeholder="Nama baru"><button class="btn btnDark" onclick="addPerson()" style="width:120px">+ Nama</button></div>
</div>
<div class="card" id="addForm">
<h3>➕ Key In Kerja Baru - Tick Nama Je</h3>
<input id="jobTitle" placeholder="Contoh: 75 MOV 166 - T 7508">
<textarea id="jobIssue" rows="2" placeholder="Issue"></textarea>
<textarea id="jobFinding" rows="2" placeholder="Finding"></textarea>
<textarea id="jobAction" rows="2" placeholder="Action Taken"></textarea>
<p style="font-size:12px;font-weight:bold;margin:10px 0 2px">👥 Pick Nama Siapa Buat Kerja Ni (Tick je):</p>
<div class="pickBox" id="pickNames"></div>
<p id="pickedPreview" style="font-size:12px;color:#16a34a;font-weight:bold;margin:2px 0">Dipilih: - Tiada lagi -</p>
<div class="row"><select id="jobStatus"><option value="No Action">No Action</option><option value="In-Progress">In-Progress</option><option value="Complete">Complete</option></select><input id="jobDate" type="date"></div>
<button class="btn" onclick="addJob()">+ ADD TASK</button>
</div>
<div class="card">
<h3>🔍 Search Kerja Lama</h3>
<div class="searchBox"><span style="font-size:20px">🔍</span><input id="searchInput" placeholder="Taip sini... contoh: 75 MOV, Failed, RIDZUAN" oninput="doSearch(this.value)"><button onclick="clearSearch()">Clear ❌</button></div>
<p id="searchResultText" style="font-size:12px;font-weight:bold;color:#d97706;margin:8px 0 0;display:none"></p>
</div>
<div class="board">
<div class="col complete"><h4>COMPLETE</h4><div id="colComplete"></div></div>
<div class="col progress"><h4>IN-PROGRESS</h4><div id="colProgress"></div></div>
<div class="col noaction"><h4>NO ACTION</h4><div id="colNoAction"></div></div>
</div>
<div class="modal" id="viewModal" onclick="if(event.target==this) closeModal()">
<div class="modalBox">
<div class="reportHead"><h2>MOV TRACKING REPORT</h2><p id="repTab">E-Log Issue • Team MOV</p></div>
<div class="reportBody">
<table>
<tr><td>Equipment / Title</td><td id="repTitle"></td></tr>
<tr><td>Issue</td><td id="repIssue"></td></tr>
<tr><td>Finding</td><td id="repFinding"></td></tr>
<tr><td>Action Taken</td><td id="repAction"></td></tr>
<tr><td>Person Involved</td><td id="repPerson"></td></tr>
<tr><td>Date</td><td id="repDate"></td></tr>
<tr><td>Status</td><td id="repStatus"></td></tr>
</table>
<p style="font-size:11px;color:#888;margin-top:12px;text-align:center">This report is generated from MOV Tracking Record System.<br>For Internal Use Only.</p>
</div>
<div class="reportBtns">
<button style="background:#0b2a4a;color:white" onclick="printThisReport()">🖨️ Save as PDF / Print</button>
<button style="background:#e2e8f0" onclick="closeModal()">Tutup</button>
</div>
</div>
</div>
<script>
// ===== SYNC SETTING - JANGAN UBAH KECUALI NAK TUKAR TEAM BARU =====
// Bucket ni yang buat semua orang nampak data sama. Kalau bos nak team lain tak campur, tukar nama bucket ni je.
const BUCKET = "MOV-V8-IBRAHIM-TEAM-2026";
const CLOUD_URL = "https://kvdb.io/" + BUCKET + "/mov-data";
let currentTab='E-Log Issue';
let filterNames=[];
let searchText='';
let currentViewIdx=-1;
let lastSyncHash='';
let isSaving=false;
let jobs=JSON.parse(localStorage.getItem('movJobsV6')||'[]');
let team=JSON.parse(localStorage.getItem('movTeam')||'["IBRAHIM","RIDZUAN","AHMAD","HAFIZUL","AZWAN","LUQMAN"]');
if(jobs.length==0){
jobs=[
{tab:'E-Log Issue',title:'75 MOV 166 - T 7508',issue:'Failed to operate',finding:'main card , switch mechanism , local remote selector malfunction.',action:'Do troubleshoot & plan to replace with spare IQ MK 2',person:'IBRAHIM, RIDZUAN, AHMAD, HAFIZUL',status:'In-Progress',date:'2026-11-26'},
{tab:'E-Log Issue',title:'72 MOV 2103 - T 72202',issue:'Not fully shut.',finding:'',action:'',person:'IBRAHIM, RIDZUAN, AHMAD, HAFIZUL',status:'No Action',date:'2026-12-02'},
{tab:'E-Log Issue',title:'LOOP E - PSR 1',issue:'mov yellow indication',finding:'',action:'',person:'IBRAHIM, RIDZUAN, AHMAD, HAFIZUL, AZWAN, LUQMAN',status:'No Action',date:'2026-12-02'},
];
}
document.getElementById('today').innerText=new Date().toLocaleDateString('ms-MY');
document.getElementById('jobDate').value=new Date().toISOString().slice(0,10);
function setSync(msg,cls){let b=document.getElementById('syncBar');b.innerText=msg;b.className='syncBar '+cls;}
function hashStr(s){let h=0;for(let i=0;i<s.length;i++){h=(h*31+s.charCodeAt(i))|0;}return h;}
async function saveToCloud(){
  let data={jobs:jobs,team:team,updated:Date.now()};
  let str=JSON.stringify(data);
  localStorage.setItem('movJobsV6',JSON.stringify(jobs));
  localStorage.setItem('movTeam',JSON.stringify(team));
  lastSyncHash=hashStr(str);
  setSync('🔄 Syncing...','syncing');
  try{
    await fetch(CLOUD_URL,{method:'POST',body:str,headers:{'Content-Type':'application/json'}});
    setSync('✅ Synced - Semua orang akan nampak update ni','');
  }catch(e){ setSync('⚠️ Offline - Disimpan kat phone ni dulu, akan sync bila ada internet','off'); }
}
async function loadFromCloud(){
  try{
    let r=await fetch(CLOUD_URL);
    if(!r.ok) return;
    let txt=await r.text();
    if(!txt || txt=='null' || txt.length<10) return;
    let data=JSON.parse(txt);
    if(!data.jobs) return;
    let h=hashStr(JSON.stringify(data));
    if(h==lastSyncHash) return;
    // Kalau data cloud lagi baru, pakai data cloud
    jobs=data.jobs; team=data.team||team;
    localStorage.setItem('movJobsV6',JSON.stringify(jobs));
    localStorage.setItem('movTeam',JSON.stringify(team));
    lastSyncHash=h;
    setSync('✅ Synced - Data terkini dari team','');
    render();
  }catch(e){ /* offline, pakai local */ }
}
function save(){ saveToCloud(); }
function setTab(btn,tab){currentTab=tab;document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));btn.classList.add('active');document.getElementById('tabName').innerText=tab;document.getElementById('graphTab').innerText=tab;render();}
function getPickedNames(){let picked=[];document.querySelectorAll('.pickChk:checked').forEach(c=>picked.push(c.value));return picked.join(', ');}
function updatePickedPreview(){let p=getPickedNames();document.getElementById('pickedPreview').innerText='Dipilih: '+(p||'- Tiada lagi -');document.querySelectorAll('.pickItem').forEach(el=>{let chk=el.querySelector('input');if(chk.checked) el.classList.add('checked'); else el.classList.remove('checked');});}
function doSearch(v){searchText=v.trim().toLowerCase();render();}
function clearSearch(){document.getElementById('searchInput').value='';searchText='';render();}
function addJob(){let t=document.getElementById('jobTitle').value.trim();if(!t){alert('Isi tajuk dulu bos');return;}let names=getPickedNames();if(!names){alert('Tick nama dulu bos, siapa yang buat kerja ni?');return;}jobs.push({tab:currentTab,title:t,issue:document.getElementById('jobIssue').value,finding:document.getElementById('jobFinding').value,action:document.getElementById('jobAction').value,person:names,status:document.getElementById('jobStatus').value,date:document.getElementById('jobDate').value});['jobTitle','jobIssue','jobFinding','jobAction'].forEach(id=>document.getElementById(id).value='');document.querySelectorAll('.pickChk').forEach(c=>c.checked=false);updatePickedPreview();save();render();alert('Dah tambah & dah SYNC! Geng bos akan nampak dalam 3 saat ✅');}
function moveJob(i){let s=jobs[i].status;jobs[i].status=s=='No Action'?'In-Progress':s=='In-Progress'?'Complete':'No Action';save();render();}
function delJob(i){if(confirm('Padam kerja ni? Semua orang akan nampak dia dah padam.')){jobs.splice(i,1);save();render();}}
function editJob(i){
let j=jobs[i];
let a=prompt('EDIT TAJUK:',j.title); if(a===null) return; j.title=a;
let b=prompt('EDIT ISSUE:',j.issue||''); if(b!==null) j.issue=b;
let c=prompt('EDIT FINDING:',j.finding||''); if(c!==null) j.finding=c;
let d=prompt('EDIT ACTION TAKEN:',j.action||''); if(d!==null) j.action=d;
let listNama=team.map((n,idx)=>(idx+1)+'. '+n).join('\n');
let e=prompt('EDIT NAMA:\nTaip nombor, contoh: 1,2,3\n\n'+listNama, j.person);
if(e!==null){if(/^[0-9, ]+$/.test(e)){let picked=e.split(',').map(x=>team[parseInt(x.trim())-1]).filter(Boolean);if(picked.length>0) j.person=picked.join(', ');} else {j.person=e.toUpperCase();}}
let f=prompt('EDIT TARIKH (YYYY-MM-DD):',j.date); if(f!==null) j.date=f;
let g=prompt('EDIT STATUS:\nTaip: Complete / In-Progress / No Action',j.status); if(g!==null) j.status=g;
save(); render(); alert('Dah siap edit & SYNC! ✅');
}
function addPerson(){let n=document.getElementById('newPerson').value.trim().toUpperCase();if(!n)return;if(team.includes(n)){alert('Nama dah ada');return;}team.push(n);document.getElementById('newPerson').value='';save();render();}
function toggleFilter(name,checked){if(checked){if(!filterNames.includes(name)) filterNames.push(name);}else{filterNames=filterNames.filter(x=>x!==name);}render();}
function toggleDot(event,idx){event.stopPropagation();document.querySelectorAll('.dotDrop').forEach(d=>{if(d.dataset.idx!=idx) d.style.display='none';});let el=document.getElementById('dot-'+idx);el.style.display=el.style.display=='block'?'none':'block';}
document.addEventListener('click',()=>{document.querySelectorAll('.dotDrop').forEach(d=>d.style.display='none');});
function viewJob(i){currentViewIdx=i;let j=jobs[i];document.getElementById('repTab').innerText=j.tab+' • Team MOV • '+j.date;document.getElementById('repTitle').innerText=j.title;document.getElementById('repIssue').innerText=j.issue||'-';document.getElementById('repFinding').innerText=j.finding||'-';document.getElementById('repAction').innerText=j.action||'-';document.getElementById('repPerson').innerText=j.person;document.getElementById('repDate').innerText=j.date;document.getElementById('repStatus').innerText=j.status;document.getElementById('viewModal').style.display='block';}
function closeModal(){document.getElementById('viewModal').style.display='none';}
function printThisReport(){let j=jobs[currentViewIdx];let w=window.open('','_blank');w.document.write('<html><head><title>'+j.title+'</title><style>body{font-family:Arial;padding:30px}h1{text-align:center;background:#0b2a4a;color:white;padding:18px}table{width:100%;border-collapse:collapse}td{border:1px solid #ccc;padding:12px}td:first-child{background:#f8fafc;font-weight:bold;width:150px}</style></head><body><h1>MOV TRACKING REPORT</h1><p style="text-align:center">'+j.tab+' • Team MOV • '+j.date+'</p><table><tr><td>Equipment / Title</td><td>'+j.title+'</td></tr><tr><td>Issue</td><td>'+(j.issue||'-')+'</td></tr><tr><td>Finding</td><td>'+(j.finding||'-')+'</td></tr><tr><td>Action Taken</td><td>'+(j.action||'-')+'</td></tr><tr><td>Person Involved</td><td>'+j.person+'</td></tr><tr><td>Date</td><td>'+j.date+'</td></tr><tr><td>Status</td><td>'+j.status+'</td></tr></table><p style="text-align:center;font-size:11px;color:#888;margin-top:20px">This report is generated from MOV Tracking Record System.<br>For Internal Use Only.</p></body></html>');w.document.close();w.print();}
function printJobFromDot(i){currentViewIdx=i;printThisReport();}
function matchesSearch(j){if(!searchText) return true;let all=(j.title+' '+j.issue+' '+j.finding+' '+j.action+' '+j.person+' '+j.date+' '+j.tab+' '+j.status).toLowerCase();return all.includes(searchText);}
function render(){
document.getElementById('teamList').innerHTML=team.map(n=>`<div class="person"><label><input type="checkbox" class="filterChk" ${filterNames.includes(n)?'checked':''} onchange="toggleFilter('${n}',this.checked)"> ${n}</label></div>`).join('');
let before=[];document.querySelectorAll('.pickChk:checked').forEach(c=>before.push(c.value));
document.getElementById('pickNames').innerHTML=team.map(n=>`<label class="pickItem ${before.includes(n)?'checked':''}"><input type="checkbox" class="pickChk" value="${n}" ${before.includes(n)?'checked':''} onchange="updatePickedPreview()"> ${n}</label>`).join('');
let list=jobs.map((j,idx)=>({...j,idx})).filter(j=>j.tab==currentTab);
if(filterNames.length>0){list=list.filter(j=>filterNames.some(f=>j.person.toUpperCase().includes(f)));}
let searchList=list.filter(matchesSearch);
let cc=searchList.filter(j=>j.status=='Complete'),pp=searchList.filter(j=>j.status=='In-Progress'),nn=searchList.filter(j=>j.status=='No Action');
let total=list.length;
let pc=total?Math.max(10,Math.round(cc.length/total*100)):10;
let ppct=total?Math.max(10,Math.round(pp.length/total*100)):10;
let pn=total?Math.max(10,Math.round(nn.length/total*100)):10;
document.getElementById('barC').style.width=pc+'%';document.getElementById('barC').innerText=cc.length;
document.getElementById('barP').style.width=ppct+'%';document.getElementById('barP').innerText=pp.length;
document.getElementById('barN').style.width=pn+'%';document.getElementById('barN').innerText=nn.length;
document.getElementById('numC').innerText=cc.length;document.getElementById('numP').innerText=pp.length;document.getElementById('numN').innerText=nn.length;
document.getElementById('graphTotal').innerText='Total: '+total+' task dalam tab '+currentTab;
let st=document.getElementById('searchResultText');
if(searchText){st.style.display='block';st.innerText='🔍 Jumpa '+searchList.length+' hasil untuk "'+searchText+'" dalam tab '+currentTab;}else{st.style.display='none';}
let html=(arr)=>arr.map(j=>`<div class="job"><div class="job-top"><b>${j.title}</b><div class="job-actions"><button class="iconBtn" title="View Formal Report" onclick="viewJob(${j.idx})">👁️</button><div class="dotMenu"><button class="iconBtn" onclick="toggleDot(event,${j.idx})">⋮</button><div class="dotDrop" id="dot-${j.idx}" data-idx="${j.idx}"><button onclick="printJobFromDot(${j.idx})">🖨️ Save as PDF / Print</button><button onclick="editJob(${j.idx})">✏️ Edit</button><button onclick="moveJob(${j.idx})">🔄 Change Status</button><button class="del" onclick="delJob(${j.idx})">🗑️ Delete</button></div></div></div></div><div class="job-body"><div class="detail"><b>Issue:</b><div>${j.issue||'-'}</div><b>Finding:</b><div>${j.finding||'-'}</div><b>Action Taken:</b><div>${j.action||'-'}</div></div><div class="meta">${j.person} - ${j.date} - ${j.tab}</div><button class="move" onclick="moveJob(${j.idx})">Change Status To ${j.status=='No Action'?'In-Progress':j.status=='In-Progress'?'Complete':'No Action'}</button></div></div>`).join('')||'<p style="text-align:center;color:#999;font-size:12px">No Task Found</p>';
document.getElementById('colComplete').innerHTML=html(cc);
document.getElementById('colProgress').innerHTML=html(pp);
document.getElementById('colNoAction').innerHTML=html(nn);
}
render();
loadFromCloud();
setInterval(loadFromCloud, 4000);
// Kalau first time, push data awal ke cloud supaya geng dapat
setTimeout(()=>{ if(lastSyncHash=='') saveToCloud(); }, 1500);
</script>
</body>
</html>
