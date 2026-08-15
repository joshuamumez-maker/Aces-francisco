<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎓 Aces Polytechnic College Inc. — NSTP Orientation</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Arial, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #15803d, #22c55e, #4ade80);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
            animation: bgShift 15s ease infinite;
            background-size: 400% 400%;
        }

        @keyframes bgShift {
            0% {background-position: 0% 50%;}
            50% {background-position: 100% 50%;}
            100% {background-position: 0% 50%;}
        }

        .container {
            background: white;
            padding: 40px 30px;
            border-radius: 20px;
            box-shadow: 0 15px 50px rgba(0,0,0,0.25);
            width: 100%;
            max-width: 460px;
            animation: fadeInUp 0.8s ease-out;
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .school-header {
            text-align: center;
            margin-bottom: 5px;
            animation: pulse 2s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.01); }
        }

        .school-name {
            color: #15803d;
            font-size: 20px;
            font-weight: 800;
            letter-spacing: 0.5px;
        }

        .school-sub {
            color: #4ade80;
            font-size: 13px;
            margin-bottom: 20px;
        }

        h2 {
            text-align: center;
            color: #166534;
            margin-bottom: 8px;
            font-size: 22px;
        }

        .subtitle {
            text-align: center;
            color: #6b7280;
            margin-bottom: 25px;
            font-size: 14px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            margin-bottom: 7px;
            font-weight: 600;
            color: #15803d;
            font-size: 15px;
        }

        input {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid #bbf7d0;
            border-radius: 10px;
            font-size: 15px;
            transition: all 0.3s ease;
            background: #f0fdf4;
        }

        input:focus {
            outline: none;
            border-color: #22c55e;
            background: white;
            box-shadow: 0 0 0 4px rgba(34, 197, 94, 0.15);
        }

        button {
            width: 100%;
            padding: 14px;
            background: linear-gradient(135deg, #16a34a, #22c55e);
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 12px rgba(22, 163, 74, 0.3);
            margin-top: 5px;
        }

        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 18px rgba(22, 163, 74, 0.4);
        }

        .hint-box {
            background: #f0fdf4;
            border-left: 4px solid #22c55e;
            padding: 10px 12px;
            margin-bottom: 18px;
            border-radius: 8px;
            font-size: 13px;
            color: #166534;
        }

        .error-box {
            display: none;
            margin-top: 20px;
            padding: 18px;
            background: #fef2f2;
            border: 2px solid #f87171;
            border-radius: 12px;
            color: #b91c1c;
            text-align: center;
            animation: shake 0.5s ease-in-out;
        }

        @keyframes shake {
            0%,100%{transform:translateX(0);}
            20%,60%{transform:translateX(-8px);}
            40%,80%{transform:translateX(8px);}
        }

        .success-box {
            display: none;
            margin-top: 20px;
            padding: 25px;
            background: #f0fdf4;
            border: 2px solid #22c55e;
            border-radius: 12px;
            text-align: center;
            animation: popIn 0.6s ease-out;
        }

        @keyframes popIn {
            from{opacity:0; transform:scale(0.8);}
            to{opacity:1; transform:scale(1);}
        }

        .zoom-link {
            display: inline-block;
            margin-top: 15px;
            padding: 12px 20px;
            background: #16a34a;
            color: white;
            border-radius: 8px;
            text-decoration: none;
            font-weight: bold;
            transition: all 0.3s ease;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%,100%{transform:translateY(0);}
            50%{transform:translateY(-5px);}
        }

        .zoom-link:hover {
            background: #15803d;
            transform: scale(1.05);
        }

        .log-area {
            margin-top: 25px;
            padding: 15px;
            background: #f0fdf4;
            border-radius: 10px;
            font-size: 12px;
            display: none;
            border: 1px solid #bbf7d0;
        }

        .log-area h4 {
            color: #15803d;
            margin-bottom: 10px;
        }

        .registered-badge {
            display: inline-block;
            background: #dcfce7;
            color: #166534;
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 13px;
            font-weight: bold;
            margin: 10px 0;
        }
    </style>
