<style>
    @import url('https://fonts.googleapis.com/css2?family=Comfortaa:wght@400;700&display=swap');

    .main-card {
        font-family: 'Comfortaa', cursive;
        background: linear-gradient(135deg, #fff5f7 0%, #ffffff 100%);
        border: 3px solid #ffb6c1;
        border-radius: 30px;
        padding: 40px 20px;
        position: relative;
        text-align: center;
        max-width: 800px;
        margin: 20px auto;
        box-shadow: 0 10px 20px rgba(255, 182, 193, 0.3);
    }

    /* Сертификат качества */
    .badge {
        position: absolute;
        top: -15px;
        left: -15px;
        background: #ffd700;
        border: 4px solid #fff;
        border-radius: 50%;
        width: 90px;
        height: 90px;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 10px;
        font-weight: bold;
        transform: rotate(-10deg);
        box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        color: #555;
        line-height: 1.2;
    }

    .title {
        color: #ff69b4;
        font-size: 28px;
        margin-bottom: 20px;
    }

    .achievements-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 15px;
        margin: 25px 0;
        text-align: left;
    }

    .stat-item {
        background: white;
        padding: 15px;
        border-radius: 20px;
        border: 1px solid #ffe4e1;
        display: flex;
        align-items: center;
        gap: 10px;
    }

    .icon { font-size: 24px; }

    .donation-area {
        background: #ffb6c1;
        color: white;
        border-radius: 25px;
        padding: 20px;
        margin-top: 25px;
    }

    .card-num {
        display: block;
        font-size: 22px;
        font-weight: bold;
        background: rgba(255,255,255,0.2);
        padding: 10px;
        border-radius: 15px;
        margin: 10px 0;
        border: 2px dashed white;
    }

    .email-link {
        color: white;
        font-weight: bold;
        text-decoration: underline;
    }

    /* Анимация лапки */
    .paw-print {
        position: absolute;
        bottom: 10px;
        right: 20px;
        font-size: 40px;
        opacity: 0.1;
    }
</style>

<div class="main-card">
    <div class="badge">СЕРТИФИКАТ<br>КАЧЕСТВА<br>ОТ КОМРОНА</div>
    
    <h2 class="title">Webster Animal Care 🐾</h2>
    <p>Мы — студенты Webster University, превращающие инвестиции в заботу о животных.</p>

    <div class="achievements-grid">
        <div class="stat-item">
            <span class="icon">💰</span>
            <span>Собрали средства волонтеров</span>
        </div>
        <div class="stat-item">
            <span class="icon">🥩</span>
            <span>Закупили корм и витамины</span>
        </div>
        <div class="stat-item">
            <span class="icon">🏥</span>
            <span>Посетили приюты города</span>
        </div>
        <div class="stat-item">
            <span class="icon">🏠</span>
            <span>Помогли бездомным хвостам</span>
        </div>
    </div>

    <div class="donation-area">
        <strong>Поддержать наш проект:</strong>
        <span class="card-num">9860 6067 5194 0283</span>
        <small>Сотрудничество: <a href="mailto:komronbekkarimov@webster.edu" class="email-link">komronbekkarimov@webster.edu</a></small>
    </div>

    <div class="paw-print">🐾</div>
</div>
