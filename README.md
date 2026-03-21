<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mandla Path Lab Center</title>
<style>
    /* Basic Reset */
    * { margin:0; padding:0; box-sizing:border-box; font-family: Arial, sans-serif;}
    body { background: #f4f6f8; color: #333;}
    header { background: #007bff; color: white; padding: 20px; text-align: center;}
    h1, h2 { margin-bottom: 10px;}
    .container { max-width: 900px; margin: 20px auto; padding: 20px; background: white; border-radius: 8px; box-shadow: 0 4px 10px rgba(0,0,0,0.1);}
    .tabs { display:flex; justify-content: center; margin-bottom: 20px; }
    .tab { padding: 10px 20px; cursor: pointer; border-bottom: 2px solid transparent;}
    .tab.active { border-bottom: 2px solid #007bff; font-weight:bold;}
    table { width: 100%; border-collapse: collapse; margin-top: 15px;}
    table, th, td { border: 1px solid #ddd;}
    th, td { padding: 10px; text-align: center;}
    input, select { padding: 8px; width: 100%; margin-bottom: 10px;}
    button { padding: 10px 20px; background: #007bff; color: white; border: none; cursor: pointer; border-radius: 4px;}
    button:hover { background: #0056b3;}
    .hidden { display:none;}
    .success { background:#d4edda; color:#155724; padding:10px; margin-bottom:10px; border-radius:4px;}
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
        <h2>Available Tests</h2>
        <table>
            <tr>
                <th>Test Name</th>
                <th>Price (₹)</th>
            </tr>
            <tr><td>Complete Blood Count (CBC)</td><td>300</td></tr>
            <tr><td>Blood Sugar</td><td>150</td></tr>
            <tr><td>Kidney Function Test (KFT)</td><td>400</td></tr>
            <tr><td>Liver Function Test (LFT)</td><td>400</td></tr>
            <tr><td>Thyroid Profile</td><td>350</td></tr>
        </table>

        <h2>Book a Test</h2>
        <div class="success hidden" id="bookingSuccess">Booking Confirmed!</div>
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

    <!-- Admin Side -->
    <div id="adminSide" class="hidden">
        <h2>Admin Login</h2>
        <div id="adminLoginDiv">
            <input type="text" id="adminId" placeholder="Admin ID" required>
            <input type="password" id="adminPass" placeholder="Password" required>
            <button id="adminLoginBtn">Login</button>
            <div class="success hidden" id="adminLoginError" style="background:#f8d7da; color:#721c24;">Invalid ID or Password</div>
        </div>

        <div id="adminDashboard" class="hidden">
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

    // Booking storage (client-side JSON)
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
        bookingSuccess.classList.remove('hidden');
        bookingForm.reset();
        setTimeout(()=> bookingSuccess.classList.add('hidden'), 3000);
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
            adminLoginError.classList.remove('hidden');
            setTimeout(()=> adminLoginError.classList.add('hidden'), 3000);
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
