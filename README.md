<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>WealthVault — Private UK Edition (v4.9)</title>
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="WealthVault">
    <meta name="theme-color" content="#0f1518">
    <!-- Custom Eye-Pleasing Sage & Slate Home Screen Icon -->
    <link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Cdefs%3E%3ClinearGradient id='bg' x1='0%25' y1='0%25' x2='100%25' y2='100%25'%3E%3Cstop offset='0%25' stop-color='%231b262c'/%3E%3Cstop offset='100%25' stop-color='%230f1518'/%3E%3C/linearGradient%3E%3ClinearGradient id='sage' x1='0%25' y1='0%25' x2='100%25' y2='100%25'%3E%3Cstop offset='0%25' stop-color='%236ee7b7'/%3E%3Cstop offset='100%25' stop-color='%2338bdf8'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='180' height='180' rx='40' fill='url(%23bg)'/%3E%3Crect x='46' y='46' width='88' height='88' rx='18' fill='none' stroke='url(%23sage)' stroke-width='9'/%3E%3Ccircle cx='90' cy='90' r='16' fill='none' stroke='url(%23sage)' stroke-width='8.5'/%3E%3Cpath d='M118 74v32' stroke='url(%23sage)' stroke-width='8.5' stroke-linecap='round'/%3E%3C/svg%3E">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@700;800&display=swap" rel="stylesheet">
    <style>
        body {
            background-color: #0f1518;
            background-image:
                radial-gradient(circle at 18% 0%, rgba(110, 231, 183, 0.08) 0%, transparent 48%),
                radial-gradient(circle at 85% 18%, rgba(56, 189, 248, 0.06) 0%, transparent 45%);
            color: #eef2f3;
            font-family: 'Inter', sans-serif;
            -webkit-tap-highlight-color: transparent;
            padding-bottom: calc(5.5rem + env(safe-area-inset-bottom));
        }
        .font-display {
            font-family: 'Plus Jakarta Sans', 'Inter', sans-serif;
        }
        .tabular-nums {
            font-variant-numeric: tabular-nums;
        }
        .app-card {
            background: linear-gradient(165deg, rgba(24, 33, 38, 0.92) 0%, rgba(17, 24, 28, 0.96) 100%);
            border: 1px solid rgba(203, 213, 225, 0.09);
            box-shadow: 0 12px 30px -10px rgba(0, 0, 0, 0.55), inset 0 1px 0 0 rgba(255, 255, 255, 0.05);
        }
        .hero-vault-card {
            background: linear-gradient(155deg, rgba(24, 42, 43, 0.95) 0%, rgba(18, 28, 33, 0.98) 58%, rgba(15, 22, 26, 0.99) 100%);
            border: 1px solid rgba(110, 231, 183, 0.25);
            box-shadow: 0 16px 36px -12px rgba(0, 0, 0, 0.65), inset 0 1px 0 0 rgba(167, 243, 208, 0.14);
        }
        .champagne-text {
            background: linear-gradient(135deg, #f8fafc 0%, #a7f3d0 55%, #6ee7b7 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .bottom-nav-glass {
            background: rgba(15, 21, 24, 0.94);
            backdrop-filter: blur(22px);
            -webkit-backdrop-filter: blur(22px);
            box-shadow: 0 -8px 28px rgba(0, 0, 0, 0.6);
        }
        input[type=range] {
            -webkit-appearance: none;
            background: transparent;
        }
        input[type=range]::-webkit-slider-thumb {
            -webkit-appearance: none;
            height: 18px;
            width: 18px;
            border-radius: 50%;
            background: linear-gradient(135deg, #a7f3d0, #34d399);
            border: 2px solid #0f1518;
            cursor: pointer;
            margin-top: -6px;
            box-shadow: 0 2px 10px rgba(52, 211, 153, 0.45);
        }
        input[type=range]::-webkit-slider-runnable-track {
            width: 100%;
            height: 6px;
            cursor: pointer;
            background: #1e2930;
            border-radius: 999px;
        }
        .privacy-blur {
            filter: blur(8px);
            user-select: none;
        }
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        .modal-close-btn {
            width: 2rem;
            height: 2rem;
            border-radius: 9999px;
            background: rgba(39, 39, 42, 0.9);
            border: 1px solid rgba(255, 255, 255, 0.12);
            color: #d4d4d8;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 1.15rem;
            line-height: 1;
            transition: all 0.15s ease;
            flex-shrink: 0;
        }
        .modal-close-btn:hover {
            background: rgba(244, 63, 94, 0.2);
            border-color: rgba(244, 63, 94, 0.4);
            color: #fda4af;
        }
    </style>
</head>
<body class="antialiased selection:bg-emerald-300 selection:text-slate-950">

    <!-- Optional 4-Digit PIN Lock Screen -->
    <div id="pin-lock-screen" class="fixed inset-0 z-[100] bg-[#0f1518] hidden flex-col items-center justify-center p-6">
        <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-[#1d2e32] to-[#121a1e] border border-emerald-300/30 flex items-center justify-center mb-5 shadow-lg shadow-emerald-500/10">
            <svg class="w-8 h-8 text-emerald-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0110 0v4"/></svg>
        </div>
        <h2 class="font-display font-bold text-xl text-white mb-1">WealthVault Private</h2>
        <p class="text-xs text-zinc-400 mb-6">Enter your 4-digit passcode</p>
        <div class="flex gap-3 mb-6" id="pin-dots">
            <span class="w-3.5 h-3.5 rounded-full border border-zinc-600"></span>
            <span class="w-3.5 h-3.5 rounded-full border border-zinc-600"></span>
            <span class="w-3.5 h-3.5 rounded-full border border-zinc-600"></span>
            <span class="w-3.5 h-3.5 rounded-full border border-zinc-600"></span>
        </div>
        <p id="pin-error" class="text-xs text-rose-400 h-4 mb-3"></p>
        <div class="grid grid-cols-3 gap-3 max-w-[240px] w-full">
            <button onclick="enterPinDigit('1')" class="h-14 rounded-2xl bg-zinc-900/90 border border-white/5 hover:bg-zinc-800 text-lg font-bold text-white active:scale-95 transition">1</button>
            <button onclick="enterPinDigit('2')" class="h-14 rounded-2xl bg-zinc-900/90 border border-white/5 hover:bg-zinc-800 text-lg font-bold text-white active:scale-95 transition">2</button>
            <button onclick="enterPinDigit('3')" class="h-14 rounded-2xl bg-zinc-900/90 border border-white/5 hover:bg-zinc-800 text-lg font-bold text-white active:scale-95 transition">3</button>
            <button onclick="enterPinDigit('4')" class="h-14 rounded-2xl bg-zinc-900/90 border border-white/5 hover:bg-zinc-800 text-lg font-bold text-white active:scale-95 transition">4</button>
            <button onclick="enterPinDigit('5')" class="h-14 rounded-2xl bg-zinc-900/90 border border-white/5 hover:bg-zinc-800 text-lg font-bold text-white active:scale-95 transition">5</button>
            <button onclick="enterPinDigit('6')" class="h-14 rounded-2xl bg-zinc-900/90 border border-white/5 hover:bg-zinc-800 text-lg font-bold text-white active:scale-95 transition">6</button>
            <button onclick="enterPinDigit('7')" class="h-14 rounded-2xl bg-zinc-900/90 border border-white/5 hover:bg-zinc-800 text-lg font-bold text-white active:scale-95 transition">7</button>
            <button onclick="enterPinDigit('8')" class="h-14 rounded-2xl bg-zinc-900/90 border border-white/5 hover:bg-zinc-800 text-lg font-bold text-white active:scale-95 transition">8</button>
            <button onclick="enterPinDigit('9')" class="h-14 rounded-2xl bg-zinc-900/90 border border-white/5 hover:bg-zinc-800 text-lg font-bold text-white active:scale-95 transition">9</button>
            <div></div>
            <button onclick="enterPinDigit('0')" class="h-14 rounded-2xl bg-zinc-900/90 border border-white/5 hover:bg-zinc-800 text-lg font-bold text-white active:scale-95 transition">0</button>
            <button onclick="clearPinDigit()" class="h-14 rounded-2xl bg-zinc-900/40 hover:bg-zinc-800 text-sm font-semibold text-zinc-400 active:scale-95 transition">Del</button>
        </div>
    </div>

    <!-- Top App Header -->
    <header class="sticky top-0 z-30 bg-[#0f1518]/90 backdrop-blur-xl border-b border-white/[0.06]">
        <div class="max-w-3xl mx-auto px-4 pt-3.5 pb-3">
            <!-- Brand & Live Cloud Status -->
            <div class="flex items-center justify-between gap-2 mb-3">
                <div class="flex items-center gap-3 min-w-0">
                    <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-[#203438] via-[#172328] to-[#11191d] border border-emerald-300/30 flex items-center justify-center shadow-lg shadow-emerald-500/10 shrink-0">
                        <svg class="w-6 h-6 text-emerald-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <rect x="4" y="4" width="16" height="16" rx="3.5"/>
                            <circle cx="12" cy="12" r="3"/>
                            <path d="M17 9v6" stroke-linecap="round"/>
                        </svg>
                    </div>
                    <div class="min-w-0">
                        <div class="flex items-center gap-2">
                            <span id="app-vault-title" class="font-display font-extrabold text-xl text-white tracking-tight truncate">WealthVault</span>
                            <span class="px-2.5 py-0.5 rounded-full text-[10px] font-bold uppercase tracking-wider bg-emerald-400/10 text-emerald-300 border border-emerald-300/25 shrink-0">
                                UK EDITION • v4.9
                            </span>
                        </div>
                        <div class="flex items-center gap-1.5 mt-0.5 truncate">
                            <span id="sync-dot" class="w-2 h-2 rounded-full bg-teal-300 animate-pulse shrink-0"></span>
                            <span id="sync-text" class="text-xs font-medium text-zinc-400 truncate">Connecting to WealthVault Cloud...</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Action Row -->
            <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-0.5">
                <button onclick="togglePrivacy()" id="privacy-btn" title="Hide / Show Balances" class="h-10 w-10 rounded-xl bg-zinc-900/90 hover:bg-zinc-800 border border-white/10 flex items-center justify-center text-emerald-300 shrink-0 active:scale-95 transition">
                    <svg id="eye-icon" class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <rect x="6" y="3" width="12" height="18" rx="2.5"/>
                        <path d="M11 17h2" stroke-linecap="round"/>
                    </svg>
                </button>
                <button onclick="openModal('sync-modal')" class="h-10 px-3.5 rounded-xl bg-zinc-900/90 hover:bg-zinc-800 border border-white/10 flex items-center gap-2 text-xs font-semibold text-zinc-200 shrink-0 active:scale-95 transition">
                    <svg class="w-3.5 h-3.5 text-teal-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/>
                        <path d="M8.59 13.51l6.83 3.98M15.41 6.51l-6.82 3.98"/>
                    </svg>
                    Vault &amp; Profile
                </button>
                <button onclick="openModal('checkin-modal')" title="Monthly Balance Check-In & Snapshot" class="h-10 w-10 rounded-xl bg-emerald-500/10 hover:bg-emerald-500/20 border border-emerald-400/25 flex items-center justify-center text-emerald-300 shrink-0 active:scale-95 transition">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path d="M23 19a2 2 0 01-2 2H3a2 2 0 01-2-2V8a2 2 0 012-2h4l2-3h6l2 3h4a2 2 0 012 2z"/>
                        <circle cx="12" cy="13" r="4"/>
                    </svg>
                </button>
                <button onclick="openModal('transfer-modal')" title="Transfer Between Accounts" class="h-10 w-10 rounded-xl bg-sky-500/10 hover:bg-sky-500/20 border border-sky-400/25 flex items-center justify-center text-sky-300 shrink-0 active:scale-95 transition">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path d="M7 16V4m0 0L3 8m4-4l4 4m6 0v12m0 0l4-4m-4 4l-4-4" stroke-linecap="round" stroke-linejoin="round"/>
                    </svg>
                </button>
                <button onclick="openAccountModal()" class="h-10 px-4 rounded-xl bg-gradient-to-r from-[#6ee7b7] to-[#34d399] hover:brightness-105 text-slate-950 text-xs font-extrabold flex items-center gap-1.5 shadow-lg shadow-emerald-500/15 shrink-0 ml-auto active:scale-95 transition">
                    <span class="text-base leading-none">+</span> Add Account
                </button>
            </div>
        </div>
    </header>

    <!-- Main Content Container -->
    <main class="max-w-3xl mx-auto px-4 pt-4 space-y-4">

        <!-- ==================== TAB 1: OVERVIEW ==================== -->
        <section id="view-overview" class="space-y-4">

            <!-- Clean-Slate Welcome Banner (Shown automatically when vault is £0 / new user) -->
            <div id="welcome-setup-banner" class="hidden hero-vault-card rounded-3xl p-5 space-y-3">
                <div class="flex items-start justify-between gap-2">
                    <div>
                        <span class="px-2 py-0.5 rounded-md bg-emerald-400/15 text-[10px] font-extrabold uppercase tracking-wider text-emerald-300">NEW PRIVATE VAULT</span>
                        <h2 class="font-display font-extrabold text-lg text-white mt-1">Welcome to Your Personal WealthVault</h2>
                        <p class="text-xs text-zinc-300 mt-1 leading-relaxed">Your vault starts completely blank and private. Add your accounts, pay schedule, and goals below—every tip and projection adapts automatically to your numbers.</p>
                    </div>
                </div>
                <div class="flex flex-wrap gap-2 pt-1">
                    <button type="button" onclick="openAccountModal()" class="px-3.5 py-2 rounded-xl bg-emerald-300 text-xs font-extrabold text-slate-950">+ Add First Account</button>
                    <button type="button" onclick="switchTab('bills')" class="px-3.5 py-2 rounded-xl bg-zinc-900 border border-white/10 text-xs font-bold text-zinc-200">Set Pay &amp; Bills</button>
                    <button type="button" onclick="openModal('sync-modal')" class="px-3.5 py-2 rounded-xl bg-zinc-900 border border-white/10 text-xs font-semibold text-teal-300">Vault ID &amp; Backup</button>
                </div>
            </div>

            <!-- Daily Wealth Pulse Strip -->
            <div class="app-card rounded-2xl px-4 py-3 flex items-start justify-between gap-3">
                <div class="flex items-start gap-2.5 min-w-0">
                    <span class="w-7 h-7 rounded-xl bg-emerald-400/10 border border-emerald-300/25 flex items-center justify-center text-emerald-300 shrink-0 mt-0.5">
                        <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path d="M12 3v3m0 12v3M3 12h3m12 0h3m-3.6-6.4l-2.1 2.1m-6.6 6.6l-2.1 2.1m0-10.8l2.1 2.1m6.6 6.6l2.1 2.1" stroke-linecap="round"/></svg>
                    </span>
                    <p id="wealth-pulse-text" class="text-xs text-zinc-300 leading-relaxed">Calculating your daily UK wealth pulse...</p>
                </div>
                <button onclick="openModal('custom-card-modal')" class="text-[11px] font-semibold text-emerald-300 hover:text-emerald-200 shrink-0 mt-0.5">+ Card</button>
            </div>

            <!-- Card 1: TOTAL NET WORTH (Sage Obsidian Hero Card) -->
            <div class="hero-vault-card rounded-3xl p-5 relative overflow-hidden">
                <div class="flex items-start justify-between gap-3">
                    <div>
                        <div class="flex items-center gap-2">
                            <p class="text-[11px] font-bold uppercase tracking-[0.16em] text-emerald-300/85">TOTAL NET WORTH</p>
                            <button type="button" onclick="openExplainModal('networth')" class="px-2 py-0.5 rounded-full bg-white/[0.07] hover:bg-emerald-400/20 text-[10px] font-bold text-emerald-200 transition">? How</button>
                        </div>
                        <h1 id="kpi-networth" class="font-display font-extrabold text-4xl sm:text-5xl champagne-text tracking-tight tabular-nums mt-1.5 sensitive">£0.00</h1>
                        <p class="text-xs text-zinc-400 mt-1.5">
                            Liquid today: <span id="kpi-liquid-networth" class="text-zinc-200 font-semibold tabular-nums sensitive">£0.00</span>
                            <span id="kpi-networth-hours-wrap"><span class="mx-1.5 text-zinc-600">&bull;</span><span id="kpi-networth-hours" class="text-teal-300 font-medium">0 hrs</span></span>
                        </p>
                    </div>
                    <div class="w-12 h-12 rounded-2xl bg-emerald-400/10 border border-emerald-300/25 flex items-center justify-center text-emerald-300 shrink-0">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
                            <path d="M12 3v18M3 7h18M6 7l-3 6h6l-3-6zm12 0l-3 6h6l-3-6z" stroke-linecap="round" stroke-linejoin="round"/>
                        </svg>
                    </div>
                </div>
                <!-- Next Milestone Bar -->
                <div class="mt-4 pt-3.5 border-t border-white/[0.07]">
                    <div class="flex items-center justify-between text-xs mb-1.5">
                        <span class="text-zinc-400">Next Milestone: <strong id="milestone-target-label" class="text-zinc-200">£5,000.00</strong></span>
                        <span id="milestone-pct-label" class="font-bold text-emerald-300">0%</span>
                    </div>
                    <div class="w-full h-2 rounded-full bg-zinc-900 overflow-hidden">
                        <div id="milestone-bar" class="h-full rounded-full bg-gradient-to-r from-[#2dd4bf] via-[#6ee7b7] to-[#a7f3d0] transition-all duration-500" style="width: 0%"></div>
                    </div>
                </div>
            </div>

            <!-- Granular Cash & Savings Cards -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <!-- Card 2A: CURRENT CASH -->
                <div class="app-card rounded-3xl p-5 flex items-center justify-between gap-3">
                    <div>
                        <p class="text-[11px] font-bold uppercase tracking-[0.14em] text-zinc-400">CURRENT CASH</p>
                        <p id="kpi-current-cash" class="font-display font-extrabold text-3xl text-sky-300 tracking-tight tabular-nums mt-1.5 sensitive">£0.00</p>
                        <p class="text-xs text-zinc-400 mt-1.5">Everyday current accounts</p>
                    </div>
                    <div class="w-12 h-12 rounded-2xl bg-sky-400/10 border border-sky-400/20 flex items-center justify-center text-sky-300 shrink-0">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
                            <rect x="2" y="6" width="20" height="12" rx="2.5"/>
                            <circle cx="12" cy="12" r="2.5"/>
                        </svg>
                    </div>
                </div>

                <!-- Card 2B: SAVINGS ACCOUNTS -->
                <div class="app-card rounded-3xl p-5 flex items-center justify-between gap-3">
                    <div>
                        <div class="flex items-center gap-1.5">
                            <p class="text-[11px] font-bold uppercase tracking-[0.14em] text-zinc-400">SAVINGS ACCOUNTS</p>
                            <button type="button" onclick="openExplainModal('emergency')" class="px-1.5 py-0.5 rounded-full bg-white/[0.06] hover:bg-emerald-400/20 text-[10px] font-bold text-emerald-300">?</button>
                        </div>
                        <p id="kpi-savings" class="font-display font-extrabold text-3xl text-emerald-300 tracking-tight tabular-nums mt-1.5 sensitive">£0.00</p>
                        <p class="text-xs text-zinc-400 mt-1.5">
                            Regular Savers
                            <span class="mx-1 text-zinc-600">&bull;</span>
                            <span id="kpi-runway" class="text-emerald-300 font-semibold">0.0 mos runway</span>
                        </p>
                    </div>
                    <div class="w-12 h-12 rounded-2xl bg-emerald-400/10 border border-emerald-400/20 flex items-center justify-center text-emerald-300 shrink-0">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
                            <path d="M19 11V9a4 4 0 00-4-4H9a4 4 0 00-4 4v2m14 0a2 2 0 012 2v2a2 2 0 01-2 2h-1l-1 3H7l-1-3H5a2 2 0 01-2-2v-2a2 2 0 012-2m14 0H5" stroke-linecap="round" stroke-linejoin="round"/>
                        </svg>
                    </div>
                </div>
            </div>

            <!-- Card 3: LIFETIME ISA (Auto-hides if £0) -->
            <div id="card-lisa" class="app-card rounded-3xl p-5 flex items-center justify-between gap-3">
                <div>
                    <div class="flex items-center gap-2">
                        <p class="text-[11px] font-bold uppercase tracking-[0.14em] text-zinc-400">LIFETIME ISA</p>
                        <button type="button" onclick="openExplainModal('isa')" class="px-2 py-0.5 rounded-full bg-amber-400/10 hover:bg-amber-400/20 text-[10px] font-bold text-amber-300">? Rules</button>
                    </div>
                    <p id="kpi-lisa" class="font-display font-extrabold text-3xl sm:text-4xl text-amber-300 tracking-tight tabular-nums mt-1.5 sensitive">£0.00</p>
                    <p class="text-xs text-zinc-400 mt-1.5">Total pot (incl. prior tax years &amp; 25% Gov bonus)</p>
                </div>
                <div class="w-12 h-12 rounded-2xl bg-amber-400/10 border border-amber-300/25 flex items-center justify-center text-amber-300 shrink-0">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
                        <path d="M3 10.5L12 3l9 7.5V20a1 1 0 01-1 1h-5v-6H9v6H4a1 1 0 01-1-1v-9.5z" stroke-linecap="round" stroke-linejoin="round"/>
                    </svg>
                </div>
            </div>

            <!-- Investments & Credit Cards -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <!-- Card 4: INVESTMENTS -->
                <div class="app-card rounded-3xl p-5 flex items-center justify-between gap-3">
                    <div>
                        <p class="text-[11px] font-bold uppercase tracking-[0.14em] text-zinc-400">INVESTMENTS &amp; ISAS</p>
                        <p id="kpi-invest" class="font-display font-extrabold text-3xl text-zinc-100 tracking-tight tabular-nums mt-1.5 sensitive">£0.00</p>
                        <p class="text-xs text-zinc-400 mt-1.5">Stocks &amp; Shares ISA</p>
                    </div>
                    <div class="w-12 h-12 rounded-2xl bg-white/[0.06] border border-white/10 flex items-center justify-center text-zinc-200 shrink-0">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
                            <path d="M3 17l6-6 4 4 8-8M17 7h4v4" stroke-linecap="round" stroke-linejoin="round"/>
                        </svg>
                    </div>
                </div>

                <!-- Card 5: CREDIT CARDS -->
                <div class="app-card rounded-3xl p-5 flex items-center justify-between gap-3">
                    <div>
                        <p class="text-[11px] font-bold uppercase tracking-[0.14em] text-zinc-400">CREDIT CARDS</p>
                        <p id="kpi-debt" class="font-display font-extrabold text-3xl text-rose-400 tracking-tight tabular-nums mt-1.5 sensitive">£0.00</p>
                        <p class="text-xs text-zinc-400 mt-1.5">Statement balances &amp; 0% BT</p>
                    </div>
                    <div class="w-12 h-12 rounded-2xl bg-rose-500/10 border border-rose-400/20 flex items-center justify-center text-rose-400 shrink-0">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
                            <rect x="2" y="5" width="20" height="14" rx="2.5"/>
                            <path d="M2 10h20" stroke-linecap="round"/>
                        </svg>
                    </div>
                </div>
            </div>

            <!-- User-Added Custom Top Cards -->
            <div id="custom-cards-container" class="space-y-4"></div>

            <!-- UK Tax-Year ISA Allowance Tracker (6 April – 5 April) -->
            <div class="app-card rounded-3xl p-5">
                <div class="flex items-center justify-between mb-3">
                    <div>
                        <span class="text-[10px] font-bold uppercase tracking-widest text-teal-300">HMRC TAX YEAR <span id="uk-tax-year-label">2026/27</span> ALLOWANCE</span>
                        <h3 class="font-display font-bold text-base text-white mt-0.5">UK £20,000 ISA Allowance</h3>
                    </div>
                    <div class="flex items-center gap-1.5">
                        <button type="button" onclick="openExplainModal('isa')" class="px-2.5 py-1.5 rounded-xl bg-zinc-900 border border-white/10 text-xs font-bold text-zinc-300 hover:text-white">? Guide</button>
                        <button onclick="openModal('isa-modal')" class="px-3 py-1.5 rounded-xl bg-emerald-400/10 hover:bg-emerald-400/20 border border-emerald-300/25 text-xs font-semibold text-emerald-300">Edit / Log</button>
                    </div>
                </div>

                <!-- Overall £20k Bar -->
                <div class="mb-4">
                    <div class="flex justify-between text-xs mb-1.5">
                        <span class="text-zinc-400">This Tax Year Used: <strong id="isa-total-used" class="text-white tabular-nums sensitive">£0.00</strong> / £20,000</span>
                        <span id="isa-total-rem" class="font-bold text-emerald-300 tabular-nums sensitive">£20,000 left</span>
                    </div>
                    <div class="w-full h-2.5 rounded-full bg-zinc-900 overflow-hidden">
                        <div id="isa-total-bar" class="h-full rounded-full bg-gradient-to-r from-[#2dd4bf] to-[#6ee7b7] transition-all duration-500" style="width: 0%"></div>
                    </div>
                </div>

                <!-- LISA £4,000 Cap + 25% Bonus (Current Tax Year Only) -->
                <div class="p-3.5 rounded-2xl bg-zinc-900/70 border border-white/[0.06] space-y-2">
                    <div class="flex justify-between items-center text-xs">
                        <span class="font-semibold text-amber-300">LISA <span id="lisa-ty-inline">2026/27</span> Cap (£4,000 max)</span>
                        <span class="text-zinc-400"><strong id="lisa-used-label" class="text-white tabular-nums sensitive">£0.00</strong> / £4,000</span>
                    </div>
                    <div class="w-full h-2 rounded-full bg-zinc-800 overflow-hidden">
                        <div id="lisa-cap-bar" class="h-full rounded-full bg-amber-300 transition-all duration-500" style="width: 0%"></div>
                    </div>
                    <div class="flex flex-wrap items-center justify-between gap-2 text-[11px]">
                        <span class="text-emerald-300 font-semibold">25% Gov Bonus Left This Year: <span id="lisa-bonus-left" class="tabular-nums">£1,000.00</span></span>
                        <span id="lisa-prior-note" class="text-zinc-400">Prior years pot tracked separately</span>
                    </div>
                </div>
            </div>

            <!-- Charts Grid: Asset Allocation & Net Worth Trajectory -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <div class="app-card rounded-3xl p-5">
                    <h3 class="font-display font-bold text-sm text-white mb-3">Asset Breakdown</h3>
                    <div class="h-52 relative">
                        <canvas id="allocationChart"></canvas>
                    </div>
                </div>
                <div class="app-card rounded-3xl p-5">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="font-display font-bold text-sm text-white">Net Worth History</h3>
                        <button onclick="openModal('checkin-modal')" class="text-[11px] font-semibold text-emerald-300 hover:underline">+ Check-In</button>
                    </div>
                    <div class="h-52 relative">
                        <canvas id="historyChart"></canvas>
                    </div>
                </div>
            </div>

            <!-- Multi-Line Category Trajectory Chart -->
            <div class="app-card rounded-3xl p-5">
                <div class="flex items-center justify-between mb-1">
                    <h3 class="font-display font-bold text-base text-white">Cash, savings, investments and cards over time</h3>
                </div>
                <p class="text-xs text-zinc-400 mb-3">Month-by-month category trajectory</p>
                <div class="h-64 relative">
                    <canvas id="categoryHistoryChart"></canvas>
                </div>
            </div>

            <!-- Year Summary Table -->
            <div class="app-card rounded-3xl p-5">
                <div class="flex items-center justify-between mb-3">
                    <h3 class="font-display font-bold text-base text-white">Year summary</h3>
                    <span class="text-[11px] text-zinc-400">Annual Net Worth &amp; Outgoings</span>
                </div>
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="border-b border-white/10 text-[11px] uppercase tracking-wider text-zinc-400">
                                <th class="py-2 pr-3 font-semibold">Year</th>
                                <th class="py-2 px-3 font-semibold">Start</th>
                                <th class="py-2 px-3 font-semibold">End</th>
                                <th class="py-2 px-3 font-semibold">Change</th>
                                <th class="py-2 pl-3 font-semibold text-right">Out / mo</th>
                            </tr>
                        </thead>
                        <tbody id="year-summary-body" class="divide-y divide-white/[0.06] text-xs tabular-nums"></tbody>
                    </table>
                </div>
            </div>

            <!-- Tailored Smart UK Wealth Insights & Daily Live UK Market + Key Worker Feed -->
            <div class="app-card rounded-3xl p-5 space-y-4">
                <div class="flex items-center justify-between gap-2">
                    <div>
                        <h3 class="font-display font-bold text-sm text-white">Tailored UK Wealth Insights</h3>
                        <p id="insights-updated-label" class="text-[10px] text-zinc-400 mt-0.5">Personalised to your balances &amp; updated daily</p>
                    </div>
                    <button type="button" onclick="cycleWealthTip()" class="px-3 py-1.5 rounded-xl bg-emerald-400/10 hover:bg-emerald-400/20 border border-emerald-300/25 text-[11px] font-bold text-emerald-300 active:scale-95 transition">Next Tip &#8635;</button>
                </div>
                <!-- Featured Spotlight Tip (Tailored to user state) -->
                <div id="spotlight-tip-box" class="p-3.5 rounded-2xl bg-gradient-to-r from-emerald-500/10 via-teal-500/10 to-sky-500/10 border border-emerald-300/25"></div>
                <!-- Live Portfolio Diagnostics -->
                <div id="smart-insights-list" class="space-y-2.5"></div>

                <!-- Live Mid-Market FX (Wise Benchmark) & Instant GBP Converter -->
                <div class="pt-3 border-t border-white/[0.07] space-y-2.5">
                    <div class="flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2">
                            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
                            <span class="text-[11px] font-bold uppercase tracking-wider text-emerald-300">Live Mid-Market FX (Wise Rate)</span>
                        </div>
                        <div class="flex items-center gap-2">
                            <span id="live-fx-status" class="text-[10px] text-zinc-400">Mid-market interbank</span>
                            <button type="button" onclick="refreshDailyFeed(true)" title="Refresh live FX & UK news" class="text-[11px] font-semibold text-teal-300 hover:underline">&#8635;</button>
                        </div>
                    </div>

                    <!-- Multi-Currency Live Grid -->
                    <div id="live-fx-grid" class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-xs">
                        <div class="p-2.5 rounded-xl bg-zinc-900/75 border border-white/[0.05]">
                            <span class="text-zinc-400 text-[10px] block">GBP &rarr; USD</span>
                            <strong id="fx-USD" class="text-white tabular-nums text-xs">Loading...</strong>
                        </div>
                        <div class="p-2.5 rounded-xl bg-zinc-900/75 border border-white/[0.05]">
                            <span class="text-zinc-400 text-[10px] block">GBP &rarr; EUR</span>
                            <strong id="fx-EUR" class="text-white tabular-nums text-xs">Loading...</strong>
                        </div>
                        <div class="p-2.5 rounded-xl bg-zinc-900/75 border border-white/[0.05]">
                            <span class="text-zinc-400 text-[10px] block">GBP &rarr; PHP</span>
                            <strong id="fx-PHP" class="text-teal-300 tabular-nums text-xs">Loading...</strong>
                        </div>
                        <div class="p-2.5 rounded-xl bg-zinc-900/75 border border-white/[0.05]">
                            <span class="text-zinc-400 text-[10px] block">GBP &rarr; AED</span>
                            <strong id="fx-AED" class="text-sky-300 tabular-nums text-xs">Loading...</strong>
                        </div>
                    </div>

                    <!-- Quick Wise Mid-Market Converter -->
                    <div class="p-3 rounded-2xl bg-zinc-900/80 border border-white/[0.06] flex flex-wrap items-center justify-between gap-2">
                        <div class="flex items-center gap-2">
                            <span class="text-xs font-bold text-zinc-300">£</span>
                            <input type="number" id="fx-calc-gbp" value="100" min="0" step="10" oninput="updateFxConverter()" class="w-24 px-2.5 py-1.5 rounded-xl bg-zinc-950 border border-white/10 text-xs font-bold text-white tabular-nums">
                            <span class="text-xs text-zinc-400">GBP =</span>
                            <strong id="fx-calc-result" class="text-xs font-extrabold text-emerald-300 tabular-nums">...</strong>
                        </div>
                        <select id="fx-calc-currency" onchange="updateFxConverter()" class="px-2.5 py-1.5 rounded-xl bg-zinc-950 border border-white/10 text-xs font-bold text-white">
                            <option value="USD">USD ($)</option>
                            <option value="EUR">EUR (€)</option>
                            <option value="PHP">PHP (₱)</option>
                            <option value="AED">AED (د.إ)</option>
                            <option value="AUD">AUD (A$)</option>
                            <option value="CAD">CAD (C$)</option>
                            <option value="INR">INR (₹)</option>
                            <option value="JPY">JPY (¥)</option>
                        </select>
                    </div>
                </div>

                <!-- Daily Live UK News: Key Workers, Savers & Wealth Builders -->
                <div class="pt-3 border-t border-white/[0.07] space-y-2.5">
                    <div class="flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2">
                            <span class="w-2 h-2 rounded-full bg-sky-400"></span>
                            <span class="text-[11px] font-bold uppercase tracking-wider text-sky-300">Daily UK Savers, Key Workers &amp; Money Feed</span>
                        </div>
                        <span id="live-feed-status" class="text-[10px] text-zinc-400">Updating...</span>
                    </div>

                    <!-- News Topic Filter Pills -->
                    <div class="flex gap-1.5 overflow-x-auto no-scrollbar pb-0.5">
                        <button type="button" onclick="setNewsCategory('all')" id="news-cat-all" class="px-3 py-1 rounded-full text-[11px] font-bold bg-sky-400/20 text-sky-300 border border-sky-400/30 shrink-0">All Updates</button>
                        <button type="button" onclick="setNewsCategory('savers')" id="news-cat-savers" class="px-3 py-1 rounded-full text-[11px] font-semibold bg-zinc-900 text-zinc-400 border border-white/5 shrink-0">Savers &amp; Wealth</button>
                        <button type="button" onclick="setNewsCategory('keyworkers')" id="news-cat-keyworkers" class="px-3 py-1 rounded-full text-[11px] font-semibold bg-zinc-900 text-zinc-400 border border-white/5 shrink-0">Key Workers &amp; Pay</button>
                        <button type="button" onclick="setNewsCategory('markets')" id="news-cat-markets" class="px-3 py-1 rounded-full text-[11px] font-semibold bg-zinc-900 text-zinc-400 border border-white/5 shrink-0">UK Economy</button>
                    </div>

                    <!-- Headlines List -->
                    <div id="live-uk-headlines" class="space-y-2"></div>
                </div>
            </div>

        </section>

        <!-- ==================== TAB 2: ACCOUNTS & ISAs ==================== -->
        <section id="view-accounts" class="hidden space-y-4">
            <div class="flex items-center justify-between">
                <div>
                    <h2 class="font-display font-extrabold text-xl text-white">Accounts &amp; Cards</h2>
                    <p class="text-xs text-zinc-400">Edit balances inline or tap name for full details</p>
                </div>
                <div class="flex gap-2">
                    <button onclick="openModal('transfer-modal')" class="px-3 py-2 rounded-xl bg-sky-500/10 border border-sky-400/25 text-xs font-bold text-sky-300">⇄ Transfer</button>
                    <button onclick="openAccountModal()" class="px-3.5 py-2 rounded-xl bg-gradient-to-r from-[#6ee7b7] to-[#34d399] text-xs font-extrabold text-slate-950">+ Add</button>
                </div>
            </div>

            <!-- Category Filter Pills -->
            <div class="flex gap-2 overflow-x-auto no-scrollbar pb-1">
                <button onclick="setAccountFilter('all')" id="filter-all" class="px-3.5 py-1.5 rounded-full text-xs font-bold bg-emerald-300 text-slate-950 shrink-0">All</button>
                <button onclick="setAccountFilter('Current Cash')" id="filter-current" class="px-3.5 py-1.5 rounded-full text-xs font-semibold bg-zinc-900 text-zinc-300 border border-white/5 shrink-0">Current Cash</button>
                <button onclick="setAccountFilter('Savings')" id="filter-savings" class="px-3.5 py-1.5 rounded-full text-xs font-semibold bg-zinc-900 text-zinc-300 border border-white/5 shrink-0">Savings</button>
                <button onclick="setAccountFilter('Lifetime ISA')" id="filter-lisa" class="px-3.5 py-1.5 rounded-full text-xs font-semibold bg-zinc-900 text-zinc-300 border border-white/5 shrink-0">Lifetime ISA</button>
                <button onclick="setAccountFilter('Investments')" id="filter-invest" class="px-3.5 py-1.5 rounded-full text-xs font-semibold bg-zinc-900 text-zinc-300 border border-white/5 shrink-0">Investments</button>
                <button onclick="setAccountFilter('Credit Card / Debt')" id="filter-debt" class="px-3.5 py-1.5 rounded-full text-xs font-semibold bg-zinc-900 text-zinc-300 border border-white/5 shrink-0">Credit Cards</button>
            </div>

            <div id="accounts-list" class="space-y-3"></div>
        </section>

        <!-- ==================== TAB 3: GOALS ==================== -->
        <section id="view-goals" class="hidden space-y-4">
            <div class="flex items-center justify-between gap-2">
                <div>
                    <h2 class="font-display font-extrabold text-xl text-white">Savings Goals</h2>
                    <p class="text-xs text-zinc-400">Pick exact bank pots + optional manual extra (£)</p>
                </div>
                <div class="flex items-center gap-2">
                    <button type="button" onclick="openExplainModal('emergency')" class="px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-xs font-bold text-teal-300">? How Much Needed</button>
                    <button onclick="openGoalModal()" class="px-3.5 py-2 rounded-xl bg-gradient-to-r from-[#6ee7b7] to-[#34d399] text-xs font-extrabold text-slate-950">+ New Goal</button>
                </div>
            </div>

            <div id="goals-list" class="space-y-3.5"></div>
        </section>

        <!-- ==================== TAB 4: PAYDAY & BILLS ==================== -->
        <section id="view-bills" class="hidden space-y-4">

            <!-- Safe-To-Spend & Payday Countdown Card -->
            <div class="hero-vault-card rounded-3xl p-5">
                <div class="flex items-start justify-between gap-3 mb-4">
                    <div>
                        <div class="flex items-center gap-2">
                            <p class="text-[11px] font-bold uppercase tracking-widest text-emerald-300">SAFE-TO-SPEND BEFORE PAYDAY</p>
                            <button type="button" onclick="openExplainModal('safetospend')" class="px-2 py-0.5 rounded-full bg-white/[0.07] hover:bg-emerald-400/20 text-[10px] font-bold text-emerald-200">? How</button>
                        </div>
                        <h2 id="bill-safe-to-spend" class="font-display font-extrabold text-3xl sm:text-4xl text-white tabular-nums mt-1 sensitive">£0.00</h2>
                        <p id="bill-safe-hours" class="text-xs text-zinc-400 mt-1">Current account cash minus unpaid bills &amp; quick spends</p>
                    </div>
                    <div class="text-right shrink-0">
                        <span class="px-2.5 py-1 rounded-xl bg-teal-400/10 border border-teal-300/30 text-[11px] font-bold text-teal-300" id="payday-countdown-badge">Next Payday</span>
                        <p id="next-payday-date-label" class="text-[11px] text-zinc-400 mt-1.5"></p>
                    </div>
                </div>

                <div class="grid grid-cols-3 gap-2.5 pt-3.5 border-t border-white/[0.07] text-center">
                    <div class="p-2.5 rounded-2xl bg-zinc-900/80">
                        <p class="text-[10px] uppercase text-zinc-400">Bills Left / Total</p>
                        <p id="bill-total-expenses" class="font-bold text-sm text-rose-400 tabular-nums mt-0.5 sensitive">£0.00</p>
                    </div>
                    <div class="p-2.5 rounded-2xl bg-zinc-900/80">
                        <p class="text-[10px] uppercase text-zinc-400">Auto-Savings</p>
                        <p id="bill-total-transfers" class="font-bold text-sm text-sky-300 tabular-nums mt-0.5 sensitive">£0.00</p>
                    </div>
                    <div class="p-2.5 rounded-2xl bg-zinc-900/80">
                        <p class="text-[10px] uppercase text-zinc-400">Savings Rate</p>
                        <p id="bill-savings-rate" class="font-bold text-sm text-emerald-300 tabular-nums mt-0.5">0%</p>
                    </div>
                </div>
            </div>

            <!-- Modular Base Pay, Shift / Contract Pattern & Payday Schedule -->
            <div class="app-card rounded-3xl p-5 space-y-3.5">
                <div class="flex items-center justify-between">
                    <div>
                        <h3 class="font-display font-bold text-sm text-white">Pay, Work Pattern &amp; Payday</h3>
                        <p class="text-[11px] text-zinc-400">Flexible for shift rotations, weekly hours, contractual or salaried</p>
                    </div>
                    <span id="hourly-rate-badge" class="text-xs font-semibold text-emerald-300">£0.00/hr net</span>
                </div>

                <!-- Contract & Pay Basis Selector -->
                <div class="grid grid-cols-2 gap-2.5">
                    <div>
                        <label class="block text-[11px] text-zinc-400 mb-1">Employment / Pay Type</label>
                        <select id="input-contract-type" onchange="updatePaySettings()" class="w-full px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-xs font-bold text-white">
                            <option value="contracted_shift">Contracted Shift Worker</option>
                            <option value="non_contracted">Non-Contractual / Variable / Bank</option>
                            <option value="contracted_fixed">Contracted Fixed Hours</option>
                            <option value="salaried_no_hours">Salaried (No Hourly Tracking)</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-[11px] text-zinc-400 mb-1">Payday Schedule</label>
                        <select id="input-payday-mode" onchange="updatePaySettings()" class="w-full px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-xs font-bold text-white">
                            <option value="last_working_day">Last Working Day of Month</option>
                            <option value="specific_date">Specific Day of Month</option>
                            <option value="every_4_weeks">Every 4 Weeks (28-Day Cycle)</option>
                            <option value="weekly_friday">Weekly (Every Friday)</option>
                        </select>
                    </div>
                </div>

                <!-- Pay Amount & Hours Calculation Mode -->
                <div class="grid grid-cols-2 gap-2.5">
                    <div>
                        <label id="base-pay-label" class="block text-[11px] text-zinc-400 mb-1">Monthly Take-Home (£)</label>
                        <input type="number" step="0.01" id="input-base-pay" onchange="updatePaySettings()" class="w-full px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-white">
                    </div>
                    <div id="hours-mode-col">
                        <label class="block text-[11px] text-zinc-400 mb-1">Hours Calculator Mode</label>
                        <select id="input-hours-mode" onchange="updatePaySettings()" class="w-full px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-xs font-bold text-white">
                            <option value="shift_roster">Rolling Roster (Days On / Off)</option>
                            <option value="weekly_shifts">Shifts Per Week &times; Length</option>
                            <option value="weekly_hours">Contracted Weekly Hours</option>
                            <option value="fixed">Fixed Monthly Hours</option>
                        </select>
                    </div>
                </div>

                <!-- Mode A: Rolling Shift Roster (e.g. 6 On / 3 Off, 4 On / 4 Off) -->
                <div id="shift-roster-row" class="p-3.5 rounded-2xl bg-zinc-900/80 border border-white/[0.06] space-y-2.5">
                    <div class="grid grid-cols-3 gap-2">
                        <div>
                            <label class="block text-[10px] text-zinc-400 mb-1">Days On</label>
                            <input type="number" min="1" max="30" id="input-shift-on" onchange="updatePaySettings()" class="w-full px-2.5 py-1.5 rounded-lg bg-zinc-950 border border-white/10 text-xs font-bold text-white">
                        </div>
                        <div>
                            <label class="block text-[10px] text-zinc-400 mb-1">Days Off</label>
                            <input type="number" min="0" max="30" id="input-shift-off" onchange="updatePaySettings()" class="w-full px-2.5 py-1.5 rounded-lg bg-zinc-950 border border-white/10 text-xs font-bold text-white">
                        </div>
                        <div>
                            <label class="block text-[10px] text-zinc-400 mb-1">Shift Hrs</label>
                            <input type="number" step="0.5" min="1" max="24" id="input-shift-len" onchange="updatePaySettings()" class="w-full px-2.5 py-1.5 rounded-lg bg-zinc-950 border border-white/10 text-xs font-bold text-white">
                        </div>
                    </div>
                    <div class="flex flex-wrap items-center justify-between gap-2 text-[11px]">
                        <span id="shift-calc-summary" class="text-teal-300 font-medium">6 on / 3 off ≈ 20.3 shifts (162.3 hrs/mo)</span>
                        <span id="total-monthly-hours-pill" class="px-2 py-0.5 rounded-md bg-emerald-400/10 text-emerald-300 font-bold">Total: 162.3 hrs/mo</span>
                    </div>
                </div>

                <!-- Mode B: Shifts Per Week x Shift Length -->
                <div id="weekly-shifts-row" class="hidden p-3.5 rounded-2xl bg-zinc-900/80 border border-white/[0.06] space-y-2">
                    <div class="grid grid-cols-2 gap-2.5">
                        <div>
                            <label class="block text-[10px] text-zinc-400 mb-1">Shifts Per Week</label>
                            <input type="number" step="0.5" min="1" max="7" id="input-shifts-per-week" onchange="updatePaySettings()" class="w-full px-2.5 py-1.5 rounded-lg bg-zinc-950 border border-white/10 text-xs font-bold text-white">
                        </div>
                        <div>
                            <label class="block text-[10px] text-zinc-400 mb-1">Hours Per Shift</label>
                            <input type="number" step="0.5" min="1" max="24" id="input-weekly-shift-len" onchange="updatePaySettings()" class="w-full px-2.5 py-1.5 rounded-lg bg-zinc-950 border border-white/10 text-xs font-bold text-white">
                        </div>
                    </div>
                    <p id="weekly-shifts-summary" class="text-[11px] text-teal-300 font-medium">4 shifts/wk &times; 10h ≈ 173.3 hrs/mo</p>
                </div>

                <!-- Mode C: Contracted Weekly Hours -->
                <div id="weekly-hours-row" class="hidden">
                    <label class="block text-[11px] text-zinc-400 mb-1">Contracted Hours Per Week (e.g. 37.5 or 40)</label>
                    <input type="number" step="0.5" id="input-weekly-hours" onchange="updatePaySettings()" class="w-full px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-white">
                </div>

                <!-- Mode D: Fixed Monthly Hours -->
                <div id="fixed-hours-row" class="hidden">
                    <label class="block text-[11px] text-zinc-400 mb-1">Fixed Monthly Hours</label>
                    <input type="number" step="0.5" id="input-monthly-hours" onchange="updatePaySettings()" class="w-full px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-white">
                </div>

                <!-- Non-Contractual / Variable Month Override -->
                <div id="variable-hours-row" class="hidden p-3 rounded-2xl bg-teal-400/5 border border-teal-300/20">
                    <label class="block text-[11px] text-teal-300 font-semibold mb-1">Actual Hours Worked This Month (Optional Override)</label>
                    <input type="number" step="0.5" min="0" id="input-actual-month-hours" onchange="updatePaySettings()" placeholder="Leave 0 to use pattern average" class="w-full px-3 py-2 rounded-xl bg-zinc-950 border border-white/10 text-xs font-bold text-white">
                </div>

                <!-- Specific Payday Date (if selected) -->
                <div id="specific-payday-row" class="hidden">
                    <label class="block text-[11px] text-zinc-400 mb-1">Specific Payday Date (1–31)</label>
                    <input type="number" min="1" max="31" id="input-payday-day" onchange="updatePaySettings()" class="w-full px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-white">
                </div>
            </div>

            <!-- 4-Way Monthly Payday Allocation Plan (Bills / Cash Savings / Investments / Free Spend + UK Tips) -->
            <div class="app-card rounded-3xl p-5 space-y-3.5">
                <div class="flex items-center justify-between gap-2">
                    <div>
                        <h3 class="font-display font-bold text-sm text-white">Monthly Payday Allocation Plan</h3>
                        <p id="alloc-base-subtitle" class="text-[11px] text-zinc-400 mt-0.5">How your take-home pay is allocated</p>
                    </div>
                    <div class="flex items-center gap-1.5">
                        <button type="button" onclick="openExplainModal('allocation')" class="px-2 py-1 rounded-xl bg-zinc-900 border border-white/10 text-[11px] font-bold text-zinc-300 hover:text-white">? Targets</button>
                        <span id="alloc-health-badge" class="px-2.5 py-1 rounded-xl bg-emerald-400/10 border border-emerald-300/25 text-[11px] font-bold text-emerald-300">Balanced</span>
                    </div>
                </div>

                <!-- 4-Segment Stacked Allocation Progress Bar -->
                <div class="w-full h-3 rounded-full bg-zinc-900 overflow-hidden flex gap-0.5">
                    <div id="alloc-bar-bills" class="h-full bg-rose-400 transition-all duration-500" style="width: 45%"></div>
                    <div id="alloc-bar-savings" class="h-full bg-emerald-400 transition-all duration-500" style="width: 15%"></div>
                    <div id="alloc-bar-invest" class="h-full bg-amber-300 transition-all duration-500" style="width: 15%"></div>
                    <div id="alloc-bar-free" class="h-full bg-sky-400 transition-all duration-500" style="width: 25%"></div>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                    <div class="p-2.5 rounded-2xl bg-zinc-900/80 border border-white/[0.05]">
                        <div class="flex items-center justify-between text-[10px] uppercase font-bold text-rose-400">
                            <span>Bills</span>
                            <span id="alloc-pct-bills">0%</span>
                        </div>
                        <p id="alloc-amt-bills" class="font-display font-extrabold text-sm text-white tabular-nums mt-1 sensitive">£0.00</p>
                    </div>
                    <div class="p-2.5 rounded-2xl bg-emerald-500/10 border border-emerald-400/20">
                        <div class="flex items-center justify-between text-[10px] uppercase font-bold text-emerald-300">
                            <span>Savings</span>
                            <span id="alloc-pct-savings">0%</span>
                        </div>
                        <p id="alloc-amt-savings" class="font-display font-extrabold text-sm text-white tabular-nums mt-1 sensitive">£0.00</p>
                    </div>
                    <div class="p-2.5 rounded-2xl bg-amber-500/10 border border-amber-400/20">
                        <div class="flex items-center justify-between text-[10px] uppercase font-bold text-amber-300">
                            <span>Investments</span>
                            <span id="alloc-pct-invest">0%</span>
                        </div>
                        <p id="alloc-amt-invest" class="font-display font-extrabold text-sm text-white tabular-nums mt-1 sensitive">£0.00</p>
                    </div>
                    <div class="p-2.5 rounded-2xl bg-sky-500/10 border border-sky-400/20">
                        <div class="flex items-center justify-between text-[10px] uppercase font-bold text-sky-300">
                            <span>Free Spend</span>
                            <span id="alloc-pct-free">0%</span>
                        </div>
                        <p id="alloc-amt-free" class="font-display font-extrabold text-sm text-white tabular-nums mt-1 sensitive">£0.00</p>
                    </div>
                </div>

                <!-- Dynamic Allocation Coaching Tip -->
                <div id="alloc-coaching-tip" class="p-3 rounded-2xl bg-zinc-900/70 border border-white/[0.06] text-[11px] text-zinc-300 leading-relaxed"></div>
            </div>

            <!-- 60-Second Payday Morning Ritual Checklist -->
            <div class="app-card rounded-3xl p-5">
                <div class="flex items-center justify-between mb-3">
                    <div>
                        <h3 class="font-display font-bold text-sm text-white">60-Second Payday Ritual</h3>
                        <p class="text-[11px] text-zinc-400">Your monthly money admin checklist</p>
                    </div>
                    <button onclick="resetPaydayRitual()" class="text-xs font-semibold text-emerald-300 hover:underline">Reset Cycle</button>
                </div>
                <div id="payday-ritual-list" class="space-y-2"></div>
            </div>

            <!-- Scheduled Bills, Savings & Investment Auto-Transfers -->
            <div class="app-card rounded-3xl p-5">
                <div class="flex items-center justify-between mb-3">
                    <div>
                        <h3 class="font-display font-bold text-sm text-white">Monthly Bills, Savings &amp; Investments</h3>
                        <p class="text-[11px] text-zinc-400">Tick left circle as paid so Safe-to-Spend updates live</p>
                    </div>
                    <div class="flex items-center gap-2">
                        <button onclick="resetPaidBills()" class="px-2.5 py-1.5 rounded-xl bg-zinc-900 border border-white/10 text-[11px] font-semibold text-zinc-300 hover:text-white">Reset Paid</button>
                        <button onclick="openBillModal()" class="px-3 py-1.5 rounded-xl bg-gradient-to-r from-[#6ee7b7] to-[#34d399] text-xs font-extrabold text-slate-950">+ Add Item</button>
                    </div>
                </div>
                <div id="bills-list" class="space-y-2.5"></div>
            </div>

            <!-- Subtle Quick Spend Log -->
            <div class="app-card rounded-3xl p-5">
                <div class="flex items-center justify-between mb-3">
                    <div>
                        <h3 class="font-display font-bold text-sm text-white">Quick Spend Log (This Pay Cycle)</h3>
                        <p class="text-[11px] text-zinc-400">Quietly adjusts Safe-to-Spend &bull; Total: <strong id="quick-spend-total" class="text-zinc-200 tabular-nums sensitive">£0.00</strong></p>
                    </div>
                    <button onclick="clearQuickSpends()" class="text-xs font-semibold text-zinc-400 hover:text-white">Clear All</button>
                </div>
                <form onsubmit="addQuickSpend(event)" class="flex gap-2 mb-3">
                    <input type="text" id="qs-name" placeholder="e.g. Dinner, Train" required class="flex-1 px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-xs text-white">
                    <input type="number" step="0.01" id="qs-amount" placeholder="£" required class="w-24 px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-xs text-white">
                    <button type="submit" class="px-3.5 py-2 rounded-xl bg-zinc-800 hover:bg-zinc-700 border border-white/10 text-xs font-bold text-white">Log</button>
                </form>
                <div id="quick-spends-list" class="space-y-1.5"></div>
            </div>

            <!-- UK Tax-Year Payslip History (6 April – 5 April) -->
            <details class="app-card rounded-3xl p-5 group" open>
                <summary class="flex items-center justify-between cursor-pointer list-none">
                    <div>
                        <h3 class="font-display font-bold text-sm text-white">UK Tax-Year Payslip Log (<span id="payslip-ty-badge">2026/27</span>)</h3>
                        <p class="text-[11px] text-zinc-400">YTD Net (<span id="payslip-ty-label-sub">2026/27</span>): <strong id="payslip-ytd-net" class="text-emerald-300 tabular-nums sensitive">£0.00</strong> &bull; TY Avg: <strong id="payslip-ty-avg" class="text-white tabular-nums sensitive">£0.00/mo</strong></p>
                    </div>
                    <span class="text-xs font-semibold text-emerald-300 group-open:rotate-180 transition-transform">&#9662;</span>
                </summary>
                <div class="mt-4 pt-4 border-t border-white/[0.06] space-y-3">
                    <div class="grid grid-cols-3 gap-2 text-center">
                        <div class="p-2 rounded-xl bg-zinc-900/80">
                            <p class="text-[10px] uppercase text-zinc-400">TY YTD Net</p>
                            <p id="payslip-box-ytd-net" class="text-xs font-extrabold text-emerald-300 tabular-nums mt-0.5 sensitive">£0.00</p>
                        </div>
                        <div class="p-2 rounded-xl bg-zinc-900/80">
                            <p class="text-[10px] uppercase text-zinc-400">TY YTD Gross</p>
                            <p id="payslip-ytd-gross" class="text-xs font-bold text-zinc-200 tabular-nums mt-0.5 sensitive">£0.00</p>
                        </div>
                        <div class="p-2 rounded-xl bg-zinc-900/80">
                            <p class="text-[10px] uppercase text-zinc-400">All-Time Net</p>
                            <p id="payslip-alltime-net" class="text-xs font-bold text-sky-300 tabular-nums mt-0.5 sensitive">£0.00</p>
                        </div>
                    </div>
                    <form onsubmit="addPayslip(event)" class="grid grid-cols-3 gap-2">
                        <input type="month" id="ps-month" required class="px-2.5 py-2 rounded-xl bg-zinc-900 border border-white/10 text-xs text-white">
                        <input type="number" step="0.01" id="ps-gross" placeholder="Gross £" required class="px-2.5 py-2 rounded-xl bg-zinc-900 border border-white/10 text-xs text-white">
                        <div class="flex gap-1.5">
                            <input type="number" step="0.01" id="ps-net" placeholder="Net £" required class="w-full px-2.5 py-2 rounded-xl bg-zinc-900 border border-white/10 text-xs text-white">
                            <button type="submit" class="px-3 py-2 rounded-xl bg-emerald-300 text-xs font-extrabold text-slate-950 shrink-0">+</button>
                        </div>
                    </form>
                    <div id="payslips-list" class="space-y-1.5 max-h-56 overflow-y-auto"></div>
                </div>
            </details>

        </section>

        <!-- ==================== TAB 5: FORECAST & HOUSE BUYING POWER ==================== -->
        <section id="view-forecast" class="hidden space-y-4">

            <!-- Smarter 5-Year Wealth & Deposit Milestone Breakdown -->
            <div class="app-card rounded-3xl p-5 space-y-4">
                <div class="flex items-start justify-between gap-2">
                    <div>
                        <span id="forecast-mode-badge" class="text-[10px] font-bold uppercase tracking-widest text-emerald-300">WEALTH &amp; GOAL MILESTONES</span>
                        <h2 class="font-display font-extrabold text-lg text-white">5-Year Deposit &amp; Growth Breakdown</h2>
                    </div>
                    <div class="text-right">
                        <p class="text-[10px] uppercase text-zinc-400">Projected in 5 Yrs</p>
                        <p id="sandbox-5yr-total" class="font-display font-extrabold text-xl champagne-text tabular-nums sensitive">£0</p>
                    </div>
                </div>

                <!-- Mode Switcher: Real Pay vs What-If Sliders -->
                <div class="grid grid-cols-2 gap-2 p-1 rounded-2xl bg-zinc-950/90 border border-white/[0.06]">
                    <button type="button" onclick="setForecastMode('real')" id="fc-btn-real" class="py-2 px-3 rounded-xl text-xs font-extrabold bg-emerald-300 text-slate-950 transition">Real Monthly Pay</button>
                    <button type="button" onclick="setForecastMode('sandbox')" id="fc-btn-sandbox" class="py-2 px-3 rounded-xl text-xs font-semibold text-zinc-400 hover:text-white transition">What-If Sliders</button>
                </div>

                <!-- Real Monthly Cashflow Panel -->
                <div id="fc-real-panel" class="space-y-3 bg-zinc-900/70 p-3.5 rounded-2xl border border-white/[0.06]">
                    <div class="flex items-center justify-between gap-2">
                        <label class="text-xs text-zinc-300">Income Source</label>
                        <select id="fc-real-source" onchange="renderForecast()" class="px-2.5 py-1.5 rounded-xl bg-zinc-950 border border-white/10 text-xs font-bold text-white">
                            <option value="settings">Regular Base Take-Home</option>
                            <option value="payslips">UK Tax-Year Payslip Average</option>
                        </select>
                    </div>
                    <div class="grid grid-cols-3 gap-2 text-center">
                        <div class="p-2 rounded-xl bg-zinc-950/70">
                            <p class="text-[10px] uppercase text-zinc-400">Net In</p>
                            <p id="fc-real-in" class="text-xs font-bold text-emerald-300 tabular-nums mt-0.5 sensitive">£0/mo</p>
                        </div>
                        <div class="p-2 rounded-xl bg-zinc-950/70">
                            <p class="text-[10px] uppercase text-zinc-400">True Bills</p>
                            <p id="fc-real-bills" class="text-xs font-bold text-rose-400 tabular-nums mt-0.5 sensitive">-£0/mo</p>
                        </div>
                        <div class="p-2 rounded-xl bg-zinc-950/70">
                            <p class="text-[10px] uppercase text-zinc-400">Net Saved/Mo</p>
                            <p id="fc-real-net-save" class="text-xs font-extrabold text-teal-300 tabular-nums mt-0.5 sensitive">£0/mo</p>
                        </div>
                    </div>
                    <div>
                        <div class="flex justify-between text-xs mb-1">
                            <span class="text-zinc-300">Expected Annual Growth / Interest</span>
                            <strong id="fc-real-rate-label" class="text-sky-300 tabular-nums">5.0%</strong>
                        </div>
                        <input type="range" min="1" max="12" step="0.5" value="5" id="fc-real-rate-slider" oninput="renderForecast()" class="w-full">
                    </div>
                </div>

                <!-- Optional What-If Sliders Panel -->
                <div id="fc-sandbox-panel" class="hidden space-y-3 bg-zinc-900/70 p-3.5 rounded-2xl border border-white/[0.06]">
                    <div>
                        <div class="flex justify-between text-xs mb-1">
                            <span class="text-zinc-300">Monthly Savings &amp; Investment</span>
                            <strong id="sb-save-label" class="text-teal-300 tabular-nums">£650/mo</strong>
                        </div>
                        <input type="range" min="0" max="2500" step="50" value="650" id="sb-save-slider" oninput="renderForecast()" class="w-full">
                    </div>
                    <div>
                        <div class="flex justify-between text-xs mb-1">
                            <span class="text-zinc-300">Expected Annual Growth / Interest</span>
                            <strong id="sb-rate-label" class="text-sky-300 tabular-nums">6.0%</strong>
                        </div>
                        <input type="range" min="1" max="12" step="0.5" value="6" id="sb-rate-slider" oninput="renderForecast()" class="w-full">
                    </div>
                </div>

                <!-- 5-Year Wealth Composition Summary Pills -->
                <div class="grid grid-cols-3 gap-2 text-center">
                    <div class="p-2.5 rounded-2xl bg-zinc-900/80 border border-white/[0.05]">
                        <p class="text-[10px] uppercase text-zinc-400">Your Principal</p>
                        <p id="fc-comp-principal" class="text-xs font-extrabold text-emerald-300 tabular-nums mt-0.5 sensitive">£0</p>
                    </div>
                    <div class="p-2.5 rounded-2xl bg-zinc-900/80 border border-white/[0.05]">
                        <p class="text-[10px] uppercase text-zinc-400">+25% LISA Bonus</p>
                        <p id="fc-comp-bonus" class="text-xs font-extrabold text-amber-300 tabular-nums mt-0.5 sensitive">+£0</p>
                    </div>
                    <div class="p-2.5 rounded-2xl bg-zinc-900/80 border border-white/[0.05]">
                        <p class="text-[10px] uppercase text-zinc-400">+Compound Gain</p>
                        <p id="fc-comp-growth" class="text-xs font-extrabold text-sky-300 tabular-nums mt-0.5 sensitive">+£0</p>
                    </div>
                </div>

                <p id="sandbox-goal-eta" class="text-xs text-center font-semibold text-emerald-200 bg-emerald-400/10 border border-emerald-300/20 py-2 px-3 rounded-xl">Calculating timeline...</p>

                <!-- Stacked Bar + House Target Line Chart -->
                <div class="h-60 relative">
                    <canvas id="forecastChart"></canvas>
                </div>
            </div>

            <!-- Multi-Scenario Predictor & Milestone Horizon (5-Yr & 10-Yr) -->
            <div class="app-card rounded-3xl p-5 space-y-4">
                <div class="flex items-center justify-between">
                    <div>
                        <span class="text-[10px] font-bold uppercase tracking-widest text-sky-300">SCENARIO SIMULATOR</span>
                        <h3 class="font-display font-extrabold text-lg text-white">5-Year &amp; 10-Year Outcomes</h3>
                    </div>
                    <span class="text-[11px] text-zinc-400">Based on current surplus</span>
                </div>

                <!-- 3 Market / Savings Scenarios -->
                <div class="grid grid-cols-3 gap-2.5">
                    <div class="p-3 rounded-2xl bg-zinc-900/80 border border-white/[0.06]">
                        <p class="text-[10px] font-bold uppercase text-zinc-400">Cautious (3%)</p>
                        <p id="scen-cautious-5y" class="font-display font-extrabold text-sm text-white tabular-nums mt-1 sensitive">£0</p>
                        <p id="scen-cautious-10y" class="text-[10px] text-zinc-400 mt-0.5 tabular-nums sensitive">10y: £0</p>
                    </div>
                    <div class="p-3 rounded-2xl bg-emerald-500/10 border border-emerald-400/25">
                        <p class="text-[10px] font-bold uppercase text-emerald-300">Realistic (6%)</p>
                        <p id="scen-base-5y" class="font-display font-extrabold text-sm text-emerald-300 tabular-nums mt-1 sensitive">£0</p>
                        <p id="scen-base-10y" class="text-[10px] text-zinc-300 mt-0.5 tabular-nums sensitive">10y: £0</p>
                    </div>
                    <div class="p-3 rounded-2xl bg-amber-500/10 border border-amber-400/25">
                        <p class="text-[10px] font-bold uppercase text-amber-300">Boosted (+£200/m)</p>
                        <p id="scen-boost-5y" class="font-display font-extrabold text-sm text-amber-300 tabular-nums mt-1 sensitive">£0</p>
                        <p id="scen-boost-10y" class="text-[10px] text-zinc-300 mt-0.5 tabular-nums sensitive">10y: £0</p>
                    </div>
                </div>

                <!-- Freedom Runway & LISA Bonus Multiplier Insights -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                    <div class="p-3.5 rounded-2xl bg-zinc-900/70 border border-white/[0.06]">
                        <p class="text-[10px] font-bold uppercase tracking-wider text-teal-300">FUTURE FREEDOM RUNWAY (5 YRS)</p>
                        <p id="pred-freedom-runway" class="font-display font-extrabold text-base text-white mt-1">0.0 months of bills covered</p>
                        <p id="pred-passive-income" class="text-[11px] text-zinc-400 mt-0.5">Est. passive yield at 4.5%: £0/mo</p>
                    </div>
                    <div class="p-3.5 rounded-2xl bg-zinc-900/70 border border-white/[0.06]">
                        <p class="text-[10px] font-bold uppercase tracking-wider text-amber-300">MAX LISA BONUS IMPACT (5 YRS)</p>
                        <p id="pred-lisa-impact" class="font-display font-extrabold text-base text-white mt-1">+£0 free HMRC cash</p>
                        <p id="pred-debt-free-eta" class="text-[11px] text-zinc-400 mt-0.5">Card payoff trajectory</p>
                    </div>
                </div>
            </div>

            <!-- UK First-Time Buyer House Affordability Calculator -->
            <div class="app-card rounded-3xl p-5 space-y-4">
                <div class="flex items-center justify-between">
                    <div>
                        <span class="text-[10px] font-bold uppercase tracking-widest text-amber-300">UK FIRST-TIME BUYER</span>
                        <h3 class="font-display font-extrabold text-lg text-white">Joint House Buying Power Estimator</h3>
                    </div>
                    <button type="button" onclick="openExplainModal('house')" class="px-2.5 py-1.5 rounded-xl bg-zinc-900 border border-white/10 text-xs font-bold text-amber-300">? How</button>
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-[11px] text-zinc-400 mb-1">Your Gross Income (£)</label>
                        <input type="number" id="ftb-income" value="0" step="1000" placeholder="e.g. 38000" oninput="saveFtbInputs(); renderForecast()" class="w-full px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-white">
                    </div>
                    <div>
                        <label class="block text-[11px] text-zinc-400 mb-1">Partner Gross Income (£)</label>
                        <input type="number" id="ftb-partner-income" value="0" step="1000" placeholder="Optional" oninput="saveFtbInputs(); renderForecast()" class="w-full px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-teal-300">
                    </div>
                    <div>
                        <label class="block text-[11px] text-zinc-400 mb-1">Partner Extra Deposit (£)</label>
                        <input type="number" id="ftb-partner-deposit" value="0" step="500" placeholder="Optional" oninput="saveFtbInputs(); renderForecast()" class="w-full px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-emerald-300">
                    </div>
                    <div>
                        <label class="block text-[11px] text-zinc-400 mb-1">Mortgage Multiple</label>
                        <select id="ftb-multiple" onchange="saveFtbInputs(); renderForecast()" class="w-full px-3 py-2 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-white">
                            <option value="4.5" selected>4.5x Combined</option>
                            <option value="4.75">4.75x Combined</option>
                            <option value="5.0">5.0x Professional</option>
                        </select>
                    </div>
                </div>

                <div class="hero-vault-card p-4 rounded-2xl">
                    <div class="flex items-baseline justify-between">
                        <span class="text-xs text-zinc-300">Est. Max Property Price</span>
                        <span id="ftb-max-price" class="font-display font-extrabold text-2xl champagne-text tabular-nums sensitive">£0</span>
                    </div>
                    <p id="ftb-combined-income-note" class="text-[11px] text-zinc-400 mt-0.5">Household gross income: £0</p>
                    <div class="grid grid-cols-3 gap-2 mt-3 pt-3 border-t border-white/10 text-[11px]">
                        <div>
                            <span class="text-zinc-400 block">Combined Deposit</span>
                            <strong id="ftb-deposit" class="text-white tabular-nums sensitive">£0</strong>
                        </div>
                        <div>
                            <span class="text-zinc-400 block">FTB Stamp Duty</span>
                            <strong id="ftb-stamp-duty" class="text-emerald-300 tabular-nums">£0</strong>
                        </div>
                        <div>
                            <span class="text-zinc-400 block">Est. Mortgage/Mo</span>
                            <strong id="ftb-monthly-mortgage" class="text-sky-300 tabular-nums">£0/mo</strong>
                        </div>
                    </div>
                </div>

                <!-- Keys-in-Hand Readiness Checklist -->
                <div>
                    <h4 class="text-xs font-bold uppercase tracking-wider text-zinc-400 mb-2">Keys-In-Hand Readiness</h4>
                    <div id="ftb-checklist" class="space-y-2"></div>
                </div>
            </div>

        </section>

    </main>

    <!-- Fixed Bottom Navigation Bar (Flush all the way at the bottom) -->
    <nav class="fixed bottom-0 inset-x-0 z-40 bottom-nav-glass border-t border-white/10 pb-[env(safe-area-inset-bottom)]">
        <div class="max-w-3xl mx-auto px-2 h-16 grid grid-cols-5 items-center">
            <button onclick="switchTab('overview')" id="nav-overview" class="flex flex-col items-center justify-center gap-1 text-emerald-300 transition">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <rect x="3" y="3" width="7" height="7" rx="1.5"/><rect x="14" y="3" width="7" height="7" rx="1.5"/>
                    <rect x="3" y="14" width="7" height="7" rx="1.5"/><rect x="14" y="14" width="7" height="7" rx="1.5"/>
                </svg>
                <span class="text-[10px] font-bold">Overview</span>
            </button>
            <button onclick="switchTab('accounts')" id="nav-accounts" class="flex flex-col items-center justify-center gap-1 text-zinc-500 hover:text-zinc-200 transition">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path d="M3 10h18M5 10v8m4-8v8m6-8v8m4-8v8M2 18h20M12 3l10 5H2l10-5z" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
                <span class="text-[10px] font-semibold">Accounts</span>
            </button>
            <button onclick="switchTab('goals')" id="nav-goals" class="flex flex-col items-center justify-center gap-1 text-zinc-500 hover:text-zinc-200 transition">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="5"/><circle cx="12" cy="12" r="1.5" fill="currentColor"/>
                </svg>
                <span class="text-[10px] font-semibold">Goals</span>
            </button>
            <button onclick="switchTab('bills')" id="nav-bills" class="flex flex-col items-center justify-center gap-1 text-zinc-500 hover:text-zinc-200 transition">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
                <span class="text-[10px] font-semibold">Bills</span>
            </button>
            <button onclick="switchTab('forecast')" id="nav-forecast" class="flex flex-col items-center justify-center gap-1 text-zinc-500 hover:text-zinc-200 transition">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path d="M3 17l6-6 4 4 8-8M17 7h4v4" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
                <span class="text-[10px] font-semibold">Forecast</span>
            </button>
        </div>
    </nav>

    <!-- ==================== MODALS (All feature top-right × close + backdrop tap-to-close) ==================== -->

    <!-- 0. How It's Calculated & Action Plan Guide Modal -->
    <div id="explain-modal" onclick="if(event.target===this)closeModal('explain-modal')" class="fixed inset-0 z-[55] bg-black/80 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="app-card rounded-3xl max-w-md w-full p-5 space-y-4 max-h-[86vh] overflow-y-auto">
            <div class="flex items-start justify-between gap-3">
                <div>
                    <span id="explain-badge" class="text-[10px] font-bold uppercase tracking-widest text-emerald-300">CALCULATION &amp; PLAN</span>
                    <h3 id="explain-title" class="font-display font-bold text-lg text-white mt-0.5">How It Works</h3>
                </div>
                <button type="button" onclick="closeModal('explain-modal')" aria-label="Close window" class="modal-close-btn">&times;</button>
            </div>
            <div id="explain-body" class="space-y-3 text-xs text-zinc-300 leading-relaxed"></div>
            <button type="button" onclick="closeModal('explain-modal')" class="w-full py-2.5 rounded-xl bg-zinc-900 hover:bg-zinc-800 border border-white/10 text-xs font-bold text-white">Close Window</button>
        </div>
    </div>

    <!-- 1. Add / Edit Account Modal -->
    <div id="account-modal" onclick="if(event.target===this)closeModal('account-modal')" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="app-card rounded-3xl max-w-md w-full p-5 space-y-4">
            <div class="flex items-center justify-between">
                <h3 id="account-modal-title" class="font-display font-bold text-lg text-white">Add Account</h3>
                <button type="button" onclick="closeModal('account-modal')" aria-label="Close window" class="modal-close-btn">&times;</button>
            </div>
            <form onsubmit="saveAccount(event)" class="space-y-3">
                <input type="hidden" id="acc-id">
                <div>
                    <label class="block text-xs text-zinc-400 mb-1">Account Name</label>
                    <input type="text" id="acc-name" required placeholder="e.g. Monzo Current, Chase Saver, LISA" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm text-white">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs text-zinc-400 mb-1">Category</label>
                        <select id="acc-category" class="w-full px-3 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm text-white">
                            <option value="Current Cash">Current Cash</option>
                            <option value="Savings">Savings</option>
                            <option value="Lifetime ISA">Lifetime ISA</option>
                            <option value="Investments">Investments (Stocks ISA)</option>
                            <option value="Credit Card / Debt">Credit Card / Debt</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs text-zinc-400 mb-1">Balance (£)</label>
                        <input type="number" step="0.01" id="acc-balance" required placeholder="0.00" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-white">
                    </div>
                </div>
                <div>
                    <label class="block text-xs text-zinc-400 mb-1">Short Note (Optional)</label>
                    <input type="text" id="acc-note" placeholder="e.g. 5.0% AER or Cleared monthly" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm text-white">
                </div>
                <div class="flex gap-2 pt-2">
                    <button type="button" id="acc-delete-btn" onclick="deleteAccount()" class="hidden px-4 py-2.5 rounded-xl bg-rose-500/15 border border-rose-500/30 text-xs font-bold text-rose-400">Delete</button>
                    <button type="submit" class="flex-1 py-2.5 rounded-xl bg-gradient-to-r from-[#6ee7b7] to-[#34d399] text-sm font-extrabold text-slate-950">Save Account</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 2. 1-Tap Transfer Between Accounts Modal -->
    <div id="transfer-modal" onclick="if(event.target===this)closeModal('transfer-modal')" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="app-card rounded-3xl max-w-md w-full p-5 space-y-4">
            <div class="flex items-center justify-between">
                <h3 class="font-display font-bold text-lg text-white">Transfer Between Accounts</h3>
                <button type="button" onclick="closeModal('transfer-modal')" aria-label="Close window" class="modal-close-btn">&times;</button>
            </div>
            <form onsubmit="executeTransfer(event)" class="space-y-3">
                <div>
                    <label class="block text-xs text-zinc-400 mb-1">From Account</label>
                    <select id="tr-from" class="w-full px-3 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm text-white"></select>
                </div>
                <div>
                    <label class="block text-xs text-zinc-400 mb-1">To Account (or Pay Off Credit Card)</label>
                    <select id="tr-to" onchange="toggleTransferIsaOption()" class="w-full px-3 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm text-white"></select>
                </div>
                <div>
                    <label class="block text-xs text-zinc-400 mb-1">Amount (£)</label>
                    <input type="number" step="0.01" id="tr-amount" required placeholder="150.00" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-white">
                </div>
                <label id="tr-isa-checkbox-row" class="hidden items-center gap-2 text-xs text-emerald-200 bg-emerald-400/10 p-3 rounded-xl border border-emerald-300/20">
                    <input type="checkbox" id="tr-count-isa" checked class="rounded text-emerald-400">
                    <span>Also count toward this tax year's UK ISA allowance</span>
                </label>
                <button type="submit" class="w-full py-2.5 rounded-xl bg-gradient-to-r from-[#6ee7b7] to-[#34d399] text-sm font-extrabold text-slate-950">Complete Transfer</button>
            </form>
        </div>
    </div>

    <!-- 3. 30-Second Monthly Check-In & Snapshot Modal -->
    <div id="checkin-modal" onclick="if(event.target===this)closeModal('checkin-modal')" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="app-card rounded-3xl max-w-md w-full p-5 space-y-4 max-h-[85vh] overflow-y-auto">
            <div class="flex items-center justify-between">
                <div>
                    <h3 class="font-display font-bold text-lg text-white">30-Sec Balance Check-In</h3>
                    <p class="text-xs text-zinc-400">Update all balances &amp; log your monthly snapshot</p>
                </div>
                <button type="button" onclick="closeModal('checkin-modal')" aria-label="Close window" class="modal-close-btn">&times;</button>
            </div>
            <form onsubmit="saveCheckIn(event)" class="space-y-3">
                <div id="checkin-fields" class="space-y-2.5"></div>
                <label class="flex items-center gap-2 text-xs text-emerald-300 bg-emerald-500/10 p-3 rounded-xl border border-emerald-400/20">
                    <input type="checkbox" id="checkin-save-snapshot" checked class="rounded text-emerald-400">
                    <span>Also record today's Net Worth &amp; category snapshot on charts</span>
                </label>
                <button type="submit" class="w-full py-2.5 rounded-xl bg-emerald-400 hover:bg-emerald-300 text-sm font-extrabold text-zinc-950">Save All &amp; Log Snapshot</button>
            </form>
        </div>
    </div>

    <!-- 4. Edit / Log UK Tax-Year ISA Contributions Modal -->
    <div id="isa-modal" onclick="if(event.target===this)closeModal('isa-modal')" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="app-card rounded-3xl max-w-md w-full p-5 space-y-4">
            <div class="flex items-center justify-between">
                <div>
                    <h3 class="font-display font-bold text-lg text-white">UK Tax-Year ISA Contributions</h3>
                    <p class="text-[11px] text-zinc-400">Only count new deposits made since 6 April <span id="isa-modal-ty">2026</span></p>
                </div>
                <button type="button" onclick="closeModal('isa-modal')" aria-label="Close window" class="modal-close-btn">&times;</button>
            </div>
            <form onsubmit="saveIsaLog(event)" class="space-y-3.5">
                <div class="p-3 rounded-2xl bg-zinc-900/70 border border-white/[0.06] space-y-2">
                    <div class="flex items-center justify-between">
                        <label class="text-xs font-semibold text-amber-300">Lifetime ISA This Tax Year (£4,000 max)</label>
                        <div class="flex gap-1.5">
                            <button type="button" onclick="adjustIsaField('isa-input-lisa', -100)" class="px-2 py-0.5 rounded bg-zinc-800 hover:bg-zinc-700 text-xs font-bold text-zinc-200">-£100</button>
                            <button type="button" onclick="adjustIsaField('isa-input-lisa', 100)" class="px-2 py-0.5 rounded bg-zinc-800 hover:bg-zinc-700 text-xs font-bold text-emerald-300">+£100</button>
                        </div>
                    </div>
                    <input type="number" step="0.01" min="0" max="4000" id="isa-input-lisa" required class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-950 border border-white/10 text-sm font-bold text-amber-300">
                    <p class="text-[11px] text-zinc-400">Prior tax-year LISA balances + Gov bonuses do not count against this year's £4,000 cap.</p>
                </div>

                <div class="p-3 rounded-2xl bg-zinc-900/70 border border-white/[0.06] space-y-2">
                    <div class="flex items-center justify-between">
                        <label class="text-xs font-semibold text-zinc-200">Stocks &amp; Cash ISA This Tax Year (£)</label>
                        <div class="flex gap-1.5">
                            <button type="button" onclick="adjustIsaField('isa-input-other', -100)" class="px-2 py-0.5 rounded bg-zinc-800 hover:bg-zinc-700 text-xs font-bold text-zinc-200">-£100</button>
                            <button type="button" onclick="adjustIsaField('isa-input-other', 100)" class="px-2 py-0.5 rounded bg-zinc-800 hover:bg-zinc-700 text-xs font-bold text-emerald-300">+£100</button>
                        </div>
                    </div>
                    <input type="number" step="0.01" min="0" max="20000" id="isa-input-other" required class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-950 border border-white/10 text-sm font-bold text-zinc-100">
                </div>

                <div class="flex gap-2">
                    <button type="button" onclick="resetCurrentTaxYearIsa()" class="px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-xs font-semibold text-zinc-300">Reset to £0</button>
                    <button type="submit" class="flex-1 py-2.5 rounded-xl bg-gradient-to-r from-[#6ee7b7] to-[#34d399] text-sm font-extrabold text-slate-950">Save ISA Figures</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 5. Add / Edit Goal Modal -->
    <div id="goal-modal" onclick="if(event.target===this)closeModal('goal-modal')" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="app-card rounded-3xl max-w-md w-full p-5 space-y-4 max-h-[88vh] overflow-y-auto">
            <div class="flex items-center justify-between">
                <h3 class="font-display font-bold text-lg text-white">Savings Goal</h3>
                <button type="button" onclick="closeModal('goal-modal')" aria-label="Close window" class="modal-close-btn">&times;</button>
            </div>
            <form onsubmit="saveGoal(event)" class="space-y-3.5">
                <input type="hidden" id="goal-id">
                <div>
                    <label class="block text-xs text-zinc-400 mb-1">Goal Title</label>
                    <input type="text" id="goal-name" required placeholder="e.g. First Home Deposit or Holiday Fund" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm text-white">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs text-zinc-400 mb-1">Target Amount (£)</label>
                        <input type="number" step="0.01" id="goal-target" required placeholder="10000" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-white">
                    </div>
                    <div>
                        <label class="block text-xs text-zinc-400 mb-1">Target Date</label>
                        <input type="month" id="goal-date" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm text-white">
                    </div>
                </div>

                <!-- Exact Bank Account / Pot Checkboxes -->
                <div>
                    <div class="flex items-center justify-between mb-1.5">
                        <label class="text-xs font-semibold text-zinc-300">Link Specific Accounts / Pots</label>
                        <span id="goal-modal-preview" class="text-xs font-bold text-emerald-300 tabular-nums">Total: £0.00</span>
                    </div>
                    <div id="goal-accounts-checklist" class="space-y-1.5 max-h-44 overflow-y-auto p-2.5 rounded-2xl bg-zinc-950/80 border border-white/[0.07]"></div>
                </div>

                <!-- Optional Manual Amount -->
                <div>
                    <label class="block text-xs text-zinc-400 mb-1">Manual Extra / Off-Ledger Amount (£, Optional)</label>
                    <input type="number" step="0.01" min="0" id="goal-manual-amount" oninput="updateGoalModalPreview()" placeholder="0.00" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-teal-300">
                </div>

                <div class="flex gap-2 pt-2">
                    <button type="button" id="goal-delete-btn" onclick="deleteGoal()" class="hidden px-4 py-2.5 rounded-xl bg-rose-500/15 border border-rose-500/30 text-xs font-bold text-rose-400">Delete</button>
                    <button type="submit" class="flex-1 py-2.5 rounded-xl bg-gradient-to-r from-[#6ee7b7] to-[#34d399] text-sm font-extrabold text-slate-950">Save Goal</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 6. Add / Edit Bill or Auto-Transfer Modal -->
    <div id="bill-modal" onclick="if(event.target===this)closeModal('bill-modal')" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="app-card rounded-3xl max-w-md w-full p-5 space-y-4">
            <div class="flex items-center justify-between">
                <h3 class="font-display font-bold text-lg text-white">Monthly Bill or Auto-Transfer</h3>
                <button type="button" onclick="closeModal('bill-modal')" aria-label="Close window" class="modal-close-btn">&times;</button>
            </div>
            <form onsubmit="saveBill(event)" class="space-y-3">
                <input type="hidden" id="bill-id">
                <div>
                    <label class="block text-xs text-zinc-400 mb-1">Name</label>
                    <input type="text" id="bill-name" required placeholder="e.g. Rent, Phone Bill, or LISA Top-Up" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm text-white">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs text-zinc-400 mb-1">Amount (£)</label>
                        <input type="number" step="0.01" id="bill-amount" required placeholder="150.00" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-white">
                    </div>
                    <div>
                        <label class="block text-xs text-zinc-400 mb-1">Day of Month (1–31)</label>
                        <input type="number" min="1" max="31" id="bill-day" required value="1" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm font-bold text-white">
                    </div>
                </div>
                <div>
                    <label class="block text-xs text-zinc-400 mb-1">Category</label>
                    <select id="bill-type" class="w-full px-3 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm text-white">
                        <option value="expense">Monthly Bill / Debt Payment</option>
                        <option value="transfer">Cash Savings Transfer (Regular Saver / Pot)</option>
                        <option value="investment">Investment / LISA Transfer (Stocks ISA / LISA)</option>
                    </select>
                </div>
                <div class="flex gap-2 pt-2">
                    <button type="button" id="bill-delete-btn" onclick="deleteBill()" class="hidden px-4 py-2.5 rounded-xl bg-rose-500/15 border border-rose-500/30 text-xs font-bold text-rose-400">Delete</button>
                    <button type="submit" class="flex-1 py-2.5 rounded-xl bg-gradient-to-r from-[#6ee7b7] to-[#34d399] text-sm font-extrabold text-slate-950">Save Item</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 7. Add Custom Top Card Modal -->
    <div id="custom-card-modal" onclick="if(event.target===this)closeModal('custom-card-modal')" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="app-card rounded-3xl max-w-md w-full p-5 space-y-4">
            <div class="flex items-center justify-between">
                <h3 class="font-display font-bold text-lg text-white">Add Custom Overview Card</h3>
                <button type="button" onclick="closeModal('custom-card-modal')" aria-label="Close window" class="modal-close-btn">&times;</button>
            </div>
            <form onsubmit="saveCustomCard(event)" class="space-y-3">
                <div>
                    <label class="block text-xs text-zinc-400 mb-1">Card Title</label>
                    <input type="text" id="cc-title" required placeholder="e.g. Holiday Pot or Stocks ISA" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm text-white">
                </div>
                <div>
                    <label class="block text-xs text-zinc-400 mb-1">Link To Specific Account</label>
                    <select id="cc-account" class="w-full px-3 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm text-white"></select>
                </div>
                <div>
                    <label class="block text-xs text-zinc-400 mb-1">Subtitle</label>
                    <input type="text" id="cc-subtitle" placeholder="e.g. Dedicated savings pot" class="w-full px-3.5 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-sm text-white">
                </div>
                <button type="submit" class="w-full py-2.5 rounded-xl bg-gradient-to-r from-[#6ee7b7] to-[#34d399] text-sm font-extrabold text-slate-950">Pin Card to Overview</button>
            </form>
        </div>
    </div>

    <!-- 8. Sync, Multi-Vault, Profile Name, PIN Security & Backup Modal -->
    <div id="sync-modal" onclick="if(event.target===this)closeModal('sync-modal')" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="app-card rounded-3xl max-w-md w-full p-5 space-y-4 max-h-[85vh] overflow-y-auto">
            <div class="flex items-center justify-between">
                <h3 class="font-display font-bold text-lg text-white">Vault Profile, Sync &amp; Security</h3>
                <button type="button" onclick="closeModal('sync-modal')" aria-label="Close window" class="modal-close-btn">&times;</button>
            </div>

            <!-- Owner / Profile Name (Tailors Insights & Header) -->
            <div class="p-3.5 rounded-2xl bg-zinc-900/80 border border-white/10 space-y-2">
                <p class="text-[11px] font-bold uppercase tracking-wider text-teal-300">Vault Owner Name (Optional)</p>
                <div class="flex gap-2">
                    <input type="text" id="owner-name-input" placeholder="e.g. Sarah or Joint Household" class="flex-1 px-3 py-2 rounded-xl bg-zinc-950 border border-white/10 text-xs text-white">
                    <button onclick="saveOwnerName()" class="px-3 py-2 rounded-xl bg-teal-400 text-xs font-extrabold text-slate-950">Save</button>
                </div>
                <p class="text-[11px] text-zinc-400">Personalises your header and tailored wealth coaching.</p>
            </div>

            <!-- Active Vault ID & Timestamp -->
            <div class="p-3.5 rounded-2xl bg-zinc-900/80 border border-white/10 space-y-2">
                <div class="flex items-center justify-between">
                    <p class="text-[11px] font-bold uppercase tracking-wider text-emerald-300">Active Private Vault ID</p>
                    <div class="flex items-center gap-2.5">
                        <button onclick="generateFreshVaultId()" class="text-[11px] font-semibold text-amber-300 hover:underline">New Vault</button>
                        <button onclick="copyVaultId()" class="text-[11px] font-semibold text-teal-300 hover:underline">Copy ID</button>
                    </div>
                </div>
                <div class="flex gap-2">
                    <input type="text" id="vault-id-input" class="flex-1 px-3 py-2 rounded-xl bg-zinc-950 border border-white/10 text-xs font-mono text-white">
                    <button onclick="switchVaultId()" class="px-3 py-2 rounded-xl bg-emerald-300 text-xs font-extrabold text-slate-950">Switch</button>
                </div>
                <div class="flex items-center justify-between pt-1 text-[11px]">
                    <span class="text-zinc-400">Last Cloud Sync: <strong id="modal-last-sync" class="text-emerald-300">Just now</strong></span>
                    <button onclick="forceCloudSyncNow()" class="font-semibold text-teal-300 hover:underline">Sync Now</button>
                </div>
                <p class="text-[11px] text-zinc-400">Each user gets their own unique Vault ID automatically. Enter the same ID on two devices to sync together.</p>
            </div>

            <!-- 4-Digit Device PIN Lock -->
            <div class="p-3.5 rounded-2xl bg-zinc-900/80 border border-white/10 space-y-2">
                <div class="flex items-center justify-between">
                    <p class="text-xs font-bold text-white">4-Digit App PIN Lock</p>
                    <span id="pin-status-badge" class="text-[11px] text-zinc-400">Off</span>
                </div>
                <div class="flex gap-2">
                    <input type="password" maxlength="4" inputmode="numeric" id="new-pin-input" placeholder="4 digits" class="flex-1 px-3 py-2 rounded-xl bg-zinc-950 border border-white/10 text-xs text-white">
                    <button onclick="setAppPin()" class="px-3 py-2 rounded-xl bg-emerald-400 text-xs font-extrabold text-zinc-950">Set PIN</button>
                    <button onclick="removeAppPin()" class="px-3 py-2 rounded-xl bg-zinc-800 text-xs font-semibold text-zinc-300">Off</button>
                </div>
            </div>

            <!-- Data Reset & Offline Exports -->
            <div class="space-y-2 pt-1">
                <p class="text-[11px] font-bold uppercase tracking-wider text-zinc-400">Data, Templates &amp; Offline Backup</p>
                <div class="grid grid-cols-2 gap-2">
                    <button onclick="exportJsonBackup()" class="py-2.5 px-3 rounded-xl bg-zinc-900 hover:bg-zinc-800 border border-white/10 text-xs font-semibold text-white">Download JSON</button>
                    <button onclick="exportCsvBackup()" class="py-2.5 px-3 rounded-xl bg-zinc-900 hover:bg-zinc-800 border border-white/10 text-xs font-semibold text-white">Export CSV</button>
                </div>
                <div class="grid grid-cols-2 gap-2 pt-1">
                    <button onclick="confirmAction('start_blank')" class="py-2.5 px-3 rounded-xl bg-rose-500/15 border border-rose-500/30 text-xs font-bold text-rose-400">Reset Blank (£0)</button>
                    <button onclick="confirmAction('uk_starter')" class="py-2.5 px-3 rounded-xl bg-emerald-400/10 border border-emerald-300/30 text-xs font-bold text-emerald-300">UK Starter Template (£0)</button>
                </div>
            </div>
        </div>
    </div>

    <!-- 9. Custom In-App Confirmation Modal -->
    <div id="confirm-modal" onclick="if(event.target===this)closeModal('confirm-modal')" class="fixed inset-0 z-[60] bg-black/85 backdrop-blur-sm hidden items-center justify-center p-4">
        <div class="app-card rounded-3xl max-w-sm w-full p-5 space-y-4">
            <div class="flex items-start justify-between gap-2">
                <h3 id="confirm-title" class="font-display font-bold text-lg text-white">Are you sure?</h3>
                <button type="button" onclick="closeModal('confirm-modal')" aria-label="Close window" class="modal-close-btn">&times;</button>
            </div>
            <p id="confirm-desc" class="text-xs text-zinc-400"></p>
            <div class="flex gap-2">
                <button onclick="closeModal('confirm-modal')" class="flex-1 py-2.5 rounded-xl bg-zinc-900 border border-white/10 text-xs font-bold text-zinc-300">Cancel</button>
                <button id="confirm-exec-btn" class="flex-1 py-2.5 rounded-xl bg-rose-600 text-xs font-bold text-white">Confirm</button>
            </div>
        </div>
    </div>

    <!-- Subtle Floating Toast -->
    <div id="toast" class="fixed bottom-24 left-1/2 -translate-x-1/2 z-[70] px-4 py-2 rounded-full bg-zinc-900 border border-emerald-300/30 text-xs font-semibold text-emerald-200 shadow-2xl opacity-0 pointer-events-none transition-opacity duration-200">Saved</div>

    <!-- Firebase & App Logic -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getFirestore, doc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Firebase Configuration for Cross-Device Cloud Sync
        const USER_FIREBASE_CONFIG = {
            apiKey: "AIzaSyB6PEKcV5yILtxkYJ8AX5_yojxAnun4MtA",
            authDomain: "wealthvault-c386d.firebaseapp.com",
            projectId: "wealthvault-c386d",
            storageBucket: "wealthvault-c386d.firebasestorage.app",
            messagingSenderId: "322464700037",
            appId: "1:322464700037:web:ec8dab288bd5a31502bbec"
        };

        // 100% Clean-Slate Starter State for Any New User (Zero Personal Data)
        const BLANK_STARTER_STATE = {
            ownerName: '',
            accounts: [],
            goals: [],
            bills: [],
            paySettings: {
                contractType: 'contracted_fixed',
                basePay: 0,
                hoursMode: 'weekly_hours',
                monthlyHours: 160,
                weeklyHours: 37.5,
                shiftsPerWeek: 4,
                weeklyShiftLen: 10,
                shiftDaysOn: 5,
                shiftDaysOff: 2,
                shiftLength: 8,
                actualMonthHours: 0,
                paydayMode: 'last_working_day',
                paydayDay: 28
            },
            ftbSettings: {
                yourIncome: 0,
                partnerIncome: 0,
                partnerDeposit: 0,
                multiple: '4.5'
            },
            isaTracker: {
                taxYear: '',
                lisaUsed: 0.00,
                otherIsaUsed: 0.00
            },
            quickSpends: [],
            payslips: [],
            ritualChecks: [false, false, false, false],
            ftbChecks: [false, false, false, false],
            customCards: [],
            snapshots: []
        };

        // Optional £0 UK Starter Template (Creates standard UK pots at £0.00 for quick setup)
        function createUkStarterTemplate() {
            const base = JSON.parse(JSON.stringify(BLANK_STARTER_STATE));
            base.accounts = [
                { id: 'acc_u1', name: 'Main Current Account', category: 'Current Cash', balance: 0.00, note: 'Everyday income & bills' },
                { id: 'acc_u2', name: 'Easy Access / Regular Saver', category: 'Savings', balance: 0.00, note: 'Emergency buffer pot' },
                { id: 'acc_u3', name: 'Lifetime ISA (LISA)', category: 'Lifetime ISA', balance: 0.00, note: 'First home deposit + 25% Gov bonus' },
                { id: 'acc_u4', name: 'Stocks & Shares ISA', category: 'Investments', balance: 0.00, note: 'Long-term tax-free investing' },
                { id: 'acc_u5', name: 'Main Credit Card', category: 'Credit Card / Debt', balance: 0.00, note: 'Cleared in full monthly' }
            ];
            base.goals = [
                { id: 'goal_u1', name: '3-Month Emergency Fund', target: 4500, date: '', accountIds: ['acc_u2'], manualAmount: 0 },
                { id: 'goal_u2', name: 'First Home Deposit', target: 15000, date: '', accountIds: ['acc_u3', 'acc_u2'], manualAmount: 0 }
            ];
            return base;
        }

        let state = JSON.parse(JSON.stringify(BLANK_STARTER_STATE));
        let accountFilter = 'all';
        let newsCategory = 'all';
        let forecastMode = 'real';
        let privacyMode = false;
        let lastSyncTimestamp = null;
        let tipIndex = Math.floor(Date.now() / 86400000);
        let latestFxRates = { USD: 1.272, EUR: 1.194, PHP: 74.15, AED: 4.672, AUD: 1.955, CAD: 1.782, INR: 107.4, JPY: 193.5 };
        let latestNewsItems = [];
        let allocationChart = null;
        let historyChart = null;
        let categoryHistoryChart = null;
        let forecastChart = null;
        let db = null;
        let unsubSnapshot = null;

        function formatSyncTimestamp(ts) {
            if (!ts) return '';
            const d = new Date(ts);
            const now = new Date();
            const isToday = d.getDate() === now.getDate() && d.getMonth() === now.getMonth() && d.getFullYear() === now.getFullYear();
            const timeStr = d.toLocaleTimeString('en-GB', { hour: '2-digit', minute: '2-digit' });
            if (isToday) return `Today ${timeStr}`;
            const dateStr = d.toLocaleDateString('en-GB', { day: 'numeric', month: 'short' });
            return `${dateStr}, ${timeStr}`;
        }

        function updateSyncBanner(isConnected, customMsg = null) {
            const dot = document.getElementById('sync-dot');
            const text = document.getElementById('sync-text');
            const modalSync = document.getElementById('modal-last-sync');
            const vaultId = getVaultId();
            const stamp = formatSyncTimestamp(lastSyncTimestamp);

            if (modalSync) modalSync.textContent = stamp || 'Pending';
            if (customMsg) {
                text.textContent = customMsg;
                return;
            }
            if (isConnected) {
                dot.className = 'w-2 h-2 rounded-full bg-emerald-400 shrink-0';
                text.textContent = stamp
                    ? `Synced (${vaultId}) • ${stamp}`
                    : `Cloud Synced (${vaultId})`;
            }
        }

        function getCurrentUkTaxYear() {
            const now = new Date();
            const year = now.getFullYear();
            const month = now.getMonth();
            const day = now.getDate();
            const startYear = (month < 3 || (month === 3 && day < 6)) ? year - 1 : year;
            return `${startYear}/${String(startYear + 1).slice(-2)}`;
        }

        function isInActiveUkTaxYear(ym) {
            if (!ym || ym.length < 7) return true;
            const [yStr, mStr] = ym.split('-');
            const y = parseInt(yStr, 10);
            const m = parseInt(mStr, 10);
            const now = new Date();
            const curY = now.getFullYear();
            const curM = now.getMonth() + 1;
            const curD = now.getDate();
            const startYear = (curM < 4 || (curM === 4 && curD < 6)) ? curY - 1 : curY;
            return (y === startYear && m >= 4) || (y === startYear + 1 && m <= 3);
        }

        function getTaxYearPayslipStats() {
            const activeSlips = state.payslips.filter(p => isInActiveUkTaxYear(p.month));
            const ytdNet = activeSlips.reduce((s, p) => s + Number(p.net || 0), 0);
            const ytdGross = activeSlips.reduce((s, p) => s + Number(p.gross || 0), 0);
            const avgNet = activeSlips.length ? ytdNet / activeSlips.length : 0;
            const allTimeNet = state.payslips.reduce((s, p) => s + Number(p.net || 0), 0);
            return { activeSlips, ytdNet, ytdGross, avgNet, allTimeNet, count: activeSlips.length };
        }

        function ensureTaxYearReset() {
            const currentTY = getCurrentUkTaxYear();
            if (state.isaTracker.taxYear !== currentTY) {
                if (state.isaTracker.taxYear !== '') {
                    state.isaTracker.lisaUsed = 0;
                    state.isaTracker.otherIsaUsed = 0;
                }
                state.isaTracker.taxYear = currentTY;
            }
        }

        function getVaultId() {
            const urlParams = new URLSearchParams(window.location.search);
            const paramVault = urlParams.get('vault');
            if (paramVault && paramVault.trim()) {
                localStorage.setItem('wv_v48_vault_id', paramVault.trim());
                return paramVault.trim();
            }
            let v = localStorage.getItem('wv_v48_vault_id');
            if (!v) {
                v = 'vault_' + Math.random().toString(36).substring(2, 10);
                localStorage.setItem('wv_v48_vault_id', v);
            }
            return v;
        }

        function migrateDataStructures() {
            state.accounts.forEach(a => {
                if (a.category === 'Cash & Savings') {
                    const isSaver = /saver|savings|pot|vault/i.test(a.name);
                    a.category = isSaver ? 'Savings' : 'Current Cash';
                }
            });
            if (Array.isArray(state.goals)) {
                state.goals.forEach(g => {
                    if (!Array.isArray(g.accountIds)) g.accountIds = [];
                    if (typeof g.manualAmount !== 'number') g.manualAmount = 0;
                });
            }
            if (Array.isArray(state.bills)) {
                state.bills.forEach(b => {
                    if (b.type === 'transfer' && /lisa|trading|212|invest|isa/i.test(b.name)) {
                        b.type = 'investment';
                    }
                });
            }
        }

        function loadLocalCache() {
            const vaultId = getVaultId();
            const cached = localStorage.getItem('wv_v48_state_' + vaultId);
            const cachedTs = localStorage.getItem('wv_v48_sync_ts_' + vaultId);
            if (cachedTs) lastSyncTimestamp = Number(cachedTs);
            if (cached) {
                try {
                    const parsed = JSON.parse(cached);
                    state = { ...JSON.parse(JSON.stringify(BLANK_STARTER_STATE)), ...parsed };
                    migrateDataStructures();
                } catch (e) {}
            }
            ensureTaxYearReset();
        }

        async function initCloudSync() {
            const dot = document.getElementById('sync-dot');
            const text = document.getElementById('sync-text');
            document.getElementById('vault-id-input').value = getVaultId();

            try {
                const app = initializeApp(USER_FIREBASE_CONFIG);
                db = getFirestore(app);
                subscribeToVault();
            } catch (e) {
                console.warn('Firebase init fallback:', e);
                dot.className = 'w-2 h-2 rounded-full bg-amber-400 shrink-0';
                text.textContent = lastSyncTimestamp
                    ? `Offline Mode • Saved ${formatSyncTimestamp(lastSyncTimestamp)}`
                    : 'Offline Mode (Local Cache)';
            }
        }

        function subscribeToVault() {
            if (!db) return;
            if (unsubSnapshot) unsubSnapshot();

            const vaultId = getVaultId();
            const docRef = doc(db, 'artifacts', 'wealthvault-c386d', 'public', 'data', 'vaults', vaultId);
            const dot = document.getElementById('sync-dot');
            const text = document.getElementById('sync-text');

            unsubSnapshot = onSnapshot(docRef, (snap) => {
                if (snap.exists() && snap.data().payload) {
                    try {
                        const data = snap.data();
                        const remote = JSON.parse(data.payload);
                        state = { ...JSON.parse(JSON.stringify(BLANK_STARTER_STATE)), ...remote };
                        migrateDataStructures();
                        ensureTaxYearReset();
                        lastSyncTimestamp = data.updatedAt || Date.now();
                        localStorage.setItem('wv_v48_state_' + vaultId, JSON.stringify(state));
                        localStorage.setItem('wv_v48_sync_ts_' + vaultId, String(lastSyncTimestamp));
                        updateSyncBanner(true);
                        renderAll();
                    } catch (e) {}
                } else {
                    persistState();
                }
            }, (err) => {
                console.warn('Firestore snapshot error:', err);
                dot.className = 'w-2 h-2 rounded-full bg-rose-400 shrink-0';
                const code = err.code || err.message || 'permission-denied';
                text.textContent = code.includes('permission-denied')
                    ? 'Firestore Rules Blocked — Allow Read/Write'
                    : 'Sync Error: ' + code;
            });
        }

        async function persistState() {
            const vaultId = getVaultId();
            const nowTs = Date.now();
            lastSyncTimestamp = nowTs;
            localStorage.setItem('wv_v48_state_' + vaultId, JSON.stringify(state));
            localStorage.setItem('wv_v48_sync_ts_' + vaultId, String(nowTs));
            if (db) {
                try {
                    const docRef = doc(db, 'artifacts', 'wealthvault-c386d', 'public', 'data', 'vaults', vaultId);
                    await setDoc(docRef, { payload: JSON.stringify(state), updatedAt: nowTs }, { merge: true });
                    updateSyncBanner(true);
                } catch (err) {
                    console.warn('Cloud sync deferred:', err);
                }
            }
        }

        window.forceCloudSyncNow = async function () {
            await persistState();
            showToast('Cloud synced just now');
        };

        // ==================== LIVE WISE MID-MARKET FX & UK NEWS FEED ====================
        window.updateFxConverter = function () {
            const gbp = parseFloat(document.getElementById('fx-calc-gbp')?.value) || 0;
            const cur = document.getElementById('fx-calc-currency')?.value || 'USD';
            const rate = latestFxRates[cur] || 1;
            const converted = gbp * rate;
            const symbols = { USD: '$', EUR: '€', PHP: '₱', AED: 'د.إ ', AUD: 'A$', CAD: 'C$', INR: '₹', JPY: '¥' };
            const sym = symbols[cur] || '';
            const resEl = document.getElementById('fx-calc-result');
            if (resEl) {
                resEl.textContent = `${sym}${converted.toLocaleString('en-GB', { minimumFractionDigits: cur === 'JPY' ? 0 : 2, maximumFractionDigits: cur === 'JPY' ? 0 : 2 })} ${cur}`;
            }
        };

        window.setNewsCategory = function (cat) {
            newsCategory = cat;
            ['all', 'savers', 'keyworkers', 'markets'].forEach(c => {
                const btn = document.getElementById(`news-cat-${c}`);
                if (!btn) return;
                btn.className = c === cat
                    ? 'px-3 py-1 rounded-full text-[11px] font-bold bg-sky-400/20 text-sky-300 border border-sky-400/30 shrink-0'
                    : 'px-3 py-1 rounded-full text-[11px] font-semibold bg-zinc-900 text-zinc-400 border border-white/5 shrink-0';
            });
            renderNewsHeadlines();
        };

        function classifyUkHeadline(title = '', source = '') {
            const t = (title + ' ' + source).toLowerCase();
            if (/nhs|nurse|doctor|teacher|police|fire|shift|worker|wage|minimum wage|pay rise|union|public sector|transport|care/i.test(t)) {
                return 'keyworkers';
            }
            if (/isa|lisa|saving|saver|interest|mortgage|house|deposit|tax|hmrc|pension|invest|dividend|moneysavingexpert|deal|cashback|energy|bill/i.test(t)) {
                return 'savers';
            }
            return 'markets';
        }

        function renderNewsHeadlines() {
            const headlinesEl = document.getElementById('live-uk-headlines');
            if (!headlinesEl) return;

            const filtered = newsCategory === 'all'
                ? latestNewsItems
                : latestNewsItems.filter(h => h.category === newsCategory);

            const displayList = filtered.length ? filtered : latestNewsItems;
            const catBadges = {
                savers: { label: 'Savers & Wealth', cls: 'text-emerald-300 bg-emerald-400/10' },
                keyworkers: { label: 'Key Workers & Pay', cls: 'text-amber-300 bg-amber-400/10' },
                markets: { label: 'UK Economy', cls: 'text-sky-300 bg-sky-400/10' }
            };

            headlinesEl.innerHTML = displayList.slice(0, 6).map(h => {
                const badge = catBadges[h.category] || catBadges.markets;
                return `
                    <a href="${h.link}" target="_blank" rel="noopener noreferrer" class="block p-3 rounded-2xl bg-zinc-900/70 hover:bg-zinc-900 border border-white/[0.06] transition">
                        <div class="flex items-center justify-between gap-2 text-[10px] text-zinc-400 mb-1">
                            <div class="flex items-center gap-1.5">
                                <span class="px-1.5 py-0.5 rounded font-bold ${badge.cls}">${badge.label}</span>
                                <span class="font-semibold text-zinc-300">${h.source}</span>
                            </div>
                            <span>${h.pubDate}</span>
                        </div>
                        <p class="text-xs font-semibold text-zinc-200 leading-snug">${h.title} &rsaquo;</p>
                    </a>
                `;
            }).join('');
        }

        async function fetchDailyUkFeed(force = false) {
            const statusEl = document.getElementById('live-feed-status');
            const fxStatusEl = document.getElementById('live-fx-status');
            const todayKey = new Date().toISOString().slice(0, 10);
            const cacheKey = 'wv_daily_uk_feed_v2';

            if (!force) {
                try {
                    const cachedRaw = localStorage.getItem(cacheKey);
                    if (cachedRaw) {
                        const cached = JSON.parse(cachedRaw);
                        if (cached.date === todayKey && cached.headlines && cached.headlines.length) {
                            latestFxRates = { ...latestFxRates, ...(cached.rates || {}) };
                            latestNewsItems = cached.headlines;
                            applyFeedToUI(cached);
                            return;
                        }
                    }
                } catch (e) {}
            }

            if (statusEl) statusEl.textContent = 'Updating live UK feed...';
            if (fxStatusEl) fxStatusEl.textContent = 'Fetching Wise mid-market rates...';

            const payload = {
                date: todayKey,
                updatedTime: new Date().toLocaleTimeString('en-GB', { hour: '2-digit', minute: '2-digit' }),
                rates: { ...latestFxRates },
                headlines: []
            };

            // 1. Live Mid-Market GBP FX Rates (Open Exchange / Interbank benchmark used by Wise)
            try {
                const fxRes = await fetch('https://open.er-api.com/v6/latest/GBP');
                if (fxRes.ok) {
                    const fxData = await fxRes.json();
                    if (fxData && fxData.rates) {
                        ['USD', 'EUR', 'PHP', 'AED', 'AUD', 'CAD', 'INR', 'JPY'].forEach(code => {
                            if (fxData.rates[code]) payload.rates[code] = Number(fxData.rates[code]);
                        });
                    }
                }
            } catch (e) {}

            latestFxRates = { ...payload.rates };

            // 2. Live UK Feeds: MoneySavingExpert (Savers/Deals), BBC UK Politics/Public Sector (Key Workers), BBC Business (Markets)
            const feedSources = [
                { url: 'https://www.moneysavingexpert.com/news/feed/', source: 'MoneySavingExpert', defaultCat: 'savers' },
                { url: 'https://feeds.bbci.co.uk/news/uk/rss.xml', source: 'BBC UK & Public Sector', defaultCat: 'keyworkers' },
                { url: 'https://feeds.bbci.co.uk/news/business/rss.xml', source: 'BBC UK Business', defaultCat: 'markets' }
            ];

            for (const src of feedSources) {
                try {
                    const rssUrl = encodeURIComponent(src.url);
                    const newsRes = await fetch(`https://api.rss2json.com/v1/api.json?rss_url=${rssUrl}`);
                    if (newsRes.ok) {
                        const newsData = await newsRes.json();
                        if (newsData && Array.isArray(newsData.items)) {
                            newsData.items.slice(0, 3).forEach(item => {
                                const detected = classifyUkHeadline(item.title, src.source);
                                payload.headlines.push({
                                    title: item.title,
                                    link: item.link,
                                    source: src.source,
                                    category: src.defaultCat === 'savers' ? 'savers' : detected,
                                    pubDate: item.pubDate ? item.pubDate.slice(0, 10) : todayKey
                                });
                            });
                        }
                    }
                } catch (e) {}
            }

            // Always include evergreen Key Worker & Saver UK resource highlights if feed is sparse/offline
            if (payload.headlines.length < 3) {
                payload.headlines.push(
                    {
                        title: 'Blue Light Card & Key Worker Discounts: Save on UK supermarkets, fuel, travel & broadband',
                        link: 'https://www.bluelightcard.co.uk/',
                        source: 'Key Worker Perks UK',
                        category: 'keyworkers',
                        pubDate: todayKey
                    },
                    {
                        title: `HMRC Tax Year ${getCurrentUkTaxYear()}: £20,000 ISA & £4,000 LISA allowances active until 5 April`,
                        link: 'https://www.gov.uk/individual-savings-accounts',
                        source: 'GOV.UK Tax & Savings',
                        category: 'savers',
                        pubDate: todayKey
                    },
                    {
                        title: 'NHS, Emergency Services & Public Sector Pension + Salary Sacrifice Tax Efficiency Guide',
                        link: 'https://www.moneyhelper.org.uk/en/pensions-and-retirement',
                        source: 'MoneyHelper UK',
                        category: 'keyworkers',
                        pubDate: todayKey
                    }
                );
            }

            latestNewsItems = payload.headlines;
            try {
                localStorage.setItem(cacheKey, JSON.stringify(payload));
            } catch (e) {}

            applyFeedToUI(payload);
        }

        function applyFeedToUI(data) {
            const statusEl = document.getElementById('live-feed-status');
            const fxStatusEl = document.getElementById('live-fx-status');
            if (statusEl) statusEl.textContent = `Updated ${data.date} • ${data.updatedTime || 'Daily'}`;
            if (fxStatusEl) fxStatusEl.textContent = `Wise Mid-Market • ${data.updatedTime || 'Live'}`;

            ['USD', 'EUR', 'PHP', 'AED'].forEach(code => {
                const el = document.getElementById(`fx-${code}`);
                if (el && latestFxRates[code]) {
                    const decimals = code === 'PHP' ? 2 : 3;
                    el.textContent = latestFxRates[code].toFixed(decimals);
                }
            });
            updateFxConverter();
            renderNewsHeadlines();
        }

        window.refreshDailyFeed = function (manual = false) {
            fetchDailyUkFeed(manual);
            if (manual) showToast('Live Wise FX & UK news refreshed');
        };

        const fmtGBP = (n) => '£' + Number(n || 0).toLocaleString('en-GB', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
        const fmtGBP0 = (n) => '£' + Math.round(Number(n || 0)).toLocaleString('en-GB');

        function getTotals() {
            let currentCash = 0, savings = 0, lisa = 0, invest = 0, debt = 0;
            state.accounts.forEach(a => {
                const bal = Number(a.balance) || 0;
                if (a.category === 'Current Cash') currentCash += bal;
                else if (a.category === 'Savings' || a.category === 'Cash & Savings') savings += bal;
                else if (a.category === 'Lifetime ISA') lisa += bal;
                else if (a.category === 'Investments') invest += bal;
                else if (a.category === 'Credit Card / Debt') debt += bal;
            });
            const netWorth = (currentCash + savings + lisa + invest) - debt;
            const liquidNetWorth = (currentCash + savings + (lisa * 0.9375) + invest) - debt;
            return { currentCash, savings, lisa, invest, debt, netWorth, liquidNetWorth };
        }

        function computeGoalProgress(g) {
            const ids = Array.isArray(g.accountIds) ? g.accountIds : [];
            let linkedSum = 0;
            const linkedNames = [];
            ids.forEach(id => {
                const acc = state.accounts.find(a => a.id === id);
                if (acc) {
                    linkedSum += Number(acc.balance) || 0;
                    linkedNames.push(acc.name);
                }
            });
            const manual = Number(g.manualAmount) || 0;
            const current = linkedSum + manual;
            return { current, linkedSum, manual, linkedNames };
        }

        function getNextPaydayInfo() {
            const now = new Date();
            const today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
            const mode = state.paySettings.paydayMode || 'last_working_day';

            if (mode === 'weekly_friday') {
                const dayOfWeek = today.getDay();
                let diff = (5 - dayOfWeek + 7) % 7;
                const nextFri = new Date(today);
                nextFri.setDate(today.getDate() + diff);
                const label = nextFri.toLocaleDateString('en-GB', { weekday: 'short', day: 'numeric', month: 'short' });
                return { nextPay: nextFri, diffDays: diff, label };
            }

            if (mode === 'every_4_weeks') {
                const anchorDay = Math.min(28, Math.max(1, Number(state.paySettings.paydayDay) || 28));
                const anchor = new Date(2026, 0, anchorDay);
                const msPer28 = 28 * 24 * 60 * 60 * 1000;
                const elapsed = today - anchor;
                const cycles = Math.max(0, Math.ceil(elapsed / msPer28));
                const next28 = new Date(anchor.getTime() + cycles * msPer28);
                const diffDays = Math.round((next28 - today) / (1000 * 60 * 60 * 24));
                const label = next28.toLocaleDateString('en-GB', { weekday: 'short', day: 'numeric', month: 'short' });
                return { nextPay: next28, diffDays, label };
            }

            function getPaydayForMonth(year, month) {
                if (mode === 'last_working_day') {
                    let d = new Date(year, month + 1, 0);
                    while (d.getDay() === 0 || d.getDay() === 6) {
                        d.setDate(d.getDate() - 1);
                    }
                    return d;
                }
                const maxDay = new Date(year, month + 1, 0).getDate();
                const targetDay = Math.min(Number(state.paySettings.paydayDay) || 28, maxDay);
                return new Date(year, month, targetDay);
            }

            let nextPay = getPaydayForMonth(today.getFullYear(), today.getMonth());
            if (nextPay < today) {
                nextPay = getPaydayForMonth(today.getFullYear(), today.getMonth() + 1);
            }
            const diffDays = Math.round((nextPay - today) / (1000 * 60 * 60 * 24));
            const label = nextPay.toLocaleDateString('en-GB', { weekday: 'short', day: 'numeric', month: 'short' });
            return { nextPay, diffDays, label };
        }

        function getEffectiveMonthlyHours() {
            const cType = state.paySettings.contractType || 'contracted_fixed';
            if (cType === 'salaried_no_hours') {
                return { baseHours: 0, totalHours: 0, avgShifts: null, isSalariedNoHours: true };
            }

            const actualOverride = Number(state.paySettings.actualMonthHours) || 0;
            const hMode = state.paySettings.hoursMode || 'weekly_hours';

            if (hMode === 'shift_roster') {
                const on = Math.max(1, Number(state.paySettings.shiftDaysOn) || 5);
                const off = Math.max(0, Number(state.paySettings.shiftDaysOff) || 2);
                const len = Math.max(1, Number(state.paySettings.shiftLength) || 8);
                const avgDaysPerMonth = 30.4375 * (on / (on + off));
                const baseRosterHours = avgDaysPerMonth * len;
                const finalHrs = actualOverride > 0 ? actualOverride : baseRosterHours;
                return { baseHours: baseRosterHours, totalHours: finalHrs, avgShifts: avgDaysPerMonth, isSalariedNoHours: false };
            }
            if (hMode === 'weekly_shifts') {
                const spw = Math.max(0.5, Number(state.paySettings.shiftsPerWeek) || 4);
                const wlen = Math.max(1, Number(state.paySettings.weeklyShiftLen) || 10);
                const monthly = spw * wlen * 4.3333;
                const finalHrs = actualOverride > 0 ? actualOverride : monthly;
                return { baseHours: monthly, totalHours: finalHrs, avgShifts: spw * 4.3333, isSalariedNoHours: false };
            }
            if (hMode === 'weekly_hours') {
                const wh = Math.max(1, Number(state.paySettings.weeklyHours) || 37.5);
                const monthly = wh * 4.3333;
                const finalHrs = actualOverride > 0 ? actualOverride : monthly;
                return { baseHours: monthly, totalHours: finalHrs, avgShifts: null, isSalariedNoHours: false };
            }

            const fixed = Number(state.paySettings.monthlyHours) || 160;
            const finalHrs = actualOverride > 0 ? actualOverride : fixed;
            return { baseHours: fixed, totalHours: finalHrs, avgShifts: null, isSalariedNoHours: false };
        }

        function getHourlyRate() {
            const basePay = Number(state.paySettings.basePay) || 0;
            const { totalHours, isSalariedNoHours } = getEffectiveMonthlyHours();
            if (isSalariedNoHours || totalHours <= 0 || basePay <= 0) return null;
            return basePay / totalHours;
        }

        // ==================== EXPLANATION & ACTION PLAN MODALS ====================
        window.openExplainModal = function (topic, customGoalId = null) {
            const totals = getTotals();
            const monthlyExpenses = state.bills.filter(b => b.type === 'expense').reduce((s, b) => s + Number(b.amount || 0), 0);
            const cashTransfers = state.bills.filter(b => b.type === 'transfer').reduce((s, b) => s + Number(b.amount || 0), 0);
            const investTransfers = state.bills.filter(b => b.type === 'investment').reduce((s, b) => s + Number(b.amount || 0), 0);
            const basePay = Number(state.paySettings.basePay) || 0;
            const monthlySurplus = Math.max(0, basePay - monthlyExpenses);

            const badge = document.getElementById('explain-badge');
            const title = document.getElementById('explain-title');
            const body = document.getElementById('explain-body');

            if (topic === 'emergency') {
                const rec3 = monthlyExpenses > 0 ? monthlyExpenses * 3 : 3000;
                const rec6 = monthlyExpenses > 0 ? monthlyExpenses * 6 : 6000;
                const currentBuffer = totals.savings + totals.currentCash;
                const gap3 = Math.max(0, rec3 - currentBuffer);
                const monthlySavePace = Math.max(150, cashTransfers || Math.round(monthlySurplus * 0.4));
                const monthsTo3 = gap3 > 0 ? Math.ceil(gap3 / monthlySavePace) : 0;

                badge.textContent = 'EMERGENCY FUND GUIDE';
                title.textContent = 'How Much Emergency Cash Do You Need?';
                body.innerHTML = `
                    <div class="p-3.5 rounded-2xl bg-zinc-900/80 border border-white/10 space-y-1.5">
                        <p class="font-bold text-emerald-300">Recommended UK Target: ${fmtGBP0(rec3)} – ${fmtGBP0(rec6)}</p>
                        <p>${monthlyExpenses > 0 ? `Based on your <strong class="text-white">${fmtGBP(monthlyExpenses)}/mo</strong> essential bills:` : 'Add your monthly bills in the Bills tab to tailor this target automatically:'}</p>
                        <ul class="list-disc pl-4 space-y-1 text-zinc-300">
                            <li><strong>Starter Buffer (1 Month):</strong> ${fmtGBP0(monthlyExpenses || 1000)}</li>
                            <li><strong>Solid Standard (3 Months):</strong> ${fmtGBP0(rec3)} (recommended if employed)</li>
                            <li><strong>Full Fortress (6 Months):</strong> ${fmtGBP0(rec6)} (recommended for shift/variable pay or homeowners)</li>
                        </ul>
                    </div>
                    <div>
                        <p class="font-bold text-white mb-1">Why It Matters</p>
                        <p>An emergency fund prevents you from having to raid a <strong>Lifetime ISA</strong> (which triggers HMRC's 25% withdrawal penalty) or carry high-interest credit card debt when unexpected expenses arise.</p>
                    </div>
                    <div class="p-3.5 rounded-2xl bg-emerald-500/10 border border-emerald-400/20 space-y-1.5">
                        <p class="font-bold text-emerald-300">Optional Step-by-Step Action Plan</p>
                        <p>Your current liquid cash + savings is <strong class="text-white">${fmtGBP(currentBuffer)}</strong>.</p>
                        <p>${gap3 > 0
                            ? `1. Keep your emergency cash in easy-access or Regular Saver pots.<br>2. Auto-transfer <strong>${fmtGBP0(monthlySavePace)}/mo</strong> on payday.<br>3. You will hit your 3-month target (${fmtGBP0(rec3)}) in approx. <strong>${monthsTo3} months</strong>.`
                            : `You have already cleared the 3-month benchmark! Extra savings above ${fmtGBP0(rec6)} can go into a Lifetime ISA or Stocks &amp; Shares ISA for higher long-term growth.`}</p>
                    </div>
                `;
            } else if (topic === 'networth') {
                badge.textContent = 'NET WORTH & LIQUIDITY FORMULA';
                title.textContent = 'How Total vs. Liquid Net Worth Works';
                body.innerHTML = `
                    <div class="p-3.5 rounded-2xl bg-zinc-900/80 border border-white/10 space-y-1.5">
                        <p class="font-bold text-white">Total Net Worth = ${fmtGBP(totals.netWorth)}</p>
                        <p class="font-mono text-[11px] text-emerald-300">Current Cash (${fmtGBP0(totals.currentCash)}) + Savings (${fmtGBP0(totals.savings)}) + LISA (${fmtGBP0(totals.lisa)}) + Investments (${fmtGBP0(totals.invest)}) − Credit Cards (${fmtGBP0(totals.debt)})</p>
                    </div>
                    <div>
                        <p class="font-bold text-white mb-1">Why "Liquid Today" (${fmtGBP(totals.liquidNetWorth)}) Is Lower</p>
                        <p>Under UK HMRC rules, withdrawing from a <strong>Lifetime ISA</strong> for anything other than your first home (up to £450k) or retirement incurs a <strong>25% government withdrawal charge</strong> (which claws back the bonus plus 6.25% of your own cash). WealthVault shows your true spendable net worth after that rule.</p>
                    </div>
                    <div class="p-3.5 rounded-2xl bg-sky-500/10 border border-sky-400/20">
                        <p class="font-bold text-sky-300 mb-1">How to Grow It Fastest</p>
                        <p>1. Clear non-0% credit card statements in full each month.<br>2. Capture the £1,000/yr free LISA bonus before 5 April.<br>3. Automate monthly transfers on payday before discretionary spending.</p>
                    </div>
                `;
            } else if (topic === 'isa') {
                const lisaUsed = Number(state.isaTracker.lisaUsed) || 0;
                const lisaLeft = Math.max(0, 4000 - lisaUsed);
                const now = new Date();
                const april5 = new Date(now.getMonth() < 3 || (now.getMonth() === 3 && now.getDate() <= 5) ? now.getFullYear() : now.getFullYear() + 1, 3, 5);
                const monthsLeft = Math.max(1, Math.ceil((april5 - now) / (1000 * 60 * 60 * 24 * 30.4)));
                const perMonthToMax = lisaLeft / monthsLeft;

                badge.textContent = 'UK HMRC ISA & LISA GUIDE';
                title.textContent = 'How Your £20,000 Allowance & 25% Bonus Work';
                body.innerHTML = `
                    <div class="p-3.5 rounded-2xl bg-zinc-900/80 border border-white/10 space-y-1.5">
                        <p class="font-bold text-amber-300">The Two UK Limits (6 April – 5 April)</p>
                        <ul class="list-disc pl-4 space-y-1">
                            <li><strong>Overall ISA Limit:</strong> £20,000 across all ISAs combined (LISA + Stocks &amp; Shares ISA + Cash ISA).</li>
                            <li><strong>Lifetime ISA Sub-Limit:</strong> £4,000 max per tax year (ages 18–39 to open, contribute up to age 50). HMRC adds a <strong>25% bonus</strong> (up to £1,000 free/yr).</li>
                        </ul>
                    </div>
                    <div class="p-3.5 rounded-2xl bg-emerald-500/10 border border-emerald-400/20 space-y-1">
                        <p class="font-bold text-emerald-300">Optional Plan to Max Your 25% Bonus</p>
                        <p>${lisaLeft > 0
                            ? `You have <strong>${fmtGBP(lisaLeft)}</strong> of LISA allowance remaining for ${state.isaTracker.taxYear}. Depositing <strong>${fmtGBP(perMonthToMax)}/mo</strong> over the remaining ${monthsLeft} month(s) before 5 April unlocks the full <strong>${fmtGBP(lisaLeft * 0.25)}</strong> free government bonus.`
                            : `You've maxed out your £4,000 LISA allowance for ${state.isaTracker.taxYear}! Route any additional tax-free savings into a Stocks &amp; Shares ISA or Cash ISA.`}</p>
                    </div>
                `;
            } else if (topic === 'safetospend') {
                const unpaid = state.bills.filter(b => b.type === 'expense' && !b.paid).reduce((s, b) => s + Number(b.amount || 0), 0);
                const qs = state.quickSpends.reduce((s, q) => s + Number(q.amount || 0), 0);
                badge.textContent = 'CASHFLOW FORMULA';
                title.textContent = 'How Safe-to-Spend Is Calculated';
                body.innerHTML = `
                    <div class="p-3.5 rounded-2xl bg-zinc-900/80 border border-white/10 space-y-1.5">
                        <p class="font-mono text-[11px] text-emerald-300">Current Cash (${fmtGBP(totals.currentCash)}) − Unpaid Bills (${fmtGBP(unpaid)}) − Quick Spends (${fmtGBP(qs)}) = ${fmtGBP(totals.currentCash - unpaid - qs)}</p>
                    </div>
                    <div>
                        <p class="font-bold text-white mb-1">Why Savings Pots Are Excluded</p>
                        <p>Your Regular Savers, LISA, and Stocks ISA balances are ring-fenced so you never accidentally spend money earmarked for your goals or emergency buffer.</p>
                    </div>
                    <div class="p-3.5 rounded-2xl bg-teal-500/10 border border-teal-400/20">
                        <p class="font-bold text-teal-300 mb-1">Pro Tip</p>
                        <p>Tap the circle next to each bill on the <strong>Bills</strong> tab as it leaves your current account—Safe-to-Spend automatically updates so bills aren't counted twice.</p>
                    </div>
                `;
            } else if (topic === 'allocation') {
                badge.textContent = 'UK PAYDAY BENCHMARKS';
                title.textContent = 'Recommended Monthly Allocation Targets';
                body.innerHTML = `
                    <div class="p-3.5 rounded-2xl bg-zinc-900/80 border border-white/10 space-y-1.5">
                        <p class="font-bold text-white">The UK 50 / 30 / 20 Payday Framework</p>
                        <ul class="list-disc pl-4 space-y-1">
                            <li><strong>50% Essential Bills:</strong> Rent/mortgage, council tax, utilities, food &amp; minimum debt payments.</li>
                            <li><strong>20%–30% Wealth Building:</strong> Split between <strong>Cash Savings</strong> (Emergency Fund) and <strong>Investments / LISA</strong> (Long-term wealth &amp; house deposit).</li>
                            <li><strong>20%–30% Free Spend:</strong> Guilt-free living, dining, travel &amp; hobbies.</li>
                        </ul>
                    </div>
                    <div class="p-3.5 rounded-2xl bg-amber-500/10 border border-amber-400/20">
                        <p class="font-bold text-amber-300 mb-1">Your Current Split</p>
                        <p>Bills: <strong>${fmtGBP(monthlyExpenses)}</strong> &bull; Cash Savings: <strong>${fmtGBP(cashTransfers)}</strong> &bull; Investments/LISA: <strong>${fmtGBP(investTransfers)}</strong>. Automating transfers on payday ensures you pay yourself first.</p>
                    </div>
                `;
            } else if (topic === 'house') {
                const houseGoal = state.goals[0] ? Number(state.goals[0].target) : 20000;
                const currentDep = totals.lisa + totals.savings;
                const gap = Math.max(0, houseGoal - currentDep);
                const monthlyBuild = Math.max(200, cashTransfers + investTransfers);
                const estMonths = gap > 0 ? Math.ceil(gap / monthlyBuild) : 0;

                badge.textContent = 'UK MORTGAGE & DEPOSIT GUIDE';
                title.textContent = 'How UK House Buying Power Is Calculated';
                body.innerHTML = `
                    <div class="p-3.5 rounded-2xl bg-zinc-900/80 border border-white/10 space-y-1.5">
                        <p class="font-bold text-white">Formula: (Combined Gross Income &times; Multiple) + Usable Deposit</p>
                        <ul class="list-disc pl-4 space-y-1">
                            <li><strong>Borrowing Cap:</strong> UK lenders typically lend <strong>4.5x</strong> combined gross salary (up to 4.75x–5.0x for higher earners/professionals).</li>
                            <li><strong>Usable Deposit:</strong> Your LISA + Savings + Partner Deposit minus <strong>£2,500</strong> set aside for solicitors, searches &amp; survey fees.</li>
                            <li><strong>First-Time Buyer Stamp Duty:</strong> £0 on properties up to £300,000 in England/NI (5% on the portion between £300k–£500k).</li>
                        </ul>
                    </div>
                    <div class="p-3.5 rounded-2xl bg-emerald-500/10 border border-emerald-400/20">
                        <p class="font-bold text-emerald-300 mb-1">Optional Deposit Action Plan</p>
                        <p>${gap > 0
                            ? `You currently have <strong>${fmtGBP(currentDep)}</strong> across LISA &amp; Savings toward a ${fmtGBP0(houseGoal)} target (${fmtGBP0(gap)} remaining). At <strong>${fmtGBP0(monthlyBuild)}/mo</strong> saved + 25% LISA bonuses, you are ~<strong>${estMonths} months</strong> away.`
                            : `Your deposit pot (${fmtGBP(currentDep)}) has already hit your ${fmtGBP0(houseGoal)} target! Focus on keeping credit utilization low before applying for your Agreement in Principle.`}</p>
                    </div>
                `;
            } else if (topic === 'goal_custom' && customGoalId) {
                const g = state.goals.find(x => x.id === customGoalId);
                if (!g) return;
                const { current } = computeGoalProgress(g);
                const target = Number(g.target) || 1;
                const remaining = Math.max(0, target - current);
                const monthsLeft = getMonthsUntilTarget(g.date);
                const suggestedMonthly = monthsLeft && monthsLeft > 0 ? remaining / monthsLeft : Math.max(100, Math.round(monthlySurplus * 0.35));
                const estMonths = remaining > 0 ? Math.ceil(remaining / Math.max(1, suggestedMonthly)) : 0;

                badge.textContent = 'GOAL CALCULATION & PLAN';
                title.textContent = g.name;
                body.innerHTML = `
                    <div class="p-3.5 rounded-2xl bg-zinc-900/80 border border-white/10 space-y-1.5">
                        <p class="font-bold text-white">Progress: ${fmtGBP(current)} of ${fmtGBP(target)} (${Math.min(100, Math.round((current / target) * 100))}%)</p>
                        <p>Remaining needed: <strong class="text-emerald-300">${fmtGBP(remaining)}</strong></p>
                    </div>
                    <div>
                        <p class="font-bold text-white mb-1">How It's Calculated</p>
                        <p>WealthVault sums the live balances of the specific bank accounts you ticked for this goal plus any manual off-ledger amount, then divides the remaining shortfall by the months left until your target date.</p>
                    </div>
                    <div class="p-3.5 rounded-2xl bg-emerald-500/10 border border-emerald-400/20">
                        <p class="font-bold text-emerald-300 mb-1">Optional Savings Plan</p>
                        <p>${remaining > 0
                            ? `Set up a payday standing order of <strong>${fmtGBP(suggestedMonthly)}/mo</strong> into your linked pot(s). You will reach ${fmtGBP(target)} in <strong>${estMonths} month${estMonths === 1 ? '' : 's'}</strong>.`
                            : `Congratulations—this goal is 100% funded! You can raise the target or create a new milestone.`}</p>
                    </div>
                `;
            }

            openModal('explain-modal');
        };

        // ==================== TAILORED DYNAMIC WEALTH INSIGHTS ====================
        window.cycleWealthTip = function () {
            tipIndex++;
            const totals = getTotals();
            const monthlyExpenses = state.bills.filter(b => b.type === 'expense').reduce((s, b) => s + Number(b.amount || 0), 0);
            const runway = monthlyExpenses > 0 ? ((totals.currentCash + totals.savings) / monthlyExpenses).toFixed(1) : '0.0';
            const lisaLeft = Math.max(0, 4000 - (Number(state.isaTracker.lisaUsed) || 0));
            renderSmartInsights(totals, runway, lisaLeft * 0.25);
        };

        function buildTailoredTips(totals, runway, bonusLeft) {
            const namePrefix = state.ownerName ? `${state.ownerName}, ` : '';
            const hasAccounts = state.accounts.length > 0;
            const hasPartner = Number(state.ftbSettings?.partnerIncome || 0) > 0;
            const isShiftWorker = ['contracted_shift', 'non_contracted'].includes(state.paySettings.contractType);
            const tips = [];

            if (!hasAccounts) {
                tips.push({
                    tag: 'STEP 1 • QUICK START',
                    title: `${namePrefix}Add Your Current & Savings Accounts First`,
                    body: 'Tap "+ Add Account" at the top right to log your everyday current account, savings pots, ISAs, and any credit cards. Everything else calculates automatically from there.'
                });
                tips.push({
                    tag: 'KEY WORKER PERK',
                    title: 'Claim Blue Light Card & Public Sector Salary Sacrifice',
                    body: 'NHS, emergency services, teachers, and care workers can save hundreds yearly on groceries, fuel, and holidays via Blue Light Card—and boost pension/tax efficiency.'
                });
                tips.push({
                    tag: 'UK TAX-FREE WEALTH',
                    title: 'Unlock Up to £1,000/Yr Free UK Government LISA Bonus',
                    body: 'If you are saving for your first UK home (up to £450,000) and aged 18–39, a Lifetime ISA adds a 25% HMRC bonus on up to £4,000 saved each tax year.'
                });
                return tips;
            }

            if (totals.lisa > 0 || bonusLeft > 0) {
                tips.push({
                    tag: 'UK LISA STRATEGY',
                    title: `${namePrefix}${fmtGBP0(bonusLeft)} Free 25% HMRC Bonus Still Available`,
                    body: `Every £1,000 deposited into a Lifetime ISA before 5 April earns £250 free from HMRC—beating standard savings rates risk-free.`
                });
            }
            if (isShiftWorker) {
                tips.push({
                    tag: 'KEY WORKER & SHIFT PAY',
                    title: `${namePrefix}Smooth Variable Shift Pay With a "Baseline Budget"`,
                    body: 'Build your monthly bills around your lowest guaranteed shift hours, and route extra unsocial-hours or bank-shift enhancements straight into your Regular Saver or ISA.'
                });
            }
            if (Number(runway) < 3) {
                tips.push({
                    tag: 'SAFETY BUFFER PRIORITY',
                    title: `${namePrefix}Build Your 3-Month Emergency Cushion (${runway} Mos Now)`,
                    body: 'Before locking extra cash into long-term investments, build 3 months of essential bills in an easy-access or Regular Saver pot so unexpected costs never force credit card borrowing.'
                });
            } else {
                tips.push({
                    tag: 'WEALTH ACCELERATION',
                    title: `${namePrefix}Your ${runway}-Month Buffer Is Solid — Put Surplus to Work`,
                    body: 'With 3+ months of bills covered in cash, consider routing extra monthly surplus into tax-free Stocks & Shares ISAs or maxing out your LISA allowance.'
                });
            }
            if (totals.debt > 0) {
                tips.push({
                    tag: 'CREDIT SCORE & UTILISATION',
                    title: 'Keep Credit Card Utilisation Under 25% Before Statement Date',
                    body: `You have ${fmtGBP(totals.debt)} across credit cards. Paying down statement balances a few days early keeps reported utilisation low and strengthens mortgage readiness.`
                });
            }
            if (hasPartner) {
                tips.push({
                    tag: 'COUPLE / JOINT BUYING',
                    title: 'Double Your Tax-Free Allowances as a Couple',
                    body: 'Each UK adult gets their own £20,000 ISA allowance (and £4,000 LISA cap if eligible)—meaning two partners can shelter up to £40,000/yr and claim up to £2,000/yr in combined LISA bonuses.'
                });
            } else {
                tips.push({
                    tag: 'HMRC TAX-FREE INTEREST',
                    title: 'Protect Savings Interest With UK ISA Wrappers',
                    body: 'Basic-rate taxpayers have a £1,000 Personal Savings Allowance (£500 higher-rate). Keeping high-yield pots inside Cash or Stocks ISAs shields interest permanently.'
                });
            }
            return tips;
        }

        function renderSmartInsights(totals, runway, bonusLeft) {
            const spotlightEl = document.getElementById('spotlight-tip-box');
            const list = document.getElementById('smart-insights-list');

            const tailoredTips = buildTailoredTips(totals, runway, bonusLeft);
            const activeTip = tailoredTips[tipIndex % tailoredTips.length];
            spotlightEl.innerHTML = `
                <div class="flex items-center justify-between gap-2 mb-1">
                    <span class="px-2 py-0.5 rounded-md bg-emerald-400/15 text-[9px] font-extrabold uppercase tracking-wider text-emerald-300">${activeTip.tag}</span>
                    <span class="text-[10px] text-zinc-400">Tip ${(tipIndex % tailoredTips.length) + 1} of ${tailoredTips.length}</span>
                </div>
                <p class="text-xs font-bold text-white">${activeTip.title}</p>
                <p class="text-[11px] text-zinc-300 mt-1 leading-relaxed">${activeTip.body}</p>
            `;

            const insights = [];
            if (state.accounts.length === 0) {
                insights.push({
                    titleClass: 'text-teal-300',
                    title: 'Clean Slate Active — Ready for Your Numbers',
                    body: 'This vault is completely private to your browser/Vault ID. Share this HTML file freely—everyone who opens it gets their own blank vault automatically.'
                });
            } else {
                if (bonusLeft > 0) {
                    insights.push({
                        titleClass: 'text-amber-300',
                        title: `${fmtGBP(bonusLeft)} Free UK Government Bonus Available`,
                        body: `Contributing your remaining Lifetime ISA allowance before 5 April unlocks ${fmtGBP(bonusLeft)} in guaranteed 25% HMRC top-up.`
                    });
                }
                if (Number(runway) >= 3) {
                    insights.push({
                        titleClass: 'text-emerald-300',
                        title: `Strong ${runway}-Month Emergency Runway`,
                        body: `Your liquid cash & savings cover ${runway} months of essential bills—above the 3-month UK safety benchmark.`
                    });
                } else {
                    insights.push({
                        titleClass: 'text-sky-300',
                        title: `Emergency Buffer at ${runway} Months (Target: 3.0+ Mos)`,
                        body: `Tap the ? icon on Savings Accounts to see a tailored monthly plan to reach a 3-month safety buffer.`
                    });
                }
                if (totals.debt > 0) {
                    const debtRatio = totals.netWorth > 0 ? Math.round((totals.debt / (totals.netWorth + totals.debt)) * 100) : 0;
                    insights.push({
                        titleClass: 'text-zinc-200',
                        title: `Debt-to-Asset Ratio: ${debtRatio}% (${fmtGBP(totals.debt)} Cards)`,
                        body: `Keep automated monthly payments running on 0% cards and clear reward cards in full so interest stays at £0.`
                    });
                }
            }

            list.innerHTML = insights.map(ins => `
                <div class="p-3.5 rounded-2xl bg-zinc-900/70 border border-white/[0.06]">
                    <p class="text-xs font-bold ${ins.titleClass}">${ins.title}</p>
                    <p class="text-[11px] text-zinc-400 mt-1 leading-relaxed">${ins.body}</p>
                </div>
            `).join('');
        }

        function renderAll() {
            const totals = getTotals();
            const hourly = getHourlyRate();

            const titleEl = document.getElementById('app-vault-title');
            titleEl.textContent = state.ownerName ? `${state.ownerName}'s Vault` : 'WealthVault';

            const isBlank = state.accounts.length === 0 && state.bills.length === 0 && (Number(state.paySettings.basePay) || 0) === 0;
            document.getElementById('welcome-setup-banner').classList.toggle('hidden', !isBlank);

            document.getElementById('kpi-networth').textContent = fmtGBP(totals.netWorth);
            document.getElementById('kpi-liquid-networth').textContent = fmtGBP(totals.liquidNetWorth);
            const hrsWrap = document.getElementById('kpi-networth-hours-wrap');
            if (hourly !== null) {
                hrsWrap.classList.remove('hidden');
                document.getElementById('kpi-networth-hours').textContent = `${Math.round(Math.max(0, totals.netWorth) / hourly)} hrs`;
            } else {
                hrsWrap.classList.add('hidden');
            }

            document.getElementById('kpi-current-cash').textContent = fmtGBP(totals.currentCash);
            document.getElementById('kpi-savings').textContent = fmtGBP(totals.savings);
            document.getElementById('kpi-lisa').textContent = fmtGBP(totals.lisa);
            document.getElementById('kpi-invest').textContent = fmtGBP(totals.invest);
            document.getElementById('kpi-debt').textContent = fmtGBP(totals.debt);

            document.getElementById('card-lisa').style.display = totals.lisa > 0 ? 'flex' : 'none';

            const milestones = [1000, 2500, 5000, 10000, 15000, 20000, 25000, 30000, 50000, 75000, 100000];
            const nextMs = milestones.find(m => m > totals.netWorth) || 150000;
            const msPct = Math.min(100, Math.max(0, Math.round((totals.netWorth / nextMs) * 100)));
            document.getElementById('milestone-target-label').textContent = fmtGBP(nextMs);
            document.getElementById('milestone-pct-label').textContent = `${msPct}%`;
            document.getElementById('milestone-bar').style.width = `${msPct}%`;

            const monthlyExpenses = state.bills.filter(b => b.type === 'expense').reduce((s, b) => s + Number(b.amount || 0), 0);
            const unpaidExpenses = state.bills.filter(b => b.type === 'expense' && !b.paid).reduce((s, b) => s + Number(b.amount || 0), 0);
            const runway = monthlyExpenses > 0 ? ((totals.currentCash + totals.savings) / monthlyExpenses).toFixed(1) : '0.0';
            document.getElementById('kpi-runway').textContent = `${runway} mos runway`;

            const activeTY = state.isaTracker.taxYear || getCurrentUkTaxYear();
            document.getElementById('uk-tax-year-label').textContent = activeTY;
            document.getElementById('lisa-ty-inline').textContent = activeTY;
            const lisaUsed = Math.max(0, Number(state.isaTracker.lisaUsed) || 0);
            const otherUsed = Math.max(0, Number(state.isaTracker.otherIsaUsed) || 0);
            const totalIsaUsed = lisaUsed + otherUsed;
            const isaRem = Math.max(0, 20000 - totalIsaUsed);
            document.getElementById('isa-total-used').textContent = fmtGBP(totalIsaUsed);
            document.getElementById('isa-total-rem').textContent = `${fmtGBP0(isaRem)} left`;
            document.getElementById('isa-total-bar').style.width = `${Math.min(100, (totalIsaUsed / 20000) * 100)}%`;

            const lisaRem = Math.max(0, 4000 - lisaUsed);
            const bonusLeft = lisaRem * 0.25;
            document.getElementById('lisa-used-label').textContent = fmtGBP(lisaUsed);
            document.getElementById('lisa-cap-bar').style.width = `${Math.min(100, (lisaUsed / 4000) * 100)}%`;
            document.getElementById('lisa-bonus-left').textContent = fmtGBP(bonusLeft);
            const priorLisaPot = Math.max(0, totals.lisa - (lisaUsed * 1.25));
            document.getElementById('lisa-prior-note').textContent = priorLisaPot > 0
                ? `Prior years pot: ${fmtGBP(priorLisaPot)}`
                : 'Auto-resets 6 April';

            renderCustomCards();
            renderBillsAndPayday(totals, hourly, monthlyExpenses, unpaidExpenses);

            const quickSpendSum = state.quickSpends.reduce((s, q) => s + Number(q.amount || 0), 0);
            const safeCash = totals.currentCash - unpaidExpenses - quickSpendSum;
            document.getElementById('wealth-pulse-text').innerHTML = `<strong class="text-white">Wealth Pulse:</strong> You have <span class="text-emerald-300 font-bold sensitive">${fmtGBP(safeCash)}</span> safe-to-spend &amp; <span class="text-amber-300 font-bold">${fmtGBP0(bonusLeft)}</span> free LISA bonus left this tax year.`;

            renderSmartInsights(totals, runway, bonusLeft);
            renderAccounts();
            renderGoals();
            renderOverviewCharts(totals, monthlyExpenses);
            renderForecast();

            document.querySelectorAll('.sensitive').forEach(el => {
                el.classList.toggle('privacy-blur', privacyMode);
            });
        }

        function renderCustomCards() {
            const container = document.getElementById('custom-cards-container');
            container.innerHTML = '';
            state.customCards.forEach((cc, idx) => {
                const acc = state.accounts.find(a => a.id === cc.accountId);
                const val = acc ? Number(acc.balance) : 0;
                const div = document.createElement('div');
                div.className = 'app-card rounded-3xl p-5 flex items-center justify-between gap-3 relative';
                div.innerHTML = `
                    <div>
                        <p class="text-[11px] font-bold uppercase tracking-widest text-zinc-400">${cc.title}</p>
                        <p class="font-display font-extrabold text-3xl text-teal-300 tabular-nums mt-1.5 sensitive">${fmtGBP(val)}</p>
                        <p class="text-xs text-zinc-400 mt-1.5">${cc.subtitle || (acc ? acc.name : 'Linked Pot')}</p>
                    </div>
                    <button onclick="removeCustomCard(${idx})" class="w-8 h-8 rounded-full bg-zinc-900 hover:bg-rose-500/20 text-zinc-400 hover:text-rose-400 flex items-center justify-center text-sm">&times;</button>
                `;
                container.appendChild(div);
            });
        }

        function renderBillsAndPayday(totals, hourly, monthlyExpenses, unpaidExpenses) {
            const payday = getNextPaydayInfo();
            document.getElementById('payday-countdown-badge').textContent = payday.diffDays === 0 ? 'Payday Today!' : `Payday in ${payday.diffDays}d`;
            document.getElementById('next-payday-date-label').textContent = payday.label;

            const cashTransfers = state.bills.filter(b => b.type === 'transfer').reduce((s, b) => s + Number(b.amount || 0), 0);
            const investTransfers = state.bills.filter(b => b.type === 'investment').reduce((s, b) => s + Number(b.amount || 0), 0);
            const totalWealthSaved = cashTransfers + investTransfers;
            const basePay = Number(state.paySettings.basePay) || 0;
            const savingsRate = basePay > 0 ? Math.round((totalWealthSaved / basePay) * 100) : 0;

            const quickSpendSum = state.quickSpends.reduce((s, q) => s + Number(q.amount || 0), 0);
            const safeToSpend = totals.currentCash - unpaidExpenses - quickSpendSum;

            document.getElementById('bill-safe-to-spend').textContent = fmtGBP(safeToSpend);
            document.getElementById('bill-safe-hours').textContent = hourly !== null
                ? `Equals ${Math.round(Math.max(0, safeToSpend) / hourly)} hrs of work remaining before payday`
                : 'Current account cash minus unpaid bills & quick spends';
            document.getElementById('bill-total-expenses').textContent = `${fmtGBP0(unpaidExpenses)} / ${fmtGBP0(monthlyExpenses)}`;
            document.getElementById('bill-total-transfers').textContent = fmtGBP(totalWealthSaved);
            document.getElementById('bill-savings-rate').textContent = `${savingsRate}%`;

            const cType = state.paySettings.contractType || 'contracted_fixed';
            const hMode = state.paySettings.hoursMode || 'weekly_hours';
            const mode = state.paySettings.paydayMode || 'last_working_day';
            const isSalaried = cType === 'salaried_no_hours';
            const isNonContractual = cType === 'non_contracted';

            document.getElementById('input-contract-type').value = cType;
            document.getElementById('input-base-pay').value = basePay || '';
            document.getElementById('base-pay-label').textContent = mode === 'weekly_friday' ? 'Weekly Take-Home (£)' : 'Monthly Take-Home (£)';
            document.getElementById('input-hours-mode').value = hMode;
            document.getElementById('input-monthly-hours').value = state.paySettings.monthlyHours || 160;
            document.getElementById('input-weekly-hours').value = state.paySettings.weeklyHours || 37.5;
            document.getElementById('input-shifts-per-week').value = state.paySettings.shiftsPerWeek || 4;
            document.getElementById('input-weekly-shift-len').value = state.paySettings.weeklyShiftLen || 10;
            document.getElementById('input-shift-on').value = state.paySettings.shiftDaysOn || 5;
            document.getElementById('input-shift-off').value = state.paySettings.shiftDaysOff || 2;
            document.getElementById('input-shift-len').value = state.paySettings.shiftLength || 8;
            document.getElementById('input-actual-month-hours').value = state.paySettings.actualMonthHours || '';
            document.getElementById('input-payday-mode').value = mode;
            document.getElementById('input-payday-day').value = state.paySettings.paydayDay || 28;

            document.getElementById('hours-mode-col').classList.toggle('hidden', isSalaried);
            document.getElementById('shift-roster-row').classList.toggle('hidden', isSalaried || hMode !== 'shift_roster');
            document.getElementById('weekly-shifts-row').classList.toggle('hidden', isSalaried || hMode !== 'weekly_shifts');
            document.getElementById('weekly-hours-row').classList.toggle('hidden', isSalaried || hMode !== 'weekly_hours');
            document.getElementById('fixed-hours-row').classList.toggle('hidden', isSalaried || hMode !== 'fixed');
            document.getElementById('variable-hours-row').classList.toggle('hidden', isSalaried || !isNonContractual);
            document.getElementById('specific-payday-row').classList.toggle('hidden', mode !== 'specific_date' && mode !== 'every_4_weeks');

            const eff = getEffectiveMonthlyHours();
            if (!isSalaried) {
                if (hMode === 'shift_roster' && eff.avgShifts) {
                    document.getElementById('shift-calc-summary').textContent = `${state.paySettings.shiftDaysOn || 5} on / ${state.paySettings.shiftDaysOff || 2} off ≈ ${eff.avgShifts.toFixed(1)} shifts (${eff.baseHours.toFixed(1)} hrs)`;
                    document.getElementById('total-monthly-hours-pill').textContent = `Total: ${eff.totalHours.toFixed(1)} hrs/mo`;
                } else if (hMode === 'weekly_shifts') {
                    const spw = state.paySettings.shiftsPerWeek || 4;
                    const wlen = state.paySettings.weeklyShiftLen || 10;
                    document.getElementById('weekly-shifts-summary').textContent = `${spw} shifts/wk × ${wlen}h ≈ ${eff.totalHours.toFixed(1)} hrs/mo`;
                }
                document.getElementById('hourly-rate-badge').textContent = hourly !== null ? `${fmtGBP(hourly)}/hr net` : 'Enter pay';
            } else {
                document.getElementById('hourly-rate-badge').textContent = 'Salaried Mode';
            }

            // 4-Way Monthly Payday Allocation Plan
            const freeSpend = Math.max(0, basePay - monthlyExpenses - cashTransfers - investTransfers);
            const denom = Math.max(1, basePay, monthlyExpenses + cashTransfers + investTransfers);
            const billsPct = basePay > 0 || monthlyExpenses > 0 ? Math.round((monthlyExpenses / denom) * 100) : 0;
            const savingsPct = basePay > 0 || cashTransfers > 0 ? Math.round((cashTransfers / denom) * 100) : 0;
            const investPct = basePay > 0 || investTransfers > 0 ? Math.round((investTransfers / denom) * 100) : 0;
            const freePct = basePay > 0 ? Math.max(0, 100 - billsPct - savingsPct - investPct) : 0;

            document.getElementById('alloc-base-subtitle').textContent = `How your ${fmtGBP(basePay)} take-home is allocated`;
            document.getElementById('alloc-amt-bills').textContent = fmtGBP(monthlyExpenses);
            document.getElementById('alloc-amt-savings').textContent = fmtGBP(cashTransfers);
            document.getElementById('alloc-amt-invest').textContent = fmtGBP(investTransfers);
            document.getElementById('alloc-amt-free').textContent = fmtGBP(freeSpend);
            document.getElementById('alloc-pct-bills').textContent = `${billsPct}%`;
            document.getElementById('alloc-pct-savings').textContent = `${savingsPct}%`;
            document.getElementById('alloc-pct-invest').textContent = `${investPct}%`;
            document.getElementById('alloc-pct-free').textContent = `${freePct}%`;
            document.getElementById('alloc-bar-bills').style.width = `${billsPct}%`;
            document.getElementById('alloc-bar-savings').style.width = `${savingsPct}%`;
            document.getElementById('alloc-bar-invest').style.width = `${investPct}%`;
            document.getElementById('alloc-bar-free').style.width = `${freePct}%`;

            const totalWealthPct = savingsPct + investPct;
            const overBudget = (monthlyExpenses + totalWealthSaved) > basePay && basePay > 0;
            const allocBadge = document.getElementById('alloc-health-badge');
            allocBadge.textContent = basePay === 0 ? 'Set Take-Home' : (overBudget ? 'Over Base Pay' : `${totalWealthPct}% Wealth Rate`);
            allocBadge.className = overBudget
                ? 'px-2.5 py-1 rounded-xl bg-rose-500/15 border border-rose-400/30 text-[11px] font-bold text-rose-300'
                : 'px-2.5 py-1 rounded-xl bg-emerald-400/10 border border-emerald-300/25 text-[11px] font-bold text-emerald-300';

            const tipBox = document.getElementById('alloc-coaching-tip');
            if (basePay === 0) {
                tipBox.innerHTML = `<strong class="text-teal-300">Getting Started:</strong> Enter your monthly take-home pay above and add your bills &amp; savings transfers below to see your live 50/30/20 allocation.`;
            } else if (overBudget) {
                tipBox.innerHTML = `<strong class="text-rose-300">Allocation Tip:</strong> Your bills + transfers exceed your base pay by <strong>${fmtGBP((monthlyExpenses + totalWealthSaved) - basePay)}</strong>. Trim discretionary transfers slightly or cover the gap from extra shifts.`;
            } else if (totalWealthPct >= 20) {
                tipBox.innerHTML = `<strong class="text-emerald-300">Strong Allocation (${totalWealthPct}% Saved &amp; Invested):</strong> You're hitting or beating the UK 20% wealth-building benchmark—putting <strong>${fmtGBP(investTransfers)}/mo</strong> into investments/LISA and <strong>${fmtGBP(cashTransfers)}/mo</strong> into cash savings.`;
            } else {
                tipBox.innerHTML = `<strong class="text-teal-300">Allocation Guidance:</strong> Aim for <strong>50% Bills / 20%+ Savings &amp; Investments / 30% Free Spend</strong>. Even routing £50/mo into a LISA adds £150/yr in free government bonus.`;
            }

            // 60-Second Payday Ritual
            const ritualSteps = [
                'Log monthly payslip gross & net take-home',
                'Verify cash savings & investment/LISA standing orders',
                'Reset paid bill checkmarks for the new pay cycle',
                'Tap Camera icon to record monthly Net Worth snapshot'
            ];
            const ritualList = document.getElementById('payday-ritual-list');
            ritualList.innerHTML = '';
            ritualSteps.forEach((step, i) => {
                const checked = !!state.ritualChecks[i];
                const btn = document.createElement('button');
                btn.onclick = () => toggleRitual(i);
                btn.className = `w-full flex items-center gap-3 p-2.5 rounded-xl border text-left transition ${checked ? 'bg-emerald-500/10 border-emerald-400/25 text-zinc-500 line-through' : 'bg-zinc-900/70 border-white/[0.06] text-zinc-200'}`;
                btn.innerHTML = `
                    <span class="w-5 h-5 rounded-md flex items-center justify-center text-xs font-bold ${checked ? 'bg-emerald-400 text-zinc-950' : 'border border-zinc-600'}">${checked ? '✓' : ''}</span>
                    <span class="text-xs flex-1">${step}</span>
                `;
                ritualList.appendChild(btn);
            });

            // Bills, Savings & Investment Transfers List
            const billsList = document.getElementById('bills-list');
            billsList.innerHTML = '';
            if (!state.bills.length) {
                billsList.innerHTML = '<p class="text-xs text-zinc-400 text-center py-4">No bills or auto-transfers added yet. Tap <strong>+ Add Item</strong> above.</p>';
            }
            [...state.bills].sort((a, b) => a.day - b.day).forEach(b => {
                const isInvest = b.type === 'investment';
                const isTransfer = b.type === 'transfer';
                const isPaid = !!b.paid;
                const hrsStr = hourly !== null ? ` &bull; ${(Number(b.amount) / hourly).toFixed(1)} hrs` : '';
                const badgeStyle = isInvest
                    ? 'bg-amber-400/10 text-amber-300'
                    : (isTransfer ? 'bg-emerald-400/10 text-emerald-300' : 'bg-rose-500/10 text-rose-400');
                const typeLabel = isInvest ? 'Investment / LISA' : (isTransfer ? 'Cash Savings' : 'Monthly Bill');
                const amtColor = isInvest ? 'text-amber-300' : (isTransfer ? 'text-emerald-300' : 'text-white');

                const div = document.createElement('div');
                div.className = `flex items-center justify-between gap-2.5 p-3 rounded-2xl border transition ${isPaid ? 'bg-zinc-950/60 border-white/[0.04] opacity-65' : 'bg-zinc-900/70 hover:bg-zinc-900 border-white/[0.06]'}`;
                div.innerHTML = `
                    <button type="button" onclick="toggleBillPaid('${b.id}')" title="Mark paid / unpaid" class="w-6 h-6 rounded-full flex items-center justify-center text-xs font-extrabold shrink-0 transition ${isPaid ? 'bg-emerald-400 text-slate-950' : 'border border-zinc-600 hover:border-emerald-300 text-transparent'}">✓</button>
                    <div onclick="openBillModal('${b.id}')" class="flex items-center gap-3 flex-1 min-w-0 cursor-pointer">
                        <span class="w-8 h-8 rounded-xl ${badgeStyle} flex items-center justify-center text-[11px] font-bold shrink-0">${b.day}th</span>
                        <div class="min-w-0">
                            <p class="text-xs font-bold truncate ${isPaid ? 'line-through text-zinc-400' : 'text-white'}">${b.name}</p>
                            <p class="text-[11px] text-zinc-400 truncate">${isPaid ? 'Completed this cycle' : typeLabel}${hrsStr}</p>
                        </div>
                    </div>
                    <span onclick="openBillModal('${b.id}')" class="text-sm font-bold tabular-nums sensitive cursor-pointer shrink-0 ${isPaid ? 'line-through text-zinc-500' : amtColor}">${fmtGBP(b.amount)}</span>
                `;
                billsList.appendChild(div);
            });

            // Quick Spends
            document.getElementById('quick-spend-total').textContent = fmtGBP(quickSpendSum);
            const qsList = document.getElementById('quick-spends-list');
            qsList.innerHTML = '';
            state.quickSpends.forEach((q, idx) => {
                const hrsStr = hourly !== null ? ` <span class="text-zinc-500">(${(Number(q.amount) / hourly).toFixed(1)} hrs)</span>` : '';
                const row = document.createElement('div');
                row.className = 'flex items-center justify-between px-3 py-2 rounded-xl bg-zinc-900/50 text-xs';
                row.innerHTML = `
                    <span class="text-zinc-300">${q.name}${hrsStr}</span>
                    <div class="flex items-center gap-2.5">
                        <span class="font-bold text-rose-400 tabular-nums sensitive">-${fmtGBP(q.amount)}</span>
                        <button onclick="removeQuickSpend(${idx})" class="text-zinc-500 hover:text-rose-400">&times;</button>
                    </div>
                `;
                qsList.appendChild(row);
            });

            // UK Tax-Year Payslip History (6 April – 5 April)
            const tyStats = getTaxYearPayslipStats();
            const currentTY = getCurrentUkTaxYear();
            document.getElementById('payslip-ty-badge').textContent = currentTY;
            document.getElementById('payslip-ty-label-sub').textContent = currentTY;
            document.getElementById('payslip-ytd-net').textContent = fmtGBP(tyStats.ytdNet);
            document.getElementById('payslip-ty-avg').textContent = `${fmtGBP(tyStats.avgNet)}/mo`;
            document.getElementById('payslip-box-ytd-net').textContent = fmtGBP(tyStats.ytdNet);
            document.getElementById('payslip-ytd-gross').textContent = fmtGBP(tyStats.ytdGross);
            document.getElementById('payslip-alltime-net').textContent = fmtGBP(tyStats.allTimeNet);

            const psList = document.getElementById('payslips-list');
            psList.innerHTML = '';
            [...state.payslips]
                .sort((a, b) => (b.month || '').localeCompare(a.month || ''))
                .forEach(p => {
                    const inTy = isInActiveUkTaxYear(p.month);
                    const row = document.createElement('div');
                    row.className = 'flex items-center justify-between gap-2 px-3 py-2 rounded-xl bg-zinc-900/60 text-xs';
                    row.innerHTML = `
                        <div class="flex items-center gap-2 min-w-0">
                            <span class="font-semibold text-zinc-300">${p.month}</span>
                            ${inTy ? '<span class="px-1.5 py-0.5 rounded bg-emerald-400/10 text-[9px] font-bold text-emerald-300">TY</span>' : ''}
                        </div>
                        <span class="text-zinc-400 sensitive">Gross: ${fmtGBP(p.gross)}</span>
                        <div class="flex items-center gap-2.5 shrink-0">
                            <span class="font-bold text-emerald-300 sensitive">Net: ${fmtGBP(p.net)}</span>
                            <button type="button" onclick="removePayslip('${p.id}')" title="Delete payslip" class="w-6 h-6 rounded-lg bg-zinc-800 hover:bg-rose-500/20 text-zinc-400 hover:text-rose-400 flex items-center justify-center font-bold transition">&times;</button>
                        </div>
                    `;
                    psList.appendChild(row);
                });
        }

        function renderAccounts() {
            const list = document.getElementById('accounts-list');
            list.innerHTML = '';
            const filtered = accountFilter === 'all' ? state.accounts : state.accounts.filter(a => a.category === accountFilter);

            if (!filtered.length) {
                list.innerHTML = `
                    <div class="app-card rounded-3xl p-6 text-center space-y-2.5">
                        <p class="font-display font-bold text-sm text-white">No accounts in this view yet</p>
                        <p class="text-xs text-zinc-400">Add your current account, savings pots, ISAs, or credit cards to track everything in one place.</p>
                        <button onclick="openAccountModal()" class="px-4 py-2 rounded-xl bg-emerald-300 text-xs font-extrabold text-slate-950">+ Add Account</button>
                    </div>
                `;
                return;
            }

            const badgeStyles = {
                'Current Cash': 'bg-sky-400/10 text-sky-300',
                'Savings': 'bg-emerald-400/10 text-emerald-300',
                'Lifetime ISA': 'bg-amber-400/10 text-amber-300',
                'Investments': 'bg-white/10 text-zinc-200',
                'Credit Card / Debt': 'bg-rose-500/10 text-rose-400'
            };

            filtered.forEach(acc => {
                const isDebt = acc.category === 'Credit Card / Debt';
                const badgeClass = badgeStyles[acc.category] || 'bg-sky-400/10 text-sky-300';
                const card = document.createElement('div');
                card.className = 'app-card rounded-2xl p-4 flex items-center justify-between gap-3 hover:border-emerald-300/30 transition';
                card.innerHTML = `
                    <div onclick="openAccountModal('${acc.id}')" class="cursor-pointer flex-1 min-w-0">
                        <div class="flex items-center gap-2">
                            <span class="px-2 py-0.5 rounded-md text-[10px] font-bold ${badgeClass}">${acc.category}</span>
                        </div>
                        <p class="font-bold text-sm text-white mt-1.5 truncate">${acc.name}</p>
                        <p class="text-[11px] text-zinc-400 mt-0.5 truncate">${acc.note || 'Tap name to edit details'}</p>
                    </div>
                    <div class="text-right shrink-0">
                        <div class="flex items-center justify-end gap-1">
                            <span class="text-xs font-bold ${isDebt ? 'text-rose-400' : 'text-zinc-400'}">${isDebt ? '-£' : '£'}</span>
                            <input type="number" step="0.01" value="${Number(acc.balance).toFixed(2)}"
                                onchange="inlineUpdateBalance('${acc.id}', this.value)"
                                onkeydown="if(event.key==='Enter'){this.blur();}"
                                class="w-28 px-2.5 py-1.5 rounded-xl bg-zinc-950/90 border border-white/10 focus:border-emerald-300 outline-none font-display font-extrabold text-base text-right tabular-nums sensitive ${isDebt ? 'text-rose-400' : 'text-white'}">
                        </div>
                        <button onclick="openAccountModal('${acc.id}')" class="text-[10px] text-emerald-300/80 hover:text-emerald-300 font-semibold mt-1">Details &rsaquo;</button>
                    </div>
                `;
                list.appendChild(card);
            });
        }

        window.inlineUpdateBalance = function (id, rawVal) {
            const acc = state.accounts.find(a => a.id === id);
            if (!acc) return;
            const parsed = parseFloat(rawVal);
            acc.balance = Number.isFinite(parsed) ? parsed : 0;
            persistState();
            renderAll();
            showToast(`${acc.name} updated`);
        };

        function getMonthsUntilTarget(ym) {
            if (!ym || ym.length < 7) return null;
            const [y, m] = ym.split('-').map(Number);
            const now = new Date();
            return (y - now.getFullYear()) * 12 + (m - (now.getMonth() + 1));
        }

        function renderGoals() {
            const list = document.getElementById('goals-list');
            list.innerHTML = '';
            if (!state.goals.length) {
                list.innerHTML = `
                    <div class="app-card rounded-3xl p-6 text-center space-y-2.5">
                        <p class="font-display font-bold text-sm text-white">No savings goals yet</p>
                        <p class="text-xs text-zinc-400">Create a goal for your Emergency Fund, First Home Deposit, Wedding, or Holiday and link it directly to your bank pots.</p>
                        <button onclick="openGoalModal()" class="px-4 py-2 rounded-xl bg-emerald-300 text-xs font-extrabold text-slate-950">+ Create First Goal</button>
                    </div>
                `;
                return;
            }
            state.goals.forEach(g => {
                const { current, manual, linkedNames } = computeGoalProgress(g);
                const target = Number(g.target) || 1;
                const remaining = Math.max(0, target - current);
                const pct = Math.min(100, Math.round((current / target) * 100));
                const monthsLeft = getMonthsUntilTarget(g.date);

                let paceBadge = '';
                if (remaining === 0) {
                    paceBadge = '<span class="text-emerald-300 font-semibold">Goal reached!</span>';
                } else if (monthsLeft !== null && monthsLeft > 0) {
                    const perMonth = remaining / monthsLeft;
                    paceBadge = `<span class="text-teal-300 font-semibold">${fmtGBP0(perMonth)}/mo needed (${monthsLeft}m left)</span>`;
                } else if (monthsLeft !== null && monthsLeft <= 0) {
                    paceBadge = `<span class="text-amber-300 font-semibold">${fmtGBP0(remaining)} left to go</span>`;
                }

                const pills = [
                    ...linkedNames.map(n => `<span class="px-2 py-0.5 rounded-md bg-zinc-900 border border-white/10 text-[10px] text-zinc-300">${n}</span>`),
                    ...(manual > 0 ? [`<span class="px-2 py-0.5 rounded-md bg-teal-400/10 border border-teal-300/25 text-[10px] text-teal-300">+${fmtGBP0(manual)} Manual</span>`] : [])
                ];

                const div = document.createElement('div');
                div.className = 'app-card rounded-3xl p-5 hover:border-emerald-300/30 transition space-y-2.5';
                div.innerHTML = `
                    <div class="flex items-start justify-between gap-2">
                        <div onclick="openGoalModal('${g.id}')" class="cursor-pointer flex-1 min-w-0">
                            <h3 class="font-display font-bold text-base text-white">${g.name}</h3>
                            <p class="text-[11px] text-zinc-400">Target Date: ${g.date || 'Flexible'} ${paceBadge ? '&bull; ' + paceBadge : ''}</p>
                        </div>
                        <div class="flex items-center gap-1.5 shrink-0">
                            <button type="button" onclick="openExplainModal('goal_custom', '${g.id}')" class="px-2 py-1 rounded-xl bg-zinc-900 border border-white/10 text-[10px] font-bold text-teal-300 hover:bg-zinc-800">? Plan</button>
                            <span onclick="openGoalModal('${g.id}')" class="px-2.5 py-1 rounded-xl bg-emerald-400/10 text-xs font-extrabold text-emerald-300 cursor-pointer">${pct}%</span>
                        </div>
                    </div>
                    <div onclick="openGoalModal('${g.id}')" class="cursor-pointer">
                        <div class="flex justify-between text-xs mb-1.5">
                            <span class="font-bold text-white tabular-nums sensitive">${fmtGBP(current)}</span>
                            <span class="text-zinc-400 tabular-nums sensitive">of ${fmtGBP(target)}</span>
                        </div>
                        <div class="w-full h-2.5 rounded-full bg-zinc-900 overflow-hidden">
                            <div class="h-full rounded-full bg-gradient-to-r from-[#2dd4bf] via-[#6ee7b7] to-emerald-300" style="width: ${pct}%"></div>
                        </div>
                    </div>
                    <div onclick="openGoalModal('${g.id}')" class="flex flex-wrap gap-1.5 pt-0.5 cursor-pointer">
                        ${pills.length ? pills.join('') : '<span class="text-[10px] text-amber-300">Tap to link bank pots or manual amount</span>'}
                    </div>
                `;
                list.appendChild(div);
            });
        }

        function renderOverviewCharts(totals, monthlyExpenses) {
            const ctxAlloc = document.getElementById('allocationChart').getContext('2d');
            if (allocationChart) allocationChart.destroy();
            const hasAssets = (totals.currentCash + totals.savings + totals.lisa + totals.invest) > 0;
            allocationChart = new Chart(ctxAlloc, {
                type: 'doughnut',
                data: {
                    labels: hasAssets ? ['Current Cash', 'Savings', 'Lifetime ISA', 'Investments'] : ['No Assets Yet'],
                    datasets: [{
                        data: hasAssets ? [totals.currentCash, totals.savings, totals.lisa, totals.invest] : [1],
                        backgroundColor: hasAssets ? ['#38bdf8', '#34d399', '#fbbf24', '#a5f3fc'] : ['#27272a'],
                        borderWidth: 0
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    cutout: '70%',
                    plugins: {
                        legend: { position: 'bottom', labels: { color: '#a1a1aa', font: { size: 11 } } }
                    }
                }
            });

            const ctxHist = document.getElementById('historyChart').getContext('2d');
            if (historyChart) historyChart.destroy();
            const snaps = state.snapshots.length
                ? state.snapshots
                : [{ date: 'Now', netWorth: totals.netWorth, currentCash: totals.currentCash, savings: totals.savings, investAndLisa: totals.invest + totals.lisa, debt: totals.debt }];

            historyChart = new Chart(ctxHist, {
                type: 'line',
                data: {
                    labels: snaps.map(s => s.date),
                    datasets: [{
                        label: 'Net Worth (£)',
                        data: snaps.map(s => s.netWorth),
                        borderColor: '#6ee7b7',
                        backgroundColor: 'rgba(110, 231, 183, 0.14)',
                        fill: true,
                        tension: 0.35,
                        pointRadius: 3
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { display: false } },
                    scales: {
                        x: { ticks: { color: '#71717a', font: { size: 10 } }, grid: { display: false } },
                        y: { ticks: { color: '#71717a', font: { size: 10 } }, grid: { color: 'rgba(255,255,255,0.04)' } }
                    }
                }
            });

            const ctxCat = document.getElementById('categoryHistoryChart').getContext('2d');
            if (categoryHistoryChart) categoryHistoryChart.destroy();
            categoryHistoryChart = new Chart(ctxCat, {
                type: 'line',
                data: {
                    labels: snaps.map(s => s.date),
                    datasets: [
                        {
                            label: 'Cash',
                            data: snaps.map(s => s.currentCash ?? null),
                            borderColor: '#10b981',
                            backgroundColor: '#10b981',
                            tension: 0.35,
                            pointRadius: 3,
                            borderWidth: 2.5
                        },
                        {
                            label: 'Savings',
                            data: snaps.map(s => s.savings ?? null),
                            borderColor: '#f59e0b',
                            backgroundColor: '#f59e0b',
                            tension: 0.35,
                            pointRadius: 3,
                            borderWidth: 2.5
                        },
                        {
                            label: 'Investments & LISA',
                            data: snaps.map(s => s.investAndLisa ?? null),
                            borderColor: '#38bdf8',
                            backgroundColor: '#38bdf8',
                            tension: 0.35,
                            pointRadius: 3,
                            borderWidth: 2.5
                        },
                        {
                            label: 'Credit cards (owed)',
                            data: snaps.map(s => s.debt ?? null),
                            borderColor: '#f87171',
                            backgroundColor: '#f87171',
                            tension: 0.35,
                            pointRadius: 3,
                            borderWidth: 2.5
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            position: 'top',
                            labels: { color: '#e4e4e7', font: { size: 11 }, boxWidth: 16, usePointStyle: false }
                        }
                    },
                    scales: {
                        x: { ticks: { color: '#a1a1aa', font: { size: 10 } }, grid: { display: false } },
                        y: {
                            beginAtZero: true,
                            ticks: {
                                color: '#a1a1aa',
                                font: { size: 10 },
                                callback: (v) => '£' + v.toLocaleString('en-GB')
                            },
                            grid: { color: 'rgba(255,255,255,0.05)' }
                        }
                    }
                }
            });

            const yearBody = document.getElementById('year-summary-body');
            if (yearBody) {
                const byYear = {};
                snaps.forEach(s => {
                    const yr = (s.date || String(new Date().getFullYear())).slice(0, 4);
                    if (!byYear[yr]) byYear[yr] = [];
                    byYear[yr].push(s);
                });
                const years = Object.keys(byYear).sort();
                yearBody.innerHTML = years.map(yr => {
                    const list = byYear[yr];
                    const startVal = Number(list[0].netWorth) || 0;
                    const endVal = Number(list[list.length - 1].netWorth) || 0;
                    const diff = endVal - startVal;
                    const diffSign = diff >= 0 ? '+' : '-';
                    const diffClass = diff >= 0 ? 'text-emerald-300' : 'text-rose-400';
                    return `
                        <tr>
                            <td class="py-2.5 pr-3 font-bold text-white">${yr}</td>
                            <td class="py-2.5 px-3 text-zinc-300 sensitive">${fmtGBP0(startVal)}</td>
                            <td class="py-2.5 px-3 font-semibold text-white sensitive">${fmtGBP0(endVal)}</td>
                            <td class="py-2.5 px-3 font-bold ${diffClass} sensitive">${diffSign}${fmtGBP0(Math.abs(diff))}</td>
                            <td class="py-2.5 pl-3 text-right text-zinc-300 sensitive">${fmtGBP0(monthlyExpenses)}</td>
                        </tr>
                    `;
                }).join('');
            }
        }

        window.setForecastMode = function (mode) {
            forecastMode = mode;
            const isReal = mode === 'real';
            document.getElementById('fc-real-panel').classList.toggle('hidden', !isReal);
            document.getElementById('fc-sandbox-panel').classList.toggle('hidden', isReal);
            document.getElementById('forecast-mode-badge').textContent = isReal ? 'WEALTH & GOAL MILESTONES' : 'WHAT-IF SANDBOX';
            document.getElementById('fc-btn-real').className = isReal
                ? 'py-2 px-3 rounded-xl text-xs font-extrabold bg-emerald-300 text-slate-950 transition'
                : 'py-2 px-3 rounded-xl text-xs font-semibold text-zinc-400 hover:text-white transition';
            document.getElementById('fc-btn-sandbox').className = !isReal
                ? 'py-2 px-3 rounded-xl text-xs font-extrabold bg-emerald-300 text-slate-950 transition'
                : 'py-2 px-3 rounded-xl text-xs font-semibold text-zinc-400 hover:text-white transition';
            renderForecast();
        };

        function simulateHorizon(startVal, monthlyAdd, annualRate, months) {
            const r = annualRate / 12;
            const lisaMonthly = Math.min(333.33, monthlyAdd);
            let total = startVal;
            for (let m = 0; m < months; m++) {
                const bonus = lisaMonthly * 0.25;
                total = total * (1 + r) + monthlyAdd + bonus;
            }
            return Math.round(total);
        }

        window.renderForecast = function () {
            const totals = getTotals();
            const monthlyExpenses = state.bills.filter(b => b.type === 'expense').reduce((s, b) => s + Number(b.amount || 0), 0);

            let totalMonthlyAdd = 0;
            let annualRate = 0.05;

            if (forecastMode === 'real') {
                const src = document.getElementById('fc-real-source').value;
                const basePay = Number(state.paySettings.basePay) || 0;
                const tyStats = getTaxYearPayslipStats();
                const tyAvgNet = tyStats.count ? tyStats.avgNet : basePay;

                const netIn = src === 'payslips' ? tyAvgNet : basePay;
                totalMonthlyAdd = Math.max(0, netIn - monthlyExpenses);
                const rawRealRate = parseFloat(document.getElementById('fc-real-rate-slider').value);
                annualRate = (Number.isFinite(rawRealRate) ? rawRealRate : 5) / 100;

                document.getElementById('fc-real-in').textContent = `${fmtGBP0(netIn)}/mo`;
                document.getElementById('fc-real-bills').textContent = `-${fmtGBP0(monthlyExpenses)}/mo`;
                document.getElementById('fc-real-net-save').textContent = `${fmtGBP0(totalMonthlyAdd)}/mo`;
                document.getElementById('fc-real-rate-label').textContent = `${(annualRate * 100).toFixed(1)}%`;
            } else {
                const rawBase = parseFloat(document.getElementById('sb-save-slider').value);
                const rawRate = parseFloat(document.getElementById('sb-rate-slider').value);

                const baseMonthly = Number.isFinite(rawBase) ? rawBase : 650;
                annualRate = (Number.isFinite(rawRate) ? rawRate : 6) / 100;
                totalMonthlyAdd = baseMonthly;

                document.getElementById('sb-save-label').textContent = `£${baseMonthly}/mo`;
                document.getElementById('sb-rate-label').textContent = `${(annualRate * 100).toFixed(1)}%`;
            }

            const monthlyRate = annualRate / 12;
            const monthlyLisaIn = Math.min(333.33, totalMonthlyAdd);
            const labels = [];
            const principalPoints = [];
            const bonusPoints = [];
            const growthPoints = [];
            const goalTargetLine = [];

            let principalRunning = Math.max(0, totals.netWorth);
            let bonusRunning = 0;
            let totalRunning = principalRunning;
            let monthsToHouse = null;
            const houseGoal = state.goals[0] ? Number(state.goals[0].target) : 20000;

            for (let m = 0; m <= 60; m++) {
                if (totalRunning >= houseGoal && monthsToHouse === null) monthsToHouse = m;
                if (m % 6 === 0) {
                    labels.push(m === 0 ? 'Now' : `Yr ${(m / 12).toFixed(1).replace('.0', '')}`);
                    const pVal = Math.round(principalRunning);
                    const bVal = Math.round(bonusRunning);
                    const gVal = Math.max(0, Math.round(totalRunning - principalRunning - bonusRunning));
                    principalPoints.push(pVal);
                    bonusPoints.push(bVal);
                    growthPoints.push(gVal);
                    goalTargetLine.push(houseGoal);
                }
                const monthLisaBonus = monthlyLisaIn * 0.25;
                principalRunning += totalMonthlyAdd;
                bonusRunning += monthLisaBonus;
                totalRunning = totalRunning * (1 + monthlyRate) + totalMonthlyAdd + monthLisaBonus;
            }

            const finalPrincipal = principalPoints[principalPoints.length - 1];
            const finalBonus = bonusPoints[bonusPoints.length - 1];
            const finalGrowth = growthPoints[growthPoints.length - 1];
            const finalTotal = finalPrincipal + finalBonus + finalGrowth;

            document.getElementById('sandbox-5yr-total').textContent = fmtGBP0(finalTotal);
            document.getElementById('fc-comp-principal').textContent = fmtGBP0(finalPrincipal);
            document.getElementById('fc-comp-bonus').textContent = `+${fmtGBP0(finalBonus)}`;
            document.getElementById('fc-comp-growth').textContent = `+${fmtGBP0(finalGrowth)}`;

            document.getElementById('sandbox-goal-eta').textContent = totalMonthlyAdd === 0 && principalRunning === 0
                ? 'Add your pay & bills (or switch to What-If Sliders) to simulate your 5-year projection'
                : (monthsToHouse !== null
                    ? (monthsToHouse === 0 ? `You've already hit your ${fmtGBP0(houseGoal)} target!` : `With LISA bonus + ${fmtGBP0(totalMonthlyAdd)}/mo, you hit ${fmtGBP0(houseGoal)} in ${monthsToHouse} months!`)
                    : `Keep boosting monthly surplus toward ${fmtGBP0(houseGoal)}`);

            const startNw = Math.max(0, totals.netWorth);
            const c5 = simulateHorizon(startNw, totalMonthlyAdd, 0.03, 60);
            const c10 = simulateHorizon(startNw, totalMonthlyAdd, 0.03, 120);
            const b5 = simulateHorizon(startNw, totalMonthlyAdd, 0.06, 60);
            const b10 = simulateHorizon(startNw, totalMonthlyAdd, 0.06, 120);
            const boost5 = simulateHorizon(startNw, totalMonthlyAdd + 200, 0.06, 60);
            const boost10 = simulateHorizon(startNw, totalMonthlyAdd + 200, 0.06, 120);

            document.getElementById('scen-cautious-5y').textContent = fmtGBP0(c5);
            document.getElementById('scen-cautious-10y').textContent = `10y: ${fmtGBP0(c10)}`;
            document.getElementById('scen-base-5y').textContent = fmtGBP0(b5);
            document.getElementById('scen-base-10y').textContent = `10y: ${fmtGBP0(b10)}`;
            document.getElementById('scen-boost-5y').textContent = fmtGBP0(boost5);
            document.getElementById('scen-boost-10y').textContent = `10y: ${fmtGBP0(boost10)}`;

            const futureRunwayMos = monthlyExpenses > 0 ? (finalTotal / monthlyExpenses).toFixed(1) : '0.0';
            const monthlyPassiveYield = Math.round((finalTotal * 0.045) / 12);
            document.getElementById('pred-freedom-runway').textContent = `${futureRunwayMos} months of bills covered`;
            document.getElementById('pred-passive-income').textContent = `Est. passive yield at 4.5%: ${fmtGBP0(monthlyPassiveYield)}/mo`;

            document.getElementById('pred-lisa-impact').textContent = `+${fmtGBP0(finalBonus)} free HMRC cash`;
            const cardPayoffBudget = Math.max(150, state.bills.filter(b => b.type === 'expense' && /card|amex|barclay|halifax|natwest/i.test(b.name)).reduce((s, b) => s + Number(b.amount || 0), 0));
            const monthsToDebtFree = totals.debt > 0 ? Math.ceil(totals.debt / cardPayoffBudget) : 0;
            document.getElementById('pred-debt-free-eta').textContent = totals.debt > 0
                ? `Cards (${fmtGBP0(totals.debt)}) cleared in ~${monthsToDebtFree} mos at ${fmtGBP0(cardPayoffBudget)}/mo`
                : '£0 credit card debt — 100% debt-free';

            const ctxFore = document.getElementById('forecastChart').getContext('2d');
            if (forecastChart) forecastChart.destroy();
            forecastChart = new Chart(ctxFore, {
                data: {
                    labels,
                    datasets: [
                        {
                            type: 'line',
                            label: `Goal (${fmtGBP0(houseGoal)})`,
                            data: goalTargetLine,
                            borderColor: '#f8fafc',
                            borderDash: [5, 5],
                            borderWidth: 1.8,
                            pointRadius: 0,
                            fill: false,
                            order: 0
                        },
                        {
                            type: 'bar',
                            label: 'Your Principal',
                            data: principalPoints,
                            backgroundColor: '#34d399',
                            borderRadius: 3,
                            stack: 'wealth',
                            order: 3
                        },
                        {
                            type: 'bar',
                            label: '25% LISA Bonus',
                            data: bonusPoints,
                            backgroundColor: '#fbbf24',
                            borderRadius: 3,
                            stack: 'wealth',
                            order: 2
                        },
                        {
                            type: 'bar',
                            label: 'Compound Gain',
                            data: growthPoints,
                            backgroundColor: '#38bdf8',
                            borderRadius: 4,
                            stack: 'wealth',
                            order: 1
                        }
                    ]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            position: 'top',
                            labels: { color: '#d4d4d8', font: { size: 10 }, boxWidth: 12 }
                        }
                    },
                    scales: {
                        x: { stacked: true, ticks: { color: '#a1a1aa', font: { size: 10 } }, grid: { display: false } },
                        y: {
                            stacked: true,
                            ticks: {
                                color: '#a1a1aa',
                                font: { size: 10 },
                                callback: (v) => '£' + (v >= 1000 ? Math.round(v / 1000) + 'k' : v)
                            },
                            grid: { color: 'rgba(255,255,255,0.04)' }
                        }
                    }
                }
            });

            if (state.ftbSettings) {
                const incEl = document.getElementById('ftb-income');
                if (document.activeElement !== incEl) incEl.value = state.ftbSettings.yourIncome || '';
                const pIncEl = document.getElementById('ftb-partner-income');
                if (document.activeElement !== pIncEl) pIncEl.value = state.ftbSettings.partnerIncome || '';
                const pDepEl = document.getElementById('ftb-partner-deposit');
                if (document.activeElement !== pDepEl) pDepEl.value = state.ftbSettings.partnerDeposit || '';
                document.getElementById('ftb-multiple').value = state.ftbSettings.multiple || '4.5';
            }

            const yourIncome = Number(document.getElementById('ftb-income').value) || 0;
            const partnerIncome = Number(document.getElementById('ftb-partner-income').value) || 0;
            const partnerDeposit = Number(document.getElementById('ftb-partner-deposit').value) || 0;
            const combinedIncome = yourIncome + partnerIncome;
            const mult = Number(document.getElementById('ftb-multiple').value) || 4.5;
            const maxBorrow = combinedIncome * mult;
            const legalFees = (totals.lisa + totals.savings + partnerDeposit) > 2500 ? 2500 : 0;
            const usableDeposit = Math.max(0, (totals.lisa + totals.savings + partnerDeposit) - legalFees);
            const maxProperty = maxBorrow + usableDeposit;
            const stampDuty = maxProperty <= 300000 ? 0 : (maxProperty <= 500000 ? (maxProperty - 300000) * 0.05 : (maxProperty - 250000) * 0.05);

            const r = 0.045 / 12;
            const n = 360;
            const monthlyMortgage = maxBorrow > 0 ? (maxBorrow * r) / (1 - Math.pow(1 + r, -n)) : 0;

            document.getElementById('ftb-max-price').textContent = fmtGBP0(maxProperty);
            document.getElementById('ftb-combined-income-note').textContent = partnerIncome > 0
                ? `Combined income: ${fmtGBP0(combinedIncome)} (${fmtGBP0(yourIncome)} + ${fmtGBP0(partnerIncome)})`
                : `Household gross income: ${fmtGBP0(combinedIncome)}`;
            document.getElementById('ftb-deposit').textContent = fmtGBP0(usableDeposit);
            document.getElementById('ftb-stamp-duty').textContent = fmtGBP0(stampDuty);
            document.getElementById('ftb-monthly-mortgage').textContent = `${fmtGBP0(monthlyMortgage)}/mo`;

            const ftbSteps = [
                { label: 'Lifetime ISA open 12+ months (HMRC rule)', auto: false },
                { label: `Deposit target (${fmtGBP0(houseGoal)}) reached`, auto: (totals.lisa + totals.savings + partnerDeposit) >= houseGoal && houseGoal > 0 },
                { label: '3+ tax-year payslips logged', auto: getTaxYearPayslipStats().count >= 3 },
                { label: 'Mortgage Agreement in Principle (AIP) obtained', auto: false }
            ];
            const ftbList = document.getElementById('ftb-checklist');
            ftbList.innerHTML = '';
            ftbSteps.forEach((s, i) => {
                const done = s.auto || !!state.ftbChecks[i];
                const btn = document.createElement('button');
                btn.onclick = () => { if (!s.auto) { state.ftbChecks[i] = !state.ftbChecks[i]; persistState(); renderForecast(); } };
                btn.className = `w-full flex items-center gap-2.5 p-2.5 rounded-xl border text-left text-xs ${done ? 'bg-emerald-500/10 border-emerald-400/25 text-emerald-300' : 'bg-zinc-900/70 border-white/[0.06] text-zinc-300'}`;
                btn.innerHTML = `<span class="font-bold">${done ? '✓' : '○'}</span><span>${s.label}</span>`;
                ftbList.appendChild(btn);
            });
        };

        window.saveFtbInputs = function () {
            state.ftbSettings = {
                yourIncome: parseFloat(document.getElementById('ftb-income').value) || 0,
                partnerIncome: parseFloat(document.getElementById('ftb-partner-income').value) || 0,
                partnerDeposit: parseFloat(document.getElementById('ftb-partner-deposit').value) || 0,
                multiple: document.getElementById('ftb-multiple').value || '4.5'
            };
            persistState();
        };

        window.switchTab = function (tab) {
            ['overview', 'accounts', 'goals', 'bills', 'forecast'].forEach(t => {
                document.getElementById(`view-${t}`).classList.toggle('hidden', t !== tab);
                const navBtn = document.getElementById(`nav-${t}`);
                navBtn.classList.toggle('text-emerald-300', t === tab);
                navBtn.classList.toggle('text-zinc-500', t !== tab);
            });
            window.scrollTo({ top: 0, behavior: 'smooth' });
        };

        window.togglePrivacy = function () {
            privacyMode = !privacyMode;
            document.querySelectorAll('.sensitive').forEach(el => el.classList.toggle('privacy-blur', privacyMode));
            showToast(privacyMode ? 'Balances hidden' : 'Balances visible');
        };

        const ALL_MODAL_IDS = [
            'explain-modal', 'account-modal', 'transfer-modal', 'checkin-modal',
            'isa-modal', 'goal-modal', 'bill-modal', 'custom-card-modal',
            'sync-modal', 'confirm-modal'
        ];

        window.openModal = function (id) {
            if (id === 'transfer-modal') populateTransferSelects();
            if (id === 'checkin-modal') populateCheckInFields();
            if (id === 'isa-modal') {
                document.getElementById('isa-modal-ty').textContent = state.isaTracker.taxYear || getCurrentUkTaxYear();
                document.getElementById('isa-input-lisa').value = state.isaTracker.lisaUsed || 0;
                document.getElementById('isa-input-other').value = state.isaTracker.otherIsaUsed || 0;
            }
            if (id === 'custom-card-modal') {
                const sel = document.getElementById('cc-account');
                sel.innerHTML = state.accounts.map(a => `<option value="${a.id}">${a.name} (${fmtGBP(a.balance)})</option>`).join('');
            }
            if (id === 'sync-modal') {
                document.getElementById('owner-name-input').value = state.ownerName || '';
                document.getElementById('pin-status-badge').textContent = localStorage.getItem('wv_pin') ? 'Enabled' : 'Off';
                const modalSync = document.getElementById('modal-last-sync');
                if (modalSync) modalSync.textContent = formatSyncTimestamp(lastSyncTimestamp) || 'Just now';
            }
            const m = document.getElementById(id);
            if (!m) return;
            m.classList.remove('hidden');
            m.classList.add('flex');
        };

        window.closeModal = function (id) {
            const m = document.getElementById(id);
            if (!m) return;
            m.classList.add('hidden');
            m.classList.remove('flex');
        };

        window.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                for (let i = ALL_MODAL_IDS.length - 1; i >= 0; i--) {
                    const el = document.getElementById(ALL_MODAL_IDS[i]);
                    if (el && !el.classList.contains('hidden')) {
                        closeModal(ALL_MODAL_IDS[i]);
                        break;
                    }
                }
            }
        });

        window.saveOwnerName = function () {
            state.ownerName = document.getElementById('owner-name-input').value.trim();
            persistState();
            renderAll();
            showToast(state.ownerName ? `Vault personalised for ${state.ownerName}` : 'Vault name cleared');
        };

        window.openAccountModal = function (id = null) {
            const delBtn = document.getElementById('acc-delete-btn');
            if (id) {
                const acc = state.accounts.find(a => a.id === id);
                document.getElementById('account-modal-title').textContent = 'Edit Account';
                document.getElementById('acc-id').value = acc.id;
                document.getElementById('acc-name').value = acc.name;
                document.getElementById('acc-category').value = acc.category;
                document.getElementById('acc-balance').value = acc.balance;
                document.getElementById('acc-note').value = acc.note || '';
                delBtn.classList.remove('hidden');
            } else {
                document.getElementById('account-modal-title').textContent = 'Add Account';
                document.getElementById('acc-id').value = '';
                document.getElementById('acc-name').value = '';
                document.getElementById('acc-category').value = 'Current Cash';
                document.getElementById('acc-balance').value = '';
                document.getElementById('acc-note').value = '';
                delBtn.classList.add('hidden');
            }
            openModal('account-modal');
        };

        window.saveAccount = function (e) {
            e.preventDefault();
            const id = document.getElementById('acc-id').value;
            const obj = {
                id: id || 'acc_' + Date.now(),
                name: document.getElementById('acc-name').value.trim(),
                category: document.getElementById('acc-category').value,
                balance: parseFloat(document.getElementById('acc-balance').value) || 0,
                note: document.getElementById('acc-note').value.trim()
            };
            if (id) {
                const idx = state.accounts.findIndex(a => a.id === id);
                if (idx > -1) state.accounts[idx] = obj;
            } else {
                state.accounts.push(obj);
            }
            persistState();
            renderAll();
            closeModal('account-modal');
            showToast('Account saved');
        };

        window.deleteAccount = function () {
            const id = document.getElementById('acc-id').value;
            state.accounts = state.accounts.filter(a => a.id !== id);
            state.customCards = state.customCards.filter(cc => cc.accountId !== id);
            state.goals.forEach(g => {
                if (Array.isArray(g.accountIds)) g.accountIds = g.accountIds.filter(aid => aid !== id);
            });
            persistState();
            renderAll();
            closeModal('account-modal');
            showToast('Account deleted');
        };

        window.setAccountFilter = function (cat) {
            accountFilter = cat;
            const map = { 'all': 'filter-all', 'Current Cash': 'filter-current', 'Savings': 'filter-savings', 'Lifetime ISA': 'filter-lisa', 'Investments': 'filter-invest', 'Credit Card / Debt': 'filter-debt' };
            Object.entries(map).forEach(([k, btnId]) => {
                const btn = document.getElementById(btnId);
                btn.className = k === cat
                    ? 'px-3.5 py-1.5 rounded-full text-xs font-bold bg-emerald-300 text-slate-950 shrink-0'
                    : 'px-3.5 py-1.5 rounded-full text-xs font-semibold bg-zinc-900 text-zinc-300 border border-white/5 shrink-0';
            });
            renderAccounts();
        };

        function populateTransferSelects() {
            const opts = state.accounts.map(a => `<option value="${a.id}">${a.name} (${fmtGBP(a.balance)})</option>`).join('');
            document.getElementById('tr-from').innerHTML = opts;
            document.getElementById('tr-to').innerHTML = opts;
            if (state.accounts.length > 1) document.getElementById('tr-to').selectedIndex = 1;
            toggleTransferIsaOption();
        }

        window.toggleTransferIsaOption = function () {
            const toId = document.getElementById('tr-to').value;
            const toAcc = state.accounts.find(a => a.id === toId);
            const row = document.getElementById('tr-isa-checkbox-row');
            if (toAcc && (toAcc.category === 'Lifetime ISA' || toAcc.category === 'Investments')) {
                row.classList.remove('hidden');
                row.classList.add('flex');
            } else {
                row.classList.add('hidden');
                row.classList.remove('flex');
            }
        };

        window.executeTransfer = function (e) {
            e.preventDefault();
            const fromId = document.getElementById('tr-from').value;
            const toId = document.getElementById('tr-to').value;
            const amt = parseFloat(document.getElementById('tr-amount').value) || 0;
            if (fromId === toId || amt <= 0) return;

            const fromAcc = state.accounts.find(a => a.id === fromId);
            const toAcc = state.accounts.find(a => a.id === toId);
            if (!fromAcc || !toAcc) return;

            fromAcc.balance = Math.max(0, Number(fromAcc.balance) - amt);
            if (toAcc.category === 'Credit Card / Debt') {
                toAcc.balance = Math.max(0, Number(toAcc.balance) - amt);
            } else {
                toAcc.balance = Number(toAcc.balance) + amt;
                if (document.getElementById('tr-count-isa').checked) {
                    if (toAcc.category === 'Lifetime ISA') state.isaTracker.lisaUsed += amt;
                    if (toAcc.category === 'Investments') state.isaTracker.otherIsaUsed += amt;
                }
            }

            persistState();
            renderAll();
            closeModal('transfer-modal');
            showToast(`Transferred ${fmtGBP(amt)}`);
        };

        function populateCheckInFields() {
            const container = document.getElementById('checkin-fields');
            if (!state.accounts.length) {
                container.innerHTML = '<p class="text-xs text-zinc-400">Add your accounts first, then use Check-In to log monthly snapshots.</p>';
                return;
            }
            container.innerHTML = state.accounts.map(a => `
                <div class="flex items-center justify-between gap-3 p-2.5 rounded-xl bg-zinc-900/70">
                    <span class="text-xs font-semibold text-zinc-200 truncate">${a.name}</span>
                    <input type="number" step="0.01" data-acc-id="${a.id}" value="${a.balance}" class="checkin-input w-28 px-2.5 py-1.5 rounded-lg bg-zinc-950 border border-white/10 text-xs font-bold text-right text-white">
                </div>
            `).join('');
        }

        window.saveCheckIn = function (e) {
            e.preventDefault();
            document.querySelectorAll('.checkin-input').forEach(inp => {
                const acc = state.accounts.find(a => a.id === inp.dataset.accId);
                if (acc) acc.balance = parseFloat(inp.value) || 0;
            });
            if (document.getElementById('checkin-save-snapshot').checked) {
                const totals = getTotals();
                const ym = new Date().toISOString().slice(0, 7);
                const snapObj = {
                    date: ym,
                    netWorth: totals.netWorth,
                    currentCash: totals.currentCash,
                    savings: totals.savings,
                    investAndLisa: totals.invest + totals.lisa,
                    debt: totals.debt
                };
                const existing = state.snapshots.findIndex(s => s.date === ym);
                if (existing > -1) state.snapshots[existing] = snapObj;
                else state.snapshots.push(snapObj);
            }
            persistState();
            renderAll();
            closeModal('checkin-modal');
            showToast('Balances & snapshot updated');
        };

        window.adjustIsaField = function (inputId, delta) {
            const el = document.getElementById(inputId);
            const max = parseFloat(el.max) || 20000;
            const cur = parseFloat(el.value) || 0;
            el.value = Math.min(max, Math.max(0, cur + delta)).toFixed(2);
        };

        window.resetCurrentTaxYearIsa = function () {
            document.getElementById('isa-input-lisa').value = '0.00';
            document.getElementById('isa-input-other').value = '0.00';
        };

        window.saveIsaLog = function (e) {
            e.preventDefault();
            state.isaTracker.lisaUsed = Math.max(0, parseFloat(document.getElementById('isa-input-lisa').value) || 0);
            state.isaTracker.otherIsaUsed = Math.max(0, parseFloat(document.getElementById('isa-input-other').value) || 0);
            persistState();
            renderAll();
            closeModal('isa-modal');
            showToast('UK tax-year ISA tracker updated');
        };

        function populateGoalAccountChecklist(selectedIds = []) {
            const container = document.getElementById('goal-accounts-checklist');
            const assetAccounts = state.accounts.filter(a => a.category !== 'Credit Card / Debt');
            if (!assetAccounts.length) {
                container.innerHTML = '<p class="text-[11px] text-zinc-400">No savings or cash accounts yet — you can use the manual extra box below or add accounts first.</p>';
                return;
            }
            container.innerHTML = assetAccounts.map(a => {
                const checked = selectedIds.includes(a.id) ? 'checked' : '';
                return `
                    <label class="flex items-center justify-between gap-2 p-2 rounded-xl bg-zinc-900/70 hover:bg-zinc-900 cursor-pointer text-xs">
                        <div class="flex items-center gap-2 min-w-0">
                            <input type="checkbox" value="${a.id}" data-bal="${Number(a.balance) || 0}" ${checked} onchange="updateGoalModalPreview()" class="goal-acc-cb rounded text-emerald-400">
                            <span class="text-zinc-200 truncate">${a.name}</span>
                        </div>
                        <span class="font-bold text-zinc-400 tabular-nums shrink-0">${fmtGBP(a.balance)}</span>
                    </label>
                `;
            }).join('');
        }

        window.updateGoalModalPreview = function () {
            let sum = 0;
            document.querySelectorAll('.goal-acc-cb:checked').forEach(cb => {
                sum += parseFloat(cb.dataset.bal) || 0;
            });
            sum += parseFloat(document.getElementById('goal-manual-amount').value) || 0;
            document.getElementById('goal-modal-preview').textContent = `Total: ${fmtGBP(sum)}`;
        };

        window.openGoalModal = function (id = null) {
            const delBtn = document.getElementById('goal-delete-btn');
            if (id) {
                const g = state.goals.find(x => x.id === id);
                document.getElementById('goal-id').value = g.id;
                document.getElementById('goal-name').value = g.name;
                document.getElementById('goal-target').value = g.target;
                document.getElementById('goal-date').value = g.date || '';
                document.getElementById('goal-manual-amount').value = g.manualAmount || 0;
                populateGoalAccountChecklist(g.accountIds || []);
                delBtn.classList.remove('hidden');
            } else {
                document.getElementById('goal-id').value = '';
                document.getElementById('goal-name').value = '';
                document.getElementById('goal-target').value = '';
                document.getElementById('goal-date').value = '';
                document.getElementById('goal-manual-amount').value = '0';
                populateGoalAccountChecklist([]);
                delBtn.classList.add('hidden');
            }
            updateGoalModalPreview();
            openModal('goal-modal');
        };

        window.saveGoal = function (e) {
            e.preventDefault();
            const id = document.getElementById('goal-id').value;
            const selectedIds = Array.from(document.querySelectorAll('.goal-acc-cb:checked')).map(cb => cb.value);
            const obj = {
                id: id || 'goal_' + Date.now(),
                name: document.getElementById('goal-name').value.trim(),
                target: parseFloat(document.getElementById('goal-target').value) || 1000,
                date: document.getElementById('goal-date').value,
                accountIds: selectedIds,
                manualAmount: Math.max(0, parseFloat(document.getElementById('goal-manual-amount').value) || 0)
            };
            if (id) {
                const idx = state.goals.findIndex(x => x.id === id);
                if (idx > -1) state.goals[idx] = obj;
            } else {
                state.goals.push(obj);
            }
            persistState();
            renderAll();
            closeModal('goal-modal');
            showToast('Goal saved');
        };

        window.deleteGoal = function () {
            const id = document.getElementById('goal-id').value;
            state.goals = state.goals.filter(x => x.id !== id);
            persistState();
            renderAll();
            closeModal('goal-modal');
        };

        window.toggleBillPaid = function (id) {
            const b = state.bills.find(x => x.id === id);
            if (!b) return;
            b.paid = !b.paid;
            persistState();
            renderAll();
        };

        window.resetPaidBills = function () {
            state.bills.forEach(b => { b.paid = false; });
            persistState();
            renderAll();
            showToast('All bills reset to unpaid');
        };

        window.openBillModal = function (id = null) {
            const delBtn = document.getElementById('bill-delete-btn');
            if (id) {
                const b = state.bills.find(x => x.id === id);
                document.getElementById('bill-id').value = b.id;
                document.getElementById('bill-name').value = b.name;
                document.getElementById('bill-amount').value = b.amount;
                document.getElementById('bill-day').value = b.day;
                document.getElementById('bill-type').value = b.type;
                delBtn.classList.remove('hidden');
            } else {
                document.getElementById('bill-id').value = '';
                document.getElementById('bill-name').value = '';
                document.getElementById('bill-amount').value = '';
                document.getElementById('bill-day').value = '1';
                document.getElementById('bill-type').value = 'expense';
                delBtn.classList.add('hidden');
            }
            openModal('bill-modal');
        };

        window.saveBill = function (e) {
            e.preventDefault();
            const id = document.getElementById('bill-id').value;
            const existing = id ? state.bills.find(x => x.id === id) : null;
            const obj = {
                id: id || 'bill_' + Date.now(),
                name: document.getElementById('bill-name').value.trim(),
                amount: parseFloat(document.getElementById('bill-amount').value) || 0,
                day: parseInt(document.getElementById('bill-day').value) || 1,
                type: document.getElementById('bill-type').value,
                paid: existing ? !!existing.paid : false
            };
            if (id) {
                const idx = state.bills.findIndex(x => x.id === id);
                if (idx > -1) state.bills[idx] = obj;
            } else {
                state.bills.push(obj);
            }
            persistState();
            renderAll();
            closeModal('bill-modal');
            showToast('Monthly item saved');
        };

        window.deleteBill = function () {
            const id = document.getElementById('bill-id').value;
            state.bills = state.bills.filter(x => x.id !== id);
            persistState();
            renderAll();
            closeModal('bill-modal');
        };

        window.updatePaySettings = function () {
            state.paySettings.contractType = document.getElementById('input-contract-type').value || 'contracted_fixed';
            state.paySettings.basePay = parseFloat(document.getElementById('input-base-pay').value) || 0;
            state.paySettings.hoursMode = document.getElementById('input-hours-mode').value || 'weekly_hours';
            state.paySettings.monthlyHours = parseFloat(document.getElementById('input-monthly-hours').value) || 160;
            state.paySettings.weeklyHours = parseFloat(document.getElementById('input-weekly-hours').value) || 37.5;
            state.paySettings.shiftsPerWeek = parseFloat(document.getElementById('input-shifts-per-week').value) || 4;
            state.paySettings.weeklyShiftLen = parseFloat(document.getElementById('input-weekly-shift-len').value) || 10;
            state.paySettings.shiftDaysOn = parseInt(document.getElementById('input-shift-on').value) || 5;
            state.paySettings.shiftDaysOff = parseInt(document.getElementById('input-shift-off').value) || 2;
            state.paySettings.shiftLength = parseFloat(document.getElementById('input-shift-len').value) || 8;
            state.paySettings.actualMonthHours = Math.max(0, parseFloat(document.getElementById('input-actual-month-hours').value) || 0);
            state.paySettings.paydayMode = document.getElementById('input-payday-mode').value || 'last_working_day';
            state.paySettings.paydayDay = parseInt(document.getElementById('input-payday-day').value) || 28;
            persistState();
            renderAll();
        };

        window.toggleRitual = function (i) {
            state.ritualChecks[i] = !state.ritualChecks[i];
            persistState();
            renderAll();
        };

        window.resetPaydayRitual = function () {
            state.ritualChecks = [false, false, false, false];
            persistState();
            renderAll();
            showToast('Payday ritual reset');
        };

        window.addQuickSpend = function (e) {
            e.preventDefault();
            const name = document.getElementById('qs-name').value.trim();
            const amount = parseFloat(document.getElementById('qs-amount').value) || 0;
            if (!name || amount <= 0) return;
            state.quickSpends.unshift({ name, amount });
            document.getElementById('qs-name').value = '';
            document.getElementById('qs-amount').value = '';
            persistState();
            renderAll();
        };

        window.removeQuickSpend = function (idx) {
            state.quickSpends.splice(idx, 1);
            persistState();
            renderAll();
        };

        window.clearQuickSpends = function () {
            state.quickSpends = [];
            persistState();
            renderAll();
            showToast('Quick spends cleared');
        };

        window.addPayslip = function (e) {
            e.preventDefault();
            const month = document.getElementById('ps-month').value;
            const gross = parseFloat(document.getElementById('ps-gross').value) || 0;
            const net = parseFloat(document.getElementById('ps-net').value) || 0;
            state.payslips.push({ id: 'ps_' + Date.now(), month, gross, net });
            document.getElementById('ps-gross').value = '';
            document.getElementById('ps-net').value = '';
            persistState();
            renderAll();
            showToast('Payslip logged');
        };

        window.removePayslip = function (id) {
            state.payslips = state.payslips.filter(p => p.id !== id);
            persistState();
            renderAll();
            showToast('Payslip deleted');
        };

        window.saveCustomCard = function (e) {
            e.preventDefault();
            state.customCards.push({
                title: document.getElementById('cc-title').value.trim(),
                accountId: document.getElementById('cc-account').value,
                subtitle: document.getElementById('cc-subtitle').value.trim()
            });
            persistState();
            renderAll();
            closeModal('custom-card-modal');
            showToast('Card pinned');
        };

        window.removeCustomCard = function (idx) {
            state.customCards.splice(idx, 1);
            persistState();
            renderAll();
        };

        window.copyVaultId = function () {
            const inp = document.getElementById('vault-id-input');
            inp.select();
            document.execCommand('copy');
            showToast('Vault ID copied to clipboard');
        };

        window.generateFreshVaultId = function () {
            const fresh = 'vault_' + Math.random().toString(36).substring(2, 10);
            document.getElementById('vault-id-input').value = fresh;
            localStorage.setItem('wv_v48_vault_id', fresh);
            state = JSON.parse(JSON.stringify(BLANK_STARTER_STATE));
            ensureTaxYearReset();
            persistState();
            renderAll();
            subscribeToVault();
            showToast(`Created fresh vault: ${fresh}`);
        };

        window.switchVaultId = function () {
            const newId = document.getElementById('vault-id-input').value.trim();
            if (!newId) return;
            localStorage.setItem('wv_v48_vault_id', newId);
            state = JSON.parse(JSON.stringify(BLANK_STARTER_STATE));
            loadLocalCache();
            renderAll();
            subscribeToVault();
            closeModal('sync-modal');
            showToast(`Switched to ${newId}`);
        };

        let enteredPin = '';
        window.setAppPin = function () {
            const p = document.getElementById('new-pin-input').value.trim();
            if (/^\d{4}$/.test(p)) {
                localStorage.setItem('wv_pin', p);
                document.getElementById('new-pin-input').value = '';
                document.getElementById('pin-status-badge').textContent = 'Enabled';
                showToast('4-digit PIN enabled');
            } else {
                showToast('Enter 4 digits');
            }
        };

        window.removeAppPin = function () {
            localStorage.removeItem('wv_pin');
            document.getElementById('pin-status-badge').textContent = 'Off';
            showToast('PIN lock removed');
        };

        window.enterPinDigit = function (d) {
            if (enteredPin.length >= 4) return;
            enteredPin += d;
            updatePinDots();
            if (enteredPin.length === 4) {
                if (enteredPin === localStorage.getItem('wv_pin')) {
                    document.getElementById('pin-lock-screen').classList.add('hidden');
                    document.getElementById('pin-lock-screen').classList.remove('flex');
                    enteredPin = '';
                    updatePinDots();
                } else {
                    document.getElementById('pin-error').textContent = 'Incorrect PIN';
                    enteredPin = '';
                    setTimeout(() => { updatePinDots(); document.getElementById('pin-error').textContent = ''; }, 600);
                }
            }
        };

        window.clearPinDigit = function () {
            enteredPin = enteredPin.slice(0, -1);
            updatePinDots();
        };

        function updatePinDots() {
            const dots = document.getElementById('pin-dots').children;
            for (let i = 0; i < 4; i++) {
                dots[i].className = i < enteredPin.length
                    ? 'w-3.5 h-3.5 rounded-full bg-emerald-300 border border-emerald-300'
                    : 'w-3.5 h-3.5 rounded-full border border-zinc-600';
            }
        }

        window.exportJsonBackup = function () {
            const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = `WealthVault_${getVaultId()}.json`;
            a.click();
        };

        window.exportCsvBackup = function () {
            const rows = [['Account Name', 'Category', 'Balance (£)', 'Notes']];
            state.accounts.forEach(a => rows.push([`"${a.name}"`, `"${a.category}"`, a.balance, `"${a.note || ''}"`]));
            const blob = new Blob([rows.map(r => r.join(',')).join('\n')], { type: 'text/csv' });
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = `WealthVault_Statement.csv`;
            a.click();
        };

        window.confirmAction = function (action) {
            const title = document.getElementById('confirm-title');
            const desc = document.getElementById('confirm-desc');
            const btn = document.getElementById('confirm-exec-btn');

            if (action === 'start_blank') {
                title.textContent = 'Reset Vault to Completely Blank?';
                desc.textContent = 'This clears all accounts, goals, bills, and snapshots in this vault so you can start fresh from £0.';
                btn.onclick = () => {
                    state = JSON.parse(JSON.stringify(BLANK_STARTER_STATE));
                    ensureTaxYearReset();
                    persistState();
                    renderAll();
                    closeModal('confirm-modal');
                    closeModal('sync-modal');
                    showToast('Vault cleared to £0');
                };
            } else {
                title.textContent = 'Load £0 UK Starter Template?';
                desc.textContent = 'Creates 5 standard UK accounts (Current, Saver, LISA, Stocks ISA, Credit Card) and 2 starter goals—all at £0.00 ready for your numbers.';
                btn.onclick = () => {
                    state = createUkStarterTemplate();
                    ensureTaxYearReset();
                    persistState();
                    renderAll();
                    closeModal('confirm-modal');
                    closeModal('sync-modal');
                    showToast('UK Starter Template loaded (£0)');
                };
            }
            openModal('confirm-modal');
        };

        function showToast(msg) {
            const t = document.getElementById('toast');
            t.textContent = msg;
            t.style.opacity = '1';
            setTimeout(() => { t.style.opacity = '0'; }, 2200);
        }

        // Boot Sequence
        window.addEventListener('DOMContentLoaded', () => {
            if (localStorage.getItem('wv_pin')) {
                const lock = document.getElementById('pin-lock-screen');
                lock.classList.remove('hidden');
                lock.classList.add('flex');
            }
            loadLocalCache();
            renderAll();
            initCloudSync();
            fetchDailyUkFeed(false);
        });
    </script>
</body>
</html>
