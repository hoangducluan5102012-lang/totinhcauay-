[nguthe.html](https://github.com/user-attachments/files/36613025/nguthe.html)
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Gui cau mot dieu that long...</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
    body {
      min-height: 100vh;
      background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 50%, #fbc2eb 100%);
      display: flex; justify-content: center; align-items: center;
      padding: 20px; overflow: hidden; position: relative; transition: background 0.6s ease;
    }
    body.dark-mode { background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%); }
    body.clown-mode { background: linear-gradient(135deg, #232526 0%, #414345 100%); }
    .hearts-bg { position: fixed; inset: 0; pointer-events: none; overflow: hidden; z-index: 0; }
    .heart { position: absolute; bottom: -30px; animation: floatUp linear infinite; opacity: 0.7; }
    @keyframes floatUp {
      0% { transform: translateY(0) scale(1) rotate(0deg); opacity: 0.8; }
      100% { transform: translateY(-110vh) scale(1.4) rotate(360deg); opacity: 0; }
    }
    .card {
      position: relative; z-index: 1; background: rgba(255, 255, 255, 0.94);
      border-radius: 24px; padding: 36px 28px; max-width: 460px; width: 100%;
      text-align: center; box-shadow: 0 18px 45px rgba(255, 105, 135, 0.28);
    }
    body.dark-mode .card, body.clown-mode .card { background: rgba(25, 25, 35, 0.95); color: #fff; }
    .step-badge {
      display: inline-block; font-size: 12px; font-weight: 700;
      color: #e84393; background: #ffe0ec; padding: 4px 12px; border-radius: 999px; margin-bottom: 12px;
    }
    body.dark-mode .step-badge, body.clown-mode .step-badge { background: #ff6b6b; color: #fff; }
    .emoji { font-size: 56px; margin-bottom: 14px; display: inline-block; animation: bounce 1.8s infinite; }
    @keyframes bounce { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-8px); } }
    .title { font-size: 22px; font-weight: 700; color: #e84393; margin-bottom: 14px; }
    body.dark-mode .title, body.clown-mode .title { color: #ff6b6b; }
    .typing-text { font-size: 16px; line-height: 1.75; color: #444; min-height: 125px; margin-bottom: 24px; white-space: pre-line; }
    body.dark-mode .typing-text, body.clown-mode .typing-text { color: #eee; }
    .btn-group { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
    button { border: none; padding: 12px 22px; border-radius: 999px; font-size: 15px; font-weight: 700; cursor: pointer; transition: transform 0.2s ease; }
    button:hover { transform: translateY(-2px); }
    .btn-primary { background: linear-gradient(135deg, #ff758c, #ff7eb3); color: #fff; box-shadow: 0 6px 18px rgba(255, 117, 140, 0.35); }
    .btn-secondary { background: #f1f2f6; color: #555; }
    .big-troll { font-size: 23px; font-weight: 800; color: #ff4757; line-height: 1.5; margin: 12px 0 20px; }
  </style>
</head>
<body>
  <div class="hearts-bg" id="heartsBg"></div>
  <div class="card">
    <div class="step-badge" id="stepBadge">Chuong 1/5</div>
    <div class="emoji" id="emoji">&#128140;</div>
    <div class="title" id="title">Chao cau nha...</div>
    <div class="typing-text" id="typingText"></div>
    <div class="btn-group" id="btnGroup"></div>
  </div>

  <script>
    var heartsBg = document.getElementById('heartsBg');
    var stepBadge = document.getElementById('stepBadge');
    var emoji = document.getElementById('emoji');
    var title = document.getElementById('title');
    var typingText = document.getElementById('typingText');
    var btnGroup = document.getElementById('btnGroup');

    var heartInterval = null;
    var typingTimer = null;

    function createHeart(symbol) {
      var heart = document.createElement('div');
      heart.className = 'heart';
      heart.textContent = symbol;
      heart.style.left = (Math.random() * 100) + 'vw';
      heart.style.animationDuration = (Math.random() * 3 + 3.5) + 's';
      heart.style.fontSize = (Math.random() * 14 + 14) + 'px';
      heartsBg.appendChild(heart);
      setTimeout(function() { heart.remove(); }, 6500);
    }

    function startHearts(symbol) {
      if (heartInterval) clearInterval(heartInterval);
      heartInterval = setInterval(function() { createHeart(symbol); }, 450);
    }

    function typeWriter(text, callback) {
      if (typingTimer) clearTimeout(typingTimer);
      typingText.textContent = '';
      var i = 0;
      function type() {
        if (i < text.length) {
          typingText.textContent += text.charAt(i);
          i++;
          typingTimer = setTimeout(type, 24);
        } else if (callback) {
          callback();
        }
      }
      type();
    }

    function setButtons(buttons) {
      btnGroup.innerHTML = '';
      for (var i = 0; i < buttons.length; i++) {
        (function(btn) {
          var b = document.createElement('button');
          b.textContent = btn.label;
          b.className = btn.className;
          b.onclick = btn.onClick;
          btnGroup.appendChild(b);
        })(buttons[i]);
      }
    }

    function step1() {
      document.body.className = '';
      startHearts('\uD83D\uDC97');
      stepBadge.textContent = 'Chuong 1/5';
      emoji.textContent = '\uD83E\uDD7A';
      title.textContent = 'To co chuyen muon hoi cau...';
      btnGroup.innerHTML = '';
      typeWriter(
        'Th\u1eadt ra t\u1edb \u0111\u1ec3 \u00fd c\u1eadu c\u0169ng l\u00e2u l\u1eafm r\u1ed3i...\nL\u00fac \u0111\u1ea7u \u0111\u1ecbnh gi\u1ea5u th\u00f4i, nh\u01b0ng c\u1ee9 gi\u1eef trong l\u00f2ng m\u00e3i l\u1ea1i th\u1ea5y h\u01a1i kh\u00f3 ch\u1ecbu.\n\nHay l\u00e0... t\u1ee5i m\u00ecnh l\u00e0m b\u1ea1n th\u00e2n h\u01a1n m\u1ed9t ch\u00fat nha?',
        function() {
          setButtons([
            { label: '\u0110\u1ed3ng \u00fd \u0111i ti\u1ebfp', className: 'btn-primary', onClick: step2 },
            { label: 'Kh\u00f4ng th\u00e8m', className: 'btn-secondary', onClick: step1No }
          ]);
        }
      );
    }

    function step1No() {
      emoji.textContent = '\uD83E\uDD72';
      title.textContent = '\u01a0 k\u00eca...';
      btnGroup.innerHTML = '';
      typeWriter(
        'T\u1eeb ch\u1ed1i nhanh th\u1ebf \u00e0? T\u1edb chu\u1ea9n b\u1ecb t\u00e2m l\u00fd c\u1ea3 bu\u1ed5i t\u1ed1i m\u1edbi d\u00e1m g\u1eedi link n\u00e0y \u0111\u1ea5y...\nTh\u00f4i b\u1ea5m l\u1ea1i \u0111i m\u00e0!',
        function() {
          setButtons([
            { label: 'Th\u00f4i \u0111\u01b0\u1ee3c r\u1ed3i, \u0111i ti\u1ebfp', className: 'btn-primary', onClick: step2 }
          ]);
        }
      );
    }

    function step2() {
      stepBadge.textContent = 'Chuong 2/5';
      emoji.textContent = '\u2728';
      title.textContent = 'Noi that voi cau nha...';
      btnGroup.innerHTML = '';
      typeWriter(
        'M\u1ed7i l\u1ea7n th\u1ea5y tin nh\u1eafn c\u1ee7a c\u1eadu, t\u1ef1 nhi\u00ean t\u1edb l\u1ea1i c\u01b0\u1eddi m\u1ed9t m\u00ecnh.\nCh\u1eb3ng hi\u1ec3u sao n\u00f3i chuy\u1ec7n v\u1edbi ai c\u0169ng th\u1ea5y b\u00ecnh th\u01b0\u1eddng, ch\u1ec9 ri\u00eang v\u1edbi c\u1eadu l\u00e0 th\u1ea5y vui l\u1ea1.\n\nC\u1eadu c\u00f3 t\u1eebng ngh\u0129 t\u1ee5i m\u00ecnh s\u1ebd h\u1ee3p nhau h\u01a1n m\u1ee9c b\u1ea1n b\u00e8 kh\u00f4ng?',
        function() {
          setButtons([
            { label: 'C\u0169ng h\u1ee3p l\u1eafm', className: 'btn-primary', onClick: step3 },
            { label: '\u0110i ti\u1ebfp xem sao', className: 'btn-secondary', onClick: step3 }
          ]);
        }
      );
    }

    function step3() {
      stepBadge.textContent = 'Chuong 3/5';
      emoji.textContent = '\uD83C\uDF37';
      title.textContent = 'Them mot chut nua thoi...';
      btnGroup.innerHTML = '';
      typeWriter(
        'C\u00e0ng n\u00f3i chuy\u1ec7n t\u1edb c\u00e0ng nh\u1eadn ra m\u00ecnh kh\u00f4ng mu\u1ed1n ch\u1ec9 d\u1eebng l\u1ea1i \u1edf hai ch\u1eef "b\u1ea1n b\u00e8" \u0111\u00e2u.\nC\u1eadu c\u00f3 mu\u1ed1n nghe \u0111i\u1ec1u th\u1eadt l\u00f2ng nh\u1ea5t c\u1ee7a t\u1edb l\u00fac n\u00e0y kh\u00f4ng?',
        function() {
          setButtons([
            { label: '\u0110\u1ed3ng \u00fd nghe', className: 'btn-primary', onClick: step4 },
            { label: '\u0110i ti\u1ebfp', className: 'btn-secondary', onClick: step4 }
          ]);
        }
      );
    }

    function step4() {
      stepBadge.textContent = 'Chuong 4/5';
      emoji.textContent = '\uD83D\uDC96';
      title.textContent = 'Cau hoi quan trong nhat...';
      btnGroup.innerHTML = '';
      typeWriter(
        'T\u1edb th\u00edch c\u1eadu nhi\u1ec1u l\u1eafm r\u1ed3i.\nKh\u00f4ng v\u00f2ng vo n\u1eefa, t\u1edb h\u1ecfi th\u1eb3ng lu\u00f4n nha...\n\nC\u1eadu \u0111\u1ed3ng \u00fd l\u00e0m ng\u01b0\u1eddi y\u00eau t\u1edb nh\u00e9?',
        function() {
          setButtons([
            { label: '\u0110\u1ed3ng \u00fd', className: 'btn-primary', onClick: stepTrollYes },
            { label: '\u0110i ti\u1ebfp', className: 'btn-secondary', onClick: stepTrollNext }
          ]);
        }
      );
    }

    function stepTrollYes() {
      document.body.className = 'dark-mode';
      startHearts('\uD83E\uDD21');
      stepBadge.textContent = 'Chuong 5/5';
      emoji.textContent = '\uD83E\uDD21';
      title.textContent = 'HET PHIM ROI';
      typingText.innerHTML = '<div class="big-troll">M\u00e0y \u1ea3o v\u1eeba th\u00f4i</div>';
      setButtons([
        { label: 'Th\u1eed b\u1ea5m n\u00fat kia xem', className: 'btn-secondary', onClick: stepTrollNext },
        { label: 'Ch\u01a1i l\u1ea1i t\u1eeb \u0111\u1ea7u', className: 'btn-primary', onClick: step1 }
      ]);
    }

    function stepTrollNext() {
      document.body.className = 'clown-mode';
      startHearts('\uD83E\uDD23');
      stepBadge.textContent = 'Chuong 5/5';
      emoji.textContent = '\uD83E\uDD23';
      title.textContent = 'Tuong de an lam a?';
      typingText.innerHTML = '<div class="big-troll">\u0111i ti\u1ebfp l\u00e0m g\u00ec ? \u0111\u1eddi \u0111\u00e2u l\u1eafm c\u01a1 h\u1ed9i cho m\u00e0y l\u00e0 \u0111\u00f2i l\u1ef1a ch\u1ecdn \uD83E\uDD23</div>';
      setButtons([
        { label: 'Th\u1eed b\u1ea5m \u0110\u1ed3ng \u00fd xem', className: 'btn-secondary', onClick: stepTrollYes },
        { label: 'Ch\u01a1i l\u1ea1i t\u1eeb \u0111\u1ea7u', className: 'btn-primary', onClick: step1 }
      ]);
    }

    window.addEventListener('DOMContentLoaded', step1);
  </script>
</body>
</html>
