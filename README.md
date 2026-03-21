<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mandla Path Lab Center</title>
<style>
/* Reset & Body */
* { margin:0; padding:0; box-sizing:border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;}
body { background:#f0f2f5; color:#333; }

/* Header */
header { background:#007bff; color:white; padding:25px 0; text-align:center; box-shadow:0 2px 8px rgba(0,0,0,0.1);}
header h1 { margin-bottom:5px; }
header p { font-size:14px; }

/* Container */
.container { max-width: 1000px; margin:20px auto; padding:0 15px; }

/* Tabs */
.tabs { display:flex; justify-content:center; margin-bottom:25px; }
.tab { padding:12px 25px; cursor:pointer; border-radius:25px 25px 0 0; background:#e0e0e0; margin:0 5px; transition:0.3s;}
.tab.active { background:#007bff; color:white; font-weight:bold; }

/* Cards */
.card { background:white; border-radius:10px; padding:20px; margin-bottom:20px; box-shadow:0 4px 12px rgba(0,0,0,0.1);}
.card h2 { margin-bottom:15px; color:#007bff; }

/* Test Cards Grid */
.test-grid { display:grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap:20px; }
.test-card { background:#fff; padding:15px; border-radius:10px; box-shadow:0 2px 8px rgba(0,0,0,0.08); transition:0.3s; }
.test-card:hover { transform: translateY(-5px); box-shadow:0 6px 15px rgba(0,0,0,0.15); }
.test-card h3 { margin-bottom:8px; color:#007bff; }
.test-card p { font-weight:bold; color:#555; }

/* Form */
form input, form select { width:100%; padding:10px; margin-bottom:12px; border-radius:6px; border:1px solid #ccc; outline:none; transition:0.3s; }
form input:focus, form select:focus { border-color:#007bff; box-shadow:0 0 5px rgba(0,123,255,0.3); }
button { padding:12px 25px; border:none; border-radius:6px; background:#007bff; color:white; cursor:pointer; font-weight:bold; transition:0.3s; }
button:hover { background:#0056b3; }

/* Booking Success */
.success { background:#d4edda; color:#155724; padding:12px; margin-bottom:15px; border-radius:6px; text-align:center; display:none; }

/* Admin */
#adminSide input { margin-bottom:15px; }
#adminSide .hidden { display:none; }
#bookingTable { width:100%; border-collapse: collapse; margin-top:15px; }
#bookingTable th, #bookingTable td { border:1px solid #ddd; padding:10px; text-align:center; }
#bookingTable th { background:#007bff; color:white; }
#logoutBtn { margin-top:15px; background:#dc3545; }
#logoutBtn:hover { background:#b02a37; }

/* Responsive */
@media(max-width:600px){ .test-grid { grid-template-columns: 1fr; } }
</style>
</head>
<body>

<header>
    <h1>Mandla Path Lab Center</h1>
    <p>Mobile / WhatsApp: 9754386505 | District: Mandla</p>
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
                <div class="test-card"><h3>CBC</h3><p>₹300</p></div>
                <div class="test-card"><h3>Blood Sugar</h3><p>₹150</p></div>
                <div class="test-card"><h3>KFT</h3><p>₹400</p></div>
                <div class="test-card"><h3>LFT</h3><p>₹400</p></div>
                <div class="test-card"><h3>Thyroid Profile</h3><p>₹350</p></div>
            </div>
        </div>

        <div class="card">
            <h2>Book a Test</h2>
            <div class="success" id="bookingSuccess">Booking Confirmed!</div>
            <form id="bookingForm">
                <input type="text" id="name" placeholder="Patient Name" required>
                <input type="text" id="mobile" placeholder="Mobile / WhatsApp" value="9754386505" required>
                <select id="testSelect" required>
                    <option value="">Select Test</option>
                    <option value="CBC">Complete Blood Count (CBC)</option>
                    <option value="Blood Sugar">Blood Sugar</option>
                    <option value="KFT">Kidney Function Test (KFT)</option>
                    <option value="LFT">Liver Function Test (LFT)</option>
                    <option value="Thyroid">Thyroid Profile</option>
                </select>
                <input type="date" id="date" required>
                <button type="submit">Book Now</button>
            </form>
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
            <table id="bookingTable">
                <tr>
                    <th>Patient Name</th>
                    <th>Mobile</th>
                    <th>Test</th>
                    <th>Date</th>
                </tr>
            </table>
            <button id="logoutBtn">Logout</button>
        </div>
    </div>

</div>

<script>
// Tab switching
const patientTab = document.getElementById('patientTab');
const adminTab = document.getElementById('adminTab');
const patientSide = document.getElementById('patientSide');
const adminSide = document.getElementById('adminSide');

patientTab.onclick = () => {
    patientTab.classList.add('active');
    adminTab.classList.remove('active');
    patientSide.classList.remove('hidden');
    adminSide.classList.add('hidden');
}

adminTab.onclick = () => {
    adminTab.classList.add('active');
    patientTab.classList.remove('active');
    adminSide.classList.remove('hidden');
    patientSide.classList.add('hidden');
}

// Booking storage
let bookings = JSON.parse(localStorage.getItem('bookings')) || [];

const bookingForm = document.getElementById('bookingForm');
const bookingSuccess = document.getElementById('bookingSuccess');

bookingForm.addEventListener('submit', function(e){
    e.preventDefault();
    const booking = {
        name: document.getElementById('name').value,
        mobile: document.getElementById('mobile').value,
        test: document.getElementById('testSelect').value,
        date: document.getElementById('date').value
    };
    bookings.push(booking);
    localStorage.setItem('bookings', JSON.stringify(bookings));
    bookingSuccess.style.display = 'block';
    bookingForm.reset();
    setTimeout(()=> bookingSuccess.style.display = 'none', 3000);
});

// Admin login
const adminLoginBtn = document.getElementById('adminLoginBtn');
const adminLoginError = document.getElementById('adminLoginError');
const adminLoginDiv = document.getElementById('adminLoginDiv');
const adminDashboard = document.getElementById('adminDashboard');
const bookingTable = document.getElementById('bookingTable');
const logoutBtn = document.getElementById('logoutBtn');

adminLoginBtn.onclick = () => {
    const id = document.getElementById('adminId').value;
    const pass = document.getElementById('adminPass').value;
    if(id === 'admin' && pass === '12345'){
        adminLoginDiv.classList.add('hidden');
        adminDashboard.classList.remove('hidden');
        displayBookings();
    } else {
        adminLoginError.style.display = 'block';
        setTimeout(()=> adminLoginError.style.display = 'none', 3000);
    }
}

function displayBookings(){
    bookingTable.innerHTML = `<tr>
        <th>Patient Name</th>
        <th>Mobile</th>
        <th>Test</th>
        <th>Date</th>
    </tr>`;
    bookings.forEach(b=>{
        const row = bookingTable.insertRow();
        row.insertCell(0).innerText = b.name;
        row.insertCell(1).innerText = b.mobile;
        row.insertCell(2).innerText = b.test;
        row.insertCell(3).innerText = b.date;
    });
}

logoutBtn.onclick = ()=>{
    adminDashboard.classList.add('hidden');
    adminLoginDiv.classList.remove('hidden');
}
</script>

</body>
</html>
