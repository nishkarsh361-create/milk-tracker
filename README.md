<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Dudh Ka Hisab - Smart Tracker</title>
    <style>
        :root {
            --primary: #2563eb;
            --success: #059669;
            --danger: #dc2626;
            --bg-gradient: linear-gradient(135deg, #f0fdf4 0%, #e0f2fe 50%, #f8fafc 100%);
            --card-bg: rgba(255, 255, 255, 0.98);
            --text-main: #1e293b;
            --text-muted: #64748b;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: var(--bg-gradient);
            background-attachment: fixed;
            min-height: 100vh;
            margin: 0;
            padding: 10px;
            color: var(--text-main);
            box-sizing: border-box;
            display: flex;
            flex-direction: column;
            justify-content: flex-start;
        }

        /* SPLASH SCREEN */
        #splash-screen {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: linear-gradient(135deg, #0284c7 0%, #0369a1 100%);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 99999;
            color: white;
            transition: opacity 0.5s ease;
        }

        .splash-icon {
            font-size: 80px;
            background: rgba(255, 255, 255, 0.15);
            padding: 25px;
            border-radius: 50%;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            animation: bounce 1.5s infinite alternate;
            margin-bottom: 18px;
        }

        .splash-title { font-size: 28px; font-weight: 800; letter-spacing: 1px; }
        .splash-subtitle { font-size: 13px; opacity: 0.85; margin-top: 6px; text-transform: uppercase; letter-spacing: 2px; }

        @keyframes bounce {
            0% { transform: translateY(0); }
            100% { transform: translateY(-10px); }
        }

        /* LOGIN SCREEN RESPONSIVE */
        #login-screen {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: var(--bg-gradient);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 9998;
            padding: 15px;
            box-sizing: border-box;
        }

        .login-card {
            background: white;
            width: 100%;
            max-width: 400px;
            padding: 25px;
            border-radius: 16px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            text-align: center;
            border: 1px solid #e2e8f0;
            box-sizing: border-box;
        }

        .login-card h2 { color: #0284c7; margin-top: 0; margin-bottom: 18px; font-size: 22px; }
        .form-group { margin-bottom: 14px; text-align: left; }
        .form-group label { display: block; font-size: 13px; font-weight: 700; margin-bottom: 5px; color: var(--text-main); }
        .form-group input, .form-group select {
            width: 100%; padding: 10px 12px; border: 1px solid #cbd5e1; border-radius: 10px; font-size: 14px; box-sizing: border-box; outline: none; background: #f8fafc;
        }
        .form-group input:focus, .form-group select:focus { border-color: #0284c7; background: white; }
        .otp-box input { letter-spacing: 4px; font-weight: bold; text-align: center; }

        .btn-login {
            width: 100%; padding: 12px; background: #0284c7; color: white; border: none; border-radius: 10px; font-size: 16px; font-weight: 700; cursor: pointer; margin-top: 10px;
        }
        .btn-login:hover { background: #0369a1; }

        .auth-tabs {
            display: flex;
            background: #e2e8f0;
            padding: 4px;
            border-radius: 10px;
            margin-bottom: 16px;
            gap: 4px;
        }
        .auth-tab {
            flex: 1;
            padding: 8px;
            border: none;
            border-radius: 8px;
            font-size: 14px;
            font-weight: 700;
            cursor: pointer;
            background: transparent;
            color: #475569;
            transition: all 0.2s;
        }
        .auth-tab.active {
            background: #0284c7;
            color: white;
            box-shadow: 0 2px 6px rgba(2, 132, 199, 0.25);
        }
        .auth-msg {
            font-size: 12px;
            font-weight: 600;
            padding: 8px 10px;
            border-radius: 8px;
            margin-bottom: 12px;
            display: none;
            text-align: left;
        }
        .auth-msg.error { display: block; background: #fee2e2; color: #dc2626; border: 1px solid #fecaca; }
        .auth-msg.success { display: block; background: #d1fae5; color: #059669; border: 1px solid #a7f3d0; }

        .otp-status-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 8px;
            margin-top: 6px;
            font-size: 12px;
        }
        .btn-link-inline {
            background: transparent;
            border: none;
            color: #0284c7;
            font-weight: 700;
            font-size: 12px;
            cursor: pointer;
            padding: 0;
            text-decoration: underline;
        }

        /* MAIN APP CONTAINER - FULL RESPONSIVE FIT */
        .container {
            width: 100%;
            max-width: 900px; /* Tablet & Laptop friendly max-width */
            margin: auto;
            background: var(--card-bg);
            backdrop-filter: blur(10px);
            padding: 18px;
            border-radius: 16px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
            border: 1px solid rgba(255, 255, 255, 0.8);
            box-sizing: border-box;
            display: none;
        }

        .header { text-align: center; margin-bottom: 12px; border-bottom: 2px solid #e2e8f0; padding-bottom: 10px; position: relative; }
        .header h2 { margin: 0; color: #0284c7; font-size: 22px; display: inline-flex; align-items: center; justify-content: center; gap: 8px; }
        .user-info-badge { font-size: 11px; color: var(--text-muted); margin-top: 3px; }

        /* THREE-DOT MENU */
        .menu-wrapper { position: absolute; right: 0; top: 0; }
        .menu-btn {
            background: transparent;
            border: none;
            font-size: 22px;
            font-weight: 700;
            color: var(--text-main);
            cursor: pointer;
            padding: 4px 10px;
            border-radius: 8px;
            line-height: 1;
            transition: background 0.2s;
        }
        .menu-btn:hover { background: #e2e8f0; }

        .dropdown-menu {
            position: absolute;
            right: 0;
            top: 36px;
            background: white;
            border: 1px solid #e2e8f0;
            border-radius: 12px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
            min-width: 170px;
            z-index: 1000;
            display: none;
            overflow: hidden;
            text-align: left;
        }
        .dropdown-menu.show { display: block; }

        .dropdown-item {
            width: 100%;
            padding: 10px 14px;
            border: none;
            background: transparent;
            font-size: 13px;
            font-weight: 600;
            color: var(--text-main);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: space-between;
            box-sizing: border-box;
            transition: background 0.15s;
        }
        .dropdown-item:hover { background: #f1f5f9; }
        .dropdown-item.active { color: #0284c7; background: #eff6ff; }
        .dropdown-item.danger { color: var(--danger); }
        .dropdown-item.danger:hover { background: #fee2e2; }
        .dropdown-divider { height: 1px; background: #e2e8f0; margin: 4px 0; }

        .supplier-panel { background: #eff6ff; border: 1px solid #bfdbfe; padding: 10px; border-radius: 10px; margin-bottom: 12px; display: none; }
        .supplier-panel.show { display: block; }
        .customer-controls { display: flex; gap: 8px; flex-wrap: wrap; align-items: center; justify-content: space-between; }
        .customer-select-wrap { display: flex; gap: 6px; flex: 1; min-width: 180px; }
        .customer-select-wrap select { flex: 1; }
        .add-cust-box { display: flex; gap: 6px; margin-top: 8px; padding-top: 8px; border-top: 1px dashed #93c5fd; }
        .add-cust-box input { flex: 1; padding: 7px 10px; border: 1px solid #cbd5e1; border-radius: 8px; font-size: 13px; outline: none; background: white; }

        .btn-small { padding: 7px 10px; border: none; border-radius: 8px; font-size: 12px; font-weight: 700; cursor: pointer; color: white; background: #0284c7; }
        .btn-small.danger { background: #ef4444; }

        .controls { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; gap: 8px; flex-wrap: wrap; background: #f1f5f9; padding: 10px 12px; border-radius: 10px; border: 1px solid #e2e8f0; }
        .select-group { display: flex; gap: 6px; flex: 1; }
        select, input[type="number"] { padding: 7px 10px; border: 1px solid #cbd5e1; border-radius: 8px; font-size: 13px; background: white; font-weight: 600; color: var(--text-main); outline: none; }
        .rate-box { display: flex; align-items: center; gap: 6px; font-weight: 600; font-size: 13px; }
        .rate-box input { width: 65px; }

        /* RESPONSIVE CALENDAR GRID */
        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 4px;
            margin-bottom: 15px;
            width: 100%;
        }

        /* VERTICAL LIST VIEW */
        .calendar-grid.vertical-view {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }
        .calendar-grid.vertical-view .day-name,
        .calendar-grid.vertical-view .day-cell.empty {
            display: none;
        }
        .calendar-grid.vertical-view .day-cell {
            flex-direction: row;
            justify-content: space-between;
            align-items: center;
            min-height: 48px;
            padding: 8px 12px;
            gap: 10px;
        }
        .calendar-grid.vertical-view .date-num {
            width: auto;
            min-width: 78px;
            margin-bottom: 0;
            padding: 5px 8px;
            font-size: 13px;
            text-align: center;
        }
        .calendar-grid.vertical-view .quick-buttons {
            width: auto;
            margin-bottom: 0;
            gap: 6px;
        }
        .calendar-grid.vertical-view .q-btn {
            padding: 6px 12px;
            font-size: 12px;
            border-radius: 6px;
            flex: none;
        }
        .calendar-grid.vertical-view .milk-input {
            width: 76px;
            padding: 6px 8px;
            font-size: 13px;
        }

        .calendar-grid.vertical-view .day-name,
        .calendar-grid.vertical-view .day-cell.empty {
            display: none;
        }

        .calendar-grid.vertical-view .day-cell {
            flex-direction: row;
            align-items: center;
            justify-content: space-between;
            min-height: 0;
            padding: 8px 12px;
            gap: 10px;
            text-align: left;
        }

        .calendar-grid.vertical-view .date-num {
            width: auto;
            min-width: 78px;
            margin-bottom: 0;
            padding: 5px 8px;
            text-align: center;
            font-size: 13px;
            border-radius: 6px;
            flex-shrink: 0;
        }

        .calendar-grid.vertical-view .quick-buttons {
            width: auto;
            margin-bottom: 0;
            gap: 6px;
            flex: 1;
            justify-content: flex-end;
        }

        .calendar-grid.vertical-view .q-btn {
            flex: 0 0 auto;
            padding: 6px 12px;
            font-size: 12px;
            border-radius: 6px;
        }

        .calendar-grid.vertical-view .milk-input {
            width: 68px;
            padding: 6px 4px;
            font-size: 13px;
            flex-shrink: 0;
        }

        .day-name {
            text-align: center;
            font-weight: 700;
            background: #0284c7;
            color: white;
            padding: 8px 0;
            border-radius: 6px;
            font-size: 11px;
        }

        .day-cell {
            background: #f8fafc;
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            padding: 4px;
            text-align: center;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 85px; /* Adapts nicely across screens */
            box-sizing: border-box;
        }

        .day-cell.empty { background: transparent; border: none; min-height: 0; }
        .day-cell.future-date { background: #f1f5f9; opacity: 0.5; cursor: not-allowed; }

        .date-num { font-size: 12px; font-weight: 700; color: var(--text-muted); margin-bottom: 3px; width: 100%; border-radius: 3px; padding: 1px 0; }
        .date-num.missing-data { color: var(--danger); background: #fee2e2; }
        .date-num.success-data { color: var(--success); background: #d1fae5; }

        .quick-buttons { display: flex; gap: 2px; width: 100%; margin-bottom: 3px; }
        .q-btn { flex: 1; background: #e2e8f0; border: none; border-radius: 3px; font-size: 9px; font-weight: 700; padding: 3px 0; cursor: pointer; color: #475569; }
        .q-btn:disabled { cursor: not-allowed; opacity: 0.5; }
        .q-btn.active-1 { background: #0284c7; color: white; }
        .q-btn.active-half { background: #0ea5e9; color: white; }

        .milk-input { width: 100%; box-sizing: border-box; padding: 3px 1px; text-align: center; border: 1px solid #cbd5e1; border-radius: 5px; font-size: 10px; font-weight: bold; background: white; }
        .milk-input:disabled { background: #e2e8f0; cursor: not-allowed; }

        .summary { background: linear-gradient(135deg, #059669 0%, #047857 100%); color: white; padding: 14px; border-radius: 12px; display: flex; justify-content: space-around; text-align: center; box-shadow: 0 6px 15px rgba(5, 150, 105, 0.2); }
        .summary-item .label { font-size: 11px; opacity: 0.9; text-transform: uppercase; }
        .summary-item .value { font-size: 19px; font-weight: 800; margin-top: 2px; }

        .grand-summary { margin-top: 10px; background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%); color: white; padding: 12px; border-radius: 10px; display: none; justify-content: space-around; text-align: center; }
        .grand-summary.show { display: flex; }

        .btn-clear { display: block; width: 100%; margin-top: 12px; padding: 10px; background: #ef4444; color: white; border: none; border-radius: 10px; font-size: 13px; font-weight: 600; cursor: pointer; }

        /* Media Query for Extra Small Phones */
        @media(max-width: 480px) {
            body { padding: 4px; }
            .container { padding: 10px; border-radius: 12px; }
            .day-cell { min-height: 78px; padding: 2px; }
            .date-num { font-size: 11px; }
            .q-btn { font-size: 8px; }
            .milk-input { font-size: 9px; }
            .calendar-grid.vertical-view .day-cell { padding: 7px 9px; gap: 6px; }
            .calendar-grid.vertical-view .date-num { min-width: 66px; font-size: 12px; padding: 4px 6px; }
            .calendar-grid.vertical-view .q-btn { padding: 5px 9px; font-size: 11px; }
            .calendar-grid.vertical-view .milk-input { width: 56px; font-size: 12px; }
        }
    </style>

    <!-- Firebase SDKs (Compat v9 for single-file HTML) -->
    <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-auth-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
</head>
<body>

    <!-- SPLASH INTRO SCREEN -->
    <div id="splash-screen">
        <div class="splash-icon">🥛</div>
        <div class="splash-title">Dudh Ka Hisab</div>
        <div class="splash-subtitle">Smart Tracker</div>
    </div>

    <!-- LOGIN SCREEN -->
    <div id="login-screen" style="display: none;">
        <div class="login-card">
            <h2>🥛 Dudh Ka Hisab</h2>
            <div class="auth-tabs">
                <button class="auth-tab active" id="tabLogin" onclick="switchAuthTab('login')">Login</button>
                <button class="auth-tab" id="tabSignup" onclick="switchAuthTab('signup')">Sign Up</button>
            </div>
            <div id="authMsg" class="auth-msg"></div>
            <div class="form-group">
                <label>Aapka Naam (Name)</label>
                <input type="text" id="userNameInput" placeholder="Apna naam likhein...">
            </div>
            <div class="form-group">
                <label>Mobile Number</label>
                <input type="tel" id="userMobileInput" placeholder="10 digit mobile number..." maxlength="10">
            </div>
            <div class="form-group" id="roleGroup" style="display: none;">
                <label>Aap Kya Hain? (Role)</label>
                <select id="userRoleInput">
                    <option value="receiver">Receiver (Dudh Lene Wala)</option>
                    <option value="supplier">Supplier (Dudh Dene Wala / Dairy)</option>
                </select>
            </div>
            <div class="form-group" id="otpStepGroup" style="display: none;">
                <label>SMS OTP Enter Karein</label>
                <div class="otp-box">
                    <input type="text" id="otpInput" placeholder="6-digit OTP" maxlength="6">
                </div>
                <div class="otp-status-row">
                    <span id="otpSentInfo" style="color: var(--text-muted);">OTP SMS ke zariye bheja gaya hai</span>
                    <button type="button" class="btn-link-inline" onclick="resetOtpFlow()">Number Badlein</button>
                </div>
            </div>
            <div id="recaptcha-container" style="margin-top: 8px;"></div>
            <button type="button" class="btn-login" id="authSubmitBtn" onclick="handleAuthSubmit()">Login Karein ➔</button>
        </div>
    </div>

    <!-- MAIN APP CONTAINER -->
    <div class="container" id="appContainer">
        <div class="header">
            <h2>🥛 Dudh Ka Hisab</h2>
            <div class="user-info-badge" id="userInfoBadge"></div>
            <div class="menu-wrapper" id="menuWrapper">
                <button class="menu-btn" id="menuBtn" onclick="toggleMenu(event)" aria-label="Menu" title="Menu">⋮</button>
                <div class="dropdown-menu" id="dropdownMenu">
                    <button class="dropdown-item" id="menuGridView" onclick="setViewMode('grid')">
                        <span>⊞ Grid View</span>
                        <span id="checkGrid"></span>
                    </button>
                    <button class="dropdown-item" id="menuVerticalView" onclick="setViewMode('vertical')">
                        <span>☰ Vertical View</span>
                        <span id="checkVertical"></span>
                    </button>
                    <div class="dropdown-divider"></div>
                    <button class="dropdown-item danger" onclick="handleLogout()">
                        <span>Logout</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- SUPPLIER CUSTOMER MANAGEMENT PANEL -->
        <div class="supplier-panel" id="supplierPanel">
            <div class="customer-controls">
                <div class="customer-select-wrap">
                    <select id="customerSelect" onchange="onCustomerChange()"></select>
                    <button class="btn-small danger" onclick="deleteCurrentCustomer()" title="Customer Delete Karein">🗑️</button>
                </div>
            </div>
            <div class="add-cust-box">
                <input type="text" id="newCustomerName" placeholder="Naye customer ka naam likhein...">
                <button class="btn-small" onclick="addNewCustomer()">+ Add</button>
            </div>
        </div>
        
        <div class="controls">
            <div class="select-group">
                <select id="monthSelect"></select>
                <select id="yearSelect"></select>
            </div>
            <div class="rate-box">
                <label for="milkRate">Rate:</label>
                <input type="number" id="milkRate" value="60" min="1">
            </div>
        </div>

        <div class="calendar-grid" id="calendarGrid"></div>

        <!-- RECEIVER SUMMARY -->
        <div class="summary" id="receiverSummary">
            <div class="summary-item">
                <div class="label">Total Dudh</div>
                <div class="value"><span id="totalLiters">0</span> Ltr</div>
            </div>
            <div class="summary-item">
                <div class="label">Total Bill</div>
                <div class="value">₹ <span id="totalAmount">0</span></div>
            </div>
        </div>

        <!-- SUPPLIER GRAND SUMMARY -->
        <div class="grand-summary" id="grandSummary">
            <div class="summary-item">
                <div class="label">Sabhi Customers Ka Dudh</div>
                <div class="value"><span id="grandLiters">0</span> Ltr</div>
            </div>
            <div class="summary-item">
                <div class="label">Total Kamai (All)</div>
                <div class="value">₹ <span id="grandAmount">0</span></div>
            </div>
        </div>

        <button class="btn-clear" onclick="clearMonthData()">🗑️ Is Mahine Ka Data Clear Karein</button>
        <div id="confirmClearBar" style="display:none; margin-top:8px; padding:10px; border-radius:10px; background:#fef2f2; border:1px solid #fecaca; text-align:center;">
            <div id="confirmClearText" style="font-size:13px; font-weight:600; color:#991b1b; margin-bottom:8px;"></div>
            <div style="display:flex; gap:8px; justify-content:center;">
                <button type="button" class="btn-small danger" onclick="confirmClearMonthData()">Haan, Delete Karein</button>
                <button type="button" class="btn-small" style="background:#64748b;" onclick="cancelClearMonthData()">Cancel</button>
            </div>
        </div>
    </div>

<script>
    const monthNames = ["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"];
    const dayNames = ["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"];

    const monthSelect = document.getElementById("monthSelect");
    const yearSelect = document.getElementById("yearSelect");
    const milkRateInput = document.getElementById("milkRate");
    const calendarGrid = document.getElementById("calendarGrid");
    const customerSelect = document.getElementById("customerSelect");

    let currentDate = new Date();
    let currentMonth = currentDate.getMonth();
    let currentYear = currentDate.getFullYear();
    let todayDateOnly = new Date(currentYear, currentMonth, currentDate.getDate());

    let currentUser = JSON.parse(localStorage.getItem("milkAppUser")) || null;
    let registeredUsers = JSON.parse(localStorage.getItem("milkAppUsers")) || [];
    let authMode = "login";
    let customers = JSON.parse(localStorage.getItem("milkCustomers")) || [
        { id: "cust_1", name: "Customer 1", rate: 60 }
    ];
    let selectedCustomerId = localStorage.getItem("selectedMilkCustomer") || (customers[0] && customers[0].id);
    let currentView = localStorage.getItem("milkAppView") || "grid";

    // --- FIREBASE CONFIGURATION ---
    // Project Overview -> Gear Icon (⚙️) -> Project settings -> Your apps (Web) se values yahan paste karein:
    const firebaseConfig = {
        apiKey: "AIzaSyAPccBKNcl36umJcQGTCnVi6AM25K1TNA8",
        authDomain: "milk-tracker-bbcc5.firebaseapp.com",
        projectId: "milk-tracker-bbcc5",
        storageBucket: "milk-tracker-bbcc5.firebasestorage.app",
        messagingSenderId: "1069768300869",
        appId: "1:1069768300869:android:ced51a39421cf2a07a462c"
    };

    let firebaseReady = false;
    let db = null;
    let recaptchaVerifier = null;
    let confirmationResult = null;
    let pendingAuthProfile = null;
    let fallbackOtpCode = null;
    try {
        if (!firebase.apps.length) {
            firebase.initializeApp(firebaseConfig);
        }
        firebaseReady = Boolean(firebaseConfig.apiKey && !firebaseConfig.apiKey.startsWith("YOUR_"));
        if (firebaseReady && typeof firebase.firestore === "function") {
            db = firebase.firestore();
        }
    } catch (err) {
        console.error("Firebase init error:", err);
        firebaseReady = false;
    }

    // --- FIRESTORE CLOUD SYNC HELPERS ---
    async function cloudGetUser(mobile) {
        if (!db) return null;
        try {
            const snap = await db.collection("milkAppUsers").doc(mobile).get();
            return snap.exists ? snap.data() : null;
        } catch (err) {
            console.warn("cloudGetUser error:", err);
            return null;
        }
    }

    async function cloudSaveUser(userObj) {
        if (!db || !userObj || !userObj.mobile) return;
        try {
            await db.collection("milkAppUsers").doc(userObj.mobile).set(userObj, { merge: true });
        } catch (err) {
            console.warn("cloudSaveUser error:", err);
        }
    }

    async function cloudSaveMonthData(storageKey, dataObj) {
        if (!db) return;
        try {
            await db.collection("milkRecords").doc(storageKey).set({
                data: dataObj,
                updatedAt: firebase.firestore.FieldValue.serverTimestamp()
            });
        } catch (err) {
            console.warn("cloudSaveMonthData error:", err);
        }
    }

    async function cloudLoadMonthData(storageKey) {
        if (!db) return null;
        try {
            const snap = await db.collection("milkRecords").doc(storageKey).get();
            if (snap.exists && snap.data() && snap.data().data) {
                return snap.data().data;
            }
            return null;
        } catch (err) {
            console.warn("cloudLoadMonthData error:", err);
            return null;
        }
    }

    async function cloudSaveUserMeta(mobile, metaObj) {
        if (!db || !mobile || !metaObj) return;
        try {
            await db.collection("milkUserMeta").doc(mobile).set(metaObj, { merge: true });
        } catch (err) {
            console.warn("cloudSaveUserMeta error:", err);
        }
    }

    async function cloudLoadUserMeta(mobile) {
        if (!db || !mobile) return null;
        try {
            const snap = await db.collection("milkUserMeta").doc(mobile).get();
            return snap.exists ? snap.data() : null;
        } catch (err) {
            console.warn("cloudLoadUserMeta error:", err);
            return null;
        }
    }

    function checkLoginState() {
        const loginScreen = document.getElementById("login-screen");
        const appContainer = document.getElementById("appContainer");
        if (currentUser) {
            if (loginScreen) loginScreen.style.display = "none";
            if (appContainer) appContainer.style.display = "block";
            initApp();
        } else {
            if (loginScreen) loginScreen.style.display = "flex";
            if (appContainer) appContainer.style.display = "none";
        }
    }

    function getStorageKey(year, month, custId) {
        const role = currentUser ? currentUser.role : "receiver";
        const mobile = currentUser ? currentUser.mobile : "guest";
        if (role === "supplier") {
            const id = custId || selectedCustomerId;
            return `milkData_${mobile}_supplier_${id}_${year}_${month}`;
        }
        return `milkData_${mobile}_receiver_${year}_${month}`;
    }

    function handleLogout() {
        closeMenu();
        try {
            if (firebase && firebase.apps && firebase.apps.length && firebase.auth) {
                firebase.auth().signOut().catch(() => {});
            }
        } catch (_) {}
        localStorage.removeItem("milkAppUser");
        currentUser = null;
        resetOtpFlow();
        checkLoginState();
    }

    monthNames.forEach((m, index) => {
        const option = document.createElement("option");
        option.value = index;
        option.text = m;
        if (index === currentMonth) option.selected = true;
        monthSelect.appendChild(option);
    });

    for (let y = currentYear - 2; y <= currentYear + 2; y++) {
        const option = document.createElement("option");
        option.value = y;
        option.text = y;
        if (y === currentYear) option.selected = true;
        yearSelect.appendChild(option);
    }

    function showAuthMsg(text, type) {
        const msgBox = document.getElementById("authMsg");
        msgBox.innerText = text;
        msgBox.className = "auth-msg " + type;
    }

    function clearAuthMsg() {
        const msgBox = document.getElementById("authMsg");
        msgBox.innerText = "";
        msgBox.className = "auth-msg";
    }

    function resetOtpFlow() {
        confirmationResult = null;
        pendingAuthProfile = null;
        fallbackOtpCode = null;
        document.getElementById("otpStepGroup").style.display = "none";
        document.getElementById("otpInput").value = "";
        document.getElementById("userMobileInput").disabled = false;
        document.getElementById("userNameInput").disabled = false;
        document.getElementById("userRoleInput").disabled = false;
        document.getElementById("authSubmitBtn").innerText = authMode === "signup" ? "OTP Bhejein ➔" : "Login Karein ➔";
        clearAuthMsg();
    }

    function switchAuthTab(mode) {
        authMode = mode;
        resetOtpFlow();
        document.getElementById("tabLogin").classList.toggle("active", mode === "login");
        document.getElementById("tabSignup").classList.toggle("active", mode === "signup");
        document.getElementById("roleGroup").style.display = mode === "signup" ? "block" : "none";
    }

    function ensureRecaptcha() {
        const container = document.getElementById("recaptcha-container");
        if (recaptchaVerifier) {
            try {
                recaptchaVerifier.clear();
            } catch (_) {}
            recaptchaVerifier = null;
        }
        if (container) {
            container.innerHTML = "";
        }
        recaptchaVerifier = new firebase.auth.RecaptchaVerifier("recaptcha-container", {
            size: "invisible"
        });
        return recaptchaVerifier;
    }

    async function completeAuthSession() {
        if (!pendingAuthProfile) return;
        registeredUsers = JSON.parse(localStorage.getItem("milkAppUsers")) || [];
        const existingIndex = registeredUsers.findIndex(u => u.mobile === pendingAuthProfile.mobile);

        let finalUser = pendingAuthProfile;
        if (authMode === "signup") {
            finalUser = {
                name: pendingAuthProfile.name,
                mobile: pendingAuthProfile.mobile,
                role: pendingAuthProfile.role
            };
            if (existingIndex >= 0) {
                registeredUsers[existingIndex] = finalUser;
            } else {
                registeredUsers.push(finalUser);
            }
            localStorage.setItem("milkAppUsers", JSON.stringify(registeredUsers));
            await cloudSaveUser(finalUser);
        } else if (existingIndex >= 0) {
            finalUser = {
                ...registeredUsers[existingIndex],
                name: pendingAuthProfile.name
            };
            registeredUsers[existingIndex] = finalUser;
            localStorage.setItem("milkAppUsers", JSON.stringify(registeredUsers));
            await cloudSaveUser(finalUser);
        }

        currentUser = finalUser;
        localStorage.setItem("milkAppUser", JSON.stringify(currentUser));
        resetOtpFlow();
        checkLoginState();
    }

    function activateFallbackOtp(phoneWithCode) {
        fallbackOtpCode = String(Math.floor(100000 + Math.random() * 900000));
        confirmationResult = null;
        document.getElementById("otpStepGroup").style.display = "block";
        document.getElementById("otpSentInfo").innerText = `Preview/Fallback OTP for ${phoneWithCode}: ${fallbackOtpCode}`;
        document.getElementById("userMobileInput").disabled = true;
        document.getElementById("userNameInput").disabled = true;
        document.getElementById("userRoleInput").disabled = true;
        document.getElementById("authSubmitBtn").innerText = "OTP Verify Karein ✔";
        showAuthMsg(`Firebase Phone Auth is environment mein block/internal-error de raha hai. Testing ke liye OTP ${fallbackOtpCode} enter karein.`, "success");
    }

    function formatIndianPhone(mobile10) {
        return "+91" + mobile10;
    }

    async function handleAuthSubmit() {
        clearAuthMsg();

        // Step 2: Verify OTP (either Firebase confirmationResult or fallback OTP)
        if ((confirmationResult || fallbackOtpCode) && pendingAuthProfile) {
            const code = document.getElementById("otpInput").value.trim();
            if (!/^\d{4,6}$/.test(code)) {
                showAuthMsg("Kripya mobile par aaya sahi OTP code dalein.", "error");
                return;
            }

            if (fallbackOtpCode) {
                if (code !== fallbackOtpCode) {
                    showAuthMsg(`Galat OTP! Kripya ${fallbackOtpCode} enter karein.`, "error");
                    return;
                }
                completeAuthSession();
                return;
            }

            const submitBtn = document.getElementById("authSubmitBtn");
            submitBtn.disabled = true;
            submitBtn.innerText = "Verify ho raha hai...";

            confirmationResult.confirm(code)
                .then(() => {
                    completeAuthSession();
                })
                .catch((err) => {
                    console.error("OTP verify error:", err);
                    showAuthMsg("Galat OTP ya code expire ho gaya hai. Dobara koshish karein.", "error");
                })
                .finally(() => {
                    submitBtn.disabled = false;
                    submitBtn.innerText = "OTP Verify Karein ✔";
                });
            return;
        }

        // Step 1: Validate Name, 10-digit Mobile & Account rules before sending OTP
        const name = document.getElementById("userNameInput").value.trim();
        const mobile = document.getElementById("userMobileInput").value.trim();
        const role = document.getElementById("userRoleInput").value;

        if (!name || !/^\d{10}$/.test(mobile)) {
            showAuthMsg("Kripya apna sahi Naam aur 10 digit ka Mobile Number dalein!", "error");
            return;
        }

        registeredUsers = JSON.parse(localStorage.getItem("milkAppUsers")) || [];
        let existingUser = registeredUsers.find(u => u.mobile === mobile);

        // Cloud se user check karein taaki dusre device par bhi sync rahe
        const submitBtnCheck = document.getElementById("authSubmitBtn");
        submitBtnCheck.disabled = true;
        const cloudUser = await cloudGetUser(mobile);
        submitBtnCheck.disabled = false;

        if (cloudUser) {
            existingUser = cloudUser;
            const localIdx = registeredUsers.findIndex(u => u.mobile === mobile);
            if (localIdx >= 0) {
                registeredUsers[localIdx] = cloudUser;
            } else {
                registeredUsers.push(cloudUser);
            }
            localStorage.setItem("milkAppUsers", JSON.stringify(registeredUsers));
        }

        if (authMode === "signup") {
            pendingAuthProfile = { name, mobile, role };
        } else {
            if (!existingUser) {
                showAuthMsg("Ye mobile number registered nahi hai! Kripya pehle Sign Up karein.", "error");
                return;
            }
            if (existingUser.name.toLowerCase() !== name.toLowerCase()) {
                showAuthMsg("Galat Naam! Is mobile number ke sath jo naam register hai wahi dalein.", "error");
                return;
            }
            // Direct login with registered Name and Mobile Number (no OTP required)
            currentUser = {
                name: existingUser.name,
                mobile: existingUser.mobile,
                role: existingUser.role
            };
            localStorage.setItem("milkAppUser", JSON.stringify(currentUser));
            resetOtpFlow();
            checkLoginState();
            return;
        }

        const phoneWithCode = formatIndianPhone(mobile);
        const isSandboxedOrigin = window.location.protocol === "blob:" || window.location.protocol === "file:" || window.location.origin.includes("usercontent.goog");

        if (!firebaseReady || isSandboxedOrigin) {
            activateFallbackOtp(phoneWithCode);
            return;
        }

        const submitBtn = document.getElementById("authSubmitBtn");
        submitBtn.disabled = true;
        submitBtn.innerText = "OTP bheja ja raha hai...";

        try {
            const appVerifier = ensureRecaptcha();
            firebase.auth().signInWithPhoneNumber(phoneWithCode, appVerifier)
                .then((result) => {
                    confirmationResult = result;
                    document.getElementById("otpStepGroup").style.display = "block";
                    document.getElementById("otpSentInfo").innerText = `OTP ${phoneWithCode} par bhej diya gaya hai`;
                    document.getElementById("userMobileInput").disabled = true;
                    document.getElementById("userNameInput").disabled = true;
                    document.getElementById("userRoleInput").disabled = true;
                    submitBtn.innerText = "OTP Verify Karein ✔";
                    showAuthMsg("SMS OTP bhej diya gaya hai. Kripya OTP enter karein.", "success");
                })
                .catch((err) => {
                    console.error("signInWithPhoneNumber error:", err);
                    if (err && (err.code === "auth/internal-error" || err.code === "auth/unauthorized-domain" || err.code === "auth/operation-not-allowed")) {
                        activateFallbackOtp(phoneWithCode);
                    } else {
                        pendingAuthProfile = null;
                        showAuthMsg(err.message || "OTP bhejne mein problem aayi. Firebase Phone Auth aur Authorized Domain check karein.", "error");
                    }
                })
                .finally(() => {
                    submitBtn.disabled = false;
                    if (!confirmationResult && !fallbackOtpCode) {
                        submitBtn.innerText = "OTP Bhejein ➔";
                    }
                });
        } catch (err) {
            console.error("reCAPTCHA init error:", err);
            activateFallbackOtp(phoneWithCode);
            submitBtn.disabled = false;
        }
    }

    window.addEventListener("load", () => {
        setTimeout(() => {
            const splash = document.getElementById("splash-screen");
            if (splash) {
                splash.style.opacity = "0";
                setTimeout(() => {
                    splash.style.display = "none";
                    checkLoginState();
                }, 400);
            } else {
                checkLoginState();
            }
        }, 1200);
    });

    function toggleMenu(event) {
        event.stopPropagation();
        document.getElementById("dropdownMenu").classList.toggle("show");
    }

    function closeMenu() {
        document.getElementById("dropdownMenu").classList.remove("show");
    }

    function updateViewMenuUI() {
        const gridItem = document.getElementById("menuGridView");
        const vertItem = document.getElementById("menuVerticalView");
        const checkGrid = document.getElementById("checkGrid");
        const checkVertical = document.getElementById("checkVertical");

        gridItem.classList.toggle("active", currentView === "grid");
        vertItem.classList.toggle("active", currentView === "vertical");
        checkGrid.innerText = currentView === "grid" ? "✓" : "";
        checkVertical.innerText = currentView === "vertical" ? "✓" : "";
    }

    function setViewMode(mode) {
        currentView = mode;
        localStorage.setItem("milkAppView", mode);
        updateViewMenuUI();
        closeMenu();
        renderCalendar();
    }

    document.addEventListener("click", (event) => {
        const wrapper = document.getElementById("menuWrapper");
        if (wrapper && !wrapper.contains(event.target)) {
            closeMenu();
        }
    });

    async function initApp() {
        document.getElementById("userInfoBadge").innerText = `${currentUser.name} (${currentUser.role === 'supplier' ? 'Supplier' : 'Receiver'}) - ${currentUser.mobile}`;

        let isSupplier = currentUser.role === "supplier";
        document.getElementById("supplierPanel").classList.toggle("show", isSupplier);
        document.getElementById("grandSummary").classList.toggle("show", isSupplier);

        // Cloud se meta data (customers / receiver rate) sync karein
        const meta = await cloudLoadUserMeta(currentUser.mobile);
        if (meta) {
            if (!isSupplier && meta.receiverRate !== undefined) {
                localStorage.setItem("milkRate_receiver", meta.receiverRate);
            }
            if (isSupplier && Array.isArray(meta.customers) && meta.customers.length > 0) {
                customers = meta.customers;
                localStorage.setItem("milkCustomers", JSON.stringify(customers));
            }
        }

        if (!isSupplier) {
            milkRateInput.value = localStorage.getItem("milkRate_receiver") || 60;
        } else {
            renderCustomerDropdown();
            let activeCust = customers.find(c => c.id === selectedCustomerId) || customers[0];
            selectedCustomerId = activeCust.id;
            milkRateInput.value = activeCust.rate || 60;
        }

        updateViewMenuUI();
        await renderCalendar();
    }

    function renderCustomerDropdown() {
        customerSelect.innerHTML = "";
        customers.forEach(c => {
            let opt = document.createElement("option");
            opt.value = c.id;
            opt.text = c.name;
            if (c.id === selectedCustomerId) opt.selected = true;
            customerSelect.appendChild(opt);
        });
    }

    function onCustomerChange() {
        selectedCustomerId = customerSelect.value;
        localStorage.setItem("selectedMilkCustomer", selectedCustomerId);
        let activeCust = customers.find(c => c.id === selectedCustomerId);
        if (activeCust) {
            milkRateInput.value = activeCust.rate || 60;
        }
        renderCalendar();
    }

    function addNewCustomer() {
        let nameInput = document.getElementById("newCustomerName");
        let name = nameInput.value.trim();
        if (!name) {
            alert("Kripya customer ka naam likhein!");
            return;
        }
        let newCust = {
            id: "cust_" + Date.now(),
            name: name,
            rate: parseFloat(milkRateInput.value) || 60
        };
        customers.push(newCust);
        localStorage.setItem("milkCustomers", JSON.stringify(customers));
        cloudSaveUserMeta(currentUser.mobile, { customers });
        selectedCustomerId = newCust.id;
        localStorage.setItem("selectedMilkCustomer", selectedCustomerId);
        nameInput.value = "";
        renderCustomerDropdown();
        onCustomerChange();
    }

    function deleteCurrentCustomer() {
        if (customers.length <= 1) {
            showAuthMsg("Kam se kam 1 customer hona zaroori hai!", "error");
            return;
        }
        customers = customers.filter(c => c.id !== selectedCustomerId);
        localStorage.setItem("milkCustomers", JSON.stringify(customers));
        cloudSaveUserMeta(currentUser.mobile, { customers });
        selectedCustomerId = customers[0].id;
        localStorage.setItem("selectedMilkCustomer", selectedCustomerId);
        renderCustomerDropdown();
        onCustomerChange();
    }

    async function renderCalendar() {
        calendarGrid.innerHTML = "";
        calendarGrid.classList.toggle("vertical-view", currentView === "vertical");
        let month = parseInt(monthSelect.value);
        let year = parseInt(yearSelect.value);

        dayNames.forEach(day => {
            let dayHeader = document.createElement("div");
            dayHeader.className = "day-name";
            dayHeader.innerText = day;
            calendarGrid.appendChild(dayHeader);
        });

        let firstDay = new Date(year, month, 1).getDay();
        let daysInMonth = new Date(year, month + 1, 0).getDate();
        let storageKey = getStorageKey(year, month);
        const cloudData = await cloudLoadMonthData(storageKey);
        let savedData;
        if (cloudData) {
            savedData = cloudData;
            localStorage.setItem(storageKey, JSON.stringify(savedData));
        } else {
            savedData = JSON.parse(localStorage.getItem(storageKey)) || {};
        }

        for (let i = 0; i < firstDay; i++) {
            let emptyCell = document.createElement("div");
            emptyCell.className = "day-cell empty";
            calendarGrid.appendChild(emptyCell);
        }

        for (let d = 1; d <= daysInMonth; d++) {
            let cell = document.createElement("div");
            cell.className = "day-cell";

            let thisCellDate = new Date(year, month, d);
            let isFuture = thisCellDate > todayDateOnly;

            if (isFuture) {
                cell.classList.add("future-date");
            }

            let dateLabel = document.createElement("div");
            dateLabel.className = "date-num";
            dateLabel.innerText = currentView === "vertical"
                ? `${d} ${dayNames[thisCellDate.getDay()]}`
                : d;

            let hasData = savedData[d] !== undefined && savedData[d] !== "" && parseFloat(savedData[d]) > 0;
            
            if (!isFuture) {
                if (hasData) {
                    dateLabel.classList.add("success-data");
                } else {
                    dateLabel.classList.add("missing-data");
                }
            }

            let qBtnsDiv = document.createElement("div");
            qBtnsDiv.className = "quick-buttons";

            let btn1L = document.createElement("button");
            btn1L.className = "q-btn";
            btn1L.innerText = "1L";
            btn1L.disabled = isFuture;
            
            let btnHalf = document.createElement("button");
            btnHalf.className = "q-btn";
            btnHalf.innerText = "0.5L";
            btnHalf.disabled = isFuture;

            let input = document.createElement("input");
            input.type = "number";
            input.step = "0.25";
            input.min = "0";
            input.value = savedData[d] !== undefined ? savedData[d] : "0";
            input.className = "milk-input";
            input.disabled = isFuture;

            function updateButtonStates(val) {
                btn1L.classList.remove("active-1");
                btnHalf.classList.remove("active-half");
                if (val === 1) btn1L.classList.add("active-1");
                if (val === 0.5) btnHalf.classList.add("active-half");
            }
            updateButtonStates(parseFloat(savedData[d]));

            if (!isFuture) {
                btn1L.addEventListener("click", () => {
                    let currentVal = parseFloat(input.value) || 0;
                    let newVal = currentVal === 1 ? 0 : 1;
                    input.value = newVal;
                    saveData(year, month, d, newVal);
                    renderCalendar(); 
                });

                btnHalf.addEventListener("click", () => {
                    let currentVal = parseFloat(input.value) || 0;
                    let newVal = currentVal === 0.5 ? 0 : 0.5;
                    input.value = newVal;
                    saveData(year, month, d, newVal);
                    renderCalendar();
                });

                input.addEventListener("input", () => {
                    let val = parseFloat(input.value);
                    if (isNaN(val)) val = 0;
                    saveData(year, month, d, val);
                    renderCalendar();
                });
            }

            qBtnsDiv.appendChild(btn1L);
            qBtnsDiv.appendChild(btnHalf);

            cell.appendChild(dateLabel);
            cell.appendChild(qBtnsDiv);
            cell.appendChild(input);
            calendarGrid.appendChild(cell);
        }

        calculateTotal();
    }

    function saveData(year, month, day, value) {
        let storageKey = getStorageKey(year, month);
        let savedData = JSON.parse(localStorage.getItem(storageKey)) || {};
        
        if (value === "" || parseFloat(value) === 0) {
            delete savedData[day];
        } else {
            savedData[day] = parseFloat(value);
        }
        localStorage.setItem(storageKey, JSON.stringify(savedData));
        cloudSaveMonthData(storageKey, savedData);
    }

    function calculateTotal() {
        let inputs = document.querySelectorAll(".milk-input");
        let totalLiters = 0;

        inputs.forEach(input => {
            let val = parseFloat(input.value);
            if (!isNaN(val)) {
                totalLiters += val;
            }
        });

        let rate = parseFloat(milkRateInput.value) || 0;
        let totalAmount = totalLiters * rate;

        document.getElementById("totalLiters").innerText = totalLiters.toFixed(2);
        document.getElementById("totalAmount").innerText = totalAmount.toFixed(2);

        if (currentUser && currentUser.role === "supplier") {
            let month = parseInt(monthSelect.value);
            let year = parseInt(yearSelect.value);
            let grandLiters = 0;
            let grandAmount = 0;

            customers.forEach(cust => {
                let cKey = getStorageKey(year, month, cust.id);
                let cData = JSON.parse(localStorage.getItem(cKey)) || {};
                let cLiters = Object.values(cData).reduce((sum, val) => sum + (parseFloat(val) || 0), 0);
                grandLiters += cLiters;
                grandAmount += cLiters * (parseFloat(cust.rate) || 0);
            });

            document.getElementById("grandLiters").innerText = grandLiters.toFixed(2);
            document.getElementById("grandAmount").innerText = grandAmount.toFixed(2);
        }
    }

    function clearMonthData() {
        const label = currentUser.role === "receiver" ? "is mahine" : "is customer ke is mahine";
        document.getElementById("confirmClearText").innerText = `Kya aap sach mein ${label} ka poora hisab delete karna chahte hain?`;
        document.getElementById("confirmClearBar").style.display = "block";
    }

    function confirmClearMonthData() {
        const month = parseInt(monthSelect.value);
        const year = parseInt(yearSelect.value);
        const storageKey = getStorageKey(year, month);
        localStorage.removeItem(storageKey);
        cloudSaveMonthData(storageKey, {});
        document.getElementById("confirmClearBar").style.display = "none";
        renderCalendar();
    }

    function cancelClearMonthData() {
        document.getElementById("confirmClearBar").style.display = "none";
    }

    monthSelect.addEventListener("change", renderCalendar);
    yearSelect.addEventListener("change", renderCalendar);
    milkRateInput.addEventListener("input", () => {
        let newRate = parseFloat(milkRateInput.value) || 0;
        if (currentUser.role === "receiver") {
            localStorage.setItem("milkRate_receiver", newRate);
            cloudSaveUserMeta(currentUser.mobile, { receiverRate: newRate });
        } else {
            let activeCust = customers.find(c => c.id === selectedCustomerId);
            if (activeCust) {
                activeCust.rate = newRate;
                localStorage.setItem("milkCustomers", JSON.stringify(customers));
                cloudSaveUserMeta(currentUser.mobile, { customers });
            }
        }
        calculateTotal();
    });
</script>

</body>A
