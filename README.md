<!DOCTYPE html>
<html>
<head>
    <title>Game Zone</title>
    <style>
        body{background:#080014;color:white;font-family:Arial;text-align:center}
        header{background:#120020;padding:20px}
        h1{color:#c000ff}
        nav a{color:white;margin:15px;text-decoration:none}
        .inicio{padding:50px;background:#18002b}
        button{background:#c000ff;color:white;padding:12px;border:0}
        .juegos{display:flex;justify-content:center;gap:15px}
        .juego{background:#190026;padding:20px;width:150px}
        .juego h2{color:#d000ff}
        .noticias{background:#120020;padding:25px;margin-top:20px}
        footer{padding:20px;color:#aaa}
    </style>
</head>
<body>
    <header>
        <h1>🎮 GAME ZONE</h1>
        <nav>
            <a href="#inicio">INICIO</a>
            <a href="#juegos">JUEGOS</a>
            <a href="#noticias">NOTICIAS</a>
            <a href="#contacto">CONTACTO</a>
        </nav>
    </header>
    <div class="inicio" id="inicio">
        <h2>BIENVENIDO A GAME ZONE</h2>
        <p>Tu sitio favorito sobre videojuegos.</p>
        <button>EXPLORAR</button>
    </div>
    <h2 id="juegos">🎮 JUEGOS DESTACADOS</h2>
    <div class="juegos">
        <div class="juego"><h2>God of War</h2><p>⭐ 4.8</p></div>
        <div class="juego"><h2>Elden Ring</h2><p>⭐ 4.7</p></div>
        <div class="juego"><h2>Spider-Man</h2><p>⭐ 4.8</p></div>
    </div>
    <div class="noticias" id="noticias">
        <h2>📰 ÚLTIMAS NOTICIAS</h2><p>Nuevos juegos y novedades gamer.</p>
    </div>
    <footer id="contacto">© 2026 Game Zone 🎮</footer>
</body>
</html>
