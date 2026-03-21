<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ESIS Mandla Path Lab Center - Lab Test Booking</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Poppins', sans-serif;
}
body {
  background: #f4f6f9;
  color: #333;
  overflow-x: hidden;
}
header {
  background: linear-gradient(120deg, #004080, #0056b3);
  color: white;
  padding: 40px 0;
  text-align: center;
  box-shadow: 0 3px 20px rgba(0, 0, 0, 0.25);
}
header h1 {
  font-size: 34px;
  font-weight: 700;
  text-shadow: 1px 1px 5px rgba(0, 0, 0, 0.5);
}
header p {
  font-size: 15px;
  opacity: 0.9;
}

/* Container */
.container {
  max-width: 1150px;
  margin: 28px auto;
  padding: 0 15px;
}

/* Tabs */
.tabs {
  display: flex;
  justify-content: center;
  margin-bottom: 34px;
  gap: 8px;
}
.tab {
  padding: 13px 30px;
  cursor: pointer;
  border-radius: 12px 12px 0 0;
  background: #d4d4d4;
  font-weight: 600;
  transition: 0.3s;
  border: 1px solid #bbb;
}
.tab.active {
  background: #0056b3;
  color: white;
  box-shadow: 0 4px 15px rgba(0, 86, 179, 0.4);
}

/* Cards */
.card {
  background: #ffffff;
  border-radius: 16px;
  padding: 30px;
  margin-bottom: 30px;
  box-shadow: 0 8px 28px rgba(0, 0, 0, 0.12);
  transition: transform 0.4s ease;
}
.card:hover {
  transform: translateY(-5px);
}

/* Test Cards Grid */
.test-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 24px;
}
.test-card {
  background: #ffffff;
  padding: 20px;
  border-radius: 14px;
  box-shadow: 0 6px 22px rgba(0, 0, 0, 0.08);
  transition: 0.4s;
  text-align: center;
  cursor: pointer;
  border: 1px solid #e0e0e0;
}
.test-card:hover {
  box-shadow: 0 10px 28px rgba(0, 64, 128, 0.18);
  border-color: #004080;
}
.test-card img {
  width: 56px;
  margin-bottom: 14px;
  transition: transform 0.3s ease;
}
.test-card:hover img {
  transform: scale(1.15) rotate(-8deg);
}
.test-card h3 {
  margin-bottom: 6px;
  color: #004080;
  font-weight: 600;
  font-size: 15px;
}
.test-card p {
  font-weight: 600;
  color: #2c3e50;
  font-size: 14px;
}

/* Modal */
.modal {
  display: none;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.72);
  justify-content: center;
  align-items: center;
  z-index: 1000;
  animation: fadeIn 0.5s ease;
}
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
.modal-content {
  background: #ffffff;
  padding: 30px;
  border-radius: 16px;
  max-width: 580px;
  width: 94%;
  box-shadow: 0 18px 46px rgba(0, 0, 0, 0.3);
  animation: slideIn 0.4s ease;
}
@keyframes slideIn {
  from { transform: translateY(-30px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}
.modal-close {
  position: absolute;
  top: 16px;
  right: 16px;
  font-size: 22px;
  cursor: pointer;
  color: #555;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background: #f4f4f4;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid #ddd;
  transition: 0.3s;
}
.modal-close:hover {
  background: #e0e0e0;
}

/* Form */
form input,
form select,
form textarea {
  width: 100%;
  padding: 14px;
  margin-bottom: 16px;
  border-radius: 10px;
  border: 1px solid #ccc;
  outline: none;
  transition: 0.3s;
  background: #f9f9f9;
  font-size: 15px;
}
form input:focus,
form select:focus,
form textarea:focus {
  border-color: #004080;
  box-shadow: 0 0 10px rgba(0, 64, 128, 0.25);
}
form label {
  display: block;
  margin-bottom: 6px;
  font-weight: 600;
  color: #2c3e50;
  font-size: 15px;
}
form .radio-group {
  display: flex;
  gap: 20px;
  margin-bottom: 16px;
  flex-wrap: wrap;
}
.radio-group label {
  display: flex;
  align-items: center;
  gap: 6px;
  font-weight: 500;
  font-size: 15px;
  cursor: pointer;
}
.radio-group input[type="radio"] {
  accent-color: #004080;
}

/* Buttons */
button {
  padding: 13px 28px;
  border: none;
  border-radius: 10px;
  background: #004080;
  color: white;
  cursor: pointer;
  font-weight: 600;
  transition: 0.3s;
  font-size: 15px;
}
button:hover {
  background: #0056b3;
  transform: scale(1.04);
}

/* Success Message */
.success {
  background: #d4edda;
  color: #155724;
  padding: 12px;
  margin-bottom: 15px;
  border-radius: 8px;
  text-align: center;
  display: none;
  font-weight: 600;
  border: 1px solid #c3e6cb;
  animation: blink 0.8s ease-in-out;
}
@keyframes blink {
  from { opacity: 0.7; }
  to { opacity: 1; }
}

/* Admin */
#adminSide input,
#adminSide textarea {
  margin-bottom: 15px;
}
#adminSide .hidden {
  display: none;
}
#bookingTable {
  width: 100%;
  border-collapse: collapse;
  margin-top: 14px;
  box-shadow: 0 5px 14px rgba(0, 0, 0, 0.07);
  border-radius: 14px;
  overflow: hidden;
}
#bookingTable th,
#bookingTable td {
  border: 1px solid #dee2e6;
  padding: 10px;
  text-align: center;
  font-size: 14px;
}
#bookingTable th {
  background: #004080;
  color: white;
  font-weight: 600;
}
#bookingTable tr:nth-child(even) {
  background: #f8fafc;
}
#bookingTable tr:hover {
  background: #e3f2fd;
}
#logoutBtn {
  margin-top: 15px;
  background: #c82333;
}
#logoutBtn:hover {
  background: #bb2124;
}

