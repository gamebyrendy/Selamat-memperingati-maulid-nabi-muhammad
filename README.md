<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Maulid Nabi Muhammad SAW</title>
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(135deg, #00c6ff, #0072ff);
      color: white;
      text-align: center;
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      overflow: hidden;
    }

    h1 {
      font-size: 2.5rem;
      margin-bottom: 10px;
      animation: fadeInDown 2s ease;
    }

    p {
      font-size: 1.2rem;
      max-width: 600px;
      animation: fadeInUp 2s ease;
    }

    .watermark {
      position: fixed;
      bottom: 8px;
      right: 12px;
      font-size: 0.8rem;
      opacity: 0.5;
      color: white;
    }

    @keyframes fadeInDown {
      from { opacity: 0; transform: translateY(-50px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(50px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .stars {
      position: absolute;
      width: 100%;
      height: 100%;
      top: 0; left: 0;
      background: url('https://www.transparenttextures.com/patterns/stardust.png');
      opacity: 0.3;
      animation: twinkle 5s infinite alternate;
    }

    @keyframes twinkle {
      from { opacity: 0.2; }
      to { opacity: 0.5; }
    }
  </style>
</head>
<body>
  <div class="stars"></div>
  <h1>🌙 Selamat Memperingati Maulid Nabi Muhammad SAW 🌙</h1>
  <p>
    Semoga kita semua dapat meneladani akhlak mulia Rasulullah,  
    serta menjadi pribadi yang lebih baik, penuh kasih sayang,  
    dan bermanfaat bagi sesama. ✨
  </p>
  <div class="watermark">Rendy & Les Komputer</div>
</body>
</html>
