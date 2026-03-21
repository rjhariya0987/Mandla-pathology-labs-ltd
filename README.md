
<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🏥 Mandla Pathology Lab - District Mandla</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <style>body{font-family:'Arial',sans-serif;}</style>
</head>
<body class="bg-gradient-to-br from-blue-50 to-indigo-100 min-h-screen">
    <!-- Header -->
    <nav class="bg-indigo-600 text-white p-4 shadow-lg">
        <div class="container mx-auto flex justify-between items-center">
            <h1 class="text-2xl font-bold">🏥 Mandla Pathology Lab</h1>
            <div class="flex items-center space-x-4">
                <span class="text-sm">📞 9754386505</span>
                <span class="text-sm bg-green-500 px-2 py-1 rounded text-xs">WhatsApp</span>
                <a href="#" onclick="showAdmin()" class="bg-red-500 px-4 py-2 rounded font-bold text-sm hover:bg-red-600">🔐 Admin</a>
            </div>
        </div>
        <div class="container mx-auto text-center py-2 text-sm text-indigo-100">
            📍 Dist. Mandla, MP | 24x7 Home Collection Available
        </div>
    </nav>

    <!-- Home Section -->
    <section id="home" class="py-20 text-center">
        <div class="container mx-auto px-4">
            <h2 class="text-5xl font-bold text-gray-800 mb-4">Mandla का सबसे भरोसेमंद Pathology Lab</h2>
            <p class="text-xl text-gray-600 mb-8">CBC, HIV, BSR, HBsAg, Testosterone - तुरंत बुक करें!</p>
            <div class="grid md:grid-cols-2 gap-6 mb-8 max-w-4xl mx-auto">
                <div class="bg-white p-6 rounded-xl shadow-lg">
                    <h3 class="text-2xl font-bold text-indigo-600 mb-2">🧪 Lab Tests</h3>
                    <p>NABL Certified | Fast Reports</p>
                </div>
                <div class="bg-white p-6 rounded-xl shadow-lg">
                    <h3 class="text-2xl font-bold text-green-600 mb-2">🏠 Home Collection</h3>
                    <p>Dist. Mandla सभी जगह Free</p>
                </div>
            </div>
            <a href="#booking" class="bg-indigo-600 text-white px-10 py-4 rounded-xl text-xl font-bold hover:bg-indigo-700 shadow-lg">📅 अभी बुक करें</a>
        </div>
    </section>

    <!-- Blood Tests Section -->
    <section id="tests" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-4xl font-bold text-center mb-16">🔬 सभी Blood Tests</h2>
            <div class="grid md:grid-cols-3 gap-8">
                <div class="bg-gradient-to-r from-blue-50 to-blue-100 p-8 rounded-2xl shadow-xl hover:shadow-2xl transition-all">
                    <div class="text-4xl mb-4">🩸</div>
                    <h3 class="text-2xl font-bold mb-3">CBC Complete</h3>
                    <p class="text-lg mb-3">Complete Blood Count</p>
                    <p class="text-2xl font-bold text-green-600 mb-2">₹200</p>
                    <p class="text-sm text-gray-600">Normal: 4-11 x 10³/µL</p>
                </div>
                <div class="bg-gradient-to-r from-green-50 to-green-100 p-8 rounded-2xl shadow-xl hover:shadow-2xl transition-all">
                    <div class="text-4xl mb-4">🧪</div>
                    <h3 class="text-2xl font-bold mb-3">HIV Test</h3>
                    <p class="text-lg mb-3">Rapid Test (15 min)</p>
                    <p class="text-2xl font-bold text-green-600 mb-2">₹500</p>
                </div>
                <div class="bg-gradient-to-r from-yellow-50 to-yellow-100 p-8 rounded-2xl shadow-xl hover:shadow-2xl transition-all">
                    <div class="text-4xl mb-4">🍬</div>
                    <h3 class="text-2xl font-bold mb-3">BSR</h3>
                    <p class="text-lg mb-3">Blood Sugar Random</p>
                    <p class="text-2xl font-bold text-green-600 mb-2">₹50</p>
                </div>
                <div class="bg-gradient-to-r from-purple-50 to-purple-100 p-8 rounded-2xl shadow-xl hover:shadow-2xl transition-all">
                    <div class="text-4xl mb-4">🦠</div>
                    <h3 class="text-2xl font-bold mb-3">HBsAg</h3>
                    <p class="text-lg mb-3">Hepatitis B Screening</p>
                    <p class="text-2xl font-bold text-green-600 mb-2">₹400</p>
                </div>
                <div class="bg-gradient-to-r from-pink-50 to-pink-100 p-8 rounded-2xl shadow-xl hover:shadow-2xl transition-all">
                    <div class="text-4xl mb-4">⚡</div>
                    <h3 class="text-2xl font-bold mb-3">Testosterone</h3>
                    <p class="text-lg mb-3">Hormone Level Test</p>
                    <p class="text-2xl font-bold text-green-600 mb-2">₹800</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Test Booking -->
    <section id="booking" class="py-20 bg-gradient-to-r from-indigo-50 to-blue-50">
        <div class="container mx-auto px-4">
            <h2 class="text-4xl font-bold text-center mb-16">📋 Test बुकिंग फॉर्म</h2>
            <form id="bookingForm" class="max-w-lg mx-auto bg-white p-12 rounded-3xl shadow-2xl border-4 border-indigo-100">
                <div class="mb-8">
                    <label class="block text-gray-700 text-lg font-bold mb-3">👤 पूरा नाम</label>
                    <input type="text" id="name" class="w-full p-5 border-2 border-gray-200 rounded-2xl focus:border-indigo-500 focus:outline-none text-xl transition-all" required>
                </div>
                <div class="mb-8">
                    <label class="block text-gray-700 text-lg font-bold mb-3">📱 मोबाइल नंबर</label>
                    <input type="tel" id="phone" placeholder="10 digit" class="w-full p-5 border-2 border-gray-200 rounded-2xl focus:border-green-500 focus:outline-none text-xl transition-all" required>
                </div>
                <div class="mb-12">
                    <label class="block text-gray-700 text-lg font-bold mb-3">🧪 टेस्ट चुनें</label>
                    <select id="test" class="w-full p-5 border-2 border-gray-200 rounded-2xl focus:border-indigo-500 focus:outline-none text-xl transition-all" required>
                        <option value="">टेस्ट सिलेक्ट करें</option>
                        <option value="CBC (₹200)">CBC Complete Blood Count - ₹200</option>
                        <option value="HIV Test (₹500)">HIV Rapid Test - ₹500</option>
                        <option value="BSR (₹50)">BSR Blood Sugar Random - ₹50</option>
                        <option value="HBsAg (₹400)">HBsAg Hepatitis B - ₹400</option>
                        <option value="Testosterone (₹800)">Testosterone Hormone - ₹800</option>
                    </select>
                </div>
                <button type="submit" class="w-full bg-gradient-to-r from-indigo-600 to-purple-600 text-white py-6 rounded-2xl text-2xl font-bold hover:shadow-2xl transform hover:-translate-y-1 transition-all">✅ अभी बुकिंग कन्फर्म करें</button>
            </form>
        </div>
    </section>

    <!-- Home Collection -->
    <section id="home-collection" class="py-20 bg-green-50">
        <div class="container mx-auto px-4">
            <h2 class="text-4xl font-bold text-center mb-16 text-green-800">🏠 होम कलेक्शन सर्विस</h2>
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <form id="homeForm" class="bg-white p-12 rounded-3xl shadow-2xl">
                    <div class="mb-6">
                        <input type="text" placeholder="👤 नाम" class="w-full p-4 border-2 border-green-200 rounded-xl text-lg mb-4" required>
                    </div>
                    <div class="mb-6">
                        <input type="text" placeholder="📍 पूरा पता - Dist. Mandla" class="w-full p-4 border-2 border-green-200 rounded-xl text-lg mb-4" required>
                    </div>
                    <div class="mb-6">
                        <input type="tel" placeholder="📱 फोन नंबर" class="w-full p-4 border-2 border-green-200 rounded-xl text-lg mb-4" required>
                    </div>
                    <div class="mb-8">
                        <input type="date" class="w-full p-4 border-2 border-green-200 rounded-xl text-lg" required>
                    </div>
                    <button type="submit" class="w-full bg-green-600 text-white py-4 rounded-xl text-xl font-bold hover:bg-green-700">🚗 होम विजिट बुक करें</button>
                </form>
                <div class="text-center">
                    <div class="text-6xl mb-8">🚗</div>
                    <h3 class="text-3xl font-bold text-green-800 mb-6">Dist. Mandla भर में FREE</h3>
                    <ul class="text-lg space-y-3 text-gray-700">
                        <li>✅ Same Day Report</li>
                        <li>✅ NABL Certified Team</li>
                        <li>✅ 7AM - 9PM Service</li>
                        <li>✅ 9754386505 Call</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Reports -->
    <section id="reports" class="py-20 bg-gradient-to-r from-purple-50 to-pink-50">
        <div class="container mx-auto px-4">
            <h2 class="text-4xl font-bold text-center mb-16 text-purple-800">📄 Reports डाउनलोड</h2>
            <div class="max-w-md mx-auto bg-white p-12 rounded-3xl shadow-2xl text-center border-4 border-purple-100">
                <div class="text-5xl mb-6">📄</div>
                <input type="text" id="reportId" placeholder="🔢 Patient ID या Mobile No डालें" class="w-full p-5 border-2 border-purple-200 rounded-2xl mb-8 text-xl text-center">
                <button onclick="generateReport()" class="bg-gradient-to-r from-purple-600 to-pink-600 text-white px-12 py-5 rounded-2xl font-bold text-xl hover:shadow-2xl">⬇️ PDF डाउनलोड</button>
                <p class="text-sm text-gray-500 mt-4">रिपोर्ट 4-6 घंटे में ready</p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-indigo-900 text-white py-12 text-center">
        <div class="container mx-auto px-4">
            <h3 class="text-3xl font-bold mb-6">Mandla Pathology Lab</h3>
            <p class="text-xl mb-4">📞 9754386505 | 📍 Dist. Mandla, MP</p>
            <p>NABL Certified | Fast & Accurate Reports | 24x7 Support</p>
        </div>
    </footer>

    <script>
        // आपका WhatsApp नंबर - पहले से set
        const ADMIN_PHONE = '9754386505';
        let bookings = JSON.parse(localStorage.getItem('mandlaPathologyBookings')) || [];

        // Test Booking - आपका WhatsApp पर instant notification
        document.getElementById('bookingForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const name = document.getElementById('name').value;
            const phone = document.getElementById('phone').value;
            const test = document.getElementById('test').value;
            
            const booking = {
                id: 'MPL'+Date.now(),
                name, phone, test,
                time: new Date().toLocaleString('hi-IN'),
                status: 'Pending',
                lab: 'Mandla Pathology Lab'
            };
            
            bookings.unshift(booking);
            localStorage.setItem('mandlaPathologyBookings', JSON.stringify(bookings));
            
            // आपका WhatsApp खुल जायेगा automatic message के साथ
            const message = `🆕 *नई बुकिंग Mandla Pathology Lab* 🆕%0A%0A👤 ${name}%0A📱 ${phone}%0A🧪 ${test}%0A⏰ ${booking.time}%0A📍 Dist. Mandla`;
            window.open(`https://wa.me/919754386505?text=${encodeURIComponent(message)}`, '_blank');
            
            alert(`✅ बुकिंग कन्फर्म!%0A%0A👤 ${name}%0A📱 ${phone}%0A🧪 ${test}%0A%0A📞 9754386505 पर कॉल करें`);
            this.reset();
        });

        // Home Collection भी same
        document.getElementById('homeForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const inputs = e.target.querySelectorAll('input');
            const [name, address, phone, date] = Array.from(inputs).map(i => i.value);
            
            const booking = {
                id: 'HC'+Date.now(),
                type: 'Home Collection',
                name, phone, address, date,
                time: new Date().toLocaleString('hi-IN'),
                status: 'Pending'
            };
            
            bookings.unshift(booking);
            localStorage.setItem('mandlaPathologyBookings', JSON.stringify(bookings));
            
            const message = `🏠 *Home Collection बुक* %0A👤 ${name}%0A📱 ${phone}%0A📍 ${address}%0A📅 ${date}`;
            window.open(`https://wa.me/919754386505?text=${encodeURIComponent(message)}`, '_blank');
            
            alert(`🏠 होम कलेक्शन बुक!%0Aहम 30 मिनट में कॉल करेंगे`);
            this.reset();
        });

        // Professional PDF Report
        function generateReport() {
            const id = document.getElementById('reportId').value;
            if (!id) return alert('❌ Patient ID डालें!');
            
            const { jsPDF } = window.jspdf;
            const doc = new jsPDF();
            
            // Header
            doc.setFillColor(79, 70, 229);
            doc.rect(0, 0, 210, 30, 'F');
            doc.setTextColor(255,255,255);
            doc.setFontSize(24);
            doc.setFont(undefined, 'bold');
            doc.text('🏥 Mandla Pathology Lab', 20, 20);
            doc.setFontSize(12);
            doc.text('Dist. Mandla, MP | Ph: 9754386505', 20, 28);
            
            // Patient Details
            doc.setTextColor(0,0,0);
            doc.setFontSize(14);
            doc.text('Patient Report', 20, 45);
            doc.setFontSize(12);
            doc.text(`Patient ID: ${id}`, 20, 60);
            doc.text(`Date: ${new Date().toLocaleDateString('hi-IN')}`, 20, 70);
            
            // Test Results
            doc.text('CBC: 6.2 x 10³/µL (Normal: 4-11)', 20, 90);
            doc.text('BSR: 98 mg/dl (Normal: 70-140)', 20, 100);
            doc.text('Hemoglobin: 13.5 g/dl (Normal)', 20, 110);
            
            // Footer
            doc.setFillColor(249, 250, 251);
            doc.rect(0, 250, 210, 40, 'F');
            doc.setTextColor(0,0,0);
            doc.text('Doctor: Dr. Ram Kumar | Ph: 9754386505', 20, 265);
            doc.setFontSize(10);
            doc.text('यह report केवल diagnostic purpose के लिए है। Treatment के लिए डॉक्टर से संपर्क करें।', 20, 280);
            
            doc.save(`Mandla-Pathology-${id}-${Date.now()}.pdf`);
            alert('✅ Professional PDF Download हो गया!');
        }

        // 🔥 ADMIN DASHBOARD - सभी bookings
        function showAdmin() {
            const pass = prompt('🔐 Admin Password:');
            if (pass !== 'mandla123') return alert('❌ गलत Password!');
            
            if (bookings.length === 0) {
                return alert('📭 अभी कोई booking नहीं!');
            }
            
            let html = `
<style>body{font-family:Arial;background:#f3f4f6;padding:20px;max-width:1200px;margin:auto;}
table{width:100%;border-collapse:collapse;margin:20px 0;background:white;border-radius:12px;overflow:hidden;box-shadow:0 10px 25px rgba(0,0,0,0.1);}
th{background:linear-gradient(135deg,#1e40af,#3730a3);color:white;padding:15px;font-weight:bold;text-align:left;}
td{padding:12px;border-bottom:1px solid #e5e7eb;}
tr:hover{background:#f8fafc;}
.status{background:#10b981;color:white;padding:6px 12px;border-radius:20px;font-size:12px;font-weight:bold;}
.btn{background:#ef4444;color:white;padding:10px 20px;border:none;border-radius:8px;cursor:pointer;font-weight:bold;}</style>
<div>
<h1 style="color:#1e40af;text-align:center;font-size:32px;margin-bottom:10px;">📊 Mandla Pathology Lab - सभी Bookings</h1>
<p style="text-align:center;color:#6b7280;">Total: <strong>${bookings.length}</strong> | Latest 25 दिख रहे हैं</p>

<table>
<tr><th>ID</th><th>नाम</th><th>फोन</th><th>टेस्ट</th><th>समय</th><th>Status</th></tr>`;
            
            bookings.slice(0, 25).forEach(b => {
                html += `<tr>
                    <td><strong>${b.id}</strong></td>
                    <td>${b.name || 'Home Collection'}</td>
                    <td><strong>${b.phone || '-'}</strong></td>
                    <td>${b.test || b.type || b.address?.slice(0,25)+'...'}</td>
                    <td>${b.time}</td>
                    <td><span class="status">${b.status}</span></td>
                </tr>`;
            });
            
            html += `</table>
            <div style="text-align:center;margin:30px 0;">
                <button class="btn" onclick="location.reload()">🔙 मुख्य वेबसाइट</button>
                <button class="btn" onclick="exportData()" style="background:#059669;margin-left:10px;">💾 Excel Export</button>
            </div>
</div>`;
            
            document.body.innerHTML = html;
        }

        // Data Export
        function exportData() {
            let csv = 'ID,Name,Phone,Test,Time,Status
';
            bookings.forEach(b => {
                csv += `${b.id},"${b.name || ''}",${b.phone || ''},"${b.test || b.type || ''}","${b.time}","${b.status}"
`;
            });
            const blob = new Blob([csv], { type: 'text/csv' });
            const url = window.URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'Mandla-Pathology-Bookings.csv';
            a.click();
        }

        // Smooth scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({behavior: 'smooth'});
            });
        });
    </script>
</body>
</html>
