# Ai-based-finance
Ai based 
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>AI Personal Finance — Expense Tracking Assistant</title>
  <meta name="description" content="AI-based personal finance and expense tracking assistant — track expenses, view smart insights, and manage budgets."/>
  <link rel="stylesheet" href="styles.css">
  <!-- Chart.js -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <h1 class="logo">AiFinance</h1>
      <nav class="main-nav">
        <a href="#features">Features</a>
        <a href="#dashboard" id="nav-dashboard">Dashboard</a>
        <button id="open-auth" class="btn btn-outline">Get Started</button>
      </nav>
    </div>
  </header>

  <main>
    <!-- Hero -->
    <section class="hero container" id="home">
      <div class="hero-text">
        <h2>AI-based Personal Finance & Expense Tracking Assistant</h2>
        <p>Auto-categorize expenses, forecast spending, set budgets, and get personalized insights — all in one simple dashboard.</p>
        <div class="hero-cta">
          <button id="start-now" class="btn">Try the Demo</button>
          <a class="link" href="#features">Learn more</a>
        </div>
      </div>
      <div class="hero-card" aria-hidden="true">
        <div class="mock-dashboard">
          <div class="summary-row">
            <div class="card small">Balance<br><strong id="mock-balance">₹ 12,345</strong></div>
            <div class="card small">Income<br><strong>₹ 50,000</strong></div>
            <div class="card small">Expenses<br><strong>₹ 37,655</strong></div>
          </div>
          <div class="chart-placeholder">Monthly Spending (preview)</div>
        </div>
      </div>
    </section>

    <!-- Features -->
    <section id="features" class="container features">
      <h2>Features</h2>
      <div class="features-grid">
        <div class="feature">
          <h3>AI Categorization</h3>
          <p>Smartly categorize expenses from descriptions (food, travel, bills) using NLP.</p>
        </div>
        <div class="feature">
          <h3>Visual Insights</h3>
          <p>Interactive charts and monthly trends tell you where your money goes.</p>
        </div>
        <div class="feature">
          <h3>Budget Alerts</h3>
          <p>Set budgets and receive alerts when you're close to overspending.</p>
        </div>
        <div class="feature">
          <h3>Secure & Private</h3>
          <p>Client-side demo stores data locally. For production, use encrypted servers and auth.</p>
        </div>
      </div>
    </section>

    <!-- Dashboard -->
    <section id="dashboard" class="container dashboard">
      <h2>Dashboard (Demo)</h2>

      <div class="dashboard-grid">
        <aside class="left-col">
          <div class="card">
            <h4>Quick Add Expense</h4>
            <form id="expense-form">
              <label>
                Description
                <input type="text" id="desc" required placeholder="Coffee, Uber, Salary..." />
              </label>
              <label>
                Amount (₹)
                <input type="number" id="amount" required placeholder="100" step="0.01" />
              </label>
              <label>
                Category
                <select id="category">
                  <option>Food</option>
                  <option>Transport</option>
                  <option>Shopping</option>
                  <option>Bills</option>
                  <option>Salary</option>
                  <option>Other</option>
                </select>
              </label>
              <label>
                Date
                <input type="date" id="date" />
              </label>
              <div class="form-actions">
                <button type="submit" class="btn">Add</button>
                <button type="button" id="clear-data" class="btn btn-outline">Clear All</button>
              </div>
            </form>
          </div>

          <div class="card">
            <h4>Transactions</h4>
            <ul id="transactions" class="transactions-list" aria-live="polite"></ul>
          </div>
        </aside>

        <div class="right-col">
          <div class="card metrics">
            <div class="metric">
              <div class="label">Balance</div>
              <div class="value" id="balance">₹ 0.00</div>
            </div>
            <div class="metric">
              <div class="label">Income</div>
              <div class="value" id="income">₹ 0.00</div>
            </div>
            <div class="metric">
              <div class="label">Expenses</div>
              <div class="value" id="expense">₹ 0.00</div>
            </div>
          </div>

          <div class="card chart-card">
            <h4>Spending by Category</h4>
            <canvas id="pieChart" height="200"></canvas>
          </div>

          <div class="card chart-card">
            <h4>Monthly Trend</h4>
            <canvas id="lineChart" height="150"></canvas>
          </div>
        </div>
      </div>
    </section>

  </main>

  <footer class="site-footer">
    <div class="container">
      <p>© <span id="year"></span> AiFinance — Demo. Built with ❤️</p>
    </div>
  </footer>

  <!-- Auth modal (mock) -->
  <div id="auth-modal" class="modal" aria-hidden="true">
    <div class="modal-panel">
      <button class="modal-close" id="close-auth">&times;</button>
      <h3>Create a demo account</h3>
      <form id="auth-form">
        <label>
          Email
          <input type="email" id="email" required placeholder="you@example.com" />
        </label>
        <label>
          Password
          <input type="password" id="password" required placeholder="password" />
        </label>
        <div class="form-actions">
          <button class="btn" type="submit">Create (demo)</button>
        </div>
      </form>
    </div>
  </div>

  <script src="app.js"></script>
