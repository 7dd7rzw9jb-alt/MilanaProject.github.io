<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Дерзкие и Модные — Гид по стилю и этикету</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700;900&display=swap');

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            font-family: 'Montserrat', sans-serif;
            background: #ff1493;
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* ===== НАВИГАЦИЯ ===== */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 20, 147, 0.95);
            backdrop-filter: blur(10px);
            padding: 12px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            box-shadow: 0 4px 20px rgba(0,0,0,0.2);
        }

        .nav-logo {
            font-size: 1.3rem;
            font-weight: 900;
            color: #ffd700;
            text-shadow: 2px 2px 0 #000;
        }

        .nav-links {
            display: flex;
            gap: 15px;
            list-style: none;
            flex-wrap: wrap;
        }

        .nav-links a {
            color: #fff;
            text-decoration: none;
            font-weight: 700;
            font-size: 0.85rem;
            transition: all 0.3s;
            padding: 5px 12px;
            border-radius: 20px;
        }

        .nav-links a:hover {
            background: #ffd700;
            color: #000;
        }

        /* ===== HERO ===== */
        .hero {
            width: 100%;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            background: linear-gradient(135deg, #ff1493 0%, #ff69b4 50%, #ff1493 100%);
            padding: 80px 20px 20px;
        }

        .hero-frame {
            position: relative;
            width: 90%;
            max-width: 650px;
            aspect-ratio: 1;
            background: linear-gradient(145deg, #ff3da8, #ff1493);
            border-radius: 40px;
            border: 6px solid #ff0080;
            box-shadow: 0 0 30px rgba(255, 20, 147, 0.5), inset 0 0 30px rgba(255,255,255,0.1);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 50px 40px;
        }

        .decor-top, .decor-bottom {
            position: absolute;
            left: 20px; right: 20px;
            display: flex;
            justify-content: space-around;
            align-items: center;
            z-index: 2;
        }
        .decor-top { top: 10px; }
        .decor-bottom { bottom: 10px; }

        .decor-left, .decor-right {
            position: absolute;
            top: 20px; bottom: 20px;
            display: flex;
            flex-direction: column;
            justify-content: space-around;
            align-items: center;
            z-index: 2;
        }
        .decor-left { left: 10px; }
        .decor-right { right: 10px; }

        .heart, .star {
            font-size: 2rem;
            filter: drop-shadow(0 2px 4px rgba(0,0,0,0.2));
            animation: pulse 2s ease-in-out infinite;
            cursor: pointer;
            transition: transform 0.3s;
        }
        .heart:hover, .star:hover { transform: scale(1.4) rotate(15deg); }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.15); }
        }

        .arrow {
            font-size: 3.5rem;
            color: #ffd700;
            text-shadow: 0 3px 6px rgba(0,0,0,0.3);
            animation: bounce 1.5s ease-in-out infinite;
            z-index: 2;
        }
        .arrow-down { animation-delay: 0s; }
        .arrow-up { animation-delay: 0.75s; }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .hero-title {
            font-size: 3rem;
            font-weight: 900;
            color: #000;
            text-align: center;
            text-shadow: 3px 3px 0 #ff69b4, 0 4px 8px rgba(0,0,0,0.2);
            z-index: 2;
            line-height: 1.2;
        }
        .hero-title span { display: block; font-size: 3.5rem; }

        .hero-subtitle {
            color: #fff;
            font-size: 1.1rem;
            font-weight: 700;
            text-align: center;
            margin-top: 15px;
            z-index: 2;
            text-shadow: 1px 1px 0 rgba(0,0,0,0.3);
        }

        /* ===== ОБЩИЕ СТИЛИ СЕКЦИЙ ===== */
        section { padding: 80px 20px; }

        .section-title {
            text-align: center;
            font-size: 2.2rem;
            font-weight: 900;
            color: #fff;
            margin-bottom: 15px;
            text-shadow: 3px 3px 0 rgba(0,0,0,0.2);
        }

        .section-subtitle {
            text-align: center;
            color: rgba(255,255,255,0.85);
            font-size: 1.05rem;
            margin-bottom: 50px;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        /* ===== ПРАВИЛА СТИЛЯ (КЛИКАБЕЛЬНЫЕ) ===== */
        .rules { background: linear-gradient(180deg, #ff1493, #e91e8c); }

        .rules-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            max-width: 1100px;
            margin: 0 auto;
        }

        .rule-card {
            background: rgba(255,255,255,0.15);
            backdrop-filter: blur(10px);
            border-radius: 25px;
            padding: 30px;
            border: 2px solid rgba(255,255,255,0.3);
            transition: all 0.4s;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .rule-card::before {
            content: '👁️ Нажми, чтобы посмотреть';
            position: absolute;
            bottom: 10px;
            right: 15px;
            font-size: 0.75rem;
            color: rgba(255,255,255,0.6);
            font-weight: 600;
        }

        .rule-card:hover {
            transform: translateY(-8px);
            background: rgba(255,255,255,0.25);
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            border-color: #ffd700;
        }

        .rule-number {
            display: inline-block;
            background: #ffd700;
            color: #000;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            text-align: center;
            line-height: 40px;
            font-weight: 900;
            font-size: 1.2rem;
            margin-bottom: 15px;
        }

        .rule-card h3 { color: #ffd700; font-size: 1.3rem; margin-bottom: 10px; }
        .rule-card p { color: #fff; font-size: 0.95rem; line-height: 1.7; }

        .rule-card .rule-preview {
            display: flex; gap: 8px; margin-top: 15px; flex-wrap: wrap;
        }
        .rule-card .rule-preview span {
            background: rgba(255,215,0,0.2);
            padding: 4px 12px;
            border-radius: 15px;
            font-size: 0.8rem;
            color: #ffd700;
            font-weight: 600;
        }

        /* ===== МОДАЛЬНОЕ ОКНО ===== */
        .modal-overlay {
            display: none;
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            background: rgba(0,0,0,0.7);
            backdrop-filter: blur(5px);
            z-index: 2000;
            justify-content: center;
            align-items: center;
            padding: 20px;
            animation: fadeIn 0.3s ease;
        }
        .modal-overlay.active { display: flex; }

        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        .modal {
            background: linear-gradient(145deg, #ff3da8, #ff1493);
            border-radius: 30px;
            max-width: 700px;
            width: 100%;
            max-height: 85vh;
            overflow-y: auto;
            padding: 40px;
            position: relative;
            border: 4px solid #ffd700;
            box-shadow: 0 0 50px rgba(255, 20, 147, 0.5);
            animation: slideUp 0.4s ease;
        }

        @keyframes slideUp {
            from { transform: translateY(50px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        .modal-close {
            position: absolute;
            top: 15px; right: 20px;
            font-size: 2rem;
            color: #fff;
            cursor: pointer;
            background: rgba(0,0,0,0.3);
            width: 45px; height: 45px;
            border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            transition: all 0.3s;
            border: none;
            font-family: 'Montserrat', sans-serif;
        }
        .modal-close:hover {
            background: #ffd700; color: #000; transform: rotate(90deg);
        }

        .modal h2 {
            color: #ffd700; font-size: 1.8rem; margin-bottom: 20px;
            text-shadow: 2px 2px 0 rgba(0,0,0,0.3);
        }
        .modal-description {
            color: #fff; font-size: 1.05rem; line-height: 1.8; margin-bottom: 25px;
        }
        .modal-section-title {
            color: #ffd700; font-size: 1.2rem; font-weight: 900;
            margin: 20px 0 12px; text-transform: uppercase; letter-spacing: 1px;
        }

        .outfit-showcase {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
            gap: 15px; margin: 15px 0;
        }
        .outfit-item {
            background: rgba(255,255,255,0.15);
            border-radius: 20px; padding: 20px 15px; text-align: center;
            border: 2px solid rgba(255,255,255,0.3);
            transition: all 0.3s;
        }
        .outfit-item:hover {
            transform: scale(1.05); background: rgba(255,255,255,0.25); border-color: #ffd700;
        }
        .outfit-item .item-emoji { font-size: 3rem; margin-bottom: 8px; display: block; }
        .outfit-item .item-name { color: #fff; font-size: 0.85rem; font-weight: 700; }
        .outfit-item .item-tip { color: rgba(255,255,255,0.7); font-size: 0.75rem; margin-top: 5px; }

        .modal-tips li {
            color: #fff; font-size: 0.95rem; line-height: 1.8; list-style: none;
            padding-left: 25px; position: relative;
        }
        .modal-tips li::before { content: '✨'; position: absolute; left: 0; }

        .modal-dont li {
            color: #ff6b6b; font-size: 0.95rem; line-height: 1.8; list-style: none;
            padding-left: 25px; position: relative;
        }
        .modal-dont li::before { content: '❌'; position: absolute; left: 0; }
        .modal-dont {
            background: rgba(255,0,0,0.15); border: 1px solid rgba(255,100,100,0.4);
            border-radius: 20px; padding: 20px; margin: 15px 0;
        }

        .modal-example {
            background: rgba(0,230,118,0.15); border: 1px solid rgba(0,230,118,0.4);
            border-radius: 20px; padding: 20px; margin: 15px 0;
        }
        .modal-example p {
            color: #00e676; font-size: 0.95rem; font-weight: 600; line-height: 1.7;
        }
        .modal-example p::before { content: '✅ '; }

        /* ===== СОЧЕТАНИЯ ===== */
        .combos { background: linear-gradient(180deg, #e91e8c, #d4177a); }
        .combos-grid {
            display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 25px; max-width: 1100px; margin: 0 auto;
        }
        .combo-card {
            background: rgba(255,255,255,0.15); backdrop-filter: blur(10px);
            border-radius: 25px; padding: 30px; border: 2px solid rgba(255,255,255,0.3);
            transition: all 0.4s; cursor: pointer;
        }
        .combo-card:hover {
            transform: translateY(-8px) scale(1.02);
            background: rgba(255,255,255,0.25); border-color: #ffd700;
        }
        .combo-header { display: flex; align-items: center; gap: 15px; margin-bottom: 15px; }
        .combo-emoji { font-size: 3rem; }
        .combo-card h3 { color: #ffd700; font-size: 1.2rem; }
        .combo-tag {
            display: inline-block; background: rgba(255,215,0,0.3); color: #ffd700;
            padding: 3px 12px; border-radius: 15px; font-size: 0.8rem; font-weight: 700; margin-bottom: 12px;
        }
        .combo-card p { color: #fff; font-size: 0.95rem; line-height: 1.7; margin-bottom: 12px; }
        .combo-items { display: flex; flex-wrap: wrap; gap: 8px; }
        .combo-item {
            background: rgba(255,255,255,0.2); padding: 5px 14px; border-radius: 20px;
            color: #fff; font-size: 0.85rem; font-weight: 600;
        }

        /* ===== ЦВЕТОВЫЕ СОЧЕТАНИЯ ===== */
        .colors { background: linear-gradient(180deg, #d4177a, #c01070); }
        .colors-grid {
            display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px; max-width: 1100px; margin: 0 auto;
        }
        .color-card {
            border-radius: 25px; padding: 30px; text-align: center;
            transition: all 0.4s; cursor: pointer; border: 3px solid rgba(255,255,255,0.3);
        }
        .color-card:hover { transform: scale(1.05); box-shadow: 0 20px 40px rgba(0,0,0,0.3); }
        .color-palette { display: flex; justify-content: center; gap: 10px; margin-bottom: 15px; }
        .color-swatch {
            width: 50px; height: 50px; border-radius: 50%; border: 3px solid #fff;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }
        .color-card h3 {
            color: #fff; font-size: 1.2rem; margin-bottom: 8px;
            text-shadow: 2px 2px 0 rgba(0,0,0,0.3);
        }
        .color-card p { color: rgba(255,255,255,0.9); font-size: 0.9rem; }

        /* ===== ТИПЫ ФИГУР ===== */
        .figures { background: linear-gradient(180deg, #c01070, #a00d60); }
        .figures-grid {
            display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px; max-width: 1100px; margin: 0 auto;
        }
        .figure-card {
            background: rgba(255,255,255,0.12); backdrop-filter: blur(10px);
            border-radius: 25px; padding: 30px; text-align: center;
            border: 2px solid rgba(255,255,255,0.25); transition: all 0.4s;
        }
        .figure-card:hover { transform: translateY(-8px); background: rgba(255,255,255,0.22); }
        .figure-emoji { font-size: 3.5rem; margin-bottom: 10px; }
        .figure-card h3 { color: #ffd700; font-size: 1.2rem; margin-bottom: 10px; }
        .figure-card .wear { color: #00e676; font-size: 0.9rem; margin-bottom: 8px; font-weight: 600; }
        .figure-card .avoid { color: #ff6b6b; font-size: 0.9rem; font-weight: 600; }
        .figure-card p { color: #fff; font-size: 0.85rem; line-height: 1.6; margin-top: 8px; }

        /* ===== ЭТИКЕТ (НОВАЯ СЕКЦИЯ) ===== */
        .etiquette {
            background: linear-gradient(180deg, #a00d60, #7a0a4a);
        }
        .etiquette-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            max-width: 1100px;
            margin: 0 auto;
        }
        .etiquette-card {
            background: rgba(255, 215, 0, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 25px;
            padding: 30px;
            border: 2px solid rgba(255, 215, 0, 0.4);
            transition: all 0.4s;
        }
        .etiquette-card:hover {
            transform: translateY(-8px);
            background: rgba(255, 215, 0, 0.2);
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
        }
        .etiquette-icon { font-size: 3rem; margin-bottom: 15px; display: block; }
        .etiquette-card h3 {
            color: #ffd700; font-size: 1.3rem; margin-bottom: 12px; font-weight: 900;
        }
        .etiquette-card p {
            color: #fff; font-size: 0.95rem; line-height: 1.7;
        }
        .etiquette-card .highlight {
            color: #ff6b6b; font-weight: 700;
        }

        /* ===== КВИЗ ===== */
        .quiz { background: linear-gradient(180deg, #7a0a4a, #5a0636); }
        .quiz-container {
            max-width: 600px; margin: 0 auto;
            background: rgba(255,255,255,0.15); backdrop-filter: blur(10px);
            border-radius: 30px; padding: 40px; border: 2px solid rgba(255,255,255,0.3);
        }
        .quiz-question { color: #fff; font-size: 1.2rem; font-weight: 700; margin-bottom: 25px; text-align: center; }
        .quiz-options { display: flex; flex-direction: column; gap: 12px; }
        .quiz-option {
            padding: 15px 25px; background: rgba(255,255,255,0.2);
            border: 2px solid rgba(255,255,255,0.4); border-radius: 15px;
            color: #fff; font-size: 1rem; font-weight: 600; cursor: pointer;
            transition: all 0.3s; text-align: center; font-family: 'Montserrat', sans-serif;
        }
        .quiz-option:hover { background: #ffd700; color: #000; border-color: #ffd700; transform: scale(1.03); }
        .quiz-option.correct { background: #00e676; border-color: #00e676; color: #000; }
        .quiz-option.wrong { background: #ff1744; border-color: #ff1744; }
        .quiz-score { text-align: center; color: #fff; font-size: 1rem; margin-top: 15px; }
        .quiz-result { text-align: center; color: #ffd700; font-size: 1.4rem; font-weight: 900; display: none; }

        /* ===== ПОДПИСКА ===== */
        .subscribe { background: linear-gradient(180deg, #5a0636, #4a052c); text-align: center; }
        .subscribe-form {
            max-width: 500px; margin: 0 auto; display: flex;
            gap: 10px; flex-wrap: wrap; justify-content: center;
        }
        .subscribe-form input {
            flex: 1; min-width: 250px; padding: 15px 25px; border-radius: 30px;
            border: 3px solid #ffd700; font-size: 1rem; font-family: 'Montserrat', sans-serif;
            outline: none; background: rgba(255,255,255,0.9);
        }
        .subscribe-form button {
            padding: 15px 35px; border-radius: 30px; border: none;
            background: #ffd700; color: #000; font-size: 1rem; font-weight: 900;
            font-family: 'Montserrat', sans-serif; cursor: pointer; transition: all 0.3s;
        }
        .subscribe-form button:hover { background: #fff; transform: scale(1.05); }

        /* ===== ФУТЕР ===== */
        footer {
            background: #3d0425;
            padding: 30px;
            text-align: center;
            color: rgba(255,255,255,0.7);
            font-size: 0.9rem;
        }
        footer .footer-hearts { font-size: 1.5rem; margin-bottom: 10px; }

        /* ===== ПЛАВАЮЩИЕ ЭЛЕМЕНТЫ ===== */
        .floating {
            position: fixed; pointer-events: none; z-index: 999;
            animation: floatUp 4s ease-in forwards; font-size: 2rem;
        }
        @keyframes floatUp {
            0% { opacity: 1; transform: translateY(0) rotate(0deg); }
            100% { opacity: 0; transform: translateY(-400px) rotate(360deg); }
        }

        /* ===== АДАПТИВНОСТЬ ===== */
        @media (max-width: 768px) {
            .hero-title { font-size: 2rem; }
            .hero-title span { font-size: 2.5rem; }
            .nav-links { gap: 8px; }
            .nav-links a { font-size: 0.75rem; padding: 4px 8px; }
            .section-title { font-size: 1.7rem; }
            .hero-frame { padding: 40px 25px; }
            .heart, .star { font-size: 1.4rem; }
            .arrow { font-size: 2.5rem; }
            .combos-grid, .etiquette-grid { grid-template-columns: 1fr; }
            .modal { padding: 25px; }
            .modal h2 { font-size: 1.4rem; }
            .outfit-showcase { grid-template-columns: repeat(2, 1fr); }
        }

        ::-webkit-scrollbar { width: 10px; }
        ::-webkit-scrollbar-track { background: #ff1493; }
        ::-webkit-scrollbar-thumb { background: #ffd700; border-radius: 5px; }
    </style>
</head>
<body>

    <!-- Навигация -->
    <nav>
        <div class="nav-logo">💖 ДЕРЗКИЕ И МОДНЫЕ</div>
        <ul class="nav-links">
            <li><a href="#rules">Правила</a></li>
            <li><a href="#combos">Сочетания</a></li>
            <li><a href="#colors">Цвета</a></li>
            <li><a href="#figures">Фигура</a></li>
            <li><a href="#etiquette">Этикет</a></li>
            <li><a href="#quiz">Квиз</a></li>
        </ul>
    </nav>

    <!-- Hero -->
    <section class="hero" id="home">
        <div class="hero-frame">
            <div class="decor-top">
                <span class="heart">❤️</span><span class="star">⭐</span>
                <span class="heart">❤️</span><span class="heart">❤️</span>
                <span class="heart">❤️</span><span class="star">⭐</span>
                <span class="heart">❤️</span>
            </div>
            <div class="decor-left">
                <span class="star">⭐</span><span class="heart">❤️</span>
                <span class="star">⭐</span><span class="heart">❤️</span>
                <span class="star">⭐</span><span class="heart">❤️</span>
            </div>
            <div class="decor-right">
                <span class="star">⭐</span><span class="heart">❤️</span>
                <span class="star">⭐</span><span class="heart">❤️</span>
                <span class="star">⭐</span><span class="heart">❤️</span>
            </div>
            <div class="decor-bottom">
                <span class="heart">❤️</span><span class="star">⭐</span>
                <span class="heart">❤️</span><span class="heart">❤️</span>
                <span class="heart">❤️</span><span class="star">⭐</span>
                <span class="heart">❤️</span>
            </div>

            <div class="arrow arrow-down">⬇️</div>
            <h1 class="hero-title">дерзкие<span>и модные</span></h1>
            <div class="arrow arrow-up">⬆️</div>
            <p class="hero-subtitle">Твой гид по стилю, моде и настоящим манерам 💅</p>
        </div>
    </section>

    <!-- Правила стиля (КЛИКАБЕЛЬНЫЕ) -->
    <section class="rules" id="rules">
        <h2 class="section-title">👗 Как красиво одеваться</h2>
        <p class="section-subtitle">Нажми на карточку — и посмотри подробный разбор с примерами одежды</p>
        <div class="rules-grid">
            <div class="rule-card" onclick="openModal(0)">
                <div class="rule-number">1</div>
                <h3>Правило трёх цветов</h3>
                <p>В одном образе не должно быть больше 3 основных цветов. Это делает look собранным.</p>
                <div class="rule-preview"><span>👕 Верх</span><span>👖 Низ</span><span>👟 Обувь</span></div>
            </div>
            <div class="rule-card" onclick="openModal(1)">
                <div class="rule-number">2</div>
                <h3>Баланс объёмов</h3>
                <p>Если верх объёмный — низ должен быть узким. И наоборот. Гармоничный силуэт.</p>
                <div class="rule-preview"><span>🧥 Оверсайз</span><span>👖 Скинни</span></div>
            </div>
            <div class="rule-card" onclick="openModal(2)">
                <div class="rule-number">3</div>
                <h3>Акцент на одно</h3>
                <p>Выбери одну «звезду» образа. Остальное — фон. Стильно, а не перегружено.</p>
                <div class="rule-preview"><span>💎 Акцент</span><span>🎨 Фон</span></div>
            </div>
            <div class="rule-card" onclick="openModal(3)">
                <div class="rule-number">4</div>
                <h3>Посадка решает всё</h3>
                <p>Даже дорогая вещь выглядит дёшево, если плохо сидит. Подгоняй по фигуре.</p>
                <div class="rule-preview"><span>✂️ Портной</span><span>📏 Размер</span></div>
            </div>
            <div class="rule-card" onclick="openModal(4)">
                <div class="rule-number">5</div>
                <h3>Слой — это стиль</h3>
                <p>Многослойность добавляет глубину. Футболка + рубашка + пиджак.</p>
                <div class="rule-preview"><span>👕 Слой 1</span><span>👔 Слой 2</span><span>🧥 Слой 3</span></div>
            </div>
            <div class="rule-card" onclick="openModal(5)">
                <div class="rule-number">6</div>
                <h3>Обувь задаёт тон</h3>
                <p>Один и тот же наряд с кедами и на каблуках — два разных образа.</p>
                <div class="rule-preview"><span>👟 Кеды</span><span>👠 Каблуки</span><span>👢 Ботинки</span></div>
            </div>
            <div class="rule-card" onclick="openModal(6)">
                <div class="rule-number">7</div>
                <h3>Уверенность — лучший аксессуар</h3>
                <p>Носи то, в чём чувствуешь себя круто. Стиль — это самовыражение.</p>
                <div class="rule-preview"><span>💃 Стиль</span><span>🔥 Дерзость</span></div>
            </div>
        </div>
    </section>

    <!-- МОДАЛЬНЫЕ ОКНА -->
    <div class="modal-overlay" id="modal-overlay" onclick="closeModalOutside(event)">
        <div class="modal" id="modal-content">
            <button class="modal-close" onclick="closeModal()">✕</button>
            <div id="modal-body"></div>
        </div>
    </div>

    <!-- Модные сочетания -->
    <section class="combos" id="combos">
        <h2 class="section-title">🔥 Модные сочетания 2026</h2>
        <p class="section-subtitle">Проверенные комбинации, которые всегда работают</p>
        <div class="combos-grid">
            <div class="combo-card">
                <div class="combo-header"><span class="combo-emoji">👖</span><h3>Джинсы + Пиджак</h3></div>
                <span class="combo-tag">✨ Классика</span>
                <p>Прямые джинсы + оверсайз пиджак + белая футболка. Идеально для города.</p>
                <div class="combo-items"><span class="combo-item">👖 Прямые джинсы</span><span class="combo-item">🧥 Пиджак</span><span class="combo-item">👟 Кеды</span></div>
            </div>
            <div class="combo-card">
                <div class="combo-header"><span class="combo-emoji">👗</span><h3>Платье + Кроссовки</h3></div>
                <span class="combo-tag">🌸 Нежно и дерзко</span>
                <p>Лёгкое платье-миди с массивными кроссовками — тренд, который не сдаёт позиций.</p>
                <div class="combo-items"><span class="combo-item">👗 Платье миди</span><span class="combo-item">👟 Кроссовки</span><span class="combo-item">👜 Мини-сумка</span></div>
            </div>
            <div class="combo-card">
                <div class="combo-header"><span class="combo-emoji">🧥</span><h3>Кожанка + Платье</h3></div>
                <span class="combo-tag">🔥 Дерзкий микс</span>
                <p>Грубая косуха + нежное платье = идеальный контраст. Добавь ботинки.</p>
                <div class="combo-items"><span class="combo-item">🧥 Косуха</span><span class="combo-item">👗 Шёлковое платье</span><span class="combo-item">👢 Ботинки</span></div>
            </div>
            <div class="combo-card">
                <div class="combo-header"><span class="combo-emoji">👚</span><h3>Кроп-топ + Брюки</h3></div>
                <span class="combo-tag">💃 Трендово</span>
                <p>Укороченный топ + брюки с высокой талией. Открываем талию — удлиняем ноги.</p>
                <div class="combo-items"><span class="combo-item">👚 Кроп-топ</span><span class="combo-item">👖 Брюки палаццо</span><span class="combo-item">👟 Кеды</span></div>
            </div>
        </div>
    </section>

    <!-- Цветовые сочетания -->
    <section class="colors" id="colors">
        <h2 class="section-title">🎨 Цветовые сочетания</h2>
        <p class="section-subtitle">Палитры, которые всегда выглядят дорого и стильно</p>
        <div class="colors-grid">
            <div class="color-card" style="background: linear-gradient(135deg, #1a1a2e, #16213e);">
                <div class="color-palette">
                    <div class="color-swatch" style="background: #1a1a2e;"></div>
                    <div class="color-swatch" style="background: #e94560;"></div>
                    <div class="color-swatch" style="background: #fff;"></div>
                </div>
                <h3>Чёрный + Красный + Белый</h3>
                <p>Классическое дерзкое сочетание. Всегда эффектно!</p>
            </div>
            <div class="color-card" style="background: linear-gradient(135deg, #f5f5dc, #d4a574);">
                <div class="color-palette">
                    <div class="color-swatch" style="background: #f5f5dc;"></div>
                    <div class="color-swatch" style="background: #d4a574;"></div>
                    <div class="color-swatch" style="background: #8b7355;"></div>
                </div>
                <h3>Бежевый + Карамель</h3>
                <p>«Тихая роскошь». Нежно, дорого, универсально.</p>
            </div>
            <div class="color-card" style="background: linear-gradient(135deg, #ff69b4, #ffd700);">
                <div class="color-palette">
                    <div class="color-swatch" style="background: #ff69b4;"></div>
                    <div class="color-swatch" style="background: #ffd700;"></div>
                    <div class="color-swatch" style="background: #fff;"></div>
                </div>
                <h3>Розовый + Жёлтый</h3>
                <p>Ярко и жизнерадостно! Идеально для лета.</p>
            </div>
        </div>
    </section>

    <!-- Типы фигур -->
    <section class="figures" id="figures">
        <h2 class="section-title">👙 Одежда по типу фигуры</h2>
        <p class="section-subtitle">Подчёркивай достоинства — скрывай то, что не нравится</p>
        <div class="figures-grid">
            <div class="figure-card">
                <div class="figure-emoji">⏳</div>
                <h3>Песочные часы</h3>
                <div class="wear">✅ Пояс, приталенные платья</div>
                <div class="avoid">❌ Бесформенные оверсайз вещи</div>
                <p>Подчёркивай талию — это твоё главное достоинство!</p>
            </div>
            <div class="figure-card">
                <div class="figure-emoji">🍐</div>
                <h3>Груша</h3>
                <div class="wear">✅ А-силуэт, яркий верх</div>
                <div class="avoid">❌ Обтягивающие юбки</div>
                <p>Переноси акцент на верх: интересные блузы, ожерелья.</p>
            </div>
            <div class="figure-card">
                <div class="figure-emoji">📏</div>
                <h3>Прямоугольник</h3>
                <div class="wear">✅ Пояса, баски, многослойность</div>
                <div class="avoid">❌ Прямые платья без акцентов</div>
                <p>Создавай иллюзию талии с помощью кроя и аксессуаров.</p>
            </div>
        </div>
    </section>

    <!-- ===== ЭТИКЕТ (НОВАЯ СЕКЦИЯ) ===== -->
    <section class="etiquette" id="etiquette">
        <h2 class="section-title">👑 Истинный стиль — это этикет</h2>
        <p class="section-subtitle">Дерзость — это уверенность в себе, а не грубость. Красивая одежда не спасёт плохие манеры.</p>
        
        <div class="etiquette-grid">
            <div class="etiquette-card">
                <span class="etiquette-icon">🚫</span>
                <h3>Не материться</h3>
                <p>Красивая, грамотная речь — это <span class="highlight">главный аксессуар</span>, который нельзя купить за деньги. Сленг, крик и мат мгновенно удешевляют любой, даже самый дорогой дизайнерский образ. Будь яркой в мыслях, а не в выражениях.</p>
            </div>

            <div class="etiquette-card">
                <span class="etiquette-icon">🐒</span>
                <h3>Не обезьянничать</h3>
                <p>Слепо копировать чужой стиль, поведение или манеру речи — не модно. Быть дешёвой копией кого-то другого — это провал. <span class="highlight">Будь оригиналом.</span> Вдохновляйся, адаптируй, но всегда добавляй свою уникальную изюминку.</p>
            </div>

            <div class="etiquette-card">
                <span class="etiquette-icon">🤝</span>
                <h3>Уважать окружающих</h3>
                <p>Настоящая дерзость не имеет ничего общего с хамством. Можно быть громкой, яркой и заметной, но при этом <span class="highlight">вежливой и тактичной</span>. Уважение к другим (и к себе) — основа высокого стиля.</p>
            </div>

            <div class="etiquette-card">
                <span class="etiquette-icon">📱</span>
                <h3>Цифровой этикет</h3>
                <p>Не сиди в телефоне во время живого разговора. Не публикуй чужие фото без разрешения. Твоё внимание и уважение к чужим границам <span class="highlight">стоят дороже</span> любого лайка в соцсетях.</p>
            </div>

            <div class="etiquette-card">
                <span class="etiquette-icon">👑</span>
                <h3>Королевские манеры</h3>
                <p>Прямая спина, плавные движения, зрительный контакт при разговоре, «спасибо» и «пожалуйста». Это <span class="highlight">абсолютно бесплатно</span>, но делает твой образ дороже на миллион.</p>
            </div>

            <div class="etiquette-card">
                <span class="etiquette-icon">🧹</span>
                <h3>Чистота и опрятность</h3>
                <p>Мятая одежда, грязная обувь или неухоженные волосы перечёркивают любой модный лук. <span class="highlight">Стиль начинается с базовой гигиены</span> и ухода за своими вещами. Гладь рубашки и чисти кроссовки!</p>
            </div>
        </div>
    </section>

    <!-- Квиз -->
    <section class="quiz" id="quiz">
        <h2 class="section-title">🧠 Проверь свой стиль и этикет</h2>
        <p class="section-subtitle">Узнай, насколько хорошо ты разбираешься в моде и манерах!</p>
        <div class="quiz-container">
            <div id="quiz-content">
                <div class="quiz-question" id="question"></div>
                <div class="quiz-options" id="options"></div>
                <div class="quiz-score" id="score"></div>
            </div>
            <div class="quiz-result" id="result"></div>
        </div>
    </section>

    <!-- Подписка -->
    <section class="subscribe" id="subscribe">
        <h2 class="section-title">💌 Будь в тренде!</h2>
        <p class="section-subtitle">Получай модные советы и правила этикета каждую неделю</p>
        <form class="subscribe-form" onsubmit="handleSubscribe(event)">
            <input type="email" placeholder="твой@email.com" required>
            <button type="submit">Подписаться 💖</button>
        </form>
    </section>

    <!-- Футер -->
    <footer>
        <div class="footer-hearts">❤️ ⭐ ❤️ ⭐ ❤️</div>
        <p>© 2026 Дерзкие и Модные. Все права защищены. Помни: стиль — это то, как ты себя ведёшь, а не только то, что на тебе надето. 💖</p>
    </footer>

    <script>
        // ===== ДАННЫЕ МОДАЛЬНЫХ ОКОН =====
        const rulesData = [
            {
                title: "🎨 Правило трёх цветов",
                description: "Главное правило стильного образа: не больше 3 основных цветов. Это делает твой look собранным, дорогим и продуманным.",
                outfits: [
                    { emoji: "👕", name: "Белая футболка", tip: "Базовый цвет" },
                    { emoji: "👖", name: "Синие джинсы", tip: "Основной цвет" },
                    { emoji: "👜", name: "Красная сумка", tip: "Акцент" },
                    { emoji: "👟", name: "Белые кеды", tip: "Повтор базы" }
                ],
                tips: ["Основной цвет — 60% образа", "Дополнительный цвет — 30%", "Акцентный цвет — 10%", "Нейтральные (белый, чёрный) не считаются!"],
                donts: ["Не смешивай 4+ ярких цвета", "Не используй два одинаково ярких акцента"],
                example: "Белая рубашка + синие джинсы + красные туфли = идеальный баланс 3 цветов."
            },
            {
                title: "⚖️ Баланс объёмов",
                description: "Золотое правило силуэта: если одна часть образа объёмная, другая должна быть узкой.",
                outfits: [
                    { emoji: "🧥", name: "Оверсайз пиджак", tip: "Объёмный верх" },
                    { emoji: "👖", name: "Скинни джинсы", tip: "Узкий низ" },
                    { emoji: "👚", name: "Облегающий топ", tip: "Узкий верх" },
                    { emoji: "👗", name: "Юбка-палаццо", tip: "Объёмный низ" }
                ],
                tips: ["Оверсайз свитер + skinny джинсы = классика", "Облегающий топ + широкие брюки = тренд"],
                donts: ["Не носи оверсайз верх + оверсайз низ (если это не intentional look)", "Не сочетай skinny + skinny"],
                example: "Оверсайз свитер молочного цвета + чёрные skinny джинсы + белые кеды."
            },
            {
                title: "⭐ Акцент на одно",
                description: "В каждом образе должна быть одна «звезда» — вещь, которая привлекает внимание. Всё остальное служит фоном.",
                outfits: [
                    { emoji: "👗", name: "Яркое платье", tip: "Звезда образа" },
                    { emoji: "👠", name: "Нюдовые туфли", tip: "Фон" },
                    { emoji: "👜", name: "Мини-сумка", tip: "Фон" },
                    { emoji: "💍", name: "Минимум украшений", tip: "Фон" }
                ],
                tips: ["Яркая юбка + нейтральный верх = юбка звезда", "Эффектные серьги + простой наряд = серьги звезда"],
                donts: ["Не надевай яркое платье + яркие туфли + яркую сумку", "Не используй 2+ принта одновременно"],
                example: "Красное платье-миди + бежевые туфли-лодочки + маленькая бежевая сумка."
            },
            {
                title: "✂️ Посадка решает всё",
                description: "Даже самая дорогая вещь будет выглядеть дёшево, если она плохо сидит. Портной — твой лучший друг!",
                outfits: [
                    { emoji: "👔", name: "Рубашка по фигуре", tip: "Не висит мешком" },
                    { emoji: "👖", name: "Джинсы нужной длины", tip: "Не собираются внизу" },
                    { emoji: "🧥", name: "Пиджак в плечах", tip: "Шов ровно на плече" }
                ],
                tips: ["Плечевой шов пиджака должен быть ровно на плече", "Джинсы не должны собираться гармошкой внизу"],
                donts: ["Не покупай вещь «на вырост»", "Не игнорируй портного — подгонка стоит копейки"],
                example: "Джинсы за 3000₽, подогнанные по длине, выглядят дороже джинсов за 15000₽, которые собираются внизу."
            },
            {
                title: "🥞 Слой — это стиль",
                description: "Многослойность добавляет образу глубину, сложность и делает его интересным.",
                outfits: [
                    { emoji: "👕", name: "Футболка", tip: "Базовый слой" },
                    { emoji: "👔", name: "Рубашка поверх", tip: "Второй слой" },
                    { emoji: "🧥", name: "Пиджак/пальто", tip: "Третий слой" }
                ],
                tips: ["Тонкий слой под толстый", "Играй с длиной: каждый слой чуть длиннее", "Контраст текстур"],
                donts: ["Не надевай 3 объёмных слоя", "Не используй слишком много принтов в слоях"],
                example: "Белая футболка + расстёгнутая голубая рубашка + бежевый тренч."
            },
            {
                title: "👟 Обувь задаёт тон",
                description: "Обувь — это фундамент образа. Один и тот же наряд с разными туфлями рассказывает разные истории.",
                outfits: [
                    { emoji: "👟", name: "Кроссовки", tip: "Кэжуал" },
                    { emoji: "👠", name: "Каблуки", tip: "Элегантность" },
                    { emoji: "👢", name: "Ботинки", tip: "Дерзость" }
                ],
                tips: ["Платье + кроссовки = расслабленный стиль", "Джинсы + туфли на каблуке = вечерний выход"],
                donts: ["Не выбирай обувь только по красоте — дискомфорт виден", "Не забывай ухаживать за обувью"],
                example: "Чёрное платье: с кедами — на прогулку, с лодочками — на свидание, с ботинками — на концерт."
            },
            {
                title: "💃 Уверенность — лучший аксессуар",
                description: "Самое важное правило: носи то, в чём чувствуешь себя потрясающе. Мода — это про самовыражение.",
                outfits: [
                    { emoji: "💃", name: "Твой стиль", tip: "Уникальный" },
                    { emoji: "🔥", name: "Дерзость", tip: "Внутренняя сила" },
                    { emoji: "😊", name: "Улыбка", tip: "Лучшее украшение" }
                ],
                tips: ["Носи то, что отражает твою личность", "Не гонись за трендами слепо", "Экспериментируй!"],
                donts: ["Не одевайся только ради других", "Не бойся выделяться"],
                example: "Самый стильный человек в комнате — тот, кто носит свою одежду с уверенностью и удовольствием."
            }
        ];

        // ===== МОДАЛЬНЫЕ ОКНА =====
        function openModal(index) {
            const data = rulesData[index];
            const modalBody = document.getElementById('modal-body');

            let outfitsHTML = data.outfits.map(item => `
                <div class="outfit-item">
                    <span class="item-emoji">${item.emoji}</span>
                    <div class="item-name">${item.name}</div>
                    <div class="item-tip">${item.tip}</div>
                </div>
            `).join('');

            let tipsHTML = data.tips.map(tip => `<li>${tip}</li>`).join('');
            let dontsHTML = data.donts.map(dont => `<li>${dont}</li>`).join('');

            modalBody.innerHTML = `
                <h2>${data.title}</h2>
                <p class="modal-description">${data.description}</p>
                <div class="modal-section-title">👗 Что надеть</div>
                <div class="outfit-showcase">${outfitsHTML}</div>
                <div class="modal-section-title">✨ Советы</div>
                <ul class="modal-tips">${tipsHTML}</ul>
                <div class="modal-section-title">🚫 Чего избегать</div>
                <ul class="modal-dont">${dontsHTML}</ul>
                <div class="modal-section-title">💡 Пример образа</div>
                <div class="modal-example"><p>${data.example}</p></div>
            `;

            document.getElementById('modal-overlay').classList.add('active');
            document.body.style.overflow = 'hidden';
        }

        function closeModal() {
            document.getElementById('modal-overlay').classList.remove('active');
            document.body.style.overflow = 'auto';
        }

        function closeModalOutside(e) {
            if (e.target === document.getElementById('modal-overlay')) closeModal();
        }

        document.addEventListener('keydown', (e) => { if (e.key === 'Escape') closeModal(); });

        // ===== КВИЗ =====
        const quizData = [
            { question: "Сколько основных цветов максимум должно быть в образе?", options: ["2", "3", "5", "Сколько хочешь"], correct: 1 },
            { question: "Что делать, если верх объёмный (оверсайз)?", options: ["Низ тоже объёмный", "Низ узкий", "Не важно"], correct: 1 },
            { question: "Что удешевляет образ больше всего?", options: ["Качественная ткань", "Огромные логотипы и грязная обувь", "Базовые цвета"], correct: 1 },
            { question: "Что является главным аксессуаром по правилам этикета?", options: ["Дорогие часы", "Красивая речь и уважение к другим", "Золотая цепь"], correct: 1 },
            { question: "Можно ли сидеть в телефоне во время живого разговора?", options: ["Да, это нормально", "Нет, это нарушение цифрового этикета", "Только если скучно"], correct: 1 }
        ];

        let currentQuestion = 0;
        let score = 0;
        let answered = false;

        function loadQuestion() {
            answered = false;
            const q = quizData[currentQuestion];
            document.getElementById('question').textContent = `Вопрос ${currentQuestion + 1}/${quizData.length}: ${q.question}`;
            
            const optionsDiv = document.getElementById('options');
            optionsDiv.innerHTML = '';
            
            q.options.forEach((opt, i) => {
                const btn = document.createElement('button');
                btn.className = 'quiz-option';
                btn.textContent = opt;
                btn.onclick = () => checkAnswer(i, btn);
                optionsDiv.appendChild(btn);
            });
            document.getElementById('score').textContent = `Счёт: ${score}/${quizData.length}`;
        }

        function checkAnswer(index, btn) {
            if (answered) return;
            answered = true;
            const correct = quizData[currentQuestion].correct;
            const options = document.querySelectorAll('.quiz-option');

            if (index === correct) {
                btn.classList.add('correct');
                score++;
            } else {
                btn.classList.add('wrong');
                options[correct].classList.add('correct');
            }
            document.getElementById('score').textContent = `Счёт: ${score}/${quizData.length}`;

            setTimeout(() => {
                currentQuestion++;
                if (currentQuestion < quizData.length) loadQuestion();
                else showResult();
            }, 1500);
        }

        function showResult() {
            document.getElementById('quiz-content').style.display = 'none';
            const result = document.getElementById('result');
            result.style.display = 'block';
            
            let message = score === quizData.length ? '🔥 Ты настоящая королева стиля и этикета!' :
                          score >= 3 ? '💖 Отлично! Ты хорошо разбираешься в стиле и манерах!' : '📚 Пора изучить правила стиля и этикета!';
            
            result.innerHTML = `${message}<br><br>Результат: ${score}/${quizData.length}<br><br>
                <button onclick="resetQuiz()" style="padding:12px 30px;border-radius:25px;border:none;background:#ffd700;color:#000;font-weight:900;font-size:1rem;cursor:pointer;font-family:Montserrat,sans-serif;margin-top:15px;">Пройти ещё раз 🔄</button>`;
        }

        function resetQuiz() {
            currentQuestion = 0; score = 0;
            document.getElementById('quiz-content').style.display = 'block';
            document.getElementById('result').style.display = 'none';
            loadQuestion();
        }

        loadQuestion();

        // ===== ПЛАВАЮЩИЕ ЭЛЕМЕНТЫ =====
        function createFloating(e) {
            const emojis = ['❤️', '⭐', '💖', '✨', '💕', '👑'];
            const el = document.createElement('div');
            el.className = 'floating';
            el.textContent = emojis[Math.floor(Math.random() * emojis.length)];
            el.style.left = e.clientX + 'px';
            el.style.top = e.clientY + 'px';
            document.body.appendChild(el);
            setTimeout(() => el.remove(), 4000);
        }

        function handleSubscribe(e) {
            e.preventDefault();
            const input = e.target.querySelector('input');
            for (let i = 0; i < 20; i++) {
                setTimeout(() => {
                    const el = document.createElement('div');
                    el.className = 'floating';
                    el.textContent = ['❤️', '⭐', '💖', '✨', '👑'][Math.floor(Math.random() * 5)];
                    el.style.left = Math.random() * window.innerWidth + 'px';
                    el.style.top = window.innerHeight + 'px';
                    document.body.appendChild(el);
                    setTimeout(() => el.remove(), 4000);
                }, i * 100);
            }
            input.value = '';
            alert('💖 Спасибо за подписку! Помни: быть дерзкой — значит быть уверенной, а не грубой!');
        }

        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) target.scrollIntoView({ behavior: 'smooth' });
            });
        });

        document.querySelectorAll('.heart, .star').forEach(el => {
            el.addEventListener('click', function(e) { createFloating(e); });
        });
    </script>
</body>
</html>
