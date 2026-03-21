<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🏥 Mandla Pathology Lab - Admin + Customer Portal</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <style>
        body{font-family:'Arial',sans-serif;}
        .admin-panel { display: none; }
        .customer-panel { display: block; }
    </style>
</head>
<body class="bg-gradient-to-br from-blue-50 to-indigo-100 min-h-screen">

<!-- 🔥 ADMIN/OWNER LOGIN SCREEN (पहले ये खुलेगा) -->
<div id="loginScreen" class="min-h-screen flex items-center justify-center bg-gradient-to-br from-indigo-600 to-purple-600">
    <div class="bg-white p-12 rounded-3xl shadow-2xl max-w-md w-full mx-4">
        <div class="text-center mb-8">
            <h1 class="text-4xl font-bold text-gray-800 mb-2">🔐 Mandla Pathology Lab</h1>
            <p class="text-xl text-indigo-600">Owner/Admin Login</p>
        </div>
        <div class="space-y-6">
            <input type="password" id="adminPass" placeholder="पासवर्ड डालें" class="w-full p-4 border-2 border-gray-200 rounded-2xl text-xl focus:border-indigo-500 focus:outline-none">
            <button onclick="adminLogin()" class="w-full bg-gradient-to-r from-indigo-600 to-purple-600 text-white py-4 rounded-2xl text-xl font-bold hover:shadow-2xl transform hover:-translate-y-1 transition-all">
                🚀 Dashboard खोलें
            </button>
        </div>
        <p class="text-center mt-6 text-sm text-gray-500">Default: <strong>mandla123</strong></p>
        <div class="mt-6 text-center">
            <button onclick="showCustomer()" class="text-indigo-200 hover:text-white text-sm underline">👤 Customer booking के लिए क्लिक करें</button>
        </div>
    </div>
</div>

<!-- 🔥 LAB OWNER ADMIN DASHBOARD (मालिक का पूरा control panel) -->
<div id="adminPanel" class="admin-panel">
    <!-- Top Navigation -->
    <nav class="bg-gradient-to-r from-indigo-600 to-purple-600 text-white p-4 shadow-2xl">
        <div class="container mx-auto flex justify-between items-center">
            <h1 class="text-2xl font-bold">🏥 Mandla Pathology Lab - Dashboard</h1>
            <div class="flex items-center space-x-4">
                <span class="bg-green-500 px-3 py-1 rounded-full text-sm font-bold">9754386505</span>
                <button onclick="logout()" class="bg-red-500 px-4 py-2 rounded-lg font-bold hover:bg-red-600">🚪 Logout</button>
            </div>
        </div>
    </nav>

    <div class="container mx-auto px-4 py-8">
        <!-- Stats Cards -->
        <div class="grid md:grid-cols-4 gap-6 mb-8">
            <div class="bg-gradient-to-r from-blue-500 to-blue-600 text-white p-8 rounded-2xl shadow-xl">
                <h3 class="text-3xl font-bold" id="totalBookings">0</h3>
                <p class="text-blue-100">कुल बुकिंग्स</p>
            </div>
            <div class="bg-gradient-to-r from-green-500 to-green-600 text-white p-8 rounded-2xl shadow-xl">
                <h3 class="text-3xl font-bold" id="todayBookings">0</h3>
                <p class="text-green-100">आज की बुकिंग्स</p>
            </div>
            <div class="bg-gradient-to-r from-yellow-500 to-yellow-600 text-white p-8 rounded-2xl shadow-xl">
                <h3 class="text-3xl font-bold" id="pendingBookings">0</h3>
                <p class="text-yellow-100">Pending</p>
            </div>
            <div class="bg-gradient-to-r from-purple-500 to-purple-600 text-white p-8 rounded-2xl shadow-xl">
                <button onclick="exportAllData()" class="w-full bg-white text-purple-600 px-6 py-3 rounded-xl font-bold text-lg hover:shadow-xl">💾 Export CSV</button>
            </div>
        </div>

        <!-- All Bookings Table -->
        <div class="bg-white rounded-3xl shadow-2xl overflow-hidden">
            <div class="p-8 border-b border-gray-200">
                <h2 class="text-3xl font-bold text-gray-800 mb-2">📋 सभी बुकिंग्स (Real-time)</h2>
                <p class="text-gray-600">हर booking यहाँ automatic आ जाएगी</p>
            </div>
            <div class="overflow-x-auto">
                <table class="w-full">
                    <thead class="bg-gradient-to-r from-indigo-500 to-purple-500 text-white">
                        <tr>
                            <th class="p-4 text-left font-bold">ID</th>
                            <th class="p-4 text-left font-bold">नाम</th>
                            <th class="p-4 text-left font-bold">फोन</th>
                            <th class="p-4 text-left font-bold">टेस्ट</th>
                            <th class="p-4 text-left font-bold">समय</th>
                            <th class="p-4 text-left font-bold">Status</th>
                            <th class="p-4 text-left font-bold">Action</th>
                        </tr>
                    </thead>
                    <tbody id="bookingsTable">
                        <tr><td colspan="7" class="p-8 text-center text-gray-500">अभी कोई booking नहीं। Customer panel से test करें।</td></tr>
                    </tbody>
                </table>
            </div>
        </div>

        <!-- Quick Actions -->
        <div class="grid md:grid-cols-3 gap-6 mt-8">
            <div class="bg-green-50 p-8 rounded-2xl border-2 border-green-200 text-center">
                <h3 class="text-2xl font-bold text-green-800 mb-4">➕ Report बनाएं</h3>
                <input id="quickPatientId" placeholder="Patient ID" class="w-full p-3 border rounded-xl mb-4 text-center">
                <button onclick="quickReport()" class="bg-green-600 text-white px-6 py-3 rounded-xl font-bold">📄 Generate PDF</button>
            </div>
            <div class="bg-blue-50 p-8 rounded-2xl border-2 border-blue-200 text-center">
                <h3 class="text-2xl font-bold text-blue-800 mb-4">📱 Bulk WhatsApp</h3>
                <button onclick="sendBulkMsg()" class="bg-blue-600 text-white px-6 py-3 rounded-xl font-bold">🚀 भेजें</button>
            </div>
            <div class="bg-purple-50 p-8 rounded-2xl border-2 border-purple-200 text-center">
                <button onclick="clearAllData()" class="bg-purple-600 text-white px-6 py-3 rounded-xl font-bold text-sm">🗑️ Clear All Data</button>
            </div>
        </div>
    </div>
