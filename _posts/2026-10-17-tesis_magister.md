---
layout: default
title: "Tesis: Class-Incremental Learning Using Gaussian Modeling and Foundation Models"
date: 2026-10-17
categories: ingenieria
---
<div class="card" style="text-align: justify;">
  <h1>Mi Tesis</h1>

  <p> Mi tesis para optar al grado de Magíster en Ciencias de la Ingeniería, mención Eléctrica, y al título de Ingeniero Civil Eléctrico en la Universidad de Chile se llama "Class-Incremental Learning Using Gaussian Modeling and Foundation Models". Fue guiada por el profesor Javier Ruiz del Solar y co-guiada por el profesor Patricio Loncomilla, y fue parcialmente financiada por FONDECYT 1251823. </p>

  <div style="display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; margin-top: 1rem; margin-bottom: 1rem;">
    <a href="https://github.com/tnacho-23/Tesis/raw/main/Manuscrito/main.pdf" target="_blank" rel="noopener noreferrer" class="btn">
      <i class="fas fa-file-pdf"></i> Descargar Tesis (PDF)
    </a>
    <a href="https://github.com/tnacho-23/Tesis" target="_blank" rel="noopener noreferrer" class="btn" style="background-color: #333;">
      <i class="fab fa-github"></i> Repositorio
    </a>
  </div>

  <hr>

  <h3>Resumen</h3>
  <p>Los modelos de aprendizaje profundo tradicionales enfrentan dificultades con datos no estacionarios: agregar categorías suele requerir reentrenamientos costosos o provoca olvido catastrófico. En la tesis propongo un marco de aprendizaje incremental por clases libre de gradientes, que plantea el reconocimiento visual como una estimación de densidad en forma cerrada.</p>

  <ul>
    <li><strong>Modelo fundacional congelado:</strong> se usa como extractor de características y no se reentrena.</li>
    <li><strong>Una gaussiana multivariada por clase:</strong> las clases nuevas se integran al instante, sin retropropagación ni almacenamiento de muestras. Las estadísticas existentes no se modifican, así que no hay olvido por diseño.</li>
    <li><strong>Variantes:</strong> comparo distintas parametrizaciones de la covarianza y mezclas de gaussianas por clase.</li>
  </ul>

  <h3>Resultados Destacados</h3>
  <ul>
    <li>Evaluado en Split CIFAR-100, Split ImageNet-R y Split Caltech-256, el enfoque es competitivo frente a métodos de optimización pesada.</li>
    <li>La variante <strong>MOG4-Shared</strong>, que combina una mezcla de hasta cuatro gaussianas por clase con una única covarianza compartida, ofrece el mejor equilibrio entre eficiencia y precisión.</li>
    <li>Además del accuracy, el marco incluye herramientas de análisis: calibración (Expected Calibration Error, Probability Margin), separabilidad entre clases (distancias de Bhattacharyya y euclidiana), normalidad (Henze-Zirkler, D'Agostino-Pearson) y análisis espectral para validar la hipótesis gaussiana.</li>
  </ul>
</div>
