
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>เกมต่อสำนวนไทย</title>

<style>
body {
  font-family: sans-serif;
  background: linear-gradient(135deg, #d9b8ff, #ffd6e7);
  margin: 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 15px;
  box-sizing: border-box;
}

.card {
  background: white;
  padding: 25px;
  border-radius: 25px;
  max-width: 450px;
  width: 100%;
  text-align: center;
  box-shadow: 0 10px 30px #0002;
}

h1 { color: #8145c7; }

button {
  width: 100%;
  padding: 14px;
  margin: 7px 0;
  border: none;
  border-radius: 12px;
  background: #eee3ff;
  font-size: 17px;
  cursor: pointer;
}

button:hover { background: #d9c0ff; }

#next, #restart {
  background: #8b4ed1;
  color: white;
}

#feedback {
  font-weight: bold;
  min-height: 28px;
}

.hidden { display: none; }
</style>
</head>

<body>
<div class="card">
  <h1>🌸 เกมต่อสำนวนไทย 🌸</h1>
  <p>ทายสำนวนให้ถูกต้องทั้งหมด 10 ข้อ</p>

  <div id="game">
    <p id="progress"></p>
    <h2 id="question"></h2>
    <div id="answers"></div>
    <p id="feedback"></p>
    <button id="next" class="hidden" onclick="nextQuestion()">ข้อถัดไป ➜</button>
  </div>

  <div id="result" class="hidden">
    <h2>🎉 เล่นจบแล้ว!</h2>
    <p id="score"></p>
    <button id="restart" onclick="startGame()">เล่นอีกครั้ง</button>
  </div>
</div>

<script>
const questions = [
  {q:"น้ำขึ้นให้รีบ...",a:["ตัก","นอน","เดิน","วิ่ง"],c:0},
  {q:"ช้า ๆ ได้...",a:["พร้าเล่มงาม","ของดี","เงินทอง","กำไร"],c:0},
  {q:"จับปลาสอง...",a:["มือ","ตัว","ครั้ง","บ่อ"],c:3},
  {q:"หนีเสือปะ...",a:["สิงโต","จระเข้","หมาป่า","หมี"],c:1},
  {q:"ขี่ช้างจับ...",a:["ม้า","ปลา","ตั๊กแตน","งู"],c:2},
  {q:"ไก่เห็นตีนงู งูเห็น...",a:["ไก่","ปลา","หนู","นก"],c:0},
  {q:"ปิดทองหลัง...",a:["ประตู","พระ","ภาพ","บ้าน"],c:1},
  {q:"วัวหายล้อม...",a:["คอก","บ้าน","รั้ว","วัว"],c:0},
  {q:"เข้าเมืองตาหลิ่ว ต้อง...",a:["หลับตา","ใส่แว่น","หลิ่วตาตาม","เดินหนี"],c:2},
  {q:"ทำดีได้ดี ทำชั่วได้...",a:["เงิน","ชั่ว","ดี","ผล"],c:1}
];

let index = 0;
let score = 0;
let answered = false;

function startGame() {
  index = 0;
  score = 0;
  document.getElementById("game").classList.remove("hidden");
  document.getElementById("result").classList.add("hidden");
  showQuestion();
}

function showQuestion() {
  answered = false;
  const item = questions[index];

  document.getElementById("progress").textContent =
    `ข้อ ${index + 1} / ${questions.length}`;
  document.getElementById("question").textContent = item.q;
  document.getElementById("feedback").textContent = "";
  document.getElementById("next").classList.add("hidden");

  const area = document.getElementById("answers");
  area.innerHTML = "";

  item.a.forEach((answer, i) => {
    const button = document.createElement("button");
    button.textContent = answer;
    button.onclick = () => checkAnswer(i);
    area.appendChild(button);
  });
}

function checkAnswer(choice) {
  if (answered) return;
  answered = true;

  const item = questions[index];
  const buttons = document.querySelectorAll("#answers button");

  buttons.forEach(button => button.disabled = true);

  if (choice === item.c) {
    score++;
    document.getElementById("feedback").textContent = "✅ ถูกต้อง เก่งมาก!";
  } else {
    document.getElementById("feedback").textContent =
      "❌ คำตอบที่ถูกคือ: " + item.a[item.c];
  }

  document.getElementById("next").classList.remove("hidden");
}

function nextQuestion() {
  index++;

  if (index < questions.length) {
    showQuestion();
  } else {
    document.getElementById("game").classList.add("hidden");
    document.getElementById("result").classList.remove("hidden");
    document.getElementById("score").textContent =
      `คุณได้ ${score} คะแนน จาก 10 คะแนน`;
  }
}

startGame();
</script>
</body>
</html>
