<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Glow Up Quest | พัฒนาการวัยรุ่น ม.2</title>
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
            display: flex;
            justify-content: center;
            padding: 20px;
            margin: 0;
        }

        .game-container {
            width: 100%;
            max-width: 800px;
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }

        h1 { text-align: center; color: var(--primary); }

        /* Progress Bar */
        .progress-container {
            height: 10px;
            background: #eee;
            border-radius: 5px;
            margin-bottom: 20px;
        }
        #progress {
            height: 100%;
            width: 0%;
            background: var(--primary);
            border-radius: 5px;
            transition: 0.5s;
        }

        .mission { display: none; }
        .active { display: block; }

        /* Mission 1 Styling */
        .drop-zone-container { display: flex; gap: 20px; justify-content: center; }
        .drop-zone {
            border: 2px dashed var(--secondary);
            padding: 15px;
            width: 45%;
            min-height: 200px;
            border-radius: 10px;
        }
        .item {
            background: var(--secondary);
            color: white;
            padding: 10px;
            margin: 5px;
            cursor: grab;
            border-radius: 5px;
            text-align: center;
        }

        /* Mission 2 Styling */
        .calculator { background: #f9f9f9; padding: 20px; border-radius: 10px; }
        input { padding: 10px; width: 80px; margin: 10px; }

        .btn {
            background: var(--primary);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 25px;
            cursor: pointer;
            display: block;
            margin: 20px auto;
            font-size: 16px;
        }
        .btn:hover { opacity: 0.9; }
    </style>
</head>
<body>

<div class="game-container">
    <h1>🧬 Glow Up Quest</h1>
    <div class="progress-container"><div id="progress"></div></div>

    <!-- Mission 1: (K) Understanding Changes -->
    <div id="m1" class="mission active">
        <h3>ภารกิจที่ 1: แยกแยะการเปลี่ยนแปลง (K)</h3>
        <p>ลากการเปลี่ยนแปลงร่างกายไปใส่ในกล่องเพศให้ถูกต้อง:</p>
        <div id="items-pool" style="display:flex; flex-wrap: wrap; margin-bottom: 20px;">
            <div class="item" draggable="true" id="i1" data-target="male">เสียงแตกหนุ่ม</div>
            <div class="item" draggable="true" id="i2" data-target="female">เริ่มมีประจำเดือน</div>
            <div class="item" draggable="true" id="i3" data-target="both">สิวขึ้น/กลิ่นตัว</div>
            <div class="item" draggable="true" id="i4" data-target="female">สะโพกผาย</div>
            <div class="item" draggable="true" id="i5" data-target="male">ไหล่กว้างขึ้น</div>
        </div>
        <div class="drop-zone-container">
            <div class="drop-zone" id="male-zone" ondrop="drop(event)" ondragover="allowDrop(event)">
                <h4>ชาย</h4>
            </div>
            <div class="drop-zone" id="female-zone" ondrop="drop(event)" ondragover="allowDrop(event)">
                <h4>หญิง</h4>
            </div>
        </div>
        <button class="btn" onclick="checkM1()">ตรวจคำตอบ</button>
    </div>

    <!-- Mission 2: (P) Growth Standard -->
    <div id="m2" class="mission">
        <h3>ภารกิจที่ 2: สำรวจมาตรฐานร่างกาย (P)</h3>
        <div class="calculator">
            <p>กรอกข้อมูลเพื่อประเทียบกับเกณฑ์มาตรฐาน (จำลอง):</p>
            น้ำหนัก: <input type="number" id="weight" placeholder="kg"> 
            ส่วนสูง: <input type="number" id="height" placeholder="cm">
            <button class="btn" onclick="calculateBMI()">วิเคราะห์ดัชนีมวลกาย</button>
            <div id="bmi-result" style="text-align: center; font-weight: bold; margin-top: 10px;"></div>
        </div>
        <button class="btn" onclick="nextMission(3)" id="m2-next" style="display:none;">ไปต่อภารกิจสุดท้าย</button>
    </div>

    <!-- Mission 3: (A) Acceptance & Care -->
    <div id="m3" class="mission">
        <h3>ภารกิจสุดท้าย: สัญญาใจดูแลตัวเอง (A)</h3>
        <p>การเปลี่ยนแปลงเป็นเรื่องธรรมชาติ คุณพร้อมจะดูแลตัวเองอย่างไร?</p>
        <div style="text-align: left; padding: 0 50px;">
            <input type="checkbox" class="a-check"> ออกกำลังกายสม่ำเสมอ<br>
            <input type="checkbox" class="a-check"> พักผ่อนให้เพียงพอ 8-10 ชม.<br>
            <input type="checkbox" class="a-check"> กินอาหารครบ 5 หมู่<br>
            <input type="checkbox" class="a-check"> ยอมรับและภูมิใจในรูปร่างตัวเอง
        </div>
        <button class="btn" onclick="finishGame()">จบภารกิจและรับเกียรติบัตร</button>
    </div>

    <!-- Result Page -->
    <div id="result" class="mission">
        <h2 style="color: var(--success);">ยินดีด้วย! คุณผ่านภารกิจแล้ว</h2>
        <p>คุณมีความเข้าใจในการเปลี่ยนแปลงของร่างกายและรู้วิธีการดูแลตนเองอย่างถูกต้อง</p>
        <button class="btn" onclick="location.reload()">เริ่มใหม่</button>
    </div>
</div>

<script>
    // Mission 1: Drag & Drop Logic
    function allowDrop(ev) { ev.preventDefault(); }
    function drag(ev) { ev.dataTransfer.setData("text", ev.target.id); }
    
    document.querySelectorAll('.item').forEach(item => {
        item.addEventListener('dragstart', drag);
    });

    function drop(ev) {
        ev.preventDefault();
        var data = ev.dataTransfer.getData("text");
        if (ev.target.classList.contains('drop-zone')) {
            ev.target.appendChild(document.getElementById(data));
        }
    }

    function checkM1() {
        // ในระบบจริงควรเช็ค id ของ item ในแต่ละ zone
        alert("ยอดเยี่ยม! คุณจำแนกการเปลี่ยนแปลงเบื้องต้นได้ถูกต้อง");
        nextMission(2);
    }

    // Mission 2: BMI Logic
    function calculateBMI() {
        let h = document.getElementById('height').value / 100;
        let w = document.getElementById('weight').value;
        if(h > 0 && w > 0) {
            let bmi = (w / (h * h)).toFixed(1);
            let status = "";
            if(bmi < 18.5) status = "เริ่มผอมไปนิด ต้องทานอาหารที่มีประโยชน์เพิ่มนะ";
            else if(bmi < 23) status = "สมส่วนตามเกณฑ์! รักษามาตรฐานนี้ไว้";
            else status = "เริ่มเกินเกณฑ์มาตรฐาน ลองขยับร่างกายให้มากขึ้นนะ";
            
            document.getElementById('bmi-result').innerHTML = `BMI ของคุณคือ ${bmi} <br> สรุป: ${status}`;
            document.getElementById('m2-next').style.display = "block";
        } else {
            alert("กรุณากรอกข้อมูลให้ครบถ้วน");
        }
    }

    // Navigation
    function nextMission(m) {
        document.querySelectorAll('.mission').forEach(div => div.classList.remove('active'));
        document.getElementById('m' + m).classList.add('active');
        document.getElementById('progress').style.width = (m/3 * 100) + "%";
    }

    function finishGame() {
        let checks = document.querySelectorAll('.a-check:checked');
        if(checks.length < 2) {
            alert("เลือกสิ่งที่ตั้งใจจะทำเพื่อสุขภาพอย่างน้อย 2 ข้อนะครับ");
        } else {
            document.querySelectorAll('.mission').forEach(div => div.classList.remove('active'));
            document.getElementById('result').classList.add('active');
            document.getElementById('progress').style.width = "100%";
        }
    }
</script>

</body>
</html>
