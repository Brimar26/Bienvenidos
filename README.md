<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MateVidaDigital - Avatares Coloridos</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fredoka+One&family=Nunito:wght@800&display=swap');

        body, html { margin: 0; padding: 0; width: 100%; overflow-x: hidden; }

        .banner-container {
            position: relative;
            width: 100vw;
            height: 600px;
            background: linear-gradient(-45deg, #0ea5e9, #22c55e, #eab308, #f97316);
            background-size: 400% 400%;
            animation: gradientBG 12s ease infinite;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            font-family: 'Fredoka One', cursive;
            overflow: hidden;
        }

        @keyframes gradientBG {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        /* TÍTULOS CON ESTILO */
        .text-3d {
            font-size: clamp(3.5rem, 10vw, 7rem);
            color: #ffffff;
            z-index: 40;
            text-shadow: 0 10px 20px rgba(0,0,0,0.3), 0 0 20px rgba(255,255,255,0.2);
        }

        .subtitle {
            font-family: 'Nunito', sans-serif;
            font-size: clamp(1.5rem, 4vw, 2.5rem);
            color: #ffffff;
            background: rgba(0, 0, 0, 0.3);
            padding: 10px 40px;
            border-radius: 50px;
            backdrop-filter: blur(10px);
            z-index: 40;
            border: 2px solid #ffeb3b; /* Borde amarillo brillante */
        }

        /* AVATARES CON COLOR Y BRILLO */
        .avatar {
            position: absolute;
            font-size: clamp(5rem, 10vw, 8rem);
            z-index: 30;
            filter: drop-shadow(0 0 15px rgba(255,255,255,0.5));
            transition: transform 0.3s;
        }

        /* Animaciones personalizadas */
        @keyframes floatAvatar {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-25px) scale(1.1); }
        }

        @keyframes spinSlow {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        /* Posiciones y Colores */
        .niña { bottom: 5%; left: 8%; animation: floatAvatar 5s infinite ease-in-out; }
        .niño { bottom: 5%; right: 8%; animation: floatAvatar 6s infinite ease-in-out 1s; }
        .robot { top: 15%; left: 5%; animation: floatAvatar 4s infinite ease-in-out 0.5s; font-size: 6rem; }
        .cohete { top: 10%; right: 5%; animation: floatAvatar 7s infinite ease-in-out; font-size: 6rem; }

        /* SIGNOS MATEMÁTICOS (MÁS COLORIDOS) */
        .math-symbol {
            position: absolute;
            font-size: 5rem;
            z-index: 20;
            opacity: 0.9;
            filter: drop-shadow(0 0 10px rgba(255,255,255,0.8));
        }

        .s-suma { top: 20%; left: 30%; color: #ff0000; animation: spinSlow 10s linear infinite; }
        .s-resta { top: 20%; right: 30%; color: #00ffff; animation: spinSlow 12s linear infinite reverse; }
        .s-multi { bottom: 20%; left: 35%; color: #ff00ff; animation: spinSlow 8s linear infinite; }
        .s-div { bottom: 20%; right: 35%; color: #ffffff; animation: spinSlow 15s linear infinite; }

    </style>
</head>
<body>

    <div class="banner-container">
        
        <!-- Signos Matemáticos Fundamentales -->
        <div class="math-symbol s-suma">➕</div>
        <div class="math-symbol s-resta">➖</div>
        <div class="math-symbol s-multi">✖️</div>
        <div class="math-symbol s-div">➗</div>

        <!-- Avatares Coloridos y en Movimiento -->
        <div class="avatar robot">🤖</div>
        <div class="avatar cohete">🚀</div>
        <div class="avatar niña">👧🏽💻</div>
        <div class="avatar niño">👦🏻📱</div>

        <!-- Contenido Central -->
        <h1 class="text-3d">MateVidaDigital</h1>
        <h2 class="subtitle">¡Diversión en cada operación! 🎮</h2>

    </div>

</body>
</html>
