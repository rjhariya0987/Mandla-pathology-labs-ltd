
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Apna Patho Labs — Diagnostic & Home Collection Portal</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap');
    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background-color: #f4f7fb;
      color: #0f294a;
      scroll-behavior: smooth;
    }
    .navy-bg { background-color: #0f294a; }
    .navy-text { color: #0f294a; }
    .crimson-bg { background-color: #d32f2f; }
    .crimson-text { color: #d32f2f; }
    .glass-card {
      background: #ffffff;
      border: 1px solid #e2e8f0;
      box-shadow: 0 8px 24px rgba(15, 41, 74, 0.06);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Top Utility Bar -->
  <div class="navy-bg text-white text-xs py-2 px-4 border-b border-blue-900">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex flex-wrap items-center gap-4">
        <span><i class="fa-solid fa-location-dot text-red-400 mr-1"></i> Jagannath Puri, Durga Mandir Ke Pass, Neelbad, Bhopal</span>
        <span><i class="fa-solid fa-clock text-amber-300 mr-1"></i> 8 AM – 12 PM &amp; 3 PM – 9 PM</span>
      </div>
      <div class="flex items-center gap-4">
        <a href="tel:9754386505" class="font-semibold hover:text-amber-300 transition">
          <i class="fa-solid fa-phone mr-1"></i> 9754386505 / 9754386506
        </a>
        <span id="cloudStatusBadge" class="px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-amber-500/20 text-amber-200 border border-amber-400/40">
          <i class="fa-solid fa-database mr-1"></i> Local Mode (Connect Cloud in Admin)
        </span>
      </div>
    </div>
  </div>

  <!-- Main Header & Navigation -->
  <header class="bg-white sticky top-0 z-40 shadow-sm border-b border-slate-200">
    <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <!-- Custom Apna Patho Labs SVG Logo -->
      <a href="#home" class="flex items-center gap-3 group">
        <svg class="w-12 h-12 shrink-0" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
          <circle cx="32" cy="32" r="29" stroke="#0f294a" stroke-width="3.5" stroke-dasharray="145 35"/>
          <path d="M12 44C17 53 27 57 38 55" stroke="#d32f2f" stroke-width="3.5" stroke-linecap="round"/>
          <!-- Microscope Icon -->
          <path d="M24 42H38M28 42V36M34 20L38 24L29 33L25 29L34 20Z" stroke="#0f294a" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/>
          <path d="M36 26C40 29 41 35 37 39" stroke="#0f294a" stroke-width="2.6" stroke-linecap="round"/>
          <!-- Caring Blood Drop / Heart Accent -->
          <path d="M45 27C45 27 40 33 40 36.5C40 39.26 42.24 41.5 45 41.5C47.76 41.5 50 39.26 50 36.5C50 33 45 27 45 27Z" fill="#d32f2f"/>
        </svg>
        <div>
          <div class="text-xl sm:text-2xl font-extrabold tracking-tight leading-none">
            <span class="navy-text">Apna</span> <span class="crimson-text">Patho Labs</span>
          </div>
          <div class="text-[11px] font-semibold text-slate-500 mt-0.5">Accurate Reports... Better Health...</div>
        </div>
      </a>

      <!-- Nav Links -->
      <nav class="hidden lg:flex items-center gap-6 text-sm font-semibold text-slate-700">
        <a href="#home" class="hover:text-[#0f294a] transition">Home</a>
        <a href="#packages" class="hover:text-[#0f294a] transition">Packages</a>
        <a href="#booking-section" class="hover:text-[#0f294a] transition">Book Test</a>
        <a href="#report-tracker" class="hover:text-[#0f294a] transition">Track &amp; Reports</a>
        <a href="#staff-portals" class="hover:text-[#0f294a] transition">Staff &amp; Admin</a>
      </nav>

      <!-- Action Buttons -->
      <div class="flex items-center gap-2">
        <a href="#booking-section" class="crimson-bg hover:bg-red-700 text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-lg shadow transition">
          <i class="fa-solid fa-calendar-check mr-1.5"></i> Book Test
        </a>
        <a href="#report-tracker" class="navy-bg hover:bg-slate-900 text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-lg shadow transition">
          <i class="fa-solid fa-file-medical mr-1.5"></i> My Report
        </a>
      </div>
    </div>
  </header>

  <!-- Hero Section -->
  <section id="home" class="bg-gradient-to-br from-[#0f294a] via-[#153a69] to-[#0b1e36] text-white py-10 px-4">
    <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
      <div class="lg:col-span-7 space-y-5">
        <span class="inline-flex items-center gap-2 bg-white/10 border border-white/20 text-amber-300 text-xs font-bold px-3.5 py-1.5 rounded-full">
          <i class="fa-solid fa-shield-heart"></i> Trusted Home Sample Collection in Bhopal
        </span>
        <h1 class="text-3xl sm:text-5xl font-extrabold leading-tight">
          Apna <span class="text-amber-400">Patho Labs</span><br />
          Your Trusted Diagnostic Partner
        </h1>
        <p class="text-slate-200 text-sm sm:text-base max-w-2xl leading-relaxed">
          Book diagnostic packages online with <strong>UPI (9754386505)</strong> or <strong>Cash on Delivery (COD)</strong>, track live collection &amp; reporting stages with exact date &amp; time, and download verified PDF reports anytime.
        </p>
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 pt-1 text-xs sm:text-sm font-semibold">
          <div class="bg-white/10 rounded-xl p-3 flex items-center gap-2.5">
            <i class="fa-solid fa-circle-check text-emerald-400 text-lg"></i>
            <span>Accurate &amp; Timely Reports</span>
          </div>
          <div class="bg-white/10 rounded-xl p-3 flex items-center gap-2.5">
            <i class="fa-solid fa-circle-check text-emerald-400 text-lg"></i>
            <span>Doorstep Phlebotomy</span>
          </div>
          <div class="bg-white/10 rounded-xl p-3 flex items-center gap-2.5">
            <i class="fa-solid fa-circle-check text-emerald-400 text-lg"></i>
            <span>UPI &amp; COD Available</span>
          </div>
        </div>
      </div>

      <!-- Quick Report Lookup Card -->
      <div class="lg:col-span-5 bg-white text-[#0f294a] rounded-2xl p-6 shadow-2xl">
        <div class="flex items-center justify-between mb-3">
          <h2 class="text-lg font-extrabold flex items-center gap-2">
            <i class="fa-solid fa-file-arrow-down crimson-text"></i> View / Download Report
          </h2>
          <span class="text-[11px] font-bold bg-blue-50 text-[#0f294a] px-2.5 py-1 rounded-full">Instant Lookup</span>
        </div>
        <p class="text-xs text-slate-600 mb-4">Enter your <strong>Name</strong>, <strong>Mobile Number</strong>, or <strong>Booking ID</strong> to track live status and download your PDF report.</p>
        <form id="quickLookupForm" class="space-y-3">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Patient Name / Mobile No. / Booking ID</label>
            <input id="quickLookupInput" type="text" required placeholder="e.g. 9826000000 or Rahul or APL-..." class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:outline-none focus:border-[#0f294a]" />
          </div>
          <button type="submit" class="w-full navy-bg hover:bg-slate-900 text-white font-bold py-2.5 rounded-xl text-sm shadow transition">
            <i class="fa-solid fa-magnifying-glass mr-1.5"></i> Check Status &amp; Report
          </button>
        </form>
      </div>
    </div>
  </section>

  <!-- Live Lab Counters (Zero Demo Data - Starts at 0 until real bookings arrive) -->
  <section class="max-w-7xl w-full mx-auto px-4 -mt-6 relative z-10">
    <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
      <div class="glass-card rounded-2xl p-4">
        <div class="text-xs font-bold text-slate-500 uppercase">Total Bookings</div>
        <div id="statTotal" class="text-2xl sm:text-3xl font-extrabold navy-text mt-1">0</div>
        <div class="text-[11px] text-slate-500 mt-1">Live recorded orders</div>
      </div>
      <div class="glass-card rounded-2xl p-4">
        <div class="text-xs font-bold text-slate-500 uppercase">Samples Collected</div>
        <div id="statCollected" class="text-2xl sm:text-3xl font-extrabold text-blue-700 mt-1">0</div>
        <div class="text-[11px] text-slate-500 mt-1">Phlebotomy completed</div>
      </div>
      <div class="glass-card rounded-2xl p-4">
        <div class="text-xs font-bold text-slate-500 uppercase">Pending Payment</div>
        <div id="statPendingPay" class="text-2xl sm:text-3xl font-extrabold crimson-text mt-1">0</div>
        <div class="text-[11px] text-slate-500 mt-1">Unpaid / COD pending</div>
      </div>
      <div class="glass-card rounded-2xl p-4">
        <div class="text-xs font-bold text-slate-500 uppercase">Reports Ready</div>
        <div id="statReports" class="text-2xl sm:text-3xl font-extrabold text-emerald-600 mt-1">0</div>
        <div class="text-[11px] text-slate-500 mt-1">Published PDF reports</div>
      </div>
    </div>
  </section>

  <!-- Popular Diagnostic Packages -->
  <section id="packages" class="max-w-7xl w-full mx-auto px-4 py-12">
    <div class="flex flex-wrap items-end justify-between gap-3 mb-6">
      <div>
        <span class="text-xs font-extrabold uppercase tracking-wider crimson-text">Popular Health Checkups</span>
        <h2 class="text-2xl sm:text-3xl font-extrabold navy-text">Most Booked Diagnostic Packages</h2>
      </div>
      <p class="text-xs sm:text-sm text-slate-600">Select any package below to book with home collection.</p>
    </div>

    <div id="packagesGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-5"></div>
  </section>

  <!-- Booking Section + Patient Live Tracker -->
  <section class="max-w-7xl w-full mx-auto px-4 pb-12 grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">

    <!-- Booking Form -->
    <div id="booking-section" class="lg:col-span-6 glass-card rounded-2xl p-6">
      <div class="flex items-center justify-between border-b border-slate-200 pb-3 mb-5">
        <div>
          <h2 class="text-xl font-extrabold navy-text"><i class="fa-solid fa-notes-medical crimson-text mr-2"></i>Book Diagnostic Test / Package</h2>
          <p class="text-xs text-slate-500 mt-0.5">Choose UPI (9754386505) or Cash on Delivery (COD)</p>
        </div>
      </div>

      <form id="bookingForm" class="space-y-4">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Patient Full Name *</label>
            <input id="custName" type="text" required placeholder="Enter patient name" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:outline-none focus:border-[#0f294a]" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Mobile / WhatsApp No. *</label>
            <input id="custPhone" type="tel" required pattern="[0-9]{10}" placeholder="10-digit mobile number" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:outline-none focus:border-[#0f294a]" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Age *</label>
            <input id="custAge" type="number" min="1" max="120" required placeholder="Years" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:outline-none focus:border-[#0f294a]" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Gender *</label>
            <select id="custGender" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm bg-white focus:outline-none focus:border-[#0f294a]">
              <option value="Male">Male</option>
              <option value="Female">Female</option>
              <option value="Other">Other</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">Select Package *</label>
            <select id="custPackage" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm bg-white focus:outline-none focus:border-[#0f294a]"></select>
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Home Collection Address / Location *</label>
          <input id="custAddress" type="text" required placeholder="House No., Locality, Landmark, Bhopal" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:outline-none focus:border-[#0f294a]" />
        </div>

        <!-- Payment Method Selection -->
        <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 space-y-3">
          <div class="flex items-center justify-between">
            <span class="text-xs font-extrabold text-slate-700 uppercase">Payment Method</span>
            <span id="selectedPkgAmount" class="text-base font-extrabold crimson-text">₹999</span>
          </div>

          <div class="grid grid-cols-2 gap-3">
            <label class="cursor-pointer flex items-center gap-2 p-3 rounded-xl border bg-white border-slate-300 has-[:checked]:border-[#0f294a] has-[:checked]:bg-blue-50/50">
              <input type="radio" name="payMethod" value="UPI" checked class="accent-[#0f294a]" />
              <div>
                <div class="text-xs font-extrabold navy-text"><i class="fa-solid fa-mobile-screen-button text-emerald-600 mr-1"></i> UPI Payment</div>
                <div class="text-[11px] text-slate-500">Pay to 9754386505</div>
              </div>
            </label>

            <label class="cursor-pointer flex items-center gap-2 p-3 rounded-xl border bg-white border-slate-300 has-[:checked]:border-[#0f294a] has-[:checked]:bg-blue-50/50">
              <input type="radio" name="payMethod" value="COD" class="accent-[#0f294a]" />
              <div>
                <div class="text-xs font-extrabold navy-text"><i class="fa-solid fa-money-bill-wave text-amber-600 mr-1"></i> Cash on Delivery</div>
                <div class="text-[11px] text-slate-500">Pay at sample collection</div>
              </div>
            </label>
          </div>

          <div id="upiInfoBox" class="bg-emerald-50 border border-emerald-200 rounded-lg p-3 text-xs text-emerald-950 space-y-1">
            <div class="font-bold"><i class="fa-solid fa-qrcode mr-1"></i> Direct UPI Number: <span class="font-extrabold select-all">9754386505</span></div>
            <p class="text-[11px] text-emerald-800">Pay via PhonePe, Google Pay, Paytm, or BHIM to <strong>9754386505</strong>. Payment status is verified &amp; updated by Phlebotomist / Admin.</p>
          </div>
        </div>

        <button type="submit" class="w-full crimson-bg hover:bg-red-700 text-white font-extrabold py-3 rounded-xl text-sm shadow-md transition">
          <i class="fa-solid fa-check-circle mr-1.5"></i> Confirm Booking Now
        </button>
      </form>

      <!-- Booking Confirmation Card -->
      <div id="bookingSuccessBox" class="hidden mt-5 bg-emerald-50 border border-emerald-300 rounded-xl p-4 text-xs text-emerald-950 space-y-2"></div>
    </div>

    <!-- Patient Live Stage Tracker & Report Download -->
    <div id="report-tracker" class="lg:col-span-6 glass-card rounded-2xl p-6">
      <div class="border-b border-slate-200 pb-3 mb-5">
        <h2 class="text-xl font-extrabold navy-text"><i class="fa-solid fa-timeline text-blue-700 mr-2"></i>Live Booking &amp; Report Tracker</h2>
        <p class="text-xs text-slate-500 mt-0.5">Search by Name, Mobile No., or Booking ID to view stage date/time &amp; download PDF</p>
      </div>

      <div class="flex gap-2 mb-5">
        <input id="trackerSearchInput" type="text" placeholder="Enter Name, Mobile No., or Booking ID..." class="flex-1 px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:outline-none focus:border-[#0f294a]" />
        <button id="trackerSearchBtn" type="button" class="navy-bg hover:bg-slate-900 text-white font-bold px-4 py-2.5 rounded-xl text-sm transition">
          Search
        </button>
      </div>

      <div id="trackerResultArea" class="space-y-4">
        <div class="text-center py-8 px-4 bg-slate-50 rounded-xl border border-dashed border-slate-300 text-xs text-slate-500">
          No patient selected yet. Book a test or search using Patient Name, Mobile Number, or Booking ID.
        </div>
      </div>
    </div>
  </section>

  <!-- Staff (Phlebotomist) & Admin Portals -->
  <section id="staff-portals" class="max-w-7xl w-full mx-auto px-4 pb-14 space-y-8">

    <!-- Phlebotomist Portal -->
    <div class="glass-card rounded-2xl p-6">
      <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-200 pb-4 mb-5">
        <div>
          <span class="text-xs font-extrabold uppercase tracking-wider crimson-text">Field Collection Staff</span>
          <h2 class="text-xl sm:text-2xl font-extrabold navy-text"><i class="fa-solid fa-user-nurse mr-2"></i>Phlebotomist Portal</h2>
          <p class="text-xs text-slate-500 mt-0.5">View assigned patients, addresses, payment status, and update collection stages</p>
        </div>
        <div id="phlebSessionBar" class="hidden items-center gap-3">
          <span id="phlebActiveLabel" class="text-xs font-bold bg-blue-50 text-[#0f294a] px-3 py-1.5 rounded-lg border border-blue-200"></span>
          <button id="phlebLogoutBtn" type="button" class="text-xs font-bold bg-slate-200 hover:bg-slate-300 text-slate-800 px-3 py-1.5 rounded-lg">Logout</button>
        </div>
      </div>

      <!-- Phlebotomist Login Form -->
      <form id="phlebLoginForm" class="grid grid-cols-1 sm:grid-cols-3 gap-3 max-w-2xl">
        <input id="phlebIdInput" type="text" required placeholder="Staff ID (e.g. PHL01 or PHL02)" class="px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:outline-none focus:border-[#0f294a]" />
        <input id="phlebPassInput" type="password" required placeholder="Password (1234)" class="px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:outline-none focus:border-[#0f294a]" />
        <button type="submit" class="navy-bg hover:bg-slate-900 text-white font-bold py-2.5 px-4 rounded-xl text-sm transition">
          <i class="fa-solid fa-right-to-bracket mr-1.5"></i> Phlebotomist Login
        </button>
      </form>

      <!-- Phlebotomist Workspace -->
      <div id="phlebWorkspace" class="hidden mt-5 space-y-4"></div>
    </div>

    <!-- Admin Dashboard -->
    <div class="glass-card rounded-2xl p-6">
      <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-200 pb-4 mb-5">
        <div>
          <span class="text-xs font-extrabold uppercase tracking-wider text-emerald-700">Lab Control &amp; Reporting</span>
          <h2 class="text-xl sm:text-2xl font-extrabold navy-text"><i class="fa-solid fa-user-shield mr-2"></i>Admin Dashboard &amp; Cloud Setup</h2>
          <p class="text-xs text-slate-500 mt-0.5">Assign phlebotomists, update any stage or payment, enter test values, publish reports &amp; connect Firebase Cloud</p>
        </div>
        <div id="adminSessionBar" class="hidden items-center gap-3">
          <span class="text-xs font-bold bg-emerald-50 text-emerald-800 px-3 py-1.5 rounded-lg border border-emerald-200"><i class="fa-solid fa-lock-open mr-1"></i> Admin Logged In</span>
          <button id="adminLogoutBtn" type="button" class="text-xs font-bold bg-slate-200 hover:bg-slate-300 text-slate-800 px-3 py-1.5 rounded-lg">Logout</button>
        </div>
      </div>

      <!-- Admin Login Form -->
      <form id="adminLoginForm" class="grid grid-cols-1 sm:grid-cols-3 gap-3 max-w-2xl">
        <input id="adminUserInput" type="text" required placeholder="Admin ID (admin)" class="px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:outline-none focus:border-[#0f294a]" />
        <input id="adminPassInput" type="password" required placeholder="Password (admin123)" class="px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:outline-none focus:border-[#0f294a]" />
        <button type="submit" class="crimson-bg hover:bg-red-700 text-white font-bold py-2.5 px-4 rounded-xl text-sm transition">
          <i class="fa-solid fa-shield-halved mr-1.5"></i> Admin Login
        </button>
      </form>

      <!-- Admin Workspace -->
      <div id="adminWorkspace" class="hidden mt-6 space-y-6">

        <!-- Firebase Real-Time Database Configurator -->
        <div class="bg-blue-50/70 border border-blue-200 rounded-2xl p-4 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h3 class="text-sm font-extrabold navy-text"><i class="fa-solid fa-cloud-arrow-up text-blue-700 mr-1.5"></i>Real-Time Cloud Database (Firebase Realtime DB URL)</h3>
              <p class="text-[11px] text-slate-600">Paste your Firebase Realtime Database URL so bookings, staff assignments, payments &amp; reports sync live across all phones.</p>
            </div>
            <button id="clearCloudBtn" type="button" class="text-[11px] font-bold text-red-700 hover:underline">Disconnect Cloud</button>
          </div>
          <div class="flex flex-col sm:flex-row gap-2">
            <input id="firebaseUrlInput" type="url" placeholder="https://your-project-default-rtdb.firebaseio.com" class="flex-1 px-3.5 py-2 bg-white border border-slate-300 rounded-xl text-xs sm:text-sm focus:outline-none focus:border-[#0f294a]" />
            <button id="saveFirebaseUrlBtn" type="button" class="navy-bg hover:bg-slate-900 text-white font-bold px-4 py-2 rounded-xl text-xs sm:text-sm transition">
              Connect &amp; Sync Live
            </button>
          </div>
        </div>

        <!-- Admin Bookings & Reporting Table -->
        <div id="adminBookingsContainer" class="space-y-4"></div>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer class="navy-bg text-white mt-auto py-6 px-4 text-xs">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-3">
      <div>
        <span class="font-extrabold text-sm">Apna Patho Labs</span> — Jagannath Puri, Durga Mandir Ke Pass, Neelbad, Bhopal
      </div>
      <div class="text-slate-300">
        UPI &amp; Helpline: <strong>9754386505</strong> | Timings: 8 AM – 12 PM &amp; 3 PM – 9 PM
      </div>
    </div>
  </footer>

  <script>
    // =========================================================================
    // 1. PACKAGES & STAFF CONFIGURATION (ZERO FAKE/DEMO BOOKINGS)
    // =========================================================================
    const PACKAGES = [
      {
        id: 'PKG-1',
        name: 'Complete Health Checkup',
        badge: 'Most Popular',
        price: 999,
        icon: 'fa-droplet',
        tests: ['CBC', 'LFT', 'KFT', 'Lipid Profile', 'Thyroid (T3, T4, TSH)', 'FBS'],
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
        badge: 'Sugar & Heart',
        price: 699,
        icon: 'fa-heart-pulse',
        tests: ['Fasting Blood Sugar', 'HbA1c', 'Lipid Profile', 'Urine Routine'],
        parameters: [
          { name: 'Fasting Blood Sugar', unit: 'mg/dL', ref: '70 - 100' },
          { name: 'HbA1c', unit: '%', ref: '4.0 - 5.6' },
          { name: 'Triglycerides', unit: 'mg/dL', ref: '< 150' },
          { name: 'HDL Cholesterol', unit: 'mg/dL', ref: '> 40' }
        ]
      },
      {
        id: 'PKG-3',
        name: 'Thyroid Profile',
        badge: 'Hormone Panel',
        price: 499,
        icon: 'fa-shield-virus',
        tests: ['Triiodothyronine (T3)', 'Thyroxine (T4)', 'TSH'],
        parameters: [
          { name: 'Total T3', unit: 'ng/dL', ref: '80 - 200' },
          { name: 'Total T4', unit: 'ug/dL', ref: '5.1 - 14.1' },
          { name: 'TSH', unit: 'uIU/mL', ref: '0.4 - 4.0' }
        ]
      },
      {
        id: 'PKG-4',
        name: 'Liver Function Test (LFT)',
        badge: 'Liver Panel',
        price: 499,
        icon: 'fa-vial-virus',
        tests: ['Total Bilirubin', 'Direct Bilirubin', 'SGOT (AST)', 'SGPT (ALT)', 'Alkaline Phosphatase'],
        parameters: [
          { name: 'Total Bilirubin', unit: 'mg/dL', ref: '0.2 - 1.2' },
          { name: 'SGOT (AST)', unit: 'U/L', ref: '0 - 40' },
          { name: 'SGPT (ALT)', unit: 'U/L', ref: '0 - 41' },
          { name: 'Alkaline Phosphatase', unit: 'U/L', ref: '40 - 129' }
        ]
      }
    ];

    const PHLEBOTOMISTS = [
      { id: 'PHL01', name: 'Phlebotomist 01 (Field Team A)', pass: '1234' },
      { id: 'PHL02', name: 'Phlebotomist 02 (Field Team B)', pass: '1234' }
    ];

    const ADMIN_CREDENTIALS = { id: 'admin', pass: 'admin123' };

    const STAGES = [
      'Booking Confirmed',
      'Phlebotomist Assigned',
      'Sample Collected',
      'Processing in Lab',
      'Report Ready'
    ];

    const STORAGE_KEY_BOOKINGS = 'apna_patho_labs_real_bookings_v1';
    const STORAGE_KEY_FB_URL = 'apna_patho_labs_firebase_url_v1';

    let bookings = [];
    let activePhleb = null;
    let isAdminLoggedIn = false;
    let selectedPatientBookingId = null;

    // =========================================================================
    // 2. STORAGE & REAL-TIME FIREBASE SYNC
    // =========================================================================
    function getFirebaseUrl() {
      return (localStorage.getItem(STORAGE_KEY_FB_URL) || '').trim().replace(/\/+$/, '');
    }

    function updateCloudBadge() {
      const badge = document.getElementById('cloudStatusBadge');
      const fbUrl = getFirebaseUrl();
      if (fbUrl) {
        badge.className = 'px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-emerald-500/20 text-emerald-200 border border-emerald-400/40';
        badge.innerHTML = '<i class="fa-solid fa-cloud-check mr-1"></i> Live Cloud Connected';
      } else {
        badge.className = 'px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-amber-500/20 text-amber-200 border border-amber-400/40';
        badge.innerHTML = '<i class="fa-solid fa-database mr-1"></i> Local Mode (Connect Cloud in Admin)';
      }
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
          await fetch(`${fbUrl}/apna_patho_labs/bookings.json`, {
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
        const res = await fetch(`${fbUrl}/apna_patho_labs/bookings.json`);
        if (res.ok) {
          const data = await res.json();
          if (Array.isArray(data)) {
            bookings = data;
            localStorage.setItem(STORAGE_KEY_BOOKINGS, JSON.stringify(bookings));
            renderAll();
          } else if (data === null) {
            bookings = [];
            localStorage.setItem(STORAGE_KEY_BOOKINGS, JSON.stringify(bookings));
            renderAll();
          }
        }
      } catch (err) {
        console.error('Firebase pull error:', err);
      }
    }

    function formatNow() {
      return new Date().toLocaleString('en-IN', {
        day: '2-digit',
        month: 'short',
        year: 'numeric',
        hour: '2-digit',
        minute: '2-digit',
        hour12: true
      });
    }

    // =========================================================================
    // 3. RENDER PACKAGES, STATS, TRACKER, PHLEBOTOMIST & ADMIN
    // =========================================================================
    function renderPackages() {
      const grid = document.getElementById('packagesGrid');
      const select = document.getElementById('custPackage');

      grid.innerHTML = PACKAGES.map(pkg => `
        <div class="glass-card rounded-2xl p-5 flex flex-col justify-between hover:-translate-y-0.5 transition">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="w-10 h-10 rounded-xl bg-red-50 crimson-text flex items-center justify-center text-lg">
                <i class="fa-solid ${pkg.icon}"></i>
              </span>
              <span class="text-[11px] font-bold bg-blue-50 text-[#0f294a] px-2.5 py-1 rounded-full">${pkg.badge}</span>
            </div>
            <h3 class="text-lg font-extrabold navy-text">${pkg.name}</h3>
            <p class="text-xs text-slate-500 mt-1">Includes: ${pkg.tests.join(', ')}</p>
          </div>
          <div class="mt-5 pt-4 border-t border-slate-100 flex items-center justify-between">
            <div class="text-2xl font-extrabold crimson-text">₹${pkg.price}</div>
            <button type="button" onclick="selectPackageForBooking('${pkg.id}')" class="navy-bg hover:bg-slate-900 text-white text-xs font-bold px-4 py-2 rounded-xl transition">
              Book Now →
            </button>
          </div>
        </div>
      `).join('');

      select.innerHTML = PACKAGES.map(pkg => `<option value="${pkg.id}">${pkg.name} (₹${pkg.price})</option>`).join('');
      updateSelectedPkgPrice();
    }

    function updateSelectedPkgPrice() {
      const pkgId = document.getElementById('custPackage').value;
      const pkg = PACKAGES.find(p => p.id === pkgId) || PACKAGES[0];
      document.getElementById('selectedPkgAmount').textContent = `₹${pkg.price}`;
    }

    window.selectPackageForBooking = function(pkgId) {
      document.getElementById('custPackage').value = pkgId;
      updateSelectedPkgPrice();
      document.getElementById('booking-section').scrollIntoView({ behavior: 'smooth' });
    };

    function renderStats() {
      document.getElementById('statTotal').textContent = bookings.length;
      const collectedCount = bookings.filter(b => {
        const idx = STAGES.indexOf(b.stage);
        return idx >= STAGES.indexOf('Sample Collected');
      }).length;
      const pendingPayCount = bookings.filter(b => b.paymentStatus !== 'Paid').length;
      const readyCount = bookings.filter(b => b.stage === 'Report Ready').length;

      document.getElementById('statCollected').textContent = collectedCount;
      document.getElementById('statPendingPay').textContent = pendingPayCount;
      document.getElementById('statReports').textContent = readyCount;
    }

    function renderTracker(queryText = '') {
      const area = document.getElementById('trackerResultArea');
      const q = (queryText || '').trim().toLowerCase();

      let match = null;
      if (q) {
        match = bookings.find(b =>
          b.id.toLowerCase().includes(q) ||
          b.name.toLowerCase().includes(q) ||
          b.phone.toLowerCase().includes(q)
        );
        if (match) selectedPatientBookingId = match.id;
      } else if (selectedPatientBookingId) {
        match = bookings.find(b => b.id === selectedPatientBookingId) || null;
      }

      if (!match) {
        area.innerHTML = `
          <div class="text-center py-8 px-4 bg-slate-50 rounded-xl border border-dashed border-slate-300 text-xs text-slate-500">
            ${q ? `No booking found matching "<strong>${escapeHtml(queryText)}</strong>".` : 'No patient selected yet. Book a test or search using Patient Name, Mobile Number, or Booking ID.'}
          </div>`;
        return;
      }

      const currentStageIdx = STAGES.indexOf(match.stage);
      const isReportReady = match.stage === 'Report Ready';

      const stageHtml = STAGES.map((st, idx) => {
        const done = idx <= currentStageIdx;
        const ts = match.stageTimestamps && match.stageTimestamps[st] ? match.stageTimestamps[st] : 'Pending';
        return `
          <div class="flex items-start justify-between gap-3 py-2 border-b border-slate-100 last:border-none">
            <div class="flex items-center gap-2.5">
              <span class="w-6 h-6 rounded-full text-xs font-bold flex items-center justify-center ${done ? 'bg-emerald-600 text-white' : 'bg-slate-200 text-slate-600'}">
                ${done ? '<i class="fa-solid fa-check"></i>' : (idx + 1)}
              </span>
              <span class="text-xs sm:text-sm font-bold ${done ? 'navy-text' : 'text-slate-400'}">${st}</span>
            </div>
            <span class="text-[11px] font-medium ${done ? 'text-slate-600' : 'text-slate-400'} text-right">${ts}</span>
          </div>`;
      }).join('');

      const whatsappAlertText = encodeURIComponent(
        `Namaste ${match.name}, Apna Patho Labs update for Booking ID ${match.id}: Current Status is "${match.stage}" (${match.paymentMethod} - ${match.paymentStatus}). Helpline: 9754386505.`
      );

      area.innerHTML = `
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-4">
          <div class="flex flex-wrap items-start justify-between gap-2">
            <div>
              <div class="text-xs font-extrabold crimson-text">Booking ID: ${match.id}</div>
              <h3 class="text-lg font-extrabold navy-text">${escapeHtml(match.name)} <span class="text-xs font-semibold text-slate-500">(${match.age}Y / ${match.gender})</span></h3>
              <div class="text-xs text-slate-600"><i class="fa-solid fa-phone mr-1"></i> ${match.phone} • <i class="fa-solid fa-location-dot ml-1 mr-1"></i> ${escapeHtml(match.address)}</div>
            </div>
            <div class="text-right">
              <div class="text-xs font-extrabold navy-text">${escapeHtml(match.packageName)} (₹${match.amount})</div>
              <span class="inline-block mt-1 text-[11px] font-bold px-2.5 py-0.5 rounded-full ${match.paymentStatus === 'Paid' ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-800'}">
                ${match.paymentMethod} • ${match.paymentStatus}
              </span>
            </div>
          </div>

          <div class="bg-white rounded-xl p-3 border border-slate-200">
            <div class="text-xs font-extrabold uppercase text-slate-500 mb-2">Stage-by-Stage Timeline</div>
            ${stageHtml}
          </div>

          <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
            <a href="https://wa.me/91${match.phone}?text=${whatsappAlertText}" target="_blank" rel="noopener" class="inline-flex items-center gap-1.5 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-3.5 py-2 rounded-xl transition">
              <i class="fa-brands fa-whatsapp text-sm"></i> WhatsApp Status Alert
            </a>

            ${isReportReady
              ? `<button type="button" onclick="downloadReportPdf('${match.id}')" class="inline-flex items-center gap-1.5 navy-bg hover:bg-slate-900 text-white text-xs font-bold px-4 py-2 rounded-xl shadow transition">
                   <i class="fa-solid fa-file-pdf"></i> Download PDF Report
                 </button>`
              : `<span class="text-xs font-semibold text-slate-500 bg-white px-3 py-2 rounded-xl border border-slate-200">
                   <i class="fa-solid fa-hourglass-half mr-1 text-amber-500"></i> PDF available once Report Ready
                 </span>`
            }
          </div>
        </div>`;
    }

    function renderPhlebotomistWorkspace() {
      const loginForm = document.getElementById('phlebLoginForm');
      const sessionBar = document.getElementById('phlebSessionBar');
      const workspace = document.getElementById('phlebWorkspace');

      if (!activePhleb) {
        loginForm.classList.remove('hidden');
        sessionBar.classList.add('hidden');
        workspace.classList.add('hidden');
        return;
      }

      loginForm.classList.add('hidden');
      sessionBar.classList.remove('hidden');
      sessionBar.classList.add('flex');
      document.getElementById('phlebActiveLabel').textContent = `${activePhleb.name} (${activePhleb.id})`;
      workspace.classList.remove('hidden');

      const assigned = bookings.filter(b => b.assignedPhleb === activePhleb.id);
      if (assigned.length === 0) {
        workspace.innerHTML = `<div class="p-5 bg-slate-50 rounded-xl border border-slate-200 text-xs text-slate-600">No patients currently assigned to <strong>${activePhleb.name}</strong>.</div>`;
        return;
      }

      workspace.innerHTML = assigned.map(b => `
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-3">
          <div class="flex flex-wrap items-start justify-between gap-3">
            <div>
              <div class="text-xs font-extrabold crimson-text">${b.id} • ${escapeHtml(b.packageName)} (₹${b.amount})</div>
              <h4 class="text-base font-extrabold navy-text">${escapeHtml(b.name)} (${b.age}Y / ${b.gender})</h4>
              <div class="text-xs text-slate-700 mt-0.5"><i class="fa-solid fa-phone mr-1"></i> ${b.phone}</div>
              <div class="text-xs font-semibold text-blue-900 mt-1"><i class="fa-solid fa-map-location-dot mr-1"></i> Location: ${escapeHtml(b.address)}</div>
            </div>
            <div class="text-right">
              <span class="text-xs font-bold px-2.5 py-1 rounded-full ${b.paymentStatus === 'Paid' ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-800'}">
                ${b.paymentMethod}: ${b.paymentStatus}
              </span>
              <div class="text-xs font-bold navy-text mt-2">Stage: ${b.stage}</div>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-2 pt-2 border-t border-slate-200">
            <select id="phlebStage_${b.id}" class="px-3 py-2 border border-slate-300 rounded-xl text-xs font-semibold bg-white">
              ${STAGES.map(st => `<option value="${st}" ${b.stage === st ? 'selected' : ''}>${st}</option>`).join('')}
            </select>
            <select id="phlebPay_${b.id}" class="px-3 py-2 border border-slate-300 rounded-xl text-xs font-semibold bg-white">
              <option value="Pending" ${b.paymentStatus === 'Pending' ? 'selected' : ''}>Payment: Pending</option>
              <option value="Paid" ${b.paymentStatus === 'Paid' ? 'selected' : ''}>Payment: Paid</option>
            </select>
            <button type="button" onclick="phlebUpdateBooking('${b.id}')" class="navy-bg hover:bg-slate-900 text-white font-bold py-2 px-3 rounded-xl text-xs transition">
              <i class="fa-solid fa-floppy-disk mr-1"></i> Update Status
            </button>
          </div>
        </div>
      `).join('');
    }

    window.phlebUpdateBooking = async function(bookingId) {
      if (!activePhleb) return;
      const b = bookings.find(item => item.id === bookingId && item.assignedPhleb === activePhleb.id);
      if (!b) return;

      const newStage = document.getElementById(`phlebStage_${bookingId}`).value;
      const newPay = document.getElementById(`phlebPay_${bookingId}`).value;

      b.stage = newStage;
      b.paymentStatus = newPay;
      b.stageTimestamps = b.stageTimestamps || {};
      b.stageTimestamps[newStage] = formatNow();

      await saveAllBookings();
      alert('Patient collection & payment status updated.');
    };

    function renderAdminWorkspace() {
      const loginForm = document.getElementById('adminLoginForm');
      const sessionBar = document.getElementById('adminSessionBar');
      const workspace = document.getElementById('adminWorkspace');

      if (!isAdminLoggedIn) {
        loginForm.classList.remove('hidden');
        sessionBar.classList.add('hidden');
        workspace.classList.add('hidden');
        return;
      }

      loginForm.classList.add('hidden');
      sessionBar.classList.remove('hidden');
      sessionBar.classList.add('flex');
      workspace.classList.remove('hidden');

      document.getElementById('firebaseUrlInput').value = getFirebaseUrl();

      const container = document.getElementById('adminBookingsContainer');
      if (bookings.length === 0) {
        container.innerHTML = `<div class="p-6 bg-slate-50 rounded-xl border border-slate-200 text-center text-xs text-slate-600">No bookings yet. Once a patient books a test, it will appear here for staff assignment, payment update, and report value entry.</div>`;
        return;
      }

      container.innerHTML = bookings.map(b => {
        const pkg = PACKAGES.find(p => p.id === b.packageId) || PACKAGES[0];
        const reportValues = b.reportValues || {};

        const paramInputsHtml = pkg.parameters.map((param, pIdx) => {
          const val = reportValues[param.name] !== undefined ? reportValues[param.name] : '';
          return `
            <div class="bg-slate-50 p-2.5 rounded-xl border border-slate-200">
              <div class="text-[11px] font-bold navy-text">${param.name}</div>
              <div class="text-[10px] text-slate-500 mb-1">Ref: ${param.ref} ${param.unit}</div>
              <input type="text" data-param="${escapeHtml(param.name)}" id="val_${b.id}_${pIdx}" value="${escapeHtml(String(val))}" placeholder="Enter value (${param.unit})" class="w-full px-2.5 py-1.5 bg-white border border-slate-300 rounded-lg text-xs focus:outline-none focus:border-[#0f294a]" />
            </div>`;
        }).join('');

        return `
          <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm space-y-4">
            <div class="flex flex-wrap items-start justify-between gap-3 border-b border-slate-100 pb-3">
              <div>
                <div class="text-xs font-extrabold crimson-text">${b.id} • Booked: ${b.createdAt}</div>
                <h4 class="text-base font-extrabold navy-text">${escapeHtml(b.name)} (${b.age}Y / ${b.gender}) — ${b.phone}</h4>
                <div class="text-xs text-slate-600"><i class="fa-solid fa-location-dot mr-1"></i> ${escapeHtml(b.address)}</div>
              </div>
              <div class="text-right">
                <div class="text-sm font-extrabold navy-text">${escapeHtml(b.packageName)} — ₹${b.amount}</div>
                <div class="text-xs font-semibold text-slate-600">${b.paymentMethod} • <span class="${b.paymentStatus === 'Paid' ? 'text-emerald-700 font-bold' : 'text-amber-700 font-bold'}">${b.paymentStatus}</span></div>
              </div>
            </div>

            <!-- Assign Staff, Stage & Payment -->
            <div class="grid grid-cols-1 sm:grid-cols-4 gap-2.5">
              <div>
                <label class="block text-[11px] font-bold text-slate-600 mb-1">Assign Phlebotomist</label>
                <select id="admPhleb_${b.id}" class="w-full px-2.5 py-2 border border-slate-300 rounded-xl text-xs bg-white">
                  <option value="">-- Unassigned --</option>
                  ${PHLEBOTOMISTS.map(p => `<option value="${p.id}" ${b.assignedPhleb === p.id ? 'selected' : ''}>${p.name}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="block text-[11px] font-bold text-slate-600 mb-1">Booking / Report Stage</label>
                <select id="admStage_${b.id}" class="w-full px-2.5 py-2 border border-slate-300 rounded-xl text-xs bg-white">
                  ${STAGES.map(st => `<option value="${st}" ${b.stage === st ? 'selected' : ''}>${st}</option>`).join('')}
                </select>
              </div>
              <div>
                <label class="block text-[11px] font-bold text-slate-600 mb-1">Payment Status</label>
                <select id="admPay_${b.id}" class="w-full px-2.5 py-2 border border-slate-300 rounded-xl text-xs bg-white">
                  <option value="Pending" ${b.paymentStatus === 'Pending' ? 'selected' : ''}>Pending</option>
                  <option value="Paid" ${b.paymentStatus === 'Paid' ? 'selected' : ''}>Paid</option>
                </select>
              </div>
              <div class="flex items-end">
                <button type="button" onclick="adminSaveMeta('${b.id}')" class="w-full navy-bg hover:bg-slate-900 text-white font-bold py-2 px-3 rounded-xl text-xs transition">
                  Save Assignment &amp; Stage
                </button>
              </div>
            </div>

            <!-- Test Values Entry & Publish -->
            <div class="pt-2 border-t border-slate-100 space-y-3">
              <div class="text-xs font-extrabold navy-text"><i class="fa-solid fa-flask-vial mr-1 crimson-text"></i> Enter Test Values &amp; Publish Report</div>
              <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2.5">
                ${paramInputsHtml}
              </div>
              <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
                <button type="button" onclick="adminSaveReportValues('${b.id}', false)" class="bg-slate-800 hover:bg-slate-900 text-white font-bold px-4 py-2 rounded-xl text-xs transition">
                  <i class="fa-solid fa-save mr-1"></i> Save Test Values
                </button>
                <button type="button" onclick="adminSaveReportValues('${b.id}', true)" class="bg-emerald-600 hover:bg-emerald-700 text-white font-bold px-4 py-2 rounded-xl text-xs transition">
                  <i class="fa-solid fa-file-circle-check mr-1"></i> Publish Report (Set Ready)
                </button>
              </div>
            </div>
          </div>`;
      }).join('');
    }

    window.adminSaveMeta = async function(bookingId) {
      const b = bookings.find(item => item.id === bookingId);
      if (!b) return;
      const newPhleb = document.getElementById(`admPhleb_${bookingId}`).value;
      const newStage = document.getElementById(`admStage_${bookingId}`).value;
      const newPay = document.getElementById(`admPay_${bookingId}`).value;

      if (newPhleb && b.assignedPhleb !== newPhleb) {
        b.assignedPhleb = newPhleb;
        b.stageTimestamps['Phlebotomist Assigned'] = formatNow();
        if (b.stage === 'Booking Confirmed') {
          b.stage = 'Phlebotomist Assigned';
        }
      }
      b.stage = newStage;
      b.paymentStatus = newPay;
      b.stageTimestamps[newStage] = formatNow();

      await saveAllBookings();
      alert('Assignment, stage & payment updated.');
    };

    window.adminSaveReportValues = async function(bookingId, publishReport) {
      const b = bookings.find(item => item.id === bookingId);
      if (!b) return;
      const pkg = PACKAGES.find(p => p.id === b.packageId) || PACKAGES[0];
      const vals = {};

      pkg.parameters.forEach((param, idx) => {
        const inputEl = document.getElementById(`val_${bookingId}_${idx}`);
        if (inputEl) {
          vals[param.name] = inputEl.value.trim();
        }
      });

      b.reportValues = vals;
      if (publishReport) {
        b.stage = 'Report Ready';
        b.stageTimestamps['Report Ready'] = formatNow();
      }

      await saveAllBookings();
      alert(publishReport ? 'Test values saved and Report marked Ready for PDF download!' : 'Test values saved.');
    };

    // =========================================================================
    // 4. REAL PDF REPORT GENERATOR (jsPDF)
    // =========================================================================
    window.downloadReportPdf = function(bookingId) {
      const b = bookings.find(item => item.id === bookingId);
      if (!b) return;
      const pkg = PACKAGES.find(p => p.id === b.packageId) || PACKAGES[0];
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF();

      // Header Banner
      doc.setFillColor(15, 41, 74);
      doc.rect(0, 0, 210, 32, 'F');
      doc.setTextColor(255, 255, 255);
      doc.setFontSize(18);
      doc.setFont('helvetica', 'bold');
      doc.text('APNA PATHO LABS', 14, 15);
      doc.setFontSize(9);
      doc.setFont('helvetica', 'normal');
      doc.text('Jagannath Puri, Durga Mandir Ke Pass, Neelbad, Bhopal | Ph: 9754386505 / 9754386506', 14, 24);

      // Patient Details
      doc.setTextColor(15, 41, 74);
      doc.setFontSize(11);
      doc.setFont('helvetica', 'bold');
      doc.text('PATIENT & TEST SUMMARY', 14, 43);

      doc.setFontSize(10);
      doc.setFont('helvetica', 'normal');
      doc.text(`Booking ID: ${b.id}`, 14, 51);
      doc.text(`Patient Name: ${b.name}`, 14, 57);
      doc.text(`Age / Gender: ${b.age} Yrs / ${b.gender}`, 14, 63);
      doc.text(`Mobile: ${b.phone}`, 115, 51);
      doc.text(`Package: ${b.packageName}`, 115, 57);
      doc.text(`Report Status: ${b.stage}`, 115, 63);

      // Table Header
      let y = 76;
      doc.setFillColor(211, 47, 47);
      doc.rect(14, y - 6, 182, 8, 'F');
      doc.setTextColor(255, 255, 255);
      doc.setFont('helvetica', 'bold');
      doc.setFontSize(9);
      doc.text('Investigation / Parameter', 16, y);
      doc.text('Observed Value', 98, y);
      doc.text('Unit', 136, y);
      doc.text('Reference Range', 160, y);

      // Table Rows
      y += 8;
      doc.setTextColor(20, 20, 20);
      doc.setFont('helvetica', 'normal');
      const rVals = b.reportValues || {};

      pkg.parameters.forEach(param => {
        const obs = rVals[param.name] && rVals[param.name].trim() !== '' ? rVals[param.name] : 'Pending Entry';
        doc.text(String(param.name), 16, y);
        doc.setFont('helvetica', 'bold');
        doc.text(String(obs), 98, y);
        doc.setFont('helvetica', 'normal');
        doc.text(String(param.unit), 136, y);
        doc.text(String(param.ref), 160, y);
        y += 8;
      });

      y += 10;
      doc.setFontSize(8.5);
      doc.setTextColor(100, 100, 100);
      doc.text('Note: Please correlate clinical findings with your consulting physician. Timings: 8 AM - 12 PM & 3 PM - 9 PM.', 14, y);

      doc.save(`Apna_Patho_Labs_Report_${b.id}.pdf`);
    };

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    // =========================================================================
    // 5. EVENT LISTENERS & INITIALIZATION
    // =========================================================================
    document.getElementById('custPackage').addEventListener('change', updateSelectedPkgPrice);

    document.getElementById('bookingForm').addEventListener('submit', async function(e) {
      e.preventDefault();
      const name = document.getElementById('custName').value.trim();
      const phone = document.getElementById('custPhone').value.trim();
      const age = document.getElementById('custAge').value.trim();
      const gender = document.getElementById('custGender').value;
      const pkgId = document.getElementById('custPackage').value;
      const address = document.getElementById('custAddress').value.trim();
      const payMethod = document.querySelector('input[name="payMethod"]:checked').value;
      const pkg = PACKAGES.find(p => p.id === pkgId) || PACKAGES[0];

      const nowStr = formatNow();
      const bookingId = 'APL-' + Math.floor(100000 + Math.random() * 900000);

      const newBooking = {
        id: bookingId,
        name,
        phone,
        age,
        gender,
        packageId: pkg.id,
        packageName: pkg.name,
        amount: pkg.price,
        address,
        paymentMethod: payMethod,
        paymentStatus: 'Pending',
        stage: 'Booking Confirmed',
        assignedPhleb: '',
        createdAt: nowStr,
        stageTimestamps: {
          'Booking Confirmed': nowStr
        },
        reportValues: {}
      };

      bookings.unshift(newBooking);
      selectedPatientBookingId = bookingId;
      await saveAllBookings();

      const successBox = document.getElementById('bookingSuccessBox');
      successBox.classList.remove('hidden');
      successBox.innerHTML = `
        <div class="font-extrabold text-sm"><i class="fa-solid fa-circle-check mr-1"></i> Booking Confirmed! ID: ${bookingId}</div>
        <div>Patient: <strong>${escapeHtml(name)}</strong> | Package: <strong>${escapeHtml(pkg.name)} (₹${pkg.price})</strong> | Payment: <strong>${payMethod} (Pending)</strong></div>
        ${payMethod === 'UPI' ? '<div class="font-semibold">Please send UPI payment to <strong>9754386505</strong>. Status will be updated once verified.</div>' : ''}
      `;

      document.getElementById('bookingForm').reset();
      updateSelectedPkgPrice();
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
      const q = document.getElementById('trackerSearchInput').value.trim();
      renderTracker(q);
    });

    document.getElementById('phlebLoginForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const idVal = document.getElementById('phlebIdInput').value.trim().toUpperCase();
      const passVal = document.getElementById('phlebPassInput').value.trim();
      const found = PHLEBOTOMISTS.find(p => p.id === idVal && p.pass === passVal);
      if (!found) {
        alert('Invalid Phlebotomist ID or Password.');
        return;
      }
      activePhleb = found;
      document.getElementById('phlebLoginForm').reset();
      renderPhlebotomistWorkspace();
    });

    document.getElementById('phlebLogoutBtn').addEventListener('click', function() {
      activePhleb = null;
      renderPhlebotomistWorkspace();
    });

    document.getElementById('adminLoginForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const uVal = document.getElementById('adminUserInput').value.trim();
      const pVal = document.getElementById('adminPassInput').value.trim();
      if (uVal === ADMIN_CREDENTIALS.id && pVal === ADMIN_CREDENTIALS.pass) {
        isAdminLoggedIn = true;
        document.getElementById('adminLoginForm').reset();
        renderAdminWorkspace();
      } else {
        alert('Invalid Admin credentials.');
      }
    });

    document.getElementById('adminLogoutBtn').addEventListener('click', function() {
      isAdminLoggedIn = false;
      renderAdminWorkspace();
    });

    document.getElementById('saveFirebaseUrlBtn').addEventListener('click', async function() {
      const urlVal = document.getElementById('firebaseUrlInput').value.trim().replace(/\/+$/, '');
      if (!urlVal || !urlVal.startsWith('https://')) {
        alert('Please enter a valid https:// Firebase Realtime Database URL.');
        return;
      }
      localStorage.setItem(STORAGE_KEY_FB_URL, urlVal);
      updateCloudBadge();
      await pullFromFirebase();
      if (bookings.length > 0) {
        await saveAllBookings();
      }
      alert('Firebase Cloud Database connected!');
    });

    document.getElementById('clearCloudBtn').addEventListener('click', function() {
      localStorage.removeItem(STORAGE_KEY_FB_URL);
      document.getElementById('firebaseUrlInput').value = '';
      updateCloudBadge();
      alert('Disconnected from Cloud. Using Local storage.');
    });

    function renderAll() {
      renderStats();
      renderTracker();
      renderPhlebotomistWorkspace();
      renderAdminWorkspace();
    }

    // Boot
    loadLocalBookings();
    renderPackages();
    updateCloudBadge();
    renderAll();
    pullFromFirebase();
    setInterval(pullFromFirebase, 15000);
  </script>
</body>
</html>
