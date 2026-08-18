<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Titan USDT - Buy & Sell Crypto / INR</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #0b0c10;
            color: #ffffff;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            position: relative;
            overflow-x: hidden;
        }

        /* Subtle Watermark Logo Background */
        body::before {
            content: "";
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 600px;
            height: 600px;
            background: url('46314699-D40F-4D90-8883-01701CF0974C.PNG') no-repeat center center/contain;
            opacity: 0.08;
            z-index: -1;
            pointer-events: none;
        }

        .container {
            width: 100%;
            max-width: 500px;
            background: rgba(22, 27, 34, 0.85);
            backdrop-filter: blur(12px);
            border: 1px solid #d4af37;
            border-radius: 16px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(212, 175, 55, 0.15);
        }

        .header {
            text-align: center;
            margin-bottom: 25px;
        }

        .header img {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            border: 2px solid #d4af37;
            margin-bottom: 10px;
        }

        .header h1 {
            color: #d4af37;
            font-size: 24px;
            letter-spacing: 1px;
        }

        .header p {
            color: #aaa;
            font-size: 13px;
            margin-top: 4px;
        }

        .tab-group {
            display: flex;
            background: #0b0c10;
            border-radius: 8px;
            padding: 4px;
            margin-bottom: 20px;
        }

        .tab-btn {
            flex: 1;
            padding: 10px;
            border: none;
            background: transparent;
            color: #aaa;
            font-weight: bold;
            cursor: pointer;
            border-radius: 6px;
            transition: 0.3s;
        }

        .tab-btn.active {
            background: #d4af37;
            color: #000;
        }

        .section {
            display: none;
        }

        .section.active {
            display: block;
        }

        .payment-card {
            background: #161b22;
            border: 1px solid #30363d;
            border-radius: 10px;
            padding: 15px;
            margin-bottom: 15px;
        }

        .payment-title {
            color: #d4af37;
            font-size: 14px;
            margin-bottom: 8px;
            text-transform: uppercase;
        }

        .address-box {
            display: flex;
            align-items: center;
            background: #0d1117;
            border: 1px solid #30363d;
            border-radius: 6px;
            padding: 10px;
            word-break: break-all;
            font-size: 13px;
        }

        .copy-btn {
            background: #d4af37;
            color: #000;
            border: none;
            padding: 6px 12px;
            border-radius: 4px;
            font-weight: bold;
            cursor: pointer;
            margin-left: 10px;
            white-space: nowrap;
        }

        .copy-btn:hover {
            background: #f3c623;
        }

        .admin-toggle {
            text-align: center;
            margin-top: 25px;
            border-top: 1px dashed #30363d;
            padding-top: 15px;
        }

        .admin-btn {
            background: transparent;
            color: #8b949e;
            border: none;
            cursor: pointer;
            font-size: 12px;
            text-decoration: underline;
        }

        .admin-panel {
            display: none;
            margin-top: 15px;
            background: #0d1117;
            padding: 15px;
            border-radius: 8px;
            border: 1px solid #ff4d4d;
        }

        .admin-panel h3 {
            color: #ff4d4d;
            font-size: 14px;
            margin-bottom: 10px;
        }

        .input-group {
            margin-bottom: 10px;
        }

        .input-group label {
            display: block;
            font-size: 11px;
            color: #aaa;
            margin-bottom: 4px;
        }

        .input-group input {
            width: 100%;
            padding: 8px;
            background: #161b22;
            border: 1px solid #30363d;
            color: #fff;
            border-radius: 4px;
        }

        .save-btn {
            width: 100%;
            padding: 10px;
            background: #238636;
            color: #fff;
            border: none;
            border-radius: 4px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 5px;
        }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <img src="46314699-D40F-4D90-8883-01701CF0974C.PNG" alt="Titan USDT Logo">
        <h1>TITAN USDT</h1>
        <p>Fast • Secure • Reliable • Trusted Services</p>
    </div>

    <!-- Navigation Tabs -->
    <div class="tab-group">
        <button class="tab-btn active" onclick="switchTab('crypto')">Crypto (USDT)</button>
        <button class="tab-btn" onclick="switchTab('inr')">INR Payment</button>
    </div>

    <!-- Crypto Section -->
    <div id="crypto" class="section active">
        <div class="payment-card">
            <div class="payment-title">USDT Address (TRC20)</div>
            <div class="address-box">
                <span id="disp-trc20">TXXXXXXXXXXXXX_TRC20_WALLET</span>
                <button class="copy-btn" onclick="copyText('disp-trc20')">Copy</button>
            </div>
        </div>

        <div class="payment-card">
            <div class="payment-title">USDT Address (BEP20 / ERC20)</div>
            <div class="address-box">
                <span id="disp-bep20">0xXXXXXXXXXXXXX_BEP20_WALLET</span>
                <button class="copy-btn" onclick="copyText('disp-bep20')">Copy</button>
            </div>
        </div>
    </div>

    <!-- INR Section -->
    <div id="inr" class="section">
        <div class="payment-card">
            <div class="payment-title">UPI ID (Google Pay / PhonePe / Paytm)</div>
            <div class="address-box">
                <span id="disp-upi">titanusdt@upi</span>
                <button class="copy-btn" onclick="copyText('disp-upi')">Copy</button>
            </div>
        </div>

        <div class="payment-card">
            <div class="payment-title">Bank Details</div>
            <div style="font-size: 13px; line-height: 1.6; color: #ccc;">
                <strong>Bank Name:</strong> <span id="disp-bank-name">HDFC Bank</span><br>
                <strong>Account No:</strong> <span id="disp-acc-num">918237XXXXXXXX</span><br>
                <strong>IFSC Code:</strong> <span id="disp-ifsc">HDFC0001234</span>
            </div>
        </div>
    </div>

    <!-- Admin Panel Control -->
    <div class="admin-toggle">
        <button class="admin-btn" onclick="toggleAdmin()">Admin Portal (Change Addresses)</button>
    </div>

    <div id="adminPanel" class="admin-panel">
        <h3>Admin Edit Panel</h3>
        <div class="input-group">
            <label>TRC20 Address</label>
            <input type="text" id="input-trc20" placeholder="Enter TRC20 Wallet">
        </div>
        <div class="input-group">
            <label>BEP20/ERC20 Address</label>
            <input type="text" id="input-bep20" placeholder="Enter BEP20 Wallet">
        </div>
        <div class="input-group">
            <label>UPI ID</label>
            <input type="text" id="input-upi" placeholder="Enter UPI ID">
        </div>
        <div class="input-group">
            <label>Bank Name</label>
            <input type="text" id="input-bank-name" placeholder="Bank Name">
        </div>
        <div class="input-group">
            <label>Account Number</label>
            <input type="text" id="input-acc-num" placeholder="Account Number">
        </div>
        <div class="input-group">
            <label>IFSC Code</label>
            <input type="text" id="input-ifsc" placeholder="IFSC Code">
        </div>
        <button class="save-btn" onclick="saveAdminData()">Save Changes</button>
    </div>
