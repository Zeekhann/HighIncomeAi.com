# HighIncomeAi.com
Interactive AI income playbooks, ROI &amp; unit-economics calculators, and a venture brief generator. Built iteratively by a non-technical creator.
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HighIncomeAI.com — Verified AI Business Case Studies &amp; Unit Economics</title>
    <meta name="description" content="Editorial database of verified AI cashflow models, unit economics calculators, and go-to-market playbooks. HighIncomeAI.com is available for acquisition.">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <!-- Google Fonts: Plus Jakarta Sans, Inter, JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', 'sans-serif'],
                        display: ['Plus Jakarta Sans', 'system-ui', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        paper: '#FAFAFA',
                        ink: '#0F172A',
                        brand: {
                            navy: '#1E3A8A',
                            navyHover: '#172554',
                            emerald: '#047857',
                            emeraldLight: '#ECFDF5',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #FAFAFA;
            color: #0F172A;
            -webkit-font-smoothing: antialiased;
        }
        h1, h2, h3, h4, .font-display {
            font-family: 'Plus Jakarta Sans', system-ui, sans-serif;
        }
        .font-mono-num {
            font-family: 'JetBrains Mono', monospace;
            font-variant-numeric: tabular-nums;
        }
        /* Clean, restrained financial range sliders */
        input[type="range"] {
            -webkit-appearance: none;
            appearance: none;
            background: transparent;
            cursor: pointer;
        }
        input[type="range"]::-webkit-slider-runnable-track {
            height: 6px;
            border-radius: 999px;
            background: #E2E8F0;
        }
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            margin-top: -6px;
            background: #1E3A8A;
            height: 18px;
            width: 18px;
            border-radius: 50%;
            border: 2px solid #FFFFFF;
            box-shadow: 0 1px 4px rgba(15, 23, 42, 0.25);
            transition: transform 0.15s ease, background-color 0.15s ease;
        }
        input[type="range"]::-webkit-slider-thumb:hover {
            transform: scale(1.12);
            background: #172554;
        }
        .page-section {
            animation: subtleFade 0.2s ease-out;
        }
        @keyframes subtleFade {
            from { opacity: 0; transform: translateY(4px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-blue-900 selection:text-white">

    <!-- 1. Editorial Top Acquisition Bar -->
    <div class="bg-slate-900 text-slate-200 border-b border-slate-800 px-4 py-2 text-xs">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2">
            <div class="flex items-center gap-2 text-center sm:text-left">
                <span class="inline-block w-2 h-2 rounded-full bg-emerald-400 shrink-0"></span>
                <span>
                    <strong class="font-semibold text-white tracking-wide">ASSET FOR SALE:</strong> 
                    HighIncomeAI.com — Turnkey Media &amp; Financial Tool Property &nbsp;|&nbsp; Inquire: 
                    <a href="mailto:zubitopman@gmail.com?subject=Acquisition%20Inquiry%20-%20HighIncomeAI.com" class="underline font-mono-num text-white hover:text-emerald-300 transition">zubitopman@gmail.com</a>
                </span>
            </div>
            <div class="flex items-center gap-2 shrink-0">
                <button onclick="copyEmail('zubitopman@gmail.com')" class="px-2.5 py-1 rounded bg-slate-800 hover:bg-slate-700 text-slate-200 font-medium transition border border-slate-700">
                    Copy Email
                </button>
                <a href="#acquire" onclick="navigateTo('acquire')" class="px-2.5 py-1 rounded bg-white text-slate-900 hover:bg-slate-100 font-semibold transition">
                    Prospectus &rarr;
                </a>
            </div>
        </div>
    </div>

    <!-- 2. Main Editorial Navigation Header -->
    <header class="sticky top-0 z-30 bg-white/95 backdrop-blur border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
            <!-- Masthead Brand -->
            <a href="#home" onclick="navigateTo('home')" class="flex items-center gap-3 shrink-0 group">
                <div class="w-8 h-8 rounded-lg bg-brand-navy text-white flex items-center justify-center font-display font-extrabold text-sm tracking-tight shadow-sm">
                    HI
                </div>
                <div class="flex items-baseline gap-2">
                    <span class="font-display font-extrabold text-lg tracking-tight text-slate-900">HighIncomeAI<span class="text-brand-navy">.com</span></span>
                    <span class="hidden xl:inline-block text-[11px] font-medium text-slate-500 border-l border-slate-200 pl-2">AI Unit Economics &amp; Research</span>
                </div>
            </a>

            <!-- Desktop Navigation: Dynamic Active State Only -->
            <nav class="hidden md:flex items-center gap-1" aria-label="Primary Navigation">
                <a href="#home" data-route="home" onclick="navigateTo('home')" class="nav-link px-3.5 py-2 rounded-lg text-sm font-medium transition">
                    Playbooks
                </a>
                <a href="#calculators" data-route="calculators" onclick="navigateTo('calculators')" class="nav-link px-3.5 py-2 rounded-lg text-sm font-medium transition">
                    ROI Calculators
                </a>
                <a href="#generator" data-route="generator" onclick="navigateTo('generator')" class="nav-link px-3.5 py-2 rounded-lg text-sm font-medium transition">
                    Brief Generator
                </a>
                <a href="#tools" data-route="tools" onclick="navigateTo('tools')" class="nav-link px-3.5 py-2 rounded-lg text-sm font-medium transition">
                    Tech Stack
                </a>
                <a href="#acquire" data-route="acquire" onclick="navigateTo('acquire')" class="nav-link px-3.5 py-2 rounded-lg text-sm font-medium transition">
                    Acquire Domain
                </a>
            </nav>

            <!-- Right Action & Mobile Drawer Trigger -->
            <div class="flex items-center gap-3">
                <button onclick="navigateTo('generator')" class="hidden sm:inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-brand-navy hover:bg-brand-navyHover text-white text-xs font-semibold transition shadow-sm">
                    <i data-lucide="file-text" class="w-3.5 h-3.5"></i>
                    <span>Build Venture Brief</span>
                </button>
                <button id="open-drawer-btn" aria-label="Open Navigation Menu" class="md:hidden p-2 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-50 transition">
                    <i data-lucide="menu" class="w-5 h-5"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Slide-Over Mobile Navigation Drawer -->
    <div id="mobile-drawer-backdrop" class="fixed inset-0 z-40 bg-slate-900/40 backdrop-blur-xs hidden transition-opacity" onclick="closeMobileDrawer()"></div>
    <aside id="mobile-drawer" class="fixed top-0 right-0 bottom-0 z-50 w-72 bg-white border-l border-slate-200 shadow-2xl transform translate-x-full transition-transform duration-200 ease-out flex flex-col justify-between">
        <div>
            <div class="h-16 px-5 border-b border-slate-200 flex items-center justify-between">
                <span class="font-display font-bold text-base text-slate-900">Navigation</span>
                <button onclick="closeMobileDrawer()" aria-label="Close Menu" class="p-2 rounded-lg text-slate-500 hover:text-slate-900 hover:bg-slate-100 transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <nav class="p-4 space-y-1.5" aria-label="Mobile Navigation">
                <a href="#home" data-route="home" onclick="navigateTo('home'); closeMobileDrawer()" class="mobile-nav-link flex items-center justify-between px-3.5 py-2.5 rounded-lg text-sm font-medium transition">
                    <span>Playbooks Database</span>
                    <span class="text-xs font-mono-num text-slate-400">12</span>
                </a>
                <a href="#calculators" data-route="calculators" onclick="navigateTo('calculators'); closeMobileDrawer()" class="mobile-nav-link flex items-center justify-between px-3.5 py-2.5 rounded-lg text-sm font-medium transition">
                    <span>ROI Calculators</span>
                    <i data-lucide="calculator" class="w-4 h-4 opacity-60"></i>
                </a>
                <a href="#generator" data-route="generator" onclick="navigateTo('generator'); closeMobileDrawer()" class="mobile-nav-link flex items-center justify-between px-3.5 py-2.5 rounded-lg text-sm font-medium transition">
                    <span>Brief Generator</span>
                    <i data-lucide="sparkles" class="w-4 h-4 opacity-60"></i>
                </a>
                <a href="#tools" data-route="tools" onclick="navigateTo('tools'); closeMobileDrawer()" class="mobile-nav-link flex items-center justify-between px-3.5 py-2.5 rounded-lg text-sm font-medium transition">
                    <span>Tech Stack Directory</span>
                    <i data-lucide="layers" class="w-4 h-4 opacity-60"></i>
                </a>
                <a href="#acquire" data-route="acquire" onclick="navigateTo('acquire'); closeMobileDrawer()" class="mobile-nav-link flex items-center justify-between px-3.5 py-2.5 rounded-lg text-sm font-medium transition">
                    <span>Acquire Domain</span>
                    <i data-lucide="arrow-up-right" class="w-4 h-4 opacity-60"></i>
                </a>
            </nav>
        </div>
        <div class="p-4 border-t border-slate-200 bg-slate-50">
            <div class="text-xs font-semibold text-slate-900">Domain Inquiry</div>
            <div class="text-xs text-slate-600 mt-0.5 font-mono-num">zubitopman@gmail.com</div>
            <button onclick="copyEmail('zubitopman@gmail.com'); closeMobileDrawer()" class="mt-2.5 w-full py-2 px-3 rounded-lg bg-white border border-slate-300 text-xs font-semibold text-slate-800 hover:bg-slate-100 transition">
                Copy Seller Email
            </button>
        </div>
    </aside>

    <!-- MAIN CONTENT CONTAINER -->
    <main class="flex-1">

        <!-- =================================================================== -->
        <!-- VIEW 1: PLAYBOOKS DATABASE (#home)                                  -->
        <!-- =================================================================== -->
        <section id="view-home" class="page-section">
            <!-- Editorial Masthead Hero -->
            <div class="bg-white border-b border-slate-200">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 sm:py-16">
                    <div class="max-w-3xl">
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-slate-100 border border-slate-200 text-slate-700 text-xs font-medium mb-4">
                            <span class="w-1.5 h-1.5 rounded-full bg-brand-emerald"></span>
                            <span>2026 Market Research &bull; Verified Operator Benchmarks</span>
                        </div>
                        <h1 class="text-3xl sm:text-5xl font-extrabold tracking-tight text-slate-900 leading-[1.12]">
                            Verified AI Business Models &amp; Real Unit Economics.
                        </h1>
                        <p class="mt-4 text-base sm:text-lg text-slate-600 leading-relaxed max-w-2xl">
                            We break down how solo founders and lean teams generate recurring cashflow with artificial intelligence—complete with startup capital requirements, gross margins, execution SOPs, and tested prompts.
                        </p>
                    </div>

                    <!-- Benchmark Strip (Bankrate / Trends.vc style) -->
                    <div class="mt-10 grid grid-cols-2 lg:grid-cols-4 gap-4 pt-8 border-t border-slate-200">
                        <div>
                            <div class="text-xs font-medium text-slate-500 uppercase tracking-wider">Audited Case Studies</div>
                            <div class="font-mono-num text-2xl font-bold text-slate-900 mt-1">12 Models</div>
                        </div>
                        <div>
                            <div class="text-xs font-medium text-slate-500 uppercase tracking-wider">Median Gross Margin</div>
                            <div class="font-mono-num text-2xl font-bold text-brand-emerald mt-1">86.4%</div>
                        </div>
                        <div>
                            <div class="text-xs font-medium text-slate-500 uppercase tracking-wider">Monthly Revenue Band</div>
                            <div class="font-mono-num text-2xl font-bold text-slate-900 mt-1">$1.5k – $25k</div>
                        </div>
                        <div>
                            <div class="text-xs font-medium text-slate-500 uppercase tracking-wider">Median Startup CapEx</div>
                            <div class="font-mono-num text-2xl font-bold text-brand-navy mt-1">&lt; $100</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Database Controls & Playbook Grid/Table -->
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
                <!-- Filter Pills, Search, Sort & View Switcher -->
                <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 pb-6 border-b border-slate-200">
                    <!-- Category Filter Pills -->
                    <div class="flex flex-wrap items-center gap-1.5" id="category-pills">
                        <button onclick="setCategoryFilter('all')" data-cat="all" class="cat-pill px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-slate-900 text-white transition">
                            All Models (12)
                        </button>
                        <button onclick="setCategoryFilter('Service Agencies')" data-cat="Service Agencies" class="cat-pill px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition">
                            Service Agencies
                        </button>
                        <button onclick="setCategoryFilter('Digital Products')" data-cat="Digital Products" class="cat-pill px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition">
                            Digital Products
                        </button>
                        <button onclick="setCategoryFilter('Media & SEO')" data-cat="Media & SEO" class="cat-pill px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition">
                            Media &amp; SEO
                        </button>
                        <button onclick="setCategoryFilter('Micro-SaaS')" data-cat="Micro-SaaS" class="cat-pill px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition">
                            Micro-SaaS
                        </button>
                    </div>

                    <!-- Search, Sort & Grid/Table Toggle -->
                    <div class="flex flex-wrap items-center gap-2.5">
                        <div class="relative flex-1 sm:flex-initial">
                            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2"></i>
                            <input id="playbook-search" type="text" oninput="renderPlaybooks()" placeholder="Search niche or tool..." class="w-full sm:w-52 pl-9 pr-3 py-1.5 bg-white border border-slate-200 rounded-lg text-xs text-slate-900 placeholder-slate-400 focus:outline-none focus:border-brand-navy">
                        </div>

                        <select id="playbook-sort" onchange="renderPlaybooks()" class="px-3 py-1.5 bg-white border border-slate-200 rounded-lg text-xs font-medium text-slate-700 focus:outline-none focus:border-brand-navy">
                            <option value="default">Sort: Featured Order</option>
                            <option value="revenue-desc">Highest Monthly Ceiling</option>
                            <option value="margin-desc">Highest Gross Margin</option>
                            <option value="capital-asc">Lowest Startup Capital</option>
                        </select>

                        <!-- Grid vs Table View Toggle (Trends.vc style) -->
                        <div class="inline-flex rounded-lg border border-slate-200 bg-white p-0.5">
                            <button id="view-btn-grid" onclick="setDisplayMode('grid')" aria-label="Card Grid View" class="px-2.5 py-1 rounded-md text-xs font-semibold bg-slate-100 text-slate-900 transition flex items-center gap-1">
                                <i data-lucide="layout-grid" class="w-3.5 h-3.5"></i>
                                <span class="hidden sm:inline">Cards</span>
                            </button>
                            <button id="view-btn-table" onclick="setDisplayMode('table')" aria-label="Comparison Table View" class="px-2.5 py-1 rounded-md text-xs font-medium text-slate-500 hover:text-slate-900 transition flex items-center gap-1">
                                <i data-lucide="table" class="w-3.5 h-3.5"></i>
                                <span class="hidden sm:inline">Table</span>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Results Status Bar -->
                <div class="flex items-center justify-between py-4 text-xs text-slate-500">
                    <span>Showing <strong id="visible-count" class="text-slate-900">12</strong> verified business models</span>
                    <button onclick="resetFilters()" id="reset-filters-btn" class="hidden text-brand-navy font-semibold hover:underline">Clear filters</button>
                </div>

                <!-- Card Grid Container -->
                <div id="playbooks-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>

                <!-- Trends.vc-Style Comparison Table Container -->
                <div id="playbooks-table-wrap" class="hidden bg-white border border-slate-200 rounded-xl overflow-x-auto shadow-xs">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="border-b border-slate-200 bg-slate-50 text-[11px] font-semibold uppercase tracking-wider text-slate-500">
                                <th class="py-3.5 px-4">ID</th>
                                <th class="py-3.5 px-4">Business Model</th>
                                <th class="py-3.5 px-4">Category</th>
                                <th class="py-3.5 px-4">Monthly Revenue</th>
                                <th class="py-3.5 px-4">Startup CapEx</th>
                                <th class="py-3.5 px-4">Gross Margin</th>
                                <th class="py-3.5 px-4">Time to 1st $</th>
                                <th class="py-3.5 px-4 text-right">Action</th>
                            </tr>
                        </thead>
                        <tbody id="playbooks-table-body" class="divide-y divide-slate-200 text-xs"></tbody>
                    </table>
                </div>

                <!-- Empty State -->
                <div id="playbooks-empty" class="hidden bg-white border border-slate-200 rounded-xl p-12 text-center">
                    <p class="text-base font-bold text-slate-900">No business models match your search criteria.</p>
                    <p class="text-xs text-slate-500 mt-1">Reset filters to view all 12 audited AI case studies.</p>
                    <button onclick="resetFilters()" class="mt-4 px-4 py-2 rounded-lg bg-brand-navy text-white text-xs font-semibold hover:bg-brand-navyHover transition">
                        Reset All Filters
                    </button>
                </div>
            </div>
        </section>

        <!-- =================================================================== -->
        <!-- VIEW 2: BANKRATE-STYLE ROI CALCULATORS (#calculators)               -->
        <!-- =================================================================== -->
        <section id="view-calculators" class="page-section hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
            <div class="max-w-3xl mb-8">
                <div class="text-xs font-semibold uppercase tracking-wider text-brand-navy">Interactive Unit Economics</div>
                <h1 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-1">AI Cashflow &amp; Margin Calculators</h1>
                <p class="text-slate-600 text-sm sm:text-base mt-2">
                    Model net monthly cashflow, churn impact, display ad RPMs, and customer acquisition payback across three core AI business architectures.
                </p>
            </div>

            <!-- Calculator Model Tabs -->
            <div class="flex flex-wrap gap-2 border-b border-slate-200 pb-4 mb-8">
                <button onclick="switchCalcTab('agency')" id="calc-btn-agency" class="calc-tab px-4 py-2.5 rounded-lg text-xs sm:text-sm font-semibold bg-brand-navy text-white transition">
                    1. AI Agency MRR &amp; Churn
                </button>
                <button onclick="switchCalcTab('media')" id="calc-btn-media" class="calc-tab px-4 py-2.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition">
                    2. Niche Media AdSense + Affiliate RPM
                </button>
                <button onclick="switchCalcTab('digital')" id="calc-btn-digital" class="calc-tab px-4 py-2.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition">
                    3. Digital Product CAC / LTV Funnel
                </button>
            </div>

            <!-- TAB 1: AI Automation Agency MRR & Churn Calculator -->
            <div id="calc-view-agency" class="calc-view grid grid-cols-1 lg:grid-cols-12 gap-8">
                <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl p-6 sm:p-8 space-y-6">
                    <div class="flex items-center justify-between border-b border-slate-100 pb-4">
                        <h2 class="text-lg font-bold text-slate-900">Agency Retainer &amp; Retention Inputs</h2>
                        <span class="text-xs font-mono-num text-slate-500">B2B Service Model</span>
                    </div>

                    <div>
                        <div class="flex justify-between text-sm mb-2">
                            <label for="ag-clients" class="font-medium text-slate-700">Active Retainer Clients</label>
                            <span class="font-mono-num font-bold text-slate-900"><span id="ag-clients-out">8</span> clients</span>
                        </div>
                        <input id="ag-clients" type="range" min="1" max="40" value="8" oninput="calcAgency()" class="w-full">
                    </div>

                    <div>
                        <div class="flex justify-between text-sm mb-2">
                            <label for="ag-price" class="font-medium text-slate-700">Monthly Retainer Fee</label>
                            <span class="font-mono-num font-bold text-slate-900">$<span id="ag-price-out">1,250</span> / mo</span>
                        </div>
                        <input id="ag-price" type="range" min="300" max="5000" step="50" value="1250" oninput="calcAgency()" class="w-full">
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                        <div>
                            <div class="flex justify-between text-sm mb-2">
                                <label for="ag-cogs" class="font-medium text-slate-700">API &amp; Fulfillment Cost / Client</label>
                                <span class="font-mono-num font-bold text-slate-900">$<span id="ag-cogs-out">110</span></span>
                            </div>
                            <input id="ag-cogs" type="range" min="15" max="600" step="5" value="110" oninput="calcAgency()" class="w-full">
                        </div>
                        <div>
                            <div class="flex justify-between text-sm mb-2">
                                <label for="ag-churn" class="font-medium text-slate-700">Monthly Client Churn Rate</label>
                                <span class="font-mono-num font-bold text-slate-900"><span id="ag-churn-out">5.0</span>%</span>
                            </div>
                            <input id="ag-churn" type="range" min="1" max="20" step="0.5" value="5" oninput="calcAgency()" class="w-full">
                        </div>
                    </div>
                </div>

                <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl p-6 sm:p-8 flex flex-col justify-between">
                    <div>
                        <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Projected Monthly Net Operating Income</div>
                        <div id="ag-net-out" class="font-mono-num text-4xl font-bold text-brand-emerald mt-2">$9,120</div>
                        
                        <div class="mt-6 space-y-3 pt-5 border-t border-slate-200 text-sm">
                            <div class="flex justify-between">
                                <span class="text-slate-600">Gross Monthly Recurring Revenue</span>
                                <span id="ag-gross-out" class="font-mono-num font-semibold text-slate-900">$10,000</span>
                            </div>
                            <div class="flex justify-between">
                                <span class="text-slate-600">Avg. Client Lifetime Value (LTV)</span>
                                <span id="ag-ltv-out" class="font-mono-num font-semibold text-slate-900">$25,000</span>
                            </div>
                            <div class="flex justify-between">
                                <span class="text-slate-600">Annualized Net Run Rate</span>
                                <span id="ag-annual-out" class="font-mono-num font-semibold text-brand-navy">$109,440</span>
                            </div>
                        </div>

                        <!-- Horizontal Margin Breakdown Bar -->
                        <div class="mt-6 pt-5 border-t border-slate-200">
                            <div class="flex justify-between text-xs font-medium text-slate-600 mb-2">
                                <span>Operating Margin vs. Fulfillment COGS</span>
                                <span id="ag-margin-out" class="font-mono-num font-bold text-brand-emerald">91.2% Net</span>
                            </div>
                            <div class="w-full h-3 bg-slate-200 rounded-full overflow-hidden flex">
                                <div id="ag-bar-net" class="bg-brand-emerald h-full transition-all" style="width: 91.2%"></div>
                                <div id="ag-bar-cogs" class="bg-slate-400 h-full transition-all" style="width: 8.8%"></div>
                            </div>
                        </div>
                    </div>

                    <button onclick="copyFinancialSummary('agency')" class="mt-6 w-full py-2.5 px-4 rounded-lg bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold transition flex items-center justify-center gap-2">
                        <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                        <span>Copy Financial Summary</span>
                    </button>
                </div>
            </div>

            <!-- TAB 2: Niche Media Site AdSense + Affiliate RPM Calculator -->
            <div id="calc-view-media" class="calc-view hidden grid grid-cols-1 lg:grid-cols-12 gap-8">
                <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl p-6 sm:p-8 space-y-6">
                    <div class="flex items-center justify-between border-b border-slate-100 pb-4">
                        <h2 class="text-lg font-bold text-slate-900">Editorial Traffic &amp; RPM Inputs</h2>
                        <span class="text-xs font-mono-num text-slate-500">Finance + AI Tier-1 Traffic</span>
                    </div>

                    <div>
                        <div class="flex justify-between text-sm mb-2">
                            <label for="md-views" class="font-medium text-slate-700">Monthly Organic &amp; Newsletter Pageviews</label>
                            <span class="font-mono-num font-bold text-slate-900"><span id="md-views-out">75,000</span> views</span>
                        </div>
                        <input id="md-views" type="range" min="5000" max="500000" step="5000" value="75000" oninput="calcMedia()" class="w-full">
                    </div>

                    <div>
                        <div class="flex justify-between text-sm mb-2">
                            <label for="md-rpm" class="font-medium text-slate-700">Display Ad RPM (Finance/AI Benchmark: $18–$42)</label>
                            <span class="font-mono-num font-bold text-slate-900">$<span id="md-rpm-out">26</span> RPM</span>
                        </div>
                        <input id="md-rpm" type="range" min="8" max="55" step="1" value="26" oninput="calcMedia()" class="w-full">
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                        <div>
                            <div class="flex justify-between text-sm mb-2">
                                <label for="md-conv" class="font-medium text-slate-700">Affiliate Conversion Rate</label>
                                <span class="font-mono-num font-bold text-slate-900"><span id="md-conv-out">0.45</span>%</span>
                            </div>
                            <input id="md-conv" type="range" min="0.1" max="2.5" step="0.05" value="0.45" oninput="calcMedia()" class="w-full">
                        </div>
                        <div>
                            <div class="flex justify-between text-sm mb-2">
                                <label for="md-payout" class="font-medium text-slate-700">Avg. SaaS Partner Commission</label>
                                <span class="font-mono-num font-bold text-slate-900">$<span id="md-payout-out">40</span></span>
                            </div>
                            <input id="md-payout" type="range" min="10" max="200" step="5" value="40" oninput="calcMedia()" class="w-full">
                        </div>
                    </div>
                </div>

                <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl p-6 sm:p-8 flex flex-col justify-between">
                    <div>
                        <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Total Monthly Media Cashflow</div>
                        <div id="md-total-out" class="font-mono-num text-4xl font-bold text-brand-emerald mt-2">$15,450</div>

                        <div class="mt-6 space-y-3 pt-5 border-t border-slate-200 text-sm">
                            <div class="flex justify-between">
                                <span class="text-slate-600">Programmatic Display Ads</span>
                                <span id="md-ads-out" class="font-mono-num font-semibold text-slate-900">$1,950</span>
                            </div>
                            <div class="flex justify-between">
                                <span class="text-slate-600">Recurring SaaS Affiliate Yield</span>
                                <span id="md-aff-out" class="font-mono-num font-semibold text-slate-900">$13,500</span>
                            </div>
                            <div class="flex justify-between">
                                <span class="text-slate-600">Implied Asset Multiple (28x Monthly)</span>
                                <span id="md-val-out" class="font-mono-num font-semibold text-brand-navy">$432,600</span>
                            </div>
                        </div>

                        <!-- Revenue Mix Bar -->
                        <div class="mt-6 pt-5 border-t border-slate-200">
                            <div class="flex justify-between text-xs font-medium text-slate-600 mb-2">
                                <span>Display Ads vs. Affiliate Revenue Split</span>
                                <span id="md-split-out" class="font-mono-num font-semibold text-slate-800">13% / 87%</span>
                            </div>
                            <div class="w-full h-3 bg-slate-200 rounded-full overflow-hidden flex">
                                <div id="md-bar-ads" class="bg-brand-navy h-full transition-all" style="width: 13%"></div>
                                <div id="md-bar-aff" class="bg-brand-emerald h-full transition-all" style="width: 87%"></div>
                            </div>
                        </div>
                    </div>

                    <button onclick="copyFinancialSummary('media')" class="mt-6 w-full py-2.5 px-4 rounded-lg bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold transition flex items-center justify-center gap-2">
                        <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                        <span>Copy Financial Summary</span>
                    </button>
                </div>
            </div>

            <!-- TAB 3: Digital Product Funnel & CAC/LTV Calculator -->
            <div id="calc-view-digital" class="calc-view hidden grid grid-cols-1 lg:grid-cols-12 gap-8">
                <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl p-6 sm:p-8 space-y-6">
                    <div class="flex items-center justify-between border-b border-slate-100 pb-4">
                        <h2 class="text-lg font-bold text-slate-900">Digital Storefront &amp; Acquisition Inputs</h2>
                        <span class="text-xs font-mono-num text-slate-500">Templates, Prompts &amp; Courses</span>
                    </div>

                    <div>
                        <div class="flex justify-between text-sm mb-2">
                            <label for="dg-visitors" class="font-medium text-slate-700">Monthly Landing Page Visitors</label>
                            <span class="font-mono-num font-bold text-slate-900"><span id="dg-visitors-out">10,000</span> visitors</span>
                        </div>
                        <input id="dg-visitors" type="range" min="1000" max="100000" step="1000" value="10000" oninput="calcDigital()" class="w-full">
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                        <div>
                            <div class="flex justify-between text-sm mb-2">
                                <label for="dg-cr" class="font-medium text-slate-700">Checkout Conversion Rate</label>
                                <span class="font-mono-num font-bold text-slate-900"><span id="dg-cr-out">2.5</span>%</span>
                            </div>
                            <input id="dg-cr" type="range" min="0.5" max="8.0" step="0.1" value="2.5" oninput="calcDigital()" class="w-full">
                        </div>
                        <div>
                            <div class="flex justify-between text-sm mb-2">
                                <label for="dg-aov" class="font-medium text-slate-700">Average Order Value (AOV)</label>
                                <span class="font-mono-num font-bold text-slate-900">$<span id="dg-aov-out">49</span></span>
                            </div>
                            <input id="dg-aov" type="range" min="15" max="299" step="2" value="49" oninput="calcDigital()" class="w-full">
                        </div>
                    </div>

                    <div>
                        <div class="flex justify-between text-sm mb-2">
                            <label for="dg-cac" class="font-medium text-slate-700">Blended Customer Acquisition Cost (CAC)</label>
                            <span class="font-mono-num font-bold text-slate-900">$<span id="dg-cac-out">12</span> / buyer</span>
                        </div>
                        <input id="dg-cac" type="range" min="0" max="100" step="1" value="12" oninput="calcDigital()" class="w-full">
                    </div>
                </div>

                <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl p-6 sm:p-8 flex flex-col justify-between">
                    <div>
                        <div class="text-xs font-semibold uppercase tracking-wider text-slate-500">Monthly Contribution Profit</div>
                        <div id="dg-net-out" class="font-mono-num text-4xl font-bold text-brand-emerald mt-2">$8,638</div>

                        <div class="mt-6 space-y-3 pt-5 border-t border-slate-200 text-sm">
                            <div class="flex justify-between">
                                <span class="text-slate-600">Monthly Unit Sales</span>
                                <span id="dg-units-out" class="font-mono-num font-semibold text-slate-900">250 orders</span>
                            </div>
                            <div class="flex justify-between">
                                <span class="text-slate-600">LTV : CAC Efficiency Ratio</span>
                                <span id="dg-ratio-out" class="font-mono-num font-semibold text-brand-navy">4.1x</span>
                            </div>
                            <div class="flex justify-between">
                                <span class="text-slate-600">Annualized Contribution Profit</span>
                                <span id="dg-annual-out" class="font-mono-num font-semibold text-slate-900">$103,650</span>
                            </div>
                        </div>

                        <div class="mt-6 pt-5 border-t border-slate-200">
                            <div class="flex justify-between text-xs font-medium text-slate-600 mb-2">
                                <span>Net Contribution vs. Ad Spend &amp; Fees</span>
                                <span id="dg-margin-out" class="font-mono-num font-bold text-brand-emerald">70.5% Net</span>
                            </div>
                            <div class="w-full h-3 bg-slate-200 rounded-full overflow-hidden flex">
                                <div id="dg-bar-net" class="bg-brand-emerald h-full transition-all" style="width: 70.5%"></div>
                                <div id="dg-bar-cac" class="bg-slate-400 h-full transition-all" style="width: 29.5%"></div>
                            </div>
                        </div>
                    </div>

                    <button onclick="copyFinancialSummary('digital')" class="mt-6 w-full py-2.5 px-4 rounded-lg bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold transition flex items-center justify-center gap-2">
                        <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                        <span>Copy Financial Summary</span>
                    </button>
                </div>
            </div>
        </section>

        <!-- =================================================================== -->
        <!-- VIEW 3: VENTURE BRIEF & GTM GENERATOR (#generator)                  -->
        <!-- =================================================================== -->
        <section id="view-generator" class="page-section hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
            <div class="max-w-3xl mb-8">
                <div class="text-xs font-semibold uppercase tracking-wider text-brand-navy">Go-To-Market Synthesizer</div>
                <h1 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-1">Venture Memo &amp; Execution Brief Generator</h1>
                <p class="text-slate-600 text-sm sm:text-base mt-2">
                    Select your target vertical, initial capital budget, and monthly cashflow target to generate a structured 4-Week Execution Roadmap, Pricing Tier Matrix, and Outbound Pitch Script.
                </p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
                <!-- Left Configuration Form -->
                <div class="lg:col-span-4 bg-white border border-slate-200 rounded-xl p-6 space-y-5 h-fit">
                    <div>
                        <label for="brief-niche" class="block text-xs font-semibold uppercase tracking-wider text-slate-600 mb-2">1. Target Vertical</label>
                        <select id="brief-niche" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:border-brand-navy">
                            <option value="Commercial Real Estate">Commercial Real Estate &amp; Brokerages</option>
                            <option value="B2B SaaS & Tech">B2B SaaS &amp; Developer Tools</option>
                            <option value="Dental & Medical Clinics">Private Dental &amp; Medical Clinics</option>
                            <option value="E-Commerce & DTC">E-Commerce &amp; Shopify Brands</option>
                            <option value="Wealth & Accounting Firms">CPA, Tax &amp; Wealth Advisory Firms</option>
                            <option value="Home Services & Roofing">High-Ticket Home Services (Roofing/HVAC)</option>
                        </select>
                    </div>

                    <div>
                        <label for="brief-budget" class="block text-xs font-semibold uppercase tracking-wider text-slate-600 mb-2">2. Initial Capital Budget</label>
                        <select id="brief-budget" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:border-brand-navy">
                            <option value="$0 (Bootstrapped Free Tiers)">$0 (Bootstrapped Free Tiers)</option>
                            <option value="$100 – $300 (Lean Tool Stack)">$100 – $300 (Lean Tool Stack)</option>
                            <option value="$1,000+ (Outbound & Paid Testing)">$1,000+ (Outbound &amp; Paid Testing)</option>
                        </select>
                    </div>

                    <div>
                        <label for="brief-target" class="block text-xs font-semibold uppercase tracking-wider text-slate-600 mb-2">3. 90-Day Monthly Cashflow Goal</label>
                        <select id="brief-target" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3.5 py-2.5 text-sm text-slate-900 focus:outline-none focus:border-brand-navy">
                            <option value="$2,500 / month">$2,500 / month (Validated Side Income)</option>
                            <option value="$7,500 / month">$7,500 / month (Full-Time Replacement)</option>
                            <option value="$15,000+ / month">$15,000+ / month (Multi-Client Agency)</option>
                        </select>
                    </div>

                    <button onclick="generateVentureBrief()" class="w-full py-3 px-4 rounded-lg bg-brand-navy hover:bg-brand-navyHover text-white text-sm font-semibold transition shadow-xs">
                        Synthesize Venture Brief
                    </button>
                </div>

                <!-- Right Structured Memo Output -->
                <div class="lg:col-span-8 space-y-6">
                    <!-- Section 1: 4-Week Execution Roadmap -->
                    <div class="bg-white border border-slate-200 rounded-xl p-6">
                        <div class="flex items-center justify-between gap-2 pb-3 mb-4 border-b border-slate-100">
                            <div class="flex items-center gap-2">
                                <span class="font-mono-num text-xs font-bold px-2 py-0.5 rounded bg-slate-100 text-slate-700">01</span>
                                <h2 class="text-sm font-bold text-slate-900">4-Week Execution Roadmap</h2>
                            </div>
                            <button onclick="copyNodeText('memo-roadmap')" class="px-2.5 py-1 rounded border border-slate-200 hover:bg-slate-50 text-xs font-semibold text-slate-700 transition">
                                Copy Roadmap
                            </button>
                        </div>
                        <pre id="memo-roadmap" class="text-xs sm:text-sm text-slate-700 whitespace-pre-wrap font-sans leading-relaxed"></pre>
                    </div>

                    <!-- Section 2: Pricing Tier Matrix -->
                    <div class="bg-white border border-slate-200 rounded-xl p-6">
                        <div class="flex items-center justify-between gap-2 pb-3 mb-4 border-b border-slate-100">
                            <div class="flex items-center gap-2">
                                <span class="font-mono-num text-xs font-bold px-2 py-0.5 rounded bg-slate-100 text-slate-700">02</span>
                                <h2 class="text-sm font-bold text-slate-900">Offer &amp; Pricing Tier Matrix</h2>
                            </div>
                            <button onclick="copyNodeText('memo-pricing')" class="px-2.5 py-1 rounded border border-slate-200 hover:bg-slate-50 text-xs font-semibold text-slate-700 transition">
                                Copy Pricing
                            </button>
                        </div>
                        <pre id="memo-pricing" class="text-xs sm:text-sm text-slate-700 whitespace-pre-wrap font-mono-num leading-relaxed bg-slate-50 p-4 rounded-lg border border-slate-200"></pre>
                    </div>

                    <!-- Section 3: Outbound Pitch Script -->
                    <div class="bg-white border border-slate-200 rounded-xl p-6">
                        <div class="flex items-center justify-between gap-2 pb-3 mb-4 border-b border-slate-100">
                            <div class="flex items-center gap-2">
                                <span class="font-mono-num text-xs font-bold px-2 py-0.5 rounded bg-slate-100 text-slate-700">03</span>
                                <h2 class="text-sm font-bold text-slate-900">Direct Outbound Pitch Script</h2>
                            </div>
                            <button onclick="copyNodeText('memo-pitch')" class="px-2.5 py-1 rounded border border-slate-200 hover:bg-slate-50 text-xs font-semibold text-slate-700 transition">
                                Copy Pitch
                            </button>
                        </div>
                        <pre id="memo-pitch" class="text-xs sm:text-sm text-slate-700 whitespace-pre-wrap font-sans leading-relaxed bg-slate-50 p-4 rounded-lg border border-slate-200"></pre>
                    </div>
                </div>
            </div>
        </section>

        <!-- =================================================================== -->
        <!-- VIEW 4: CURATED TECH STACK DIRECTORY (#tools)                       -->
        <!-- =================================================================== -->
        <section id="view-tools" class="page-section hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 pb-6 border-b border-slate-200 mb-8">
                <div>
                    <div class="text-xs font-semibold uppercase tracking-wider text-brand-navy">Infrastructure &amp; Software Index</div>
                    <h1 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-1">Production AI Tech Stack</h1>
                    <p class="text-slate-600 text-sm sm:text-base mt-2 max-w-2xl">
                        Vetted software infrastructure used across the 12 case studies—categorized by operational layer, transparent starting price, and best commercial use case.
                    </p>
                </div>

                <div>
                    <select id="stack-filter" onchange="renderTechStack()" class="px-3.5 py-2 bg-white border border-slate-200 rounded-lg text-xs font-semibold text-slate-800 focus:outline-none focus:border-brand-navy">
                        <option value="all">All Stack Layers (12 Tools)</option>
                        <option value="LLMs & Agents">LLMs &amp; Agents</option>
                        <option value="Automation & Workflows">Automation &amp; Workflows</option>
                        <option value="Video & Voice">Video &amp; Voice</option>
                        <option value="Hosting & Payments">Hosting &amp; Payments</option>
                    </select>
                </div>
            </div>

            <div id="tech-stack-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
        </section>

        <!-- =================================================================== -->
        <!-- VIEW 5: ACQUIRE DOMAIN PROSPECTUS (#acquire)                        -->
        <!-- =================================================================== -->
        <section id="view-acquire" class="page-section hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
            <!-- Executive Prospectus Header -->
            <div class="bg-white border border-slate-200 rounded-xl p-6 sm:p-10 mb-8">
                <div class="flex flex-wrap items-center gap-2 mb-4">
                    <span class="px-2.5 py-1 rounded bg-emerald-50 border border-emerald-200 text-brand-emerald text-xs font-semibold">
                        Available for Direct Acquisition
                    </span>
                    <span class="px-2.5 py-1 rounded bg-slate-100 border border-slate-200 text-slate-700 text-xs font-mono-num">
                        Asset: HighIncomeAI.com + Full Codebase
                    </span>
                </div>

                <h1 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight max-w-3xl leading-tight">
                    Acquisition Prospectus: HighIncomeAI.com
                </h1>
                <p class="text-slate-600 text-base mt-3 max-w-3xl leading-relaxed">
                    An exact-match, category-defining <strong class="text-slate-900">.COM</strong> domain paired with a complete, zero-dependency interactive web publication. Built specifically to capture high-intent search and social traffic at the intersection of <strong class="text-slate-900">Personal Finance</strong> and <strong class="text-slate-900">Artificial Intelligence</strong>.
                </p>

                <!-- Key Valuation Drivers -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5 mt-8 pt-8 border-t border-slate-200">
                    <div>
                        <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Domain Authority</div>
                        <div class="text-base font-bold text-slate-900 mt-1">Exact-Match .COM</div>
                        <p class="text-xs text-slate-600 mt-1 leading-relaxed">Memorable 3-word commercial phrase with immediate trust and strong organic click-through potential.</p>
                    </div>
                    <div>
                        <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">AdSense &amp; Sponsor Tier</div>
                        <div class="text-base font-bold text-brand-emerald mt-1">$18 – $45+ RPM</div>
                        <p class="text-xs text-slate-600 mt-1 leading-relaxed">Finance + AI B2B software is among the highest-paying programmatic ad and sponsor verticals.</p>
                    </div>
                    <div>
                        <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Product Architecture</div>
                        <div class="text-base font-bold text-slate-900 mt-1">5 Interactive Utilities</div>
                        <p class="text-xs text-slate-600 mt-1 leading-relaxed">Case study database, table comparison, 3 ROI calculators, brief generator, and tech directory.</p>
                    </div>
                    <div>
                        <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Operating Overhead</div>
                        <div class="text-base font-bold text-brand-navy mt-1">$0 / Month Hosting</div>
                        <p class="text-xs text-slate-600 mt-1 leading-relaxed">100% static standalone architecture deployable on Netlify, Vercel, or Cloudflare Pages in 60 seconds.</p>
                    </div>
                </div>
            </div>

            <!-- 4 Monetization Expansion Paths + Direct Offer Form -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
                <!-- Left: 4 Monetization Expansion Paths -->
                <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl p-6 sm:p-8">
                    <h2 class="text-xl font-bold text-slate-900 pb-4 border-b border-slate-200">
                        4 Immediate Monetization Expansion Paths for Buyers
                    </h2>
                    <div class="divide-y divide-slate-200">
                        <div class="py-4">
                            <div class="flex items-center justify-between">
                                <h3 class="text-sm font-bold text-slate-900">1. B2B AI Tool Directory Sponsorships</h3>
                                <span class="font-mono-num text-xs font-semibold text-brand-emerald">$500 – $2,000/mo per slot</span>
                            </div>
                            <p class="text-xs text-slate-600 mt-1 leading-relaxed">Monetize the Tech Stack Directory and Playbook tool recommendations by offering featured placement and verified partner badges to emerging AI SaaS companies.</p>
                        </div>
                        <div class="py-4">
                            <div class="flex items-center justify-between">
                                <h3 class="text-sm font-bold text-slate-900">2. Weekly Operator Newsletter &amp; Beehiiv Ad Network</h3>
                                <span class="font-mono-num text-xs font-semibold text-brand-emerald">$35 – $65 CPM</span>
                            </div>
                            <p class="text-xs text-slate-600 mt-1 leading-relaxed">Capture email signups from visitors using the ROI Calculators and Venture Brief Generator, monetizing weekly sends via programmatic newsletter ads and dedicated sponsors.</p>
                        </div>
                        <div class="py-4">
                            <div class="flex items-center justify-between">
                                <h3 class="text-sm font-bold text-slate-900">3. Recurring SaaS Affiliate Lead-Gen</h3>
                                <span class="font-mono-num text-xs font-semibold text-brand-emerald">20% – 50% Recurring</span>
                            </div>
                            <p class="text-xs text-slate-600 mt-1 leading-relaxed">Attach affiliate tracking IDs to the 12+ pre-integrated software partners (Make, ElevenLabs, Clay, Beehiiv, LemonSqueezy) directly inside each playbook modal.</p>
                        </div>
                        <div class="pt-4">
                            <div class="flex items-center justify-between">
                                <h3 class="text-sm font-bold text-slate-900">4. Paid Pro Community &amp; SOP Vault</h3>
                                <span class="font-mono-num text-xs font-semibold text-brand-emerald">$49 – $199 / member</span>
                            </div>
                            <p class="text-xs text-slate-600 mt-1 leading-relaxed">Gate downloadable Notion SOPs, full financial spreadsheets, and private Slack/Discord access behind Stripe or LemonSqueezy checkout.</p>
                        </div>
                    </div>
                </div>

                <!-- Right: Direct Seller Inquiry & Offer Composer -->
                <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl p-6 sm:p-8 flex flex-col justify-between">
                    <div>
                        <div class="text-xs font-semibold uppercase tracking-wider text-brand-navy">Direct Owner Transfer</div>
                        <h2 class="text-xl font-bold text-slate-900 mt-1">Inquire or Submit an Offer</h2>
                        <p class="text-xs text-slate-600 mt-1">
                            Secure transfer via Escrow.com, Spaceship, or Afternic. Contact directly at <strong class="font-mono-num text-slate-900">zubitopman@gmail.com</strong>.
                        </p>

                        <div class="mt-5 space-y-4">
                            <div>
                                <label for="offer-name" class="block text-xs font-semibold text-slate-700 mb-1">Your Name / Organization</label>
                                <input id="offer-name" type="text" placeholder="e.g., Jordan Vance / Northstar Media" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3.5 py-2 text-sm text-slate-900 focus:outline-none focus:border-brand-navy">
                            </div>
                            <div>
                                <label for="offer-amount" class="block text-xs font-semibold text-slate-700 mb-1">Proposed Offer (USD)</label>
                                <input id="offer-amount" type="text" placeholder="e.g., $4,500" class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3.5 py-2 text-sm font-mono-num text-slate-900 focus:outline-none focus:border-brand-navy">
                            </div>
                            <div>
                                <label for="offer-message" class="block text-xs font-semibold text-slate-700 mb-1">Notes / Preferred Escrow Service</label>
                                <textarea id="offer-message" rows="3" placeholder="Interested in acquiring HighIncomeAI.com and full source files..." class="w-full bg-slate-50 border border-slate-200 rounded-lg px-3.5 py-2 text-sm text-slate-900 focus:outline-none focus:border-brand-navy"></textarea>
                            </div>
                        </div>
                    </div>

                    <div class="mt-6 space-y-2.5">
                        <button onclick="sendAcquisitionInquiry()" class="w-full py-3 px-4 rounded-lg bg-brand-navy hover:bg-brand-navyHover text-white text-sm font-semibold transition flex items-center justify-center gap-2">
                            <i data-lucide="mail" class="w-4 h-4"></i>
                            <span>Compose Email to zubitopman@gmail.com</span>
                        </button>
                        <button onclick="copyEmail('zubitopman@gmail.com')" class="w-full py-2.5 px-4 rounded-lg bg-white hover:bg-slate-50 border border-slate-200 text-slate-700 text-xs font-semibold transition">
                            Copy Email Address
                        </button>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- 3. Persistent Editorial Footer -->
    <footer class="bg-white border-t border-slate-200 mt-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
            <div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-6 pb-8 border-b border-slate-200">
                <div>
                    <div class="font-display font-extrabold text-lg text-slate-900">HighIncomeAI<span class="text-brand-navy">.com</span></div>
                    <p class="text-xs text-slate-500 mt-1 max-w-md">
                        Independent research on AI business models, unit economics, and digital asset monetization. Figures represent modeled operator benchmarks, not guaranteed earnings.
                    </p>
                </div>
                <div class="flex flex-wrap gap-5 text-xs font-semibold text-slate-600">
                    <a href="#home" onclick="navigateTo('home')" class="hover:text-slate-900">Playbooks</a>
                    <a href="#calculators" onclick="navigateTo('calculators')" class="hover:text-slate-900">ROI Calculators</a>
                    <a href="#generator" onclick="navigateTo('generator')" class="hover:text-slate-900">Brief Generator</a>
                    <a href="#tools" onclick="navigateTo('tools')" class="hover:text-slate-900">Tech Stack</a>
                    <a href="#acquire" onclick="navigateTo('acquire')" class="hover:text-brand-navy">Acquire Domain</a>
                </div>
            </div>

            <div class="pt-6 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
                <div class="text-slate-500">&copy; 2026 HighIncomeAI.com. All rights reserved.</div>
                <div class="flex flex-wrap items-center justify-center gap-2 text-slate-700">
                    <span>This website &amp; domain (<strong>HighIncomeAI.com</strong>) is available for acquisition — Contact</span>
                    <a href="mailto:zubitopman@gmail.com?subject=Acquisition%20Inquiry%20-%20HighIncomeAI.com" class="font-mono-num font-semibold text-brand-navy underline hover:text-brand-navyHover">zubitopman@gmail.com</a>
                    <button onclick="copyEmail('zubitopman@gmail.com')" class="px-2 py-0.5 rounded bg-slate-100 hover:bg-slate-200 text-slate-800 font-medium border border-slate-200 transition">
                        Copy
                    </button>
                </div>
            </div>
        </div>
    </footer>

    <!-- ======================================================================= -->
    <!-- ZERO-COLLISION CASE STUDY DETAIL MODAL                                  -->
    <!-- ======================================================================= -->
    <div id="case-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/50 backdrop-blur-xs">
        <div class="bg-white border border-slate-200 rounded-2xl max-w-3xl w-full max-h-[90vh] flex flex-col overflow-hidden shadow-2xl">
            
            <!-- Dedicated Sticky Top Header Bar (Zero Collision with Tags/Title) -->
            <div class="flex justify-between items-center border-b border-slate-200 px-6 py-4 bg-white shrink-0">
                <div class="flex items-center gap-2 text-xs text-slate-500">
                    <span class="font-semibold text-slate-800">Case Study</span>
                    <span>/</span>
                    <span id="modal-breadcrumb-id" class="font-mono-num font-semibold text-brand-navy">#01</span>
                </div>
                <button onclick="closeCaseModal()" aria-label="Close Case Study Modal" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-700 hover:text-slate-900 text-xs font-semibold transition">
                    <span>Close</span>
                    <i data-lucide="x" class="w-4 h-4"></i>
                </button>
            </div>

            <!-- Scrollable Modal Body -->
            <div class="p-6 sm:p-8 overflow-y-auto space-y-6">
                <!-- Metadata Tags & Title (Cleanly separated below header bar) -->
                <div>
                    <div id="modal-tags" class="flex flex-wrap items-center gap-2 mb-3"></div>
                    <h2 id="modal-title" class="text-2xl sm:text-3xl font-extrabold text-slate-900 leading-tight"></h2>
                    <p id="modal-summary" class="text-sm text-slate-600 mt-2 leading-relaxed"></p>
                </div>

                <!-- Unit Economics Strip -->
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 p-4 rounded-xl bg-slate-50 border border-slate-200">
                    <div>
                        <div class="text-[11px] font-medium text-slate-500">Monthly Revenue</div>
                        <div id="modal-rev" class="font-mono-num text-sm font-bold text-brand-emerald mt-0.5"></div>
                    </div>
                    <div>
                        <div class="text-[11px] font-medium text-slate-500">Startup Capital</div>
                        <div id="modal-cap" class="font-mono-num text-sm font-bold text-slate-900 mt-0.5"></div>
                    </div>
                    <div>
                        <div class="text-[11px] font-medium text-slate-500">Gross Margin</div>
                        <div id="modal-margin" class="font-mono-num text-sm font-bold text-slate-900 mt-0.5"></div>
                    </div>
                    <div>
                        <div class="text-[11px] font-medium text-slate-500">Time to 1st Dollar</div>
                        <div id="modal-ttfd" class="font-mono-num text-sm font-bold text-brand-navy mt-0.5"></div>
                    </div>
                </div>

                <!-- Unit Economics Breakdown -->
                <div class="p-4 rounded-xl bg-emerald-50/70 border border-emerald-200">
                    <div class="text-xs font-bold uppercase tracking-wider text-brand-emerald">Verified Unit Economics Math</div>
                    <p id="modal-math" class="font-mono-num text-xs sm:text-sm text-slate-800 mt-1.5 leading-relaxed"></p>
                </div>

                <!-- Step-by-Step Launch SOP -->
                <div>
                    <h3 class="text-sm font-bold uppercase tracking-wider text-slate-900 mb-3">Step-by-Step Launch SOP</h3>
                    <ol id="modal-sop" class="space-y-2.5 text-xs sm:text-sm text-slate-700"></ol>
                </div>

                <!-- Core Stack -->
                <div>
                    <h3 class="text-sm font-bold uppercase tracking-wider text-slate-900 mb-2.5">Verified Software Stack</h3>
                    <div id="modal-tools" class="flex flex-wrap gap-2"></div>
                </div>

                <!-- Ready-to-Use Master Prompt -->
                <div class="border border-slate-200 rounded-xl overflow-hidden">
                    <div class="flex items-center justify-between px-4 py-2.5 bg-slate-50 border-b border-slate-200">
                        <span class="text-xs font-bold text-slate-800">Ready-to-Use Master Prompt</span>
                        <button onclick="copyNodeText('modal-prompt')" class="px-2.5 py-1 rounded bg-white border border-slate-200 hover:bg-slate-100 text-xs font-semibold text-slate-800 transition">
                            Copy Prompt
                        </button>
                    </div>
                    <pre id="modal-prompt" class="p-4 text-xs text-slate-700 whitespace-pre-wrap font-mono-num leading-relaxed bg-white"></pre>
                </div>

                <!-- Cold Outreach / Landing Page Copy -->
                <div class="border border-slate-200 rounded-xl overflow-hidden">
                    <div class="flex items-center justify-between px-4 py-2.5 bg-slate-50 border-b border-slate-200">
                        <span class="text-xs font-bold text-slate-800">Cold Outreach / Landing Page Copy</span>
                        <button onclick="copyNodeText('modal-copy')" class="px-2.5 py-1 rounded bg-white border border-slate-200 hover:bg-slate-100 text-xs font-semibold text-slate-800 transition">
                            Copy Script
                        </button>
                    </div>
                    <pre id="modal-copy" class="p-4 text-xs text-slate-700 whitespace-pre-wrap font-sans leading-relaxed bg-white"></pre>
                </div>
            </div>
        </div>
    </div>

    <!-- Subtle Editorial Toast Notification -->
    <div id="toast-banner" class="fixed bottom-5 right-5 z-50 hidden items-center gap-2 px-4 py-2.5 rounded-lg bg-slate-900 text-white text-xs font-semibold shadow-xl border border-slate-700">
        <i data-lucide="check" class="w-4 h-4 text-emerald-400"></i>
        <span id="toast-message">Copied to clipboard</span>
    </div>

    <script>
        // =====================================================================
        // 1. 12 AUDITED AI CASE STUDIES DATABASE
        // =====================================================================
        const caseStudies = [
            {
                id: "01",
                title: "Inbound AI Voice Receptionist for Clinics",
                category: "Service Agencies",
                revenueRange: "$4,500 – $18,000/mo",
                revenueCeiling: 18000,
                startupCapital: "$85",
                capitalNum: 85,
                grossMargin: 91,
                timeToFirstDollar: "14 Days",
                channel: "Local Direct Outbound",
                summary: "Deploy 24/7 low-latency conversational voice agents for private dental, dermatology, and med-spa clinics to answer overflow calls and book consultations directly into their EHR/calendar.",
                math: "8 clinics × $950/mo retainer ($7,600 gross) − $680 Vapi/Twilio telephony usage = $6,920/mo net operating profit (91.1% margin).",
                sop: [
                    "Audit 30 local cosmetic dental or med-spa clinics by calling after 5:30 PM to identify unanswered patient inquiries.",
                    "Configure a custom Vapi.ai voice agent trained on the clinic's insurance FAQs, procedures, and Cal.com/Calendly webhook.",
                    "Provision a dedicated local demo phone number so practice managers can test the AI receptionist live on their phone.",
                    "Offer a risk-free 7-day missed-call capture pilot converting into a $1,000 setup fee + $950/mo maintenance retainer.",
                    "Review call transcripts weekly for the first 30 days to refine edge-case objections and lock in multi-year retention."
                ],
                tools: [
                    { name: "Vapi.ai", url: "https://vapi.ai" },
                    { name: "Make.com", url: "https://make.com" },
                    { name: "Twilio", url: "https://twilio.com" }
                ],
                prompt: "Role: You are Clara, the front-desk patient coordinator for [Clinic Name].\nObjective: Answer inbound calls warmly, determine whether the caller needs an urgent dental consultation or routine cleaning, collect their full name and mobile number, and book an available slot.\nConstraints: Keep every turn under 22 words. Never give medical diagnoses. Confirm appointment date and time before hanging up.",
                copy: "Subject: Missed patient calls at [Clinic Name]\n\nHi [Practice Manager],\n\nWe called [Clinic Name] yesterday at 5:45 PM and reached voicemail. For private dental practices, every missed after-hours call represents ~$1,200 in lifetime patient value.\n\nI built a live AI front-desk coordinator trained on [Clinic Name]'s services that answers 24/7 and books directly onto your schedule. Call (555) 234-8890 to test it live—happy to install a free 7-day trial if you like it."
            },
            {
                id: "02",
                title: "Programmatic Finance & AI Comparison Directory",
                category: "Media & SEO",
                revenueRange: "$3,000 – $16,000/mo",
                revenueCeiling: 16000,
                startupCapital: "$12",
                capitalNum: 12,
                grossMargin: 94,
                timeToFirstDollar: "45 Days",
                channel: "Long-Tail SEO & X/LinkedIn",
                summary: "Build a structured software comparison database and interactive ROI calculator hub targeting high-intent commercial queries in Finance and AI.",
                math: "85,000 monthly pageviews × $24 Tier-1 Display RPM ($2,040) + 110 SaaS affiliate conversions × $45 ($4,950) = $6,990/mo.",
                sop: [
                    "Compile 150 high-intent commercial keywords ('best AI accounting software for e-commerce', 'AI contract review pricing').",
                    "Structure clean, fast-loading comparison tables with transparent pricing, free-tier badges, and interactive calculators.",
                    "Publish 3 data-backed benchmark guides per week optimized for Google AI Overviews and featured snippets.",
                    "Monetize immediately via recurring SaaS partner links (20%–40% rev-share) and display ads once traffic exceeds 10k/mo.",
                    "Sell featured directory placements ($499/mo) directly to seed-stage AI startups."
                ],
                tools: [
                    { name: "Perplexity Pro", url: "https://perplexity.ai" },
                    { name: "Cloudflare Pages", url: "https://pages.cloudflare.com" },
                    { name: "Beehiiv", url: "https://beehiiv.com" }
                ],
                prompt: "Create an objective buyer's comparison matrix for the top 8 AI tools in [Category]. Output a clean table with: Vendor Name, Starting Monthly Price, Free Tier (Yes/No), Primary Strength, Ideal Company Size, and Implementation Time. Follow with a 250-word procurement checklist.",
                copy: "Headline: Compare 100+ Verified AI Tools by Real ROI, Pricing & Implementation Time.\nSubheadline: Zero sponsored fluff—just transparent unit economics and side-by-side benchmarks for operators."
            },
            {
                id: "03",
                title: "Role-Specific Prompt & Notion Operating Systems",
                category: "Digital Products",
                revenueRange: "$1,800 – $9,500/mo",
                revenueCeiling: 9500,
                startupCapital: "$0",
                capitalNum: 0,
                grossMargin: 95,
                timeToFirstDollar: "7 Days",
                channel: "LinkedIn & Newsletter Funnels",
                summary: "Package chained, variable-driven prompt workflows inside structured Notion workspaces tailored to high-earning professionals (realtors, recruiters, CPAs).",
                math: "145 core sales × $39 ($5,655) + 40 team license bumps × $29 ($1,160) − 5% merchant fees = $6,474/mo net profit.",
                sop: [
                    "Select one high-income profession burdened by repetitive documentation (e.g., Commercial Realtors or Executive Recruiters).",
                    "Engineer 45 chained prompts covering client onboarding, research, proposals, and follow-up.",
                    "Organize inside a clean Notion workspace with video walkthroughs and instant duplication links.",
                    "Publish 1 free high-utility prompt template daily on LinkedIn with a CTA to the full 45-workflow vault.",
                    "List on LemonSqueezy with an automated $29 'Multi-Seat Team License' order bump."
                ],
                tools: [
                    { name: "Claude 3.7 Sonnet", url: "https://claude.ai" },
                    { name: "Notion", url: "https://notion.so" },
                    { name: "LemonSqueezy", url: "https://lemonsqueezy.com" }
                ],
                prompt: "Design a 30-workflow AI Operating System for [Profession]. Divide into 5 operational departments. For every workflow, specify: [Required Inputs], [System Prompt], [Quality Check Rule], and [Expected Time Saved].",
                copy: "Stop rewriting the same prompts from scratch. Duplicate our complete 45-workflow Notion AI Operating System built specifically for [Profession]—cut admin time by 11 hours/week for a one-time $39 license."
            },
            {
                id: "04",
                title: "Single-Purpose B2B Micro-SaaS Audit Tool",
                category: "Micro-SaaS",
                revenueRange: "$3,500 – $25,000/mo",
                revenueCeiling: 25000,
                startupCapital: "$60",
                capitalNum: 60,
                grossMargin: 89,
                timeToFirstDollar: "21 Days",
                channel: "Product Hunt & Niche SEO",
                summary: "Build a focused web utility that ingests a specific business document (leases, vendor contracts, landing pages) and outputs a structured risk/conversion scorecard.",
                math: "240 active subscribers × $29/mo MRR ($6,960) − $740 LLM API & hosting overhead = $6,220/mo recurring net profit.",
                sop: [
                    "Validate a painful, frequent review task where missing a clause or error costs $500+.",
                    "Build a clean MVP in 72 hours using Cursor AI, structured JSON LLM outputs, and Stripe Checkout.",
                    "Give visitors 1 free instant scan with blurred export details to demonstrate immediate accuracy.",
                    "Gate full PDF exports, unlimited scans, and team sharing behind a $29/mo subscription.",
                    "Publish free comparison pages targeting '[Legacy Software] alternative' search queries."
                ],
                tools: [
                    { name: "Cursor AI", url: "https://cursor.com" },
                    { name: "OpenAI API", url: "https://platform.openai.com" },
                    { name: "Stripe", url: "https://stripe.com" }
                ],
                prompt: "Act as a Senior Commercial Risk Analyst. Analyze the uploaded [Document Type] and return a strict JSON object containing: overall_risk_score (1-100), critical_red_flags (array with clause_quote and financial_exposure), and recommended_redline_edits.",
                copy: "Upload any [Contract / Agreement] and uncover hidden liability clauses in 15 seconds. Run your first audit free—upgrade to Pro ($29/mo) for unlimited redlines and PDF exports."
            },
            {
                id: "05",
                title: "Enriched B2B Outbound Pipeline Agency",
                category: "Service Agencies",
                revenueRange: "$5,000 – $22,000/mo",
                revenueCeiling: 22000,
                startupCapital: "$240",
                capitalNum: 240,
                grossMargin: 82,
                timeToFirstDollar: "18 Days",
                channel: "Cold Email & LinkedIn DM",
                summary: "Run automated account research and hyper-personalized outbound email campaigns for B2B agencies and SaaS vendors using AI data enrichment.",
                math: "5 clients × $1,500/mo base ($7,500) + 18 qualified meetings × $150 ($2,700) − $1,800 Clay/Instantly stack = $8,400/mo net.",
                sop: [
                    "Partner exclusively with B2B firms whose average customer lifetime value exceeds $6,000.",
                    "Pull ICP decision-makers in Apollo.io and enrich recent company news/hiring signals in Clay.com.",
                    "Use an LLM waterfall to draft bespoke 2-sentence opening lines referencing real prospect data.",
                    "Send via secondary warmed domains on Instantly.ai to maintain >97% primary inbox placement.",
                    "Bill $1,500/mo infrastructure retainer plus $150 per qualified sales meeting held."
                ],
                tools: [
                    { name: "Clay.com", url: "https://clay.com" },
                    { name: "Instantly.ai", url: "https://instantly.ai" },
                    { name: "Claude 3.7 Sonnet", url: "https://claude.ai" }
                ],
                prompt: "Using this prospect's company news: [NEWS] and job opening: [ROLE], write a 45-word plain-text email. Sentence 1: Reference their specific hiring/expansion trigger. Sentence 2: State how we booked 14 enterprise demos last month for a peer firm. Sentence 3: Ask if they are open to seeing 5 sample leads.",
                copy: "Subject: [Company Name]'s [Department] expansion\n\nHi [First Name], noticed you're hiring two [Role]s this quarter. We help B2B teams ramp pipeline faster by combining AI signal enrichment with outbound email—booking 12–16 qualified demos/mo. Worth sending over 5 sample prospects we pulled for you?"
            },
            {
                id: "06",
                title: "High-CPM Faceless Finance & Tech Documentary Channel",
                category: "Media & SEO",
                revenueRange: "$3,200 – $19,000/mo",
                revenueCeiling: 19000,
                startupCapital: "$65",
                capitalNum: 65,
                grossMargin: 90,
                timeToFirstDollar: "40 Days",
                channel: "YouTube Search & Suggested",
                summary: "Produce data-rich 12-to-18 minute documentary explainers on market shifts, AI infrastructure, and business history using AI scripting, neural narration, and motion graphics.",
                math: "260,000 monthly views × $15.50 Finance/Tech RPM ($4,030 AdSense) + $2,400 software affiliate links = $6,430/mo.",
                sop: [
                    "Focus strictly on high-RPM verticals (Personal Finance, Enterprise Tech, Economics) where advertisers pay $12–$25 RPM.",
                    "Script 2,000-word investigative narratives with clear chapter arcs and data visualizations every 20 seconds.",
                    "Synthesize natural pacing in ElevenLabs and pair with clean chart animations and Runway B-roll.",
                    "Publish 2 flagship long-form videos weekly alongside 3 vertical Shorts linking back to the main study.",
                    "Pin a curated 'Research Tools & Books' affiliate list as the top comment on every upload."
                ],
                tools: [
                    { name: "ElevenLabs", url: "https://elevenlabs.io" },
                    { name: "Runway Gen-3", url: "https://runwayml.com" },
                    { name: "Claude 3.7 Sonnet", url: "https://claude.ai" }
                ],
                prompt: "Write a 1,800-word YouTube documentary script analyzing '[Topic]'. Structure with: 1) A 20-second high-stakes statistical hook, 2) Four analytical chapters with clear thesis statements, 3) On-screen chart/visual directions in brackets, and 4) A concise summary takeaway.",
                copy: "Pinned Comment: Want the exact financial models and AI research tools featured in today's breakdown? Access our free database here -> [Link]"
            },
            {
                id: "07",
                title: "B2B Podcast & Founder Video Repurposing Studio",
                category: "Service Agencies",
                revenueRange: "$3,600 – $14,400/mo",
                revenueCeiling: 14400,
                startupCapital: "$50",
                capitalNum: 50,
                grossMargin: 88,
                timeToFirstDollar: "10 Days",
                channel: "Direct Sample Outreach",
                summary: "Convert one weekly 45-minute executive podcast or webinar into 10 vertical clips, an SEO article, a LinkedIn carousel, and a newsletter edition.",
                math: "6 podcast clients × $1,200/mo retainer ($7,200) − $850 OpusClip/Descript & editor QA = $6,350/mo net profit.",
                sop: [
                    "Identify B2B SaaS, VC, and executive podcasts publishing weekly on YouTube without vertical short-form distribution.",
                    "Take their newest episode and produce 3 branded vertical clips with accurate dynamic captions.",
                    "Email the host with a Google Drive link to the 3 finished clips and a 1-page $1,200/mo retainer overview.",
                    "Fulfill weekly deliverables in ~2.5 hours per client using OpusClip, Descript, and Claude.",
                    "Deliver a monthly analytics scorecard tracking incremental impressions and subscriber growth."
                ],
                tools: [
                    { name: "OpusClip", url: "https://opus.pro" },
                    { name: "Descript", url: "https://descript.com" },
                    { name: "Claude 3.7 Sonnet", url: "https://claude.ai" }
                ],
                prompt: "Transform this podcast transcript into: 1) A 900-word SEO blog post with clear H2 subheadings, 2) Five contrarian LinkedIn post hooks, and 3) A 200-word executive newsletter summary.",
                copy: "Subject: 3 clips I cut from your episode with [Guest Name]\n\nHi [Host Name], enjoyed your conversation with [Guest Name] on [Topic]. I pulled 3 high-retention vertical clips from the episode for you to post on LinkedIn/Shorts—link below, no strings attached. Happy to handle this weekly for $1,200/mo if helpful."
            },
            {
                id: "08",
                title: "Curated B2B Industry Intelligence Newsletter",
                category: "Media & SEO",
                revenueRange: "$2,200 – $13,500/mo",
                revenueCeiling: 13500,
                startupCapital: "$0",
                capitalNum: 0,
                grossMargin: 93,
                timeToFirstDollar: "30 Days",
                channel: "Beehiiv Boosts & LinkedIn",
                summary: "Publish a twice-weekly 4-minute executive briefing summarizing AI deployments in a specific industry (Healthcare, Legal, Supply Chain), monetized via ad networks and sponsors.",
                math: "22,000 subscribers × 46% open rate = 10,120 opens × $45 CPM × 8 sends/mo ($3,643) + $2,100 Beehiiv Boosts/affiliates = $5,743/mo.",
                sop: [
                    "Launch on Beehiiv with a tight vertical focus ('AI in Healthcare Operations' or 'AI for CFOs').",
                    "Use Perplexity Pro + Claude to synthesize the top 4 weekly regulatory, funding, and workflow updates.",
                    "Acquire subscribers via LinkedIn lead magnets and Beehiiv's built-in recommendation network.",
                    "Activate Beehiiv Ad Network for automated CPM placements from week four onward.",
                    "Sell primary header sponsorships directly to enterprise vendors at $600–$1,200 per issue."
                ],
                tools: [
                    { name: "Beehiiv", url: "https://beehiiv.com" },
                    { name: "Perplexity Pro", url: "https://perplexity.ai" },
                    { name: "Claude 3.7 Sonnet", url: "https://claude.ai" }
                ],
                prompt: "Synthesize these 4 industry developments into an executive 4-minute briefing for [Target Role]. For each story include: Crisp Headline, Bottom-Line Financial Impact (2 bullets), and 1 Implementation Takeaway.",
                copy: "Read by 22,000+ [Industry] leaders every Tuesday and Thursday: the exact AI workflows, vendor benchmarks, and unit economics moving the market."
            },
            {
                id: "09",
                title: "Virtual Staging & Listing Media Studio for Realtors",
                category: "Service Agencies",
                revenueRange: "$2,500 – $10,500/mo",
                revenueCeiling: 10500,
                startupCapital: "$49",
                capitalNum: 49,
                grossMargin: 92,
                timeToFirstDollar: "5 Days",
                channel: "Active MLS/Zillow Outreach",
                summary: "Turn empty residential and commercial property photos into photorealistic furnished rooms alongside MLS descriptions and property tour scripts.",
                math: "22 property packages/mo × $249 ($5,478) − $140 AI rendering & Canva subscriptions = $5,338/mo net profit.",
                sop: [
                    "Filter Zillow/MLS for vacant properties listed for 14+ days with empty, cold interior photos.",
                    "Virtually stage 2 hero rooms (living room + primary suite) as free watermarked samples.",
                    "Email the listing agent with side-by-side before/after comparisons offering a 24-hour turnaround.",
                    "Deliver 10 staged 4K photos + MLS copy + vertical walkthrough script for $249 per listing.",
                    "Convert repeat agents onto $799/mo unlimited brokerage retainers."
                ],
                tools: [
                    { name: "Virtual Staging AI", url: "https://virtualstagingai.app" },
                    { name: "Claude 3.7 Sonnet", url: "https://claude.ai" },
                    { name: "Canva Pro", url: "https://canva.com" }
                ],
                prompt: "Write a 180-word architectural MLS listing description for a [Bed/Bath] residence at [Address] highlighting [Features]. Use clear, evocative buyer-focused language without clichés.",
                copy: "Subject: Staged photos for [Property Address]\n\nHi [Agent Name], vacant listings sit on market 40% longer on average. I virtually staged two rooms from your [Property Address] listing (attached). I can deliver the entire home staged plus MLS copy in 24 hours for $249."
            },
            {
                id: "10",
                title: "Archival Printables & Planner Storefront on Etsy",
                category: "Digital Products",
                revenueRange: "$1,500 – $7,200/mo",
                revenueCeiling: 7200,
                startupCapital: "$35",
                capitalNum: 35,
                grossMargin: 91,
                timeToFirstDollar: "12 Days",
                channel: "Etsy Marketplace Search",
                summary: "Design and sell instant-download minimalist wall art collections, wedding signage suites, and hyperlinked digital planners with zero physical inventory.",
                math: "480 monthly digital orders × $9.20 AOV ($4,416) − $395 Etsy listing/transaction fees & tools = $4,021/mo net profit.",
                sop: [
                    "Validate high-demand, low-supply niches using eRank or EverBee search volume data.",
                    "Generate cohesive multi-piece art or stationery collections in Midjourney v6+.",
                    "Upscale to 300 DPI print resolution and package 5 standard frame aspect ratios in Canva.",
                    "Optimize all 13 Etsy tags and titles with long-tail buyer intent keywords.",
                    "Bundle 6-piece gallery sets at $14.99 to lift average order value by 60%."
                ],
                tools: [
                    { name: "Midjourney", url: "https://midjourney.com" },
                    { name: "Canva Pro", url: "https://canva.com" },
                    { name: "Etsy", url: "https://etsy.com" }
                ],
                prompt: "Create 6 cohesive Midjourney prompts for a minimalist architectural line-art gallery set in warm alabaster and charcoal tones, balanced negative space, --ar 3:4 --v 6.1.",
                copy: "Instant Digital Download: Includes 5 high-resolution 300 DPI print files scaled for 20+ standard frame dimensions—print at home or any local print shop in minutes."
            },
            {
                id: "11",
                title: "Direct-Response AI Video Ad Creative Studio",
                category: "Service Agencies",
                revenueRange: "$4,000 – $17,000/mo",
                revenueCeiling: 17000,
                startupCapital: "$79",
                capitalNum: 79,
                grossMargin: 86,
                timeToFirstDollar: "14 Days",
                channel: "Meta Ad Library Prospecting",
                summary: "Produce modular Meta and TikTok video ad variations for DTC e-commerce brands using realistic AI presenters, product B-roll, and split-tested hooks.",
                math: "7 DTC brands × $950/mo for 12 ad variations ($6,650) − $920 HeyGen/Runway/CapCut stack = $5,730/mo net profit.",
                sop: [
                    "Search Meta Ad Library for Shopify brands spending on static ads without fresh video creative.",
                    "Write 3 direct-response scripts testing distinct angles (Cost Comparison, Pain Agitation, Social Proof).",
                    "Render lifelike presenter hooks in HeyGen and splice with product demonstrations in CapCut.",
                    "Offer a '$450 5-Ad Creative Test Pack' with 48-hour delivery to beat their current control CPA.",
                    "Transition winning accounts onto $950–$1,500/mo bi-weekly creative refresh retainers."
                ],
                tools: [
                    { name: "HeyGen", url: "https://heygen.com" },
                    { name: "CapCut Pro", url: "https://capcut.com" },
                    { name: "Claude 3.7 Sonnet", url: "https://claude.ai" }
                ],
                prompt: "Write three 25-second direct-response video ad scripts for [Product] targeting [Customer Avatar]. Include: 0-3s visual pattern-interrupt hook, 3-15s mechanism explanation, 15-22s proof metric, and 22-25s clear CTA.",
                copy: "Cut Meta creative testing costs by 75%. Get 12 split-tested direct-response video ad variations delivered in 48 hours—engineered to lower CPA without shipping samples to creators."
            },
            {
                id: "12",
                title: "Executive LinkedIn Authority Ghostwriting Desk",
                category: "Service Agencies",
                revenueRange: "$3,000 – $12,000/mo",
                revenueCeiling: 12000,
                startupCapital: "$20",
                capitalNum: 20,
                grossMargin: 94,
                timeToFirstDollar: "9 Days",
                channel: "Executive LinkedIn Outreach",
                summary: "Run full-service LinkedIn thought leadership and inbound pipeline systems for B2B founders, managing partners, and consultants using monthly voice interviews.",
                math: "5 executive retainers × $1,500/mo ($7,500) − $420 Taplio/Claude subscriptions = $7,080/mo net operating profit.",
                sop: [
                    "Target B2B founders and advisory partners selling $10k+ services who rarely post on LinkedIn.",
                    "Conduct one 30-minute recorded interview per month to extract real client stories and frameworks.",
                    "Feed the transcript into Claude with custom style guidelines to draft 20 posts and 4 PDF carousels.",
                    "Schedule content and manage daily industry comment engagement in 15 minutes per client.",
                    "Track profile views, inbound DMs, and booked discovery calls in a monthly attribution report."
                ],
                tools: [
                    { name: "Claude 3.7 Sonnet", url: "https://claude.ai" },
                    { name: "Taplio", url: "https://taplio.com" },
                    { name: "Descript", url: "https://descript.com" }
                ],
                prompt: "Using this 30-minute founder interview transcript, draft 5 authoritative LinkedIn posts. Each post must start with a concrete metric or contrarian observation, use short 1-2 sentence paragraphs, and avoid buzzwords.",
                copy: "One 30-minute monthly interview -> 20 authoritative LinkedIn posts and 4 data carousels written in your exact voice, turning profile views into qualified enterprise pipeline."
            }
        ];

        // =====================================================================
        // 2. CURATED TECH STACK DATA
        // =====================================================================
        const techStack = [
            { name: "Claude 3.7 Sonnet", layer: "LLMs & Agents", price: "$20 / mo", useCase: "Long-form financial analysis, SOP drafting, and structured coding.", url: "https://claude.ai" },
            { name: "OpenAI API / GPT-4o", layer: "LLMs & Agents", price: "Pay-as-you-go", useCase: "Strict JSON schema outputs for Micro-SaaS wrappers and document audits.", url: "https://platform.openai.com" },
            { name: "Cursor AI", layer: "LLMs & Agents", price: "$20 / mo", useCase: "Full-stack AI code editor for shipping Micro-SaaS MVPs in days.", url: "https://cursor.com" },
            { name: "Make.com", layer: "Automation & Workflows", price: "Free – $16 / mo", useCase: "Visual API orchestration connecting webhooks, CRMs, and LLMs.", url: "https://make.com" },
            { name: "Clay.com", layer: "Automation & Workflows", price: "From $149 / mo", useCase: "Multi-source B2B prospect enrichment and AI outbound personalization.", url: "https://clay.com" },
            { name: "Instantly.ai", layer: "Automation & Workflows", price: "From $37 / mo", useCase: "Multi-inbox cold email warmup and high-deliverability outbound campaigns.", url: "https://instantly.ai" },
            { name: "Vapi.ai", layer: "Video & Voice", price: "Usage-based", useCase: "Sub-second conversational voice agents for inbound clinic/service calls.", url: "https://vapi.ai" },
            { name: "ElevenLabs", layer: "Video & Voice", price: "From $5 / mo", useCase: "Studio-grade neural voice narration for documentaries and courses.", url: "https://elevenlabs.io" },
            { name: "HeyGen", layer: "Video & Voice", price: "From $29 / mo", useCase: "Photorealistic AI spokesperson videos for DTC ads and localization.", url: "https://heygen.com" },
            { name: "Cloudflare Pages", layer: "Hosting & Payments", price: "$0 / mo", useCase: "Global edge hosting with free SSL and unlimited bandwidth for static sites.", url: "https://pages.cloudflare.com" },
            { name: "LemonSqueezy", layer: "Hosting & Payments", price: "5% + 50¢ / tx", useCase: "Merchant-of-record checkout handling global sales tax for digital kits.", url: "https://lemonsqueezy.com" },
            { name: "Stripe", layer: "Hosting & Payments", price: "2.9% + 30¢ / tx", useCase: "Recurring SaaS subscription billing, invoicing, and customer portals.", url: "https://stripe.com" }
        ];

        // =====================================================================
        // 3. STATE & DYNAMIC NAVIGATION (FIXES PERMANENT HIGHLIGHT BUG)
        // =====================================================================
        let activeRoute = 'home';
        let activeCategory = 'all';
        let displayMode = 'grid';
        const validRoutes = ['home', 'calculators', 'generator', 'tools', 'acquire'];

        function navigateTo(route) {
            if (!validRoutes.includes(route)) route = 'home';
            activeRoute = route;

            if (window.location.hash !== '#' + route) {
                history.replaceState(null, '', '#' + route);
            }

            // Show only the selected view
            document.querySelectorAll('.page-section').forEach(section => {
                section.classList.add('hidden');
            });
            const activeSection = document.getElementById('view-' + route);
            if (activeSection) activeSection.classList.remove('hidden');

            // Dynamically highlight ONLY the currently active desktop nav link
            document.querySelectorAll('.nav-link').forEach(link => {
                const isCurrent = link.dataset.route === route;
                if (isCurrent) {
                    link.className = 'nav-link px-3.5 py-2 rounded-lg text-sm font-semibold bg-slate-900 text-white transition';
                } else {
                    link.className = 'nav-link px-3.5 py-2 rounded-lg text-sm font-medium text-slate-600 hover:text-slate-900 hover:bg-slate-100 transition';
                }
            });

            // Dynamically highlight ONLY the currently active mobile drawer link
            document.querySelectorAll('.mobile-nav-link').forEach(link => {
                const isCurrent = link.dataset.route === route;
                if (isCurrent) {
                    link.className = 'mobile-nav-link flex items-center justify-between px-3.5 py-2.5 rounded-lg text-sm font-semibold bg-slate-900 text-white transition';
                } else {
                    link.className = 'mobile-nav-link flex items-center justify-between px-3.5 py-2.5 rounded-lg text-sm font-medium text-slate-700 hover:bg-slate-100 transition';
                }
            });

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        window.addEventListener('hashchange', () => {
            const hash = window.location.hash.replace('#', '');
            navigateTo(hash || 'home');
        });

        // Mobile Slide-Over Drawer Controls
        const drawer = document.getElementById('mobile-drawer');
        const backdrop = document.getElementById('mobile-drawer-backdrop');

        document.getElementById('open-drawer-btn').addEventListener('click', () => {
            backdrop.classList.remove('hidden');
            drawer.classList.remove('translate-x-full');
            document.body.style.overflow = 'hidden';
        });

        function closeMobileDrawer() {
            drawer.classList.add('translate-x-full');
            backdrop.classList.add('hidden');
            document.body.style.overflow = '';
        }

        // =====================================================================
        // 4. PLAYBOOKS FILTERING, SORTING & GRID/TABLE RENDERING
        // =====================================================================
        function setCategoryFilter(cat) {
            activeCategory = cat;
            document.querySelectorAll('.cat-pill').forEach(btn => {
                if (btn.dataset.cat === cat) {
                    btn.className = 'cat-pill px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-slate-900 text-white transition';
                } else {
                    btn.className = 'cat-pill px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition';
                }
            });
            renderPlaybooks();
        }

        function setDisplayMode(mode) {
            displayMode = mode;
            const gridBtn = document.getElementById('view-btn-grid');
            const tableBtn = document.getElementById('view-btn-table');
            if (mode === 'grid') {
                gridBtn.className = 'px-2.5 py-1 rounded-md text-xs font-semibold bg-slate-100 text-slate-900 transition flex items-center gap-1';
                tableBtn.className = 'px-2.5 py-1 rounded-md text-xs font-medium text-slate-500 hover:text-slate-900 transition flex items-center gap-1';
            } else {
                tableBtn.className = 'px-2.5 py-1 rounded-md text-xs font-semibold bg-slate-100 text-slate-900 transition flex items-center gap-1';
                gridBtn.className = 'px-2.5 py-1 rounded-md text-xs font-medium text-slate-500 hover:text-slate-900 transition flex items-center gap-1';
            }
            renderPlaybooks();
        }

        function resetFilters() {
            activeCategory = 'all';
            document.getElementById('playbook-search').value = '';
            document.getElementById('playbook-sort').value = 'default';
            setCategoryFilter('all');
        }

        function renderPlaybooks() {
            const query = document.getElementById('playbook-search').value.trim().toLowerCase();
            const sortVal = document.getElementById('playbook-sort').value;

            let list = caseStudies.filter(item => {
                const matchCat = activeCategory === 'all' || item.category === activeCategory;
                const matchQuery = !query ||
                    item.title.toLowerCase().includes(query) ||
                    item.summary.toLowerCase().includes(query) ||
                    item.channel.toLowerCase().includes(query) ||
                    item.tools.some(t => t.name.toLowerCase().includes(query));
                return matchCat && matchQuery;
            });

            if (sortVal === 'revenue-desc') {
                list = [...list].sort((a, b) => b.revenueCeiling - a.revenueCeiling);
            } else if (sortVal === 'margin-desc') {
                list = [...list].sort((a, b) => b.grossMargin - a.grossMargin);
            } else if (sortVal === 'capital-asc') {
                list = [...list].sort((a, b) => a.capitalNum - b.capitalNum);
            }

            document.getElementById('visible-count').textContent = list.length;
            const resetBtn = document.getElementById('reset-filters-btn');
            if (activeCategory !== 'all' || query || sortVal !== 'default') {
                resetBtn.classList.remove('hidden');
            } else {
                resetBtn.classList.add('hidden');
            }

            const gridEl = document.getElementById('playbooks-grid');
            const tableWrap = document.getElementById('playbooks-table-wrap');
            const emptyEl = document.getElementById('playbooks-empty');

            if (list.length === 0) {
                gridEl.classList.add('hidden');
                tableWrap.classList.add('hidden');
                emptyEl.classList.remove('hidden');
                return;
            }

            emptyEl.classList.add('hidden');

            if (displayMode === 'grid') {
                tableWrap.classList.add('hidden');
                gridEl.classList.remove('hidden');
                gridEl.innerHTML = list.map(item => `
                    <article onclick="openCaseModal('${item.id}')" class="cursor-pointer bg-white border border-slate-200 hover:border-slate-400 rounded-xl p-6 flex flex-col justify-between transition shadow-2xs hover:shadow-md group">
                        <div>
                            <div class="flex items-center justify-between gap-2 mb-3">
                                <span class="px-2.5 py-0.5 rounded bg-slate-100 text-slate-700 text-[11px] font-semibold">${item.category}</span>
                                <span class="font-mono-num text-xs text-slate-400">#${item.id}</span>
                            </div>
                            <h3 class="text-lg font-bold text-slate-900 group-hover:text-brand-navy transition leading-snug">
                                ${item.title}
                            </h3>
                            <p class="text-xs text-slate-600 mt-2 leading-relaxed line-clamp-3">
                                ${item.summary}
                            </p>
                        </div>

                        <div class="mt-6 pt-4 border-t border-slate-100">
                            <div class="grid grid-cols-2 gap-y-2.5 gap-x-3 text-xs mb-4">
                                <div>
                                    <div class="text-[11px] text-slate-400">Monthly Revenue</div>
                                    <div class="font-mono-num font-bold text-brand-emerald mt-0.5">${item.revenueRange}</div>
                                </div>
                                <div>
                                    <div class="text-[11px] text-slate-400">Startup Capital</div>
                                    <div class="font-mono-num font-semibold text-slate-900 mt-0.5">${item.startupCapital}</div>
                                </div>
                                <div>
                                    <div class="text-[11px] text-slate-400">Gross Margin</div>
                                    <div class="font-mono-num font-semibold text-slate-900 mt-0.5">${item.grossMargin}%</div>
                                </div>
                                <div>
                                    <div class="text-[11px] text-slate-400">Time to 1st Dollar</div>
                                    <div class="font-mono-num font-semibold text-slate-900 mt-0.5">${item.timeToFirstDollar}</div>
                                </div>
                            </div>
                            <div class="flex items-center justify-between pt-3 border-t border-slate-100 text-xs">
                                <span class="text-slate-500 truncate max-w-[170px]">Channel: <strong class="font-medium text-slate-700">${item.channel}</strong></span>
                                <span class="font-semibold text-brand-navy group-hover:translate-x-0.5 transition-transform">Read SOP &rarr;</span>
                            </div>
                        </div>
                    </article>
                `).join('');
            } else {
                gridEl.classList.add('hidden');
                tableWrap.classList.remove('hidden');
                document.getElementById('playbooks-table-body').innerHTML = list.map(item => `
                    <tr onclick="openCaseModal('${item.id}')" class="cursor-pointer hover:bg-slate-50 transition">
                        <td class="py-3.5 px-4 font-mono-num text-slate-400">#${item.id}</td>
                        <td class="py-3.5 px-4 font-bold text-slate-900">${item.title}</td>
                        <td class="py-3.5 px-4"><span class="px-2 py-0.5 rounded bg-slate-100 text-slate-700 font-medium">${item.category}</span></td>
                        <td class="py-3.5 px-4 font-mono-num font-bold text-brand-emerald">${item.revenueRange}</td>
                        <td class="py-3.5 px-4 font-mono-num text-slate-800">${item.startupCapital}</td>
                        <td class="py-3.5 px-4 font-mono-num text-slate-800">${item.grossMargin}%</td>
                        <td class="py-3.5 px-4 font-mono-num text-slate-800">${item.timeToFirstDollar}</td>
                        <td class="py-3.5 px-4 text-right font-semibold text-brand-navy">Inspect &rarr;</td>
                    </tr>
                `).join('');
            }
            lucide.createIcons();
        }

        // =====================================================================
        // 5. ZERO-COLLISION CASE STUDY MODAL
        // =====================================================================
        function openCaseModal(id) {
            const item = caseStudies.find(c => c.id === id);
            if (!item) return;

            document.getElementById('modal-breadcrumb-id').textContent = '#' + item.id;
            document.getElementById('modal-tags').innerHTML = `
                <span class="px-2.5 py-1 rounded bg-slate-100 border border-slate-200 text-slate-800 text-xs font-semibold">${item.category}</span>
                <span class="px-2.5 py-1 rounded bg-blue-50 border border-blue-200 text-brand-navy text-xs font-medium">Acquisition: ${item.channel}</span>
            `;
            document.getElementById('modal-title').textContent = item.title;
            document.getElementById('modal-summary').textContent = item.summary;
            document.getElementById('modal-rev').textContent = item.revenueRange;
            document.getElementById('modal-cap').textContent = item.startupCapital;
            document.getElementById('modal-margin').textContent = item.grossMargin + '%';
            document.getElementById('modal-ttfd').textContent = item.timeToFirstDollar;
            document.getElementById('modal-math').textContent = item.math;

            document.getElementById('modal-sop').innerHTML = item.sop.map((step, idx) => `
                <li class="flex items-start gap-3 p-3 rounded-lg bg-slate-50 border border-slate-200">
                    <span class="font-mono-num text-xs font-bold text-brand-navy bg-white border border-slate-200 px-2 py-0.5 rounded shrink-0">0${idx + 1}</span>
                    <span>${step}</span>
                </li>
            `).join('');

            document.getElementById('modal-tools').innerHTML = item.tools.map(t => `
                <a href="${t.url}" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white hover:bg-slate-50 border border-slate-200 text-xs font-semibold text-slate-800 transition">
                    <span>${t.name}</span>
                    <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-slate-400"></i>
                </a>
            `).join('');

            document.getElementById('modal-prompt').textContent = item.prompt;
            document.getElementById('modal-copy').textContent = item.copy;

            const modal = document.getElementById('case-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            document.body.style.overflow = 'hidden';
            lucide.createIcons();
        }

        function closeCaseModal() {
            const modal = document.getElementById('case-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            document.body.style.overflow = '';
        }

        document.getElementById('case-modal').addEventListener('click', (e) => {
            if (e.target.id === 'case-modal') closeCaseModal();
        });

        // =====================================================================
        // 6. BANKRATE-STYLE ROI CALCULATORS
        // =====================================================================
        function switchCalcTab(tab) {
            ['agency', 'media', 'digital'].forEach(t => {
                document.getElementById('calc-view-' + t).classList.add('hidden');
                const btn = document.getElementById('calc-btn-' + t);
                btn.className = 'calc-tab px-4 py-2.5 rounded-lg text-xs sm:text-sm font-semibold bg-white text-slate-600 border border-slate-200 hover:bg-slate-50 transition';
            });
            document.getElementById('calc-view-' + tab).classList.remove('hidden');
            document.getElementById('calc-btn-' + tab).className = 'calc-tab px-4 py-2.5 rounded-lg text-xs sm:text-sm font-semibold bg-brand-navy text-white transition';
        }

        function calcAgency() {
            const clients = +document.getElementById('ag-clients').value;
            const price = +document.getElementById('ag-price').value;
            const cogs = +document.getElementById('ag-cogs').value;
            const churn = +document.getElementById('ag-churn').value;

            document.getElementById('ag-clients-out').textContent = clients;
            document.getElementById('ag-price-out').textContent = price.toLocaleString();
            document.getElementById('ag-cogs-out').textContent = cogs;
            document.getElementById('ag-churn-out').textContent = churn.toFixed(1);

            const gross = clients * price;
            const net = Math.max(0, gross - (clients * cogs));
            const ltv = Math.round(price / (churn / 100));
            const marginPct = gross > 0 ? ((net / gross) * 100).toFixed(1) : 0;
            const cogsPct = (100 - marginPct).toFixed(1);

            document.getElementById('ag-net-out').textContent = '$' + net.toLocaleString();
            document.getElementById('ag-gross-out').textContent = '$' + gross.toLocaleString();
            document.getElementById('ag-ltv-out').textContent = '$' + ltv.toLocaleString();
            document.getElementById('ag-annual-out').textContent = '$' + (net * 12).toLocaleString();
            document.getElementById('ag-margin-out').textContent = marginPct + '% Net';
            document.getElementById('ag-bar-net').style.width = marginPct + '%';
            document.getElementById('ag-bar-cogs').style.width = cogsPct + '%';
        }

        function calcMedia() {
            const views = +document.getElementById('md-views').value;
            const rpm = +document.getElementById('md-rpm').value;
            const conv = +document.getElementById('md-conv').value;
            const payout = +document.getElementById('md-payout').value;

            document.getElementById('md-views-out').textContent = views.toLocaleString();
            document.getElementById('md-rpm-out').textContent = rpm;
            document.getElementById('md-conv-out').textContent = conv.toFixed(2);
            document.getElementById('md-payout-out').textContent = payout;

            const adsRev = Math.round((views / 1000) * rpm);
            const affRev = Math.round(views * (conv / 100) * payout);
            const total = adsRev + affRev;
            const adsPct = total > 0 ? Math.round((adsRev / total) * 100) : 0;
            const affPct = 100 - adsPct;

            document.getElementById('md-total-out').textContent = '$' + total.toLocaleString();
            document.getElementById('md-ads-out').textContent = '$' + adsRev.toLocaleString();
            document.getElementById('md-aff-out').textContent = '$' + affRev.toLocaleString();
            document.getElementById('md-val-out').textContent = '$' + (total * 28).toLocaleString();
            document.getElementById('md-split-out').textContent = `${adsPct}% / ${affPct}%`;
            document.getElementById('md-bar-ads').style.width = adsPct + '%';
            document.getElementById('md-bar-aff').style.width = affPct + '%';
        }

        function calcDigital() {
            const visitors = +document.getElementById('dg-visitors').value;
            const cr = +document.getElementById('dg-cr').value;
            const aov = +document.getElementById('dg-aov').value;
            const cac = +document.getElementById('dg-cac').value;

            document.getElementById('dg-visitors-out').textContent = visitors.toLocaleString();
            document.getElementById('dg-cr-out').textContent = cr.toFixed(1);
            document.getElementById('dg-aov-out').textContent = aov;
            document.getElementById('dg-cac-out').textContent = cac;

            const units = Math.round(visitors * (cr / 100));
            const gross = units * aov;
            const feesAndAdSpend = Math.round((units * cac) + (gross * 0.05));
            const net = Math.max(0, gross - feesAndAdSpend);
            const ratio = cac > 0 ? (aov / cac).toFixed(1) + 'x' : 'Organic (∞)';
            const netPct = gross > 0 ? ((net / gross) * 100).toFixed(1) : 0;

            document.getElementById('dg-net-out').textContent = '$' + net.toLocaleString();
            document.getElementById('dg-units-out').textContent = units.toLocaleString() + ' orders';
            document.getElementById('dg-ratio-out').textContent = ratio;
            document.getElementById('dg-annual-out').textContent = '$' + (net * 12).toLocaleString();
            document.getElementById('dg-margin-out').textContent = netPct + '% Net';
            document.getElementById('dg-bar-net').style.width = netPct + '%';
            document.getElementById('dg-bar-cac').style.width = (100 - netPct) + '%';
        }

        function copyFinancialSummary(type) {
            let summary = '';
            if (type === 'agency') {
                summary = `HighIncomeAI.com Agency Model: ${document.getElementById('ag-clients-out').textContent} clients @ $${document.getElementById('ag-price-out').textContent}/mo = ${document.getElementById('ag-net-out').textContent}/mo Net Operating Income (${document.getElementById('ag-margin-out').textContent}).`;
            } else if (type === 'media') {
                summary = `HighIncomeAI.com Media Model: ${document.getElementById('md-views-out').textContent} monthly views @ $${document.getElementById('md-rpm-out').textContent} RPM = ${document.getElementById('md-total-out').textContent}/mo total cashflow (28x Valuation: ${document.getElementById('md-val-out').textContent}).`;
            } else {
                summary = `HighIncomeAI.com Digital Funnel Model: ${document.getElementById('dg-units-out').textContent}/mo @ $${document.getElementById('dg-aov-out').textContent} AOV = ${document.getElementById('dg-net-out').textContent}/mo Contribution Profit (LTV:CAC ${document.getElementById('dg-ratio-out').textContent}).`;
            }
            copyText(summary, 'Financial summary copied');
        }

        // =====================================================================
        // 7. VENTURE BRIEF & GTM GENERATOR
        // =====================================================================
        function generateVentureBrief() {
            const niche = document.getElementById('brief-niche').value;
            const budget = document.getElementById('brief-budget').value;
            const target = document.getElementById('brief-target').value;

            const roadmap = `VENTURE EXECUTION MEMO: ${niche.toUpperCase()}\n` +
                `Capital Allocation: ${budget} | 90-Day Target: ${target}\n\n` +
                `• Week 1 (Problem Validation & Demo Asset): Interview 5 operators in ${niche} to isolate a repetitive workflow costing 8+ hours/week. Build a single working AI prototype using Claude + Make.com.\n` +
                `• Week 2 (Pilot Proof & Pricing Lock): Onboard 2 design-partner clients at a 50% founder discount in exchange for quantified ROI metrics and a written case study.\n` +
                `• Week 3 (Targeted Outbound Engine): Compile 250 decision-makers in ${niche} and send 20 personalized audit emails daily backed by a 90-second Loom walkthrough.\n` +
                `• Week 4 (Retainer Standardization): Transition pilots onto recurring monthly retainers and document fulfillment SOPs to scale toward ${target}.`;

            const pricing = `TIER 1 — DIAGNOSTIC AUDIT ($395 One-Time)\n` +
                `• Full workflow bottleneck audit + custom AI prototype built on client data\n` +
                `• 100% credited toward Tier 2 implementation within 14 days\n\n` +
                `TIER 2 — CORE DEPLOYMENT ($1,250 / Month Retainer)\n` +
                `• Production AI agent/workflow integration + weekly prompt & accuracy tuning\n` +
                `• Dedicated Slack support + monthly ROI & hours-saved attribution scorecard\n\n` +
                `TIER 3 — MULTI-LOCATION ENTERPRISE ($2,800 / Month)\n` +
                `• Custom API webhooks, team training sessions, and priority SLA monitoring`;

            const pitch = `Subject: Quick workflow benchmark for [Company Name]\n\n` +
                `Hi [First Name],\n\n` +
                `We recently audited 15 teams in ${niche} and found an average of 11 hours/week lost to manual intake and follow-up.\n\n` +
                `We built a lightweight AI workflow specifically for ${niche} operators that automates this step with >95% accuracy—helping peer firms add ${target} in net capacity without new headcount.\n\n` +
                `I recorded a 90-second walkthrough showing how it runs on sample ${niche} data. Open to taking a look?`;

            document.getElementById('memo-roadmap').textContent = roadmap;
            document.getElementById('memo-pricing').textContent = pricing;
            document.getElementById('memo-pitch').textContent = pitch;
            showToast('Venture brief synthesized');
        }

        // =====================================================================
        // 8. TECH STACK DIRECTORY & ACQUISITION INQUIRY
        // =====================================================================
        function renderTechStack() {
            const filter = document.getElementById('stack-filter').value;
            const items = techStack.filter(t => filter === 'all' || t.layer === filter);

            document.getElementById('tech-stack-grid').innerHTML = items.map(t => `
                <div class="bg-white border border-slate-200 rounded-xl p-6 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <span class="px-2.5 py-0.5 rounded bg-slate-100 text-slate-700 text-[11px] font-semibold">${t.layer}</span>
                            <span class="font-mono-num text-xs font-semibold text-slate-900">${t.price}</span>
                        </div>
                        <h3 class="text-base font-bold text-slate-900">${t.name}</h3>
                        <p class="text-xs text-slate-600 mt-2 leading-relaxed">${t.useCase}</p>
                    </div>
                    <div class="mt-5 pt-4 border-t border-slate-100">
                        <a href="${t.url}" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-xs font-semibold text-brand-navy hover:text-brand-navyHover transition">
                            <span>Visit Official Documentation</span>
                            <i data-lucide="arrow-up-right" class="w-3.5 h-3.5"></i>
                        </a>
                    </div>
                </div>
            `).join('');
            lucide.createIcons();
        }

        function sendAcquisitionInquiry() {
            const name = document.getElementById('offer-name').value.trim() || 'Prospective Acquirer';
            const amount = document.getElementById('offer-amount').value.trim() || 'Requesting Asking Price';
            const message = document.getElementById('offer-message').value.trim() || 'Interested in acquiring HighIncomeAI.com and the complete web application.';

            const subject = encodeURIComponent(`Acquisition Inquiry: HighIncomeAI.com (${amount})`);
            const body = encodeURIComponent(`Hello,\n\nI would like to submit an acquisition inquiry for HighIncomeAI.com.\n\nBuyer / Organization: ${name}\nProposed Offer: ${amount}\nNotes: ${message}\n\nBest regards,\n${name}`);
            window.location.href = `mailto:zubitopman@gmail.com?subject=${subject}&body=${body}`;
        }

        // =====================================================================
        // 9. CLIPBOARD & TOAST HELPERS
        // =====================================================================
        function copyText(text, toastLabel) {
            const ta = document.createElement('textarea');
            ta.value = text;
            ta.style.position = 'fixed';
            ta.style.left = '-9999px';
            document.body.appendChild(ta);
            ta.select();
            try {
                document.execCommand('copy');
                showToast(toastLabel);
            } catch (err) {
                showToast('Copied');
            }
            document.body.removeChild(ta);
        }

        function copyEmail(email) {
            copyText(email, `Copied ${email}`);
        }

        function copyNodeText(nodeId) {
            const content = document.getElementById(nodeId).textContent;
            copyText(content, 'Copied to clipboard');
        }

        function showToast(msg) {
            const banner = document.getElementById('toast-banner');
            document.getElementById('toast-message').textContent = msg;
            banner.classList.remove('hidden');
            banner.classList.add('flex');
            clearTimeout(window._toastTimeout);
            window._toastTimeout = setTimeout(() => {
                banner.classList.add('hidden');
                banner.classList.remove('flex');
            }, 2600);
        }

        // =====================================================================
        // 10. INITIALIZATION
        // =====================================================================
        renderPlaybooks();
        calcAgency();
        calcMedia();
        calcDigital();
        generateVentureBrief();
        renderTechStack();

        const initialRoute = window.location.hash.replace('#', '');
        navigateTo(validRoutes.includes(initialRoute) ? initialRoute : 'home');
        lucide.createIcons();
    </script>
</body>
</html>
