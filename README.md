<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Rewa Pathology — Diagnostics & Home Collection</title>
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
          <span><i class="fa-solid fa-location-dot text-teal-400 mr-1"></i> Rewa &amp; Bhopal Home Collection</span>
          <span><i class="fa-solid fa-clock text-amber-300 mr-1"></i> 7 AM – 9 PM</span>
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
        <a href="#home" class="flex items-center gap-3">
          <svg class="w-12 h-12 shrink-0" viewBox="0 0 64 64" fill="none">
            <rect x="3" y="3" width="58" height="58" rx="16" fill="#0b2545"/>
            <path d="M16 42L24 31L29 37L36 22L41 32H49" stroke="#2dd4bf" stroke-width="3" stroke-linecap="round"/>
            <path d="M21 20H30.5C34.2 20 37 22.3 37 25.8C37 29.3 34.2 31.6 30.5 31.6H21V20Z" stroke="white" stroke-width="2.6"/>
            <path d="M21 31.6V45M30.5 31.6L38 45" stroke="white" stroke-width="2.6" stroke-linecap="round"/>
            <path d="M46 14C46 14 41.5 19.5 41.5 22.5C41.5 25 43.5 27 46 27C48.5 27 50.5 25 50.5 22.5C50.5 19.5 46 14 46 14Z" fill="#ef4444"/>
          </svg>
          <div>
            <div class="text-xl sm:text-2xl font-extrabold tracking-tight leading-none">
              <span class="brand-navy-text">Rewa</span> <span class="brand-teal-text">Pathology</span>
            </div>
            <div class="text-[11px] font-semibold text-slate-500 mt-0.5">Flat 15% Off Market Rates • Partner Lab Network</div>
          </div>
        </a>

        <nav class="hidden lg:flex items-center gap-6 text-sm font-semibold text-slate-700">
          <a href="#home" class="hover:text-[#0b2545]">Home</a>
          <a href="#packages" class="hover:text-[#0b2545]">Packages</a>
          <a href="#all-tests" class="hover:text-[#0b2545]">Test Menu</a>
          <a href="#booking-section" class="hover:text-[#0b2545]">Book Test</a>
          <a href="#report-tracker" class="hover:text-[#0b2545]">Reports</a>
          <a href="#login-cards" class="hover:text-[#0b2545]">Staff &amp; Admin</a>
        </nav>

        <div class="flex items-center gap-2">
          <a href="#booking-section" class="brand-crimson hover:bg-red-800 text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-lg shadow">Book Test</a>
          <a href="#report-tracker" class="brand-navy hover:bg-slate-900 text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-lg shadow">Download Report</a>
        </div>
      </div>
    </header>

    <!-- Hero (Lal PathLabs style Quick Search + Report Lookup) -->
    <section id="home" class="bg-gradient-to-br from-[#0b2545] via-[#133a63] to-[#0f766e] text-white py-10 px-4">
      <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
        <div class="lg:col-span-7 space-y-4">
          <span class="inline-flex items-center gap-2 bg-white/10 border border-white/20 text-teal-200 text-xs font-bold px-3.5 py-1.5 rounded-full">
            <i class="fa-solid fa-percent"></i> 15% Less Than Market MRP • Home &amp; Lab Collection
          </span>
          <h1 class="text-3xl sm:text-5xl font-extrabold leading-tight">
            Rewa <span class="text-teal-300">Pathology</span><br />
            Smart Diagnostics &amp; Reporting
          </h1>
          <p class="text-slate-100 text-sm sm:text-base max-w-2xl">
            Tests &amp; packages book karein <strong>UPI (9754386505)</strong> ya <strong>COD</strong> se, live stage track karein, aur interpretation ke saath PDF report download karein.
          </p>
        </div>

        <div class="lg:col-span-5 bg-white text-[#0b2545] rounded-2xl p-6 shadow-2xl">
          <h2 class="text-lg font-extrabold mb-3"><i class="fa-solid fa-file-arrow-down brand-teal-text mr-1.5"></i> Download Report / Track Visit</h2>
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

    <!-- Packages -->
    <section id="packages" class="max-w-7xl w-full mx-auto px-4 py-10">
      <div class="flex flex-wrap items-end justify-between gap-2 mb-6">
        <div>
          <span class="text-xs font-extrabold uppercase tracking-wider brand-teal-text">Health Checkups</span>
          <h2 class="text-2xl sm:text-3xl font-extrabold brand-navy-text">Popular Packages (15% Off)</h2>
        </div>
      </div>
      <div id="packagesGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-5"></div>
    </section>

    <!-- Test Menu (Search + Category + Custom Added Tests) -->
    <section id="all-tests" class="max-w-7xl w-full mx-auto px-4 pb-10">
      <div class="glass-card rounded-2xl p-6 space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-200 pb-4">
          <div>
            <span class="text-xs font-extrabold uppercase tracking-wider brand-teal-text">Test Directory</span>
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
              <option value="Custom">Custom Added</option>
            </select>
            <input id="testSearchInput" type="text" placeholder="Search test (CBC, Sugar, TSH...)" class="flex-1 sm:w-64 px-3.5 py-2 border border-slate-300 rounded-xl text-xs sm:text-sm" />
          </div>
        </div>
        <div id="testsTableGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3.5"></div>
      </div>
    </section>

    <!-- Booking + Tracker -->
    <section class="max-w-7xl w-full mx-auto px-4 pb-12 grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
      <div id="booking-section" class="lg:col-span-6 glass-card rounded-2xl p-6">
        <h2 class="text-xl font-extrabold brand-navy-text border-b border-slate-200 pb-3 mb-5">Book Test / Package</h2>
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
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <select id="collectionMode" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm bg-white">
              <option value="Home Collection">Home Collection</option>
              <option value="Lab Visit">Lab Visit</option>
            </select>
            <input id="custAddress" type="text" required placeholder="Address / Locality *" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm" />
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-xs font-extrabold text-slate-700 uppercase">Payable (15% Off)</span>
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

    <!-- Login Cards (Opens Separate Full-Screen Portal Page) -->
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
        <p class="text-xs text-slate-500 mb-4">Test/Package builder, reporting &amp; advance interpretation ke liye.</p>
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
        <span><strong>Rewa Pathology</strong> — Partner Lab Diagnostics &amp; Home Collection</span>
        <span>UPI &amp; Helpline: <strong>9754386505</strong></span>
      </div>
    </footer>
  </div>

  <!-- SEPARATE FULL-SCREEN PORTAL PAGE -->
  <div id="portalPage" class="hidden fixed inset-0 z-50 bg-[#f4f7fb] overflow-y-auto">
    <div class="brand-navy text-white sticky top-0 z-10 px-4 py-3.5 shadow">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
        <div>
          <div id="portalTitle" class="text-lg sm:text-xl font-extrabold">Portal</div>
          <div id="portalSubtitle" class="text-xs text-slate-300">Rewa Pathology Workspace</div>
        </div>
        <button id="portalLogoutBtn" type="button" class="brand-crimson hover:bg-red-800 text-white text-xs sm:text-sm font-bold px-4 py-2 rounded-xl">
          <i class="fa-solid fa-right-from-bracket mr-1.5"></i> Logout &amp; Back to Home
        </button>
      </div>
    </div>

    <div class="max-w-7xl mx-auto px-4 py-6 space-y-6">
      <!-- Admin Tools: Add New Test + Add New Package + Cloud Sync -->
      <div id="adminBuilderSection" class="hidden space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <!-- Add New Test + Parameters -->
          <div class="glass-card rounded-2xl p-5 space-y-3">
            <h3 class="text-base font-extrabold brand-navy-text"><i class="fa-solid fa-flask-vial brand-teal-text mr-1.5"></i>Add New Test &amp; Values</h3>
            <form id="addTestForm" class="space-y-2.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                <input id="newTestName" type="text" required placeholder="Test Name (e.g. Ferritin)" class="px-3 py-2 border rounded-xl text-xs" />
                <select id="newTestCat" class="px-3 py-2 border rounded-xl text-xs bg-white">
                  <option value="Biochemistry">Biochemistry</option>
                  <option value="Hematology">Hematology</option>
                  <option value="Hormones & Thyroid">Hormones &amp; Thyroid</option>
                  <option value="Serology & Infection">Serology &amp; Infection</option>
                  <option value="Clinical Pathology">Clinical Pathology</option>
                  <option value="Custom">Custom</option>
                </select>
              </div>
              <div class="grid grid-cols-2 gap-2">
                <input id="newTestMrp" type="number" min="10" required placeholder="Market MRP (e.g. 800)" class="px-3 py-2 border rounded-xl text-xs" />
                <input id="newTestPrice" type="number" min="1" placeholder="Your Rate (blank = 15% off)" class="px-3 py-2 border rounded-xl text-xs" />
              </div>
              <input id="newTestParams" type="text" required placeholder="Parameters: Name|Unit|Ref (comma separated, e.g. Ferritin|ng/mL|30-400)" class="w-full px-3 py-2 border rounded-xl text-xs" />
              <button type="submit" class="w-full brand-teal text-white font-bold py-2 rounded-xl text-xs">+ Save New Test to Catalog</button>
            </form>
          </div>

          <!-- Add New Package -->
          <div class="glass-card rounded-2xl p-5 space-y-3">
            <h3 class="text-base font-extrabold brand-navy-text"><i class="fa-solid fa-box-open brand-crimson-text mr-1.5"></i>Add New Health Package</h3>
            <form id="addPackageForm" class="space-y-2.5">
              <input id="newPkgName" type="text" required placeholder="Package Name (e.g. Full Body Fever Panel)" class="w-full px-3 py-2 border rounded-xl text-xs" />
              <div class="grid grid-cols-2 gap-2">
                <input id="newPkgMrp" type="number" min="50" required placeholder="Market MRP (e.g. 2000)" class="px-3 py-2 border rounded-xl text-xs" />
                <input id="newPkgPrice" type="number" min="1" placeholder="Your Rate (blank = 15% off)" class="px-3 py-2 border rounded-xl text-xs" />
              </div>
              <input id="newPkgTests" type="text" required placeholder="Tests included (e.g. CBC, Dengue, Malaria, Typhoid)" class="w-full px-3 py-2 border rounded-xl text-xs" />
              <input id="newPkgParams" type="text" required placeholder="Parameters: Name|Unit|Ref (e.g. Hb|g/dL|13-17, Platelets|lakh/uL|1.5-4.5)" class="w-full px-3 py-2 border rounded-xl text-xs" />
              <button type="submit" class="w-full brand-navy text-white font-bold py-2 rounded-xl text-xs">+ Save New Package</button>
            </form>
          </div>
        </div>

        <!-- Cloud Sync -->
        <div class="bg-blue-50 border border-blue-200 rounded-2xl p-4 space-y-2.5">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-sm font-extrabold brand-navy-text"><i class="fa-solid fa-cloud-arrow-up text-blue-700 mr-1.5"></i>Firebase Realtime Database Sync</h3>
            <button id="clearCloudBtn" type="button" class="text-xs font-bold text-red-700 hover:underline">Disconnect</button>
          </div>
          <div class="flex flex-col sm:flex-row gap-2">
            <input id="firebaseUrlInput" type="url" placeholder="https://your-project-default-rtdb.firebaseio.com" class="flex-1 px-3.5 py-2 bg-white border border-slate-300 rounded-xl text-sm" />
            <button id="saveFirebaseUrlBtn" type="button" class="brand-navy text-white font-bold px-4 py-2 rounded-xl text-sm">Connect Cloud</button>
          </div>
        </div>
      </div>

      <div id="portalContent" class="space-y-4"></div>
    </div>
  </div>

  <script>
    function off15(mrp) { return Math.round(mrp * 0.85); }

    const DEFAULT_PACKAGES = [
      {
        id: 'PKG-1', name: 'Complete Health Checkup', mrp: 2400, price: off15(2400), icon: 'fa-droplet',
        tests: ['CBC', 'LFT', 'KFT', 'Lipid', 'Thyroid'],
        parameters: [
          { name: 'Hemoglobin', unit: 'g/dL', ref: '13.0 - 17.0' },
          { name: 'Fasting Blood Sugar', unit: 'mg/dL', ref: '70 - 100' },
          { name: 'SGPT (ALT)', unit: 'U/L', ref: '0 - 41' },
          { name: 'Serum Creatinine', unit: 'mg/dL', ref: '0.6 - 1.2' },
          { name: 'TSH', unit: 'uIU/mL', ref: '0.4 - 4.0' }
        ]
      },
      {
        id: 'PKG-2', name: 'Diabetes Care Panel', mrp: 1500, price: off15(1500), icon: 'fa-heart-pulse',
        tests: ['FBS', 'PPBS', 'HbA1c', 'Lipid'],
        parameters: [
          { name: 'Fasting Blood Sugar', unit: 'mg/dL', ref: '70 - 100' },
          { name: 'HbA1c', unit: '%', ref: '4.0 - 5.6' }
        ]
      }
    ];

    const DEFAULT_TESTS = [
      { id: 'TST-CBC', name: 'CBC (Complete Blood Count)', category: 'Hematology', mrp: 450, price: off15(450), parameters: [{ name: 'Hemoglobin', unit: 'g/dL', ref: '13-17' }, { name: 'Total WBC', unit: 'cells/uL', ref: '4000-11000' }, { name: 'Platelets', unit: 'lakh/uL', ref: '1.5-4.5' }] },
      { id: 'TST-FBS', name: 'Fasting Blood Sugar (FBS)', category: 'Biochemistry', mrp: 150, price: off15(150), parameters: [{ name: 'Glucose Fasting', unit: 'mg/dL', ref: '70-100' }] },
      { id: 'TST-HBA1C', name: 'HbA1c', category: 'Biochemistry', mrp: 650, price: off15(650), parameters: [{ name: 'HbA1c', unit: '%', ref: '4.0-5.6' }] },
      { id: 'TST-TSH', name: 'TSH (Thyroid)', category: 'Hormones & Thyroid', mrp: 450, price: off15(450), parameters: [{ name: 'TSH', unit: 'uIU/mL', ref: '0.4-4.0' }] },
      { id: 'TST-VITD', name: 'Vitamin D (25-OH)', category: 'Hormones & Thyroid', mrp: 1600, price: off15(1600), parameters: [{ name: '25-OH Vitamin D', unit: 'ng/mL', ref: '30-100' }] },
      { id: 'TST-DEN', name: 'Dengue NS1 / IgG / IgM', category: 'Serology & Infection', mrp: 1200, price: off15(1200), parameters: [{ name: 'Dengue NS1', unit: 'Result', ref: 'Negative' }] }
    ];

    const PHLEBOTOMISTS = [
      { id: 'PHL01', name: 'Phlebotomist 01 (Field Team A)', pass: '1234' },
      { id: 'PHL02', name: 'Phlebotomist 02 (Field Team B)', pass: '1234' }
    ];
    const ADMIN_CREDENTIALS = { id: 'admin', pass: 'admin123' };
    const STAGES = ['Booking Confirmed', 'Phlebotomist Assigned', 'Sample Collected', 'Processing in Lab', 'Report Ready'];

    const KEY_BOOKINGS = 'rewa_path_bookings_v2';
    const KEY_TESTS = 'rewa_path_tests_v2';
    const KEY_PKGS = 'rewa_path_pkgs_v2';
    const KEY_FB = 'rewa_path_fb_url_v2';

    let bookings = [];
    let testsCatalog = [];
    let packagesCatalog = [];
    let portalMode = null;
    let activePhleb = null;
    let selectedPatientBookingId = null;

    function parseParamsString(str, fallbackName) {
      const parts = String(str || '').split(',').map(s => s.trim()).filter(Boolean);
      if (!parts.length) return [{ name: fallbackName, unit: '', ref: '' }];
      return parts.map(p => {
        const [name, unit = '', ref = ''] = p.split('|').map(x => x.trim());
        return { name: name || fallbackName, unit, ref };
      });
    }

    function loadCatalogAndBookings() {
      try {
        const tRaw = localStorage.getItem(KEY_TESTS);
        const pRaw = localStorage.getItem(KEY_PKGS);
        const bRaw = localStorage.getItem(KEY_BOOKINGS);
        testsCatalog = tRaw ? JSON.parse(tRaw) : DEFAULT_TESTS;
        packagesCatalog = pRaw ? JSON.parse(pRaw) : DEFAULT_PACKAGES;
        bookings = bRaw ? JSON.parse(bRaw) : [];
      } catch (e) {
        testsCatalog = DEFAULT_TESTS;
        packagesCatalog = DEFAULT_PACKAGES;
        bookings = [];
      }
    }

    function getFirebaseUrl() {
      return (localStorage.getItem(KEY_FB) || '').trim().replace(/\/+$/, '');
    }

    function updateCloudBadge() {
      const badge = document.getElementById('cloudStatusBadge');
      const fbUrl = getFirebaseUrl();
      badge.className = fbUrl
        ? 'px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-emerald-500/20 text-emerald-200 border border-emerald-400/40'
        : 'px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-amber-500/20 text-amber-200 border border-amber-400/40';
      badge.innerHTML = fbUrl ? '<i class="fa-solid fa-cloud-check mr-1"></i> Live Cloud' : '<i class="fa-solid fa-database mr-1"></i> Local Mode';
    }

    async function syncAllState() {
      localStorage.setItem(KEY_TESTS, JSON.stringify(testsCatalog));
      localStorage.setItem(KEY_PKGS, JSON.stringify(packagesCatalog));
      localStorage.setItem(KEY_BOOKINGS, JSON.stringify(bookings));
      const fbUrl = getFirebaseUrl();
      if (fbUrl) {
        try {
          await fetch(`${fbUrl}/rewa_pathology.json`, {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ tests: testsCatalog, packages: packagesCatalog, bookings })
          });
        } catch (err) { console.error(err); }
      }
      renderAll();
    }

    async function pullCloudState() {
      const fbUrl = getFirebaseUrl();
      if (!fbUrl) return;
      try {
        const res = await fetch(`${fbUrl}/rewa_pathology.json`);
        if (!res.ok) return;
        const data = await res.json();
        if (data && typeof data === 'object') {
          if (Array.isArray(data.tests) && data.tests.length) testsCatalog = data.tests;
          if (Array.isArray(data.packages) && data.packages.length) packagesCatalog = data.packages;
          if (Array.isArray(data.bookings)) bookings = data.bookings;
          localStorage.setItem(KEY_TESTS, JSON.stringify(testsCatalog));
          localStorage.setItem(KEY_PKGS, JSON.stringify(packagesCatalog));
          localStorage.setItem(KEY_BOOKINGS, JSON.stringify(bookings));
          renderAll();
        }
      } catch (err) { console.error(err); }
    }

    function getCatalogItem(id) {
      const pkg = packagesCatalog.find(p => p.id === id);
      if (pkg) return { id: pkg.id, name: pkg.name, mrp: pkg.mrp, price: pkg.price, parameters: pkg.parameters || [] };
      const tst = testsCatalog.find(t => t.id === id) || testsCatalog[0];
      return { id: tst.id, name: tst.name, mrp: tst.mrp, price: tst.price, parameters: tst.parameters || [] };
    }

    function formatNow() {
      return new Date().toLocaleString('en-IN', { day: '2-digit', month: 'short', year: 'numeric', hour: '2-digit', minute: '2-digit', hour12: true });
    }

    function renderPackages() {
      document.getElementById('packagesGrid').innerHTML = packagesCatalog.map(pkg => `
        <div class="glass-card rounded-2xl p-5 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="w-10 h-10 rounded-xl bg-teal-50 brand-teal-text flex items-center justify-center text-lg"><i class="fa-solid ${pkg.icon || 'fa-vial'}"></i></span>
              <span class="text-[11px] font-bold bg-teal-50 text-teal-800 px-2.5 py-1 rounded-full">${Math.max(0, Math.round(((pkg.mrp - pkg.price) / pkg.mrp) * 100))}% OFF</span>
            </div>
            <h3 class="text-lg font-extrabold brand-navy-text">${escapeHtml(pkg.name)}</h3>
            <p class="text-xs text-slate-500 mt-1">${(pkg.tests || []).join(', ')}</p>
          </div>
          <div class="mt-5 pt-4 border-t border-slate-100 flex items-center justify-between">
            <div><span class="text-xs line-through text-slate-400 mr-1">₹${pkg.mrp}</span><span class="text-2xl font-extrabold brand-teal-text">₹${pkg.price}</span></div>
            <button type="button" onclick="selectCatalogForBooking('${pkg.id}')" class="brand-navy text-white text-xs font-bold px-3.5 py-2 rounded-xl">Book →</button>
          </div>
        </div>
      `).join('');
    }

    function renderTestsCatalog() {
      const cat = document.getElementById('testCategoryFilter').value;
      const q = document.getElementById('testSearchInput').value.trim().toLowerCase();
      const filtered = testsCatalog.filter(t => (cat === 'ALL' || t.category === cat) && (!q || t.name.toLowerCase().includes(q) || t.category.toLowerCase().includes(q)));
      document.getElementById('testsTableGrid').innerHTML = filtered.map(t => `
        <div class="border border-slate-200 rounded-xl p-3.5 bg-slate-50/70 flex items-center justify-between gap-3">
          <div>
            <div class="text-sm font-extrabold brand-navy-text">${escapeHtml(t.name)}</div>
            <div class="text-[11px] text-slate-500">${escapeHtml(t.category)} • ${(t.parameters || []).length} params</div>
          </div>
          <div class="text-right shrink-0">
            <div class="text-[11px] line-through text-slate-400">₹${t.mrp}</div>
            <div class="text-base font-extrabold brand-teal-text">₹${t.price}</div>
            <button type="button" onclick="selectCatalogForBooking('${t.id}')" class="mt-1 text-[11px] font-bold brand-navy text-white px-2.5 py-1 rounded-lg">Book</button>
          </div>
        </div>
      `).join('');
    }

    function renderCatalogSelect() {
      const sel = document.getElementById('custItemSelect');
      const prev = sel.value;
      sel.innerHTML =
        `<optgroup label="Packages">${packagesCatalog.map(p => `<option value="${p.id}">${escapeHtml(p.name)} — ₹${p.price}</option>`).join('')}</optgroup>` +
        `<optgroup label="Tests">${testsCatalog.map(t => `<option value="${t.id}">${escapeHtml(t.name)} — ₹${t.price}</option>`).join('')}</optgroup>`;
      if (prev) sel.value = prev;
      updateSelectedPrice();
    }

    function updateSelectedPrice() {
      const item = getCatalogItem(document.getElementById('custItemSelect').value);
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
        area.innerHTML = `<div class="text-center py-8 px-4 bg-slate-50 rounded-xl border border-dashed border-slate-300 text-xs text-slate-500">Search using Patient Name, Mobile Number, or Booking ID.</div>`;
        return;
      }
      area.innerHTML = `
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-3">
          <div class="flex flex-wrap items-start justify-between gap-2">
            <div>
              <div class="text-xs font-extrabold brand-teal-text">${match.id} • ${escapeHtml(match.collectionMode || 'Home Collection')}</div>
              <h3 class="text-lg font-extrabold brand-navy-text">${escapeHtml(match.name)} (${match.age}Y / ${match.gender})</h3>
              <div class="text-xs text-slate-600">${match.phone} • ${escapeHtml(match.address)}</div>
            </div>
            <div class="text-right">
              <div class="text-xs font-extrabold brand-navy-text">${escapeHtml(match.packageName)} (₹${match.amount})</div>
              <span class="inline-block mt-1 text-[11px] font-bold px-2.5 py-0.5 rounded-full ${match.paymentStatus === 'Paid' ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-800'}">${match.paymentMethod} • ${match.paymentStatus}</span>
            </div>
          </div>
          <div class="bg-white rounded-xl p-3 border text-xs space-y-1">
            <div><strong>Current Stage:</strong> ${escapeHtml(match.stage)}</div>
            ${match.interpretation ? `<div class="text-slate-700 pt-1 border-t"><strong>Interpretation:</strong> ${escapeHtml(match.interpretation)}</div>` : ''}
          </div>
          <div class="flex flex-wrap items-center justify-between gap-2">
            <a href="https://wa.me/91${match.phone}?text=${encodeURIComponent(`Namaste ${match.name}, Rewa Pathology update (${match.id}): ${match.stage}. Helpline: 9754386505.`)}" target="_blank" rel="noopener" class="bg-emerald-600 text-white text-xs font-bold px-3.5 py-2 rounded-xl"><i class="fa-brands fa-whatsapp mr-1"></i> WhatsApp</a>
            ${match.stage === 'Report Ready'
              ? `<button type="button" onclick="downloadReportPdf('${match.id}')" class="brand-navy text-white text-xs font-bold px-4 py-2 rounded-xl"><i class="fa-solid fa-file-pdf mr-1"></i> Download PDF</button>`
              : `<span class="text-xs text-slate-500 bg-white px-3 py-2 rounded-xl border">Report pending</span>`}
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
        document.getElementById('portalSubtitle').textContent = `Staff ID: ${phlebObj.id}`;
        document.getElementById('adminBuilderSection').classList.add('hidden');
      } else {
        document.getElementById('portalTitle').textContent = 'Admin Portal — Rewa Pathology';
        document.getElementById('portalSubtitle').textContent = 'Add Tests/Packages, Assign Staff, Enter Values & Advance Interpretation';
        document.getElementById('adminBuilderSection').classList.remove('hidden');
        document.getElementById('firebaseUrlInput').value = getFirebaseUrl();
      }
      renderPortalContent();
    }

    function renderPortalContent() {
      const container = document.getElementById('portalContent');
      if (!portalMode) return;

      if (portalMode === 'phleb') {
        const assigned = bookings.filter(b => b.assignedPhleb === activePhleb.id);
        container.innerHTML = assigned.length ? assigned.map(b => `
          <div class="glass-card rounded-2xl p-5 space-y-3">
            <div class="flex flex-wrap justify-between gap-2">
              <div>
                <div class="text-xs font-extrabold brand-teal-text">${b.id} • ${escapeHtml(b.packageName)} (₹${b.amount})</div>
                <h3 class="text-lg font-extrabold brand-navy-text">${escapeHtml(b.name)} — ${b.phone}</h3>
                <div class="text-xs text-slate-600">${escapeHtml(b.address)}</div>
              </div>
              <span class="text-xs font-bold px-3 py-1 rounded-full ${b.paymentStatus === 'Paid' ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-800'}">${b.paymentMethod}: ${b.paymentStatus}</span>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
              <select id="pStage_${b.id}" class="px-3 py-2 border rounded-xl text-xs bg-white">${STAGES.map(st => `<option value="${st}" ${b.stage === st ? 'selected' : ''}>${st}</option>`).join('')}</select>
              <select id="pPay_${b.id}" class="px-3 py-2 border rounded-xl text-xs bg-white"><option value="Pending" ${b.paymentStatus === 'Pending' ? 'selected' : ''}>Pending</option><option value="Paid" ${b.paymentStatus === 'Paid' ? 'selected' : ''}>Paid</option></select>
              <button type="button" onclick="phlebSave('${b.id}')" class="brand-navy text-white font-bold py-2 rounded-xl text-xs">Save Update</button>
            </div>
          </div>
        `).join('') : `<div class="glass-card rounded-2xl p-6 text-sm text-slate-600">No assigned bookings.</div>`;
        return;
      }

      container.innerHTML = bookings.length ? bookings.map(b => {
        const item = getCatalogItem(b.packageId);
        const vals = b.reportValues || {};
        return `
          <div class="glass-card rounded-2xl p-5 space-y-4">
            <div class="flex flex-wrap justify-between gap-2 border-b pb-3">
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
              <select id="aPhleb_${b.id}" class="px-3 py-2 border rounded-xl text-xs bg-white">
                <option value="">-- Assign Staff --</option>
                ${PHLEBOTOMISTS.map(p => `<option value="${p.id}" ${b.assignedPhleb === p.id ? 'selected' : ''}>${p.name}</option>`).join('')}
              </select>
              <select id="aStage_${b.id}" class="px-3 py-2 border rounded-xl text-xs bg-white">${STAGES.map(st => `<option value="${st}" ${b.stage === st ? 'selected' : ''}>${st}</option>`).join('')}</select>
              <select id="aPay_${b.id}" class="px-3 py-2 border rounded-xl text-xs bg-white"><option value="Pending" ${b.paymentStatus === 'Pending' ? 'selected' : ''}>Pending</option><option value="Paid" ${b.paymentStatus === 'Paid' ? 'selected' : ''}>Paid</option></select>
              <button type="button" onclick="adminSaveMeta('${b.id}')" class="brand-navy text-white font-bold py-2 rounded-xl text-xs">Save Assignment</button>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2.5">
              ${(item.parameters || []).map((p, idx) => `
                <div class="bg-slate-50 p-2.5 rounded-xl border">
                  <div class="text-[11px] font-bold brand-navy-text">${escapeHtml(p.name)}</div>
                  <div class="text-[10px] text-slate-500 mb-1">Ref: ${escapeHtml(p.ref || '')} ${escapeHtml(p.unit || '')}</div>
                  <input id="rval_${b.id}_${idx}" type="text" value="${escapeHtml(String(vals[p.name] || ''))}" placeholder="Enter value" class="w-full px-2 py-1.5 bg-white border rounded-lg text-xs" />
                </div>
              `).join('')}
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <input id="rspec_${b.id}" type="text" value="${escapeHtml(b.specimen || 'EDTA / Serum')}" placeholder="Specimen (e.g. Whole Blood / Serum)" class="px-3 py-2 border rounded-xl text-xs" />
              <input id="rmeth_${b.id}" type="text" value="${escapeHtml(b.method || 'Automated Analyzer')}" placeholder="Method (e.g. CLIA / Photometry)" class="px-3 py-2 border rounded-xl text-xs" />
            </div>

            <div>
              <label class="block text-xs font-extrabold brand-navy-text mb-1">Advance Interpretation / Clinical Remarks</label>
              <textarea id="rinterp_${b.id}" rows="3" placeholder="Enter detailed clinical interpretation, correlation, or follow-up advice..." class="w-full px-3 py-2 border rounded-xl text-xs">${escapeHtml(b.interpretation || '')}</textarea>
            </div>

            <div class="flex flex-wrap gap-2">
              <button type="button" onclick="adminSaveReport('${b.id}', false)" class="bg-slate-800 text-white font-bold px-4 py-2 rounded-xl text-xs">Save Values &amp; Interpretation</button>
              <button type="button" onclick="adminSaveReport('${b.id}', true)" class="bg-emerald-600 text-white font-bold px-4 py-2 rounded-xl text-xs">Publish Report (Ready)</button>
            </div>
          </div>
        `;
      }).join('') : `<div class="glass-card rounded-2xl p-6 text-sm text-slate-600">No bookings yet.</div>`;
    }

    window.phlebSave = async function(id) {
      const b = bookings.find(x => x.id === id && x.assignedPhleb === activePhleb.id);
      if (!b) return;
      b.stage = document.getElementById(`pStage_${id}`).value;
      b.paymentStatus = document.getElementById(`pPay_${id}`).value;
      b.stageTimestamps[b.stage] = formatNow();
      await syncAllState();
      alert('Updated.');
    };

    window.adminSaveMeta = async function(id) {
      const b = bookings.find(x => x.id === id);
      if (!b) return;
      const newPhleb = document.getElementById(`aPhleb_${id}`).value;
      b.assignedPhleb = newPhleb;
      b.stage = document.getElementById(`aStage_${id}`).value;
      b.paymentStatus = document.getElementById(`aPay_${id}`).value;
      b.stageTimestamps[b.stage] = formatNow();
      await syncAllState();
      alert('Saved.');
    };

    window.adminSaveReport = async function(id, publish) {
      const b = bookings.find(x => x.id === id);
      if (!b) return;
      const item = getCatalogItem(b.packageId);
      const vals = {};
      (item.parameters || []).forEach((p, idx) => {
        const el = document.getElementById(`rval_${id}_${idx}`);
        if (el) vals[p.name] = el.value.trim();
      });
      b.reportValues = vals;
      b.specimen = document.getElementById(`rspec_${id}`).value.trim();
      b.method = document.getElementById(`rmeth_${id}`).value.trim();
      b.interpretation = document.getElementById(`rinterp_${id}`).value.trim();
      if (publish) {
        b.stage = 'Report Ready';
        b.stageTimestamps['Report Ready'] = formatNow();
      }
      await syncAllState();
      alert(publish ? 'Report Published!' : 'Saved!');
    };

    window.downloadReportPdf = function(id) {
      const b = bookings.find(x => x.id === id);
      if (!b) return;
      const item = getCatalogItem(b.packageId);
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF();

      doc.setFillColor(11, 37, 69);
      doc.rect(0, 0, 210, 28, 'F');
      doc.setTextColor(255, 255, 255);
      doc.setFontSize(16);
      doc.text('REWA PATHOLOGY', 14, 15);
      doc.setFontSize(9);
      doc.text('Partner Lab Diagnostics & Home Collection | Helpline: 9754386505', 14, 23);

      doc.setTextColor(11, 37, 69);
      doc.setFontSize(10);
      doc.text(`ID: ${b.id} | Patient: ${b.name} (${b.age}Y / ${b.gender}) | Phone: ${b.phone}`, 14, 40);
      doc.text(`Test/Package: ${b.packageName} | Specimen: ${b.specimen || '-'} | Method: ${b.method || '-'}`, 14, 48);

      let y = 62;
      (item.parameters || []).forEach(p => {
        const v = (b.reportValues && b.reportValues[p.name]) || 'Pending';
        doc.text(`${p.name}: ${v} ${p.unit || ''}  (Ref: ${p.ref || '-'})`, 14, y);
        y += 8;
      });

      if (b.interpretation) {
        y += 6;
        doc.setFontSize(10);
        doc.text('Advance Interpretation & Clinical Remarks:', 14, y);
        y += 7;
        const lines = doc.splitTextToSize(b.interpretation, 180);
        doc.text(lines, 14, y);
      }
      doc.save(`Rewa_Pathology_${b.id}.pdf`);
    };

    function escapeHtml(str) {
      return String(str || '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
    }

    document.getElementById('addTestForm').addEventListener('submit', async function(e) {
      e.preventDefault();
      const name = document.getElementById('newTestName').value.trim();
      const category = document.getElementById('newTestCat').value;
      const mrp = Number(document.getElementById('newTestMrp').value);
      const customPrice = Number(document.getElementById('newTestPrice').value);
      const price = customPrice > 0 ? customPrice : off15(mrp);
      const parameters = parseParamsString(document.getElementById('newTestParams').value, name);
      testsCatalog.unshift({ id: 'TST-' + Date.now(), name, category, mrp, price, parameters });
      await syncAllState();
      this.reset();
      alert('New test added!');
    });

    document.getElementById('addPackageForm').addEventListener('submit', async function(e) {
      e.preventDefault();
      const name = document.getElementById('newPkgName').value.trim();
      const mrp = Number(document.getElementById('newPkgMrp').value);
      const customPrice = Number(document.getElementById('newPkgPrice').value);
      const price = customPrice > 0 ? customPrice : off15(mrp);
      const tests = document.getElementById('newPkgTests').value.split(',').map(s => s.trim()).filter(Boolean);
      const parameters = parseParamsString(document.getElementById('newPkgParams').value, name);
      packagesCatalog.unshift({ id: 'PKG-' + Date.now(), name, mrp, price, icon: 'fa-vial', tests, parameters });
      await syncAllState();
      this.reset();
      alert('New package added!');
    });

    document.getElementById('custItemSelect').addEventListener('change', updateSelectedPrice);
    document.getElementById('testCategoryFilter').addEventListener('change', renderTestsCatalog);
    document.getElementById('testSearchInput').addEventListener('input', renderTestsCatalog);

    document.getElementById('bookingForm').addEventListener('submit', async function(e) {
      e.preventDefault();
      const item = getCatalogItem(document.getElementById('custItemSelect').value);
      const nowStr = formatNow();
      const bookingId = 'RP-' + Math.floor(100000 + Math.random() * 900000);
      bookings.unshift({
        id: bookingId,
        name: document.getElementById('custName').value.trim(),
        phone: document.getElementById('custPhone').value.trim(),
        age: document.getElementById('custAge').value.trim(),
        gender: document.getElementById('custGender').value,
        collectionMode: document.getElementById('collectionMode').value,
        packageId: item.id, packageName: item.name, amount: item.price,
        address: document.getElementById('custAddress').value.trim(),
        paymentMethod: document.querySelector('input[name="payMethod"]:checked').value,
        paymentStatus: 'Pending', stage: 'Booking Confirmed', assignedPhleb: '',
        createdAt: nowStr, stageTimestamps: { 'Booking Confirmed': nowStr },
        reportValues: {}, interpretation: '', specimen: 'EDTA / Serum', method: 'Automated Analyzer'
      });
      selectedPatientBookingId = bookingId;
      await syncAllState();
      const box = document.getElementById('bookingSuccessBox');
      box.classList.remove('hidden');
      box.innerHTML = `<strong>Booked!</strong> ID: <strong>${bookingId}</strong> • ${escapeHtml(item.name)} (₹${item.price}) • UPI: <strong>9754386505</strong>`;
      this.reset();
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

    document.getElementById('trackerSearchBtn').addEventListener('click', () => renderTracker(document.getElementById('trackerSearchInput').value.trim()));

    document.getElementById('phlebLoginForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const found = PHLEBOTOMISTS.find(p => p.id === document.getElementById('phlebIdInput').value.trim().toUpperCase() && p.pass === document.getElementById('phlebPassInput').value.trim());
      if (!found) return alert('Invalid Phlebotomist credentials.');
      this.reset();
      openPortalPage('phleb', found);
    });

    document.getElementById('adminLoginForm').addEventListener('submit', function(e) {
      e.preventDefault();
      if (document.getElementById('adminUserInput').value.trim() !== ADMIN_CREDENTIALS.id || document.getElementById('adminPassInput').value.trim() !== ADMIN_CREDENTIALS.pass) return alert('Invalid Admin credentials.');
      this.reset();
      openPortalPage('admin', null);
    });

    document.getElementById('portalLogoutBtn').addEventListener('click', () => {
      portalMode = null; activePhleb = null;
      document.getElementById('portalPage').classList.add('hidden');
      document.getElementById('mainSiteWrapper').classList.remove('hidden');
    });

    document.getElementById('saveFirebaseUrlBtn').addEventListener('click', async function() {
      const url = document.getElementById('firebaseUrlInput').value.trim().replace(/\/+$/, '');
      if (!url.startsWith('https://')) return alert('Enter valid https:// Firebase Realtime DB URL.');
      localStorage.setItem(KEY_FB, url);
      updateCloudBadge();
      await pullCloudState();
      alert('Cloud connected!');
    });

    document.getElementById('clearCloudBtn').addEventListener('click', () => {
      localStorage.removeItem(KEY_FB);
      document.getElementById('firebaseUrlInput').value = '';
      updateCloudBadge();
    });

    function renderAll() {
      renderPackages();
      renderTestsCatalog();
      renderCatalogSelect();
      renderStats();
      renderTracker();
      renderPortalContent();
    }

    loadCatalogAndBookings();
    updateCloudBadge();
    renderAll();
    pullCloudState();
    setInterval(pullCloudState, 15000);
  </script>
</body>
</html>
