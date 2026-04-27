<!DOCTYPE html>
<html>
<head>
<title>Mandla Pathology Labs</title>

<style>
body {font-family: Arial; background:#eef2f7; margin:0;}
.header {background:#0b5ed7; color:white; padding:15px; text-align:center;}
.container {padding:15px;}
.card {background:white; padding:15px; margin:10px 0; border-radius:10px;}
input, select {padding:8px; margin:5px; width:95%;}
button {padding:10px; margin:5px; border:none; border-radius:5px; cursor:pointer;}
.btn {background:green; color:white;}
.btn2 {background:#0b5ed7; color:white;}
.btn3 {background:red; color:white;}
table {width:100%; border-collapse:collapse;}
td,th {border:1px solid #ccc; padding:5px; text-align:center;}
.report {display:none;}
</style>

</head>

<body>

<div class="header">
<h2>Mandla Pathology Labs</h2>
</div>

<div class="container">

<div class="card">
<h3>Patient Details</h3>
<input id="name" placeholder="Patient Name">
<input id="age" placeholder="Age">
<input id="gender" placeholder="Gender">
<input id="mobile" placeholder="Mobile Number">
</div>

<div class="card">
<h3>Add Test</h3>

<select id="testName">
<option>Hemoglobin</option>
<option>WBC</option>
<option>Blood Sugar</option>
<option>Creatinine</option>
<option>SGPT</option>
<option>TSH</option>
</select>

<input id="result" placeholder="Result">
<input id="normal" placeholder="Normal Range">

<button class="btn" onclick="addTest()">Add Test</button>
</div>

<div class="card">
<h3>Test List</h3>
<table id="testTable">
<tr><th>Test</th><th>Result</th><th>Normal</th></tr>
</table>
</div>

<div class="card">
<button class="btn2" onclick="generateReport()">Generate Report</button>
<button class="btn" onclick="saveData()">Save</button>
<button class="btn3" onclick="clearData()">Clear</button>
</div>

<div class="card report" id="report">
<h3>Patient Report</h3>
<p id="rname"></p>
<p id="rage"></p>
<p id="rgender"></p>

<table id="reportTable">
<tr><th>Test</th><th>Result</th><th>Normal</th></tr>
</table>

<button class="btn2" onclick="window.print()">Print / PDF</button>
<button class="btn" onclick="sendWhatsApp()">Send WhatsApp</button>
</div>

</div>

<script>
let tests = [];

function addTest(){
let t = document.getElementById("testName").value;
let r = document.getElementById("result").value;
let n = document.getElementById("normal").value;

if(!r){alert("Result daalo"); return;}

tests.push({t,r,n});

renderTable();
}

function renderTable(){
let html = "<tr><th>Test</th><th>Result</th><th>Normal</th></tr>";
tests.forEach((x,i)=>{
html += `<tr>
<td>${x.t}</td>
<td>${x.r}</td>
<td>${x.n}</td>
</tr>`;
});
document.getElementById("testTable").innerHTML = html;
}

function generateReport(){
document.getElementById("report").style.display="block";

document.getElementById("rname").innerHTML="Name: "+name.value;
document.getElementById("rage").innerHTML="Age: "+age.value;
document.getElementById("rgender").innerHTML="Gender: "+gender.value;

let html = "<tr><th>Test</th><th>Result</th><th>Normal</th></tr>";
tests.forEach(x=>{
html += `<tr><td>${x.t}</td><td>${x.r}</td><td>${x.n}</td></tr>`;
});
document.getElementById("reportTable").innerHTML = html;
}

function saveData(){
let data = {
name:name.value,
age:age.value,
gender:gender.value,
mobile:mobile.value,
tests:tests
};
localStorage.setItem("pathoData", JSON.stringify(data));
alert("Saved!");
}

function clearData(){
localStorage.clear();
location.reload();
}

function sendWhatsApp(){
let m = mobile.value;
if(!m){alert("Mobile number daalo"); return;}

let msg = "Report Ready%0AName: "+name.value;
let url = "https://wa.me/91"+m+"?text="+msg;

window.open(url, "_blank");
}
</script>

</body>
</html>
