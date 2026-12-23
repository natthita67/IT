
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ระบบสแกน QR Code เข้าแถว</title>

<script src="https://unpkg.com/html5-qrcode"></script>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #edf4ff;
    color: #1e293b;
}

header {
    background: #2563eb;
    color: white;
    text-align: center;
    padding: 25px 15px;
}

header h2 {
    margin: 5px;
}

.container {
    max-width: 480px;
    margin: 30px auto;
    padding: 20px;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 18px;
    box-shadow: 0 5px 20px #00000012;
    text-align: center;
}

input {
    width: 100%;
    padding: 13px;
    margin: 15px 0;
    border: 1px solid #cbd5e1;
    border-radius: 8px;
    font-size: 16px;
}

#reader {
    width: 100%;
    margin: 15px auto;
    overflow: hidden;
    border-radius: 12px;
}

button {
    background: #2563eb;
    color: white;
    border: none;
    padding: 13px 20px;
    border-radius: 9px;
    font-size: 16px;
    cursor: pointer;
    margin: 5px;
}

button:hover {
    background: #1d4ed8;
}

.stop {
    background: #dc2626;
}

#result {
    margin-top: 20px;
    padding: 15px;
    border-radius: 10px;
    background: #eff6ff;
    font-weight: bold;
    overflow-wrap: anywhere;
}

footer {
    text-align: center;
    color: #64748b;
    font-size: 13px;
    margin-top: 25px;
}
</style>
</head>

<body>

<header>
    <h2>🎓 ระบบเช็คชื่อเข้าแถว</h2>
    <p>STUDENT QR ATTENDANCE</p>
</header>

<div class="container">
<div class="card">

    <h2>📷 สแกน QR Code</h2>
    <p>กรอกรหัสนักเรียนและสแกน QR Code</p>

    <input
        type="text"
        id="studentId"
        placeholder="กรอกรหัสนักเรียน"
    >

    <div id="reader"></div>

    <button onclick="startScan()">
        เริ่มสแกน QR Code
    </button>

    <button class="stop" onclick="stopScan()">
        หยุดสแกน
    </button>

    <div id="result">
        กรุณากดเริ่มสแกน QR Code
    </div>

</div>

<footer>
    © 2026 ระบบเช็คชื่อเข้าแถว
</footer>
</div>

<script>

let scanner = null;
let scanning = false;

function startScan() {

    const studentId =
        document.getElementById("studentId").value.trim();

    if (!studentId) {
        alert("กรุณากรอกรหัสนักเรียนก่อน");
        return;
    }

    if (scanning) return;

    scanner = new Html5Qrcode("reader");

    scanner.start(
        { facingMode: "environment" },
        {
            fps: 10,
            qrbox: { width: 230, height: 230 }
        },

        function(decodedText) {

            scanning = false;

            scanner.stop().then(() => {

                document.getElementById("result").innerHTML =
                    "✅ อ่าน QR Code สำเร็จ<br><br>" +
                    "รหัสนักเรียน: " + studentId +
                    "<br>ข้อมูล QR Code: " + decodedText +
                    "<br><br>รอระบบตรวจสอบและบันทึกการเข้าแถว";

            });

        },

        function(error) {
            // ยังไม่พบ QR Code ไม่ต้องแจ้งเตือน
        }

    ).then(() => {
        scanning = true;

        document.getElementById("result").innerText =
            "📷 กำลังเปิดกล้อง กรุณาสแกน QR Code";
    }).catch(error => {

        document.getElementById("result").innerText =
            "ไม่สามารถเปิดกล้องได้ กรุณาอนุญาตการใช้งานกล้อง";

        scanning = false;
    });
}

function stopScan() {

    if (scanner && scanning) {

        scanner.stop().then(() => {
            scanning = false;

            document.getElementById("result").innerText =
                "หยุดการสแกนแล้ว";
        });
    }
}

</script>

</body>
</html>
