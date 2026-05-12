<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Teenager Quest - เกมพัฒนาการวัยรุ่น</title>
    <style>
        :root {
            --primary: #6c5ce7;
            --secondary: #a29bfe;
            --success: #00b894;
            --bg: #f0f2f5;
        }

        body {
            font-family: 'Sarabun', sans-serif;
            background-color: var(--bg);
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        #game-container {
            background: white;
            width: 90%;
            max-width: 800px;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            text-align: center;
        }

        .hidden { display: none; }

        .btn {
            background: var(--primary);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 1.1rem;
            transition: 0.3s;
            margin: 10px;
        }

        .btn:hover { background: var(--secondary); }

        .input-group { margin: 20px 0; }

        input {
            padding: 10px;
            border-radius: 5px;
            border: 1px solid #ddd;
            width: 100px;
        }

        .card-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }

        .card {
            border: 2px solid #eee;
            padding: 15px;
            border-radius: 10px;
            cursor: pointer;
        }

        .card:hover { border-color: var(--primary); }

        #result-box {
            padding: 20px;
            background: #e1f5fe;
            border-radius: 10px;
            margin-top: 20px;
        }
    </style>
</head>
<body>

<div id="game-container">
    <!-- หน้าแรก -->
    <div id="screen-start">
        <h1>🌟 Teenager Quest 🌟</h1>
        <p>ยินดีต้อนรับสู่บทเรียนเกม เรื่องการเปลี่ยนแปลงของวัยรุ่น (ม.2)</p>
        <button class="btn" onclick="nextScreen('screen-k')">เริ่มการผจญภัย</button>
    </div>

    <!-- Phase 1: Knowledge (K) -->
    <div id="screen-k" class="hidden">
        <h2>ขั้นที่ 1: ร่างกายที่เปลี่ยนไป (K)</h2>
        <p>เลือกการเปลี่ยนแปลงที่เกิดขึ้นในวัยรุ่นให้ถูกต้อง</p>
        <div class="card-container">
            <div class="card" onclick="checkK(true, 'เสียงแตกหนุ่ม/มีประจำเดือน')">เสียงเปลี่ยน/มีประจำเดือน</div>
            <div class="card" onclick="checkK(true, 'สิวและกลิ่นตัว')">มีสิว/กลิ่นตัว</div>
            <div class="card" onclick="checkK(false, 'ฟันน้ำนมเริ่มหลุด')">ฟันน้ำนมหลุด</div>
            <div class="card" onclick="checkK(true, 'ส่วนสูงเพิ่มขึ้นอย่างรวดเร็ว')">ตัวสูงขึ้นรวดเร็ว</div>
        </div>
        <p id="k-feedback"></p>
        <button id="btn-next-p" class="btn hidden" onclick="nextScreen('screen-p')">ไปต่อที่การสำรวจร่างกาย</button>
    </div>

    <!-- Phase 2: Practice (P) -->
    <div id="screen-p" class="hidden">
        <h2>ขั้นที่ 2: สำรวจมาตรฐานการเติบโต (P)</h2>
        <p>ลองคำนวณค่าดัชนีมวลกาย (BMI) ของคุณ</p>
        <div class="input-group">
            น้ำหนัก (กก.): <input type="number" id="weight" placeholder="50"> 
            ส่วนสูง (ซม.): <input type="number" id="height" placeholder="160">
        </div>
        <button class="btn" onclick="calculateBMI()">คำนวณและเทียบเกณฑ์</button>
        <div id="result-box" class="hidden">
            <h3>ผลลัพธ์ของคุณคือ: <span id="bmi-value"></span></h3>
            <p>เกณฑ์: <strong id="bmi-status"></strong></p>
            <p><small>*อ้างอิงตามเกณฑ์มาตรฐานกรมอนามัยสำหรับวัยรุ่น</small></p>
            <button class="btn" onclick="nextScreen('screen-a')">ถัดไป: การดูแลตัวเอง</button>
        </div>
    </div>

    <!-- Phase 3: Attitude (A) -->
    <div id="screen-a" class="hidden">
        <h2>ขั้นที่ 3: รักและภูมิใจในตัวเอง (A)</h2>
        <p>เลือกวิธีดูแลตัวเองที่สำคัญที่สุดเมื่อร่างกายเปลี่ยนแปลง</p>
        <div class="card-container">
            <div class="card" onclick="finishGame('รักษาความสะอาดและพักผ่อนให้เพียงพอ')">ดูแลความสะอาดร่างกาย</div>
            <div class="card" onclick="finishGame('เลือกทานอาหารที่มีประโยชน์')">เลือกกินอาหารที่มีประโยชน์</div>
            <div class="card" onclick="finishGame('ยอมรับและเข้าใจธรรมชาติของตนเอง')">ยอมรับความต่างของเพื่อน</div>
        </div>
    </div>

    <!-- หน้าสรุป -->
    <div id="screen-end" class="hidden">
        <h2 style="color: var(--success);">ยินดีด้วย! คุณคือวัยรุ่นคุณภาพ</h2>
        <div id="summary-text"></div>
        <br>
        <button class="btn" onclick="location.reload()">เล่นใหม่อีกครั้ง</button>
    </div>