</div>

<script>
    // Tab switching logic
    function switchTab(tab) {
        document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
        document.querySelectorAll('.section').forEach(sec => sec.classList.remove('active'));
        
        if (tab === 'crypto') {
            document.querySelectorAll('.tab-btn')[0].classList.add('active');
            document.getElementById('crypto').classList.add('active');
        } else {
            document.querySelectorAll('.tab-btn')[1].classList.add('active');
            document.getElementById('inr').classList.add('active');
        }
    }

    // Copy function
    function copyText(elementId) {
        const text = document.getElementById(elementId).innerText;
        navigator.clipboard.writeText(text).then(() => {
            alert('Copied to Clipboard: ' + text);
        });
    }

    // Admin toggle with password authentication
    function toggleAdmin() {
        const panel = document.getElementById('adminPanel');
        if (panel.style.display === 'block') {
            panel.style.display = 'none';
        } else {
            const pass = prompt("Enter Admin Password:");
            if (pass === "titan123") { // Default password
                panel.style.display = 'block';
                loadSavedDataToInputs();
            } else if (pass !== null) {
                alert("Incorrect Password!");
            }
        }
    }

    // Save and Persist Data in LocalStorage
    function saveAdminData() {
        const trc20 = document.getElementById('input-trc20').value;
        const bep20 = document.getElementById('input-bep20').value;
        const upi = document.getElementById('input-upi').value;
        const bankName = document.getElementById('input-bank-name').value;
        const accNum = document.getElementById('input-acc-num').value;
        const ifsc = document.getElementById('input-ifsc').value;

        if (trc20) localStorage.setItem('trc20', trc20);
        if (bep20) localStorage.setItem('bep20', bep20);
        if (upi) localStorage.setItem('upi', upi);
        if (bankName) localStorage.setItem('bankName', bankName);
        if (accNum) localStorage.setItem('accNum', accNum);
        if (ifsc) localStorage.setItem('ifsc', ifsc);

        applyData();
        alert('Payment details updated successfully!');
        document.getElementById('adminPanel').style.display = 'none';
    }

    function applyData() {
        if (localStorage.getItem('trc20')) document.getElementById('disp-trc20').innerText = localStorage.getItem('trc20');
        if (localStorage.getItem('bep20')) document.getElementById('disp-bep20').innerText = localStorage.getItem('bep20');
        if (localStorage.getItem('upi')) document.getElementById('disp-upi').innerText = localStorage.getItem('upi');
        if (localStorage.getItem('bankName')) document.getElementById('disp-bank-name').innerText = localStorage.getItem('bankName');
        if (localStorage.getItem('accNum')) document.getElementById('disp-acc-num').innerText = localStorage.getItem('accNum');
        if (localStorage.getItem('ifsc')) document.getElementById('disp-ifsc').innerText = localStorage.getItem('ifsc');
    }

    function loadSavedDataToInputs() {
        document.getElementById('input-trc20').value = localStorage.getItem('trc20') || '';
        document.getElementById('input-bep20').value = localStorage.getItem('bep20') || '';
        document.getElementById('input-upi').value = localStorage.getItem('upi') || '';
        document.getElementById('input-bank-name').value = localStorage.getItem('bankName') || '';
        document.getElementById('input-acc-num').value = localStorage.getItem('accNum') || '';
        document.getElementById('input-ifsc').value = localStorage.getItem('ifsc') || '';
    }

    // Load saved details on page load
    window.onload = applyData;
</script>

</body>
</html>
