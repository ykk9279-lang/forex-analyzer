<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Professional Entry Analysis — Order Flow & Chart Scan</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', sans-serif;
    }
  </style>
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen antialiased selection:bg-amber-500 selection:text-slate-950">

  <!-- Toast Notification Banner -->
  <div id="toastBanner" class="fixed top-4 right-4 z-50 hidden max-w-sm rounded-2xl border border-amber-500/40 bg-slate-900/95 px-4 py-3 text-xs text-slate-100 shadow-2xl backdrop-blur">
    <div class="flex items-start justify-between gap-3">
      <span id="toastText" class="leading-relaxed"></span>
      <button type="button" onclick="hideToast()" class="text-slate-400 hover:text-white font-bold">✕</button>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- VIEW 1: AUTH & SUBSCRIPTION GATEWAY (LOGIN / SIGN UP)     -->
  <!-- ========================================================= -->
  <div id="authView" class="min-h-screen flex items-center justify-center p-4 sm:p-6">
    <div class="w-full max-w-2xl rounded-3xl border border-slate-800 bg-slate-900/90 p-5 sm:p-8 shadow-2xl">
      <!-- Brand Header -->
      <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-800 pb-4 mb-6">
        <div>
          <span class="inline-flex items-center gap-1.5 rounded-full bg-amber-500/15 border border-amber-500/30 px-2.5 py-0.5 text-[11px] font-semibold text-amber-300">
            INSTITUTIONAL EXECUTION SUITE
          </span>
          <h1 class="mt-2 text-xl sm:text-2xl font-extrabold tracking-tight text-white">
            Professional Entry Analysis
          </h1>
          <p class="text-xs text-slate-400 mt-0.5">
            Multi-Pair Structure, Order Flow Delta, Visual Chart Scanner & Precision Lot Engine
          </p>
        </div>
        <button type="button" onclick="startQuickDemo()"
          class="rounded-xl border border-emerald-500/40 bg-emerald-500/15 px-3.5 py-2 text-xs font-semibold text-emerald-300 hover:bg-emerald-500/25 transition">
          Quick Demo
        </button>
      </div>

      <!-- Auth Mode Switcher -->
      <div class="grid grid-cols-2 gap-2 rounded-2xl bg-slate-950 p-1.5 border border-slate-800 mb-6">
        <button type="button" id="tabLoginBtn" onclick="switchAuthMode('login')"
          class="rounded-xl bg-amber-500 py-2.5 text-xs sm:text-sm font-bold text-slate-950 transition">
          Login (Returning Trader)
        </button>
        <button type="button" id="tabSignupBtn" onclick="switchAuthMode('signup')"
          class="rounded-xl py-2.5 text-xs sm:text-sm font-semibold text-slate-400 hover:text-white transition">
          Sign Up (New Account)
        </button>
      </div>

      <!-- Auth Form -->
      <form id="authForm" onsubmit="handleAuthSubmit(event)" class="space-y-4">
        <div id="authModeSubtitle" class="rounded-2xl border border-slate-800 bg-slate-950/70 px-4 py-3 text-xs text-slate-300">
          Welcome back! Enter your registered email & password to resume your desk.
        </div>

        <!-- Sign Up Extra Fields -->
        <div id="signupFields" class="hidden grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label for="fullName" class="block text-xs text-slate-400 mb-1">Full Name</label>
            <input id="fullName" type="text" placeholder="e.g. Ali Raza"
              class="w-full rounded-xl bg-slate-950 border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none" />
          </div>
          <div>
            <label for="referralCode" class="block text-xs text-slate-400 mb-1">Referral / Desk Code (Optional)</label>
            <input id="referralCode" type="text" placeholder="e.g. PRO2026"
              class="w-full rounded-xl bg-slate-950 border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none" />
          </div>
        </div>

        <!-- Email & Password -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label for="authEmail" class="block text-xs text-slate-400 mb-1">Email Address</label>
            <input id="authEmail" type="email" required value="trader@prodesk.io" placeholder="trader@example.com"
              class="w-full rounded-xl bg-slate-950 border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none" />
          </div>
          <div>
            <label for="authPassword" class="block text-xs text-slate-400 mb-1">Password</label>
            <input id="authPassword" type="password" required value="12345678" placeholder="Enter password"
              class="w-full rounded-xl bg-slate-950 border border-slate-700 px-3.5 py-2.5 text-sm text-white focus:border-amber-500 focus:outline-none" />
          </div>
        </div>

        <!-- Subscription Plan & Country Payment Box (Shown ONLY on Sign Up) -->
        <div id="paymentSectionBox" class="hidden rounded-2xl border border-slate-800 bg-slate-950/90 p-4 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <span class="text-xs font-bold text-white">1. Choose Subscription Plan</span>
              <p class="text-[11px] text-slate-400">Select your plan first, then choose country & payment method</p>
            </div>
            <div class="text-right">
              <span id="planPriceDisplay" class="text-sm sm:text-base font-extrabold text-amber-400">$9.90 / mo</span>
              <p id="billingRegionHint" class="text-[10px] text-slate-400">Monthly selected • Instant activation</p>
            </div>
          </div>

          <!-- Step 1: 3 Subscription Plans -->
          <div id="subscriptionPlanBox" class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
            <button type="button" data-plan="free" onclick="selectSubscriptionPlan('free')"
              class="plan-option-btn text-left rounded-xl border border-slate-800 bg-slate-900 hover:border-slate-700 p-3 transition">
              <div class="flex items-center justify-between">
                <span class="text-xs font-bold text-white">1. Free</span>
                <span class="text-[10px] font-bold text-emerald-400">2 Scans Limit</span>
              </div>
              <div data-plan-price="free" class="text-sm font-extrabold font-mono text-emerald-300 mt-1">$0.00 / free</div>
              <p class="text-[10px] text-slate-400 mt-0.5">Includes 2 chart scan accesses</p>
            </button>

            <button type="button" data-plan="monthly" onclick="selectSubscriptionPlan('monthly')"
              class="plan-option-btn text-left rounded-xl border border-amber-500 bg-amber-500/15 p-3 transition">
              <div class="flex items-center justify-between">
                <span class="text-xs font-bold text-white">2. Monthly</span>
                <span class="text-[10px] font-bold text-amber-300">Unlimited</span>
              </div>
              <div data-plan-price="monthly" class="text-sm font-extrabold font-mono text-amber-300 mt-1">$9.90 / mo</div>
              <p class="text-[10px] text-slate-400 mt-0.5">Full scanner + order flow</p>
            </button>

            <button type="button" data-plan="yearly" onclick="selectSubscriptionPlan('yearly')"
              class="plan-option-btn text-left rounded-xl border border-slate-800 bg-slate-900 hover:border-slate-700 p-3 transition">
              <div class="flex items-center justify-between">
                <span class="text-xs font-bold text-white">3. Yearly</span>
                <span class="text-[10px] font-bold text-sky-400">12 Months</span>
              </div>
              <div data-plan-price="yearly" class="text-sm font-extrabold font-mono text-white mt-1">$149.00 / yr</div>
              <p class="text-[10px] text-slate-400 mt-0.5">Full annual access + VIP desk</p>
            </button>
          </div>

          <!-- Step 2: Country & Payment Method -->
          <div id="paymentDetailsSubBox" class="space-y-3 pt-2 border-t border-slate-800">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label for="countrySelect" class="block text-xs text-slate-400 mb-1">2. Country / Billing Region</label>
                <select id="countrySelect" onchange="updateCountryPaymentMethods()"
                  class="w-full rounded-xl bg-slate-900 border border-slate-700 px-3 py-2 text-xs sm:text-sm text-white">
                  <option value="PK" selected>Pakistan</option>
                  <option value="AE">UAE</option>
                  <option value="US">United States</option>
                  <option value="GB">United Kingdom</option>
                  <option value="SA">Saudi Arabia</option>
                </select>
              </div>
              <div>
                <label for="paymentMethodSelect" class="block text-xs text-slate-400 mb-1">3. Payment System</label>
                <select id="paymentMethodSelect" onchange="handlePaymentMethodChange()"
                  class="w-full rounded-xl bg-slate-900 border border-slate-700 px-3 py-2 text-xs sm:text-sm text-white"></select>
              </div>
            </div>

            <!-- Dynamic Card Payment System Box -->
            <div id="cardPaymentFields" class="hidden rounded-xl border border-sky-500/30 bg-slate-900/90 p-3 space-y-2.5">
              <div class="flex items-center justify-between">
                <span class="text-xs font-bold text-sky-300">Card Payment System</span>
                <span class="text-[10px] text-slate-400">Encrypted Entry</span>
              </div>
              <div>
                <label for="cardNumberInput" class="block text-[11px] text-slate-400 mb-1">Card Number</label>
                <input id="cardNumberInput" type="text" maxlength="19" placeholder="4532 •••• •••• 8891"
                  class="w-full rounded-lg bg-slate-950 border border-slate-700 px-3 py-2 text-xs font-mono text-white focus:border-sky-400 focus:outline-none" />
              </div>
              <div class="grid grid-cols-2 gap-2.5">
                <div>
                  <label for="cardExpiryInput" class="block text-[11px] text-slate-400 mb-1">Expiry (MM/YY)</label>
                  <input id="cardExpiryInput" type="text" maxlength="5" placeholder="08/29"
                    class="w-full rounded-lg bg-slate-950 border border-slate-700 px-3 py-2 text-xs font-mono text-white focus:border-sky-400 focus:outline-none" />
                </div>
                <div>
                  <label for="cardCvcInput" class="block text-[11px] text-slate-400 mb-1">CVC / CVV</label>
                  <input id="cardCvcInput" type="text" maxlength="4" placeholder="742"
                    class="w-full rounded-lg bg-slate-950 border border-slate-700 px-3 py-2 text-xs font-mono text-white focus:border-sky-400 focus:outline-none" />
                </div>
              </div>
            </div>

            <!-- Dynamic Local / Wallet / Account Holder Box -->
            <div id="localPaymentFields" class="hidden rounded-xl border border-emerald-500/30 bg-slate-900/90 p-3 space-y-2.5">
              <div class="flex items-center justify-between">
                <span class="text-xs font-bold text-emerald-300">Local Wallet / Transfer Details</span>
                <span class="text-[10px] text-slate-400">Regional Option</span>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                <div>
                  <label for="localAccountInput" class="block text-[11px] text-slate-400 mb-1">Mobile / Wallet / Account ID</label>
                  <input id="localAccountInput" type="text" placeholder="03XX-XXXXXXX or IBAN"
                    class="w-full rounded-lg bg-slate-950 border border-slate-700 px-3 py-2 text-xs font-mono text-white focus:border-emerald-400 focus:outline-none" />
                </div>
                <div>
                  <label for="localAccountHolderInput" class="block text-[11px] text-slate-400 mb-1">Account Holder Name</label>
                  <input id="localAccountHolderInput" type="text" placeholder="e.g. Ali Raza"
                    class="w-full rounded-lg bg-slate-950 border border-slate-700 px-3 py-2 text-xs text-white focus:border-emerald-400 focus:outline-none" />
                </div>
              </div>
            </div>

            <div id="paymentSummaryNote" class="text-[11px] text-amber-300/90 bg-amber-500/10 border border-amber-500/20 rounded-xl px-3 py-2">
              Selected: Monthly ($9.90 / mo) • Click Pay Now or submit to activate.
            </div>

            <!-- Pay Now Action Box -->
            <div class="flex flex-wrap items-center justify-between gap-2.5 pt-1">
              <button type="button" id="payNowBtn" onclick="processPayNow()"
                class="flex-1 min-w-[160px] rounded-xl bg-emerald-500 hover:bg-emerald-400 py-2.5 px-4 text-xs sm:text-sm font-extrabold text-slate-950 shadow-md shadow-emerald-500/20 transition">
                Pay Now (<span id="payNowAmountText">$9.90</span>)
              </button>
              <span id="paymentStatusBadge" class="rounded-xl border border-slate-700 bg-slate-900 px-3 py-2 text-[11px] font-semibold text-slate-300">
                Status: Pending Payment
              </span>
            </div>
          </div>
        </div>

        <button type="submit" id="authSubmitBtn"
          class="w-full rounded-2xl bg-amber-500 hover:bg-amber-400 py-3 text-sm font-extrabold text-slate-950 shadow-lg shadow-amber-500/20 transition">
          Login & Continue →
        </button>
      </form>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- VIEW 2: MAIN WORKSPACE (4 SECTIONS)                       -->
  <!-- ========================================================= -->
  <div id="appView" class="hidden max-w-5xl mx-auto p-3 sm:p-6 pb-16 space-y-5">

    <!-- Top Professional Header -->
    <header class="rounded-3xl border border-slate-800 bg-slate-900/90 p-4 sm:p-5 shadow-xl">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div>
          <div class="flex items-center gap-2">
            <span class="inline-block h-2.5 w-2.5 rounded-full bg-emerald-400"></span>
            <span class="text-[11px] font-semibold uppercase tracking-wider text-emerald-400">Live Structure & Execution Desk</span>
          </div>
          <h1 class="text-lg sm:text-2xl font-extrabold text-white tracking-tight mt-0.5">
            Professional Entry Analysis
          </h1>
          <p class="text-xs text-slate-400">
            Institutional Liquidity, Order Flow Imbalance, Visual Chart Scanner & Risk Sizing
          </p>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <span id="userBadge" class="rounded-xl border border-slate-700 bg-slate-950 px-3 py-1.5 text-xs font-semibold text-amber-300">
            Trader • Monthly
          </span>
          <span id="planTierBadge" class="rounded-xl border border-amber-500/40 bg-amber-500/10 px-3 py-1.5 text-xs font-bold text-amber-300">
            Plan: Monthly
          </span>
          <span id="scanCountBadge" class="rounded-xl border border-slate-700 bg-slate-950 px-3 py-1.5 text-xs text-slate-300">
            Scans: <strong id="scanCountNum" class="text-white">0</strong>
          </span>
          <button type="button" onclick="toggleAdminGateModal()"
            class="rounded-xl border border-amber-500/40 bg-amber-500/15 hover:bg-amber-500/25 px-3 py-1.5 text-xs font-semibold text-amber-300 transition">
            Admin Mode
          </button>
          <button type="button" onclick="logoutUser()"
            class="rounded-xl border border-rose-500/40 bg-rose-500/10 hover:bg-rose-500/20 px-3 py-1.5 text-xs font-semibold text-rose-300 transition">
            Logout
          </button>
        </div>
      </div>

      <!-- Prototype Admin Passcode Gate & Control Drawer -->
      <div id="adminPanelBox" class="hidden mt-4 rounded-2xl border border-amber-500/40 bg-slate-950/95 p-4 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-800 pb-3">
          <div>
            <span class="text-[10px] font-extrabold uppercase tracking-wider text-amber-400">Prototype Control Room</span>
            <h2 class="text-sm sm:text-base font-bold text-white">Admin Access & Plan Simulation Panel</h2>
          </div>
          <button type="button" onclick="closeAdminPanel()"
            class="rounded-xl border border-slate-700 bg-slate-900 hover:bg-slate-800 px-3 py-1.5 text-xs font-semibold text-slate-300">
            Hide Admin Panel
          </button>
        </div>

        <!-- Passcode Gate (shown until unlocked in session) -->
        <div id="adminPasscodeGate" class="flex flex-col sm:flex-row items-stretch sm:items-end gap-3">
          <div class="flex-1">
            <label for="adminPasscodeInput" class="block text-xs text-slate-400 mb-1">Admin Passcode (Prototype Demo: ADMIN2026)</label>
            <input id="adminPasscodeInput" type="password" placeholder="Enter admin passcode"
              class="w-full rounded-xl bg-slate-900 border border-slate-700 px-3.5 py-2 text-xs sm:text-sm font-mono text-white focus:border-amber-500 focus:outline-none" />
          </div>
          <button type="button" onclick="unlockAdminPanel()"
            class="rounded-xl bg-amber-500 hover:bg-amber-400 px-4 py-2 text-xs sm:text-sm font-bold text-slate-950 transition">
            Unlock Admin Controls
          </button>
        </div>

        <!-- Unlocked Admin Controls -->
        <div id="adminUnlockedControls" class="hidden space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <div class="rounded-xl border border-slate-800 bg-slate-900 p-3 space-y-2">
              <span class="text-[11px] font-semibold text-slate-400">1. Switch Active User Plan</span>
              <div class="grid grid-cols-3 gap-1.5">
                <button type="button" onclick="adminSetUserPlan('free')"
                  class="rounded-lg border border-slate-700 bg-slate-950 hover:border-emerald-400 py-1.5 text-[11px] font-bold text-emerald-300">
                  Free (2)
                </button>
                <button type="button" onclick="adminSetUserPlan('monthly')"
                  class="rounded-lg border border-slate-700 bg-slate-950 hover:border-amber-400 py-1.5 text-[11px] font-bold text-amber-300">
                  $9.90/mo
                </button>
                <button type="button" onclick="adminSetUserPlan('yearly')"
                  class="rounded-lg border border-slate-700 bg-slate-950 hover:border-sky-400 py-1.5 text-[11px] font-bold text-sky-300">
                  $149/yr
                </button>
              </div>
              <p class="text-[10px] text-slate-400">Updates pair/TF locks & scan limits immediately.</p>
            </div>

            <div class="rounded-xl border border-slate-800 bg-slate-900 p-3 space-y-2">
              <span class="text-[11px] font-semibold text-slate-400">2. Scan Limit & Counter</span>
              <div class="flex items-center gap-2">
                <button type="button" onclick="adminResetScanCount()"
                  class="flex-1 rounded-lg bg-emerald-500/20 border border-emerald-500/40 hover:bg-emerald-500/30 py-1.5 text-xs fon
