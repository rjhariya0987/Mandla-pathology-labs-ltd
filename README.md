<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Rewa Path Labs — Diagnostic & Home Collection Portal</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap');
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: #f4f7fb;
      color: #0b2545;
      scroll-behavior: smooth;
    }
    .brand-navy { background-color: #0b2545; }
    .brand-navy-text { color: #0b2545; }
    .brand-teal { background-color: #0f766e; }
    .brand-teal-text { color: #0f766e; }
    .brand-crimson { background-color: #c81e1e; }
    .brand-crimson-text { color: #c81e1e; }
    .glass-card {
      background: #ffffff;
      border: 1px solid #e2e8f0;
      box-shadow: 0 8px 24px rgba(11, 37, 69, 0.06);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- MAIN WEBSITE WRAPPER -->
  <div id="mainSiteWrapper" class="min-h-screen flex flex-col">

    <!-- Top Utility Bar -->
    <div class="brand-navy text-white text-xs py-2 px-4 border-b border-slate-800">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
        <div class="flex flex-wrap items-center gap-4">
          <span><i class="fa-solid fa-location-dot text-teal-400 mr-1"></i> Rewa &amp; Bhopal Home Collection Network</span>
          <span><i class="fa-solid fa-clock text-amber-300 mr-1"></i> 7 AM – 9 PM (All Days)</span>
        </div>
        <div class="flex items-center gap-4">
          <a href="tel:9754386505" class="font-semibold hover:text-amber-300 transition">
            <i class="fa-solid fa-phone mr-1"></i> 9754386505
          </a>
          <span id="cloudStatusBadge" class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-amber-500/20 text-amber-200 border border-amber-400/40">
            <i class="fa-solid fa-database mr-1"></i> Local Mode
          </span>
        </div>
      </div>
    </div>

    <!-- Header -->
    <header class="bg-white sticky top-0 z-40 shadow-sm border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
        <!-- Unique Rewa Path Labs SVG Logo -->
        <a href="#home" class="flex items-center gap-3">
          <svg class="w-12 h-12 shrink-0" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect x="3" y="3" width="58" height="58" rx="16" fill="#0b2545"/>
            <path d="M16 42L24 31L29 37L36 22L41 32H49" stroke="#2dd4bf" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M21 19H31C35.4 19 38.5 21.8 38.5 25.8C38.5 29.8 35.4 32.5 31 32.5H25.5V45H21V19Z" fill="white" fill-opacity="0.18"/>
            <path d="M21 20H30.5C34.2 20 37 22.3 37 25.8C37 29.3 34.2 31.6 30.5 31.6H21V20Z" stroke="white" stroke-width="2.6" stroke-linejoin="round"/>
            <path d="M21 31.6V45" stroke="white" stroke-width="2.6" stroke-linecap="round"/>
            <path d="M30.5 31.6L38 45" stroke="white" stroke-width="2.6" stroke-linecap="round"/>
            <path d="M46 14C46 14 41.5 19.5 41.5 22.5C41.5 24.98 43.52 27 46 27C48.48 27 50.5 24.98 50.5 22.5C50.5 19.5 46 14 46 14Z" fill="#ef4444"/>
          </svg>
          <div>
            <div class="text-xl sm:text-2xl font-extrabold tracking-tight leading-none">
              <span class="brand-navy-text">Rewa</span> <span class="brand-teal-text">Path Labs</span>
            </div>
            <div class="text-[11px] font-semibold text-slate-500 mt-0.5">Trusted Diagnostics • Flat 15% Off Market Rates</div>
          </div>
        </a>

        <nav class="hidden lg:flex items-center gap-6 text-sm font-semibold text-slate-700">
          <a href="#home" class="hover:text-[#0b2545]">Home</a>
          <a href="#packages" class="hover:text-[#0b2545]">Packages</a>
          <a href="#all-tests" class="hover:text-[#0b2545]">All Tests</a>
          <a href="#booking-section" class="hover:text-[#0b2545]">Book Test</a>
          <a href="#report-tracker" class="hover:text-[#0b2545]">Track &amp; Reports</a>
          <a href="#login-cards" class="hover:text-[#0b2545]">Staff &amp; Admin</a>
        </nav>

        <div class="flex items-center gap-2">
          <a href="#booking-section" class="brand-crimson hover:bg-red-800 text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-lg shadow">
            Book Test
          </a>
          <a href="#report-tracker" class="brand-navy hover:bg-slate-900 text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-lg shadow">
            My Report
          </a>
        </div>
      </div>
    </header>

    <!-- Hero -->
    <section id="home" class="bg-gradient-to-br from-[#0b2545] via-[#133a63] to-[#0f766e] text-white py-10 px-4">
      <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
        <div class="lg:col-span-7 space-y-4">
          <span class="inline-flex items-center gap-2 bg-white/10 border border-white/20 text-teal-200 text-xs font-bold px-3.5 py-1.5 rounded-full">
            <i class="fa-solid fa-percent"></i> Flat 15% Less Than Market Rates • Home Sample Collection
          </span>
          <h1 class="text-3xl sm:text-5xl font-extrabold leading-tight">
            Rewa <span class="text-teal-300">Path Labs</span><br />
            Fast, Accurate &amp; Affordable
          </h1>
          <p class="text-slate-100 text-sm sm:text-base max-w-2xl">
            Ghar baithe blood test book karein <strong>UPI (9754386505)</strong> ya <strong>COD</strong> se, har stage ka live status dekhein, aur report ready hone par PDF download karein.
          </p>
        </div>

        <div class="lg:col-span-5 bg-white text-[#0b2545] rounded-2xl p-6 shadow-2xl">
          <h2 class="text-lg font-extrabold mb-3"><i class="fa-solid fa-file-arrow-down brand-teal-text mr-1.5"></i> View / Download Report</h2>
          <form id="quickLookupForm" class="space-y-3">
            <input id="quickLookupInput" type="text" required placeholder="Patient Name / Mobile No. / Booking ID" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm" />
            <button type="submit" class="w-full brand-navy hover:bg-slate-900 text-white font-bold py-2.5 rounded-xl text-sm">
              Check Status &amp; Report
            </button>
          </form>
        </div>
      </div>
    </section>

    <!-- Live Counters -->
    <section class="max-w-7xl w-full mx-auto px-4 -mt-6 relative z-10">
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="glass-card rounded-2xl p-4">
          <div class="text-xs font-bold text-slate-500 uppercase">Total Bookings</div>
          <div id="statTotal" class="text-2xl sm:text-3xl font-extrabold brand-navy-text mt-1">0</div>
        </div>
        <div class="glass-card rounded-2xl p-4">
          <div class="text-xs font-bold text-slate-500 uppercase">Samples Collected</div>
          <div id="statCollected" class="text-2xl sm:text-3xl font-extrabold brand-teal-text mt-1">0</div>
        </div>
        <div class="glass-card rounded-2xl p-4">
          <div class="text-xs font-bold text-slate-500 uppercase">Pending Payment</div>
          <div id="statPendingPay" class="text-2xl sm:text-3xl font-extrabold brand-crimson-text mt-1">0</div>
        </div>
        <div class="glass-card rounded-2xl p-4">
          <div class="text-xs font-bold text-slate-500 uppercase">Reports Ready</div>
          <div id="statReports" class="text-2xl sm:text-3xl font-extrabold text-emerald-600 mt-1">0</div>
        </div>
      </div>
    </section>

    <!-- Popular Diagnostic Packages (15% Off MRP) -->
    <section id="packages" class="max-w-7xl w-full mx-auto px-4 py-10">
      <div class="flex flex-wrap items-end justify-between gap-2 mb-6">
        <div>
          <span class="text-xs font-extrabold uppercase tracking-wider brand-teal-text">Health Packages</span>
          <h2 class="text-2xl sm:text-3xl font-extrabold brand-navy-text">Popular Diagnostic Packages</h2>
        </div>
        <span class="text-xs font-bold text-teal-800 bg-teal-50 border border-teal-200 px-3 py-1 rounded-full">Flat 15% Off Market Rate</span>
      </div>
      <div id="packagesGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-5"></div>
    </section>

    <!-- Complete Test Directory (15% Off MRP) -->
    <section id="all-tests" class="max-w-7xl w-full mx-auto px-4 pb-10">
      <div class="glass-card rounded-2xl p-6 space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-200 pb-4">
          <div>
            <span class="text-xs font-extrabold uppercase tracking-wider brand-teal-text">Complete Rate List</span>
            <h2 class="text-xl sm:text-2xl font-extrabold brand-navy-text">All Pathology Tests (15% Less Than Market)</h2>
          </div>
          <div class="flex flex-wrap items-center gap-2 w-full sm:w-auto">
            <select id="testCategoryFilter" class="px-3 py-2 border border-slate-300 rounded-xl text-xs font-bold bg-white">
              <option value="ALL">All Categories</option>
              <option value="Hematology">Hematology</option>
              <option value="Biochemistry">Biochemistry</option>
              <option value="Hormones & Thyroid">Hormones &amp; Thyroid</option>
              <option value="Serology & Infection">Serology &amp; Infection</option>
              <option value="Clinical Pathology">Clinical Pathology</option>
            </select>
            <input id="testSearchInput" type="text" placeholder="Search test (CBC, Sugar, HIV, CRP...)" class="flex-1 sm:w-64 px-3.5 py-2 border border-slate-300 rounded-xl text-xs sm:text-sm" />
          </div>
        </div>

        <div id="testsTableGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3.5"></div>
      </div>
    </section>

    <!-- Booking + Tracker -->
    <section class="max-w-7xl w-full mx-auto px-4 pb-12 grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
      <div id="booking-section" class="lg:col-span-6 glass-card rounded-2xl p-6">
        <h2 class="text-xl font-extrabold brand-navy-text border-b border-slate-200 pb-3 mb-5">Book Diagnostic Test / Package</h2>
        <form id="bookingForm" class="space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <input id="custName" type="text" required placeholder="Patient Full Name *" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm" />
            <input id="custPhone" type="tel" required pattern="[0-9]{10}" placeholder="10-digit Mobile / WhatsApp *" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm" />
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <input id="custAge" type="number" min="1" max="120" required placeholder="Age *" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm" />
            <select id="custGender" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm bg-white">
              <option value="Male">Male</option>
              <option value="Female">Female</option>
              <option value="Other">Other</option>
            </select>
            <select id="custItemSelect" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm bg-white"></select>
          </div>
          <input id="custAddress" type="text" required placeholder="Home Collection Address / Location *" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm" />

          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-xs font-extrabold text-slate-700 uppercase">Payable Amount (15% Off)</span>
              <div>
                <span id="selectedMrpAmount" class="text-xs line-through text-slate-400 mr-2">₹2400</span>
                <span id="selectedItemAmount" class="text-lg font-extrabold brand-teal-text">₹2040</span>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-3">
              <label class="cursor-pointer flex items-center gap-2 p-3 rounded-xl border bg-white border-slate-300">
                <input type="radio" name="payMethod" value="UPI" checked />
                <span class="text-xs font-extrabold brand-navy-text">UPI (9754386505)</span>
              </label>
              <label class="cursor-pointer flex items-center gap-2 p-3 rounded-xl border bg-white border-slate-300">
                <input type="radio" name="payMethod" value="COD" />
                <span class="text-xs font-extrabold brand-navy-text">Cash on Delivery</span>
              </label>
            </div>
          </div>

          <button type="submit" class="w-full brand-crimson hover:bg-red-800 text-white font-extrabold py-3 rounded-xl text-sm">
            Confirm Booking Now
          </button>
        </form>
        <div id="bookingSuccessBox" class="hidden mt-4 bg-emerald-50 border border-emerald-300 rounded-xl p-4 text-xs text-emerald-950"></div>
      </div>

      <div id="report-tracker" class="lg:col-span-6 glass-card rounded-2xl p-6">
        <h2 class="text-xl font-extrabold brand-navy-text border-b border-slate-200 pb-3 mb-5">Live Booking &amp; Report Tracker</h2>
        <div class="flex gap-2 mb-5">
          <input id="trackerSearchInput" type="text" placeholder="Enter Name, Mobile No., or Booking ID..." class="flex-1 px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm" />
          <button id="trackerSearchBtn" type="button" class="brand-navy text-white font-bold px-4 py-2.5 rounded-xl text-sm">Search</button>
        </div>
        <div id="trackerResultArea"></div>
      </div>
    </section>

    <!-- Login Boxes Only (Opens Separate Full-Screen Portal Page) -->
    <section id="login-cards" class="max-w-7xl w-full mx-auto px-4 pb-14 grid grid-cols-1 lg:grid-cols-2 gap-6">
      <div class="glass-card rounded-2xl p-6">
        <h2 class="text-xl font-extrabold brand-navy-text mb-1"><i class="fa-solid fa-user-nurse brand-teal-text mr-2"></i>Phlebotomist Login</h2>
        <p class="text-xs text-slate-500 mb-4">Login ke baad naya full-screen portal page open hoga.</p>
        <form id="phlebLoginForm" class="space-y-3">
          <input id="phlebIdInput" type="text" required placeholder="Staff ID (PHL01 or PHL02)" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm" />
          <input id="phlebPassInput" type="password" required placeholder="Password (1234)" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm" />
          <button type="submit" class="w-full brand-navy hover:bg-slate-900 text-white font-bold py-2.5 rounded-xl text-sm">
            Open Phlebotomist Portal Page
          </button>
        </form>
      </div>

      <div class="glass-card rounded-2xl p-6">
        <h2 class="text-xl font-extrabold brand-navy-text mb-1"><i class="fa-solid fa-user-shield brand-crimson-text mr-2"></i>Admin Login</h2>
        <p class="text-xs text-slate-500 mb-4">Login ke baad naya full-screen admin dashboard page open hoga.</p>
        <form id="adminLoginForm" class="space-y-3">
          <input id="adminUserInput" type="text" required placeholder="Admin ID (admin)" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm" />
          <input id="adminPassInput" type="password" required placeholder="Password (admin123)" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm" />
          <button type="submit" class="w-full brand-crimson hover:bg-red-800 text-white font-bold py-2.5 rounded-xl text-sm">
            Open Admin Portal Page
          </button>
        </form>
      </div>
    </section>

    <footer class="brand-navy text-white mt-auto py-5 px-4 text-xs">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
        <span><strong>Rewa Path Labs</strong> — Home Sample Collection &amp; Partner Lab Diagnostics</span>
        <span>UPI &amp; Helpline: <strong>9754386505</strong></span>
      </div>
    </footer>
  </div>

  <!-- SEPARATE FULL-SCREEN PORTAL PAGE (Phlebotomist / Admin) -->
  <div id="portalPage" class="hidden fixed inset-0 z-50 bg-[#f4f7fb] overflow-y-auto">
    <div class="brand-navy text-white sticky top-0 z-10 px-4 py-3.5 shadow">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
        <div>
          <div id="portalTitle" class="text-lg sm:text-xl font-extrabold">Portal</div>
          <div id="portalSubtitle" class="text-xs text-slate-300">Rewa Path Labs Workspace</div>
        </div>
        <button id="portalLogoutBtn" type="button" class="brand-crimson hover:bg-red-800 text-white text-xs sm:text-sm font-bold px-4 py-2 rounded-xl">
          <i class="fa-solid fa-right-from-bracket mr-1.5"></i> Logout &amp; Back to Home
        </button>
      </div>
    </div>

    <div class="max-w-7xl mx-auto px-4 py-6 space-y-6">
      <div id="portalCloudBox" class="hidden bg-blue-50 border border-blue-200 rounded-2xl p-4 space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h3 class="text-sm font-extrabold brand-navy-text"><i class="fa-solid fa-cloud-arrow-up text-blue-700 mr-1.5"></i>Firebase Realtime Database Sync</h3>
          <button id="clearCloudBtn" type="button" class="text-xs font-bold text-red-700 hover:underline">Disconnect</button>
        </div>
        <div class="flex flex-col sm:flex-row gap-2">
          <input id="firebaseUrlInput" type="url" placeholder="https://your-project-default-rtdb.firebaseio.com" class="flex-1 px-3.5 py-2 bg-white border border-slate-300 rounded-xl text-sm" />
          <button id="saveFirebaseUrlBtn" type="button" class="brand-navy text-white font-bold px-4 py-2 rounded-xl text-sm">Connect Cloud</button>
        </div>
      </div>

      <div id="portalContent" class="space-y-4"></div>
    </div>
  </div>

  <script>
    // Helper: Flat 15% discount off market MRP
    function off15(mrp) {
      return Math.round(mrp * 0.85);
    }

    const PACKAGES = [
      {
        id: 'PKG-1',
        name: 'Complete Health Checkup',
        mrp: 2400,
        price: off15(2400),
        icon: 'fa-droplet',
        tests: ['CBC', 'LFT', 'KFT', 'Lipid Profile', 'Thyroid', 'FBS'],
        parameters: [
          { name: 'Hemoglobin', unit: 'g/dL', ref: '13.0 - 17.0' },
          { name: 'Total WBC Count', unit: 'cells/uL', ref: '4000 - 11000' },
          { name: 'Fasting Blood Sugar', unit: 'mg/dL', ref: '70 - 100' },
          { name: 'SGPT (ALT)', unit: 'U/L', ref: '0 - 41' },
          { name: 'Serum Creatinine', unit: 'mg/dL', ref: '0.6 - 1.2' },
          { name: 'Total Cholesterol', unit: 'mg/dL', ref: '< 200' },
          { name: 'TSH', unit: 'uIU/mL', ref: '0.4 - 4.0' }
        ]
      },
      {
        id: 'PKG-2',
        name: 'Diabetes Care Package',
        mrp: 1500,
        price: off15(1500),
        icon: 'fa-heart-pulse',
        tests: ['FBS', 'PPBS', 'HbA1c', 'Lipid Profile', 'Urine R/M'],
        parameters: [
          { name: 'Fasting Blood Sugar', unit: 'mg/dL', ref: '70 - 100' },
          { name: 'HbA1c', unit: '%', ref: '4.0 - 5.6' },
          { name: 'Triglycerides', unit: 'mg/dL', ref: '< 150' }
        ]
      },
      {
        id: 'PKG-3',
        name: 'Thyroid Profile (T3, T4, TSH)',
        mrp: 900,
        price: off15(900),
        icon: 'fa-shield-virus',
        tests: ['Total T3', 'Total T4', 'TSH'],
        parameters: [
          { name: 'Total T3', unit: 'ng/dL', ref: '80 - 200' },
          { name: 'Total T4', unit: 'ug/dL', ref: '5.1 - 14.1' },
          { name: 'TSH', unit: 'uIU/mL', ref: '0.4 - 4.0' }
        ]
      },
      {
        id: 'PKG-4',
        name: 'Liver Function Test (LFT)',
        mrp: 1100,
        price: off15(1100),
        icon: 'fa-vial-virus',
        tests: ['Bilirubin', 'SGOT', 'SGPT', 'ALP', 'Protein'],
        parameters: [
          { name: 'Total Bilirubin', unit: 'mg/dL', ref: '0.2 - 1.2' },
          { name: 'SGOT (AST)', unit: 'U/L', ref: '0 - 40' },
          { name: 'SGPT (ALT)', unit: 'U/L', ref: '0 - 41' },
          { name: 'Alkaline Phosphatase', unit: 'U/L', ref: '40 - 129' }
        ]
      }
    ];

    const TESTS = [
      { id: 'TST-CBC', name: 'CBC (Complete Blood Count)', category: 'Hematology', mrp: 450, unit: 'g/dL', ref: '13-17' },
      { id: 'TST-HB', name: 'Hemoglobin (Hb)', category: 'Hematology', mrp: 180, unit: 'g/dL', ref: '13-17' },
      { id: 'TST-PLT', name: 'Platelet Count', category: 'Hematology', mrp: 250, unit: 'lakh/uL', ref: '1.5-4.5' },
      { id: 'TST-ESR', name: 'ESR', category: 'Hematology', mrp: 180, unit: 'mm/hr', ref: '0-20' },
      { id: 'TST-BG', name: 'Blood Group & Rh Typing', category: 'Hematology', mrp: 200, unit: 'Type', ref: 'A/B/O/AB' },
      { id: 'TST-FBS', name: 'Fasting Blood Sugar (FBS)', category: 'Biochemistry', mrp: 150, unit: 'mg/dL', ref: '70-100' },
      { id: 'TST-PPBS', name: 'Post Prandial Sugar (PPBS)', category: 'Biochemistry', mrp: 150, unit: 'mg/dL', ref: '<140' },
      { id: 'TST-RBS', name: 'Random Blood Sugar (RBS)', category: 'Biochemistry', mrp: 120, unit: 'mg/dL', ref: '70-140' },
      { id: 'TST-HBA1C', name: 'HbA1c (Glycated Hb)', category: 'Biochemistry', mrp: 650, unit: '%', ref: '4.0-5.6' },
      { id: 'TST-KFT', name: 'Kidney Function Test (KFT)', category: 'Biochemistry', mrp: 850, unit: 'mg/dL', ref: '0.6-1.2' },
      { id: 'TST-LIPID', name: 'Lipid Profile', category: 'Biochemistry', mrp: 900, unit: 'mg/dL', ref: '<200' },
      { id: 'TST-UA', name: 'Uric Acid', category: 'Biochemistry', mrp: 250, unit: 'mg/dL', ref: '3.5-7.2' },
      { id: 'TST-CAL', name: 'Serum Calcium', category: 'Biochemistry', mrp: 300, unit: 'mg/dL', ref: '8.5-10.5' },
      { id: 'TST-TSH', name: 'TSH (Thyroid Stimulating)', category: 'Hormones & Thyroid', mrp: 450, unit: 'uIU/mL', ref: '0.4-4.0' },
      { id: 'TST-VITD', name: 'Vitamin D (25-OH)', category: 'Hormones & Thyroid', mrp: 1600, unit: 'ng/mL', ref: '30-100' },
      { id: 'TST-B12', name: 'Vitamin B12', category: 'Hormones & Thyroid', mrp: 1200, unit: 'pg/mL', ref: '211-911' },
      { id: 'TST-TYPH', name: 'Widal (Typhoid)', category: 'Serology & Infection', mrp: 250, unit: 'Titre', ref: '<1:80' },
      { id: 'TST-MAL', name: 'Malaria Antigen (MP Card)', category: 'Serology & Infection', mrp: 350, unit: 'Result', ref: 'Negative' },
      { id: 'TST-DEN', name: 'Dengue NS1 / IgG / IgM', category: 'Serology & Infection', mrp: 1200, unit: 'Result', ref: 'Negative' },
      { id: 'TST-HBS', name: 'HBsAg (Hepatitis B)', category: 'Serology & Infection', mrp: 450, unit: 'Result', ref: 'Negative' },
      { id: 'TST-HCV', name: 'Anti-HCV (Hepatitis C)', category: 'Serology & Infection', mrp: 600, unit: 'Result', ref: 'Negative' },
      { id: 'TST-HIV', name: 'HIV 1 & 2 Screening', category: 'Serology & Infection', mrp: 500, unit: 'Result', ref: 'Negative' },
      { id: 'TST-VDRL', name: 'VDRL / Syphilis', category: 'Serology & Infection', mrp: 300, unit: 'Result', ref: 'Non-Reactive' },
      { id: 'TST-CRP', name: 'CRP Quantitative', category: 'Serology & Infection', mrp: 550, unit: 'mg/L', ref: '<6.0' },
      { id: 'TST-URINE', name: 'Urine Routine & Microscopy', category: 'Clinical Pathology', mrp: 220, unit: 'Report', ref: 'Normal' },
      { id: 'TST-STOOL', name: 'Stool Routine Examination', category: 'Clinical Pathology', mrp: 220, unit: 'Report', ref: 'Normal' }
    ].map(t => ({ ...t, price: off15(t.mrp) }));

    const PHLEBOTOMISTS = [
      { id: 'PHL01', name: 'Phlebotomist 01 (Field Team A)', pass: '1234' },
      { id: 'PHL02', name: 'Phlebotomist 02 (Field Team B)', pass: '1234' }
    ];
    const ADMIN_CREDENTIALS = { id: 'admin', pass: 'admin123' };
    const STAGES = ['Booking Confirmed', 'Phlebotomist Assigned', 'Sample Collected', 'Processing in Lab', 'Report Ready'];

    const STORAGE_KEY_BOOKINGS = 'rewa_path_labs_bookings_v1';
    const STORAGE_KEY_FB_URL = 'rewa_path_labs_firebase_url_v1';

    let bookings = [];
    let portalMode = null;
    let activePhleb = null;
    let selectedPatientBookingId = null;

    function getCatalogItem(id) {
      const pkg = PACKAGES.find(p => p.id === id);
      if (pkg) {
        return { id: pkg.id, name: pkg.name, mrp: pkg.mrp, price: pkg.price, parameters: pkg.parameters };
      }
      const tst = TESTS.find(t => t.id === id) || TESTS[0];
      return { id: tst.id, name: tst.name, mrp: tst.mrp, price: tst.price, parameters: [{ name: tst.name, unit: tst.unit, ref: tst.ref }] };
    }

    function getFirebaseUrl() {
      return (localStorage.getItem(STORAGE_KEY_FB_URL) || '').trim().replace(/\/+$/, '');
    }

    function updateCloudBadge() {
      const badge = document.getElementById('cloudStatusBadge');
      const fbUrl = getFirebaseUrl();
      badge.className = fbUrl
        ? 'px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-emerald-500/20 text-emerald-200 border border-emerald-400/40'
        : 'px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-amber-500/20 text-amber-200 border border-amber-400/40';
      badge.innerHTML = fbUrl
        ? '<i class="fa-solid fa-cloud-check mr-1"></i> Live Cloud Connected'
        : '<i class="fa-solid fa-database mr-1"></i> Local Mode';
    }

    function loadLocalBookings() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY_BOOKINGS);
        bookings = raw ? JSON.parse(raw) : [];
      } catch (e) {
        bookings = [];
      }
    }

    async function saveAllBookings() {
      localStorage.setItem(STORAGE_KEY_BOOKINGS, JSON.stringify(bookings));
      const fbUrl = getFirebaseUrl();
      if (fbUrl) {
        try {
          await fetch(`${fbUrl}/rewa_path_labs/bookings.json`, {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(bookings)
          });
        } catch (err) {
          console.error('Firebase sync error:', err);
        }
      }
      renderAll();
    }

    async function pullFromFirebase() {
      const fbUrl = getFirebaseUrl();
      if (!fbUrl) return;
      try {
        const res = await fetch(`${fbUrl}/rewa_path_labs/bookings.json`);
        if (res.ok) {
          const data = await res.json();
          bookings = Array.isArray(data) ? data : [];
          localStorage.setItem(STORAGE_KEY_BOOKINGS, JSON.stringify(bookings));
          renderAll();
        }
      } catch (err) {
        console.error('Firebase pull error:', err);
      }
    }

    function formatNow() {
      return new Date().toLocaleString('en-IN', {
        day: '2-digit', month: 'short', year: 'numeric', hour: '2-digit', minute: '2-digit', hour12: true
      });
    }

    function renderPackages() {
      const grid = document.getElementById('packagesGrid');
      grid.innerHTML = PACKAGES.map(pkg => `
        <div class="glass-card rounded-2xl p-5 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="w-10 h-10 rounded-xl bg-teal-50 brand-teal-text flex items-center justify-center text-lg">
                <i class="fa-solid ${pkg.icon}"></i>
              </span>
              <span class="text-[11px] font-bold bg-teal-50 text-teal-800 px-2.5 py-1 rounded-full">15% OFF</span>
            </div>
            <h3 class="text-lg font-extrabold brand-navy-text">${pkg.name}</h3>
            <p class="text-xs text-slate-500 mt-1">${pkg.tests.join(', ')}</p>
          </div>
          <div class="mt-5 pt-4 border-t border-slate-100 flex items-center justify-between">
            <div>
              <span class="text-xs line-through text-slate-400 mr-1">₹${pkg.mrp}</span>
              <span class="text-2xl font-extrabold brand-teal-text">₹${pkg.price}</span>
            </div>
            <button type="button" onclick="selectCatalogForBooking('${pkg.id}')" class="brand-navy hover:bg-slate-900 text-white text-xs font-bold px-3.5 py-2 rounded-xl">
              Book →
            </button>
          </div>
        </div>
      `).join('');
    }

    function renderCatalogSelect() {
      const sel = document.getElementById('custItemSelect');
      const pkgOpts = `<optgroup label="Packages (15% Off)">${PACKAGES.map(p => `<option value="${p.id}">${p.name} — ₹${p.price}</option>`).join('')}</optgroup>`;
      const tstOpts = `<optgroup label="Individual Tests (15% Off)">${TESTS.map(t => `<option value="${t.id}">${t.name} — ₹${t.price}</option>`).join('')}</optgroup>`;
      sel.innerHTML = pkgOpts + tstOpts;
      updateSelectedPrice();
    }

    function renderTestsCatalog() {
      const cat = document.getElementById('testCategoryFilter').value;
      const q = document.getElementById('testSearchInput').value.trim().toLowerCase();
      const grid = document.getElementById('testsTableGrid');

      const filtered = TESTS.filter(t => {
        const matchCat = cat === 'ALL' || t.category === cat;
        const matchQ = !q || t.name.toLowerCase().includes(q) || t.category.toLowerCase().includes(q);
        return matchCat && matchQ;
      });

      grid.innerHTML = filtered.map(t => `
        <div class="border border-slate-200 rounded-xl p-3.5 bg-slate-50/70 flex items-center justify-between gap-3">
          <div>
            <div class="text-sm font-extrabold brand-navy-text">${t.name}</div>
            <div class="text-[11px] text-slate-500">${t.category} • Ref: ${t.ref} ${t.unit}</div>
          </div>
          <div class="text-right shrink-0">
            <div class="text-[11px] line-through text-slate-400">₹${t.mrp}</div>
            <div class="text-base font-extrabold brand-teal-text">₹${t.price}</div>
            <button type="button" onclick="selectCatalogForBooking('${t.id}')" class="mt-1 text-[11px] font-bold brand-navy text-white px-2.5 py-1 rounded-lg">
              Book
            </button>
          </div>
        </div>
      `).join('');
    }

    function updateSelectedPrice() {
      const id = document.getElementById('custItemSelect').value;
      const item = getCatalogItem(id);
      document.getElementById('selectedMrpAmount').textContent = `₹${item.mrp}`;
      document.getElementById('selectedItemAmount').textContent = `₹${item.price}`;
    }

    window.selectCatalogForBooking = function(id) {
      document.getElementById('custItemSelect').value = id;
      updateSelectedPrice();
      document.getElementById('booking-section').scrollIntoView({ behavior: 'smooth' });
    };

    function renderStats() {
      document.getElementById('statTotal').textContent = bookings.length;
      document.getElementById('statCollected').textContent = bookings.filter(b => STAGES.indexOf(b.stage) >= STAGES.indexOf('Sample Collected')).length;
      document.getElementById('statPendingPay').textContent = bookings.filter(b => b.paymentStatus !== 'Paid').length;
      document.getElementById('statReports').textContent = bookings.filter(b => b.stage === 'Report Ready').length;
    }

    function renderTracker(queryText = '') {
      const area = document.getElementById('trackerResultArea');
      const q = (queryText || '').trim().toLowerCase();
      let match = null;

      if (q) {
        match = bookings.find(b => b.id.toLowerCase().includes(q) || b.name.toLowerCase().includes(q) || b.phone.toLowerCase().includes(q));
        if (match) selectedPatientBookingId = match.id;
      } else if (selectedPatientBookingId) {
        match = bookings.find(b => b.id === selectedPatientBookingId) || null;
      }

      if (!match) {
        area.innerHTML = `<div class="text-center py-8 px-4 bg-slate-50 rounded-xl border border-dashed border-slate-300 text-xs text-slate-500">
          ${q ? `No booking found for "${escapeHtml(queryText)}".` : 'Search using Patient Name, Mobile Number, or Booking ID.'}
        </div>`;
        return;
      }

      const stageIdx = STAGES.indexOf(match.stage);
      const waText = encodeURIComponent(`Namaste ${match.name}, Rewa Path Labs update (${match.id}): ${match.stage} | ${match.paymentMethod} - ${match.paymentStatus}. Helpline: 9754386505.`);

      area.innerHTML = `
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-4">
          <div class="flex flex-wrap items-start justify-between gap-2">
            <div>
              <div class="text-xs font-extrabold brand-teal-text">${match.id}</div>
              <h3 class="text-lg font-extrabold brand-navy-text">${escapeHtml(match.name)} (${match.age}Y / ${match.gender})</h3>
              <div class="text-xs text-slate-600">${match.phone} • ${escapeHtml(match.address)}</div>
            </div>
            <div class="text-right">
              <div class="text-xs font-extrabold brand-navy-text">${escapeHtml(match.packageName)} (₹${match.amount})</div>
              <span class="inline-block mt-1 text-[11px] font-bold px-2.5 py-0.5 rounded-full ${match.paymentStatus === 'Paid' ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-800'}">
                ${match.paymentMethod} • ${match.paymentStatus}
              </span>
            </div>
          </div>

          <div class="bg-white rounded-xl p-3 border border-slate-200">
            ${STAGES.map((st, idx) => {
              const done = idx <= stageIdx;
              const ts = (match.stageTimestamps && match.stageTimestamps[st]) || 'Pending';
              return `<div class="flex items-center justify-between py-1.5 border-b border-slate-100 last:border-none text-xs">
                <span class="font-bold ${done ? 'brand-navy-text' : 'text-slate-400'}">${done ? '✓ ' : ''}${st}</span>
                <span class="text-slate-500">${ts}</span>
              </div>`;
            }).join('')}
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2">
            <a href="https://wa.me/91${match.phone}?text=${waText}" target="_blank" rel="noopener" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-3.5 py-2 rounded-xl">
              <i class="fa-brands fa-whatsapp mr-1"></i> WhatsApp Alert
            </a>
            ${match.stage === 'Report Ready'
              ? `<button type="button" onclick="downloadReportPdf('${match.id}')" class="brand-navy text-white text-xs font-bold px-4 py-2 rounded-xl"><i class="fa-solid fa-file-pdf mr-1"></i> Download PDF</button>`
              : `<span class="text-xs text-slate-500 bg-white px-3 py-2 rounded-xl border">PDF ready after publish</span>`
            }
          </div>
        </div>`;
    }

    function openPortalPage(mode, phlebObj = null) {
      portalMode = mode;
      activePhleb = phlebObj;
      document.getElementById('mainSiteWrapper').classList.add('hidden');
      document.getElementById('portalPage').classList.remove('hidden');
      window.scrollTo(0, 0);

      if (mode === 'phleb') {
        document.getElementById('portalTitle').textContent = `Phlebotomist Portal — ${phlebObj.name}`;
        document.getElementById('portalSubtitle').textContent = `Staff ID: ${phlebObj.id} • Assigned Locations, Payment & Sample Collection`;
        document.getElementById('portalCloudBox').classList.add('hidden');
      } else {
        document.getElementById('portalTitle').textContent = 'Admin Control Portal — Rewa Path Labs';
        document.getElementById('portalSubtitle').textContent = 'Assign Staff, Update Payment/Stage, Enter Test Values & Publish Reports';
        document.getElementById('portalCloudBox').classList.remove('hidden');
        document.getElementById('firebaseUrlInput').value = getFirebaseUrl();
      }
      renderPortalContent();
    }

    function renderPortalContent() {
      const container = document.getElementById('portalContent');
      if (!portalMode) return;

      if (portalMode === 'phleb') {
        const assigned = bookings.filter(b => b.assignedPhleb === activePhleb.id);
        if (assigned.length === 0) {
          container.innerHTML = `<div class="glass-card rounded-2xl p-6 text-sm text-slate-600">No patients currently assigned to <strong>${activePhleb.name}</strong>.</div>`;
          return;
        }
        container.innerHTML = assigned.map(b => `
          <div class="glass-card rounded-2xl p-5 space-y-3">
            <div class="flex flex-wrap items-start justify-between gap-2">
              <div>
                <div class="text-xs font-extrabold brand-teal-text">${b.id} • ${escapeHtml(b.packageName)} (₹${b.amount})</div>
                <h3 class="text-lg font-extrabold brand-navy-text">${escapeHtml(b.name)} (${b.age}Y / ${b.gender}) — ${b.phone}</h3>
                <div class="text-xs font-semibold text-blue-900 mt-1"><i class="fa-solid fa-location-dot mr-1"></i> ${escapeHtml(b.address)}</div>
              </div>
              <span class="text-xs font-bold px-3 py-1 rounded-full ${b.paymentStatus === 'Paid' ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-800'}">
                ${b.paymentMethod}: ${b.paymentStatus}
              </span>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 pt-2 border-t border-slate-200">
              <select id="pStage_${b.id}" class="px-3 py-2 border border-slate-300 rounded-xl text-xs font-bold bg-white">
                ${STAGES.map(st => `<option value="${st}" ${b.stage === st ? 'selected' : ''}>${st}</option>`).join('')}
              </select>
              <select id="pPay_${b.id}" class="px-3 py-2 border border-slate-300 rounded-xl text-xs font-bold bg-white">
                <option value="Pending" ${b.paymentStatus === 'Pending' ? 'selected' : ''}>Payment: Pending</option>
                <option value="Paid" ${b.paymentStatus === 'Paid' ? 'selected' : ''}>Payment: Paid</option>
              </select>
              <button type="button" onclick="phlebSave('${b.id}')" class="brand-navy text-white font-bold py-2 px-4 rounded-xl text-xs">Save Update</button>
            </div>
          </div>
        `).join('');
        return;
      }

      if (bookings.length === 0) {
        container.innerHTML = `<div class="glass-card rounded-2xl p-6 text-sm text-slate-600">No bookings yet.</div>`;
        return;
      }

      container.innerHTML = bookings.map(b => {
        const item = getCatalogItem(b.packageId);
        const vals = b.reportValues || {};
        return `
          <div class="glass-card rounded-2xl p-5 space-y-4">
            <div class="flex flex-wrap items-start justify-between gap-2 border-b border-slate-100 pb-3">
              <div>
                <div class="text-xs font-extrabold brand-teal-text">${b.id} • ${b.createdAt}</div>
                <h3 class="text-lg font-extrabold brand-navy-text">${escapeHtml(b.name)} (${b.age}Y / ${b.gender}) — ${b.phone}</h3>
                <div class="text-xs text-slate-600">${escapeHtml(b.address)}</div>
              </div>
              <div class="text-right">
                <div class="text-sm font-extrabold brand-navy-text">${escapeHtml(b.packageName)} — ₹${b.amount}</div>
                <div class="text-xs font-bold ${b.paymentStatus === 'Paid' ? 'text-emerald-700' : 'text-amber-700'}">${b.paymentMethod} • ${b.paymentStatus}</div>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-4 gap-2.5">
              <select id="aPhleb_${b.id}" class="px-3 py-2 border border-slate-300 rounded-xl text-xs bg-white">
                <option value="">-- Assign Staff --</option>
                ${PHLEBOTOMISTS.map(p => `<option value="${p.id}" ${b.assignedPhleb === p.id ? 'selected' : ''}>${p.name}</option>`).join('')}
              </select>
              <select id="aStage_${b.id}" class="px-3 py-2 border border-slate-300 rounded-xl text-xs bg-white">
                ${STAGES.map(st => `<option value="${st}" ${b.stage === st ? 'selected' : ''}>${st}</option>`).join('')}
              </select>
              <select id="aPay_${b.id}" class="px-3 py-2 border border-slate-300 rounded-xl text-xs bg-white">
                <option value="Pending" ${b.paymentStatus === 'Pending' ? 'selected' : ''}>Pending</option>
                <option value="Paid" ${b.paymentStatus === 'Paid' ? 'selected' : ''}>Paid</option>
              </select>
              <button type="button" onclick="adminSaveMeta('${b.id}')" class="brand-navy text-white font-bold py-2 px-3 rounded-xl text-xs">Save Assignment</button>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2.5 pt-2 border-t border-slate-100">
              ${item.parameters.map((p, idx) => `
                <div class="bg-slate-50 p-2.5 rounded-xl border">
                  <div class="text-[11px] font-bold brand-navy-text">${p.name}</div>
                  <div class="text-[10px] text-slate-500 mb-1">Ref: ${p.ref} ${p.unit}</div>
                  <input id="rval_${b.id}_${idx}" type="text" value="${escapeHtml(String(vals[p.name] || ''))}" placeholder="Enter value" class="w-full px-2 py-1.5 bg-white border rounded-lg text-xs" />
                </div>
              `).join('')}
            </div>

            <div class="flex flex-wrap gap-2">
              <button type="button" onclick="adminSaveReport('${b.id}', false)" class="bg-slate-800 text-white font-bold px-4 py-2 rounded-xl text-xs">Save Values</button>
              <button type="button" onclick="adminSaveReport('${b.id}', true)" class="bg-emerald-600 text-white font-bold px-4 py-2 rounded-xl text-xs">Publish Report (Ready)</button>
            </div>
          </div>`;
      }).join('');
    }

    window.phlebSave = async function(id) {
      const b = bookings.find(x => x.id === id && x.assignedPhleb === activePhleb.id);
      if (!b) return;
      b.stage = document.getElementById(`pStage_${id}`).value;
      b.paymentStatus = document.getElementById(`pPay_${id}`).value;
      b.stageTimestamps[b.stage] = formatNow();
      await saveAllBookings();
      alert('Updated.');
    };

    window.adminSaveMeta = async function(id) {
      const b = bookings.find(x => x.id === id);
      if (!b) return;
      const newPhleb = document.getElementById(`aPhleb_${id}`).value;
      const newStage = document.getElementById(`aStage_${id}`).value;
      const newPay = document.getElementById(`aPay_${id}`).value;
      if (newPhleb && b.assignedPhleb !== newPhleb) {
        b.assignedPhleb = newPhleb;
        b.stageTimestamps['Phlebotomist Assigned'] = formatNow();
      }
      b.stage = newStage;
      b.paymentStatus = newPay;
      b.stageTimestamps[newStage] = formatNow();
      await saveAllBookings();
      alert('Saved.');
    };

    window.adminSaveReport = async function(id, publish) {
      const b = bookings.find(x => x.id === id);
      if (!b) return;
      const item = getCatalogItem(b.packageId);
      const vals = {};
      item.parameters.forEach((p, idx) => {
        const el = document.getElementById(`rval_${id}_${idx}`);
        if (el) vals[p.name] = el.value.trim();
      });
      b.reportValues = vals;
      if (publish) {
        b.stage = 'Report Ready';
        b.stageTimestamps['Report Ready'] = formatNow();
      }
      await saveAllBookings();
      alert(publish ? 'Report Published!' : 'Values Saved!');
    };

    window.downloadReportPdf = function(id) {
      const b = bookings.find(x => x.id === id);
      if (!b) return;
      const item = getCatalogItem(b.packageId);
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF();

      doc.setFillColor(11, 37, 69);
      doc.rect(0, 0, 210, 30, 'F');
      doc.setTextColor(255, 255, 255);
      doc.setFontSize(17);
      doc.text('REWA PATH LABS', 14, 15);
      doc.setFontSize(9);
      doc.text('Trusted Diagnostics & Home Sample Collection | Helpline: 9754386505', 14, 24);

      doc.setTextColor(11, 37, 69);
      doc.setFontSize(10);
      doc.text(`Booking ID: ${b.id}   |   Patient: ${b.name} (${b.age}Y / ${b.gender})`, 14, 42);
      doc.text(`Phone: ${b.phone}   |   Test/Package: ${b.packageName}`, 14, 50);

      let y = 65;
      item.parameters.forEach(p => {
        const v = (b.reportValues && b.reportValues[p.name]) || 'Pending';
        doc.text(`${p.name}: ${v} ${p.unit}  (Ref: ${p.ref})`, 14, y);
        y += 8;
      });
      doc.save(`Rewa_Path_Labs_${b.id}.pdf`);
    };

    function escapeHtml(str) {
      return String(str || '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
    }

    document.getElementById('custItemSelect').addEventListener('change', updateSelectedPrice);
    document.getElementById('testCategoryFilter').addEventListener('change', renderTestsCatalog);
    document.getElementById('testSearchInput').addEventListener('input', renderTestsCatalog);

    document.getElementById('bookingForm').addEventListener('submit', async function(e) {
      e.preventDefault();
      const item = getCatalogItem(document.getElementById('custItemSelect').value);
      const nowStr = formatNow();
      const bookingId = 'RPL-' + Math.floor(100000 + Math.random() * 900000);
      const name = document.getElementById('custName').value.trim();
      const phone = document.getElementById('custPhone').value.trim();
      const age = document.getElementById('custAge').value.trim();
      const gender = document.getElementById('custGender').value;
      const address = document.getElementById('custAddress').value.trim();
      const payMethod = document.querySelector('input[name="payMethod"]:checked').value;

      bookings.unshift({
        id: bookingId, name, phone, age, gender,
        packageId: item.id, packageName: item.name, amount: item.price,
        address, paymentMethod: payMethod, paymentStatus: 'Pending',
        stage: 'Booking Confirmed', assignedPhleb: '', createdAt: nowStr,
        stageTimestamps: { 'Booking Confirmed': nowStr }, reportValues: {}
      });

      selectedPatientBookingId = bookingId;
      await saveAllBookings();

      const box = document.getElementById('bookingSuccessBox');
      box.classList.remove('hidden');
      box.innerHTML = `<strong>Booking Confirmed!</strong> ID: <strong>${bookingId}</strong> • ${escapeHtml(item.name)} (₹${item.price}) • Pay via UPI <strong>9754386505</strong> or COD.`;
      document.getElementById('bookingForm').reset();
      updateSelectedPrice();
      renderTracker(bookingId);
    });

    document.getElementById('quickLookupForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const q = document.getElementById('quickLookupInput').value.trim();
      document.getElementById('trackerSearchInput').value = q;
      renderTracker(q);
      document.getElementById('report-tracker').scrollIntoView({ behavior: 'smooth' });
    });

    document.getElementById('trackerSearchBtn').addEventListener('click', function() {
      renderTracker(document.getElementById('trackerSearchInput').value.trim());
    });

    document.getElementById('phlebLoginForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const id = document.getElementById('phlebIdInput').value.trim().toUpperCase();
      const pass = document.getElementById('phlebPassInput').value.trim();
      const found = PHLEBOTOMISTS.find(p => p.id === id && p.pass === pass);
      if (!found) return alert('Invalid Phlebotomist ID or Password.');
      document.getElementById('phlebLoginForm').reset();
      openPortalPage('phleb', found);
    });

    document.getElementById('adminLoginForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const u = document.getElementById('adminUserInput').value.trim();
      const p = document.getElementById('adminPassInput').value.trim();
      if (u !== ADMIN_CREDENTIALS.id || p !== ADMIN_CREDENTIALS.pass) return alert('Invalid Admin credentials.');
      document.getElementById('adminLoginForm').reset();
      openPortalPage('admin', null);
    });

    document.getElementById('portalLogoutBtn').addEventListener('click', function() {
      portalMode = null;
      activePhleb = null;
      document.getElementById('portalPage').classList.add('hidden');
      document.getElementById('mainSiteWrapper').classList.remove('hidden');
    });

    document.getElementById('saveFirebaseUrlBtn').addEventListener('click', async function() {
      const url = document.getElementById('firebaseUrlInput').value.trim().replace(/\/+$/, '');
      if (!url.startsWith('https://')) return alert('Enter valid https:// Firebase Realtime DB URL.');
      localStorage.setItem(STORAGE_KEY_FB_URL, url);
      updateCloudBadge();
      await pullFromFirebase();
      alert('Cloud connected!');
    });

    document.getElementById('clearCloudBtn').addEventListener('click', function() {
      localStorage.removeItem(STORAGE_KEY_FB_URL);
      document.getElementById('firebaseUrlInput').value = '';
      updateCloudBadge();
    });

    function renderAll() {
      renderStats();
      renderTracker();
      renderPortalContent();
    }

    loadLocalBookings();
    renderPackages();
    renderTestsCatalog();
    renderCatalogSelect();
    updateCloudBadge();
    renderAll();
    pullFromFirebase();
    setInterval(pullFromFirebase, 15000);
  </script>
</body>
</html>
