<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Frontend Mentor | 3-column preview card component</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@700&family=Lexend+Deca&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <main class="cards-grid">
    <!-- Card 1: Sedans -->
    <article class="card card--sedans">
      <img src="./images/icon-sedans.svg" alt="" class="card__icon" aria-hidden="true">
      <h2 class="card__title">Sedans</h2>
      <p class="card__description">
        Choose a sedan for its affordability and excellent fuel economy. Ideal for cruising in the city or on your next road trip.
      </p>
      <a href="#" class="card__btn">Learn More</a>
    </article>

    <!-- Card 2: SUVs -->
    <article class="card card--suvs">
      <img src="./images/icon-suvs.svg" alt="" class="card__icon" aria-hidden="true">
      <h2 class="card__title">SUVs</h2>
      <p class="card__description">
        Take an SUV for its spacious interior, power, and versatility. Perfect for your next family vacation and off-road adventures.
      </p>
      <a href="#" class="card__btn">Learn More</a>
    </article>

    <!-- Card 3: Luxury -->
    <article class="card card--luxury">
      <img src="./images/icon-luxury.svg" alt="" class="card__icon" aria-hidden="true">
      <h2 class="card__title">Luxury</h2>
      <p class="card__description">
        Cruise in the best car brands without the bloated prices. Enjoy the enhanced comfort of a luxury rental and arrive in style
      </p>
      <a href="#" class="card__btn">Learn More</a>
    </article>
  </main>

</body>
</html>
:root {
  --bright-orange: hsl(31, 77%, 52%);
  --dark-cyan: hsl(184, 100%, 22%);
  --very-dark-cyan: hsl(179, 100%, 13%);

  --transparent-white: hsla(0, 0%, 100%, 0.75);
  --very-light-gray: hsl(0, 0%, 95%);
}

*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  min-height: 100vh;
  background-color: var(--very-light-gray);
  font-family: 'Lexend Deca', sans-serif;
  font-size: 15px;
  font-weight: 400;
  line-height: 1.67;

  /* Центрування контейнера по вертикалі та горизонталі через Grid */
  display: grid;
  place-items: center;
  padding: 24px;
}

/* Головна сітка з 3 колонок для десктопу */
.cards-grid {
  max-width: 920px;
  width: 100%;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  border-radius: 8px;
  overflow: hidden;
}

/* Внутрішня розмітка кожної картки через Grid */
.card {
  padding: 48px;
  display: grid;
  grid-template-rows: auto auto 1fr auto;
  justify-items: start;
}

.card--sedans {
  background-color: var(--bright-orange);
}

.card--suvs {
  background-color: var(--dark-cyan);
}

.card--luxury {
  background-color: var(--very-dark-cyan);
}

.card__icon {
  margin-bottom: 35px;
}

.card__title {
  font-family: 'Big Shoulders Display', sans-serif;
  font-weight: 700;
  font-size: 40px;
  line-height: 1.2;
  text-transform: uppercase;
  color: var(--very-light-gray);
  margin-bottom: 25px;
}

.card__description {
  color: var(--transparent-white);
  margin-bottom: 83px;
}

.card__btn {
  display: inline-block;
  text-decoration: none;
  background-color: var(--very-light-gray);
  padding: 11px 31.5px;
  border-radius: 25px;
  border: 2px solid var(--very-light-gray);
  transition: background-color 0.2s ease, color 0.2s ease;
}

/* Кольори тексту кнопок відповідно до фону картки */
.card--sedans .card__btn {
  color: var(--bright-orange);
}

.card--suvs .card__btn {
  color: var(--dark-cyan);
}

.card--luxury .card__btn {
  color: var(--very-dark-cyan);
}

/* Hover-стан кнопок згідно з макетом */
.card__btn:hover,
.card__btn:focus-visible {
  background-color: transparent;
  color: var(--very-light-gray);
}

/* Адаптація під планшети та мобільні пристрої */
@media (max-width: 768px) {
  body {
    padding: 88px 24px;
  }

  .cards-grid {
    max-width: 327px;
    grid-template-columns: 1fr;
  }

  .card__description {
    margin-bottom: 25px;
  }
}
