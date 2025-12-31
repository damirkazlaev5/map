
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Москва: достопримечательности</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(135deg, #667eea, #764ba2);
      color: #333;
      min-height: 100vh;
    }
    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 20px;
    }
    header {
      text-align: center;
      padding: 25px 0;
      color: white;
      animation: fadeIn 1s;
    }
    h1 {
      font-size: 2rem;
      margin-bottom: 8px;
      text-shadow: 0 2px 4px rgba(0,0,0,0.3);
    }
    .subtitle {
      font-size: 0.9rem;
      opacity: 0.9;
    }
    #map {
      width: 100%;
      height: 400px;
      border-radius: 10px;
      box-shadow: 0 15px 30px rgba(0,0,0,0.15);
      animation: slideUp 1.2s;
    }
    .places {
      margin-top: 20px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 15px;
    }
    .place {
      background: white;
      border-radius: 10px;
      padding: 15px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.1);
      transition: 0.3s;
      opacity: 0;
      transform: translateY(15px);
      animation: fadeInUp 0.6s forwards;
    }
    .place:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 25px rgba(0,0,0,0.15);
    }
    .place h3 {
      margin-bottom: 8px;
      color: #2c3e50;
      font-size: 1rem;
    }
    .place p {
      color: #7f8c8d;
      font-size: 0.85rem;
      line-height: 1.4;
    }
    footer {
      text-align: center;
      padding: 20px 0;
      color: rgba(255,255,255,0.8);
      font-size: 0.8rem;
      animation: fadeIn 1.5s;
    }
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }
    @keyframes slideUp {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(15px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @media (max-width: 768px) {
      h1 { font-size: 1.6rem; }
      #map { height: 350px; }
      .container { padding: 15px; }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Достопримечательности Москвы</h1>
      <p class="subtitle">Карта и краткие описания знаковых мест</p>
    </header>

    <div id="map"></div>

    <div class="places" id="places-list"></div>

    <footer>&copy; 2025 Москва</footer>
  </div>

  <!-- API Яндекс Карт (замените YOUR_API_KEY на реальный ключ) -->
  <script src="https://api-maps.yandex.ru/2.1/?lang=ru_RU&amp;apikey=YOUR_API_KEY"></script>

  <script>
    const placesData = [
      { name: "Красная площадь", desc: "Сердце Москвы, объект ЮНЕСКО.", coords: [55.7539, 37.6208] },
      { name: "Новодевичий монастырь", desc: "Памятник ЮНЕСКО, шедевр барокко.", coords: [55.7257, 37.5562] },
      { name: "Парк Зарядье", desc: "Современный парк с «Парящим мостом».", coords: [55.7493, 37.6250] },
      { name: "ВДНХ", desc: "Выставочный комплекс с павильонами.", coords: [55.8250, 37.6417] },
      { name: "Патриаршие пруды", desc: "Место из «Мастера и Маргариты».", coords: [55.7653, 37.5930] },
      { name: "Храм Христа Спасителя", desc: "Главный кафедральный собор России.", coords: [55.7449, 37.6062] },
      { name: "Арбат", desc: "Пешеходная улица с атмосферой старого города.", coords: [55.7483, 37.5952] },
      { name: "Московский зоопарк", desc: "Более 8 000 животных.", coords: [55.7622, 37.5795] },
      { name: "Ботанический сад РАН", desc: "Зелёная зона с японским садом.", coords: [55.8362, 37.6104] },
      { name: "Лубянская площадь", desc: "Исторический центр Москвы.", coords: [55.7580, 37.6232] },
      { name: "Московская соборная мечеть", desc: "Главная мечеть Москвы, построена в 2015 г.", coords: [55.7944, 37.6396] },
      { name: "Мемориальная мечеть на Поклонной горе", desc: "Построена в память воинов‑мусульман.", coords: [55.7292, 37.5084] },
      { name: "Коломенское", desc: "Царская усадьба с белокаменным храмом.", coords: [55.6555, 37.6575] },
      { name: "Царицыно", desc: "Ансамбль XVIII века в стиле псевдоготики.", coords: [55.6097, 37.6753] },
      { name: "Парк Победы", desc: "Мемориальный комплекс с музеем.", coords: [55.7275, 37.5050] }
    ];

    ymaps.ready(function() {
      const map = new ymaps.Map('map', {
        center: [55.7558, 37.6176],
        zoom: 11,
        controls: []
      });

      placesData.forEach((place, idx) => {
        const placemark = new ymaps.Placemark(place.coords, {
          balloonContent: `<b>${place.name}</b><br/>${place.desc}`
        });
        map.geoObjects.add(placemark);

        const placeEl = document.createElement('div');
        placeEl.className = 'place';
        placeEl.style.animationDelay = `${idx * 0.1}s`;
        placeEl.innerHTML = `<h3>${place.name}</h3><p>${place.desc}</p>`;
        document.getElementById('places-list').appendChild(placeEl);
      });
    });
  </script>
</body>
</html>
