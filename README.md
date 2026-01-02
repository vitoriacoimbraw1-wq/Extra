<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Masterplan Financeiro 2026 | Gestão de Alto Padrão</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&family=Montserrat:wght@700;800&display=swap" rel="stylesheet">
    <style>
        /* Variáveis de Identidade Visual */
        :root {
            --bg-color: #FAFAFA;
            --primary-blue: #001F3F;
            --accent-gold: #D4AF37;
            --text-dark: #1A1A1A;
            --white: #FFFFFF;
            --transition: all 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-dark);
            line-height: 1.6;
            overflow-x: hidden;
        }

        h1, h2, h3 {
            font-family: 'Montserrat', sans-serif;
            color: var(--primary-blue);
        }

        /* Header */
        header {
            padding: 20px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: var(--white);
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
        }

        .logo {
            font-family: 'Montserrat', sans-serif;
            font-weight: 800;
            font-size: 1.5rem;
            color: var(--primary-blue);
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .btn-access {
            padding: 10px 25px;
            border: 1.5px solid var(--primary-blue);
            color: var(--primary-blue);
            text-decoration: none;
            font-weight: 600;
            font-size: 0.9rem;
            border-radius: 4px;
            transition: var(--transition);
        }

        .btn-access:hover {
            background: var(--primary-blue);
            color: var(--white);
        }

        /* Hero Section */
        .hero {
            padding: 100px 5% 80px;
            text-align: center;
            max-width: 900px;
            margin: 0 auto;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 20px;
            line-height: 1.1;
        }

        .hero p {
            font-size: 1.2rem;
            color: #555;
            margin-bottom: 40px;
            font-weight: 300;
        }

        .cta-main {
            padding: 18px 40px;
            background: var(--primary-blue);
            color: var(--white);
            text-decoration: none;
            font-weight: 700;
            border-radius: 4px;
            font-size: 1.1rem;
            transition: var(--transition);
            display: inline-block;
            box-shadow: 0 10px 20px rgba(0, 31, 63, 0.2);
        }

        .cta-main:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 30px rgba(0, 31, 63, 0.3);
        }

        /* A Jornada - Cards */
        .jornada {
            padding: 80px 5%;
            background: var(--white);
        }

        .section-title {
            text-align: center;
            margin-bottom: 50px;
            font-size: 2rem;
        }

        .grid-jornada {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .card {
            padding: 40px;
            border: 1px solid #EEE;
            border-radius: 8px;
            transition: var(--transition);
            position: relative;
            background: var(--white);
        }

        .card:hover {
            border-color: var(--accent-gold);
            transform: translateY(-10px);
        }

        .card h3 {
            margin-bottom: 15px;
            font-size: 1.4rem;
        }

        .card::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            width: 5px;
            height: 0;
            background: var(--accent-gold);
            transition: var(--transition);
        }

        .card:hover::before {
            height: 100%;
        }

        /* Mockup Dashboard */
        .tech-section {
            padding: 100px 5%;
            background: var(--bg-color);
            text-align: center;
        }

        .mockup-container {
            max-width: 1000px;
            margin: 50px auto;
            background: var(--white);
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 30px 60px rgba(0,0,0,0.1);
        }

        .dashboard-img {
            width: 100%;
            border-radius: 6px;
            filter: grayscale(20%);
        }

        /* Conversão Final */
        .conversion {
            padding: 100px 5%;
            text-align: center;
            background: var(--primary-blue);
            color: var(--white);
        }

        .conversion h2 {
            color: var(--white);
            font-size: 2.5rem;
            margin-bottom: 30px;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
        }

        .cta-final {
            padding: 18px 40px;
            background: var(--accent-gold);
            color: var(--primary-blue);
            text-decoration: none;
            font-weight: 700;
            border-radius: 4px;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            transition: var(--transition);
        }

        .cta-final:hover {
            background: #e5be4e;
            transform: scale(1.05);
        }

        /* Responsividade */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2.2rem; }
            .grid-jornada { grid-template-columns: 1fr; }
            .conversion h2 { font-size: 1.8rem; }
        }

        html {
            scroll-behavior: smooth;
        }
    </style>
