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
        Cruise in the best car brands without the bloated prices. Enjoy the enhanced comfort of a luxury rental and arrive in style.
      </p>
      <a href="#" class="card__btn">Learn More</a>
    </article>
  </main>

</body>
</html>
