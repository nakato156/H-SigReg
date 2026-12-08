# Propuesta H-SigReg

## Pregunta de investigación

¿Puede la generalización de la regularización SIGReg hacia variedades Riemannianas de curvatura negativa (H-SIGReg) preservar la topología jerárquica intrínseca de modalidades asimétricas —por ejemplo, texto taxonómico frente a visión de bajo nivel— logrando una alineación multimodal sin colapso y superando la eficiencia de representación dimensional de los espacios Euclidianos en arquitecturas predictivas tipo JEPA?

## Hipótesis

Forzar representaciones multimodales hacia una Distribución Normal Envuelta (Wrapped Normal Distribution) en un espacio hiperbólico, minimizando una versión geométricamente consciente del test de Epps–Pulley sobre proyecciones geodésicas, previene el colapso de representación mientras respeta la asimetría jerárquica de los datos.

La restricción topológica H-SIGReg debería permitir embeddings de calidad superior utilizando una dimensionalidad latente sustancialmente menor que los enfoques euclidianos basados en SIGReg clásico o métodos contrastivos.


**Componentes clave:**

  * **$z\_i$**: Embeddings en el modelo de Lorentz o hiperboloide.
  * **$\log\_{\mu}^{\kappa}(z\_i)$**: El **mapa logarítmico**, que proyecta los puntos desde la variedad hiperbólica al espacio tangente en un punto base $\mu$.
  * **$u\_l$**: Direcciones (proyecciones geodésicas) aleatorias en el espacio tangente.
  * **$D\_{EP}$**: El **test de Epps-Pulley**, que mide qué tan cerca está la distribución proyectada de una normal estándar $N(0,1)$.
  * **$\sigma$**: Factor de escala para la distribución objetivo.

-----

## Próximos experimentos

- Formalizar H-SIGReg en el modelo Lorentz o disco de Poincaré.
- Diseñar una versión de Epps–Pulley sobre proyecciones geodésicas o espacio tangente.
- Comparar JEPA + SIGReg euclidiano vs. JEPA + H-SIGReg.
- Evaluar eficiencia dimensional con barridos de dimensión latente.


### Validar la Propuesta

La validación debe demostrar tres propiedades fundamentales: que no hay colapso, que se mantiene la normalidad y que se preserva la estructura jerárquica.

#### 1\. Diagnósticos Estadísticos y Geométricos

  * **QQ-plots geodésicos**: Si la regularización es efectiva, los cuantiles de tus proyecciones deben seguir la diagonal frente a una normal teórica.
  * **Histograma radial**: Grafica las distancias geodésicas $r\_i = d\_H(z\_i, \mu)$ para verificar que los conceptos se distribuyen radialmente según su especificidad.
  * **EP Holdout**: Utiliza el estadístico de Epps-Pulley en direcciones aleatorias no vistas durante el entrenamiento para confirmar la isotropía global.

#### 2\. Métricas de Estructura

  * **Correlación Radial ($\rho$)**: Mide la correlación entre la distancia al origen ($d\_H(z, \mu)$) y la profundidad real en la taxonomía (ej. en WordNet). Un valor alto indica una buena organización jerárquica.
  * **Distorsión de Árbol**: Compara la distancia en el grafo original vs. la distancia geodésica en tu espacio latente. H-SIGReg debería minimizar esta distorsión en comparación con SIGReg euclidiano.
  * **Rango Efectivo**: Monitorea que la dimensionalidad efectiva de los embeddings no colapse a cero ($d\_H(z\_i, z\_j) \approx 0$).