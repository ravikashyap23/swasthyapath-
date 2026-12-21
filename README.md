# swasthyapath-<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SwasthyaPath — AI-Powered Smart Healthcare Navigator</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'sans-serif'] },
          colors: {
            brand: {
              50: '#f0fdfa',
              100: '#ccfbf1',
              200: '#99f6e4',
              500: '#14b8a6',
              600: '#0d9488',
              700: '#0f766e',
              800: '#115e59',
              900: '#134e4a',
            }
          }
        }
      }
    };
  </script>
  <style>
    body { font-family: 'Inter', sans-serif; background-color: #f8fafc; color: #0f172a; }
    .fade-in { animation: fadeIn 0.22s ease-out; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }
    /* Custom subtle scrollbar */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #f1f5f9; }
    ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
    /* Range slider accent */
    input[type="range"] { accent-color: #0d9488; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Toast Notification Container (replaces alert/confirm) -->
  <div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- Top Navigation Bar -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-slate-200 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
      <!-- Brand Logo -->
      <div class="flex items-center gap-2.5 cursor-pointer" onclick="switchTab('dashboard')">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-brand-600 to-emerald-500 flex items-center justify-center shadow-sm text-white">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v12m6-6H6" />
          </svg>
        </div>
        <div class="leading-tight">
          <div class="font-extrabold text-slate-900 text-base sm:text-lg tracking-tight flex items-center gap-1.5">
            SwasthyaPath
            <span class="hidden md:inline-flex items-center px-1.5 py-0.5 rounded text-[10px] font-semibold bg-brand-50 text-brand-700 border border-brand-200">AI</span>
          </div>
          <div class="text-[11px] text-slate-500 hidden sm:block" data-i18n="tagline">Smart Healthcare Navigator • Tier 2 & 3 India</div>
        </div>
      </div>

      <!-- Right Controls -->
      <div class="flex items-center gap-2 sm:gap-3">
        <!-- Responsible AI / Indicative Notice Badge -->
        <button onclick="openModal('disclaimer-modal')" class="hidden lg:inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-amber-50 text-amber-800 border border-amber-200 text-xs font-medium hover:bg-amber-100 transition">
          <svg class="w-3.5 h-3.5 text-amber-600" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m9-.75a9 9 0 11-18 0 9 9 0 0118 0zm-9 3.75h.008v.008H12v-.008z" />
          </svg>
          <span data-i18n="notice_badge">Indicative Pricing • Non-Diagnostic AI</span>
        </button>

        <!-- Language Toggle -->
        <div class="flex items-center bg-slate-100 p-0.5 rounded-lg border border-slate-200" role="group" aria-label="Language toggle">
          <button id="lang-en" onclick="setLanguage('en')" class="px-2.5 py-1 text-xs font-semibold rounded-md transition bg-white text-brand-700 shadow-sm">EN</button>
          <button id="lang-hi" onclick="setLanguage('hi')" class="px-2.5 py-1 text-xs font-semibold rounded-md transition text-slate-600 hover:text-slate-900">हिंदी</button>
        </div>

        <!-- Role Switcher -->
        <div class="flex items-center bg-slate-100 p-0.5 rounded-lg border border-slate-200">
          <button id="role-patient" onclick="setRole('patient')" class="px-2.5 py-1 text-xs font-semibold rounded-md transition bg-brand-600 text-white shadow-sm" data-i18n="role_patient">Patient</button>
          <button id="role-admin" onclick="setRole('admin')" class="px-2.5 py-1 text-xs font-semibold rounded-md transition text-slate-600 hover:text-slate-900" data-i18n="role_admin">Admin</button>
        </div>

        <!-- Mobile Menu Toggle -->
        <button id="mobile-menu-btn" onclick="toggleMobileSidebar()" class="lg:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-100">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Workspace Wrapper -->
  <div class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-5 flex gap-6">

    <!-- Patient Sidebar Navigation -->
    <aside id="patient-sidebar" class="fixed inset-y-0 left-0 z-30 w-64 bg-white border-r border-slate-200 p-4 transform -translate-x-full transition-transform duration-200 lg:static lg:translate-x-0 lg:bg-transparent lg:border-0 lg:p-0 lg:w-60 lg:shrink-0">
      <div class="flex items-center justify-between lg:hidden mb-4 pb-3 border-b border-slate-100">
        <span class="font-bold text-slate-900">SwasthyaPath Menu</span>
        <button onclick="toggleMobileSidebar()" class="p-1.5 rounded-lg text-slate-500 hover:bg-slate-100">✕</button>
      </div>
      <nav class="space-y-1.5 sticky top-20">
        <button onclick="switchTab('dashboard')" data-tab="dashboard" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition">
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/></svg>
          <span data-i18n="nav_dashboard">Dashboard Overview</span>
        </button>
        <button onclick="switchTab('assistant')" data-tab="assistant" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition">
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z"/></svg>
          <span data-i18n="nav_assistant">AI Healthcare Assistant</span>
        </button>
        <button onclick="switchTab('estimator')" data-tab="estimator" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition">
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 7h6m0 10v-3m-3 3h.01M9 17h.01M9 14h.01M12 14h.01M15 11h.01M12 11h.01M9 11h.01M7 21h10a2 2 0 002-2V5a2 2 0 00-2-2H7a2 2 0 00-2 2v14a2 2 0 002 2z"/></svg>
          <span data-i18n="nav_estimator">Cost Estimator</span>
        </button>
        <button onclick="switchTab('discovery')" data-tab="discovery" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition">
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
          <span data-i18n="nav_discovery">Hospitals & Map</span>
        </button>
        <button onclick="switchTab('compare')" data-tab="compare" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition">
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 6l3 1m0 0l-3 9a5.002 5.002 0 006.001 0M6 7l3 9M6 7l6-2m6 2l3-1m-3 1l-3 9a5.002 5.002 0 006.001 0M18 7l3 9m-3-9l-6-2m0-2v2m0 16V5m0 16H9m3 0h3"/></svg>
          <span data-i18n="nav_compare">Compare & Rank</span>
        </button>
        <button onclick="switchTab('planner')" data-tab="planner" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition">
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"/></svg>
          <span data-i18n="nav_planner">Care Planner</span>
        </button>
        <button onclick="switchTab('summarizer')" data-tab="summarizer" class="nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition">
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
          <span data-i18n="nav_summarizer">Lab Report Summarizer</span>
          <span class="ml-auto text-[10px] font-bold px-1.5 py-0.5 rounded bg-emerald-100 text-emerald-700">AI</span>
        </button>

        <!-- Sidebar Disclaimer Card -->
        <div class="mt-6 p-3.5 rounded-xl bg-amber-50/80 border border-amber-200/80 text-xs text-amber-900">
          <div class="font-semibold flex items-center gap-1.5 mb-1">
            <svg class="w-3.5 h-3.5 text-amber-600 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            <span data-i18n="synthetic_title">Synthetic Demo Data</span>
          </div>
          <p class="text-[11px] leading-relaxed text-amber-800" data-i18n="synthetic_desc">All hospital pricing and medical records shown are illustrative synthetic datasets for Tier 2 & 3 cities. Not a medical diagnosis.</p>
        </div>
      </nav>
    </aside>

    <!-- Main Content Area -->
    <main class="flex-1 min-w-0">

      <!-- ========================= PATIENT VIEW SECTIONS ========================= -->
      <div id="patient-view">

        <!-- 1. DASHBOARD / HOME OVERVIEW -->
        <section id="tab-dashboard" class="tab-panel fade-in space-y-5">
          <!-- Hero Banner -->
          <div class="rounded-2xl bg-gradient-to-br from-brand-800 via-brand-700 to-emerald-600 text-white p-6 sm:p-7 shadow-md relative overflow-hidden">
            <div class="absolute right-0 top-0 w-64 h-64 bg-white/5 rounded-full -mr-16 -mt-16 pointer-events-none"></div>
            <div class="relative max-w-2xl">
              <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-white/15 text-brand-50 text-xs font-medium mb-3">
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-300 animate-pulse"></span>
                <span data-i18n="hero_pill">AI-Powered Navigation • Guwahati, Agartala, Jaipur, Indore, Nagpur</span>
              </span>
              <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight mb-2" data-i18n="hero_title">Find the right hospital and know your estimated cost before you visit.</h1>
              <p class="text-brand-100 text-sm sm:text-base mb-5 leading-relaxed" data-i18n="hero_desc">Navigate symptoms to the right specialty, compare transparent itemized cost ranges, and manage your family’s healthcare budget with confidence.</p>
              <div class="flex flex-wrap gap-2.5">
                <button onclick="switchTab('assistant')" class="px-4 py-2.5 rounded-xl bg-white text-brand-800 font-semibold text-sm hover:bg-brand-50 transition shadow-sm flex items-center gap-2">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z"/></svg>
                  <span data-i18n="cta_symptom">Start Symptom Check</span>
                </button>
                <button onclick="switchTab('estimator')" class="px-4 py-2.5 rounded-xl bg-brand-900/40 text-white border border-white/25 font-semibold text-sm hover:bg-brand-900/60 transition flex items-center gap-2">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 7h6m0 10v-3m-3 3h.01M9 17h.01M9 14h.01M12 14h.01M15 11h.01M12 11h.01M9 11h.01"/></svg>
                  <span data-i18n="cta_estimate">Estimate Treatment Cost</span>
                </button>
                <button onclick="jumpToEmergency()" class="px-4 py-2.5 rounded-xl bg-rose-600 text-white font-semibold text-sm hover:bg-rose-700 transition shadow-sm flex items-center gap-2">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/></svg>
                  <span data-i18n="cta_emergency">24×7 Emergency Nearby</span>
                </button>
              </div>
            </div>
          </div>

          <!-- KPI Cards Row -->
          <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
            <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
              <div class="flex items-center justify-between text-slate-500 text-xs font-medium mb-2">
                <span data-i18n="kpi_hospitals">Indexed Facilities</span>
                <span class="w-7 h-7 rounded-lg bg-brand-50 text-brand-600 flex items-center justify-center">🏥</span>
              </div>
              <div class="text-2xl font-bold text-slate-900" id="dash-hospital-count">12</div>
              <div class="text-xs text-emerald-600 font-medium mt-1">5 Tier 2/3 Cities Covered</div>
            </div>
            <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
              <div class="flex items-center justify-between text-slate-500 text-xs font-medium mb-2">
                <span data-i18n="kpi_budget">Saved Care Plan Budget</span>
                <span class="w-7 h-7 rounded-lg bg-emerald-50 text-emerald-600 flex items-center justify-center">💰</span>
              </div>
              <div class="text-2xl font-bold text-slate-900" id="dash-budget-total">₹12,000</div>
              <div class="text-xs text-slate-500 mt-1" id="dash-budget-spent">₹4,150 planned / tracked</div>
            </div>
            <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
              <div class="flex items-center justify-between text-slate-500 text-xs font-medium mb-2">
                <span data-i18n="kpi_reminders">Active Reminders</span>
                <span class="w-7 h-7 rounded-lg bg-sky-50 text-sky-600 flex items-center justify-center">📅</span>
              </div>
              <div class="text-2xl font-bold text-slate-900" id="dash-reminder-count">2</div>
              <div class="text-xs text-sky-600 font-medium mt-1 cursor-pointer hover:underline" onclick="switchTab('planner')">Manage schedule →</div>
            </div>
            <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
              <div class="flex items-center justify-between text-slate-500 text-xs font-medium mb-2">
                <span data-i18n="kpi_confidence">Avg. Pricing Confidence</span>
                <span class="w-7 h-7 rounded-lg bg-amber-50 text-amber-600 flex items-center justify-center">📊</span>
              </div>
              <div class="text-2xl font-bold text-slate-900">84%</div>
              <div class="text-xs text-amber-700 font-medium mt-1">Synthetic Reference Bands</div>
            </div>
          </div>

          <!-- Quick Action Grid -->
          <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
            <!-- Quick Symptom Shortcut -->
            <div class="lg:col-span-2 bg-white rounded-2xl p-5 border border-slate-200 shadow-sm">
              <div class="flex items-center justify-between mb-3">
                <h2 class="font-bold text-slate-900 text-base" data-i18n="quick_symptom_title">Quick Symptom Navigator</h2>
                <span class="text-xs px-2 py-0.5 rounded-full bg-slate-100 text-slate-600 font-medium">EN / हिंदी</span>
              </div>
              <p class="text-xs text-slate-500 mb-3" data-i18n="quick_symptom_sub">Describe your symptoms in plain language to get recommended specialties (non-diagnostic):</p>
              <div class="flex gap-2">
                <input id="dash-quick-input" type="text" placeholder="e.g. chest discomfort, knee pain, fever for 4 days, blurry vision..." class="flex-1 px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500" onkeydown="if(event.key==='Enter') quickSymptomJump()" />
                <button onclick="quickSymptomJump()" class="px-4 py-2.5 rounded-xl bg-brand-600 text-white font-semibold text-sm hover:bg-brand-700 transition shrink-0">Ask AI →</button>
              </div>
              <div class="flex flex-wrap gap-2 mt-3">
                <button onclick="quickPrompt('Knee pain and swelling for 2 weeks')" class="text-xs px-2.5 py-1 rounded-full bg-brand-50 text-brand-700 border border-brand-200 hover:bg-brand-100 transition">Knee pain & swelling</button>
                <button onclick="quickPrompt('Persistent fever and cough for 5 days')" class="text-xs px-2.5 py-1 rounded-full bg-brand-50 text-brand-700 border border-brand-200 hover:bg-brand-100 transition">Fever & cough</button>
                <button onclick="quickPrompt('Mere seene mein halka dard aur thakan hai')" class="text-xs px-2.5 py-1 rounded-full bg-brand-50 text-brand-700 border border-brand-200 hover:bg-brand-100 transition">सीने में हल्का दर्द (Hindi)</button>
                <button onclick="quickPrompt('Blurry vision and eye irritation')" class="text-xs px-2.5 py-1 rounded-full bg-brand-50 text-brand-700 border border-brand-200 hover:bg-brand-100 transition">Blurry vision</button>
              </div>
            </div>

            <!-- Bonus Feature Card -->
            <div class="bg-gradient-to-br from-slate-900 to-slate-800 text-white rounded-2xl p-5 shadow-sm flex flex-col justify-between">
              <div>
                <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded bg-emerald-500/20 text-emerald-300 text-[10px] font-bold uppercase tracking-wider mb-2">Bonus AI Feature</span>
                <h2 class="font-bold text-lg mb-1.5" data-i18n="lab_card_title">Smart Lab Report Summarizer</h2>
                <p class="text-slate-300 text-xs leading-relaxed mb-4" data-i18n="lab_card_desc">Simulate OCR extraction on a synthetic CBC or Lipid panel report to get plain-language notes and follow-up cost estimates.</p>
              </div>
              <button onclick="switchTab('summarizer')" class="w-full py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-white font-semibold text-sm transition">Open Summarizer →</button>
            </div>
          </div>
        </section>

        <!-- 2. AI HEALTHCARE ASSISTANT -->
        <section id="tab-assistant" class="tab-panel hidden fade-in">
          <div class="bg-white rounded-2xl border border-slate-200 shadow-sm flex flex-col h-[calc(100vh-8.5rem)] min-h-[540px]">
            <!-- Header -->
            <div class="px-5 py-3.5 border-b border-slate-200 flex items-center justify-between gap-3">
              <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-xl bg-brand-600 text-white flex items-center justify-center font-bold text-sm shadow-sm">AI</div>
                <div>
                  <h2 class="font-bold text-slate-900 text-sm sm:text-base" data-i18n="assistant_title">SwasthyaPath AI Healthcare Assistant</h2>
                  <p class="text-[11px] text-slate-500" data-i18n="assistant_sub">Specialty routing & cost guidance • No definitive medical diagnosis</p>
                </div>
              </div>
              <button onclick="clearChat()" class="text-xs px-2.5 py-1.5 rounded-lg border border-slate-200 text-slate-600 hover:bg-slate-50 font-medium">Clear Chat</button>
            </div>

            <!-- Messages Stream -->
            <div id="chat-messages" class="flex-1 overflow-y-auto p-4 sm:p-5 space-y-4 bg-slate-50/50">
              <!-- Initial Welcome Message injected by JS -->
            </div>

            <!-- Suggested Chips + Input Bar -->
            <div class="p-3.5 sm:p-4 border-t border-slate-200 bg-white rounded-b-2xl">
              <div class="flex flex-wrap gap-1.5 mb-2.5">
                <button onclick="sendChatPreset('I have knee pain and swelling for 2 weeks')" class="text-[11px] px-2.5 py-1 rounded-full bg-slate-100 hover:bg-brand-50 hover:text-brand-700 text-slate-700 transition">Knee pain</button>
                <button onclick="sendChatPreset('Mujhe 4 din se tez bukhar aur khansi hai')" class="text-[11px] px-2.5 py-1 rounded-full bg-slate-100 hover:bg-brand-50 hover:text-brand-700 text-slate-700 transition">बुखार और खांसी</button>
                <button onclick="sendChatPreset('Mild chest pain and shortness of breath')" class="text-[11px] px-2.5 py-1 rounded-full bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 transition">Chest pain (Red Flag)</button>
                <button onclick="sendChatPreset('Blurry vision and headache near eyes')" class="text-[11px] px-2.5 py-1 rounded-full bg-slate-100 hover:bg-brand-50 hover:text-brand-700 text-slate-700 transition">Blurry vision</button>
                <button onclick="sendChatPreset('Stomach acidity and upper abdomen pain')" class="text-[11px] px-2.5 py-1 rounded-full bg-slate-100 hover:bg-brand-50 hover:text-brand-700 text-slate-700 transition">Stomach pain</button>
              </div>
              <div class="flex gap-2">
                <input id="chat-input" type="text" placeholder="Type symptoms in English or Hindi (e.g., 'ghutne mein dard')..." class="flex-1 px-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500" onkeydown="if(event.key==='Enter') handleChatSend()" />
                <button onclick="handleChatSend()" class="px-5 py-2.5 rounded-xl bg-brand-600 text-white font-semibold text-sm hover:bg-brand-700 transition shadow-sm shrink-0">Send</button>
              </div>
            </div>
          </div>
        </section>

        <!-- 3. INTELLIGENT MEDICAL COST ESTIMATOR -->
        <section id="tab-estimator" class="tab-panel hidden fade-in space-y-5">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
            <div>
              <h2 class="text-xl font-bold text-slate-900" data-i18n="est_title">Intelligent Medical Cost Estimator</h2>
              <p class="text-xs sm:text-sm text-slate-500" data-i18n="est_sub">Itemized indicative cost bands tailored for Tier 2 & Tier 3 Indian cities.</p>
            </div>
            <span class="inline-flex items-center gap-1.5 self-start px-3 py-1 rounded-full bg-amber-50 border border-amber-200 text-amber-800 text-xs font-semibold">
              ⚠ Indicative Estimate Only
            </span>
          </div>

          <!-- Controls Panel -->
          <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1.5">City / Tier</label>
              <select id="est-city" onchange="calculateEstimate()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-500">
                <option value="Guwahati">Guwahati (Tier 2)</option>
                <option value="Agartala">Agartala (Tier 3)</option>
                <option value="Jaipur">Jaipur (Tier 2)</option>
                <option value="Indore">Indore (Tier 2)</option>
                <option value="Nagpur">Nagpur (Tier 2)</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1.5">Hospital Category</label>
              <select id="est-category" onchange="calculateEstimate()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-500">
                <option value="govt">Government / Public</option>
                <option value="trust">Charitable / Trust</option>
                <option value="private" selected>Private Tier-2 Hospital</option>
                <option value="corporate">Corporate Multi-Specialty</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1.5">Treatment / Procedure</label>
              <select id="est-procedure" onchange="calculateEstimate()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-500"></select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1.5">Room Category</label>
              <select id="est-room" onchange="calculateEstimate()" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-500">
                <option value="general">General Ward / OPD</option>
                <option value="semi">Semi-Private Room</option>
                <option value="private">Private Single Room</option>
              </select>
            </div>
          </div>

          <!-- Results Grid -->
          <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
            <!-- Summary Range Card -->
            <div class="bg-gradient-to-br from-brand-700 to-teal-900 text-white rounded-2xl p-6 shadow-md flex flex-col justify-between">
              <div>
                <div class="text-xs uppercase tracking-wider text-brand-200 font-semibold mb-1">Estimated Total Out-of-Pocket</div>
                <div id="est-total-range" class="text-3xl font-extrabold tracking-tight mb-2">₹0 – ₹0</div>
                <div id="est-meta-pill" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-white/15 text-xs font-medium mb-4">Confidence: 84% • Synthetic</div>
                <p id="est-notes" class="text-xs text-brand-100 leading-relaxed mb-4"></p>
              </div>
              <div class="space-y-2">
                <button onclick="addEstimateToPlanner()" class="w-full py-2.5 rounded-xl bg-white text-brand-800 font-bold text-sm hover:bg-brand-50 transition shadow-sm">+ Add to Care Planner</button>
                <button onclick="switchTab('compare')" class="w-full py-2 rounded-xl bg-white/10 hover:bg-white/20 text-white font-semibold text-xs border border-white/20 transition">Compare Hospitals for This →</button>
              </div>
            </div>

            <!-- Itemized Breakdown Table -->
            <div class="lg:col-span-2 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
              <div class="px-5 py-3.5 border-b border-slate-200 flex items-center justify-between">
                <h3 class="font-bold text-slate-900 text-sm">Itemized Cost Breakdown</h3>
                <span id="est-source-badge" class="text-[11px] px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-600 font-medium">Source: Synthetic Rate Card</span>
              </div>
              <div class="overflow-x-auto">
                <table class="w-full text-sm text-left">
                  <thead class="bg-slate-50 text-slate-600 text-xs uppercase border-b border-slate-200">
                    <tr>
                      <th class="px-5 py-3">Expense Component</th>
                      <th class="px-5 py-3">Indicative Range (INR)</th>
                      <th class="px-5 py-3">Confidence</th>
                      <th class="px-5 py-3">Provenance</th>
                    </tr>
                  </thead>
                  <tbody id="est-breakdown-body" class="divide-y divide-slate-100"></tbody>
                </table>
              </div>
              <div class="px-5 py-3 bg-amber-50 border-t border-amber-200/70 text-[11px] text-amber-900">
                <strong>Disclaimer:</strong> Indicative Estimate Only. Actual hospital billing depends on clinical complexity, doctor fees, consumables, insurance/PM-JAY eligibility, and duration of stay.
              </div>
            </div>
          </div>
        </section>

        <!-- 4. SMART HOSPITAL & DOCTOR DISCOVERY -->
        <section id="tab-discovery" class="tab-panel hidden fade-in space-y-5">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
            <div>
              <h2 class="text-xl font-bold text-slate-900" data-i18n="disc_title">Smart Hospital & Doctor Discovery</h2>
              <p class="text-xs sm:text-sm text-slate-500" data-i18n="disc_sub">Location-aware directory & stylized interactive map for Tier 2/3 India.</p>
            </div>
            <label class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-rose-50 border border-rose-200 text-rose-700 text-xs font-semibold cursor-pointer select-none self-start">
              <input id="filter-emergency" type="checkbox" onchange="renderDiscovery()" class="rounded text-rose-600 focus:ring-rose-500" />
              24×7 Emergency Only
            </label>
          </div>

          <!-- Filters Bar -->
          <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
            <input id="filter-search" type="text" oninput="renderDiscovery()" placeholder="Search hospital, doctor, lab..." class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500" />
            <select id="filter-city" onchange="renderDiscovery()" class="px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-500">
              <option value="ALL">All Cities</option>
              <option value="Guwahati">Guwahati</option>
              <option value="Agartala">Agartala</option>
              <option value="Jaipur">Jaipur</option>
              <option value="Indore">Indore</option>
              <option value="Nagpur">Nagpur</option>
            </select>
            <select id="filter-specialty" onchange="renderDiscovery()" class="px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-500">
              <option value="ALL">All Specialties</option>
              <option value="Orthopedics">Orthopedics</option>
              <option value="Cardiology">Cardiology</option>
              <option value="General Medicine">General Medicine</option>
              <option value="Ophthalmology">Ophthalmology</option>
              <option value="Gastroenterology">Gastroenterology</option>
              <option value="Diagnostics">Diagnostics / Lab</option>
            </select>
            <div class="flex flex-col justify-center">
              <div class="flex justify-between text-[11px] font-semibold text-slate-600 mb-0.5">
                <span>Max Distance</span>
                <span id="filter-dist-label">15 km</span>
              </div>
              <input id="filter-distance" type="range" min="2" max="20" value="15" oninput="document.getElementById('filter-dist-label').textContent = this.value + ' km'; renderDiscovery()" class="w-full" />
            </div>
          </div>

          <!-- Split Map + Directory -->
          <div class="grid grid-cols-1 lg:grid-cols-5 gap-5">
            <!-- Stylized Interactive SVG Map -->
            <div class="lg:col-span-2 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
              <div class="px-4 py-3 border-b border-slate-200 flex items-center justify-between">
                <span class="font-bold text-slate-800 text-xs uppercase tracking-wider">Interactive Map View</span>
                <span class="text-[11px] text-slate-500">Click any pin for details</span>
              </div>
              <div class="relative bg-teal-50/40 p-2 flex-1 min-h-[300px] flex items-center justify-center">
                <svg id="facility-map" viewBox="0 0 400 320" class="w-full h-full rounded-xl bg-[#eef7f6] border border-teal-100">
                  <!-- Decorative Map Grid / Roads / River -->
                  <path d="M0 160 Q 120 120, 200 180 T 400 140" fill="none" stroke="#bfdbfe" stroke-width="18" stroke-linecap="round" opacity="0.7" />
                  <path d="M40 0 L 90 320" fill="none" stroke="#ffffff" stroke-width="5" />
                  <path d="M220 0 L 180 320" fill="none" stroke="#ffffff" stroke-width="6" />
                  <path d="M0 80 L 400 110" fill="none" stroke="#ffffff" stroke-width="5" />
                  <path d="M0 245 L 400 225" fill="none" stroke="#ffffff" stroke-width="5" />
                  <!-- User "You Are Here" Pin -->
                  <circle cx="200" cy="160" r="14" fill="#0ea5e9" opacity="0.2" />
                  <circle cx="200" cy="160" r="6" fill="#0284c7" stroke="#ffffff" stroke-width="2" />
                  <text x="200" y="182" text-anchor="middle" font-size="9" font-weight="700" fill="#0369a1">You</text>
                  <!-- Dynamic Hospital Pins Group -->
                  <g id="map-pins-layer"></g>
                </svg>
              </div>
              <div id="map-selected-card" class="p-3.5 border-t border-slate-200 bg-slate-50 text-xs text-slate-600">
                Select a pin on the map to view facility highlights and quick comparison options.
              </div>
            </div>

            <!-- Facility List -->
            <div id="discovery-list" class="lg:col-span-3 space-y-3 max-h-[520px] overflow-y-auto pr-1"></div>
          </div>
        </section>

        <!-- 5. COMPARISON & DECISION SUPPORT -->
        <section id="tab-compare" class="tab-panel hidden fade-in space-y-5">
          <div>
            <h2 class="text-xl font-bold text-slate-900" data-i18n="cmp_title">Hospital Comparison & Decision Support</h2>
            <p class="text-xs sm:text-sm text-slate-500" data-i18n="cmp_sub">Select up to 3 hospitals and adjust your priorities to see explainable rankings.</p>
          </div>

          <!-- Weight Sliders & Treatment Selector -->
          <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-3 border-b border-slate-100">
              <div class="flex items-center gap-2.5">
                <label class="text-xs font-bold text-slate-700">Treatment:</label>
                <select id="cmp-procedure" onchange="renderComparison()" class="px-3 py-1.5 rounded-lg border border-slate-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-brand-500"></select>
              </div>
              <div class="flex flex-wrap items-center gap-2" id="cmp-hospital-selectors"></div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
              <div>
                <div class="flex justify-between text-xs font-semibold mb-1">
                  <span class="text-slate-700">Cost Affordability Weight</span>
                  <span id="w-cost-label" class="text-brand-700">45%</span>
                </div>
                <input id="w-cost" type="range" min="10" max="80" value="45" oninput="renderComparison()" class="w-full" />
              </div>
              <div>
                <div class="flex justify-between text-xs font-semibold mb-1">
                  <span class="text-slate-700">Distance Proximity Weight</span>
                  <span id="w-dist-label" class="text-brand-700">25%</span>
                </div>
                <input id="w-dist" type="range" min="10" max="80" value="25" oninput="renderComparison()" class="w-full" />
              </div>
              <div>
                <div class="flex justify-between text-xs font-semibold mb-1">
                  <span class="text-slate-700">Quality & Rating Weight</span>
                  <span id="w-qual-label" class="text-brand-700">30%</span>
                </div>
                <input id="w-qual" type="range" min="10" max="80" value="30" oninput="renderComparison()" class="w-full" />
              </div>
            </div>
          </div>

          <!-- AI Plain-English Explanation Banner -->
          <div id="cmp-explanation" class="rounded-2xl bg-brand-50 border border-brand-200 p-4 text-sm text-brand-900 flex items-start gap-3">
            <div class="w-8 h-8 rounded-xl bg-brand-600 text-white flex items-center justify-center font-bold text-xs shrink-0">AI</div>
            <div id="cmp-explanation-text" class="leading-relaxed"></div>
          </div>

          <!-- Side-by-Side Comparison Cards -->
          <div id="cmp-cards" class="grid grid-cols-1 md:grid-cols-3 gap-4"></div>
        </section>

        <!-- 6. PERSONALIZED HEALTHCARE PLANNER -->
        <section id="tab-planner" class="tab-panel hidden fade-in space-y-5">
          <div>
            <h2 class="text-xl font-bold text-slate-900" data-i18n="plan_title">Personalized Healthcare Planner</h2>
            <p class="text-xs sm:text-sm text-slate-500" data-i18n="plan_sub">Track planned consultations, lab tests, reminders, and manage your consent-based profile.</p>
          </div>

          <!-- Budget Progress Card -->
          <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
              <div>
                <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Care Plan Budget Utilization</div>
                <div class="text-xl font-extrabold text-slate-900"><span id="plan-spent-val">₹0</span> <span class="text-sm font-medium text-slate-500">of ₹<span id="plan-budget-val">12,000</span></span></div>
              </div>
              <div class="flex items-center gap-2">
                <label class="text-xs text-slate-600 font-medium">Set Budget (₹):</label>
                <input id="plan-budget-input" type="number" value="12000" min="1000" step="500" onchange="updateBudgetLimit()" class="w-28 px-2.5 py-1.5 rounded-lg border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-brand-500" />
              </div>
            </div>
            <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden">
              <div id="plan-progress-bar" class="h-full bg-brand-600 transition-all duration-300 rounded-full" style="width: 35%"></div>
            </div>
            <div id="plan-budget-status" class="text-xs text-emerald-700 font-medium mt-2">Within budget.</div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
            <!-- Checklist / Expenses -->
            <div class="lg:col-span-2 bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-4">
              <div class="flex items-center justify-between">
                <h3 class="font-bold text-slate-900 text-sm">Planned Items & Appointments</h3>
                <span class="text-xs text-slate-500" id="plan-item-count">0 items</span>
              </div>
              <div class="flex flex-col sm:flex-row gap-2">
                <input id="plan-new-title" type="text" placeholder="Add consultation, test, or medicine..." class="flex-1 px-3 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500" />
                <input id="plan-new-cost" type="number" placeholder="Est. ₹" class="w-full sm:w-28 px-3 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500" />
                <input id="plan-new-date" type="date" class="w-full sm:w-36 px-3 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500" />
                <button onclick="addPlannerItem()" class="px-4 py-2 rounded-xl bg-brand-600 text-white font-semibold text-sm hover:bg-brand-700 transition shrink-0">Add</button>
              </div>
              <div id="planner-items-list" class="space-y-2"></div>
            </div>

            <!-- Consent-Based Health Profile -->
            <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-3">
              <h3 class="font-bold text-slate-900 text-sm">Basic Health Profile (Consent-Based)</h3>
              <div class="flex items-center justify-between p-3 rounded-xl bg-brand-50 border border-brand-200 text-xs">
                <span class="font-semibold text-brand-900">Allow local profile personalization</span>
                <input id="profile-consent" type="checkbox" checked onchange="toggleConsent()" class="w-4 h-4 rounded text-brand-600" />
              </div>
              <div id="profile-fields" class="space-y-2.5">
                <div>
                  <label class="text-[11px] font-semibold text-slate-600">Age Group</label>
                  <select id="prof-age" class="w-full px-3 py-1.5 rounded-lg border border-slate-300 text-sm bg-white">
                    <option>18 – 30 years</option>
                    <option selected>31 – 45 years</option>
                    <option>46 – 60 years</option>
                    <option>60+ years</option>
                  </select>
                </div>
                <div>
                  <label class="text-[11px] font-semibold text-slate-600">Preferred City</label>
                  <select id="prof-city" class="w-full px-3 py-1.5 rounded-lg border border-slate-300 text-sm bg-white">
                    <option selected>Guwahati</option>
                    <option>Agartala</option>
                    <option>Jaipur</option>
                    <option>Indore</option>
                    <option>Nagpur</option>
                  </select>
                </div>
                <div>
                  <label class="text-[11px] font-semibold text-slate-600">Known Allergies / Notes (Synthetic)</label>
                  <input id="prof-notes" type="text" value="None reported" class="w-full px-3 py-1.5 rounded-lg border border-slate-300 text-sm" />
                </div>
                <button onclick="saveProfile()" class="w-full py-2 rounded-xl bg-slate-900 text-white text-xs font-semibold hover:bg-slate-800 transition">Save Preferences Locally</button>
              </div>
            </div>
          </div>
        </section>

        <!-- 7. SMART LAB REPORT SUMMARIZER (BONUS) -->
        <section id="tab-summarizer" class="tab-panel hidden fade-in space-y-5">
          <div>
            <h2 class="text-xl font-bold text-slate-900" data-i18n="sum_title">Smart Lab Report Summarizer (Simulated OCR)</h2>
            <p class="text-xs sm:text-sm text-slate-500" data-i18n="sum_sub">Upload a sample image/PDF or load a synthetic CBC / Lipid report to inspect plain-language guidance.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
            <!-- Upload / Sample Triggers -->
            <div class="bg-white rounded-2xl p-6 border-2 border-dashed border-slate-300 flex flex-col items-center justify-center text-center space-y-4">
              <div class="w-14 h-14 rounded-2xl bg-brand-50 text-brand-600 flex items-center justify-center">
                <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12"/></svg>
              </div>
              <div>
                <div class="font-bold text-slate-900 text-sm">Upload Synthetic Lab Report</div>
                <p class="text-xs text-slate-500 mt-1">Supports demo PDF/JPG/PNG (processed locally in browser — zero server storage)</p>
              </div>
              <input id="report-upload" type="file" accept=".pdf,.png,.jpg,.jpeg,.txt" onchange="handleReportUpload(event)" class="hidden" />
              <div class="flex flex-wrap justify-center gap-2">
                <button onclick="document.getElementById('report-upload').click()" class="px-4 py-2 rounded-xl border border-slate-300 text-slate-700 font-semibold text-xs hover:bg-slate-50 transition">Choose File</button>
                <button onclick="loadSampleReport('cbc')" class="px-4 py-2 rounded-xl bg-brand-600 text-white font-semibold text-xs hover:bg-brand-700 transition">Load Sample Synthetic CBC Report</button>
                <button onclick="loadSampleReport('lipid')" class="px-4 py-2 rounded-xl bg-emerald-600 text-white font-semibold text-xs hover:bg-emerald-700 transition">Load Sample Lipid Panel</button>
              </div>
              <div id="ocr-status" class="text-xs text-slate-500 font-medium hidden"></div>
            </div>

            <!-- Extracted OCR & Plain-Language Summary -->
            <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm flex flex-col justify-between min-h-[300px]">
              <div id="summary-placeholder" class="h-full flex flex-col items-center justify-center text-center text-slate-400 text-sm py-10">
                <svg class="w-10 h-10 mb-2 text-slate-300" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
                Load a sample synthetic report to view extracted markers, out-of-range flags, and non-diagnostic next steps.
              </div>
              <div id="summary-result" class="hidden space-y-4"></div>
            </div>
          </div>
        </section>
      </div>

      <!-- ========================= HOSPITAL ADMIN VIEW ========================= -->
      <div id="admin-view" class="hidden fade-in space-y-5">
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
          <div>
            <span class="inline-flex items-center px-2 py-0.5 rounded bg-slate-900 text-white text-[10px] font-bold uppercase tracking-wider mb-1">Hospital Administrator Portal</span>
            <h2 class="text-xl font-bold text-slate-900">Pricing Transparency & Data Quality Dashboard</h2>
            <p class="text-xs sm:text-sm text-slate-500">Updates made here immediately reflect in the Patient Cost Estimator and Comparison tools.</p>
          </div>
          <button onclick="setRole('patient')" class="self-start px-3.5 py-2 rounded-xl border border-slate-300 bg-white text-slate-700 text-xs font-semibold hover:bg-slate-50 transition">← Back to Patient View</button>
        </div>

        <!-- Admin Metrics -->
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
          <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
            <div class="text-xs font-medium text-slate-500">Published Package Entries</div>
            <div class="text-2xl font-bold text-slate-900 mt-1" id="admin-entry-count">6</div>
            <div class="text-xs text-emerald-600 font-medium mt-1">100% tagged with provenance</div>
          </div>
          <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
            <div class="text-xs font-medium text-slate-500">Average Confidence Score</div>
            <div class="text-2xl font-bold text-slate-900 mt-1" id="admin-avg-conf">84%</div>
            <div class="text-xs text-sky-600 font-medium mt-1">Verified Synthetic Baseline</div>
          </div>
          <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
            <div class="text-xs font-medium text-slate-500">Pending Anomalies</div>
            <div class="text-2xl font-bold text-slate-900 mt-1">0</div>
            <div class="text-xs text-slate-500 mt-1">No out-of-band spikes detected</div>
          </div>
        </div>

        <!-- Add / Update Procedure Price Form -->
        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm">
          <h3 class="font-bold text-slate-900 text-sm mb-3">Update Indicative Package Base Rate</h3>
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
            <select id="admin-proc-select" class="px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"></select>
            <input id="admin-new-min" type="number" placeholder="New Min Cost (₹)" class="px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            <input id="admin-new-max" type="number" placeholder="New Max Cost (₹)" class="px-3 py-2 rounded-xl border border-slate-300 text-sm" />
            <button onclick="adminUpdatePrice()" class="px-4 py-2 rounded-xl bg-brand-600 text-white font-semibold text-sm hover:bg-brand-700 transition">Publish Live Update</button>
          </div>
        </div>

        <!-- Live Pricing Table -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="px-5 py-3.5 border-b border-slate-200 font-bold text-slate-900 text-sm">Active Indicative Rate Cards</div>
          <div class="overflow-x-auto">
            <table class="w-full text-sm text-left">
              <thead class="bg-slate-50 text-slate-600 text-xs uppercase border-b border-slate-200">
                <tr>
                  <th class="px-5 py-3">Procedure / Package</th>
                  <th class="px-5 py-3">Specialty</th>
                  <th class="px-5 py-3">Base Min (₹)</th>
                  <th class="px-5 py-3">Base Max (₹)</th>
                  <th class="px-5 py-3">Confidence</th>
                  <th class="px-5 py-3">Data Source Label</th>
                </tr>
              </thead>
              <tbody id="admin-rates-body" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>
        </div>
      </div>
    </main>
  </div>

  <!-- Responsible AI / Disclaimer Modal -->
  <div id="disclaimer-modal" class="fixed inset-0 z-50 hidden bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl border border-slate-200 space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="font-bold text-slate-900 text-base">Responsible AI & Indicative Pricing Notice</h3>
        <button onclick="closeModal('disclaimer-modal')" class="text-slate-400 hover:text-slate-700">✕</button>
      </div>
      <ul class="text-xs text-slate-600 space-y-2 list-disc pl-4 leading-relaxed">
        <li><strong>Non-Diagnostic Guidance:</strong> SwasthyaPath recommends relevant medical specialties and next steps—it never provides a definitive diagnosis or replaces a qualified doctor.</li>
        <li><strong>Indicative Estimates:</strong> All rupee amounts are calculated from synthetic/illustrative datasets for Tier 2 and Tier 3 Indian cities and are not binding hospital quotes.</li>
        <li><strong>Privacy First:</strong> Your care plan, preferences, and simulated OCR lab report summaries run strictly in your browser without storing personal health data on external servers.</li>
      </ul>
      <button onclick="closeModal('disclaimer-modal')" class="w-full py-2.5 rounded-xl bg-brand-600 text-white font-semibold text-sm hover:bg-brand-700 transition">Understood</button>
    </div>
  </div>

  <script>
    /* =====================================================================
       1. SYNTHETIC DATASETS & TRANSLATIONS
       ===================================================================== */
    const I18N = {
      en: {
        tagline: "Smart Healthcare Navigator • Tier 2 & 3 India",
        notice_badge: "Indicative Pricing • Non-Diagnostic AI",
        role_patient: "Patient",
        role_admin: "Admin",
        nav_dashboard: "Dashboard Overview",
        nav_assistant: "AI Healthcare Assistant",
        nav_estimator: "Cost Estimator",
        nav_discovery: "Hospitals & Map",
        nav_compare: "Compare & Rank",
        nav_planner: "Care Planner",
        nav_summarizer: "Lab Report Summarizer",
        synthetic_title: "Synthetic Demo Data",
        synthetic_desc: "All hospital pricing and medical records shown are illustrative synthetic datasets for Tier 2 & 3 cities. Not a medical diagnosis.",
        hero_pill: "AI-Powered Navigation • Guwahati, Agartala, Jaipur, Indore, Nagpur",
        hero_title: "Find the right hospital and know your estimated cost before you visit.",
        hero_desc: "Navigate symptoms to the right specialty, compare transparent itemized cost ranges, and manage your family’s healthcare budget with confidence.",
        cta_symptom: "Start Symptom Check",
        cta_estimate: "Estimate Treatment Cost",
        cta_emergency: "24×7 Emergency Nearby",
        kpi_hospitals: "Indexed Facilities",
        kpi_budget: "Saved Care Plan Budget",
        kpi_reminders: "Active Reminders",
        kpi_confidence: "Avg. Pricing Confidence",
        quick_symptom_title: "Quick Symptom Navigator",
        quick_symptom_sub: "Describe your symptoms in plain language to get recommended specialties (non-diagnostic):",
        lab_card_title: "Smart Lab Report Summarizer",
        lab_card_desc: "Simulate OCR extraction on a synthetic CBC or Lipid panel report to get plain-language notes and follow-up cost estimates.",
        assistant_title: "SwasthyaPath AI Healthcare Assistant",
        assistant_sub: "Specialty routing & cost guidance • No definitive medical diagnosis",
        est_title: "Intelligent Medical Cost Estimator",
        est_sub: "Itemized indicative cost bands tailored for Tier 2 & Tier 3 Indian cities.",
        disc_title: "Smart Hospital & Doctor Discovery",
        disc_sub: "Location-aware directory & stylized interactive map for Tier 2/3 India.",
        cmp_title: "Hospital Comparison & Decision Support",
        cmp_sub: "Select up to 3 hospitals and adjust your priorities to see explainable rankings.",
        plan_title: "Personalized Healthcare Planner",
        plan_sub: "Track planned consultations, lab tests, reminders, and manage your consent-based profile.",
        sum_title: "Smart Lab Report Summarizer (Simulated OCR)",
        sum_sub: "Upload a sample image/PDF or load a synthetic CBC / Lipid report to inspect plain-language guidance."
      },
      hi: {
        tagline: "स्मार्ट हेल्थकेयर नेविगेटर • टियर 2 और 3 भारत",
        notice_badge: "अनुमानित मूल्य • गैर-निदान AI",
        role_patient: "रोगी (Patient)",
        role_admin: "एडमिन (Admin)",
        nav_dashboard: "डैशबोर्ड अवलोकन",
        nav_assistant: "AI स्वास्थ्य सहायक",
        nav_estimator: "खर्च अनुमानक",
        nav_discovery: "अस्पताल और मानचित्र",
        nav_compare: "तुलना और रैंकिंग",
        nav_planner: "देखभाल योजनाकार",
        nav_summarizer: "लैब रिपोर्ट सारांश",
        synthetic_title: "सिंथेटिक डेमो डेटा",
        synthetic_desc: "यहाँ दिखाए गए सभी अस्पताल मूल्य और रिकॉर्ड केवल डेमो के लिए हैं। यह चिकित्सा निदान नहीं है।",
        hero_pill: "AI नेविगेशन • गुवाहाटी, अगरतला, जयपुर, इंदौर, नागपुर",
        hero_title: "सही अस्पताल खोजें और जाने से पहले अनुमानित खर्च जानें।",
        hero_desc: "लक्षणों के आधार पर सही विशेषज्ञ जानें, पारदर्शी खर्च की तुलना करें और अपने परिवार के स्वास्थ्य बजट को आसानी से प्रबंधित करें।",
        cta_symptom: "लक्षण जांच शुरू करें",
        cta_estimate: "इलाज का खर्च जानें",
        cta_emergency: "24×7 आपातकालीन अस्पताल",
        kpi_hospitals: "सूचीबद्ध अस्पताल",
        kpi_budget: "सहेजा गया स्वास्थ्य बजट",
        kpi_reminders: "सक्रिय रिमाइंडर",
        kpi_confidence: "औसत मूल्य विश्वसनीयता",
        quick_symptom_title: "त्वरित लक्षण नेविगेटर",
        quick_symptom_sub: "सही डॉक्टर विशेषज्ञता जानने के लिए अपने लक्षण सरल भाषा में लिखें:",
        lab_card_title: "स्मार्ट लैब रिपोर्ट सारांश",
        lab_card_desc: "सिंथेटिक CBC या लिपिड रिपोर्ट का सरल भाषा में सारांश और फॉलो-अप खर्च देखें।",
        assistant_title: "स्वस्थपथ AI स्वास्थ्य सहायक",
        assistant_sub: "विशेषज्ञ मार्गदर्शन और खर्च अनुमान • कोई अंतिम निदान नहीं",
        est_title: "बुद्धिमान चिकित्सा खर्च अनुमानक",
        est_sub: "टियर 2 और टियर 3 शहरों के लिए विस्तृत अनुमानित खर्च।",
        disc_title: "स्मार्ट अस्पताल और डॉक्टर खोज",
        disc_sub: "दूरी, विशेषज्ञता और आपातकालीन सुविधा के अनुसार खोजें।",
        cmp_title: "अस्पताल तुलना और निर्णय सहायता",
        cmp_sub: "अपनी प्राथमिकता के अनुसार 3 अस्पतालों की तुलना और रैंकिंग करें।",
        plan_title: "व्यक्तिगत स्वास्थ्य योजनाकार",
        plan_sub: "परामर्श, जांच, बजट और रिमाइंडर एक साथ ट्रैक करें।",
        sum_title: "स्मार्ट लैब रिपोर्ट सारांश (सिम्युलेटेड OCR)",
        sum_sub: "सरल भाषा में मार्गदर्शन के लिए सैंपल रिपोर्ट लोड करें।"
      }
    };

    const CITY_MULTIPLIER = { Guwahati: 1.0, Agartala: 0.9, Jaipur: 1.08, Indore: 1.02, Nagpur: 1.05 };
    const CAT_MULTIPLIER = { govt: 0.35, trust: 0.65, private: 1.0, corporate: 1.48 };
    const ROOM_MULTIPLIER = { general: 1.0, semi: 1.25, private: 1.55 };

    let PROCEDURES = [
      { id: "ortho_eval", name: "Orthopedic Knee Evaluation & X-Ray", specialty: "Orthopedics", baseMin: 1600, baseMax: 3200, conf: 88, source: "Synthetic City Rate Card" },
      { id: "fever_panel", name: "Fever Workup & Basic Blood Panel", specialty: "General Medicine", baseMin: 900, baseMax: 1900, conf: 91, source: "Synthetic Lab Benchmark" },
      { id: "cardiac_screen", name: "Cardiac Screening (ECG + Echo)", specialty: "Cardiology", baseMin: 2400, baseMax: 4800, conf: 85, source: "Synthetic Tier-2 Hospital Avg" },
      { id: "cataract_pkg", name: "Cataract Surgery (Single Eye, Daycare)", specialty: "Ophthalmology", baseMin: 12000, baseMax: 24000, conf: 82, source: "Synthetic Package Benchmark" },
      { id: "gastro_endoscopy", name: "Upper GI Endoscopy & Consultation", specialty: "Gastroenterology", baseMin: 3500, baseMax: 6800, conf: 80, source: "Synthetic Diagnostic Avg" },
      { id: "lipid_cbc", name: "CBC + Lipid Profile Follow-up", specialty: "Diagnostics", baseMin: 700, baseMax: 1400, conf: 92, source: "Synthetic Reference Lab" }
    ];

    const HOSPITALS = [
      { id: 1, name: "Guwahati City Care Ortho & Trauma", city: "Guwahati", category: "private", specialty: "Orthopedics", distance: 3.2, rating: 4.5, emergency: true, priceIndex: 1.0, doctor: "Dr. R. Barman", avail: "Today, 4:00 PM", x: 145, y: 120, facilities: ["Digital X-Ray", "24×7 Trauma", "Physiotherapy"] },
      { id: 2, name: "Brahmaputra Public Medical Hospital", city: "Guwahati", category: "govt", specialty: "General Medicine", distance: 5.4, rating: 4.0, emergency: true, priceIndex: 0.42, doctor: "Dr. S. Kalita", avail: "Tomorrow, 9:30 AM", x: 265, y: 110, facilities: ["Govt Subsidized", "ICU", "Pharmacy"] },
      { id: 3, name: "DownTown Apex Multi-Specialty", city: "Guwahati", category: "corporate", specialty: "Cardiology", distance: 6.8, rating: 4.8, emergency: true, priceIndex: 1.45, doctor: "Dr. A. Das", avail: "Today, 6:00 PM", x: 310, y: 215, facilities: ["Cath Lab", "MRI", "Cashless TPA"] },
      { id: 4, name: "Northeast Vision & Eye Care", city: "Guwahati", category: "trust", specialty: "Ophthalmology", distance: 4.1, rating: 4.6, emergency: false, priceIndex: 0.72, doctor: "Dr. P. Saikia", avail: "Today, 3:15 PM", x: 120, y: 230, facilities: ["Phaco Surgery", "Optical Lab"] },
      { id: 5, name: "Agartala Trust General Hospital", city: "Agartala", category: "trust", specialty: "General Medicine", distance: 2.8, rating: 4.2, emergency: true, priceIndex: 0.65, doctor: "Dr. M. Debbarma", avail: "Today, 5:00 PM", x: 175, y: 95, facilities: ["Emergency Ward", "Diagnostic Lab"] },
      { id: 6, name: "Tripura Care Diagnostics & Heart", city: "Agartala", category: "private", specialty: "Cardiology", distance: 4.6, rating: 4.4, emergency: false, priceIndex: 0.95, doctor: "Dr. K. Saha", avail: "Tomorrow, 11:00 AM", x: 235, y: 245, facilities: ["Echo", "TMT", "Pathology"] },
      { id: 7, name: "Pink City Specialty Hospital", city: "Jaipur", category: "private", specialty: "Orthopedics", distance: 3.9, rating: 4.6, emergency: true, priceIndex: 1.05, doctor: "Dr. V. Sharma", avail: "Today, 2:30 PM", x: 95, y: 155, facilities: ["Joint Replacement", "CT Scan", "ICU"] },
      { id: 8, name: "Malwa Gastro & Liver Center", city: "Indore", category: "private", specialty: "Gastroenterology", distance: 3.5, rating: 4.7, emergency: false, priceIndex: 1.02, doctor: "Dr. N. Joshi", avail: "Today, 4:45 PM", x: 280, y: 150, facilities: ["Endoscopy", "Daycare Ward"] },
      { id: 9, name: "Orange City Public Hospital", city: "Nagpur", category: "govt", specialty: "General Medicine", distance: 4.9, rating: 4.1, emergency: true, priceIndex: 0.4, doctor: "Dr. R. Deshmukh", avail: "Tomorrow, 10:00 AM", x: 185, y: 265, facilities: ["24×7 Emergency", "Blood Bank"] },
      { id: 10, name: "Central India Lab & Imaging", city: "Nagpur", category: "trust", specialty: "Diagnostics", distance: 2.3, rating: 4.5, emergency: false, priceIndex: 0.7, doctor: "Dr. S. Kulkarni", avail: "Open until 9 PM", x: 240, y: 75, facilities: ["CBC/Lipid", "Ultrasound", "Home Sample"] }
    ];

    let appState = {
      lang: 'en',
      role: 'patient',
      activeTab: 'dashboard',
      selectedCompareIds: [1, 2, 3],
      budgetLimit: 12000,
      plannerItems: [
        { id: 1, title: "Orthopedic Specialist Consultation", cost: 650, date: "2026-12-23", done: false },
        { id: 2, title: "Knee Digital X-Ray (AP/Lat)", cost: 500, date: "2026-12-23", done: false },
        { id: 3, title: "CBC & CRP Reference Panel", cost: 850, date: "2026-12-26", done: true }
      ]
    };

    /* =====================================================================
       2. INITIALIZATION & UI HELPERS
       ===================================================================== */
    window.addEventListener('DOMContentLoaded', () => {
      populateProcedureSelects();
      initChatWelcome();
      switchTab('dashboard');
      calculateEstimate();
      renderDiscovery();
      renderComparison();
      renderPlanner();
      renderAdminPanel();
    });

    function showToast(msg, type = 'info') {
      const container = document.getElementById('toast-container');
      const colors = {
        success: 'bg-emerald-700 text-white',
        error: 'bg-rose-700 text-white',
        info: 'bg-slate-900 text-white'
      };
      const el = document.createElement('div');
      el.className = `pointer-events-auto px-4 py-3 rounded-xl shadow-lg text-xs font-medium fade-in ${colors[type] || colors.info}`;
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => { el.style.opacity = '0'; setTimeout(() => el.remove(), 250); }, 3200);
    }

    function openModal(id) { document.getElementById(id).classList.remove('hidden'); }
    function closeModal(id) { document.getElementById(id).classList.add('hidden'); }

    function toggleMobileSidebar() {
      const sb = document.getElementById('patient-sidebar');
      sb.classList.toggle('-translate-x-full');
    }

    function setLanguage(lang) {
      appState.lang = lang;
      document.getElementById('lang-en').className = lang === 'en'
        ? 'px-2.5 py-1 text-xs font-semibold rounded-md transition bg-white text-brand-700 shadow-sm'
        : 'px-2.5 py-1 text-xs font-semibold rounded-md transition text-slate-600 hover:text-slate-900';
      document.getElementById('lang-hi').className = lang === 'hi'
        ? 'px-2.5 py-1 text-xs font-semibold rounded-md transition bg-white text-brand-700 shadow-sm'
        : 'px-2.5 py-1 text-xs font-semibold rounded-md transition text-slate-600 hover:text-slate-900';

      document.querySelectorAll('[data-i18n]').forEach(el => {
        const key = el.getAttribute('data-i18n');
        if (I18N[lang][key]) el.textContent = I18N[lang][key];
      });
      showToast(lang === 'hi' ? 'भाषा हिंदी में बदल गई' : 'Language switched to English', 'info');
    }

    function setRole(role) {
      appState.role = role;
      const isPatient = role === 'patient';
      document.getElementById('patient-view').classList.toggle('hidden', !isPatient);
      document.getElementById('patient-sidebar').classList.toggle('hidden', !isPatient);
      document.getElementById('admin-view').classList.toggle('hidden', isPatient);

      document.getElementById('role-patient').className = isPatient
        ? 'px-2.5 py-1 text-xs font-semibold rounded-md transition bg-brand-600 text-white shadow-sm'
        : 'px-2.5 py-1 text-xs font-semibold rounded-md transition text-slate-600 hover:text-slate-900';
      document.getElementById('role-admin').className = !isPatient
        ? 'px-2.5 py-1 text-xs font-semibold rounded-md transition bg-slate-900 text-white shadow-sm'
        : 'px-2.5 py-1 text-xs font-semibold rounded-md transition text-slate-600 hover:text-slate-900';

      if (!isPatient) renderAdminPanel();
    }

    function switchTab(tabId) {
      appState.activeTab = tabId;
      document.querySelectorAll('.tab-panel').forEach(p => p.classList.add('hidden'));
      const target = document.getElementById('tab-' + tabId);
      if (target) target.classList.remove('hidden');

      document.querySelectorAll('.nav-btn').forEach(btn => {
        const active = btn.getAttribute('data-tab') === tabId;
        btn.className = active
          ? 'nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-semibold transition bg-brand-600 text-white shadow-sm'
          : 'nav-btn w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium transition text-slate-600 hover:bg-slate-100 hover:text-slate-900';
      });

      // Auto-close mobile drawer
      const sb = document.getElementById('patient-sidebar');
      if (window.innerWidth < 1024 && !sb.classList.contains('-translate-x-full')) {
        sb.classList.add('-translate-x-full');
      }
    }

    function populateProcedureSelects() {
      const ids = ['est-procedure', 'cmp-procedure', 'admin-proc-select'];
      ids.forEach(id => {
        const sel = document.getElementById(id);
        const prev = sel.value;
        sel.innerHTML = PROCEDURES.map(p => `<option value="${p.id}">${p.name}</option>`).join('');
        if (prev && PROCEDURES.some(p => p.id === prev)) sel.value = prev;
      });
    }

    function jumpToEmergency() {
      document.getElementById('filter-emergency').checked = true;
      document.getElementById('filter-city').value = 'ALL';
      document.getElementById('filter-specialty').value = 'ALL';
      switchTab('discovery');
      renderDiscovery();
      showToast('Showing 24×7 Emergency-capable facilities', 'error');
    }

    /* =====================================================================
       3. AI HEALTHCARE ASSISTANT (RULE-BASED MULTILINGUAL ROUTING)
       ===================================================================== */
    function initChatWelcome() {
      const box = document.getElementById('chat-messages');
      box.innerHTML = `
        <div class="flex items-start gap-2.5 max-w-2xl">
          <div class="w-8 h-8 rounded-lg bg-brand-600 text-white flex items-center justify-center text-xs font-bold shrink-0">AI</div>
          <div class="bg-white border border-slate-200 rounded-2xl rounded-tl-none px-4 py-3 text-sm text-slate-800 shadow-sm space-y-2">
            <p><strong>Namaste! I am SwasthyaPath AI.</strong> Tell me your symptoms in <strong>English or Hindi</strong> and I will suggest relevant medical specialties, indicative cost ranges, and nearby hospitals.</p>
            <p class="text-[11px] text-amber-800 bg-amber-50 px-2.5 py-1.5 rounded-lg border border-amber-200">⚠️ I do not provide definitive medical diagnoses. In case of severe emergency, call <strong>108 / 112</strong> immediately.</p>
          </div>
        </div>`;
    }

    function clearChat() { initChatWelcome(); }

    function quickSymptomJump() {
      const val = document.getElementById('dash-quick-input').value.trim();
      if (!val) return;
      switchTab('assistant');
      document.getElementById('chat-input').value = val;
      handleChatSend();
      document.getElementById('dash-quick-input').value = '';
    }

    function quickPrompt(text) {
      switchTab('assistant');
      document.getElementById('chat-input').value = text;
      handleChatSend();
    }

    function sendChatPreset(text) {
      document.getElementById('chat-input').value = text;
      handleChatSend();
    }

    function handleChatSend() {
      const input = document.getElementById('chat-input');
      const text = input.value.trim();
      if (!text) return;
      const box = document.getElementById('chat-messages');

      // Append User Bubble
      box.innerHTML += `
        <div class="flex justify-end">
          <div class="bg-brand-600 text-white rounded-2xl rounded-tr-none px-4 py-2.5 text-sm max-w-lg shadow-sm">${escapeHtml(text)}</div>
        </div>`;
      input.value = '';
      box.scrollTop = box.scrollHeight;

      // Determine routing response
      const q = text.toLowerCase();
      let reply = {
        specialty: "General Medicine",
        procId: "fever_panel",
        redFlag: false,
        en: "A General Physician is a reliable first step to evaluate general symptoms and advise whether a specialist or basic blood test is needed.",
        hi: "प्रारंभिक जांच और सही परामर्श के लिए पहले जनरल फिजिशियन (सामान्य चिकित्सक) से मिलना सबसे उपयुक्त है।"
      };

      if (q.includes('knee') || q.includes('joint') || q.includes('ghutn') || q.includes('back') || q.includes('fracture')) {
        reply = {
          specialty: "Orthopedics",
          procId: "ortho_eval",
          redFlag: false,
          en: "For persistent joint pain or swelling, consulting an **Orthopedic specialist** is recommended. They may advise a basic X-ray or physiotherapy.",
          hi: "जोड़ों या घुटने के दर्द व सूजन के लिए **ऑर्थोपेडिक (हड्डी रोग विशेषज्ञ)** से परामर्श लें।"
        };
      } else if (q.includes('chest') || q.includes('seene') || q.includes('breath') || q.includes('heart')) {
        reply = {
          specialty: "Cardiology",
          procId: "cardiac_screen",
          redFlag: true,
          en: "Chest discomfort or shortness of breath can be urgent. Please seek immediate **Emergency / Cardiology** evaluation and avoid self-driving.",
          hi: "सीने में दर्द या सांस लेने में तकलीफ गंभीर हो सकती है। कृपया तुरंत नजदीकी **आपातकालीन कक्ष / कार्डियोलॉजी** में जाएं।"
        };
      } else if (q.includes('eye') || q.includes('vision') || q.includes('blur') || q.includes('aankh')) {
        reply = {
          specialty: "Ophthalmology",
          procId: "cataract_pkg",
          redFlag: false,
          en: "Blurry vision or persistent eye irritation is best checked by an **Ophthalmologist** for a slit-lamp and vision checkup.",
          hi: "धुंधला दिखने या आंखों की परेशानी के लिए **नेत्र रोग विशेषज्ञ (Ophthalmologist)** से जांच कराएं।"
        };
      } else if (q.includes('stomach') || q.includes('acidity') || q.includes('pet') || q.includes('abdomen')) {
        reply = {
          specialty: "Gastroenterology",
          procId: "gastro_endoscopy",
          redFlag: false,
          en: "Ongoing upper abdominal pain or acidity can be evaluated by a **Gastroenterologist** or General Physician.",
          hi: "लगातार पेट दर्द या एसिडिटी के लिए **गैस्ट्रोएंटरोलॉजिस्ट** से परामर्श लेना उचित है।"
        };
      }

      const proc = PROCEDURES.find(p => p.id === reply.procId);
      const isHi = appState.lang === 'hi' || /bukhar|ghutn|seene|pet|aankh|dard/.test(q);

      setTimeout(() => {
        box.innerHTML += `
          <div class="flex items-start gap-2.5 max-w-2xl fade-in">
            <div class="w-8 h-8 rounded-lg bg-brand-600 text-white flex items-center justify-center text-xs font-bold shrink-0">AI</div>
            <div class="bg-white border border-slate-200 rounded-2xl rounded-tl-none px-4 py-3 text-sm text-slate-800 shadow-sm space-y-2.5">
              ${reply.redFlag ? `<div class="px-3 py-1.5 rounded-lg bg-rose-50 border border-rose-200 text-rose-800 text-xs font-bold">🚨 Red-Flag Alert: Consider 24×7 Emergency Care (Dial 108 / 112)</div>` : ''}
              <p>${(isHi ? reply.hi : reply.en).replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')}</p>
              <div class="flex flex-wrap items-center gap-2 pt-1">
                <span class="px-2.5 py-1 rounded-full bg-brand-50 text-brand-700 border border-brand-200 text-xs font-semibold">Suggested: ${reply.specialty}</span>
                <span class="px-2.5 py-1 rounded-full bg-slate-100 text-slate-700 text-xs font-medium">Indicative Range: ₹${proc.baseMin.toLocaleString()} – ₹${proc.baseMax.toLocaleString()}</span>
              </div>
              <div class="flex flex-wrap gap-2 pt-1">
                <button onclick="jumpFromChatToEstimator('${reply.procId}')" class="px-3 py-1.5 rounded-lg bg-brand-600 text-white text-xs font-semibold hover:bg-brand-700 transition">View Cost Breakdown →</button>
                <button onclick="jumpFromChatToDiscovery('${reply.specialty}')" class="px-3 py-1.5 rounded-lg border border-slate-300 text-slate-700 text-xs font-semibold hover:bg-slate-50 transition">Find ${reply.specialty} Hospitals</button>
              </div>
              <div class="text-[10px] text-slate-400">Non-diagnostic navigation guidance • Based on synthetic reference data.</div>
            </div>
          </div>`;
        box.scrollTop = box.scrollHeight;
      }, 320);
    }

    function jumpFromChatToEstimator(procId) {
      document.getElementById('est-procedure').value = procId;
      switchTab('estimator');
      calculateEstimate();
    }

    function jumpFromChatToDiscovery(spec) {
      document.getElementById('filter-specialty').value = spec;
      document.getElementById('filter-emergency').checked = false;
      switchTab('discovery');
      renderDiscovery();
    }

    /* =====================================================================
       4. INTELLIGENT MEDICAL COST ESTIMATOR
       ===================================================================== */
    function calculateEstimate() {
      const city = document.getElementById('est-city').value;
      const cat = document.getElementById('est-category').value;
      const procId = document.getElementById('est-procedure').value;
      const room = document.getElementById('est-room').value;

      const proc = PROCEDURES.find(p => p.id === procId) || PROCEDURES[0];
      const mult = (CITY_MULTIPLIER[city] || 1) * (CAT_MULTIPLIER[cat] || 1) * (ROOM_MULTIPLIER[room] || 1);

      const minTotal = Math.round((proc.baseMin * mult) / 50) * 50;
      const maxTotal = Math.round((proc.baseMax * mult) / 50) * 50;

      // Itemized shares
      const items = [
        { label: "Specialist Consultation", share: 0.18, conf: Math.min(96, proc.conf + 4), src: proc.source },
        { label: "Diagnostics & Imaging", share: 0.24, conf: proc.conf - 2, src: "Synthetic Lab Benchmark" },
        { label: "Primary Procedure / Care", share: 0.36, conf: proc.conf - 4, src: proc.source },
        { label: "Medicines & Consumables", share: 0.14, conf: proc.conf - 10, src: "Generic–Branded Band" },
        { label: "Follow-up Consultation", share: 0.08, conf: proc.conf, src: "Synthetic Policy Avg" }
      ];

      document.getElementById('est-total-range').textContent = `₹${minTotal.toLocaleString()} – ₹${maxTotal.toLocaleString()}`;
      document.getElementById('est-meta-pill').textContent = `Confidence: ${proc.conf}% • ${city} • Synthetic`;
      document.getElementById('est-notes').textContent = `Calculated for ${proc.name} at a ${cat.toUpperCase()} facility in ${city} (${room.toUpperCase()} room tier).`;
      document.getElementById('est-source-badge').textContent = `Source: ${proc.source}`;

      const tbody = document.getElementById('est-breakdown-body');
      tbody.innerHTML = items.map(it => {
        const lMin = Math.round((minTotal * it.share) / 10) * 10;
        const lMax = Math.round((maxTotal * it.share) / 10) * 10;
        const cColor = it.conf >= 85 ? 'bg-emerald-50 text-emerald-700 border-emerald-200' : 'bg-amber-50 text-amber-700 border-amber-200';
        return `
          <tr class="hover:bg-slate-50/80">
            <td class="px-5 py-3 font-medium text-slate-800">${it.label}</td>
            <td class="px-5 py-3 font-semibold text-slate-900">₹${lMin.toLocaleString()} – ₹${lMax.toLocaleString()}</td>
            <td class="px-5 py-3"><span class="px-2 py-0.5 rounded-full text-xs font-semibold border ${cColor}">${it.conf}%</span></td>
            <td class="px-5 py-3 text-xs text-slate-500">${it.src}</td>
          </tr>`;
      }).join('');
    }

    function addEstimateToPlanner() {
      const proc = PROCEDURES.find(p => p.id === document.getElementById('est-procedure').value);
      const city = document.getElementById('est-city').value;
      const cat = document.getElementById('est-category').value;
      const room = document.getElementById('est-room').value;
      const mult = (CITY_MULTIPLIER[city] || 1) * (CAT_MULTIPLIER[cat] || 1) * (ROOM_MULTIPLIER[room] || 1);
      const avg = Math.round((((proc.baseMin + proc.baseMax) / 2) * mult) / 50) * 50;

      appState.plannerItems.unshift({
        id: Date.now(),
        title: `${proc.name} (${city})`,
        cost: avg,
        date: "2026-12-28",
        done: false
      });
      renderPlanner();
      showToast(`Added "${proc.name}" (₹${avg.toLocaleString()}) to Care Planner`, 'success');
    }

    /* =====================================================================
       5. SMART HOSPITAL & DOCTOR DISCOVERY + SVG MAP
       ===================================================================== */
    function renderDiscovery() {
      const search = document.getElementById('filter-search').value.toLowerCase();
      const city = document.getElementById('filter-city').value;
      const spec = document.getElementById('filter-specialty').value;
      const maxDist = parseFloat(document.getElementById('filter-distance').value);
      const emergOnly = document.getElementById('filter-emergency').checked;

      const filtered = HOSPITALS.filter(h => {
        if (city !== 'ALL' && h.city !== city) return false;
        if (spec !== 'ALL' && h.specialty !== spec) return false;
        if (h.distance > maxDist) return false;
        if (emergOnly && !h.emergency) return false;
        if (search && !(`${h.name} ${h.doctor} ${h.specialty} ${h.city}`.toLowerCase().includes(search))) return false;
        return true;
      });

      // Render SVG Pins
      const pinLayer = document.getElementById('map-pins-layer');
      pinLayer.innerHTML = filtered.map(h => {
        const pinColor = h.emergency ? '#e11d48' : '#0d9488';
        return `
          <g class="cursor-pointer hover:opacity-80 transition" onclick="selectMapPin(${h.id})">
            <circle cx="${h.x}" cy="${h.y}" r="11" fill="${pinColor}" opacity="0.18" />
            <circle cx="${h.x}" cy="${h.y}" r="6.5" fill="${pinColor}" stroke="#fff" stroke-width="2" />
            <text x="${h.x}" y="${h.y - 11}" text-anchor="middle" font-size="8.5" font-weight="700" fill="#0f172a">${h.city}</text>
          </g>`;
      }).join('');

      // Render List
      const listEl = document.getElementById('discovery-list');
      if (!filtered.length) {
        listEl.innerHTML = `<div class="bg-white rounded-2xl p-8 text-center text-sm text-slate-500 border border-slate-200">No hospitals match your current filters. Try expanding the distance or clearing the search.</div>`;
        return;
      }

      listEl.innerHTML = filtered.map(h => {
        const estCost = Math.round(1800 * h.priceIndex);
        return `
          <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm hover:border-brand-300 transition flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div class="space-y-1">
              <div class="flex flex-wrap items-center gap-2">
                <span class="font-bold text-slate-900 text-sm">${h.name}</span>
                ${h.emergency ? '<span class="px-2 py-0.5 rounded-full bg-rose-50 text-rose-700 border border-rose-200 text-[10px] font-bold">24×7 Emergency</span>' : ''}
              </div>
              <div class="text-xs text-slate-500">${h.city} • ${h.specialty} • ${h.doctor} • <strong>${h.distance} km away</strong></div>
              <div class="flex flex-wrap gap-1.5 pt-1">
                ${h.facilities.map(f => `<span class="px-2 py-0.5 rounded bg-slate-100 text-slate-600 text-[10px] font-medium">${f}</span>`).join('')}
              </div>
            </div>
            <div class="flex sm:flex-col items-center sm:items-end justify-between gap-2 shrink-0 border-t sm:border-t-0 pt-2 sm:pt-0 border-slate-100">
              <div class="text-right">
                <div class="text-xs font-bold text-amber-600">★ ${h.rating.toFixed(1)}</div>
                <div class="text-[11px] text-slate-500">Est. OPD ~₹${estCost}</div>
              </div>
              <div class="flex gap-1.5">
                <button onclick="selectMapPin(${h.id})" class="px-2.5 py-1.5 rounded-lg border border-slate-200 text-[11px] font-semibold text-slate-700 hover:bg-slate-50">Map</button>
                <button onclick="toggleCompareHospital(${h.id})" class="px-2.5 py-1.5 rounded-lg bg-brand-600 text-white text-[11px] font-semibold hover:bg-brand-700">Compare</button>
              </div>
            </div>
          </div>`;
      }).join('');
    }

    function selectMapPin(id) {
      const h = HOSPITALS.find(x => x.id === id);
      if (!h) return;
      document.getElementById('map-selected-card').innerHTML = `
        <div class="flex items-start justify-between gap-2">
          <div>
            <div class="font-bold text-slate-900">${h.name}</div>
            <div class="text-[11px] text-slate-500">${h.city} • ${h.specialty} • ${h.distance} km • ★ ${h.rating}</div>
            <div class="text-[11px] text-emerald-700 font-medium mt-0.5">Next Slot: ${h.avail}</div>
          </div>
          <button onclick="toggleCompareHospital(${h.id})" class="px-2.5 py-1.5 rounded-lg bg-brand-600 text-white text-[11px] font-semibold shrink-0">Compare →</button>
        </div>`;
    }

    function toggleCompareHospital(id) {
      if (!appState.selectedCompareIds.includes(id)) {
        if (appState.selectedCompareIds.length >= 3) appState.selectedCompareIds.shift();
        appState.selectedCompareIds.push(id);
      }
      switchTab('compare');
      renderComparison();
      showToast('Added hospital to Comparison tool', 'info');
    }

    /* =====================================================================
       6. COMPARISON & EXPLAINABLE WEIGHTED RANKING
       ===================================================================== */
    function renderComparison() {
      const procId = document.getElementById('cmp-procedure').value || PROCEDURES[0].id;
      const proc = PROCEDURES.find(p => p.id === procId) || PROCEDURES[0];

      const rawCost = parseInt(document.getElementById('w-cost').value, 10);
      const rawDist = parseInt(document.getElementById('w-dist').value, 10);
      const rawQual = parseInt(document.getElementById('w-qual').value, 10);
      const sum = rawCost + rawDist + rawQual;

      const wCost = rawCost / sum, wDist = rawDist / sum, wQual = rawQual / sum;
      document.getElementById('w-cost-label').textContent = Math.round(wCost * 100) + '%';
      document.getElementById('w-dist-label').textContent = Math.round(wDist * 100) + '%';
      document.getElementById('w-qual-label').textContent = Math.round(wQual * 100) + '%';

      // Render Hospital selector pills
      document.getElementById('cmp-hospital-selectors').innerHTML = HOSPITALS.slice(0, 6).map(h => {
        const active = appState.selectedCompareIds.includes(h.id);
        return `<button onclick="clickCompareChip(${h.id})" class="text-[11px] px-2.5 py-1 rounded-full font-semibold transition border ${active ? 'bg-brand-600 text-white border-brand-600' : 'bg-slate-50 text-slate-600 border-slate-200 hover:bg-slate-100'}">${h.name.split(' ')[0]}</button>`;
      }).join('');

      const selected = appState.selectedCompareIds.map(id => HOSPITALS.find(h => h.id === id)).filter(Boolean);
      const scored = selected.map(h => {
        const estMin = Math.round((proc.baseMin * h.priceIndex) / 50) * 50;
        const estMax = Math.round((proc.baseMax * h.priceIndex) / 50) * 50;
        const costScore = Math.max(20, 100 - (h.priceIndex - 0.4) * 55);
        const distScore = Math.max(20, 100 - h.distance * 8);
        const qualScore = (h.rating / 5) * 100;
        const totalScore = Math.round(costScore * wCost + distScore * wDist + qualScore * wQual);
        return { ...h, estMin, estMax, totalScore };
      }).sort((a, b) => b.totalScore - a.totalScore);

      const top = scored[0];
      if (top) {
        const driver = wCost >= wDist && wCost >= wQual ? 'lowest estimated out-of-pocket cost' : wDist >= wQual ? 'closest proximity to you' : 'highest quality rating';
        document.getElementById('cmp-explanation-text').innerHTML =
          `<strong>Top Recommendation: ${top.name} (Score: ${top.totalScore}/100)</strong> — Ranked #1 for <em>${proc.name}</em> based on your current priority weights, driven primarily by its <strong>${driver}</strong> (indicative range: ₹${top.estMin.toLocaleString()} – ₹${top.estMax.toLocaleString()}).`;
      }

      document.getElementById('cmp-cards').innerHTML = scored.map((h, i) => `
        <div class="bg-white rounded-2xl p-5 border ${i === 0 ? 'border-brand-500 ring-2 ring-brand-100' : 'border-slate-200'} shadow-sm flex flex-col justify-between gap-4">
          <div>
            <div class="flex items-center justify-between mb-2">
              <span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold ${i === 0 ? 'bg-brand-600 text-white' : 'bg-slate-100 text-slate-600'}">#${i + 1} Recommended</span>
              <span class="text-sm font-extrabold text-brand-700">${h.totalScore}/100</span>
            </div>
            <h3 class="font-bold text-slate-900 text-base">${h.name}</h3>
            <p class="text-xs text-slate-500 mb-3">${h.city} • ${h.category.toUpperCase()} • ${h.distance} km</p>
            <div class="p-3 rounded-xl bg-slate-50 border border-slate-100 mb-3">
              <div class="text-[11px] text-slate-500 font-medium">Indicative Range</div>
              <div class="text-lg font-extrabold text-slate-900">₹${h.estMin.toLocaleString()} – ₹${h.estMax.toLocaleString()}</div>
            </div>
            <div class="text-xs text-slate-600 space-y-1">
              <div><strong>Rating:</strong> ★ ${h.rating.toFixed(1)} / 5.0</div>
              <div><strong>Lead Doctor:</strong> ${h.doctor}</div>
              <div><strong>Emergency:</strong> ${h.emergency ? '24×7 Available' : 'OPD / Planned Only'}</div>
            </div>
          </div>
          <button onclick="addHospitalComparisonToPlan('${escapeHtml(h.name)}', ${Math.round((h.estMin + h.estMax)/2)})" class="w-full py-2 rounded-xl bg-brand-600 hover:bg-brand-700 text-white text-xs font-semibold transition">Add to Care Plan</button>
        </div>`).join('');
    }

    function clickCompareChip(id) {
      if (appState.selectedCompareIds.includes(id)) {
        if (appState.selectedCompareIds.length > 1) {
          appState.selectedCompareIds = appState.selectedCompareIds.filter(x => x !== id);
        }
      } else {
        if (appState.selectedCompareIds.length >= 3) appState.selectedCompareIds.shift();
        appState.selectedCompareIds.push(id);
      }
      renderComparison();
    }

    function addHospitalComparisonToPlan(name, avgCost) {
      appState.plannerItems.unshift({ id: Date.now(), title: `Visit: ${name}`, cost: avgCost, date: "2026-12-29", done: false });
      renderPlanner();
      showToast(`Added "${name}" to Care Planner`, 'success');
    }

    /* =====================================================================
       7. PERSONALIZED HEALTHCARE PLANNER
       ===================================================================== */
    function renderPlanner() {
      const totalSpent = appState.plannerItems.reduce((sum, it) => sum + Number(it.cost || 0), 0);
      const pct = Math.min(100, Math.round((totalSpent / appState.budgetLimit) * 100));

      document.getElementById('plan-spent-val').textContent = `₹${totalSpent.toLocaleString()}`;
      document.getElementById('plan-budget-val').textContent = appState.budgetLimit.toLocaleString();
      document.getElementById('dash-budget-total').textContent = `₹${appState.budgetLimit.toLocaleString()}`;
      document.getElementById('dash-budget-spent').textContent = `₹${totalSpent.toLocaleString()} planned / tracked`;
      document.getElementById('dash-reminder-count').textContent = appState.plannerItems.filter(i => !i.done).length;
      document.getElementById('plan-item-count').textContent = `${appState.plannerItems.length} items`;

      const bar = document.getElementById('plan-progress-bar');
      bar.style.width = `${pct}%`;
      bar.className = pct > 100 || totalSpent > appState.budgetLimit
        ? 'h-full bg-rose-600 transition-all duration-300 rounded-full'
        : pct > 80
          ? 'h-full bg-amber-500 transition-all duration-300 rounded-full'
          : 'h-full bg-brand-600 transition-all duration-300 rounded-full';

      const status = document.getElementById('plan-budget-status');
      status.textContent = totalSpent > appState.budgetLimit
        ? `Over budget by ₹${(totalSpent - appState.budgetLimit).toLocaleString()}. Consider comparing Government or Trust facilities.`
        : `Within budget (₹${(appState.budgetLimit - totalSpent).toLocaleString()} remaining).`;
      status.className = totalSpent > appState.budgetLimit ? 'text-xs text-rose-700 font-semibold mt-2' : 'text-xs text-emerald-700 font-medium mt-2';

      document.getElementById('planner-items-list').innerHTML = appState.plannerItems.map(it => `
        <div class="flex items-center justify-between gap-3 p-3 rounded-xl border ${it.done ? 'bg-slate-50 border-slate-200 opacity-75' : 'bg-white border-slate-200'}">
          <div class="flex items-center gap-3 min-w-0">
            <input type="checkbox" ${it.done ? 'checked' : ''} onchange="togglePlannerItem(${it.id})" class="w-4 h-4 rounded text-brand-600 shrink-0" />
            <div class="truncate">
              <div class="text-sm font-medium ${it.done ? 'line-through text-slate-400' : 'text-slate-800'} truncate">${escapeHtml(it.title)}</div>
              <div class="text-[11px] text-slate-500">Reminder: ${it.date}</div>
            </div>
          </div>
          <div class="flex items-center gap-3 shrink-0">
            <span class="text-sm font-bold text-slate-900">₹${Number(it.cost).toLocaleString()}</span>
            <button onclick="removePlannerItem(${it.id})" class="text-slate-400 hover:text-rose-600 text-xs font-bold">✕</button>
          </div>
        </div>`).join('');
    }

    function updateBudgetLimit() {
      const val = parseInt(document.getElementById('plan-budget-input').value, 10);
      if (val >= 500) { appState.budgetLimit = val; renderPlanner(); showToast('Budget limit updated', 'success'); }
    }

    function addPlannerItem() {
      const title = document.getElementById('plan-new-title').value.trim();
      const cost = parseInt(document.getElementById('plan-new-cost').value, 10) || 0;
      const date = document.getElementById('plan-new-date').value || '2026-12-30';
      if (!title) return showToast('Please enter a title for the care plan item', 'error');
      appState.plannerItems.unshift({ id: Date.now(), title, cost, date, done: false });
      document.getElementById('plan-new-title').value = '';
      document.getElementById('plan-new-cost').value = '';
      renderPlanner();
      showToast('Added to Care Planner', 'success');
    }

    function togglePlannerItem(id) {
      const item = appState.plannerItems.find(i => i.id === id);
      if (item) { item.done = !item.done; renderPlanner(); }
    }

    function removePlannerItem(id) {
      appState.plannerItems = appState.plannerItems.filter(i => i.id !== id);
      renderPlanner();
    }

    function toggleConsent() {
      const allowed = document.getElementById('profile-consent').checked;
      document.getElementById('profile-fields').classList.toggle('opacity-40', !allowed);
      document.getElementById('profile-fields').classList.toggle('pointer-events-none', !allowed);
      showToast(allowed ? 'Local personalization enabled' : 'Profile personalization paused', 'info');
    }

    function saveProfile() { showToast('Health preferences saved locally in browser session', 'success'); }

    /* =====================================================================
       8. SMART LAB REPORT SUMMARIZER (SIMULATED OCR)
       ===================================================================== */
    function handleReportUpload(e) {
      const file = e.target.files[0];
      if (!file) return;
      const status = document.getElementById('ocr-status');
      status.classList.remove('hidden');
      status.textContent = `Simulating OCR extraction for "${file.name}"...`;
      setTimeout(() => {
        status.textContent = `OCR simulation complete for "${file.name}". Displaying synthetic demo summary.`;
        loadSampleReport('cbc');
      }, 650);
    }

    function loadSampleReport(type) {
      document.getElementById('summary-placeholder').classList.add('hidden');
      const res = document.getElementById('summary-result');
      res.classList.remove('hidden');

      const data = type === 'cbc' ? {
        title: "Synthetic Complete Blood Count (CBC)",
        summary: "Your synthetic sample report shows slightly elevated inflammatory markers (WBC & ESR) alongside mildly low Hemoglobin. These values often prompt a General Physician to review hydration, nutrition, or recent infections.",
        followUpCost: 650,
        markers: [
          { name: "Hemoglobin", value: "11.2 g/dL", ref: "12.0 – 15.5", flag: "Low" },
          { name: "WBC Count", value: "11,800 /µL", ref: "4,000 – 11,000", flag: "High" },
          { name: "Platelets", value: "2.4 lakh/µL", ref: "1.5 – 4.5", flag: "Normal" }
        ]
      } : {
        title: "Synthetic Lipid Profile Panel",
        summary: "The sample Lipid Panel indicates mildly elevated LDL Cholesterol and Triglycerides. A doctor may discuss dietary adjustments, regular exercise, and a repeat test in 3 months.",
        followUpCost: 850,
        markers: [
          { name: "Total Cholesterol", value: "218 mg/dL", ref: "< 200", flag: "High" },
          { name: "LDL (Bad Cholesterol)", value: "142 mg/dL", ref: "< 100", flag: "High" },
          { name: "HDL (Good Cholesterol)", value: "48 mg/dL", ref: "> 40", flag: "Normal" }
        ]
      };

      res.innerHTML = `
        <div class="flex items-center justify-between border-b border-slate-100 pb-2.5">
          <div>
            <span class="text-[10px] font-bold uppercase tracking-wider text-brand-700 bg-brand-50 px-2 py-0.5 rounded">OCR Extracted (Synthetic)</span>
            <h3 class="font-bold text-slate-900 text-sm mt-1">${data.title}</h3>
          </div>
          <button onclick="addFollowupFromReport('${data.title}', ${data.followUpCost})" class="px-3 py-1.5 rounded-lg bg-brand-600 text-white text-xs font-semibold hover:bg-brand-700 transition shrink-0">+ Track Follow-up (₹${data.followUpCost})</button>
        </div>
        <p class="text-xs text-slate-700 leading-relaxed bg-slate-50 p-3 rounded-xl border border-slate-100">${data.summary}</p>
        <div class="space-y-1.5">
          ${data.markers.map(m => `
            <div class="flex items-center justify-between px-3 py-2 rounded-lg border border-slate-100 text-xs">
              <span class="font-semibold text-slate-800">${m.name}</span>
              <span class="text-slate-600">${m.value} <span class="text-[10px] text-slate-400">(Ref: ${m.ref})</span></span>
              <span class="px-2 py-0.5 rounded-full text-[10px] font-bold ${m.flag === 'Normal' ? 'bg-emerald-50 text-emerald-700' : 'bg-amber-50 text-amber-800 border border-amber-200'}">${m.flag}</span>
            </div>`).join('')}
        </div>
        <div class="text-[10px] text-amber-800 bg-amber-50 px-3 py-2 rounded-lg border border-amber-200">
          <strong>Non-Diagnostic Notice:</strong> Always discuss lab results with a qualified doctor before starting or changing any medication.
        </div>`;
    }

    function addFollowupFromReport(title, cost) {
      appState.plannerItems.unshift({ id: Date.now(), title: `Follow-up: ${title}`, cost, date: "2027-01-05", done: false });
      renderPlanner();
      showToast(`Added follow-up estimate (₹${cost}) to Care Planner`, 'success');
    }

    /* =====================================================================
       9. HOSPITAL ADMIN PORTAL (LIVE PRICE UPDATES)
       ===================================================================== */
    function renderAdminPanel() {
      document.getElementById('admin-entry-count').textContent = PROCEDURES.length;
      const avgConf = Math.round(PROCEDURES.reduce((s, p) => s + p.conf, 0) / PROCEDURES.length);
      document.getElementById('admin-avg-conf').textContent = avgConf + '%';

      document.getElementById('admin-rates-body').innerHTML = PROCEDURES.map(p => `
        <tr class="hover:bg-slate-50">
          <td class="px-5 py-3 font-medium text-slate-900">${p.name}</td>
          <td class="px-5 py-3 text-slate-600">${p.specialty}</td>
          <td class="px-5 py-3 font-semibold text-slate-800">₹${p.baseMin.toLocaleString()}</td>
          <td class="px-5 py-3 font-semibold text-slate-800">₹${p.baseMax.toLocaleString()}</td>
          <td class="px-5 py-3"><span class="px-2 py-0.5 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">${p.conf}%</span></td>
          <td class="px-5 py-3 text-xs text-slate-500">${p.source}</td>
        </tr>`).join('');
    }

    function adminUpdatePrice() {
      const id = document.getElementById('admin-proc-select').value;
      const newMin = parseInt(document.getElementById('admin-new-min').value, 10);
      const newMax = parseInt(document.getElementById('admin-new-max').value, 10);
      if (!newMin || !newMax || newMin >= newMax) {
        return showToast('Please enter valid Min & Max rupee amounts (Min < Max)', 'error');
      }
      const proc = PROCEDURES.find(p => p.id === id);
      if (proc) {
        proc.baseMin = newMin;
        proc.baseMax = newMax;
        proc.source = "Admin Updated (Live)";
        renderAdminPanel();
        calculateEstimate();
        renderComparison();
        document.getElementById('admin-new-min').value = '';
        document.getElementById('admin-new-max').value = '';
        showToast(`Updated "${proc.name}" pricing live across Patient views!`, 'success');
      }
    }

    function escapeHtml(str) {
      return String(str).replace(/[&<>"']/g, s => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[s]));
    }
  </script>
</body>
</html>
