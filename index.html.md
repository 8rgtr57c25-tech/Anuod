<div dir="rtl">#  </div>  
<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />  
  <title>كل عام وانتي بخير ي العنود</title>  
  <link rel="preconnect" href="https://fonts.googleapis.com">  
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
  <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Tajawal:wght@300;400;500;700&display=swap" rel="stylesheet">  
  <style>  
    :root {  
      --bg-dark: #09080c;  
      --bg-card: rgba(255, 255, 255, 0.04);  
      --gold: #d9a752;  
      --gold-light: #f3d28f;  
      --gold-dim: rgba(217, 167, 82, 0.25);  
      --text-main: #f5efe6;  
      --text-muted: #b8aea0;  
    }  
  
    * {  
      box-sizing: border-box;  
      margin: 0;  
      padding: 0;  
      -webkit-tap-highlight-color: transparent;  
    }  
  
    body {  
      font-family: 'Tajawal', sans-serif;  
      background: radial-gradient(circle at top, #1b1521 0%, #09080c 60%, #050406 100%);  
      color: var(--text-main);  
      min-height: 100vh;  
      overflow-x: hidden;  
      position: relative;  
    }  
  
    /* خلفية النجوم */  
    #starsCanvas {  
      position: fixed;  
      inset: 0;  
      width: 100%;  
      height: 100%;  
      z-index: 0;  
      pointer-events: none;  
    }  
  
    /* كانفاس الألعاب النارية */  
    #fireworksCanvas {  
      position: fixed;  
      inset: 0;  
      width: 100%;  
      height: 100%;  
      z-index: 2;  
      pointer-events: none;  
    }  
  
    /* زر الصوت العائم في الزاوية */  
    .corner-audio-btn {  
      position: fixed;  
      top: 18px;  
      right: 18px;  
      width: 44px;  
      height: 44px;  
      border-radius: 50%;  
      border: 1px solid var(--gold-dim);  
      background: rgba(15, 13, 18, 0.72);  
      backdrop-filter: blur(8px);  
      color: var(--gold-light);  
      display: none;  
      align-items: center;  
      justify-content: center;  
      cursor: pointer;  
      z-index: 50;  
      transition: transform 0.2s, border-color 0.2s, box-shadow 0.2s;  
    }  
  
    .corner-audio-btn.visible {  
      display: flex;  
    }  
  
    .corner-audio-btn:hover {  
      transform: scale(1.06);  
      border-color: var(--gold);  
      box-shadow: 0 0 15px rgba(217, 167, 82, 0.3);  
    }  
  
    /* شاشة القفل */  
    #lockScreen {  
      position: fixed;  
      inset: 0;  
      z-index: 100;  
      background: radial-gradient(circle at center, #18131d 0%, #09080c 100%);  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      justify-content: center;  
      padding: 24px;  
      transition: opacity 0.8s ease, visibility 0.8s ease;  
    }  
  
    #lockScreen.unlocked {  
      opacity: 0;  
      visibility: hidden;  
      pointer-events: none;  
    }  
  
    .lock-card {  
      width: 100%;  
      max-width: 360px;  
      text-align: center;  
      background: rgba(255, 255, 255, 0.03);  
      border: 1px solid var(--gold-dim);  
      border-radius: 26px;  
      padding: 32px 22px;  
      backdrop-filter: blur(12px);  
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6);  
    }  
  
    .lock-icon {  
      font-size: 32px;  
      margin-bottom: 12px;  
      color: var(--gold-light);  
    }  
  
    .lock-title {  
      font-family: 'Amiri', serif;  
      font-size: 28px;  
      color: var(--gold-light);  
      margin-bottom: 6px;  
    }  
  
    .lock-hint {  
      font-size: 14px;  
      color: var(--text-muted);  
      margin-bottom: 22px;  
    }  
  
    .pin-dots {  
      display: flex;  
      justify-content: center;  
      gap: 10px;  
      margin-bottom: 24px;  
      direction: ltr;  
    }  
  
    .pin-dot {  
      width: 13px;  
      height: 13px;  
      border-radius: 50%;  
      border: 1.5px solid var(--gold);  
      background: transparent;  
      transition: background 0.2s, transform 0.2s;  
    }  
  
    .pin-dot.filled {  
      background: var(--gold-light);  
      transform: scale(1.15);  
      box-shadow: 0 0 10px rgba(243, 210, 143, 0.6);  
    }  
  
    .pin-error {  
      color: #f08080;  
      font-size: 13px;  
      height: 18px;  
      margin-bottom: 12px;  
    }  
  
    .keypad {  
      display: grid;  
      grid-template-columns: repeat(3, 1fr);  
      gap: 12px;  
      max-width: 260px;  
      margin: 0 auto;  
      direction: ltr;  
    }  
  
    .key-btn {  
      height: 56px;  
      border-radius: 50%;  
      border: 1px solid rgba(255, 255, 255, 0.08);  
      background: rgba(255, 255, 255, 0.04);  
      color: var(--text-main);  
      font-size: 20px;  
      font-family: 'Tajawal', sans-serif;  
      cursor: pointer;  
      transition: background 0.15s, transform 0.1s;  
    }  
  
    .key-btn:active {  
      background: rgba(217, 167, 82, 0.25);  
      transform: scale(0.95);  
    }  
  
    .key-btn.action {  
      font-size: 15px;  
      color: var(--gold-light);  
      border-color: var(--gold-dim);  
    }  
  
    /* المحتوى الرئيسي */  
    main {  
      position: relative;  
      z-index: 5;  
      max-width: 560px;  
      margin: 0 auto;  
      padding: 60px 20px 80px;  
      display: flex;  
      flex-direction: column;  
      gap: 36px;  
    }  
  
    section {  
      background: var(--bg-card);  
      border: 1px solid var(--gold-dim);  
      border-radius: 26px;  
      padding: 28px 22px;  
      backdrop-filter: blur(10px);  
      text-align: center;  
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.35);  
    }  
  
    /* قسم التهنئة والعدّاد */  
    .hero-section {  
      padding: 36px 20px;  
      background: linear-gradient(180deg, rgba(217, 167, 82, 0.08) 0%, rgba(255, 255, 255, 0.02) 100%);  
    }  
  
    .hero-title {  
      font-family: 'Amiri', serif;  
      font-size: 34px;  
      line-height: 1.5;  
      color: var(--gold-light);  
      text-shadow: 0 0 22px rgba(217, 167, 82, 0.35);  
      margin-bottom: 10px;  
    }  
  
    .hero-sub {  
      font-size: 15px;  
      color: var(--text-muted);  
      margin-bottom: 24px;  
    }  
  
    .counter-grid {  
      display: grid;  
      grid-template-columns: repeat(4, 1fr);  
      gap: 10px;  
      direction: rtl;  
    }  
  
    .counter-box {  
      background: rgba(0, 0, 0, 0.32);  
      border: 1px solid rgba(217, 167, 82, 0.2);  
      border-radius: 16px;  
      padding: 12px 6px;  
    }  
  
    .counter-num {  
      font-size: 24px;  
      font-weight: 700;  
      color: var(--gold-light);  
    }  
  
    .counter-label {  
      font-size: 12px;  
      color: var(--text-muted);  
      margin-top: 2px;  
    }  
  
    /* قسم مشغل الأغنية (القمر داخل الأسطوانة الذهبية) */  
    .song-title {  
      font-family: 'Amiri', serif;  
      font-size: 30px;  
      color: var(--text-main);  
      margin-bottom: 22px;  
    }  
  
    .vinyl-wrapper {  
      position: relative;  
      width: 240px;  
      height: 240px;  
      margin: 0 auto 24px;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
    }  
  
    .vinyl-disc {  
      width: 100%;  
      height: 100%;  
      border-radius: 50%;  
      background: repeating-radial-gradient(  
        circle at center,  
        #c59038 0px,  
        #e5bb67 2px,  
        #a87424 4px,  
        #d9a752 6px  
      );  
      box-shadow: 0 0 38px rgba(217, 167, 82, 0.25), inset 0 0 20px rgba(0, 0, 0, 0.5);  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      animation: spinDisc 14s linear infinite;  
      animation-play-state: paused;  
    }  
  
    .vinyl-disc.playing {  
      animation-play-state: running;  
    }  
  
    @keyframes spinDisc {  
      from { transform: rotate(0deg); }  
      to { transform: rotate(360deg); }  
    }  
  
    .moon-center {  
      width: 148px;  
      height: 148px;  
      border-radius: 50%;  
      background: radial-gradient(circle at 35% 30%, #fffdf6 0%, #dcd4c3 38%, #8f877b 78%, #5e5850 100%);  
      box-shadow: inset -12px -12px 26px rgba(0, 0, 0, 0.35), 0 0 22px rgba(255, 248, 225, 0.25);  
      position: relative;  
      overflow: hidden;  
    }  
  
    /* تفاصيل فوهات القمر */  
    .moon-center::before,  
    .moon-center::after {  
      content: '';  
      position: absolute;  
      border-radius: 50%;  
      background: rgba(90, 82, 72, 0.22);  
      box-shadow: inset 2px 2px 6px rgba(0, 0, 0, 0.2);  
    }  
  
    .moon-center::before {  
      width: 34px;  
      height: 34px;  
      top: 28px;  
      left: 30px;  
    }  
  
    .moon-center::after {  
      width: 24px;  
      height: 24px;  
      bottom: 34px;  
      right: 36px;  
    }  
  
    .song-subtitle {  
      font-family: 'Amiri', serif;  
      font-size: 24px;  
      color: var(--text-main);  
      margin-bottom: 18px;  
    }  
  
    .progress-container {  
      width: 100%;  
      max-width: 340px;  
      margin: 0 auto 16px;  
    }  
  
    .progress-bar {  
      -webkit-appearance: none;  
      appearance: none;  
      width: 100%;  
      height: 4px;  
      border-radius: 4px;  
      background: rgba(255, 255, 255, 0.16);  
      outline: none;  
      cursor: pointer;  
    }  
  
    .progress-bar::-webkit-slider-thumb {  
      -webkit-appearance: none;  
      appearance: none;  
      width: 12px;  
      height: 12px;  
      border-radius: 50%;  
      background: var(--gold-light);  
      cursor: pointer;  
    }  
  
    .time-row {  
      display: flex;  
      justify-content: space-between;  
      font-size: 13px;  
      color: var(--text-muted);  
      margin-top: 6px;  
      direction: ltr;  
    }  
  
    .play-main-btn {  
      width: 64px;  
      height: 64px;  
      border-radius: 50%;  
      border: none;  
      background: var(--gold-light);  
      color: #18131d;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      margin: 14px auto 12px;  
      cursor: pointer;  
      box-shadow: 0 0 24px rgba(243, 210, 143, 0.35);  
      transition: transform 0.2s, background 0.2s;  
    }  
  
    .play-main-btn:active {  
      transform: scale(0.94);  
    }  
  
    .song-caption {  
      font-size: 13px;  
      color: var(--text-muted);  
    }  
  
    /* قسم رسالتي لك */  
    .section-heading {  
      font-family: 'Amiri', serif;  
      font-size: 28px;  
      color: var(--gold-light);  
      margin-bottom: 16px;  
    }  
  
    .letter-text {  
      font-family: 'Amiri', serif;  
      font-size: 20px;  
      line-height: 2;  
      color: var(--text-main);  
      white-space: pre-line;  
      text-align: right;  
      padding: 4px 8px;  
    }  
  
    /* قسم قلب النجوم "تدرين؟" */  
    .stars-heart-box {  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      gap: 16px;  
    }  
  
    .star-buttons {  
      display: flex;  
      flex-wrap: wrap;  
      justify-content: center;  
      gap: 10px;  
      max-width: 340px;  
    }  
  
    .star-btn {  
      width: 44px;  
      height: 44px;  
      border-radius: 50%;  
      border: 1px solid var(--gold-dim);  
      background: rgba(255, 255, 255, 0.04);  
      color: var(--gold-light);  
      font-size: 18px;  
      cursor: pointer;  
      transition: transform 0.2s, background 0.2s, box-shadow 0.2s;  
    }  
  
    .star-btn.active {  
      background: var(--gold);  
      color: #120e15;  
      transform: scale(1.12);  
      box-shadow: 0 0 18px rgba(217, 167, 82, 0.55);  
    }  
  
    .quote-display {  
      min-height: 82px;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      padding: 16px 20px;  
      border-radius: 18px;  
      background: rgba(0, 0, 0, 0.35);  
      border: 1px dashed rgba(217, 167, 82, 0.35);  
      font-family: 'Amiri', serif;  
      font-size: 22px;  
      line-height: 1.7;  
      color: var(--gold-light);  
      width: 100%;  
    }  
  
    .quote-counter {  
      font-size: 13px;  
      color: var(--text-muted);  
    }  
  
    .shake {  
      animation: shakeAnim 0.35s ease;  
    }  
  
    @keyframes shakeAnim {  
      0%, 100% { transform: translateX(0); }  
      25% { transform: translateX(-8px); }  
      75% { transform: translateX(8px); }  
    }  
  </style>  
</head>  
<body>  
  
  <!-- خلفية النجوم والألعاب النارية -->  
  <canvas id="starsCanvas"></canvas>  
  <canvas id="fireworksCanvas"></canvas>  
  
  <!-- عنصر الصوت -->  
  <audio id="bgAudio" src="song.mp3" preload="metadata" loop></audio>  
  
  <!-- زر كتم/تشغيل الصوت في الزاوية -->  
  <button id="cornerAudioBtn" class="corner-audio-btn" aria-label="كتم أو تشغيل الصوت">  
    <svg id="volIconOn" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">  
      <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>  
      <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>  
      <path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path>  
    </svg>  
    <svg id="volIconOff" style="display:none;" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">  
      <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>  
      <line x1="23" y1="9" x2="17" y2="15"></line>  
      <line x1="17" y1="9" x2="23" y2="15"></line>  
    </svg>  
  </button>  
  
  <!-- شاشة القفل -->  
  <div id="lockScreen">  
    <div class="lock-card" id="lockCard">  
      <div class="lock-icon">✦</div>  
      <h1 class="lock-title">أدخلي الرمز السري</h1>  
      <p class="lock-hint">التلميح: اليوم اللي بدينا فيه</p>  
      <div class="pin-dots" id="pinDots">  
        <span class="pin-dot"></span>  
        <span class="pin-dot"></span>  
        <span class="pin-dot"></span>  
        <span class="pin-dot"></span>  
        <span class="pin-dot"></span>  
        <span class="pin-dot"></span>  
        <span class="pin-dot"></span>  
      </div>  
      <div class="pin-error" id="pinError"></div>  
      <div class="keypad">  
        <button class="key-btn" data-num="1">1</button>  
        <button class="key-btn" data-num="2">2</button>  
        <button class="key-btn" data-num="3">3</button>  
        <button class="key-btn" data-num="4">4</button>  
        <button class="key-btn" data-num="5">5</button>  
        <button class="key-btn" data-num="6">6</button>  
        <button class="key-btn" data-num="7">7</button>  
        <button class="key-btn" data-num="8">8</button>  
        <button class="key-btn" data-num="9">9</button>  
        <button class="key-btn action" id="clearBtn">مسح</button>  
        <button class="key-btn" data-num="0">0</button>  
        <button class="key-btn action" id="delBtn">⌫</button>  
      </div>  
    </div>  
  </div>  
  
  <!-- المحتوى الرئيسي -->  
  <main>  
    <!-- 1. التهنئة والعدّاد -->  
    <section class="hero-section">  
      <h1 class="hero-title">كل عام وانتي بخير ي العنود</h1>  
      <p class="hero-sub">منذ 27 سبتمبر 2025 وكل لحظة معك أجمل</p>  
      <div class="counter-grid">  
        <div class="counter-box">  
          <div class="counter-num" id="days">0</div>  
          <div class="counter-label">يوم</div>  
        </div>  
        <div class="counter-box">  
          <div class="counter-num" id="hours">0</div>  
          <div class="counter-label">ساعة</div>  
        </div>  
        <div class="counter-box">  
          <div class="counter-num" id="minutes">0</div>  
          <div class="counter-label">دقيقة</div>  
        </div>  
        <div class="counter-box">  
          <div class="counter-num" id="seconds">0</div>  
          <div class="counter-label">ثانية</div>  
        </div>  
      </div>  
    </section>  
  
    <!-- 2. مشغل الأغنية -->  
    <section>  
      <h2 class="song-title">أغنية لك</h2>  
      <div class="vinyl-wrapper">  
        <div class="vinyl-disc" id="vinylDisc">  
          <div class="moon-center"></div>  
        </div>  
      </div>  
      <div class="song-subtitle">قد السما وقد النجوم</div>  
      <div class="progress-container">  
        <input type="range" id="progressBar" class="progress-bar" value="0" min="0" max="100" step="0.1" />  
        <div class="time-row">  
          <span id="currentTime">0:00</span>  
          <span id="durationTime">0:00</span>  
        </div>  
      </div>  
      <button id="playMainBtn" class="play-main-btn" aria-label="تشغيل أو إيقاف">  
        <svg id="playIcon" width="26" height="26" viewBox="0 0 24 24" fill="currentColor">  
          <polygon points="6 4 20 12 6 20 6 4"></polygon>  
        </svg>  
        <svg id="pauseIcon" style="display:none;" width="26" height="26" viewBox="0 0 24 24" fill="currentColor">  
          <rect x="6" y="4" width="4" height="16"></rect>  
          <rect x="14" y="4" width="4" height="16"></rect>  
        </svg>  
      </button>  
      <p class="song-caption">شغّلها والقمر يدور لك</p>  
    </section>  
  
    <!-- 3. رسالتي لك -->  
    <section>  
      <h2 class="section-heading">رسالتي لك</h2>  
      <p class="letter-text">  
        <!-- ضع نص رسالتك الكامل هنا بين السطرين -->  
        كل عام وانتي بخير ي العنود، والله يديمك لي ويجمعنا على خير دايماً.. وجودك في حياتي غير أشياء كثير وصار هو الأجمل في كل أيامي.  
      </p>  
    </section>  
  
    <!-- 4. قلب النجوم: تدرين؟ -->  
    <section>  
      <h2 class="section-heading">تدرين؟</h2>  
      <div class="stars-heart-box">  
        <div class="star-buttons" id="starButtons"></div>  
        <div class="quote-display" id="quoteDisplay">اضغطي على أي نجمة عشان تقرين</div>  
        <div class="quote-counter" id="quoteCounter">0 / 10</div>  
      </div>  
    </section>  
  </main>  
  
  <script>  
    // ====== 1. شاشة القفل ======  
    const SECRET_PIN = "2025927";  
    let enteredPin = "";  
    const lockScreen = document.getElementById("lockScreen");  
    const lockCard = document.getElementById("lockCard");  
    const dots = document.querySelectorAll(".pin-dot");  
    const pinError = document.getElementById("pinError");  
    const cornerAudioBtn = document.getElementById("cornerAudioBtn");  
  
    function updateDots() {  
      dots.forEach((dot, idx) => {  
        dot.classList.toggle("filled", idx < enteredPin.length);  
      });  
    }  
  
    function checkPin() {  
      if (enteredPin === SECRET_PIN) {  
        lockScreen.classList.add("unlocked");  
        cornerAudioBtn.classList.add("visible");  
        launchFireworksBurst();  
        tryAutoPlay();  
      } else {  
        pinError.textContent = "الرمز غير صحيح، جرّبي مرة ثانية";  
        lockCard.classList.remove("shake");  
        void lockCard.offsetWidth;  
        lockCard.classList.add("shake");  
        setTimeout(() => {  
          enteredPin = "";  
          updateDots();  
        }, 450);  
      }  
    }  
  
    document.querySelectorAll(".key-btn[data-num]").forEach(btn => {  
      btn.addEventListener("click", () => {  
        if (enteredPin.length < SECRET_PIN.length) {  
          pinError.textContent = "";  
          enteredPin += btn.dataset.num;  
          updateDots();  
          if (enteredPin.length === SECRET_PIN.length) {  
            setTimeout(checkPin, 180);  
          }  
        }  
      });  
    });  
  
    document.getElementById("delBtn").addEventListener("click", () => {  
      enteredPin = enteredPin.slice(0, -1);  
      updateDots();  
    });  
  
    document.getElementById("clearBtn").addEventListener("click", () => {  
      enteredPin = "";  
      pinError.textContent = "";  
      updateDots();  
    });  
  
    // ====== 2. العدّاد منذ 2025/9/27 ======  
    const startDate = new Date("2025-09-27T00:00:00").getTime();  
    function updateCounter() {  
      const now = Date.now();  
      let diff = Math.max(0, now - startDate);  
      const days = Math.floor(diff / (1000 * 60 * 60 * 24));  
      diff -= days * (1000 * 60 * 60 * 24);  
      const hours = Math.floor(diff / (1000 * 60 * 60));  
      diff -= hours * (1000 * 60 * 60);  
      const minutes = Math.floor(diff / (1000 * 60));  
      diff -= minutes * (1000 * 60);  
      const seconds = Math.floor(diff / 1000);  
  
      document.getElementById("days").textContent = days;  
      document.getElementById("hours").textContent = hours;  
      document.getElementById("minutes").textContent = minutes;  
      document.getElementById("seconds").textContent = seconds;  
    }  
    updateCounter();  
    setInterval(updateCounter, 1000);  
  
    // ====== 3. مشغّل الأغنية (song.mp3) ======  
    const audio = document.getElementById("bgAudio");  
    const playMainBtn = document.getElementById("playMainBtn");  
    const playIcon = document.getElementById("playIcon");  
    const pauseIcon = document.getElementById("pauseIcon");  
    const vinylDisc = document.getElementById("vinylDisc");  
    const progressBar = document.getElementById("progressBar");  
    const currentTimeEl = document.getElementById("currentTime");  
    const durationTimeEl = document.getElementById("durationTime");  
    const volIconOn = document.getElementById("volIconOn");  
    const volIconOff = document.getElementById("volIconOff");  
  
    function formatTime(sec) {  
      if (!isFinite(sec) || sec < 0) return "0:00";  
      const m = Math.floor(sec / 60);  
      const s = Math.floor(sec % 60);  
      return `${m}:${s < 10 ? "0" : ""}${s}`;  
    }  
  
    function setPlayingState(isPlaying) {  
      playIcon.style.display = isPlaying ? "none" : "block";  
      pauseIcon.style.display = isPlaying ? "block" : "none";  
      vinylDisc.classList.toggle("playing", isPlaying);  
    }  
  
    function tryAutoPlay() {  
      audio.play().then(() => setPlayingState(true)).catch(() => setPlayingState(false));  
    }  
  
    playMainBtn.addEventListener("click", () => {  
      if (audio.paused) {  
        audio.play().then(() => setPlayingState(true)).catch(() => {});  
      } else {  
        audio.pause();  
        setPlayingState(false);  
      }  
    });  
  
    cornerAudioBtn.addEventListener("click", () => {  
      if (audio.muted) {  
        audio.muted = false;  
        volIconOn.style.display = "block";  
        volIconOff.style.display = "none";  
      } else {  
        audio.muted = true;  
        volIconOn.style.display = "none";  
        volIconOff.style.display = "block";  
      }  
    });  
  
    audio.addEventListener("loadedmetadata", () => {  
      durationTimeEl.textContent = formatTime(audio.duration);  
    });  
  
    audio.addEventListener("timeupdate", () => {  
      if (audio.duration) {  
        progressBar.value = (audio.currentTime / audio.duration) * 100;  
        currentTimeEl.textContent = formatTime(audio.currentTime);  
        durationTimeEl.textContent = formatTime(audio.duration);  
      }  
    });  
  
    progressBar.addEventListener("input", () => {  
      if (audio.duration) {  
        audio.currentTime = (progressBar.value / 100) * audio.duration;  
      }  
    });  
  
    // ====== 4. قلب النجوم "تدرين؟" ======  
    const quotes = [  
      "ما ظنَّ مجنونُ ليلى لو رأى ما سحرني",  
      "وَالْحُسنُ في كُلِّ الأَنامِ مُقَسَّمُ",  
      "منذُ التقيتُكِ لم أملْ لغيرِكِ",  
      "بِرَبِّكِ مَنْ أَنْتِ؟",  
      "لَا أَدْرِي أَيُّ هَوّى فِيكِ أَصَابَنِي",  
      "وَلَا أَيُّ سِحْرٍ مِنْ عَيْنَيْكِ أَذَابَنِي",  
      "مَنْ أَنْتِ؟ وَكَيْفَ جِنْتِ بِلَمْحِ الْبَصَرْ",  
      "لِتَكُونِي لِقَلْبِي أَجْمَلِ قَدَرْ؟",  
      "ما كنتُ أعرفُ للحبِ دربًا قبلكِ",  
      "حتى وجدتُ طريقَهُ بهواكِ"  
    ];  
  
    const starButtonsEl = document.getElementById("starButtons");  
    const quoteDisplay = document.getElementById("quoteDisplay");  
    const quoteCounter = document.getElementById("quoteCounter");  
  
    quotes.forEach((text, index) => {  
      const btn = document.createElement("button");  
      btn.className = "star-btn";  
      btn.innerHTML = "★";  
      btn.setAttribute("aria-label", `جملة ${index + 1}`);  
      btn.addEventListener("click", () => {  
        document.querySelectorAll(".star-btn").forEach(b => b.classList.remove("active"));  
        btn.classList.add("active");  
        quoteDisplay.textContent = `«${text}»`;  
        quoteCounter.textContent = `${index + 1} / ${quotes.length}`;  
      });  
      starButtonsEl.appendChild(btn);  
    });  
  
    // ====== 5. خلفية النجوم ======  
    const starsCanvas = document.getElementById("starsCanvas");  
    const sCtx = starsCanvas.getContext("2d");  
    let stars = [];  
  
    function resizeCanvases() {  
      starsCanvas.width = fireworksCanvas.width = window.innerWidth;  
      starsCanvas.height = fireworksCanvas.height = window.innerHeight;  
      stars = Array.from({ length: 110 }, () => ({  
        x: Math.random() * starsCanvas.width,  
        y: Math.random() * starsCanvas.height,  
        r: Math.random() * 1.6 + 0.3,  
        a: Math.random(),  
        d: (Math.random() * 0.012) + 0.004  
      }));  
    }  
  
    function drawStars() {  
      sCtx.clearRect(0, 0, starsCanvas.width, starsCanvas.height);  
      stars.forEach(s => {  
        s.a += s.d;  
        if (s.a > 1 || s.a < 0.2) s.d *= -1;  
        sCtx.fillStyle = `rgba(255, 244, 214, ${s.a})`;  
        sCtx.beginPath();  
        sCtx.arc(s.x, s.y, s.r, 0, Math.PI * 2);  
        sCtx.fill();  
      });  
      requestAnimationFrame(drawStars);  
    }  
  
    // ====== 6. الألعاب النارية ======  
    const fireworksCanvas = document.getElementById("fireworksCanvas");  
    const fCtx = fireworksCanvas.getContext("2d");  
    let particles = [];  
  
    function createFirework(x, y) {  
      const colors = ["#f3d28f", "#d9a752", "#ffffff", "#ffdf9e", "#f7c6c7"];  
      for (let i = 0; i < 42; i++) {  
        const angle = (Math.PI * 2 * i) / 42 + Math.random() * 0.2;  
        const speed = Math.random() * 3.8 + 1.2;  
        particles.push({  
          x, y,  
          vx: Math.cos(angle) * speed,  
          vy: Math.sin(angle) * speed,  
          alpha: 1,  
          color: colors[Math.floor(Math.random() * colors.length)],  
          size: Math.random() * 2.4 + 1  
        });  
      }  
    }  
  
    function launchFireworksBurst() {  
      let count = 0;  
      const timer = setInterval(() => {  
        createFirework(  
          Math.random() * window.innerWidth * 0.7 + window.innerWidth * 0.15,  
          Math.random() * window.innerHeight * 0.45 + 60  
        );  
        count++;  
        if (count >= 6) clearInterval(timer);  
      }, 420);  
    }  
  
    function drawFireworks() {  
      fCtx.clearRect(0, 0, fireworksCanvas.width, fireworksCanvas.height);  
      particles = particles.filter(p => p.alpha > 0.02);  
      particles.forEach(p => {  
        p.x += p.vx;  
        p.y += p.vy;  
        p.vy += 0.04;  
        p.alpha -= 0.014;  
        fCtx.globalAlpha = p.alpha;  
        fCtx.fillStyle = p.color;  
        fCtx.beginPath();  
        fCtx.arc(p.x, p.y, p.size, 0, Math.PI * 2);  
        fCtx.fill();  
      });  
      fCtx.globalAlpha = 1;  
      requestAnimationFrame(drawFireworks);  
    }  
  
    window.addEventListener("resize", resizeCanvases);  
    resizeCanvases();  
    drawStars();  
    drawFireworks();  
  </script>  
</body>  
</html>  
