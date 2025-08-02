<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Aloeva Diana - Esthéticienne à Lille</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display&family=Open+Sans&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: 'Open Sans', sans-serif;
      background: #fffafc;
      color: #333;
    }
    header {
      background: #f8e8ef;
      padding: 2rem;
      text-align: center;
    }
    header h1 {
      font-family: 'Playfair Display', serif;
      font-size: 2.5rem;
      margin: 0;
    }
    header p {
      font-size: 1.2rem;
      margin-top: 0.5rem;
    }
    nav {
      display: flex;
      justify-content: center;
      background: #ffe6f0;
      gap: 2rem;
      padding: 1rem;
    }
    nav a {
      color: #c94f7c;
      text-decoration: none;
      font-weight: bold;
    }
    section {
      padding: 2rem;
      max-width: 800px;
      margin: auto;
    }
    h2 {
      color: #b0456b;
      font-family: 'Playfair Display', serif;
    }
    .services-list {
      display: grid;
      grid-template-columns: 1fr;
      gap: 1rem;
    }
    .service {
      background: #fff;
      padding: 1rem;
      border: 1px solid #f0dce5;
      border-radius: 10px;
      box-shadow: 0 0 5px rgba(0,0,0,0.05);
    }
    .contact, .booking-form {
      background: #fef0f5;
      padding: 1.5rem;
      border-radius: 10px;
      margin-top: 1rem;
    }
    form input, form select, form textarea {
      width: 100%;
      padding: 0.5rem;
      margin-top: 0.5rem;
      margin-bottom: 1rem;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    form button {
      background: #c94f7c;
      color: white;
      padding: 0.75rem 1.5rem;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    footer {
      text-align: center;
      background: #f8e8ef;
      padding: 1rem;
      margin-top: 2rem;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>
  <header>
    <h1>Aloeva Diana</h1>
    <p>Professionnelle de la beauté à Lille</p>
  </header>
  <nav>
    <a href="#about">About / О себе / À propos</a>
    <a href="#services">Services / Услуги / Prestations</a>
    <a href="#booking">Booking / Запись / Rendez-vous</a>
    <a href="#contact">Contact / Контакты</a>
  </nav>  <section id="about">
    <h2>About Diana / О Диане / À propos de Diana</h2>
    <p>Certified beauty specialist with a delicate and personalized approach. Trilingual (FR / RU / EN). Cabinet situé au coeur de Lille, dans un espace moderne et accueillant. Прием по адресу: 107 Av. de la République, 59160 Lille.</p>
  </section>  <section id="services">
    <h2>Services / Услуги / Prestations</h2>
    <div class="services-list">
      <div class="service">
        <strong>Eyebrow & Eyelash Tinting / Окрашивание / Teinture</strong>
        <p>30 minutes — 25 €</p>
      </div>
      <div class="service">
        <strong>Upper Lip / Верхняя губа / Lèvre supérieure</strong>
        <p>15 minutes — 10 €</p>
      </div>
      <div class="service">
        <strong>Lash Extensions / Наращивание ресниц / Extensions</strong>
        <p>2h 20min — 50 €</p>
      </div>
      <div class="service">
        <strong>Manicure + Gel Polish / Маникюр + гель-лак / Manucure</strong>
        <p>1h 15min — 45 €</p>
      </div>
      <div class="service">
        <strong>Nail Extensions / Наращивание ногтей / Pose d'ongles</strong>
        <p>1h 45min — 60 €</p>
      </div>
    </div>
  </section>  <section id="booking" class="booking-form">
    <h2>Book a Session / Записаться / Prendre RDV</h2>
    <form action="https://t.me/aloeva_diana" method="get">
      <label>Full Name / Имя / Nom complet</label>
      <input type="text" name="name" required><label>Phone / Телефон / Téléphone</label>
  <input type="tel" name="phone" required>

  <label>Service / Услуга / Prestation</label>
  <select name="service">
    <option>Eyebrow & Lash Tint</option>
    <option>Upper Lip</option>
    <option>Lash Extensions</option>
    <option>Manicure + Gel Polish</option>
    <option>Nail Extensions</option>
  </select>

  <label>Date & Time / Дата и время / Date et heure</label>
  <input type="datetime-local" name="datetime">

  <button type="submit">Send via Telegram</button>
</form>

  </section>  <section id="contact" class="contact">
    <h2>Contact / Контакты / Coordonnées</h2>
    <p><strong>Adresse:</strong> 107 Av. de la République, 59160 Lille</p>
    <p><strong>Tél / Тел:</strong> 07 68 31 54 84</p>
    <p><strong>Instagram:</strong> <a href="https://www.instagram.com/dv_visage" target="_blank">@dv_visage</a></p>
    <p><strong>Telegram:</strong> <a href="https://t.me/aloeva_diana" target="_blank">@aloeva_diana</a></p>
  </section>  <footer>
    &copy; 2025 Aloeva Diana. Tous droits réservés.
  </footer>
</body>
</html>