</body>
</html>
:root{
  --bg:#0f1724;
  --card:#0b1220;
  --accent:#4f46e5;
  --muted:#94a3b8;
  --glass: rgba(255,255,255,0.03);
  --white:#e6eef8;
  --radius:12px;
  font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
}

*{box-sizing:border-box}
html,body{height:100%;margin:0;background:linear-gradient(180deg,#071023 0%,#021022 100%);color:var(--white);-webkit-font-smoothing:antialiased}
.container{max-width:1100px;margin:0 auto;padding:28px}
.site-header{background:transparent;position:sticky;top:0;z-index:10}
.header-inner{display:flex;align-items:center;justify-content:space-between}
.logo{font-weight:700;margin:0}
.main-nav a, .main-nav .btn{margin-left:16px;color:var(--muted);text-decoration:none}
.main-nav .btn{padding:8px 12px;border-radius:8px}
.btn{background:var(--accent);color:white;padding:10px 14px;border-radius:10px;border:none;cursor:pointer}
.btn-outline{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}

.hero{display:flex;gap:24px;align-items:center;padding-top:36px;padding-bottom:36px}
.hero-text{flex:1}
.hero-text h2{font-size:28px;margin:0 0 10px}
.hero-text p{color:var(--muted);margin:0 0 18px}
.hero-cta .link{margin-left:12px;color:var(--muted)}
.hero-card{flex:1;display:flex;justify-content:center}
.mock-dashboard{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:18px;border-radius:12px;min-width:280px}
.summary-row{display:flex;gap:10px;margin-bottom:12px}
.card{background:var(--card);padding:12px;border-radius:10px}
.card.small{padding:8px;text-align:center}
.chart-placeholder{height:120px;display:flex;align-items:center;justify-content:center;color:var(--muted)}

.features{padding:24px 0}
.features-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
.feature{background:var(--glass);padding:14px;border-radius:10px;color:var(--muted)}

.dashboard{padding:24px 0}
.dashboard-grid{display:grid;grid-template-columns:320px 1fr;gap:18px;align-items:start}
.left-col .card{margin-bottom:14px}
.transactions-list{list-style:none;padding:0;margin:0;max-height:260px;overflow:auto}
.transactions-list li{display:flex;justify-content:space-between;padding:8px;border-radius:8px;background:rgba(255,255,255,0.02);margin-bottom:8px}
.transactions-list li .meta{font-size:12px;color:var(--muted)}
.metrics{display:flex;gap:12px;justify-content:space-between}
.metric{flex:1;text-align:center;background:var(--card);padding:12px;border-radius:8px}
.value{font-weight:700;font-size:18px}
.chart-card{margin-top:12px}

.card{background:var(--card);border-radius:12px;padding:12px}
.right-col .card{margin-bottom:12px}
.form-actions{display:flex;gap:8px;margin-top:10px}
input,select{width:100%;padding:8px;border-radius:8px;border:1px solid rgba(255,255,255,0.03);background:transparent;color:var(--white)}
label{display:block;margin-top:8px;font-size:13px;color:var(--muted)}

.site-footer{padding:18px 0;text-align:center;color:var(--muted)}

.modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(2,6,23,0.6)}
.modal[aria-hidden="false"]{display:flex}
.modal-panel{background:var(--card);padding:20px;border-radius:12px;min-width:320px;position:relative}
.modal-close{position:absolute;right:8px;top:6px;border:none;background:transparent;color:var(--muted);font-size:20px;cursor:pointer}

/* responsive */
@media(max-width:880px){
  .dashboard-grid{grid-template-columns:1fr; }
  .hero{flex-direction:column}
}
// Basic demo expense tracker + charts (client-only demo).
const LS_KEY = 'aifinance-demo-transactions-v1';

const defaultData = [
  {id:1,desc:'Salary',amount:50000,category:'Salary',date:'2025-10-10'},
  {id:2,desc:'Groceries',amount:-4200,category:'Food',date:'2025-10-12'},
  {id:3,desc:'Uber',amount:-350,category:'Transport',date:'2025-10-13'},
  {id:4,desc:'Electricity Bill',amount:-1200,category:'Bills',date:'2025-09-30'}
];

function save(trans){ localStorage.setItem(LS_KEY, JSON.stringify(trans)); }
function load(){ const raw = localStorage.getItem(LS_KEY); return raw ? JSON.parse(raw) : defaultData; }

let transactions = load();

const el = {
  form: document.getElementById('expense-form'),
 