</head>
<body>

    <header>
        <div class="logo">S1NC</div>
        <a href="#" class="btn-access">Acesso Cliente</a>
    </header>

    <section class="hero">
        <h1>Masterplan Financeiro 2026: <br><span style="color:var(--accent-gold)">Do Zero ao Legado</span></h1>
        <p>Profissionalize a gestão do seu patrimônio com uma visão panorâmica e estratégica. O controle total das suas finanças em um único dashboard institucional.</p>
        <a href="#dashboard" class="cta-main">Acessar Meu Dashboard Estratégico</a>
    </section>

    <section class="jornada">
        <h2 class="section-title">A Jornada do Patrimônio</h2>
        <div class="grid-jornada">
            <div class="card">
                <h3>Fundação</h3>
                <p>Gestão rigorosa de fluxo de caixa, clareza absoluta sobre gastos e a construção da sua base de segurança financeira.</p>
            </div>
            <div class="card">
                <h3>Expansão</h3>
                <p>Otimização inteligente de investimentos e alocação de ativos baseada em objetivos de curto, médio e longo prazo.</p>
            </div>
            <div class="card">
                <h3>Legado</h3>
                <p>Consolidação patrimonial robusta e planejamento sucessório para garantir a perpetuidade da sua independência.</p>
            </div>
        </div>
    </section>

    <section class="tech-section" id="dashboard">
        <h2 class="section-title">Tecnologia S1NC de Monitoramento</h2>
        <div class="mockup-container">
            <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=1200&q=80" alt="Dashboard Financeiro S1NC" class="dashboard-img">
        </div>
    </section>

    <section class="conversion">
        <h2>Sua independência financeira merece uma gestão de nível institucional.</h2>
        <a href="https://wa.me/seunumeroaqui" class="cta-final">
            <svg width="20" height="20" fill="currentColor" viewBox="0 0 16 16">
                <path d="M13.601 2.326A7.854 7.854 0 0 0 7.994 0C3.627 0 .068 3.558.064 7.926c0 1.399.366 2.76 1.057 3.965L0 16l4.204-1.102a7.933 7.933 0 0 0 3.79.965h.004c4.368 0 7.926-3.558 7.93-7.93A7.898 7.898 0 0 0 13.601 2.326zM7.994 14.521a6.573 6.573 0 0 1-3.356-.92l-.24-.144-2.494.654.666-2.433-.156-.251a6.56 6.56 0 0 1-1.007-3.505c0-3.626 2.957-6.584 6.591-6.584a6.56 6.56 0 0 1 4.66 1.931 6.557 6.557 0 0 1 1.928 4.66c-.004 3.639-2.961 6.592-6.592 6.592zm3.615-4.934c-.197-.099-1.17-.578-1.353-.646-.182-.065-.315-.099-.445.099-.133.197-.513.646-.627.775-.114.133-.232.148-.43.05-.197-.1-.836-.308-1.592-.985-.59-.525-.985-1.175-1.103-1.372-.114-.198-.011-.304.088-.403.087-.088.197-.232.296-.346.1-.114.133-.198.198-.33.065-.134.034-.248-.015-.347-.05-.099-.445-1.076-.612-1.47-.16-.389-.323-.335-.445-.34-.114-.007-.247-.007-.38-.007a.729.729 0 0 0-.529.247c-.182.198-.691.677-.691 1.654 0 .977.71 1.916.81 2.049.098.133 1.394 2.132 3.383 2.992.47.205.84.326 1.129.418.475.152.904.129 1.246.08.38-.058 1.171-.48 1.338-.943.164-.464.164-.86.114-.943-.049-.084-.182-.133-.38-.232z"/>
            </svg>
            Solicitar Diagnóstico Personalizado
        </a>
    </section>

    <footer style="padding: 30px; text-align: center; font-size: 0.8rem; color: #999;">
        © 2026 S1NC Capital | Gestão Estratégica de Patrimônio.
    </footer>

</body>
</html># Extra
