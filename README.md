# kayseri-tanitim
tanıtım sayfası
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kayseri — Anadolu'nun Kadim Mirası</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;900&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --bg-color: #0b0908;
            --bg-secondary: #120f0d;
            --card-bg: #181411;
            --card-hover: #211b17;
            --accent: #d97736;
            --accent-gold: #f0b265;
            --accent-glow: rgba(217, 119, 54, 0.25);
            --text-main: #f5f0eb;
            --text-muted: #a89f96;
            --border-subtle: rgba(240, 178, 101, 0.14);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--bg-color);
            background-image: 
                radial-gradient(circle at 15% 20%, rgba(217, 119, 54, 0.06) 0%, transparent 45%),
                radial-gradient(circle at 85% 60%, rgba(140, 59, 25, 0.07) 0%, transparent 50%);
            color: var(--text-main);
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow-x: hidden;
            min-height: 100vh;
        }

        /* =========================================
           1. AŞAMA: AÇILIŞ EKRANI
        ========================================= */
        #intro-screen {
            position: fixed;
            inset: 0;
            background: #000000;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            cursor: pointer;
            transition: transform 0.95s cubic-bezier(0.77, 0, 0.175, 1), opacity 0.85s ease;
        }

        #intro-screen.hidden {
            transform: translateY(-100%);
            opacity: 0;
            pointer-events: none;
        }

        .erciyes-bg {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 90vw;
            max-width: 1250px;
            height: auto;
            object-fit: contain;
            z-index: 1;
            mix-blend-mode: screen;
            opacity: 0.95;
            pointer-events: none;
            user-select: none;
            animation: mountainBreath 7s ease-in-out infinite;
        }

        @keyframes mountainBreath {
            0%, 100% { transform: translate(-50%, -50%) scale(1); }
            50% { transform: translate(-50%, -51%) scale(1.02); }
        }

        .kayseri-title {
            position: relative;
            z-index: 2;
            font-family: 'Cinzel', serif;
            font-size: clamp(4.5rem, 15vw, 13rem);
            font-weight: 900;
            letter-spacing: 0.15em;
            background: linear-gradient(135deg, #fff6eb 0%, #d97736 50%, #8c3b19 100%);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
            color: transparent;
            text-align: center;
            user-select: none;
            filter: drop-shadow(0 10px 25px rgba(0, 0, 0, 0.95));
            animation: titleFloat 4s ease-in-out infinite;
        }

        .tap-hint {
            position: relative;
            z-index: 2;
            margin-top: 20px;
            font-size: 0.95rem;
            letter-spacing: 0.25em;
            text-transform: uppercase;
            color: var(--text-muted);
            animation: pulseText 2s infinite;
        }

        @keyframes titleFloat {
            0%, 100% { transform: translateY(0px) scale(1); }
            50% { transform: translateY(-12px) scale(1.02); }
        }

        @keyframes pulseText {
            0%, 100% { opacity: 0.4; }
            50% { opacity: 1; }
        }

        /* =========================================
           2. AŞAMA: ANA PORTAL & ÜST MENÜ
        ========================================= */
        #main-content {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.9s ease 0.25s;
        }

        #main-content.visible {
            opacity: 1;
            transform: translateY(0);
        }

        .top-nav {
            position: sticky;
            top: 0;
            z-index: 150;
            background: rgba(11, 9, 8, 0.85);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
            border-bottom: 1px solid var(--border-subtle);
            padding: 14px 24px;
        }

        .nav-container {
            max-width: 1280px;
            margin: 0 auto;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 16px;
            flex-wrap: wrap;
        }

        .nav-brand {
            font-family: 'Cinzel', serif;
            font-weight: 900;
            font-size: 1.35rem;
            letter-spacing: 0.14em;
            background: linear-gradient(135deg, #fff6eb, #d97736);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-decoration: none;
            cursor: pointer;
        }

        .nav-links {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-muted);
            font-size: 0.84rem;
            font-weight: 500;
            padding: 7px 13px;
            border-radius: 999px;
            border: 1px solid transparent;
            transition: all 0.3s ease;
        }

        .nav-links a:hover,
        .nav-links a.active {
            color: #fff;
            background: rgba(217, 119, 54, 0.16);
            border-color: rgba(217, 119, 54, 0.45);
            box-shadow: 0 0 15px rgba(217, 119, 54, 0.15);
        }

        .portal-wrapper {
            max-width: 1220px;
            margin: 0 auto;
            padding: 40px 24px 100px;
        }

        /* Üst Karşılama Afişi */
        .hero-banner {
            text-align: center;
            padding: 55px 28px;
            margin-bottom: 70px;
            border-radius: 28px;
            background: linear-gradient(145deg, rgba(24, 20, 17, 0.95), rgba(14, 11, 9, 0.98));
            border: 1px solid var(--border-subtle);
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.6), inset 0 1px 0 rgba(255, 255, 255, 0.06);
            position: relative;
            overflow: hidden;
        }

        .hero-banner::before {
            content: "";
            position: absolute;
            top: -50%;
            left: 50%;
            transform: translateX(-50%);
            width: 600px;
            height: 300px;
            background: radial-gradient(circle, rgba(217, 119, 54, 0.18), transparent 70%);
            pointer-events: none;
        }

        .hero-badge {
            display: inline-block;
            padding: 6px 18px;
            border-radius: 999px;
            background: rgba(217, 119, 54, 0.14);
            border: 1px solid rgba(217, 119, 54, 0.4);
            color: var(--accent-gold);
            font-size: 0.78rem;
            letter-spacing: 0.2em;
            text-transform: uppercase;
            margin-bottom: 18px;
        }

        .hero-banner h1 {
            font-family: 'Cinzel', serif;
            font-size: clamp(2rem, 5vw, 3.4rem);
            background: linear-gradient(135deg, #fff8f0 0%, #f0b265 55%, #d97736 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 16px;
        }

        .hero-banner p {
            max-width: 720px;
            margin: 0 auto 30px;
            color: var(--text-muted);
            font-size: 1.05rem;
            line-height: 1.75;
            font-weight: 300;
        }

        .quick-index {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
            gap: 12px;
            max-width: 980px;
            margin: 0 auto;
        }

        .quick-pill {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 12px 16px;
            border-radius: 14px;
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.07);
            color: var(--text-main);
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
            transition: all 0.3s ease;
        }

        .quick-pill span.num {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 24px;
            height: 24px;
            border-radius: 50%;
            background: rgba(217, 119, 54, 0.2);
            color: var(--accent-gold);
            font-size: 0.75rem;
            font-weight: 700;
        }

        .quick-pill:hover {
            transform: translateY(-3px);
            background: rgba(217, 119, 54, 0.14);
            border-color: var(--accent);
        }

        /* =========================================
           BÖLÜM (SECTION) GENEL TASARIMI
        ========================================= */
        .portal-section {
            padding: 70px 0 40px;
            scroll-margin-top: 75px;
        }

        .section-header {
            text-align: center;
            margin-bottom: 44px;
        }

        .section-tag {
            display: inline-block;
            font-size: 0.78rem;
            letter-spacing: 0.22em;
            text-transform: uppercase;
            color: var(--accent-gold);
            margin-bottom: 8px;
        }

        .section-header h2 {
            font-family: 'Cinzel', serif;
            font-size: clamp(1.8rem, 3.5vw, 2.5rem);
            color: var(--text-main);
            margin-bottom: 12px;
        }

        .ornament-divider {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            margin: 14px auto 16px;
        }

        .ornament-divider::before,
        .ornament-divider::after {
            content: "";
            height: 1px;
            width: 70px;
            background: linear-gradient(90deg, transparent, var(--accent), transparent);
        }

        .ornament-diamond {
            width: 8px;
            height: 8px;
            background: var(--accent-gold);
            transform: rotate(45deg);
            box-shadow: 0 0 10px var(--accent);
        }

        .section-subtitle {
            color: var(--text-muted);
            max-width: 650px;
            margin: 0 auto;
            font-size: 0.98rem;
            line-height: 1.65;
            font-weight: 300;
        }

        /* Bilgi Kartları Grid */
        .info-grid-3 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
            gap: 24px;
        }

        .info-grid-2 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
            gap: 26px;
        }

        .ornate-card {
            background: linear-gradient(160deg, var(--card-bg) 0%, #13100d 100%);
            border: 1px solid var(--border-subtle);
            border-radius: 20px;
            padding: 28px;
            position: relative;
            cursor: pointer;
            transition: transform 0.35s ease, border-color 0.35s ease, box-shadow 0.35s ease;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .ornate-card:hover {
            transform: translateY(-6px);
            border-color: rgba(217, 119, 54, 0.55);
            box-shadow: 0 18px 36px rgba(0, 0, 0, 0.45), 0 0 25px rgba(217, 119, 54, 0.12);
        }

        .card-icon {
            width: 46px;
            height: 46px;
            border-radius: 12px;
            background: rgba(217, 119, 54, 0.14);
            border: 1px solid rgba(217, 119, 54, 0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.35rem;
            margin-bottom: 18px;
        }

        .ornate-card h3 {
            font-family: 'Cinzel', serif;
            font-size: 1.25rem;
            color: var(--accent-gold);
            margin-bottom: 10px;
        }

        .ornate-card p {
            color: var(--text-muted);
            font-size: 0.95rem;
            line-height: 1.7;
            font-weight: 300;
        }

        .card-more-hint {
            margin-top: 16px;
            font-size: 0.8rem;
            color: var(--accent-gold);
            opacity: 0.85;
            font-weight: 500;
            transition: transform 0.3s ease, opacity 0.3s ease;
        }

        .ornate-card:hover .card-more-hint,
        .timeline-item:hover .card-more-hint {
            opacity: 1;
            transform: translateX(4px);
        }

        /* =========================================
           4. BÖLÜM: GEZİLECEK YERLER FOTOĞRAFLI KARTLAR
        ========================================= */
        .place-card {
            background: linear-gradient(160deg, var(--card-bg) 0%, #13100d 100%);
            border: 1px solid var(--border-subtle);
            border-radius: 20px;
            overflow: hidden;
            cursor: pointer;
            transition: transform 0.35s ease, border-color 0.35s ease, box-shadow 0.35s ease;
            display: flex;
            flex-direction: column;
        }

        .place-card:hover {
            transform: translateY(-8px);
            border-color: rgba(217, 119, 54, 0.5);
            box-shadow: 0 18px 36px rgba(0, 0, 0, 0.5), 0 0 25px rgba(217, 119, 54, 0.12);
        }

        .place-img-box {
            width: 100%;
            height: 220px;
            overflow: hidden;
            background-color: #241b15;
            position: relative;
        }

        .place-img-box img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.65s ease;
        }

        .place-card:hover .place-img-box img {
            transform: scale(1.1);
        }

        .place-card-content {
            padding: 24px 26px 28px;
            flex: 1;
        }

        .place-card-content h3 {
            font-family: 'Cinzel', serif;
            font-size: 1.25rem;
            color: var(--accent-gold);
            margin-bottom: 10px;
        }

        .place-card-content p {
            color: var(--text-muted);
            font-size: 0.95rem;
            line-height: 1.7;
            font-weight: 300;
        }

        /* İstatistik Şeridi (Şehri Tanı) */
        .stats-bar {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 18px;
            margin-top: 28px;
        }

        .stat-box {
            background: rgba(217, 119, 54, 0.06);
            border: 1px solid var(--border-subtle);
            border-radius: 16px;
            padding: 22px 18px;
            text-align: center;
        }

        .stat-box .stat-val {
            font-family: 'Cinzel', serif;
            font-size: 1.7rem;
            font-weight: 700;
            color: var(--accent-gold);
            margin-bottom: 4px;
        }

        .stat-box .stat-label {
            font-size: 0.85rem;
            color: var(--text-muted);
        }

        /* Tarihçe Zaman Çizelgesi */
        .timeline {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 22px;
        }

        .timeline-item {
            background: var(--card-bg);
            border-left: 3px solid var(--accent);
            border-top: 1px solid var(--border-subtle);
            border-right: 1px solid var(--border-subtle);
            border-bottom: 1px solid var(--border-subtle);
            border-radius: 0 18px 18px 0;
            padding: 24px;
            cursor: pointer;
            transition: transform 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .timeline-item:hover {
            transform: translateX(6px);
            border-color: rgba(217, 119, 54, 0.5);
            box-shadow: 0 14px 30px rgba(0, 0, 0, 0.45);
        }

        .era-badge {
            display: inline-block;
            font-size: 0.78rem;
            font-weight: 600;
            color: var(--accent);
            letter-spacing: 0.1em;
            margin-bottom: 8px;
            text-transform: uppercase;
        }

        .timeline-item h4 {
            font-family: 'Cinzel', serif;
            font-size: 1.15rem;
            color: var(--text-main);
            margin-bottom: 8px;
        }

        .timeline-item p {
            color: var(--text-muted);
            font-size: 0.92rem;
            line-height: 1.65;
        }

        /* =========================================
           6. BÖLÜM: YÖRESEL LEZZETLER
        ========================================= */
        .food-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 32px;
        }

        .food-card {
            background: var(--card-bg);
            border-radius: 18px;
            overflow: hidden;
            border: 1px solid var(--border-subtle);
            cursor: pointer;
            transition: transform 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94), box-shadow 0.4s ease, border-color 0.4s ease;
        }

        .food-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(217, 119, 54, 0.18);
            border-color: rgba(217, 119, 54, 0.55);
        }

        .img-wrapper {
            width: 100%;
            height: 240px;
            overflow: hidden;
            background-color: #241b15;
            position: relative;
        }

        .food-card img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.7s ease;
            animation: slowZoom 12s infinite alternate ease-in-out;
        }

        @keyframes slowZoom {
            0% { transform: scale(1); }
            100% { transform: scale(1.08); }
        }

        .food-card:hover img {
            transform: scale(1.15) !important;
        }

        .food-card-body {
            padding: 20px;
            text-align: center;
        }

        .food-title {
            font-family: 'Cinzel', serif;
            font-size: 1.25rem;
            font-weight: 700;
            letter-spacing: 0.04em;
            color: var(--text-main);
            margin-bottom: 6px;
        }

        .food-hint {
            font-size: 0.8rem;
            color: var(--accent-gold);
            opacity: 0.85;
        }

        /* =========================================
           8. BÖLÜM: GALERİ VİTRİNİ
        ========================================= */
        .gallery-masonry {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 20px;
        }

        .gallery-item {
            position: relative;
            height: 230px;
            border-radius: 16px;
            overflow: hidden;
            border: 1px solid var(--border-subtle);
            cursor: pointer;
            background: #1c1612;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.6s ease;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        .gallery-caption {
            position: absolute;
            inset: auto 0 0 0;
            padding: 28px 16px 14px;
            background: linear-gradient(to top, rgba(0,0,0,0.88), transparent);
            color: #fff;
            font-size: 0.92rem;
            font-weight: 500;
        }

        /* =========================================
           DETAY MODALI (METİN, YEMEK, YER & GALERİ)
        ========================================= */
        .modal-overlay {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.88);
            backdrop-filter: blur(10px);
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            z-index: 500;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.4s ease;
        }

        .modal-overlay.active {
            opacity: 1;
            pointer-events: all;
        }

        .modal-box {
            background: var(--card-bg);
            max-width: 760px;
            width: 100%;
            border-radius: 22px;
            border: 1px solid rgba(217, 119, 54, 0.4);
            padding: 34px;
            position: relative;
            transform: scale(0.85) translateY(25px);
            transition: transform 0.45s cubic-bezier(0.34, 1.56, 0.64, 1);
            max-height: 90vh;
            overflow-y: auto;
        }

        .modal-overlay.active .modal-box {
            transform: scale(1) translateY(0);
        }

        .close-btn {
            position: absolute;
            top: 20px;
            right: 24px;
            background: rgba(255, 255, 255, 0.1);
            border: none;
            color: var(--text-main);
            width: 38px;
            height: 38px;
            border-radius: 50%;
            font-size: 1.3rem;
            cursor: pointer;
            transition: background 0.3s, transform 0.3s;
        }

        .close-btn:hover {
            background: var(--accent);
            transform: rotate(90deg);
        }

        .modal-subtitle-tag {
            display: inline-block;
            font-size: 0.78rem;
            letter-spacing: 0.16em;
            text-transform: uppercase;
            color: var(--accent);
            margin-bottom: 6px;
        }

        .modal-box h3 {
            font-family: 'Cinzel', serif;
            font-size: 1.9rem;
            color: var(--accent-gold);
            margin-bottom: 16px;
            padding-right: 32px;
        }

        .modal-box p {
            color: var(--text-muted);
            line-height: 1.8;
            font-size: 1.03rem;
            margin-bottom: 18px;
            font-weight: 300;
        }

        .modal-highlights {
            list-style: none;
            margin-top: 14px;
            padding-top: 16px;
            border-top: 1px solid var(--border-subtle);
            display: grid;
            gap: 10px;
        }

        .modal-highlights li {
            position: relative;
            padding-left: 20px;
            color: var(--text-main);
            font-size: 0.95rem;
            line-height: 1.6;
        }

        .modal-highlights li::before {
            content: "◆";
            position: absolute;
            left: 0;
            color: var(--accent);
            font-size: 0.75rem;
            top: 3px;
        }

        .detail-gallery {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 16px;
            margin-top: 20px;
        }

        .detail-gallery.single-view {
            grid-template-columns: 1fr;
        }

        .detail-gallery img {
            width: 100%;
            height: 230px;
            object-fit: cover;
            border-radius: 14px;
            background-color: #241b15;
            opacity: 0;
            transform: scale(0.92);
            transition: transform 0.4s ease, opacity 0.5s ease;
        }

        .detail-gallery.single-view img {
            height: 420px;
        }

        .modal-overlay.active .detail-gallery img {
            opacity: 1;
            transform: scale(1);
        }

        .modal-overlay.active .detail-gallery img:nth-child(2) {
            transition-delay: 0.15s;
        }

        footer {
            text-align: center;
            padding: 36px 20px;
            border-top: 1px solid var(--border-subtle);
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        @media (max-width: 768px) {
            .detail-gallery {
                grid-template-columns: 1fr;
            }
            .nav-container {
                justify-content: center;
            }
            .nav-links {
                justify-content: center;
            }
        }
    </style>
</head>
<body>

    <!-- 1. AŞAMA: AÇILIŞ EKRANI -->
    <div id="intro-screen">
        <img 
            id="erciyes-img" 
            src="file:///C:/Users/Sümeyra Deniz/Downloads/Gemini_Generated_Image_sle5f0sle5f0sle5.jpg" 
            alt="Erciyes Dağı" 
            class="erciyes-bg"
        >
        <h1 class="kayseri-title">KAYSERİ</h1>
        <p class="tap-hint">Keşfetmek için ekrana dokunun</p>
    </div>

    <!-- 2. AŞAMA: ANA PORTAL -->
    <div id="main-content">
        
        <!-- Sabit Üst Menü -->
        <nav class="top-nav">
            <div class="nav-container">
                <a class="nav-brand" id="back-to-intro" title="Açılış ekranına dön">KAYSERİ</a>
                <ul class="nav-links">
                    <li><a href="#sehri-tani">1. Şehri Tanı</a></li>
                    <li><a href="#tarihce">2. Tarihçe</a></li>
                    <li><a href="#cografya">3. Coğrafya ve İklim</a></li>
                    <li><a href="#gezilecek-yerler">4. Gezilecek Yerler</a></li>
                    <li><a href="#kultur">5. Kültür ve Gelenekler</a></li>
                    <li><a href="#yoresel-lezzetler">6. Yöresel Lezzetler</a></li>
                    <li><a href="#ekonomi">7. Ekonomi</a></li>
                    <li><a href="#galeri">8. Galeri</a></li>
                </ul>
            </div>
        </nav>

        <div class="portal-wrapper">

            <!-- Üst Karşılama Alanı -->
            <div class="hero-banner">
                <span class="hero-badge">Erciyes'in Eteğinde 6000 Yıllık Medeniyet</span>
                <h1>Kayseri Şehir Rehberi</h1>
                <p>Kültepe'den Selçuklu külliyelerine, Erciyes'in karlı zirvelerinden asırlık gastronomi mirasına kadar İç Anadolu'nun kalbi Kayseri'yi tüm yönleriyle keşfedin.</p>
                
                <div class="quick-index">
                    <a href="#sehri-tani" class="quick-pill"><span class="num">1</span> Şehri Tanı</a>
                    <a href="#tarihce" class="quick-pill"><span class="num">2</span> Tarihçe</a>
                    <a href="#cografya" class="quick-pill"><span class="num">3</span> Coğrafya ve İklim</a>
                    <a href="#gezilecek-yerler" class="quick-pill"><span class="num">4</span> Gezilecek Yerler</a>
                    <a href="#kultur" class="quick-pill"><span class="num">5</span> Kültür ve Gelenekler</a>
                    <a href="#yoresel-lezzetler" class="quick-pill"><span class="num">6</span> Yöresel Lezzetler</a>
                    <a href="#ekonomi" class="quick-pill"><span class="num">7</span> Ekonomi</a>
                    <a href="#galeri" class="quick-pill"><span class="num">8</span> Galeri</a>
                </div>
            </div>

            <!-- 1. ŞEHRİ TANI -->
            <section id="sehri-tani" class="portal-section">
                <div class="section-header">
                    <span class="section-tag">Bölüm 01</span>
                    <h2>Şehri Tanı</h2>
                    <div class="ornament-divider"><span class="ornament-diamond"></span></div>
                    <p class="section-subtitle">İç Anadolu Bölgesi'nin Orta Kızılırmak bölümünde yer alan Kayseri; tarihi ticaret yollarının kesişim noktası, sanayi gücü ve köklü kültürüyle Türkiye'nin önde gelen büyükşehirlerinden biridir.</p>
                </div>

                <div class="info-grid-3">
                    <div class="ornate-card" data-detail="medeniyetler">
                        <div>
                            <div class="card-icon">🏛️</div>
                            <h3>Medeniyetler Kavşağı</h3>
                            <p>Asur Ticaret Kolonileri'nden Hititlere, Roma ve Bizans'tan Danişmentliler, Selçuklu ve Osmanlı'ya kadar pek çok uygarlığa başkentlik ve merkezlik yapmıştır.</p>
                        </div>
                        <div class="card-more-hint">Detaylı bilgi için tıklayın →</div>
                    </div>
                    <div class="ornate-card" data-detail="erciyes-golgesi">
                        <div>
                            <div class="card-icon">⛰️</div>
                            <h3>Erciyes'in Gölgesinde</h3>
                            <p>3.917 metre yüksekliğiyle İç Anadolu'nun zirvesi olan Erciyes Dağı, şehrin hem silüetini hem iklimini hem de kış turizmi kimliğini şekillendirir.</p>
                        </div>
                        <div class="card-more-hint">Detaylı bilgi için tıklayın →</div>
                    </div>
                    <div class="ornate-card" data-detail="bilim-vakif">
                        <div>
                            <div class="card-icon">🎓</div>
                            <h3>Bilim ve Vakıf Şehri</h3>
                            <p>Dünyanın ilk tıp fakültelerinden Gevher Nesibe Şifahanesi'ne ev sahipliği yapan şehir, günümüzde de üniversiteleri ve hayırseverlik geleneğiyle öne çıkar.</p>
                        </div>
                        <div class="card-more-hint">Detaylı bilgi için tıklayın →</div>
                    </div>
                </div>

                <div class="stats-bar">
                    <div class="stat-box">
                        <div class="stat-val">38</div>
                        <div class="stat-label">İl Plaka Kodu</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-val">3.917 m</div>
                        <div class="stat-label">Erciyes Zirvesi</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-val">16</div>
                        <div class="stat-label">İlçe Sayısı</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-val">6.000+ Yıl</div>
                        <div class="stat-label">Kesintisiz Yerleşim</div>
                    </div>
                </div>
            </section>

            <!-- 2. TARİHÇE -->
            <section id="tarihce" class="portal-section">
                <div class="section-header">
                    <span class="section-tag">Bölüm 02</span>
                    <h2>Tarihçe</h2>
                    <div class="ornament-divider"><span class="ornament-diamond"></span></div>
                    <p class="section-subtitle">Anadolu'da yazılı tarihin başladığı Kültepe Kaniş-Karum'dan Cumhuriyet dönemine uzanan binlerce yıllık görkemli geçmiş.</p>
                </div>

                <div class="timeline">
                    <div class="timeline-item" data-detail="tarih-kultepe">
                        <div>
                            <span class="era-badge">M.Ö. 2000 — Kültepe</span>
                            <h4>Anadolu'da Yazının Başlangıcı</h4>
                            <p>Asurlu tüccarların kurduğu Kaniş-Karum ticaret merkeziyle Anadolu'nun ilk yazılı kil tabletleri burada ortaya çıkmıştır.</p>
                        </div>
                        <div class="card-more-hint">Dönem detaylarını oku →</div>
                    </div>
                    <div class="timeline-item" data-detail="tarih-roma">
                        <div>
                            <span class="era-badge">Antik Çağ — Mazaka & Caesarea</span>
                            <h4>Kapadokya Krallığı ve Roma</h4>
                            <p>Eski adı Mazaka olan şehir, Roma İmparatoru Tiberius döneminde "Caesarea" adını almış ve günümüzdeki Kayseri ismine dönüşmüştür.</p>
                        </div>
                        <div class="card-more-hint">Dönem detaylarını oku →</div>
                    </div>
                    <div class="timeline-item" data-detail="tarih-selcuklu">
                        <div>
                            <span class="era-badge">1071 Sonrası — Selçuklu Dönemi</span>
                            <h4>İkinci Başkent ve Altın Çağ</h4>
                            <p>Anadolu Selçuklu Devleti'nin ikinci başkenti olan Kayseri; Hunat Hatun Külliyesi, Sahabiye Medresesi ve Ulu Cami gibi şaheserlerle donatılmıştır.</p>
                        </div>
                        <div class="card-more-hint">Dönem detaylarını oku →</div>
                    </div>
                    <div class="timeline-item" data-detail="tarih-osmanli">
                        <div>
                            <span class="era-badge">Osmanlı & Cumhuriyet</span>
                            <h4>Mimar Sinan'ın Memleketi</h4>
                            <p>Büyük usta Mimar Sinan'ın doğduğu Ağırnas toprakları, Cumhuriyet'in ilk yıllarında ise Türkiye'nin ilk uçak ve dokuma fabrikalarına ev sahipliği yapmıştır.</p>
                        </div>
                        <div class="card-more-hint">Dönem detaylarını oku →</div>
                    </div>
                </div>
            </section>

            <!-- 3. COĞRAFYA VE İKLİM -->
            <section id="cografya" class="portal-section">
                <div class="section-header">
                    <span class="section-tag">Bölüm 03</span>
                    <h2>Coğrafya ve İklim</h2>
                    <div class="ornament-divider"><span class="ornament-diamond"></span></div>
                    <p class="section-subtitle">Volkanik dağlar, yüksek platolar, verimli ovalar ve dört mevsimin belirgin yaşandığı karasal iklim yapısı.</p>
                </div>

                <div class="info-grid-2">
                    <div class="ornate-card" data-detail="cografya-yeryuzu">
                        <div>
                            <div class="card-icon">🗺️</div>
                            <h3>Yeryüzü Şekilleri ve Su Kaynakları</h3>
                            <p>Orta Kızılırmak havzasında yer alan il toprakları; Erciyes Dağı'nın volkanik kütlesi, Develi Ovası, Kızılırmak ve Zamantı Irmağı vadileriyle şekillenir. Sultan Sazlığı ise yüzlerce kuş türüne ev sahipliği yapan eşsiz bir sulak alandır.</p>
                        </div>
                        <div class="card-more-hint">Detaylı bilgi için tıklayın →</div>
                    </div>
                    <div class="ornate-card" data-detail="cografya-iklim">
                        <div>
                            <div class="card-icon">❄️</div>
                            <h3>Karasal İklim ve Erciyes Rüzgarı</h3>
                            <p>Yazları sıcak ve kurak, kışları soğuk ve kar yağışlı tipik İç Anadolu karasal iklimi hakimdir. Gece-gündüz sıcaklık farkı ve Erciyes'ten esen serin rüzgar, pastırma kurutma geleneğine doğal ortam sağlar.</p>
                        </div>
                        <div class="card-more-hint">Detaylı bilgi için tıklayın →</div>
                    </div>
                </div>
            </section>

            <!-- 4. GEZİLECEK YERLER (FOTOĞRAFLI VE EMOJİSİZ) -->
            <section id="gezilecek-yerler" class="portal-section">
                <div class="section-header">
                    <span class="section-tag">Bölüm 04</span>
                    <h2>Gezilecek Yerler</h2>
                    <div class="ornament-divider"><span class="ornament-diamond"></span></div>
                    <p class="section-subtitle">Doğal güzelliklerden tarihi külliyelere, yeraltı şehirlerinden şelalelere uzanan keşif rotaları.</p>
                </div>

                <div class="info-grid-3" id="places-grid"></div>
            </section>

            <!-- 5. KÜLTÜR VE GELENEKLER -->
            <section id="kultur" class="portal-section">
                <div class="section-header">
                    <span class="section-tag">Bölüm 05</span>
                    <h2>Kültür ve Gelenekler</h2>
                    <div class="ornament-divider"><span class="ornament-diamond"></span></div>
                    <p class="section-subtitle">Ahilik ahlakından el sanatlarına, misafirperverlikten yöresel zanaatlara uzanan köklü yaşam kültürü.</p>
                </div>

                <div class="info-grid-3">
                    <div class="ornate-card" data-detail="kultur-ahilik">
                        <div>
                            <div class="card-icon">🤝</div>
                            <h3>Ahilik ve Ticaret Ahlakı</h3>
                            <p>Asırlardır süregelen çarşı kültürü, dürüst esnaflık ve "önce siftah, sonra komşu" anlayışı Kayseri sosyal yaşamının temel taşını oluşturur.</p>
                        </div>
                        <div class="card-more-hint">Detaylı bilgi için tıklayın →</div>
                    </div>
                    <div class="ornate-card" data-detail="kultur-bunyan">
                        <div>
                            <div class="card-icon">🧶</div>
                            <h3>Bünyan Halısı ve El Sanatları</h3>
                            <p>İnce düğüm sıklığı ve kök boya desenleriyle dünyaca ünlü Bünyan halıları ile Soğanlı bez bebekleri geleneksel el emeğinin en zarif örnekleridir.</p>
                        </div>
                        <div class="card-more-hint">Detaylı bilgi için tıklayın →</div>
                    </div>
                    <div class="ornate-card" data-detail="kultur-ikram">
                        <div>
                            <div class="card-icon">☕</div>
                            <h3>İkram ve Sofra Kültürü</h3>
                            <p>Kayseri'de misafire gösterilen özen sofrada başlar; incecik bükülen mantılar, kat kat yağlamalar ve pekmezli nevzineler imece usulüyle hazırlanır.</p>
                        </div>
                        <div class="card-more-hint">Detaylı bilgi için tıklayın →</div>
                    </div>
                </div>
            </section>

            <!-- 6. YÖRESEL LEZZETLER -->
            <section id="yoresel-lezzetler" class="portal-section">
                <div class="section-header">
                    <span class="section-tag">Bölüm 06</span>
                    <h2>Yöresel Lezzetler</h2>
                    <div class="ornament-divider"><span class="ornament-diamond"></span></div>
                    <p class="section-subtitle">Anadolu'nun gastronomi mirası Kayseri mutfağının eşsiz tatları. Detaylarını ve diğer fotoğraflarını görmek için yemek kartlarının üzerine tıklayın.</p>
                </div>

                <div class="food-grid" id="food-grid"></div>
            </section>

            <!-- 7. EKONOMİ -->
            <section id="ekonomi" class="portal-section">
                <div class="section-header">
                    <span class="section-tag">Bölüm 07</span>
                    <h2>Ekonomi</h2>
                    <div class="ornament-divider"><span class="ornament-diamond"></span></div>
                    <p class="section-subtitle">İç Anadolu'nun üretim üssü; mobilyadan tekstile, madencilikten gıda sanayisine uzanan güçlü ticaret hacmi.</p>
                </div>

                <div class="info-grid-3">
                    <div class="ornate-card" data-detail="ekonomi-mobilya">
                        <div>
                            <div class="card-icon">🛋️</div>
                            <h3>Mobilya ve Ağaç İşleri</h3>
                            <p>Türkiye mobilya üretiminin ve ihracatının en büyük merkezlerinden biri olan Kayseri, modern organize sanayi bölgeleriyle küresel markalara ev sahipliği yapar.</p>
                        </div>
                        <div class="card-more-hint">Detaylı bilgi için tıklayın →</div>
                    </div>
                    <div class="ornate-card" data-detail="ekonomi-sanayi">
                        <div>
                            <div class="card-icon">🏭</div>
                            <h3>Sanayi, Tekstil ve Metal</h3>
                            <p>Ev tekstili, kablo, beyaz eşya yan sanayi, çelik kapı ve demir-çelik üretiminde yüksek ihracat kapasitesiyle Türkiye ekonomisine güçlü katkı sağlar.</p>
                        </div>
                        <div class="card-more-hint">Detaylı bilgi için tıklayın →</div>
                    </div>
                    <div class="ornate-card" data-detail="ekonomi-gida">
                        <div>
                            <div class="card-icon">🥩</div>
                            <h3>Gıda ve Et Ürünleri Sanayii</h3>
                            <p>Coğrafi işaretli Kayseri pastırması ve sucuğu başta olmak üzere unlu mamuller ve tarımsal gıda işleme tesisleri şehir ekonomisinin lokomotiflerindendir.</p>
                        </div>
                        <div class="card-more-hint">Detaylı bilgi için tıklayın →</div>
                    </div>
                </div>
            </section>

            <!-- 8. GALERİ -->
            <section id="galeri" class="portal-section">
                <div class="section-header">
                    <span class="section-tag">Bölüm 08</span>
                    <h2>Galeri</h2>
                    <div class="ornament-divider"><span class="ornament-diamond"></span></div>
                    <p class="section-subtitle">Erciyes'in zirvesinden Kayseri sofralarına uzanan seçki kareler. Büyütmek için fotoğrafların üzerine tıklayın.</p>
                </div>

                <div class="gallery-masonry" id="gallery-grid"></div>
            </section>

        </div>

        <footer>
            YUSUF İSLAM ÖZKAN
        </footer>
    </div>

    <!-- DETAY MODALI (METİN, YEMEK, YER & GALERİ) -->
    <div class="modal-overlay" id="modal-overlay">
        <div class="modal-box">
            <button class="close-btn" id="close-btn">&times;</button>
            <span class="modal-subtitle-tag" id="modal-tag"></span>
            <h3 id="modal-title">Başlık</h3>
            <div id="modal-body-text"></div>
            <ul class="modal-highlights" id="modal-highlights" style="display: none;"></ul>
            <div class="detail-gallery" id="modal-gallery"></div>
        </div>
    </div>

    <script>
        // =========================================
        // SAYFA YENİLENDİĞİNDE EN ÜSTE ÇIKMA AYARI
        // =========================================
        if ('scrollRestoration' in history) {
            history.scrollRestoration = 'manual';
        }
        window.scrollTo(0, 0);
        window.addEventListener('beforeunload', () => {
            window.scrollTo(0, 0);
        });
        window.addEventListener('load', () => {
            if (window.location.hash) {
                history.replaceState(null, '', window.location.pathname + window.location.search);
            }
            window.scrollTo(0, 0);
        });

        // Çoklu yol deneme yardımcısı (Desktop, OneDrive Desktop, Downloads ve aynı klasörü sırayla dener)
        function akilliGorselYukle(imgElement, dosyaListesi) {
            let adaylar = [];
            dosyaListesi.forEach(ad => {
                adaylar.push(ad);
                adaylar.push("file:///C:/Users/Sümeyra Deniz/OneDrive/Desktop/" + ad);
                adaylar.push("file:///C:/Users/Sümeyra Deniz/Desktop/" + ad);
                adaylar.push("file:///C:/Users/Sümeyra Deniz/Downloads/" + ad);
            });

            let index = 0;
            imgElement.src = adaylar[0];
            imgElement.onerror = function() {
                index++;
                if (index < adaylar.length) {
                    imgElement.src = adaylar[index];
                }
            };
        }

        // Arka plan Erciyes görselini yükle
        const erciyesImg = document.getElementById('erciyes-img');
        akilliGorselYukle(erciyesImg, [
            "Gemini_Generated_Image_sle5f0sle5f0sle5.jpg",
            "Gemini_Generated_Image_sle5f0sle5f0sle5_2.jpg",
            "Gemini_Generated_Image_sle5f0sle5f0sle5.png",
            "erciyes.jpg"
        ]);

        // =========================================
        // KARTLARA TIKLANINCA AÇILACAK DETAYLI BİLGİLER
        // =========================================
        const detayliBilgiler = {
            "medeniyetler": {
                etiket: "01 • Şehri Tanı",
                baslik: "Medeniyetler Kavşağı Kayseri",
                paragraflar: [
                    "Kayseri, tarih boyunca Doğu-Batı ve Kuzey-Güney ticaret yollarının tam kesişim noktasında yer alması nedeniyle Anadolu'nun en stratejik yerleşim merkezlerinden biri olmuştur. M.Ö. 2000'li yıllarda Asurlu tüccarların kurduğu ticaret kolonileriyle başlayan bu birikim; Hititler, Frigler, Persler, Kapadokya Krallığı, Roma ve Bizans dönemlerinde kesintisiz devam etmiştir.",
                    "1071 Malazgirt Zaferi'nin ardından Türk-İslam medeniyetinin Anadolu'daki en güçlü merkezlerinden birine dönüşen şehir; Danişmentliler, Anadolu Selçuklu Devleti, Eretna Beyliği, Kadı Burhaneddin Devleti ve Osmanlı İmparatorluğu dönemlerinde mimari, ticaret ve kültür açısından altın çağlarını yaşamıştır."
                ],
                maddeler: [
                    "Anadolu'nun en eski uluslararası ticaret ağı olan Kaniş-Karum merkezine ev sahipliği yapar.",
                    "Selçuklu döneminden günümüze ulaşan cami, medrese, kümbet ve hanlarıyla açık hava müzesi niteliğindedir.",
                    "Tarihi İpek Yolu kervanlarının en önemli konaklama ve takas duraklarından biridir."
                ]
            },
            "erciyes-golgesi": {
                etiket: "01 • Şehri Tanı",
                baslik: "Erciyes'in Gölgesinde Bir Şehir",
                paragraflar: [
                    "3.917 metre yüksekliğiyle İç Anadolu'nun en yüksek dağı olan sönmüş volkanik Erciyes Dağı, Kayseri'nin coğrafi ve kültürel kimliğinin ayrılmaz parçasıdır. Milyonlarca yıl önceki volkanik püskürmeleriyle yalnızca Kayseri ovasını değil, Kapadokya bölgesinin ünlü peri bacası oluşumlarını da şekillendirmiştir.",
                    "Kış aylarında dünya standartlarındaki kayak pistleriyle binlerce yerli ve yabancı sporcuyu ağırlayan Erciyes, bahar ve yaz aylarında ise yaylaları, dağ yürüyüşü rotaları ve yüksek irtifa spor kamplarıyla şehre nefes aldırır."
                ],
                maddeler: [
                    "Zirvesinde dört mevsim erimeyen buzul kalıntıları ve volkanik krater yapıları bulunur.",
                    "Modern teleferik ağı ve 100 kilometreyi aşan pist uzunluğuyla uluslararası kış turizmi merkezidir.",
                    "Dağdan esen serin ve kuru rüzgar, Kayseri'nin meşhur pastırma kurutma geleneğinin doğal sırrıdır."
                ]
            },
            "bilim-vakif": {
                etiket: "01 • Şehri Tanı",
                baslik: "Bilim, Şifa ve Vakıf Şehri",
                paragraflar: [
                    "Kayseri, Orta Çağ'dan bu yana vakıf medeniyetinin ve hayırseverlik kültürünün en güçlü yaşatıldığı şehirlerin başında gelir. 1206 yılında Selçuklu Sultanı I. Gıyaseddin Keyhüsrev tarafından kız kardeşi Gevher Nesibe Sultan adına yaptırılan Çifte Medrese (Şifahane ve Gıyasiye), dünyanın ilk uygulamalı tıp fakültesi ve hastanesi olarak tıp tarihine geçmiştir.",
                    "Geçmişte Sahabiye, Hunat Hatun ve Kurşunlu gibi külliyelerle ilim merkezi olan Kayseri; günümüzde de Erciyes Üniversitesi başta olmak üzere köklü yükseköğretim kurumları ve hayırsever iş insanlarının kazandırdığı eğitim-sağlık yatırımlarıyla bu geleneği sürdürmektedir."
                ],
                maddeler: [
                    "Gevher Nesibe Tıp Tarihi Müzesi, ruh ve sinir hastalıklarının su ve müzik sesiyle tedavi edildiği ilk merkezlerdendir.",
                    "Şehirdeki okul, hastane ve kültür tesislerinin önemli bir bölümü Kayserili hayırseverlerin bağışlarıyla kurulmuştur.",
                    "Tarihi medreseler günümüzde kültür, sanat ve el sanatları atölyeleri olarak yaşatılmaktadır."
                ]
            },
            "tarih-kultepe": {
                etiket: "02 • Tarihçe • M.Ö. 2000",
                baslik: "Kültepe Kaniş-Karum: Anadolu'da Yazının Başlangıcı",
                paragraflar: [
                    "Kayseri merkezine 21 kilometre uzaklıkta yer alan Kültepe (eski adıyla Kaniş), Anadolu tarihinin karanlık çağlarını sona erdirip yazılı tarihi başlatan yerdir. M.Ö. 2000'li yılların başında Mezopotamya'dan gelen Asurlu tüccarlar, yerli Kaniş Krallığı ile anlaşarak Karum adı verilen büyük ticaret pazarını kurmuşlardır.",
                    "Kazılarda ortaya çıkarılan 23.500'ü aşkın çivi yazılı kil tablet; dönemin ticaret sözleşmelerini, borç senetlerini, aile hukukunu, evlilik anlaşmalarını ve devletler arası diplomasiyi günümüze eksiksiz aktarmaktadır."
                ],
                maddeler: [
                    "Anadolu'nun en eski yazılı belgeleri burada bulunmuş ve UNESCO Dünya Mirası Geçici Listesi'ne alınmıştır.",
                    "Tüccarların kurduğu organize ticaret sistemi, tarihteki ilk şirket ve kredi modelleri arasında gösterilir.",
                    "Tabletler Anadolu'da yaşayan en eski yerli halkların dilleri ve sosyal yaşamları hakkında birinci elden kanıt sunar."
                ]
            },
            "tarih-roma": {
                etiket: "02 • Tarihçe • Antik Çağ",
                baslik: "Mazaka'dan Caesarea'ya: Kapadokya ve Roma Dönemi",
                paragraflar: [
                    "Antik kaynaklarda 'Mazaka' olarak anılan şehir, uzun süre Kapadokya Krallığı'nın başkentliğini yapmıştır. M.S. 17 yılında Kapadokya'nın Roma İmparatorluğu'na katılmasıyla birlikte İmparator Tiberius tarafından şehre 'İmparatorun Şehri' anlamına gelen 'Caesarea' adı verilmiştir.",
                    "Roma ve erken Bizans dönemlerinde stratejik bir sınır ve kültür merkezi haline gelen Caesarea; surları, su kemerleri ve Erciyes eteklerindeki kaya yerleşimleriyle büyümüş, zamanla halk dilinde 'Kayseri' adına dönüşmüştür."
                ],
                maddeler: [
                    "Kayseri Kalesi'nin ilk savunma temelleri Roma İmparatoru III. Gordianus döneminde atılmıştır.",
                    "Erken Hristiyanlık döneminde önemli bir ilahiyat ve kültür merkezi olarak öne çıkmıştır.",
                    "İmparatorluk yollarının kesişiminde bulunması nedeniyle darphane ve askeri ikmal üssü görevi görmüştür."
                ]
            },
            "tarih-selcuklu": {
                etiket: "02 • Tarihçe • 1071 Sonrası",
                baslik: "Anadolu Selçuklu Devleti'nin İkinci Başkenti",
                paragraflar: [
                    "Türklerin Anadolu'ya yerleşmesinin ardından Danişmentliler ve Anadolu Selçuklu Devleti hakimiyetine giren Kayseri, Konya ile birlikte devletin ikinci başkenti ve sultanların kışlak/sayfiye merkezi olarak büyük bir imar hamlesi görmüştür.",
                    "Alaeddin Keykubad ve Mahperi Hunat Hatun dönemlerinde inşa edilen külliyeler, kervansaraylar (Sultan Hanı, Karatay Hanı) ve taş işçiliği harikası medreseler şehre bugünkü tarihi silüetini kazandırmıştır."
                ],
                maddeler: [
                    "1238 tarihli Hunat Hatun Külliyesi; cami, medrese, hamam ve türbeden oluşan ilk Selçuklu külliyesidir.",
                    "Döner Kümbet, taş üzerindeki geometrik ve bitkisel kabartmalarıyla Selçuklu sanatının başyapıtıdır.",
                    "İpek Yolu üzerindeki Karatay Hanı ve Sultan Hanı ticareti güvence altına almıştır."
                ]
            },
            "tarih-osmanli": {
                etiket: "02 • Tarihçe • Osmanlı & Cumhuriyet",
                baslik: "Mimar Sinan'ın Toprakları ve Erken Cumhuriyet Atılımı",
                paragraflar: [
                    "1515 yılında Osmanlı topraklarına katılan Kayseri, yetiştirdiği büyük devlet adamları ve sanatkarlarla imparatorluğa damga vurmuştur. Dünya mimarlık tarihinin en büyük ustası Mimar Sinan, Kayseri'nin Ağırnas kasabasında doğmuş ve taş işçiliğinin ilk inceliklerini bu coğrafyada öğrenmiştir.",
                    "Cumhuriyet'in ilanından hemen sonra ise Kayseri, genç Türkiye'nin sanayileşme hamlesinin öncü şehri seçilmiş; 1926'da kurulan Tayyare Fabrikası (TOMTAŞ) ile Türkiye'nin ilk uçak üretimi, 1935'te açılan Sümerbank Bez Fabrikası ile modern tekstil sanayii burada başlatılmıştır."
                ],
                maddeler: [
                    "Mimar Sinan'ın Kayseri'deki en önemli eseri tarihi Kurşunlu Camii'dir.",
                    "1926 yılında kurulan Kayseri Tayyare Fabrikası'nda onlarca uçak üretilmiş ve gökyüzüyle buluşmuştur.",
                    "Geleneksel Kayseri konakları (Güpgüpoğlu Konağı vb.) sivil Osmanlı mimarisinin en zarif örnekleridir."
                ]
            },
            "cografya-yeryuzu": {
                etiket: "03 • Coğrafya ve İklim",
                baslik: "Yeryüzü Şekilleri, Ovalar ve Su Kaynakları",
                paragraflar: [
                    "İç Anadolu Bölgesi'nin güneydoğusunda yer alan Kayseri, ortalama 1.050 metre rakıma sahip geniş platolar, çöküntü ovaları ve yüksek volkanik dağlarla çevrilidir. Şehrin merkezinde yükselen Erciyes Dağı ile güneydeki Aladağlar ve Tahtalı Dağları ilin en belirgin yükseltileridir.",
                    "Türkiye'nin en uzun nehri olan Kızılırmak il topraklarının kuzeyinden geçerken, Seyhan Nehri'nin ana kollarından Zamantı Irmağı güney vadilerini besler. Erciyes'in güney eteğindeki Develi Kapalı Havzası'nda yer alan Sultan Sazlığı ise tatlı ve tuzlu su ekosistemlerinin bir arada bulunduğu nadir doğa alanlarındandır."
                ],
                maddeler: [
                    "Develi, Sarıoğlan ve Kayseri ovaları verimli alüvyon topraklarıyla tarımsal üretimin merkezidir.",
                    "Zamantı Irmağı kanyonları rafting ve doğa sporları için elverişli parkurlar sunar.",
                    "Aladağlar Milli Parkı sınırlarındaki Kapuzbaşı takım şelaleleri zengin yeraltı su kaynaklarından beslenir."
                ]
            },
            "cografya-iklim": {
                etiket: "03 • Coğrafya ve İklim",
                baslik: "Karasal İklim Özellikleri ve Erciyes Rüzgarı",
                paragraflar: [
                    "Kayseri'de deniz etkisinden uzak olması nedeniyle tipik İç Anadolu karasal iklimi hakimdir. Yaz ayları sıcak, güneşli ve nem oranı düşük geçerken; kış ayları soğuk, sert ve kar yağışlıdır. Yıllık ve günlük sıcaklık farkları oldukça yüksektir.",
                    "Sonbahar aylarında gündüzleri güneşli, geceleri serin ve ayazlı geçen hava koşulları ile Erciyes Dağı'ndan esen kuru rüzgar ('pastırma yazı' dönemi), Kayseri'nin dünyaca ünlü pastırmasının doğal ortamda olgunlaşması için eşsiz bir mikro-iklim oluşturur."
                ],
                maddeler: [
                    "Erciyes'in yüksek kesimlerinde kışın kar kalınlığı 2 metreyi aşarak uzun bir kayak sezonu sağlar.",
                    "Düşük nem oranı yaz sıcaklarının bunaltıcı olmasını engeller ve gece serinliği sunar.",
                    "İlkbahar yağışları yayla ve bozkır bitki örtüsünün canlanmasını sağlar."
                ]
            },
            "kultur-ahilik": {
                etiket: "05 • Kültür ve Gelenekler",
                baslik: "Ahilik Geleneği ve Çarşı Kültürü",
                paragraflar: [
                    "13. yüzyılda Ahi Evran'ın Kayseri'de temellerini attığı Ahilik teşkilatı; sanatı, ticareti ve meslek eğitimini ahlaki değerlerle birleştiren köklü bir sistemdir. Kapalı Çarşı ve Kazancılar Çarşısı başta olmak üzere tarihi ticaret mekanlarında bu kültür yüzyıllardır yaşatılmaktadır.",
                    "'Eline, beline, diline sahip ol' ilkesiyle şekillenen Kayseri esnaf kültüründe; dürüstlük, kaliteli üretim, usta-çırak dayanışması ve siftah yapmış esnafın müşteriyi henüz siftah yapmamış komşusuna yönlendirmesi toplumsal dayanışmanın simgesidir."
                ],
                maddeler: [
                    "Ahi Evran Esnaf ve Sanatkarlar Müzesi, dönemin zanaat ve lonca düzenini günümüze aktarır.",
                    "Kayseri Kapalı Çarşısı, İstanbul Kapalıçarşı'dan sonra Türkiye'nin en büyük tarihi kapalı çarşılarından biridir.",
                    "Girişimcilik, hesaplılık ve hayırseverlik Kayseri ticaret ahlakının üç temel direğidir."
                ]
            },
            "kultur-bunyan": {
                etiket: "05 • Kültür ve Gelenekler",
                baslik: "Bünyan Halısı, Soğanlı Bebekleri ve El Sanatları",
                paragraflar: [
                    "Kayseri'nin el sanatları mirasının başında dünyaca ünlü Bünyan halıları gelir. İnce yün ve pamuk ipliklerle, santimetrekareye düşen yüksek düğüm sıklığıyla dokunan Bünyan halıları; kök boyalardan elde edilen canlı renkleri ve madalyonlu klasik motifleriyle saraylardan müzelere kadar uzanan bir üne sahiptir.",
                    "Yeşilhisar ilçesindeki Soğanlı Vadisi'nde kadınların el emeğiyle diktiği rengarenk geleneksel kıyafetli 'Soğanlı bez bebekleri' ise bölgenin en özgün kültürel simgelerinden biri olarak coğrafi işaretle korunmaktadır."
                ],
                maddeler: [
                    "Bünyan halıları sık dokuması sayesinde nesiller boyu yıpranmadan kullanılabilen dayanıklılığa sahiptir.",
                    "Soğanlı bez bebekleri tamamen doğal kumaş ve ahşap iskelet kullanılarak elde üretilir.",
                    "Bakırcılık, taş oymacılığı ve kilim dokumacılığı tarihi çarşılarda sürdürülen diğer geleneksel sanatlardır."
                ]
            },
            "kultur-ikram": {
                etiket: "05 • Kültür ve Gelenekler",
                baslik: "Misafirperverlik ve İmece Sofra Kültürü",
                paragraflar: [
                    "Kayseri kültüründe misafir ağırlamak büyük bir özen ve saygı göstergesidir. Bayramlar, düğünler ve özel davetler öncesinde mahalle ve aile kadınlarının bir araya gelerek imece usulüyle mantı bükmesi, yufka açması ve baklava-nevzine hazırlaması köklü bir sosyal dayanışma geleneğidir.",
                    "Sofraya gelen her yemeğin el emeği ve sabır gerektirmesi, Kayseri mutfağını yalnızca beslenme değil aynı zamanda bir zanaat ve paylaşım kültürü haline getirmiştir."
                ],
                maddeler: [
                    "Kayseri mantısında bir kaşığa 40 adet sığdırmak maharet ve misafire verilen değerin ölçüsü sayılır.",
                    "Ramazan ve bayram sofralarının vazgeçilmezi tahinli ve pekmezli Nevzine tatlısıdır.",
                    "Kış gecelerinde düzenlenen 'arabaşı' ve 'mantı geceleri' dost meclislerinin en sevilen buluşmalarıdır."
                ]
            },
            "ekonomi-mobilya": {
                etiket: "07 • Ekonomi",
                baslik: "Türkiye'nin Mobilya Başkenti Kayseri",
                paragraflar: [
                    "Kayseri, Türkiye mobilya üretiminin ve ihracatının tartışmasız en büyük merkezidir. Küçük marangoz atölyelerinden doğarak dev entegre tesislere dönüşen sektör; oturma gruplarından yatak ve bazaya, panel mobilyadan ofis tasarımlarına kadar çok geniş bir ürün yelpazesine sahiptir.",
                    "Kayseri Organize Sanayi Bölgesi ve İncesu, Mimarsinan OSB'lerde faaliyet gösteren yüzlerce firma, 140'tan fazla ülkeye ihracat gerçekleştirerek Türkiye'nin mobilya dış ticaret fazlası vermesinde başrol oynamaktadır."
                ],
                maddeler: [
                    "Türkiye'deki büyük ölçekli mobilya markalarının önemli bir kısmı Kayseri merkezlidir.",
                    "Yan sanayi (sünger, yay, döşemelik kumaş, bağlantı elemanları) ekosistemi tamamen şehir içinde kümelenmiştir.",
                    "Ar-Ge ve tasarım merkezleriyle uluslararası fuarlarda ödüller kazanan ürünler geliştirilmektedir."
                ]
            },
            "ekonomi-sanayi": {
                etiket: "07 • Ekonomi",
                baslik: "İmalat Sanayii, Tekstil, Kablo ve Metal Üretimi",
                paragraflar: [
                    "Planlı sanayileşme kültürüyle İç Anadolu'nun üretim üssü konumunda olan Kayseri; mobilyanın yanı sıra ev tekstili (denim, dokuma, havlu), enerji ve haberleşme kabloları, beyaz eşya yan sanayii, çelik kapı ve metal eşya üretiminde Türkiye'nin lider illeri arasındadır.",
                    "Gelişmiş lojistik altyapısı, serbest bölgesi ve demiryolu bağlantıları sayesinde ham madde tedariki ve limanlara erişim konusunda yüksek rekabet gücüne sahiptir."
                ],
                maddeler: [
                    "Türkiye çelik kapı ve enerji kablosu üretiminin çok büyük bölümü Kayseri fabrikalarında yapılır.",
                    "Kayseri Serbest Bölgesi, yabancı ve yerli yatırımcılar için ihracat odaklı üretim üssü sunar.",
                    "Maden yatakları (çinko, kurşun, krom, demir ve pomza) sanayi üretimine ham madde desteği sağlar."
                ]
            },
            "ekonomi-gida": {
                etiket: "07 • Ekonomi",
                baslik: "Gıda, Et Ürünleri ve Tarımsal Sanayi",
                paragraflar: [
                    "Coğrafi işaret tesciline sahip Kayseri pastırması ve Kayseri sucuğu, şehrin hem ulusal hem uluslararası pazarda en bilinen katma değerli gıda markalarıdır. Modern hijyen standartlarında üretim yapan et entegre tesisleri Türkiye genelindeki talebin büyük kısmını karşılar.",
                    "Bunun yanında dondurulmuş mantı, unlu mamuller, şekerleme, ay çekirdeği ve meyve suyu üretimi de şehir ekonomisinde önemli istihdam ve ihracat hacmi yaratmaktadır."
                ],
                maddeler: [
                    "Kayseri Pastırması ve Kayseri Sucuğu Avrupa Birliği ve Türk Patent coğrafi işaret tesciline sahiptir.",
                    "Türkiye'nin çerezlik ay çekirdeği ve kabak çekirdeği üretiminde Kayseri ilk sıralarda yer alır.",
                    "Geleneksel lezzetlerin modern paketleme teknolojileriyle dondurulmuş gıda olarak ihracatı hızla büyümektedir."
                ]
            }
        };

        // 4. Bölüm: Gezilecek Yerler Veritabanı
        const gezilecekYerler = [
            {
                baslik: "Erciyes Kayak Merkezi",
                aciklama: "Uluslararası standartlardaki pistleri, modern teleferik hatları ve kristal kar kalitesiyle Türkiye'nin en gelişmiş kış sporları ve dağ turizmi merkezidir.",
                dosyalar: ["Erciyes-Dağı.jpg", "Erciyes-Dagi.jpg", "Erciyes-Dağı.jpeg", "Erciyes-Dağı.png"]
            },
            {
                baslik: "Kapuzbaşı Şelaleleri",
                aciklama: "Yahyalı ilçesinde, Aladağlar Milli Parkı sınırları içinde sarp kayalardan 70 metre yükseklikten fışkıran takım şelaleler dünyanın en yüksek kaynak şelalelerindendir.",
                dosyalar: ["selale.jpg", "şelale.jpg", "selale.jpeg", "selale.png"]
            },
            {
                baslik: "Kayseri Kalesi & Hunat Hatun",
                aciklama: "Şehir merkezindeki tarihi siyah taş surlar, içindeki kültür sanat mekanları ve hemen karşısındaki Selçuklu eseri Hunat Hatun Külliyesi şehrin kalbidir.",
                dosyalar: ["kale.jpg", "kale.jpeg", "kale.png"]
            },
            {
                baslik: "Kültepe Ören Yeri",
                aciklama: "Anadolu'nun en eski ticaret merkezi ve UNESCO Dünya Mirası Geçici Listesi'ndeki Kaniş-Karum kazı alanı tarihe ışık tutar.",
                dosyalar: ["sogggan.jpg", "sogggan.jpeg", "sogggan.png"]
            },
            {
                baslik: "Sultan Sazlığı Milli Parkı",
                aciklama: "Tatlı ve tuzlu su ekosistemlerinin iç içe geçtiği, flamingoların ve 300'ü aşkın kuş türünün konakladığı doğa harikasıdır.",
                dosyalar: ["sultansazlıgı.jpg", "sultansazligi.jpg", "sultansazlığı.jpg", "sultansazlıgı.jpeg", "sultansazlıgı.png"]
            },
            {
                baslik: "Soğanlı Vadisi & Ağırnas",
                aciklama: "Kaya oyma kiliseleri, bez bebek geleneği ile ünlü Soğanlı Vadisi ve Mimar Sinan'ın doğduğu taş işçiliği harikası Ağırnas yeraltı şehirleri mutlaka görülmelidir.",
                dosyalar: ["soganlıvadi.jpg", "soganlivadi.jpg", "soğanlıvadi.jpg", "soganlıvadi.jpeg", "soganlıvadi.png"]
            }
        ];

        // 6. Bölüm: Yöresel Lezzetler Veritabanı
        const kayseriYemekleri = [
            {
                id: 1,
                isim: "Kayseri Mantısı",
                anaDosyalar: ["mantı.jpg", "manti.jpg", "mantı.jpeg", "mantı.png"],
                detayDosyalar: [
                    ["manrı.jpg", "manri.jpg", "manrı.jpeg", "manrı.png"],
                    ["martı.jpg", "marti.jpg", "martı.jpeg", "martı.png"]
                ],
                bilgi: "Bir kaşığına 40 adet sığacak şekilde elde tek tek bükülmesiyle ünlüdür. Sarımsaklı süzme yoğurt, kızdırılmış tereyağlı salça sosu ve sumak ile servis edilen Kayseri mutfağının baş tacıdır."
            },
            {
                id: 2,
                isim: "Kayseri Yağlaması",
                anaDosyalar: ["yaglama.jpg", "yağlama.jpg", "yaglama.jpeg", "yaglama.png"],
                detayDosyalar: [
                    ["YAGGGGLAMA.jpg", "yagggglama.jpg", "YAGGGGLAMA.jpeg", "YAGGGGLAMA.png"],
                    ["YAGLAMAMAA.jpg", "yaglamamaa.jpg", "YAGLAMAMAA.jpeg", "YAGLAMAMAA.png"]
                ],
                bilgi: "İncecik açılmış yumuşak şebit (lavaş) katlarının arasına bol salçalı, soğanlı ve baharatlı kıyma harcının döşenmesiyle hazırlanır. Dörde bölünüp çatala sarılarak ve yoğurtla yenir."
            },
            {
                id: 3,
                isim: "Kayseri Pastırması",
                anaDosyalar: ["pppp.jpg", "pppp.jpeg", "pppp.png"],
                detayDosyalar: [
                    ["paaaa.jpg", "paaaa.jpeg", "paaaa.png"],
                    ["pass.jpg", "pass.jpeg", "pass.png"]
                ],
                bilgi: "Erciyes'in rüzgarıyla kurutulan etlerin; çemen otu, sarımsak ve kırmızı biberden oluşan özel çemen harcıyla kaplanmasıyla elde edilen asırlık bir lezzettir."
            },
            {
                id: 4,
                isim: "Develi Cıvıklısı",
                anaDosyalar: ["cıvvıklı.jpg", "civvikli.jpg", "cıvvıklı.jpeg", "cıvvıklı.png"],
                detayDosyalar: [
                    ["cıervıklıe.jpg", "cierviklie.jpg", "cıervıklıe.jpeg", "cıervıklıe.png"],
                    ["cıvıklı.jpg", "civikli.jpg", "cıvıklı.jpeg", "cıvıklı.png"]
                ],
                bilgi: "Develi ilçesine özgü, zırhla çekilmiş kuzu etinin domates ve biberle harmanlanıp taş fırında ince hamur üzerinde pişirilmesiyle yapılan sulu ve yumuşak bir pide türüdür."
            },
            {
                id: 5,
                isim: "Nevzine Tatlısı",
                anaDosyalar: ["nevzine.jpg", "nevzine.jpeg", "nevzine.png"],
                detayDosyalar: [
                    ["nevzineeee.jpg", "nevzineeee.jpeg", "nevzineeee.png"],
                    ["nnnnnnnnnnne.jpg", "nnnnnnnnnnne.jpeg", "nnnnnnnnnnne.png"]
                ],
                bilgi: "Hamurunda tahin ve ceviz bulunan, fırından çıktıktan sonra üzerine üzüm pekmeziyle hazırlanan özel şerbetin döküldüğü, Kayseri'nin en köklü bayram ve misafir tatlısıdır."
            },
            {
                id: 6,
                isim: "Kurşun Aşı",
                anaDosyalar: ["ası.jpg", "asi.jpg", "ası.jpeg", "ası.png"],
                detayDosyalar: [
                    ["as.jpg", "as.jpeg", "as.png"],
                    ["gursuun.jpg", "gursuun.jpeg", "gursuun.png"]
                ],
                bilgi: "Minik misket köfteler, nohut, yeşil mercimek ve eriştenin salçalı ve bol naneli et suyunda buluştuğu, kış aylarının vazgeçilmez doyurucu yöresel çorbasıdır."
            }
        ];

        // 8. Bölüm: Galeri Öğeleri
        const galeriOgeleri = [
            {
                baslik: "Erciyes Dağı Zirvesi",
                aciklama: "İç Anadolu'nun zirvesi 3.917 metrelik görkemli Erciyes Dağı.",
                dosyalar: ["Erciyes-Dağı.jpg", "Gemini_Generated_Image_sle5f0sle5f0sle5.jpg"]
            },
            {
                baslik: "Kapuzbaşı Takım Şelaleleri",
                aciklama: "Aladağlar Milli Parkı'nda kayalardan fışkıran eşsiz doğa harikası.",
                dosyalar: ["selale.jpg", "şelale.jpg"]
            },
            {
                baslik: "Kayseri Kalesi ve Meydan",
                aciklama: "Tarihi siyah taş surlar, Saat Kulesi ve arka planda Erciyes.",
                dosyalar: ["kale.jpg"]
            },
            {
                baslik: "Sultan Sazlığı Milli Parkı",
                aciklama: "Sazlıklar arasından Erciyes manzarası ve kuş cenneti.",
                dosyalar: ["sultansazlıgı.jpg", "sultansazligi.jpg"]
            },
            {
                baslik: "Soğanlı Vadisi ve Kaya Oyma Yapılar",
                aciklama: "Tarihi kaya yerleşimleri ve mağara dokusuyla Soğanlı Vadisi.",
                dosyalar: ["soganlıvadi.jpg", "sogggan.jpg"]
            },
            {
                baslik: "Geleneksel Kayseri Mantısı",
                aciklama: "Bir kaşığa 40 adet sığacak incelikte elde bükülen yöresel Kayseri mantısı.",
                dosyalar: ["mantı.jpg", "manti.jpg"]
            },
            {
                baslik: "Kat Kat Kayseri Yağlaması",
                aciklama: "İncecik şebit hamuru ve bol kıymalı özel sosuyla Kayseri yağlaması.",
                dosyalar: ["yaglama.jpg", "yağlama.jpg"]
            },
            {
                baslik: "Çemenli Kayseri Pastırması",
                aciklama: "Erciyes rüzgarında kurutulan asırlık lezzet Kayseri pastırması.",
                dosyalar: ["pppp.jpg", "paaaa.jpg"]
            }
        ];

        const introScreen = document.getElementById('intro-screen');
        const mainContent = document.getElementById('main-content');
        const backToIntro = document.getElementById('back-to-intro');
        const placesGrid = document.getElementById('places-grid');
        const foodGrid = document.getElementById('food-grid');
        const galleryGrid = document.getElementById('gallery-grid');
        const modalOverlay = document.getElementById('modal-overlay');
        const closeBtn = document.getElementById('close-btn');
        const modalTag = document.getElementById('modal-tag');
        const modalTitle = document.getElementById('modal-title');
        const modalBodyText = document.getElementById('modal-body-text');
        const modalHighlights = document.getElementById('modal-highlights');
        const modalGallery = document.getElementById('modal-gallery');

        // Açılış ekranını geçme ve en üstten başlatma
        introScreen.addEventListener('click', () => {
            window.scrollTo({ top: 0, behavior: 'instant' });
            introScreen.classList.add('hidden');
            mainContent.classList.add('visible');
        });

        // Sol üstteki KAYSERİ logosuna tıklayınca en üste kaydır ve açılış ekranına dön
        backToIntro.addEventListener('click', () => {
            window.scrollTo({ top: 0, behavior: 'instant' });
            introScreen.classList.remove('hidden');
        });

        // Bilgi kartlarına ve tarihçe kutularına tıklama olayı bağla
        document.querySelectorAll('[data-detail]').forEach(kart => {
            kart.addEventListener('click', () => {
                const key = kart.getAttribute('data-detail');
                const veri = detayliBilgiler[key];
                if (veri) {
                    openInfoModal(veri);
                }
            });
        });

        // 4. Bölüm: Gezilecek Yerler Kartlarını Oluştur
        gezilecekYerler.forEach(yer => {
            const card = document.createElement('div');
            card.className = 'place-card';

            const imgBox = document.createElement('div');
            imgBox.className = 'place-img-box';

            const img = document.createElement('img');
            img.alt = yer.baslik;
            akilliGorselYukle(img, yer.dosyalar);

            const content = document.createElement('div');
            content.className = 'place-card-content';

            const title = document.createElement('h3');
            title.textContent = yer.baslik;

            const desc = document.createElement('p');
            desc.textContent = yer.aciklama;

            imgBox.appendChild(img);
            content.appendChild(title);
            content.appendChild(desc);
            card.appendChild(imgBox);
            card.appendChild(content);

            card.addEventListener('click', () => openSingleModal(yer));
            placesGrid.appendChild(card);
        });

        // 6. Bölüm: Yöresel Lezzetler Kartlarını Oluştur
        kayseriYemekleri.forEach(yemek => {
            const card = document.createElement('div');
            card.className = 'food-card';
            
            const imgWrapper = document.createElement('div');
            imgWrapper.className = 'img-wrapper';
            
            const img = document.createElement('img');
            img.alt = yemek.isim;
            akilliGorselYukle(img, yemek.anaDosyalar);
            
            const body = document.createElement('div');
            body.className = 'food-card-body';

            const title = document.createElement('div');
            title.className = 'food-title';
            title.textContent = yemek.isim;

            const hint = document.createElement('div');
            hint.className = 'food-hint';
            hint.textContent = 'Detayları ve fotoğrafları incele →';

            imgWrapper.appendChild(img);
            body.appendChild(title);
            body.appendChild(hint);
            card.appendChild(imgWrapper);
            card.appendChild(body);

            card.addEventListener('click', () => openFoodModal(yemek));
            foodGrid.appendChild(card);
        });

        // 8. Bölüm: Galeri Kartlarını Oluştur
        galeriOgeleri.forEach(oge => {
            const item = document.createElement('div');
            item.className = 'gallery-item';

            const img = document.createElement('img');
            img.alt = oge.baslik;
            akilliGorselYukle(img, oge.dosyalar);

            const caption = document.createElement('div');
            caption.className = 'gallery-caption';
            caption.textContent = oge.baslik;

            item.appendChild(img);
            item.appendChild(caption);

            item.addEventListener('click', () => openSingleModal(oge));
            galleryGrid.appendChild(item);
        });

        // Metin Kartları Detay Modalı
        function openInfoModal(veri) {
            modalTag.style.display = 'inline-block';
            modalTag.textContent = veri.etiket;
            modalTitle.textContent = veri.baslik;
            modalBodyText.innerHTML = veri.paragraflar.map(p => `<p>${p}</p>`).join('');

            modalHighlights.innerHTML = '';
            if (veri.maddeler && veri.maddeler.length > 0) {
                veri.maddeler.forEach(madde => {
                    const li = document.createElement('li');
                    li.textContent = madde;
                    modalHighlights.appendChild(li);
                });
                modalHighlights.style.display = 'grid';
            } else {
                modalHighlights.style.display = 'none';
            }

            modalGallery.innerHTML = '';
            modalGallery.style.display = 'none';
            modalOverlay.classList.add('active');
        }

        // Yemek Detay Modalı (2'li Galeri)
        function openFoodModal(yemek) {
            modalTag.style.display = 'inline-block';
            modalTag.textContent = '06 • Yöresel Lezzetler';
            modalTitle.textContent = yemek.isim;
            modalBodyText.innerHTML = `<p>${yemek.bilgi}</p>`;
            modalHighlights.style.display = 'none';

            modalGallery.style.display = 'grid';
            modalGallery.className = 'detail-gallery';
            modalGallery.innerHTML = '';

            yemek.detayDosyalar.forEach(dosyaGrubu => {
                const img = document.createElement('img');
                img.alt = yemek.isim;
                akilliGorselYukle(img, dosyaGrubu);
                modalGallery.appendChild(img);
            });

            modalOverlay.classList.add('active');
        }

        // Tekli Büyük Görünüm Modalı (Gezilecek Yerler & Galeri)
        function openSingleModal(oge) {
            modalTag.style.display = 'none';
            modalTitle.textContent = oge.baslik;
            modalBodyText.innerHTML = `<p>${oge.aciklama}</p>`;
            modalHighlights.style.display = 'none';

            modalGallery.style.display = 'grid';
            modalGallery.className = 'detail-gallery single-view';
            modalGallery.innerHTML = '';

            const img = document.createElement('img');
            img.alt = oge.baslik;
            akilliGorselYukle(img, oge.dosyalar);
            modalGallery.appendChild(img);

            modalOverlay.classList.add('active');
        }

        closeBtn.addEventListener('click', () => {
            modalOverlay.classList.remove('active');
        });

        modalOverlay.addEventListener('click', (e) => {
            if (e.target === modalOverlay) {
                modalOverlay.classList.remove('active');
            }
        });

        // Kaydırma sırasında aktif menü başlığını işaretle
        const sections = document.querySelectorAll('.portal-section');
        const navLinks = document.querySelectorAll('.nav-links a');

        window.addEventListener('scroll', () => {
            let current = '';
            sections.forEach(section => {
                const sectionTop = section.offsetTop - 130;
                if (window.scrollY >= sectionTop) {
                    current = section.getAttribute('id');
                }
            });

            navLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === '#' + current) {
                    link.classList.add('active');
                }
            });
        });
    </script>
</body>
</html>
