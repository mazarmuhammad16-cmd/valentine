# valentine[index.html](https://github.com/user-attachments/files/25047538/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Be My Valentine 💕</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      height: 100vh;
      font-family: 'Comic Sans MS', 'Arial Rounded MT Bold', sans-serif;
      background: linear-gradient(135deg, #ffd6e8, #fff);
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    .card {
      background: white;
      padding: 30px 25px 40px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(255, 105, 180, 0.25);
      text-align: center;
      max-width: 320px;
      width: 90%;
    }

    h1 {
      color: #ff4f9a;
      margin-bottom: 25px;
      font-size: 1.6rem;
    }

    .buttons {
      position: relative;
      height: 120px;
    }

    button {
      border: none;
      padding: 14px 26px;
      font-size: 1.1rem;
      border-radius: 30px;
      cursor: pointer;
      transition: transform 0.2s ease;
    }

    #yesBtn {
      background: #ff4f9a;
      color: white;
    }

    #yesBtn:hover {
      transform: scale(1.05);
    }

    #noBtn {
      position: absolute;
      background: #ffd6e8;
      color: #ff4f9a;
      left: 50%;
      top: 60px;
      transform: translateX(-50%);
    }

    .result {
      display: none;
      margin-top: 20px;
    }

    .result img {
      max-width: 100%;
      border-radius: 15px;
    }
  </style>
</head>
<body>

  <div class="card">
    <h1>Will you be my Valentine? 💘</h1>

    <div class="buttons">
      <button id="yesBtn">Yes 💖</button>
      <button id="noBtn">No 💔</button>
    </div>

    <div class="result" id="result">
      <img id="meme" alt="Good choice ❤️">
    </div>
  </div>

  <script>
    const noBtn = document.getElementById('noBtn');
    const yesBtn = document.getElementById('yesBtn');
    const result = document.getElementById('result');
    const meme = document.getElementById('meme');

    function moveNoButton() {
      const card = document.querySelector('.card');
      const maxX = card.offsetWidth - noBtn.offsetWidth;
      const maxY = card.offsetHeight - noBtn.offsetHeight - 40;

      const x = Math.random() * maxX;
      const y = Math.random() * maxY;

      noBtn.style.left = `${x}px`;
      noBtn.style.top = `${y}px`;
    }

    // Works for mouse AND touch (iPad-friendly)
    noBtn.addEventListener('mouseenter', moveNoButton);
    noBtn.addEventListener('touchstart', moveNoButton);

    yesBtn.addEventListener('click', () => {
      document.querySelector('.buttons').style.display = 'none';
      result.style.display = 'block';

      // Meme-style SVG image (offline-safe)
      const svg = `
        <svg xmlns='http://www.w3.org/2000/svg' width='400' height='300'>
          <rect width='100%' height='100%' fill='#ffd6e8'/>
          <text x='50%' y='45%' text-anchor='middle'
            font-size='36' font-family='Arial Rounded MT Bold'
            fill='#ff4f9a'>Good choice ❤️</text>
          <text x='50%' y='65%' text-anchor='middle'
            font-size='20' font-family='Arial'
            fill='#ff4f9a'>You’re stuck with me now 😘</text>
        </svg>
      `;
      meme.src = 'data:image/svg+xml;base64,' + btoa(svg);
    });
  </script>

</body>
</html>
