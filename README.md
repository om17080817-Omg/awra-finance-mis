<!DOCTYPE html>
<html lang="am">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>የወረዳ ፋይናንስ MIS - Woreda Finance & Payroll MIS</title>
  <style>
    :root {
      --green-dark: #14532d;
      --green-main: #15803d;
      --green-light: #22c55e;
      --green-soft: #dcfce7;
      --bg: #f3f7f4;
      --card: #ffffff;
      --text: #111827;
      --muted: #4b5563;
      --border: #d1d5db;
      --danger: #b91c1c;
      --danger-soft: #fee2e2;
      --warn: #b45309;
      --warn-soft: #fef3c7;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
    }

    .app-shell {
      display: flex;
      min-height: 100vh;
    }

    /* Sidebar */
    .sidebar {
      width: 260px;
      background: linear-gradient(180deg, var(--green-dark), var(--green-main));
      color: #fff;
      padding: 20px 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      flex-shrink: 0;
    }

    .brand {
      padding: 10px 12px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.2);
      margin-bottom: 6px;
    }

    .brand h2 {
      font-size: 1.05rem;
      line-height: 1.35;
    }

    .brand small {
      color: #bbf7d0;
      display: block;
      margin-top: 4px;
    }

    .nav-btn {
      width: 100%;
      text-align: left;
      background: transparent;
      color: #ecfdf5;
      border: none;
      padding: 11px 14px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 0.95rem;
      display: flex;
      align-items: center;
      gap: 8px;
      transition: background 0.15s;
    }

    .nav-btn:hover,
    .nav-btn.active {
      background: rgba(255, 255, 255, 0.18);
      font-weight: 600;
    }

    .role-box {
      margin-top: auto;
      background: rgba(0, 0, 0, 0.2);
      padding: 12px;
      border-radius: 10px;
      font-size: 0.85rem;
    }

    .role-box label {
      display: block;
      margin-bottom: 6px;
      color: #d1fae5;
    }

    .role-box select {
      width: 100%;
      padding: 7px 8px;
      border-radius: 6px;
      border: none;
      color: var(--text);
      font-weight: 600;
    }

    /* Main Content */
    .main {
      flex: 1;
      padding: 22px;
      overflow-y: auto;
    }

    .topbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      background: var(--card);
      padding: 14px 18px;
      border-radius: 12px;
      border: 1px solid var(--border);
      margin-bottom: 18px;
    }

    .topbar h1 {
      font-size: 1.25rem;
      color: var(--green-dark);
    }

    .status-pill {
      background: var(--green-soft);
      color: var(--green-dark);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
    }

    .section {
      display: none;
    }

    .section.active {
      display: block;
    }

    .grid-4 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 14px;
      margin-bottom: 18px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 16px;
      margin-bottom: 18px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px;
      margin-bottom: 16px;
    }

    .card h3 {
      font-size: 1.05rem;
      color: var(--green-dark);
      margin-bottom: 12px;
      padding-bottom: 8px;
      border-bottom: 1px solid #e5e7eb;
    }

    .kpi-label {
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 6px;
    }

    .kpi-value {
      font-size: 1.45rem;
      font-weight: 700;
      color: var(--green-dark);
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 12px;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 5px;
      margin-bottom: 10px;
    }

    .field label {
      font-size: 0.88rem;
      font-weight: 600;
      color: var(--text);
    }

    .field input,
    .field select,
    .field textarea {
      padding: 9px 11px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 0.92rem;
      background: #fff;
    }

    .btn {
      padding: 9px 15px;
      border-radius: 8px;
      border: none;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.9rem;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .btn-primary {
      background: var(--green-main);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--green-dark);
    }

    .btn-secondary {
      background: #e5e7eb;
      color: var(--text);
    }

    .btn-warn {
      background: var(--warn);
      color: #fff;
    }

    .btn-danger {
      background: var(--danger);
      color: #fff;
    }

    .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 8px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 10px;
      font-size: 0.9rem;
    }

    th, td {
      border: 1px solid #e5e7eb;
      padding: 9px 10px;
      text-align: left;
    }

    th {
      background: #f0fdf4;
      color: var(--green-dark);
      font-weight: 700;
    }

    .alert {
      padding: 10px 14px;
      border-radius: 8px;
      margin-top: 10px;
      font-size: 0.9rem;
      display: none;
    }

    .alert.show {
      display: block;
    }

    .alert.ok {
      background: var(--green-soft);
      color: var(--green-dark);
    }

    .alert.warn {
      background: var(--warn-soft);
      color: var(--warn);
    }

    .alert.err {
      background: var(--danger-soft);
      color: var(--danger);
    }

    /* Footer Owner Credential Box */
    .owner-footer {
      margin-top: 24px;
      background: var(--card);
      border: 1px solid var(--border);
      border-left: 5px solid var(--green-main);
      border-radius: 10px;
      padding: 14px 18px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      font-size: 0.88rem;
    }

    .restricted-note {
      color: var(--muted);
      font-style: italic;
    }

    @media (max-width: 820px) {
      .app-shell {
        flex-direction: column;
      }
      .sidebar {
        width: 100%;
      }
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <!-- Sidebar -->
    <aside class="sidebar">
      <div class="brand">
        <h2>የወረዳ ፋይናንስ MIS</h2>
        <small>Woreda Finance & Payroll MIS</small>
      </div>

      <button class="nav-btn active" data-target="dashboard" onclick="switchSection('dashboard', this)">📊 Dashboard</button>
      <button class="nav-btn" data-target="income" onclick="switchSection('income', this)">💵 የገቢ ምዝገባ (Cashier/Accountant)</button>
      <button class="nav-btn" data-target="codes" onclick="switchSection('codes', this)">🗂️ የጽ/ቤቶች ኮድ</button>
      <button class="nav-btn" data-target="settings" onclick="switchSection('settings', this)">⚙️ ቅንብር (Setting)</button>

      <div class="role-box">
        <label for="roleSelect">የተጠቃሚ ሚና (Active Role):</label>
        <select id="roleSelect" onchange="changeRole(this.value)">
          <option value="owner">Owner (Team Leader)</option>
          <option value="cashier">Cashier</option>
          <option value="accountant">Accountant</option>
        </select>
      </div>
    </aside>

    <!-- Main -->
    <main class="main">
      <div class="topbar">
        <h1 id="pageTitle">Dashboard — የፋይናንስ አጠቃላይ እይታ</h1>
        <span class="status-pill" id="activeRoleBadge">ሚና: Owner (Team Leader)</span>
      </div>

      <!-- 1. DASHBOARD -->
      <section id="dashboard" class="section active">
        <div class="grid-4">
          <div class="card">
            <div class="kpi-label">ጠቅላላ ገቢ (Total Income)</div>
            <div class="kpi-value" id="kpiIncome">0.00 ETB</div>
          </div>
          <div class="card">
            <div class="kpi-label">ጠቅላላ ወጪ / የተመዘገበ ክፍያ</div>
            <div class="kpi-value" id="kpiExpense">0.00 ETB</div>
          </div>
          <div class="card">
            <div class="kpi-label">የተጣራ ቀሪ ሂሳብ (Net Balance)</div>
            <div class="kpi-value" id="kpiBalance">0.00 ETB</div>
          </div>
          <div class="card">
            <div class="kpi-label">የመዝገብ ብዛት (Entries)</div>
            <div class="kpi-value" id="kpiCount">0</div>
          </div>
        </div>

        <div class="card">
          <h3>የቅርብ ጊዜ የገቢ እና የፋይናንስ መዝገቦች</h3>
          <table>
            <thead>
              <tr>
                <th>ቀን</th>
                <th>የጽ/ቤት ኮድ</th>
                <th>መግለጫ</th>
                <th>መጠን (ETB)</th>
                <th>መዝጋቢ</th>
                <th>ድርጊት</th>
              </tr>
            </thead>
            <tbody id="recentTableBody">
              <tr>
                <td colspan="6" style="text-align:center; color:#6b7280;">ገቢ ወደ 0.00 ተቀናብሯል — አዲስ ምዝገባ ሲገባ እዚህ ይታያል።</td>
              </tr>
            </tbody>
          </table>
        </div>
      </section>

      <!-- 2. CASHIER & ACCOUNTANT INCOME ENTRY -->
      <section id="income" class="section">
        <div class="card">
          <h3>💵 የገቢ ምዝገባ ቦታ — Cashier & Accountant</h3>
          <p style="margin-bottom:12px; color:var(--muted); font-size:0.92rem;">
            Cashier እና Accountant የሚያወጡትን ወይም የሚቀበሉትን የገቢ ብር በቀጥታ እዚህ መመዝገብ ይችላሉ።
          </p>
          <form id="incomeForm" onsubmit="addIncomeEntry(event)">
            <div class="form-grid">
              <div class="field">
                <label for="incDate">ቀን (Date)</label>
                <input type="date" id="incDate" required />
              </div>
              <div class="field">
                <label for="incOfficeCode">የጽ/ቤት / የበጀት ኮድ</label>
                <select id="incOfficeCode" required>
                  <option value="አባል">አባል</option>
                  <option value="ነዳጅ">ነዳጅ</option>
                  <option value="ስጦታ">ስጦታ</option>
                  <option value="ጥገና">ጥገና</option>
                  <option value="ዘመቻ">ዘመቻ</option>
                  <option value="ካፒታል">ካፒታል</option>
                  <option value="ሌላ ካለ">ሌላ ካለ</option>
                </select>
              </div>
              <div class="field">
                <label for="incAmount">የገቢ ብር መጠን (ETB)</label>
                <input type="number" id="incAmount" step="0.01" min="0" placeholder="0.00" required />
              </div>
              <div class="field">
                <label for="incRecorder">መዝጋቢ (Cashier / Accountant)</label>
                <select id="incRecorder">
                  <option value="Cashier">Cashier</option>
                  <option value="Accountant">Accountant</option>
                </select>
              </div>
            </div>
            <div class="field">
              <label for="incDesc">የገቢ መግለጫ / ማስታወሻ</label>
              <input type="text" id="incDesc" placeholder="የገቢ ምንጭ ወይም የወጣ/የገባ ብር ማብራሪያ..." required />
            </div>
            <div class="btn-row">
              <button type="submit" class="btn btn-primary">💾 ገቢ መዝግብ</button>
              <button type="reset" class="btn btn-secondary">አጽዳ</button>
            </div>
          </form>
          <div id="incomeAlert" class="alert"></div>
        </div>
      </section>

      <!-- 3. OFFICE CODES LIST -->
      <section id="codes" class="section">
        <div class="card">
          <h3>🗂️ የጽ/ቤቶች ኮድ ዝርዝር (Office & Budget Codes)</h3>
          <p style="margin-bottom:12px; color:var(--muted); font-size:0.92rem;">
            በወረዳ ፋይናንስ ክትትል ጥቅም ላይ የሚውሉ የጽ/ቤት እና የበጀት ኮዶች ዝርዝር፦
          </p>
          <table>
            <thead>
              <tr>
                <th>ተ.ቁ</th>
                <th>የጽ/ቤት / በጀት ኮድ</th>
                <th>መነሻ ገቢ</th>
                <th>አገልግሎት</th>
              </tr>
            </thead>
            <tbody>
              <tr><td>1</td><td><strong>አባል</strong></td><td>0.00 ETB</td><td>የአባልነት ክፍያ እና ተዛማጅ ምዝገባ</td></tr>
              <tr><td>2</td><td><strong>ነዳጅ</strong></td><td>0.00 ETB</td><td>የነዳጅ ገቢ/ወጪ ክትትል</td></tr>
              <tr><td>3</td><td><strong>ስጦታ</strong></td><td>0.00 ETB</td><td>የስጦታ እና ድጋፍ መዝገብ</td></tr>
              <tr><td>4</td><td><strong>ጥገና</strong></td><td>0.00 ETB</td><td>የጥገና እና እድሳት ክትትል</td></tr>
              <tr><td>5</td><td><strong>ዘመቻ</strong></td><td>0.00 ETB</td><td>የዘመቻ እንቅስቃሴ ፋይናንስ</td></tr>
              <tr><td>6</td><td><strong>ካፒታል</strong></td><td>0.00 ETB</td><td>የካፒታል በጀት እና መዝገብ</td></tr>
              <tr><td>7</td><td><strong>ሌላ ካለ</strong></td><td>0.00 ETB</td><td>ሌሎች ተጨማሪ የጽ/ቤት ኮዶች</td></tr>
            </tbody>
          </table>
        </div>
      </section>

      <!-- 4. FULL SETTINGS -->
      <section id="settings" class="section">
        <div class="grid-2">
          <!-- Dashboard & General Options -->
          <div class="card">
            <h3>📊 ከ Dashboard ጀምሮ ያሉ ቅንብሮች (Dashboard & General Options)</h3>
            <div class="field">
              <label for="setOrgName">የመስሪያ ቤት / የወረዳ ስም</label>
              <input type="text" id="setOrgName" value="የአውራ ወረዳ ፋይናንስ ጽ/ቤት" />
            </div>
            <div class="field">
              <label for="setDefaultCode">ነባሪ የ Dashboard የጽ/ቤት ኮድ</label>
              <select id="setDefaultCode">
                <option value="አባል">አባል</option>
                <option value="ነዳጅ">ነዳጅ</option>
                <option value="ስጦታ">ስጦታ</option>
                <option value="ጥገና">ጥገና</option>
                <option value="ዘመቻ">ዘመቻ</option>
                <option value="ካፒታል">ካፒታል</option>
                <option value="ሌላ ካለ">ሌላ ካለ</option>
              </select>
            </div>
            <div class="field">
              <label for="setLang">ቋንቋ (Language)</label>
              <select id="setLang">
                <option value="am">አማርኛ (Amharic)</option>
                <option value="en">English</option>
              </select>
            </div>
            <div class="btn-row">
              <button type="button" class="btn btn-primary" onclick="saveGeneralSettings()">✅ ቅንብር አስቀምጥ</button>
              <button type="button" class="btn btn-secondary" onclick="switchSection('dashboard')">📊 ወደ Dashboard ሂድ</button>
            </div>
          </div>

          <!-- Cloud Sync, Reset & Delete -->
          <div class="card">
            <h3>☁️ Online Sync, Reset & Delete Options</h3>
            <div class="field">
              <label for="setFirebaseUrl">Firebase Endpoint URL</label>
              <input type="text" id="setFirebaseUrl" value="https://awra-finance-mis-dea54-default-rtdb.asia-southeast1.firebasedatabase.app/woreda_mis.json" />
            </div>
            <div class="btn-row">
              <button type="button" class="btn btn-primary" onclick="syncCloud('push')">⬆️ Push to Online</button>
              <button type="button" class="btn btn-secondary" onclick="syncCloud('pull')">⬇️ Pull from Online</button>
            </div>
            <hr style="margin:14px 0; border:none; border-top:1px solid #e5e7eb;" />
            <div class="btn-row">
              <button type="button" class="btn btn-warn" onclick="resetIncomeToZero()">♻️ Reset ገቢ ወደ 0.00</button>
              <button type="button" class="btn btn-danger" onclick="deleteAllRecords()">🗑️ Delete ሁሉንም መዝገብ አጥፋ</button>
            </div>
          </div>
        </div>

        <!-- Email & Password Change in Settings (Owner Only) -->
        <div class="card" id="settingsCredCard">
          <h3>🔐 Email & Password Change (Owner ብቻ)</h3>
          <div id="ownerCredEditor">
            <div class="form-grid">
              <div class="field">
                <label for="newOwnerEmail">አዲስ Owner Email</label>
                <input type="email" id="newOwnerEmail" />
              </div>
              <div class="field">
                <label for="newOwnerPassword">አዲስ Owner Password</label>
                <input type="password" id="newOwnerPassword" placeholder="አዲስ ሚስጥር ቃል ያስገቡ" />
              </div>
            </div>
            <button type="button" class="btn btn-primary" onclick="updateOwnerCredentials()">🔑 Email & Password ቀይር</button>
          </div>
          <div id="nonOwnerCredMsg" class="restricted-note" style="display:none;">
            ይህ የ Email እና Password ማስተካከያ ለ <strong>Owner</strong> ብቻ የተፈቀደ ነው።
          </div>
        </div>

        <div id="settingsAlert" class="alert"></div>
      </section>

      <!-- BOTTOM OWNER-ONLY EMAIL & PASSWORD BAR -->
      <footer class="owner-footer" id="ownerFooterBar">
        <div id="ownerCredentialsDisplay">
          <strong>Owner Account (ከታች የሚታይ ለ Owner ብቻ):</strong>
          Email: <span id="footerEmailDisplay"></span> |
          Password: <span id="footerPassDisplay"></span>
        </div>
        <div id="restrictedFooterDisplay" class="restricted-note" style="display:none;">
          የ Email እና Password መረጃ ከታች የሚታየው ለ <strong>Owner</strong> ብቻ ነው።
        </div>
      </footer>
    </main>
  </div>

  <script>
    const STORAGE_KEY = "awra_finance_mis_state_v1";

    const defaultState = {
      role: "owner",
      orgName: "የአውራ ወረዳ ፋይናንስ ጽ/ቤት",
      defaultCode: "አባል",
      lang: "am",
      firebaseUrl: "https://awra-finance-mis-dea54-default-rtdb.asia-southeast1.firebasedatabase.app/woreda_mis.json",
      ownerEmail: "owner@awra-finance.gov.et",
      ownerPassword: "ChangeMe@123",
      incomeZeroed: true,
      records: []
    };

    let state = loadState();

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return { ...defaultState };
        return { ...defaultState, ...JSON.parse(raw) };
      } catch {
        return { ...defaultState };
      }
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function showAlert(id, msg, type = "ok") {
      const el = document.getElementById(id);
      el.className = `alert show ${type}`;
      el.textContent = msg;
      setTimeout(() => {
        el.className = "alert";
      }, 4000);
    }

    function switchSection(sectionId, btnEl = null) {
      document.querySelectorAll(".section").forEach((s) => s.classList.remove("active"));
      const target = document.getElementById(sectionId);
      if (target) target.classList.add("active");

      document.querySelectorAll(".nav-btn").forEach((b) => {
        b.classList.toggle("active", b.dataset.target === sectionId);
      });

      const titles = {
        dashboard: "Dashboard — የፋይናንስ አጠቃላይ እይታ",
        income: "የገቢ ምዝገባ ቦታ — Cashier & Accountant",
        codes: "የጽ/ቤቶች ኮድ ዝርዝር",
        settings: "ቅንብር (Setting) — የተሟላ አስተዳደር"
      };
      document.getElementById("pageTitle").textContent = titles[sectionId] || "የወረዳ ፋይናንስ MIS";
      renderAll();
    }

    function changeRole(newRole) {
      state.role = newRole;
      saveState();
      renderAll();
    }

    function addIncomeEntry(e) {
      e.preventDefault();
      const dateVal = document.getElementById("incDate").value;
      const codeVal = document.getElementById("incOfficeCode").value;
      const amountVal = parseFloat(document.getElementById("incAmount").value || "0");
      const recorderVal = document.getElementById("incRecorder").value;
      const descVal = document.getElementById("incDesc").value.trim();

      state.records.unshift({
        id: Date.now(),
        date: dateVal,
        code: codeVal,
        amount: amountVal,
        recorder: recorderVal,
        desc: descVal
      });
      state.incomeZeroed = false;
      saveState();
      renderAll();
      e.target.reset();
      document.getElementById("incDate").valueAsDate = new Date();
      showAlert("incomeAlert", "የገቢ መዝገብ በትክክል ተመዝግቧል።", "ok");
    }

    function deleteRecord(id) {
      state.records = state.records.filter((r) => r.id !== id);
      if (state.records.length === 0) state.incomeZeroed = true;
      saveState();
      renderAll();
    }

    function resetIncomeToZero() {
      state.records = [];
      state.incomeZeroed = true;
      saveState();
      renderAll();
      showAlert("settingsAlert", "ገቢ ወደ 0.00 ETB Reset ተደርጓል።", "warn");
    }

    function deleteAllRecords() {
      state.records = [];
      state.incomeZeroed = true;
      saveState();
      renderAll();
      showAlert("settingsAlert", "ሁሉም የፋይናንስ መዝገቦች ተሰርዘዋል።", "err");
    }

    function saveGeneralSettings() {
      state.orgName = document.getElementById("setOrgName").value.trim() || defaultState.orgName;
      state.defaultCode = document.getElementById("setDefaultCode").value;
      state.lang = document.getElementById("setLang").value;
      state.firebaseUrl = document.getElementById("setFirebaseUrl").value.trim();
      saveState();
      renderAll();
      showAlert("settingsAlert", "የ Dashboard እና የአጠቃላይ ቅንብር ተቀምጧል።", "ok");
    }

    function updateOwnerCredentials() {
      if (state.role !== "owner") {
        showAlert("settingsAlert", "Owner ብቻ Email እና Password መቀየር ይችላል።", "err");
        return;
      }
      const emailInput = document.getElementById("newOwnerEmail").value.trim();
      const passInput = document.getElementById("newOwnerPassword").value;
      if (emailInput) state.ownerEmail = emailInput;
      if (passInput) state.ownerPassword = passInput;
      saveState();
      document.getElementById("newOwnerPassword").value = "";
      renderAll();
      showAlert("settingsAlert", "የ Owner Email እና Password ተሻሽሏል።", "ok");
    }

    async function syncCloud(direction) {
      const url = document.getElementById("setFirebaseUrl").value.trim();
      state.firebaseUrl = url;
      saveState();
      if (!url) {
        showAlert("settingsAlert", "እባክዎ Firebase Endpoint URL ያስገቡ።", "err");
        return;
      }
      try {
        if (direction === "push") {
          const res = await fetch(url, {
            method: "PUT",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ updatedAt: new Date().toISOString(), records: state.records })
          });
          if (!res.ok) throw new Error("Push failed");
          showAlert("settingsAlert", "ዳታ ወደ Firebase በተሳካ ሁኔታ ተልኳል (Push)።", "ok");
        } else {
          const res = await fetch(url);
          if (!res.ok) throw new Error("Pull failed");
          const data = await res.json();
          if (data && Array.isArray(data.records)) {
            state.records = data.records;
            state.incomeZeroed = state.records.length === 0;
            saveState();
            renderAll();
          }
          showAlert("settingsAlert", "ዳታ ከ Firebase በተሳካ ሁኔታ መጥቷል (Pull)።", "ok");
        }
      } catch (err) {
        showAlert("settingsAlert", "ከ Firebase ጋር ማገናኘት አልተቻለም፤ URL ወይም ኢንተርኔት ያረጋግጡ።", "err");
      }
    }

    function renderAll() {
      document.getElementById("roleSelect").value = state.role;
      const roleNames = {
        owner: "Owner (Team Leader)",
        cashier: "Cashier",
        accountant: "Accountant"
      };
      document.getElementById("activeRoleBadge").textContent = `ሚና: ${roleNames[state.role] || state.role}`;

      // Income calculation: defaults to 0.00 unless entries are recorded
      const totalIncome = state.incomeZeroed
        ? 0
        : state.records.reduce((sum, r) => sum + (Number(r.amount) || 0), 0);

      document.getElementById("kpiIncome").textContent = `${totalIncome.toFixed(2)} ETB`;
      document.getElementById("kpiExpense").textContent = `0.00 ETB`;
      document.getElementById("kpiBalance").textContent = `${totalIncome.toFixed(2)} ETB`;
      document.getElementById("kpiCount").textContent = `${state.records.length}`;

      const tbody = document.getElementById("recentTableBody");
      if (!state.records.length) {
        tbody.innerHTML = `<tr><td colspan="6" style="text-align:center; color:#6b7280;">ገቢ 0.00 ETB ነው — Cashier ወይም Accountant ገቢ ሲመዘግቡ እዚህ ይታያል።</td></tr>`;
      } else {
        tbody.innerHTML = state.records
          .map(
            (r) => `
          <tr>
            <td>${r.date || "-"}</td>
            <td><strong>${r.code}</strong></td>
            <td>${r.desc}</td>
            <td>${Number(r.amount).toFixed(2)} ETB</td>
            <td>${r.recorder}</td>
            <td><button class="btn btn-danger" style="padding:4px 8px; font-size:0.8rem;" onclick="deleteRecord(${r.id})">ሰርዝ</button></td>
          </tr>`
          )
          .join("");
      }

      // Sync settings inputs
      document.getElementById("setOrgName").value = state.orgName;
      document.getElementById("setDefaultCode").value = state.defaultCode;
      document.getElementById("setLang").value = state.lang;
      document.getElementById("setFirebaseUrl").value = state.firebaseUrl;
      document.getElementById("newOwnerEmail").value = state.ownerEmail;

      // Owner-only visibility for Email & Password at bottom and in Settings
      const isOwner = state.role === "owner";
      document.getElementById("ownerCredentialsDisplay").style.display = isOwner ? "block" : "none";
      document.getElementById("restrictedFooterDisplay").style.display = isOwner ? "none" : "block";
      document.getElementById("ownerCredEditor").style.display = isOwner ? "block" : "none";
      document.getElementById("nonOwnerCredMsg").style.display = isOwner ? "none" : "block";

      if (isOwner) {
        document.getElementById("footerEmailDisplay").textContent = state.ownerEmail;
        document.getElementById("footerPassDisplay").textContent = state.ownerPassword;
      }
    }

    document.getElementById("incDate").valueAsDate = new Date();
    renderAll();
  </script>
</body>
</html>