</div>

<script>
    let scoreK = 0;

    function nextScreen(id) {
        document.querySelectorAll('#game-container > div').forEach(div => div.classList.add('hidden'));
        document.getElementById(id).classList.remove('hidden');
    }

    function checkK(isCorrect, text) {
        const feedback = document.getElementById('k-feedback');
        if(isCorrect) {
            feedback.innerHTML = `✅ ถูกต้อง! <b>${text}</b> คือการเปลี่ยนแปลงของวัยรุ่น`;
            feedback.style.color = "green";
            scoreK++;
        } else {
            feedback.innerHTML = `❌ ยังไม่ใช่จ้า <b>${text}</b> เป็นช่วงวัยเด็กตอนต้น`;
            feedback.style.color = "red";
        }
        if(scoreK >= 2) document.getElementById('btn-next-p').classList.remove('hidden');
    }

    function calculateBMI() {
        const w = parseFloat(document.getElementById('weight').value);
        const h = parseFloat(document.getElementById('height').value) / 100;
        
        if(w > 0 && h > 0) {
            const bmi = (w / (h * h)).toFixed(1);
            let status = "";
            
            // เกณฑ์โดยประมาณสำหรับวัยรุ่น ม.2
            if(bmi < 18.5) status = "ผอม (ควรทานอาหารที่มีสารอาหารครบถ้วน)";
            else if(bmi < 23) status = "สมส่วน (เยี่ยมมาก! รักษามาตรฐานนี้ไว้)";
            else if(bmi < 25) status = "เริ่มอ้วน (ควรออกกำลังกายสม่ำเสมอ)";
            else status = "อ้วน (ควรปรึกษาผู้เชี่ยวชาญด้านโภชนาการ)";

            document.getElementById('bmi-value').innerText = bmi;
            document.getElementById('bmi-status').innerText = status;
            document.getElementById('result-box').classList.remove('hidden');
        } else {
            alert("กรุณากรอกข้อมูลให้ครบถ้วน");
        }
    }

    function finishGame(choice) {
        nextScreen('screen-end');
        document.getElementById('summary-text').innerHTML = `
            <p>คุณเข้าใจว่า: <b>การเปลี่ยนแปลงเป็นเรื่องธรรมชาติ</b></p>
            <p>และคุณเลือกที่จะ: <b>${choice}</b></p>
            <p>การเติบโตไม่ใช่แค่เรื่องร่างกาย แต่คือการเรียนรู้ที่จะรักและดูแลตัวเองในเวอร์ชันที่กำลังเปลี่ยนแปลงไปทุกวัน</p>
        `;
    }
</script>

</body>
</html>
</html>