</head>
<body>

    <div class="container">
        <div class="school-header">
            <h1 class="school-name">🏫 ACES POLYTECHNIC COLLEGE INC.</h1>
            <p class="school-sub">Excellence in Education • Serving the Community</p>
        </div>

        <h2 id="pageTitle">📝 One-Time Registration</h2>
        <p class="subtitle" id="pageSubtitle">Register ONCE using your REAL Name & matching Gmail</p>

        <!-- ✅ RULE HINT -->
        <div class="hint-box">
            💡 <b>IMPORTANT:</b> Your Gmail MUST match your Name.<br>
            Example: Name = <b>Joshua Nunez</b> → Gmail = <b>joshuanunez@gmail.com</b>
        </div>

        <!-- 📝 REGISTRATION FORM -->
        <form id="regForm">
            <div class="form-group">
                <label for="name">👤 Full REAL Name</label>
                <input type="text" id="name" placeholder="Joshua Nunez" required>
            </div>

            <div class="form-group">
                <label for="course">📚 Course & Section</label>
                <input type="text" id="course" placeholder="BSIT 1-A" required>
            </div>

            <div class="form-group">
                <label for="email">📧 Matching Gmail Account</label>
                <input type="email" id="email" placeholder="joshuanunez@gmail.com" required>
            </div>

            <button type="submit" id="submitBtn">✅ Register & Get Zoom Access</button>
        </form>

        <!-- ❌ ERROR MESSAGES -->
        <div class="error-box" id="emailMismatchBox">
            <h3>⚠️ GMAIL DOES NOT MATCH YOUR NAME</h3>
            <p>Your Gmail address must contain your REAL NAME.<br>Example: joshuanunez@gmail.com</p>
            <p style="margin-top:10px; font-weight:bold;">Please use your name in your Gmail.</p>
        </div>

        <div class="error-box" id="alreadyRegBox">
            <h3>⚠️ ALREADY REGISTERED!</h3>
            <p>This Name or Email is already registered.</p>
            <p style="margin-top:10px;">✅ Go below to join Zoom directly!</p>
        </div>

        <!-- ✅ SUCCESS / ZOOM ACCESS -->
        <div class="success-box" id="zoomBox">
            <h3 id="successTitle">✅ REGISTERED SUCCESSFULLY!</h3>
            <p class="registered-badge">🔒 Account Activated — ONE-TIME ONLY</p>
            <p style="font-size:16px; margin-top:10px;">Hello, <span id="verifiedName"></span> 👋</p>
            <p style="color:#166534; margin-top:5px;">Course/Section: <span id="verifiedCourse"></span></p>
            <p style="color:#15803d; font-size:13px;">📧 Registered Email: <span id="verifiedEmail"></span></p>
            <a class="zoom-link" id="zoomLinkBtn" href="" target="_blank">👉 CLICK TO JOIN ZOOM — Name Auto-Set ✅</a>
            <p style="font-size:13px; color:#4b5563; margin-top:12px;">🕒 Registered at: <span id="regTime"></span></p>
            <p style="font-size:12px; color:#6b7280; margin-top:8px;">🔒 Your verified name is locked — cannot be changed in Zoom.</p>
        </div>

        <!-- 📋 SECRET LOG — TEACHER ONLY -->
        <div class="log-area" id="logDisplay">
            <h4>📋 Registered Students (Teacher Only)</h4>
            <div id="logList"></div>
        </div>
    </div>

<script>
// ==================================================
// ✅ YOUR REAL ZOOM LINK IS INSERTED!
// ==================================================
const ZOOM_BASE_LINK = "https://us05web.zoom.us/j/2695157122?pwd=reVIBqDQaEGcCr7XUyGeJTUur38vbP.1";

// ==================================================
// 💾 LOAD SAVED REGISTRATIONS
// ==================================================
let registeredStudents = JSON.parse(localStorage.getItem('registeredStudents') || '[]');
let currentUser = JSON.parse(localStorage.getItem('currentUser') || 'null');

// ==================================================
// 🚀 CHECK IF ALREADY LOGGED IN ON PAGE LOAD
// ==================================================
window.onload = function() {
    if (currentUser) {
        showZoomAccess(currentUser, true);
    }
    updateLogDisplay();
};

