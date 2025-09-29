<!-- digital_clock_advanced.html -->
<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <title>⏰ ساعت دیجیتال پیشرفته</title>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      height: 100vh;
      transition: background 0.5s, color 0.5s;
      font-family: 'Orbitron', sans-serif;
    }
    .clock {
      font-size: 70px;
      font-weight: bold;
      letter-spacing: 5px;
    }
    .date {
      font-size: 20px;
      margin-top: 10px;
    }
    .toggle-btn {
      margin-top: 20px;
      padding: 8px 20px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-size: 16px;
      background: #333;
      color: white;
      transition: 0.3s;
    }
    .toggle-btn:hover {
      background: #555;
    }
    .day-mode {
      background: #f3f4f6;
      color: #111;
    }
    .night-mode {
      background: #0f172a;
      color: #f8fafc;
    }
  </style>
</head>
<body class="day-mode">
  <div class="clock" id="clock">00:00:00</div>
  <div class="date" id="date"></div>
  <button class="toggle-btn" onclick="toggleTheme()">🌙 تغییر تم</button>

  <script>
    let isNight = false;

    function updateClock() {
      const now = new Date();
      const h = String(now.getHours()).padStart(2, "0");
      const m = String(now.getMinutes()).padStart(2, "0");
      const s = String(now.getSeconds()).padStart(2, "0");
      document.getElementById("clock").textContent = `${h}:${m}:${s}`;

      const days = ["یکشنبه","دوشنبه","سه‌شنبه","چهارشنبه","پنجشنبه","جمعه","شنبه"];
      document.getElementById("date").textContent = `${days[now.getDay()]}، ${now.getFullYear()}/${now.getMonth()+1}/${now.getDate()}`;
    }

    function toggleTheme() {
      const body = document.body;
      isNight = !isNight;
      if (isNight) {
        body.classList.remove("day-mode");
        body.classList.add("night-mode");
      } else {
        body.classList.remove("night-mode");
        body.classList.add("day-mode");
      }
    }

    setInterval(updateClock, 1000);
    updateClock();
  </script>
</body>
</html>
