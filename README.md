<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mandla Path Lab Center</title>
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;500;700&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
/* Reset & Body */
* { margin:0; padding:0; box-sizing:border-box; font-family: 'Roboto', sans-serif; }
body { background:#f0f2f5; color:#333; overflow-x:hidden; }

/* Header */
header { background: linear-gradient(90deg,#007bff,#00c6ff); color:white; padding:40px 0; text-align:center; box-shadow:0 2px 20px rgba(0,0,0,0.2); }
header h1 { margin-bottom:10px; font-size:36px; text-shadow:1px 1px 4px rgba(0,0,0,0.3);}
header p { font-size:16px; }

/* Container */
.container { max-width: 1100px; margin:30px auto; padding:0 15px; }

/* Tabs */
.tabs { display:flex; justify-content:center; margin-bottom:30px; }
.tab { padding:15px 30px; cursor:pointer; border-radius:25px 25px 0 0; background:#e0e0e0; margin:0 5px; transition:0.3s; font-weight:500; }
.tab.active { background:#007bff; color:white; font-weight:bold; }

/* Cards */
.card { background:white; border-radius:15px; padding:30px; margin-bottom:30px; box-shadow:0 8px 25px rgba(0,0,0,0.15); transition:0.4s;}
.card:hover { transform: translateY(-5px); }

/* Test Cards Grid */
.test-grid { display:grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap:25px; }
.test-card { background:#fff; padding:20px; border-radius:15px; box-shadow:0 6px 20px rgba(0,0,0,0.08); transition:0.4s; text-align:center; cursor:pointer; position:relative; overflow:hidden; }
.test-card img { width:60px; margin-bottom:15px; transition:0.3s; }
.test-card:hover img { transform: scale(1.2) rotate(-10deg); }
.test-card h3 { margin-bottom:10px; color:#007bff; }
.test-card p { font-weight:bold; color:#555; }

/* Modal */
.modal { display:none; position:fixed; top:0; left:0; width:100%; height:100%; background: rgba(0,0,0,0.7); justify-content:center; align-items:center; z-index:1000; animation:fadeIn 0.5s; }
@keyframes fadeIn { from{opacity:0;} to{opacity:1;} }
.modal-content { background:#fff; padding:30px; border-radius:15px; max-width:550px; width:95%; position:relative; box-shadow:0 15px 40px rgba(0,0,0,0.3);}
.modal-close { position:absolute; top:15px; right:15px; font-size:22px; cursor:pointer; color:#555; }

/* Form */
form input, form select, form textarea { width:100%; padding:14px; margin-bottom:15px; border-radius:10px; border:1px solid #ccc; outline:none; transition:0.3s; font-size:16px; }
form input:focus, form select:focus, form textarea:focus { border-color:#007bff; box-shadow:0 0 10px rgba(0,123,255,0.3); }
form label { display:block; margin-bottom:8px; font-weight:500; }
form .radio-group { display:flex; gap:20px; margin-bottom:15px; }

/* Buttons */
button { padding:14px 28px; border:none; border-radius:10px; background:#007bff; color:white; cursor:pointer; font-weight:bold; transition:0.3s; font-size:16px; }
button:hover { background:#0056b3; transform:scale(1.05); }

/* Booking Success */
.success { background:#d4edda; color:#155724; padding:12px; margin-bottom:15px; border-radius:8px; text-align:center; display:none; font-weight:bold; }

/* Admin */
#adminSide input, #adminSide textarea { margin-bottom:15px; }
#adminSide .hidden { display:none; }
#bookingTable { width:100%; border-collapse: collapse; margin-top:15px; }
#bookingTable th, #bookingTable td { border:1px solid #ddd; padding:10px; text-align:center; }
#bookingTable th { background:#007bff; color:white; }
#logoutBtn { margin-top:15px; background:#dc3545; }
#logoutBtn:hover { background:#b02a37; }

/* Analytics Cards */
.analytics { display:flex; gap:20px; margin-bottom:20px; flex-wrap:wrap; }
.analytics .card { flex:1; min-width:150px; text-align:center; background:#007bff; color:white; box-shadow:0 6px 20px rgba(0,0,0,0.2); padding:20px; border-radius:12px; transition:0.3s;}
.analytics .card:hover { transform: translateY(-5px); background:#0056b3; }
.analytics .card h3 { font-size:28px; margin-bottom:5px; }
.analytics .card p { font-size:14px; }

/* PDF button */
#downloadPdfBtn { background:#28a745; margin-top:10px; }
#downloadPdfBtn:hover { background:#1e7e34; transform:scale(1.05); }

/* Responsive */
@media(max-width:600px){ .test-grid { grid-template-columns: 1fr; } .analytics{flex-direction:column;} .radio-group{flex-direction:column;} }
</style>
</head>
<body>

<header>
    <h1>Mandla Path Lab Center</h1>
    <p>Mobile/WhatsApp: 9754386505 | Email: rjhariya42@gmail.com | District: Mandla</p>
</header>

<div class="container">
    <div class="tabs">
        <div class="tab active" id="patientTab">Patient Booking</div>
        <div class="tab" id="adminTab">Admin Login</div>
    </div>

    <!-- Patient Side -->
    <div id="patientSide">
        <div class="card">
            <h2>Available Tests</h2>
            <div class="test-grid">
                <div class="test-card" onclick="openBookingModal('CBC')"><img src="https://img.icons8.com/color/96/blood-test.png" alt="CBC"><h3>CBC</h3><p>₹300</p></div>
                <div class="test-card" onclick="openBookingModal('Blood Sugar')"><img src="https://img.icons8.com/color/96/blood.png" alt="Blood Sugar"><h3>Blood Sugar</h3><p>₹150</p></div>
                <div class="test-card" onclick="openBookingModal('KFT')"><img src="https://img.icons8.com/color/96/test-tube.png" alt="KFT"><h3>KFT</h3><p>₹400</p></div>
                <div class="test-card" onclick="openBookingModal('LFT')"><img src="https://img.icons8.com/color/96/liver.png" alt="LFT"><h3>LFT</h3><p>₹400</p></div>
                <div class="test-card" onclick="openBookingModal('Thyroid')"><img src="https://img.icons8.com/color/96/thyroid.png" alt="Thyroid"><h3>Thyroid Profile</h3><p>₹350</p></div>
            </div>
        </div>
    </div>

    <!-- Booking Modal -->
    <div class="modal" id="bookingModal">
        <div class="modal-content">
            <span class="modal-close" onclick="closeBookingModal()">&times;</span>
            <h2>Book Test: <span id="selectedTest"></span></h2>
            <div class="success" id="bookingSuccess">Booking Confirmed!</div>
            <form id="bookingForm">
                <input type="text" id="name" placeholder="Patient Name" required>
                <input type="text" id="mobile" placeholder="Mobile / WhatsApp" value="9754386505" required>
                <div class="radio-group">
                    <label><input type="radio" name="collectionType" value="Lab Visit" checked onclick="toggleAddress(false)"> Lab Visit</label>
                    <label><input type="radio" name="collectionType" value="Home Collection" onclick="toggleAddress(true)"> Home Collection</label>
                </div>
                <input type="text" id="address" placeholder="Enter Collection Address" style="display:none;">
                <input type="date" id="date" required>
                <button type="submit">Book Now</button>
            </form>
            <button id="downloadPdfBtn" style="display:none;">Download Report PDF</button>
        </div>
    </div>

    <!-- Admin Side -->
    <div id="adminSide" class="hidden">
        <div class="card" id="adminLoginDiv">
            <h2>Admin Login</h2>
            <input type="text" id="adminId" placeholder="Admin ID" required>
            <input type="password" id="adminPass" placeholder="Password" required>
            <button id="adminLoginBtn">Login</button>
            <div class="success" id="adminLoginError" style="background:#f8d7da; color:#721c24;">Invalid ID or Password</div>
        </div>

        <div class="card hidden" id="adminDashboard">
            <h2>Booking Dashboard</h2>
            <div class="analytics">
                <div class="card">Total Bookings <h3 id="totalBookings">0</h3></div>
                <div class="card">CBC <h3 id="cbcCount">0</h3></div>
                <div class="card">Blood Sugar <h3 id="bsCount">0</h3></div>
                <div class="card">KFT <h3 id="kftCount">0</h3></div>
                <div class="card">LFT <h3 id="lftCount">0</h3></div>
                <div class="card">Thyroid <h3 id="thyroidCount">0</h3></div>
            </div>
            <table id="bookingTable">
                <tr>
                    <th>Patient Name</th>
                    <th>Mobile</th>
                    <th>Test</th>
                    <th>Collection</th>
                    <th>Address</th>
                    <th>Date</th>
                </tr>
            </table>
            <button id="logoutBtn">Logout</button>
        </div>
    </div>
</div>

<script>
const patientTab = document.getElementById('patientTab');
const adminTab = document.getElementById('adminTab');
const patientSide = document.getElementById('patientSide');
const adminSide = document.getElementById('adminSide');
patientTab.onclick = ()=>{patientTab.classList.add('active'); adminTab.classList.remove('active'); patientSide.classList.remove('hidden'); adminSide.classList.add('hidden');}
adminTab.onclick = ()=>{adminTab.classList.add('active'); patientTab.classList.remove('active'); adminSide.classList.remove('hidden'); patientSide.classList.add('hidden');}

const bookingModal = document.getElementById('bookingModal');
const selectedTestSpan = document.getElementById('selectedTest');
let currentTest = "";
function openBookingModal(testName){currentTest=testName; selectedTestSpan.innerText=testName; bookingModal.style.display='flex';}
function closeBookingModal(){bookingModal.style.display='none';}

function toggleAddress(show){ document.getElementById('address').style.display = show ? 'block':'none';}

let bookings = JSON.parse(localStorage.getItem('bookings'))||[];
const bookingForm = document.getElementById('bookingForm');
const bookingSuccess = document.getElementById('bookingSuccess');
const downloadPdfBtn = document.getElementById('downloadPdfBtn');

bookingForm.addEventListener('submit', function(e){
    e.preventDefault();
    const collectionType = document.querySelector('input[name="collectionType"]:checked').value;
    const booking = {
        name: document.getElementById('name').value,
        mobile: document.getElementById('mobile').value,
        test: currentTest,
        collection: collectionType,
        address: collectionType==='Home Collection'?document.getElementById('address').value:'N/A',
        date: document.getElementById('date').value
    };
    bookings.push(booking);
    localStorage.setItem('bookings', JSON.stringify(bookings));
    bookingSuccess.style.display='block';
    downloadPdfBtn.style.display='block';
    bookingForm.reset();
    updateAdminAnalytics();
    setTimeout(()=> bookingSuccess.style.display='none',3000);
});

downloadPdfBtn.onclick = ()=>{
    const { jsPDF } = window.jspdf;
    const doc = new jsPDF();
    const lastBooking = bookings[bookings.length-1];
    doc.setFontSize(18); doc.text("Mandla Path Lab Center",20,20);
    doc.setFontSize(14); doc.text("Booking Report",20,30);
    doc.text(`Patient Name: ${lastBooking.name}`,20,45);
    doc.text(`Mobile: ${lastBooking.mobile}`,20,55);
    doc.text(`Test: ${lastBooking.test}`,20,65);
    doc.text(`Collection Type: ${lastBooking.collection}`,20,75);
    if(lastBooking.collection==='Home Collection'){doc.text(`Address: ${lastBooking.address}`,20,85);}
    doc.text(`Date: ${lastBooking.date}`,20,lastBooking.collection==='Home Collection'?95:85);
    doc.save(`${lastBooking.name}_Report.pdf`);
}

// Admin login
const adminLoginBtn = document.getElementById('adminLoginBtn');
const adminLoginError = document.getElementById('adminLoginError');
const adminLoginDiv = document.getElementById('adminLoginDiv');
const adminDashboard = document.getElementById('adminDashboard');
const bookingTable = document.getElementById('bookingTable');
const logoutBtn = document.getElementById('logoutBtn');

adminLoginBtn.onclick = ()=>{
    const id = document.getElementById('adminId').value;
    const pass = document.getElementById('adminPass').value;
    if(id==='admin' && pass==='12345'){
        adminLoginDiv.classList.add('hidden');
        adminDashboard.classList.remove('hidden');
        displayBookings();
    } else { adminLoginError.style.display='block'; setTimeout(()=> adminLoginError.style.display='none',3000);}
}

function displayBookings(){
    bookingTable.innerHTML = `<tr><th>Patient Name</th><th>Mobile</th><th>Test</th><th>Collection</th><th>Address</th><th>Date</th></tr>`;
    bookings.forEach(b=>{
        const row = bookingTable.insertRow();
        row.insertCell(0).innerText=b.name;
        row.insertCell(1).innerText=b.mobile;
        row.insertCell(2).innerText=b.test;
        row.insertCell(3).innerText=b.collection;
        row.insertCell(4).innerText=b.address;
        row.insertCell(5).innerText=b.date;
    });
    updateAdminAnalytics();
}
logoutBtn.onclick = ()=>{adminDashboard.classList.add('hidden'); adminLoginDiv.classList.remove('hidden');}

function updateAdminAnalytics(){
    document.getElementById('totalBookings').innerText = bookings.length;
    document.getElementById('cbcCount').innerText = bookings.filter(b=>b.test==='CBC').length;
    document.getElementById('bsCount').innerText = bookings.filter(b=>b.test==='Blood Sugar').length;
    document.getElementById('kftCount').innerText = bookings.filter(b=>b.test==='KFT').length;
    document.getElementById('lftCount').innerText = bookings.filter(b=>b.test==='LFT').length;
    document.getElementById('thyroidCount').innerText = bookings.filter(b=>b.test==='Thyroid').length;
}
</script>
</body>
</html>