</div>

<!-- 👤 CUSTOMER WEBSITE (पब्लिक booking वाला) -->
<div id="customerPanel" class="customer-panel min-h-screen">
    <!-- Header -->
    <nav class="bg-indigo-600 text-white p-4 shadow-lg">
        <div class="container mx-auto flex justify-between items-center">
            <h1 class="text-2xl font-bold">🏥 Mandla Pathology Lab</h1>
            <div class="flex items-center space-x-4">
                <span class="text-sm">📞 9754386505 | 📍 Dist. Mandla</span>
                <button onclick="showAdminLogin()" class="bg-red-500 px-4 py-2 rounded font-bold text-sm hover:bg-red-600">🔐 Owner Login</button>
            </div>
        </div>
    </nav>

    <!-- Customer Home -->
    <section id="home" class="py-20 text-center">
        <div class="container mx-auto px-4">
            <h2 class="text-5xl font-bold text-gray-800 mb-4">Mandla का सबसे भरोसेमंद Pathology Lab</h2>
            <a href="#booking" class="bg-indigo-600 text-white px-10 py-4 rounded-xl text-xl font-bold hover:shadow-xl">📅 अभी बुक करें</a>
        </div>
    </section>

    <!-- Test Booking Form -->
    <section id="booking" class="py-20 bg-gray-50">
        <div class="container mx-auto px-4">
            <h2 class="text-4xl font-bold text-center mb-16">📋 Test बुकिंग</h2>
            <form id="bookingForm" class="max-w-lg mx-auto bg-white p-12 rounded-3xl shadow-2xl">
                <input type="text" id="cName" placeholder="👤 पूरा नाम" class="w-full p-5 border-2 rounded-2xl mb-6 text-xl" required>
                <input type="tel" id="cPhone" placeholder="📱 मोबाइल" class="w-full p-5 border-2 rounded-2xl mb-6 text-xl" required>
                <select id="cTest" class="w-full p-5 border-2 rounded-2xl mb-8 text-xl" required>
                    <option>🧪 टेस्ट चुनें</option>
                    <option>CBC - ₹200</option>
                    <option>HIV Test - ₹500</option>
                    <option>BSR - ₹50</option>
                    <option>HBsAg - ₹400</option>
                    <option>Testosterone - ₹800</option>
                </select>
                <button type="submit" class="w-full bg-indigo-600 text-white py-6 rounded-2xl text-2xl font-bold">✅ बुक करें</button>
            </form>
        </div>
    </section>
</div>