/* Analytics Cards */
.analytics {
  display: flex;
  gap: 18px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}
.analytics .card {
  flex: 1;
  min-width: 140px;
  text-align: center;
  background: #004080;
  color: white;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.16);
  padding: 18px;
  border-radius: 12px;
  transition: 0.3s;
}
.analytics .card:hover {
  transform: translateY(-5px);
  background: #0056b3;
}
.analytics .card h3 {
  font-size: 26px;
  margin-bottom: 5px;
  font-weight: 700;
}
.analytics .card p {
  font-size: 13px;
  opacity: 0.92;
}

/* PDF & UPI button */
#downloadPdfBtn {
  background: #28a745;
  margin-top: 10px;
  padding: 12px 26px;
}
#downloadPdfBtn:hover {
  background: #218838;
  transform: scale(1.05);
}

/* Online payment UPI info */
#onlinePaymentInfo {
  display: none;
  padding: 13px 15px;
  margin-top: 8px;
  border: 1px dashed #0077b6;
  border-radius: 10px;
  background: #e3f2fd;
  font-size: 14px;
  color: #0d47a1;
  animation: fadeSlide 0.5s ease;
}
@keyframes fadeSlide {
  from { opacity: 0; transform: translateX(-8px); }
  to { opacity: 1; transform: translateX(0); }
}
#onlinePaymentInfo strong {
  color: #0b3d91;
  font-weight: 600;
}

/* Responsive */
@media (max-width: 600px) {
  header h1 { font-size: 30px; }
  .test-grid {
    grid-template-columns: 1fr;
  }
  .analytics {
    flex-direction: column;
  }
  .radio-group {
    flex-direction: column;
  }
  .modal-content {
    padding: 24px;
  }
}
</style>
</head>
<body>

<header>
  <h1>ESIS Mandla Path Lab Center</h1>
  <p>प्राइवेट लैब बुकिंग सेवा | Mobile/WhatsApp: 9754386505 | District: Mandla</p>
</header>

<div class="container">
  <!-- Tabs -->
  <div class="tabs">
    <div class="tab active" id="patientTab">Patient Booking</div>
    <div class="tab" id="adminTab">Admin Login</div>
  </div>

  <!-- Patient Side -->
  <div id="patientSide">
    <div class="card">
      <h2>उपलब्ध परीक्षण (Available Tests)</h2>
      <div class="test-grid">
        <div class="test-card" onclick="openBookingModal('CBC')">
          <img src="https://img.icons8.com/color/96/blood-test.png" alt="CBC">
          <h3>CBC</h3>
          <p>₹300</p>
        </div>
        <div class="test-card" onclick="openBookingModal('Blood Sugar')">
          <img src="https://img.icons8.com/color/96/blood.png" alt="Blood Sugar">
          <h3>Blood Sugar</h3>
          <p>₹150</p>
        </div>
        <div class="test-card" onclick="openBookingModal('KFT')">
          <img src="https://img.icons8.com/color/96/test-tube.png" alt="KFT">
          <h3>KFT</h3>
          <p>₹400</p>
        </div>
        <div class="test-card" onclick="openBookingModal('LFT')">
          <img src="https://img.icons8.com/color/96/liver.png" alt="LFT">
          <h3>LFT</h3>
          <p>₹400</p>
        </div>
        <div class="test-card" onclick="openBookingModal('Thyroid')">
          <img src="https://img.icons8.com/color/96/thyroid.png" alt="Thyroid">
          <h3>Thyroid Profile</h3>
          <p>₹350</p>
        </div>
      </div>
    </div>
  </div>

  <!-- Booking Modal -->
  <div class="modal" id="bookingModal">
    <div class="modal-content">
      <span class="modal-close" onclick="closeBookingModal()">&times;</span>
      <h2>Test Booking: <span id="selectedTest"></span></h2>
      <div class="success" id="bookingSuccess">बुकिंग सफलतापूर्वक दर्ज की गई।</div>
      <form id="bookingForm">
        <input type="text" id="name" placeholder="Patient Name" required>
        <input type="text" id="mobile" placeholder="Mobile / WhatsApp" value="9754386505" required>

        <div class="radio-group">
          <label><input type="radio" name="collectionType" value="Lab Visit" checked onclick="toggleAddress(false)"> Lab Visit</label>
          <label><input type="radio" name="collectionType" value="Home Collection" onclick="toggleAddress(true)"> Home Collection</label>
        </div>
        <input type="text" id="address" placeholder="Enter Collection Address" style="display:none;">

        <div class="radio-group">
          <label><input type="radio" name="paymentType" value="Cash on Delivery" checked onclick="toggleUPIInfo(false)"> Cash on Delivery</label>
          <label><input type="radio" name="paymentType" value="Online Payment" onclick="toggleUPIInfo(true)"> Online Payment</label>
        </div>

        <div id="onlinePaymentInfo">
          Please send payment via UPI/Google Pay/PhonePe to <strong>9754386505</strong> and share payment screenshot on WhatsApp.
        </div>

        <input type="date" id="date" required>
        <button type="submit">Book Now</button>
      </form>
      <button id="downloadPdfBtn" style="display:none;">Download PDF</button>
    </div>
  </div>

  <!-- Admin Side -->
  <div id="adminSide" class="hidden">
    <div class="card"
