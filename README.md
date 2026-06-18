# danzaurbana<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>URBAN BEAT // Cultura, Ritmo y Asfalto</title>
    <style>
        /* --- DISEÑO DE SISTEMA (UX/UI TOKENS) --- */
        :root {
            --bg-color: #0d0d11;
            --surface-color: #16161f;
            --accent-neon: #00ff66; /* Verde Neón Eléctrico */
            --accent-purple: #7000ff; /* Púrpura Underground */
            --text-main: #ffffff;
            --text-muted: #8e8e9f;
            --border-brutal: 3px solid #00ff66;
            --font-display: 'Impact', 'Arial Black', sans-serif;
            --font-body: 'Segoe UI', Roboto, Helvetica, sans-serif;
        }

        /* --- RESET & ACCESIBILIDAD --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            font-family: var(--font-body);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* --- COMPONENTES GLOBALES --- */
        h1, h2, h3 {
            font-family: var(--font-display);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .badge {
            background-color: var(--accent-neon);
            color: var(--bg-color);
            padding: 4px 12px;
            font-family: var(--font-display);
            font-size: 0.9rem;
            display: inline-block;
            transform: skewX(-10deg);
        }

        /* --- REUTILIZACIÓN (UX SCANNABILITY) --- */
        section {
            padding: 80px 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-title {
            font-size: 3.5rem;
            line-height: 0.9;
            margin-bottom: 40px;
            color: var(--text-main);
            border-left: 8px solid var(--accent-purple);
            padding-left: 15px;
        }

        .section-title span {
            color: var(--accent-neon);
            display: block;
            font-size: 2rem;
        }

        /* --- HEADER & NAV --- */
        header {
            background-color: rgba(13, 13, 17, 0.95);
            position: sticky;
            top: 0;
            z-index: 100;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
        }

        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 5%;
            max-width: 1400px;
            margin: 0 auto;
        }

        .logo {
            font-size: 1.8rem;
            color: var(--text-main);
            text-decoration: none;
        }

        .logo span {
            color: var(--accent-neon);
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        nav a {
            color: var(--text-muted);
            text-decoration: none;
            font-family: var(--font-display);
            font-size: 1.1rem;
            transition: color 0.3s ease;
        }

        nav a:hover, nav a:focus {
            color: var(--accent-neon);
        }

        /* --- HERO SECTION (MICRO-INTERACCIÓN VISUAL) --- */
        #hero {
            min-height: 90vh;
            display: flex;
            align-items: center;
            position: relative;
            background: linear-gradient(135deg, rgba(112, 0, 255, 0.2) 0%, rgba(13, 13, 17, 1) 70%);
        }

        .hero-content {
            max-width: 800px;
            z-index: 2;
        }

        .hero-content h1 {
            font-size: 6rem;
            line-height: 0.85;
            margin: 20px 0;
            text-shadow: 4px 4px 0px var(--accent-purple);
        }

        .hero-content p {
            font-size: 1.2rem;
            color: var(--text-muted);
            margin-bottom: 40px;
            max-width: 600px;
        }

        .btn-brutal {
            display: inline-block;
            background-color: var(--accent-neon);
            color: var(--bg-color);
            padding: 15px 40px;
            font-family: var(--font-display);
            font-size: 1.3rem;
            text-decoration: none;
            text-transform: uppercase;
            border: 3px solid var(--bg-color);
            box-shadow: 5px 5px 0px var(--accent-purple);
            transition: all 0.2s ease;
        }

        .btn-brutal:hover {
            transform: translate(-3px, -3px);
            box-shadow: 8px 8px 0px var(--accent-purple);
        }

        /* --- ESTILOS (GRID SEMÁNTICO) --- */
        .styles-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .style-card {
            background-color: var(--surface-color);
            border: 1px solid rgba(255, 255, 255, 0.05);
            padding: 30px;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .style-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 4px;
            height: 100%;
            background-color: var(--accent-purple);
            transition: width 0.3s ease;
            z-index: 1;
        }

        .style-card:hover::before {
            width: 100%;
            opacity: 0.1;
        }

        .style-card:hover {
            transform: translateY(-5px);
            border-color: var(--accent-neon);
        }

        .style-card h3 {
            font-size: 2rem;
            margin: 15px 0 10px 0;
        }

        .style-card p {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        /* --- SECCIÓN TIMELINE / CULTURA --- */
        .culture-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }

        .culture-text p {
            margin-bottom: 20px;
            color: var(--text-muted);
        }

        .visual-placeholder {
            background: linear-gradient(45deg, var(--surface-color), #222230);
            height: 400px;
            border: var(--border-brutal);
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: var(--font-display);
            font-size: 2rem;
            color: rgba(255, 255, 255, 0.2);
            position: relative;
        }

        .visual-placeholder::after {
            content: '[ RAW ENERGY ]';
            position: absolute;
            bottom: 10px;
            right: 10px;
            font-size: 0.8rem;
            color: var(--accent-neon);
        }

        /* --- FOMULARIO MODERNO (UX / ACCESIBILIDAD) --- */
        .join-section {
            background-color: var(--surface-color);
            border-top: 4px solid var(--accent-neon);
            border-bottom: 4px solid var(--accent-neon);
        }

        .form-container {
            max-width: 600px;
            margin: 0 auto;
        }

        .form-group {
            margin-bottom: 25px;
            display: flex;
            flex-direction: column;
        }

        .form-group label {
            font-family: var(--font-display);
            text-transform: uppercase;
            margin-bottom: 8px;
            font-size: 0.9rem;
            color: var(--accent-neon);
            letter-spacing: 1px;
        }

        .form-group input, .form-group select {
            background-color: var(--bg-color);
            border: 2px solid rgba(255, 255, 255, 0.1);
            padding: 15px;
            color: var(--text-main);
            font-family: var(--font-body);
            font-size: 1rem;
            transition: all 0.3s ease;
        }

        .form-group input:focus, .form-group select:focus {
            outline: none;
            border-color: var(--accent-neon);
            box-shadow: 0 0 10px rgba(0, 255, 102, 0.2);
        }

        .btn-submit {
            width: 100%;
            background-color: var(--accent-purple);
            color: var(--text-main);
            border: none;
            padding: 15px;
            font-family: var(--font-display);
            font-size: 1.3rem;
            text-transform: uppercase;
            cursor: pointer;
            transition: background-color 0.3s ease;
        }

        .btn-submit:hover {
            background-color: #821aff;
            box-shadow: 0px 0px 15px rgba(112, 0, 255, 0.6);
        }

        /* --- FOOTER --- */
        footer {
            padding: 40px 5%;
            text-align: center;
            color: var(--text-muted);
            font-size: 0.9rem;
            border-top: 1px solid rgba(255, 255, 255, 0.05);
        }

        /* --- RESPONSIVE DESIGN (BREAKPOINTS CLAVE) --- */
        @media (max-width: 968px) {
            .hero-content h1 { font-size: 4rem; }
            .culture-container { grid-template-columns: 1fr; gap: 40px; }
            .section-title { font-size: 2.5rem; }
        }

        @media (max-width: 600px) {
            nav { display: none; } /* En producción aquí activarías un menú hamburguesa */
            .hero-content h1 { font-size: 3rem; }
            section { padding: 50px 5%; }
        }
    </style>
</head>
<body>

    <!-- NAV BAR -->
    <header>
        <div class="nav-container">
            <a href="#" class="logo">URBAN<span>BEAT</span></a>
            <nav>
                <ul>
                    <li><a href="#hero">Home</a></li>
                    <li><a href="#estilos">Estilos</a></li>
                    <li><a href="#cultura">Cultura</a></li>
                    <li><a href="#unirse">Drop In</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- HERO SECTION -->
    <section id="hero">
        <div class="hero-content">
            <span class="badge">TEMPORADA 2026 // LIVE</span>
            <h1>RHYTHM IS NOT OPTIONAL</h1>
            <p>La calle no pide permiso, exige movimiento. Explora los estilos, la técnica y la mentalidad detrás del movimiento cultural que transformó las aceras en los escenarios más grandes del mundo.</p>
            <a href="#estilos" class="btn-brutal">Ver los Estilos</a>
        </div>
    </section>

    <!-- SECCIÓN ESTILOS (CARDS / GRID COMPONENT) -->
    <section id="estilos">
        <h2 class="section-title"><span>01 / CORE</span>LOS ESTILOS</h2>
        
        <div class="styles-grid">
            <article class="style-card">
                <span class="badge">ORIGINAL</span>
                <h3>BREAKING</h3>
                <p>Nacido en el Bronx. Trabajo de piso (downrock), congelaciones estáticas (freezes) y giros de potencia (powermoves) cargados de gravedad cero y pura destreza física.</p>
            </article>

            <article class="style-card">
                <span class="badge">FUNK STYLES</span>
                <h3>POPPING</h3>
                <p>Técnica basada en la contracción muscular rápida y rítmica al compás de la música (pops/hits), combinada con ilusiones ópticas, robótica y fluidez líquida.</p>
            </article>

            <article class="style-card">
                <span class="badge">EXPRESIVO</span>
                <h3>KRUMP</h3>
                <p>Movimientos altamente energéticos, agresivos, rápidos y expresivos. Nacido en Los Ángeles como una vía de escape y una forma cruda de contar historias de vida.</p>
            </article>

            <article class="style-card">
                <span class="badge">NEW SCHOOL</span>
                <h3>HIP-HOP LIFESTYLE</h3>
                <p>El "Social Dance" de la era moderna. Se enfoca en el rebote (bounce), el flow y la interpretación de los beats pesados de la música rap actual.</p>
            </article>
        </div>
    </section>

    <!-- SECCIÓN CULTURA / DETALLE VISUAL -->
    <section id="cultura">
        <h2 class="section-title"><span>02 / KNOWLEDGE</span>MÁS QUE PASOS</h2>
        <div class="culture-container">
            <div class="culture-text">
                <h3>LA FILOSOFÍA DEL CYPHER</h3>
                <p>En la danza urbana, un "Cypher" es el círculo sagrado donde los bailarines improvisan (freestyle). No hay jerarquías, solo intercambio de energía, respeto y autoexpresión sin filtros.</p>
                <p>A diferencia de los escenarios tradicionales, aquí la experiencia de usuario (UX) es inmersiva y de 360 grados: el espectador forma parte activa del show a través del hype y el soporte al bailarín.</p>
            </div>
            <!-- Contenedor listo para colocar un video o imagen de alto impacto con CSS object-fit -->
            <div class="visual-placeholder">
                [ PLACEHOLDER: CYBERPUNK DANCE VIDEO ]
            </div>
        </div>
    </section>

    <!-- FORMULARIO DE CONVERSIÓN -->
    <section id="unirse" class="join-section">
        <div class="form-container">
            <h2 class="section-title" style="text-align: center; border: none; padding: 0;">JOIN THE CREW</h2>
            <p style="text-align: center; color: var(--text-muted); margin-bottom: 30px;">Regístrate para recibir workshops exclusivos, accesos a batallas locales y noticias del movimiento.</p>
            
            <form action="#" method="POST">
                <div class="form-group">
                    <label for="dancer-name">Aka / Nombre</label>
                    <input type="text" id="dancer-name" required placeholder="Ej. B-Girl Cipher">
                </div>

                <div class="form-group">
                    <label for="dancer-email">Email de Conexión</label>
                    <input type="email" id="dancer-email" required placeholder="tu-correo@domain.com">
                </div>

                <div class="form-group">
                    <label for="dancer-style">Tu Estilo de Enfoque</label>
                    <select id="dancer-style">
                        <option value="breaking">Breaking / B-boying</option>
                        <option value="popping">Popping & Illusions</option>
                        <option value="hiphop">Hip Hop Choreography</option>
                        <option value="freestyle">Solo Freestyle</option>
                    </select>
                </div>

                <button type="submit" class="btn-submit">Entrar al radar</button>
            </form>
        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        <p>&copy; 2026 URBAN BEAT CODE. Estructurado para el performance, diseñado para impactar.</p>
    </footer>

</body>
</html>
