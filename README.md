<!DOCTYPE html><html lang="vi">
<head>
  <meta charset="UTF-8">
  <title>Chúc mừng sinh nhật Uyên</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      margin: 0;
      padding: 0;
      background: linear-gradient(to bottom right, #ffe6f0, #ffffff);
      font-family: 'Segoe UI', sans-serif;
      text-align: center;
      color: #d63384;
      overflow: hidden;
    }
    h1 {
      margin-top: 3rem;
      font-size: 2.5rem;
    }
    p {
      font-size: 1.2rem;
    }
    .hearts {
      position: absolute;
      width: 100%;
      height: 100%;
      overflow: hidden;
      top: 0;
      left: 0;
      z-index: -1;
    }
    .heart {
      position: absolute;
      width: 20px;
      height: 20px;
      background: red;
      transform: rotate(45deg);
      animation: float 10s infinite;
    }
    .heart::before,
    .heart::after {
      content: '';
      position: absolute;
      width: 20px;
      height: 20px;
      background: red;
      border-radius: 50%;
    }
    .heart::before {
      top: -10px;
      left: 0;
    }
    .heart::after {
      left: -10px;
      top: 0;
    }
    @keyframes float {
      0% {
        transform: translateY(100vh) rotate(45deg);
        opacity: 1;
      }
      100% {
        transform: translateY(-10vh) rotate(45deg);
        opacity: 0;
      }
    }
    audio {
      margin-top: 2rem;
    }
  </style>
</head>
<body>
  <div class="hearts" id="heart-container"></div>
  <h1>Chúc mừng sinh nhật Uyên! 🎉</h1>
  <p>Chúc Uyên luôn xinh đẹp, học giỏi, luôn tươi cười và mãi yêu tao nhé...<br><strong>Yêu Uyên ❤️</strong></p>
  <audio controls autoplay>
    <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
    Trình duyệt của bạn không hỗ trợ phát nhạc.
  </audio>  <script>
    const container = document.getElementById('heart-container');
    for (let i = 0; i < 40; i++) {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.style.left = Math.random() * 100 + 'vw';
      heart.style.animationDuration = (5 + Math.random() * 5) + 's';
      container.appendChild(heart);
    }
  </script></body>
</html>