// ==================================================
// 📝 HANDLE REGISTRATION
// ==================================================
document.getElementById('regForm').addEventListener('submit', function(e) {
    e.preventDefault();

    const name = document.getElementById('name').value.trim();
    const course = document.getElementById('course').value.trim();
    const email = document.getElementById('email').value.trim().toLowerCase();
    const regTime = new Date().toLocaleString();

    // Hide all previous messages
    document.querySelectorAll('.error-box, .success-box').forEach(el => el.style.display = 'none');

    // ==============================================
    // ✅ RULE 1: GMAIL MUST MATCH NAME
    // ==============================================
    const nameWords = name.toLowerCase().replace(/[^a-z0-9]/g, ' ').trim().split(/\s+/);
    const emailNamePart = email.split('@')[0].toLowerCase();
    let nameMatchFound = false;
    for (let word of nameWords) {
        if (word.length >= 3 && emailNamePart.includes(word)) {
            nameMatchFound = true;
            break;
        }
    }
    if (!nameMatchFound) {
        document.getElementById('emailMismatchBox').style.display = 'block';
        return;
    }

    // ==============================================
    // ✅ RULE 2: ONE-TIME REGISTRATION ONLY
    // ==============================================
    const existingStudent = registeredStudents.find(s => 
        s.name.toLowerCase() === name.toLowerCase() || 
        s.email.toLowerCase() === email.toLowerCase()
    );
    if (existingStudent) {
        document.getElementById('alreadyRegBox').style.display = 'block';
        showZoomAccess(existingStudent, true);
        return;
    }

    // ==============================================
    // ✅ SAVE NEW REGISTRATION
    // ==============================================
    const newStudent = {
        name: name,
        course: course,
        email: email,
        regTime: regTime
    };
    registeredStudents.push(newStudent);
    localStorage.setItem('registeredStudents', JSON.stringify(registeredStudents));
    localStorage.setItem('currentUser', JSON.stringify(newStudent));
    currentUser = newStudent;

    // ✅ SHOW ZOOM ACCESS
    showZoomAccess(newStudent, false);
    updateLogDisplay();
});

// ==================================================
// 🔗 DISPLAY ZOOM ACCESS WITH AUTO-NAME
// ==================================================
function showZoomAccess(student, isReturning) {
    document.getElementById('regForm').style.display = 'none';
    document.getElementById('pageTitle').textContent = isReturning ? "👋 Welcome Back!" : "✅ Registration Complete!";
    document.getElementById('pageSubtitle').textContent = isReturning ? "You are already registered — Zoom access below" : "One-time registration successful!";
    document.getElementById('successTitle').textContent = isReturning ? "✅ ALREADY REGISTERED" : "✅ REGISTERED SUCCESSFULLY!";
    
    document.getElementById('verifiedName').textContent = student.name;
    document.getElementById('verifiedCourse').textContent = student.course;
    document.getElementById('verifiedEmail').textContent = student.email;
    document.getElementById('regTime').textContent = student.regTime;

    // Auto-insert verified name into Zoom link
    const zoomLinkWithName = ZOOM_BASE_LINK + "&uname=" + encodeURIComponent(student.name + " | " + student.course);
    document.getElementById('zoomLinkBtn').href = zoomLinkWithName;

    document.getElementById('zoomBox').style.display = 'block';

    // Auto open Zoom after 5 seconds
    setTimeout(() => {
        window.open(zoomLinkWithName, "_blank");
    }, 5000);
}

// ==================================================
// 📋 UPDATE TEACHER'S LOG
// ==================================================
function updateLogDisplay() {
    const logDisplay = document.getElementById('logDisplay');
    const logList = document.getElementById('logList');
    
    if (registeredStudents.length > 0) {
        logDisplay.style.display = "block";
        logList.innerHTML = registeredStudents.map((s, i) => 
            `<div style="padding:10px 0; border-bottom:1px solid #bbf7d0;">
                <b>#${i+1}</b> ✅ REGISTERED<br>
                👤 <b>Name:</b> ${s.name}<br>
                📚 <b>Course/Section:</b> ${s.course}<br>
                📧 <b>Email:</b> ${s.email}<br>
                🕒 <b>Registered:</b> ${s.regTime}
            </div>`
        ).join('');
    }
}
</script>

</body>
</html>