<script>
    // आपका WhatsApp number
    const ADMIN_PHONE = '9754386505';
    let bookings = JSON.parse(localStorage.getItem('mandlaPathologyAll')) || [];
    
    // Admin Login
    function adminLogin() {
        const pass = document.getElementById('adminPass').value;
        if (pass === 'mandla123') {
            document.getElementById('loginScreen').style.display = 'none';
            document.getElementById('adminPanel').style.display = 'block';
            loadDashboard();
        } else {
            alert('❌ गलत पासवर्ड!');
        }
    }
    
    // Customer को Admin दिखाएं
    function showAdminLogin() {
        document.getElementById('customerPanel').style.display = 'none';
        document.getElementById('loginScreen').style.display = 'flex';
    }
    
    // Customer panel
    function showCustomer() {
        document.getElementById('loginScreen').style.display = 'none';
        document.getElementById('customerPanel').style.display = 'block';
        document.getElementById('adminPanel').style.display = 'none';
    }
    
    // Logout
    function logout() {
        document.getElementById('adminPanel').style.display = 'none';
        document.getElementById('loginScreen').style.display = 'flex';
    }
    
    // Customer booking → Admin को notification
    document.getElementById('bookingForm').addEventListener('submit', function(e) {
        e.preventDefault();
        const name = document.getElementById('cName').value;
        const phone = document.getElementById('cPhone').value;
        const test = document.getElementById('cTest').value;
        
        const booking = {
            id: 'MPL'+Date.now(),
            name, phone, test,
            time: new Date().toLocaleString('hi-IN'),
            status: 'Pending'
        };
        
        bookings.unshift(booking);
        localStorage.setItem('mandlaPathologyAll', JSON.stringify(bookings));
        
        // आपका WhatsApp खुल जायेगा
        const msg = `🆕 नई बुकिंग!
👤 ${name}
📱 ${phone}
🧪 ${test}`;
        window.open(`https://wa.me/919754386505?text=${encodeURIComponent(msg)}`);
        
        alert('✅ बुकिंग सफल! हम जल्द कॉल करेंगे।
📞 9754386505');
        this.reset();
    });
    
    // 🔥 ADMIN DASHBOARD LOAD
    function loadDashboard() {
        updateStats();
        renderBookingsTable();
    }
    
    function updateStats() {
        const total = bookings.length;
        const today = bookings.filter(b => b.time.includes(new Date().toLocaleDateString('hi-IN'))).length;
        const pending = bookings.filter(b => b.status === 'Pending').length;
        
        document.getElementById('totalBookings').textContent = total;
        document.getElementById('todayBookings').textContent = today;
        document.getElementById('pendingBookings').textContent = pending;
    }
    
    function renderBookingsTable() {
        const tbody = document.getElementById('bookingsTable');
        if (bookings.length === 0) {
            tbody.innerHTML = '<tr><td colspan="7" class="p-8 text-center text-gray-500">कोई booking नहीं</td></tr>';
            return;
        }
        
        tbody.innerHTML = bookings.slice(0, 50).map(b => `
            <tr class="hover:bg-gray-50 border-b">
                <td class="p-4 font-bold">${b.id}</td>
                <td class="p-4">${b.name}</td>
                <td class="p-4 font-bold text-indigo-600">${b.phone}</td>
                <td class="p-4">${b.test}</td>
                <td class="p-4">${b.time}</td>
                <td class="p-4">
                    <span class="bg-yellow-500 text-white px-3 py-1 rounded-full text-sm font-bold">${b.status}</span>
                </td>
                <td class="p-4">
                    <button onclick="generateReport('${b.id}')" class="bg-green-500 text-white px-4 py-2 rounded font-bold text-sm">PDF</button>
                    <button onclick="callPatient('${b.phone}')" class="bg-blue-500 text-white px-4 py-2 rounded font-bold text-sm ml-2">Call</button>
                </td>
            </tr>
        `).join('');
    }
    
    function generateReport(id) {
        const { jsPDF } = window.jspdf;
        const doc = new jsPDF();
        doc.text(`Mandla Pathology Lab - Report ${id}`, 20, 20);
        doc.text('Patient details यहाँ आएंगी', 20, 40);
        doc.save(`Mandla-Report-${id}.pdf`);
    }
    
    function callPatient(phone) {
        window.open(`tel:${phone}`);
    }
    
    function exportAllData() {
        let csv = 'ID,Name,Phone,Test,Time,Status
';
        bookings.forEach(b => csv += `"${b.id}","${b.name}","${b.phone}","${b.test}","${b.time}","${b.status}"
`);
        const blob = new Blob([csv], {type: 'text/csv'});
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `Mandla-Pathology-${new Date().toISOString().split('T')[0]}.csv`;
        a.click();
    }
    
    // Smooth scroll for customer
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e) {
            e.preventDefault();
            document.querySelector(this.getAttribute('href')).scrollIntoView({behavior: 'smooth'});
        });
    });
</script>
</body>
</html>
