
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Vitalis Path Labs</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial;background:#eef3f8;color:#172033}
header{background:#075985;color:white;padding:18px;text-align:center}
header h2{margin:0}
nav{display:flex;background:white;position:sticky;top:0}
nav button{flex:1;padding:13px 5px;border:0;background:#dbeafe;font-weight:bold}
nav button.active{background:#075985;color:white}
section{display:none;padding:15px;max-width:750px;margin:auto}
section.active{display:block}
.card{background:white;padding:16px;border-radius:12px;margin:12px 0;box-shadow:0 2px 8px #0001}
input,select{width:100%;padding:12px;margin:7px 0;border:1px solid #ccc;border-radius:7px}
button{padding:11px;border:0;border-radius:7px;cursor:pointer}
.primary{background:#087e55;color:white}
.blue{background:#075985;color:white}
.red{background:#dc2626;color:white}
.green{background:#15803d;color:white}
.booking{background:white;padding:13px;border-radius:10px;margin:12px 0}
.small{font-size:12px;color:#64748b}
footer{background:#0f172a;color:white;text-align:center;padding:20px}
</style>
</head>
<body>

<header>
<h2>🩸 VITALIS PATH LABS</h2>
<p>Accurate • Reliable • Caring</p>
</header>

<nav>
<button class="active" onclick="show('patient',this)">Patient</button>
<button onclick="show('owner',this)">Owner</button>
<button onclick="show('tech',this)">Technician</button>
</nav>

<section id="patient" class="active">
<div class="card">
<h3>Book Your Test</h3>

<input id="name" placeholder="Patient Name">
<input id="mobile" placeholder="Mobile Number" maxlength="10">
<input id="age" placeholder="Age">

<select id="gender">
<option value="">Select Gender</option>
<option>Male</option>
<option>Female</option>
<option>Other</option>
</select>

<h4>Choose Service</h4>
<select id="service">
<option>Home Collection</option>
<option>Lab Visit</option>
</select>

<input id="address" placeholder="Complete Address / Area">
<input id="date" type="datetime-local">

<h4>Select Tests</h4>
<select id="tests" multiple size="7">
<option value="CBC|350">CBC - ₹350</option>
<option value="Blood Sugar|80">Blood Sugar - ₹80</option>
<option value="Creatinine|150">Creatinine - ₹150</option>
<option value="Urea|150">Urea - ₹150</option>
<option value="LFT|500">LFT - ₹500</option>
<option value="KFT|500">KFT - ₹500</option>
<option value="TSH|350">TSH - ₹350</option>
</select>
<p class="small">Demo prices हैं। इन्हें अपनी स्वीकृत MRP लिस्ट से बदलना है।</p>

<button class="blue" onclick="getLocation()">📍 Use My Location</button>
<p id="loc"></p>

<p>Payment</p>
<select id="payment">
<option>Cash / UPI at Collection</option>
<option>Online Payment (अभी उपलब्ध नहीं)</option>
</select>

<h3 id="total">Total: ₹0</h3>
<button class="primary" style="width:100%" onclick="book()">SUBMIT BOOKING</button>
<p class="small">Booking पहले Request होगी। Lab की पुष्टि के बाद ही Confirm मानी जाएगी।</p>
</div>

<div class="card">
<h3>Check Booking Status</h3>
<input id="checkid" placeholder="Booking ID">
<button class="blue" onclick="checkStatus()">Check Status</button>
<p id="status"></p>
</div>
</section>

<section id="owner">
<div class="card">
<h2>Owner Dashboard</h2>
<p>All Patient Bookings</p>
<h3 id="count">Total Bookings: 0</h3>
<button class="blue" onclick="downloadCSV()">Download Excel CSV</button>
</div>
<div id="allBookings"></div>
</section>

<section id="tech">
<div class="card">
<h2>Technician Panel</h2>
<p>Assigned Home Collection Bookings</p>
</div>
<div id="techBookings"></div>
</section>

<footer>
<h3>Vitalis Path Labs</h3>
<p>जगन्नाथ पुरी, दुर्गा मंदिर के पास, नीलबड़, भोपाल</p>
<p>7880148195 | 7880148196 | 7880148197</p>
<p>सुबह 8–12 | दोपहर 3–9</p>
</footer>

<script>
let locationData=null;

function show(id,btn){
 document.querySelectorAll('section').forEach(x=>x.classList.remove('active'));
 document.querySelectorAll('nav button').forEach(x=>x.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 btn.classList.add('active');
 render();
}

function getBookings(){
 return JSON.parse(localStorage.getItem('vitalisBookings')||'[]');
}
function saveBookings(data){
 localStorage.setItem('vitalisBookings',JSON.stringify(data));
}

function selectedTests(){
 return [...document.getElementById('tests').selectedOptions].map(o=>{
 let a=o.value.split('|');
 return {name:a[0],price:Number(a[1])};
 });
}

document.getElementById('tests').onchange=function(){
 let sum=selectedTests().reduce((a,b)=>a+b.price,0);
 document.getElementById('total').innerText='Total: ₹'+sum;
};

function getLocation(){
 if(!navigator.geolocation){
 alert('Location supported नहीं है');return;
 }
 document.getElementById('loc').innerText='Location प्राप्त हो रही है...';
 navigator.geolocation.getCurrentPosition(p=>{
 locationData={lat:p.coords.latitude,lng:p.coords.longitude};
 document.getElementById('loc').innerText='Location Added ✓';
 },()=>alert('Location permission दें'));
}

function book(){
 let name=document.getElementById('name').value.trim();
 let mobile=document.getElementById('mobile').value.trim();
 let tests=selectedTests();

 if(!name||!/^[6-9][0-9]{9}$/.test(mobile)||!tests.length){
 alert('नाम, सही मोबाइल नंबर और कम से कम एक टेस्ट भरें');
 return;
 }

 let id='VPL'+Date.now().toString().slice(-7);
 let b={
 id,name,mobile,
 age:document.getElementById('age').value,
 gender:document.getElementById('gender').value,
 service:document.getElementById('service').value,
 address:document.getElementById('address').value,
 date:document.getElementById('date').value,
 payment:document.getElementById('payment').value,
 tests,total:tests.reduce((a,b)=>a+b.price,0),
 coords:locationData,
 status:'Pending',
 technician:''
 };

 let all=getBookings();
 all.unshift(b);
 saveBookings(all);

 alert('Booking Request Saved! Your ID: '+id);
 document.getElementById('checkid').value=id;
 render();
}

function checkStatus(){
 let id=document.getElementById('checkid').value.trim();
 let b=getBookings().find(x=>x.id===id);
 document.getElementById('status').innerText=
 b?'Booking Status: '+b.status+
 (b.technician?' | Technician: '+b.technician:'')
 :'Booking नहीं मिली';
}

function update(id,status){
 let all=getBookings();
 let b=all.find(x=>x.id===id);
 if(b){
 b.status=status;
 saveBookings(all);
 render();
 }
}

function assign(id){
 let name=prompt('Technician का नाम लिखें');
 if(!name)return;
 let all=getBookings();
 let b=all.find(x=>x.id===id);
 if(b){
 b.technician=name;
 b.status='Technician Assigned';
 saveBookings(all);
 render();
 }
}

function mapLink(b){
 if(b.coords)
 return 'https://www.google.com/maps/dir/?api=1&destination='+b.coords.lat+','+b.coords.lng;
 return 'https://www.google.com/maps/search/?api=1&query='+encodeURIComponent(b.address||'Bhopal');
}

function esc(s){
 return String(s||'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
}

function render(){
 let all=getBookings();
 document.getElementById('count').innerText='Total Bookings: '+all.length;

 document.getElementById('allBookings').innerHTML=all.map(b=>`
 <div class="booking">
 <h3>${esc(b.name)} <small>${esc(b.status)}</small></h3>
 <p>Booking: ${esc(b.id)}</p>
 <p>Mobile: ${esc(b.mobile)}</p>
 <p>Service: ${esc(b.service)}</p>
 <p>Address: ${esc(b.address)}</p>
 <p>Tests: ${b.tests.map(t=>esc(t.name)).join(', ')}</p>
 <p>Total: ₹${b.total}</p>
 <p>Technician: ${esc(b.technician||'Not Assigned')}</p>

 <button class="green" onclick="update('${b.id}','Confirmed')">Accept</button>
 <button class="red" onclick="update('${b.id}','Rejected')">Reject</button>
 <button class="blue" onclick="assign('${b.id}')">Assign Technician</button>
 <button class="blue" onclick="update('${b.id}','Completed')">Complete</button>
 <a href="${mapLink(b)}" target="_blank">Open Map</a>
 <p><a target="_blank" href="https://wa.me/91${esc(b.mobile)}?text=${encodeURIComponent('Vitalis Path Labs: Booking '+b.id+' status: '+b.status)}">WhatsApp Customer</a></p>
 </div>`).join('')||'<p>No Bookings</p>';

 let jobs=all.filter(b=>b.technician);
 document.getElementById('techBookings').innerHTML=jobs.map(b=>`
 <div class="booking">
 <h3>${esc(b.name)}</h3>
 <p>${esc(b.address)}</p>
 <p>${esc(b.mobile)}</p>
 <p>Status: ${esc(b.status)}</p>
 <a href="${mapLink(b)}" target="_blank">📍 Navigate with Google Maps</a><br><br>
 <button class="blue" onclick="update('${b.id}','On the Way')">On the Way</button>
 <button class="blue" onclick="update('${b.id}','Reached')">Reached</button>
 <button class="green" onclick="update('${b.id}','Sample Collected')">Sample Collected</button>
 </div>`).join('')||'<p>No Assigned Jobs</p>';
}

function downloadCSV(){
 let all=getBookings();
 let rows=[['ID','Name','Mobile','Service','Address','Tests','Total','Status'],
 ...all.map(b=>[b.id,b.name,b.mobile,b.service,b.address,b.tests.map(t=>t.name).join(';'),b.total,b.status])];
 let csv=rows.map(r=>r.map(x=>'"'+String(x??'').replace(/"/g,'""')+'"').join(',')).join('\n');
 let a=document.createElement('a');
 a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv'}));
 a.download='Vitalis_Bookings.csv';a.click();
}

render();
</script>
</body>
</html>
