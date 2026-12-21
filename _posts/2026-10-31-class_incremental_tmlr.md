---
layout: default
title: "Revisiting Class-Incremental Learning in the Era of Foundation Models: A Gaussian Density Estimation Perspective"
date: 2026-10-31
categories: ingenieria
---
<div class="card" style="text-align: justify;">
  <h1>Class-Incremental Learning con Modelos Fundacionales</h1>

  <p> Junto a mis profesores Patricio Loncomilla y Javier Ruiz-del-Solar, publicamos en <i>Transactions on Machine Learning Research</i> (TMLR) el paper "Revisiting Class-Incremental Learning in the Era of Foundation Models: A Gaussian Density Estimation Perspective". Es la versión extendida de nuestro trabajo en ICIAP y la base de mi tesis. </p>

  <div style="display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; margin-top: 1rem; margin-bottom: 1rem;">
    <a href="https://openreview.net/pdf?id=k3uhZV6lfU" target="_blank" rel="noopener noreferrer" class="btn">
      <i class="fas fa-file-pdf"></i> Paper (PDF)
    </a>
    <a href="https://tmlr.infinite-conf.org/paper_pages/k3uhZV6lfU.html" target="_blank" rel="noopener noreferrer" class="btn" style="background-color: #718096;">
      <i class="fas fa-external-link-alt"></i> Página en TMLR
    </a>
    <a href="https://github.com/tnacho-23/GDE-CIL" target="_blank" rel="noopener noreferrer" class="btn" style="background-color: #333;">
      <i class="fab fa-github"></i> Código
    </a>
  </div>

  <div style="position: relative; padding-bottom: 56.25%; height: 0; margin: 1.5rem 0;">
    <iframe src="https://www.youtube.com/embed/iYXNb-X-N8w" title="Video del paper" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0; border-radius: 8px;" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
  </div>

  <hr>

  <h3>Resumen del Trabajo</h3>
  <p>Cuando se usan embeddings congelados de un modelo fundacional, el problema del aprendizaje incremental por clases deja de ser proteger los parámetros del olvido y pasa a ser modelar bien la distribución de cada clase. Planteamos el aprendizaje incremental como una estimación recursiva de densidades gaussianas condicionales por clase, sin gradientes ni reentrenamiento.</p>

  <ul>
    <li><strong>Sin olvido por diseño:</strong> las estadísticas de las clases ya aprendidas no se tocan al agregar clases nuevas.</li>
    <li><strong>Multimodalidad:</strong> modelamos cada clase con mezclas de hasta cuatro gaussianas, con covarianza completa (MOG4-F) o compartida (MOG4-Shared).</li>
    <li><strong>Validación de la hipótesis gaussiana:</strong> analizamos la normalidad por característica con los tests de D'Agostino-Pearson y Henze-Zirkler diagonal, y la separabilidad entre clases con la distancia de Bhattacharyya.</li>
  </ul>

  <h3>Resultados Destacados</h3>
  <p>El enfoque logra resultados competitivos en CIFAR-100, ImageNet-R y Caltech-256, con un costo computacional menor que los métodos basados en optimización.</p>
</div>
