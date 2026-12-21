---
layout: default
title: Home
---
<div class="card" style="text-align: center;">
  <h1>Ignacio Romero Aravena</h1>
  <p>Ingeniería, deportes y chispop :p</p>

  <div style="text-align: justify; margin-top: 1.5rem;">
    <h2>Sobre mí</h2>
    <p>
      Soy Ingeniero Civil Eléctrico de la Universidad de Chile, donde también cursé el Magíster en Ciencias de la Ingeniería, y hoy trabajo en Dual Vision como ingeniero de visión por computador. Me interesan la robótica, la inteligencia computacional y el aprendizaje continuo: mi tesis de magíster trató sobre aprender clases nuevas con modelos fundacionales y modelos gaussianos. Fuera del trabajo, el deporte es mi otra gran pasión. Corro y entreno triatlón de manera amateur, y más que las marcas, lo que me llevo son las amistades que he hecho entrenando, los viajes para ir a competir y esa sensación de cruzar una meta acompañado de gente que quiero.
    </p>
  </div>
</div>

<div class="home-grid">
  <a class="home-card" href="{{ '/ingenieria/' | relative_url }}">
    <h3><i class="fas fa-microchip"></i> Ingeniería</h3>
    <p>Mi trabajo, un paper en TMLR, mi tesis de magíster, CV y contacto.</p>
    <span class="home-card-link">Ver Ingeniería →</span>
  </a>

  <a class="home-card" href="{{ '/deporte/' | relative_url }}">
    <h3><i class="fas fa-running"></i> Deporte</h3>
    <p>Mis records (maratón en 3h 12'33" y media en 1h 27'12") y mis actividades de Strava.</p>
    <span class="home-card-link">Ver Deporte →</span>
  </a>
</div>

<div class="card" style="text-align: center;">
  <div class="carousel-container">

    <div class="carousel-item">
      <img src="/assets/images/home/Titulacion3.JPEG" alt="Titulación">
    </div>

    <div class="carousel-item">
      <img src="/assets/images/home/Ironman.JPEG" alt="Ironman">
    </div>

    <div class="carousel-item">
      <img src="/assets/images/home/Titulacion_1.JPEG" alt="Titulación">
    </div>

    <div class="carousel-item">
      <img src="/assets/images/home/Titulacion2.JPEG" alt="Titulación">
    </div>

    <div class="carousel-item">
      <img src="/assets/images/home/IMG_0025.JPEG" alt="Maratón Buenos Aires">
    </div>

    <div class="carousel-item">
      <img src="/assets/images/home/IMG_9999.png" alt="Homebreakers">
    </div>

  </div>

  <p style="font-size: 0.8rem; color: #718096; margin-top: 0.5rem;">
    Desliza hacia los lados para ver más fotos →
  </p>
</div>

{% assign latest = site.posts | slice: 0, 3 %}
{% if latest.size > 0 %}
<div class="card">
  <h2>Últimas publicaciones</h2>
  <div class="blog-list">
    {% for post in latest %}
    <div style="border-bottom: 1px solid #eee; padding: 0.8rem 0;">
      <h3 style="margin:0;"><a href="{{ post.url | relative_url }}" style="color: var(--primary-blue); text-decoration:none;">{{ post.title }}</a></h3>
      <small style="color: #999;">{{ post.date | date: "%d %b, %Y" }}</small>
    </div>
    {% endfor %}
  </div>
</div>
{% endif %}

<div class="card" style="text-align: center;">
  <h2>Enlaces</h2>
  <div style="display: flex; gap: 10px; flex-wrap: wrap; justify-content: center;">
    <a href="https://www.linkedin.com/in/ignacio-romero-aravena/" target="_blank" class="btn" style="background-color: #0077b5;"><i class="fab fa-linkedin"></i> LinkedIn</a>
    <a href="https://github.com/tnacho-23" target="_blank" class="btn" style="background-color: #333;"><i class="fab fa-github"></i> GitHub</a>
    <a href="mailto:ignacio.romero.a@outlook.cl" class="btn" style="background-color: #e53e3e;"><i class="fas fa-envelope"></i> Email</a>
  </div>
</div>
