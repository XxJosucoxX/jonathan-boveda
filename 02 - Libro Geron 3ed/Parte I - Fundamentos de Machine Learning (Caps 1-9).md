---
tipo: guia-libro-parte
parte: I
capitulos: 1-9
semana_asociada: Semana 2 (7-13 dic)
estado: pendiente
tags:
  - libro-geron
  - parte-1
  - scikit-learn
  - machine-learning
---

# 📗 Libro Géron (3ª Ed.) — Parte I: Fundamentos de Machine Learning (Caps. 1–9)

← [[00 - Índice del Libro (Géron 3ª Ed.)]] | [[Semana 2 (7-13 dic) - Géron ML, Bajo Nivel-Redes, Cel Shading NPR y Perspectiva]] | [[Parte II - Redes Neuronales y Deep Learning (Caps 10-19)]] →

> [!tip] Bloque 1 de Semana 2 (Lun 7 – Vie 11 dic · 12:00–14:15)
> Cubres los **9 capítulos completos** con `~/proyectos/handson-ml3` abierto en local, combinando ML supervisado y **detección de anomalías (Cap. 9)** para el **Hito S2 (Sáb 12 dic)**.

---

## Capítulo 1 · El panorama del Machine Learning *(The Machine Learning Landscape)*
- **Objetivo:** Entender la taxonomía del ML y los errores clásicos que arruinan modelos en el mundo real.
- **Conceptos clave:** Supervisado vs. No supervisado vs. Semisupervisado vs. Refuerzo; Batch vs. Online learning; Instance-based vs. Model-based; *Overfitting*, *Underfitting*, *Data Snooping Bias*, validación train/val/test.
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `01_the_machine_learning_landscape.ipynb` ejecutado
  - [ ] Preguntas conceptuales respondidas (especialmente las de overfitting y validación)
  - [ ] Resumen propio creado con [[Plantilla - Capítulo del Libro]]

---

## Capítulo 2 · Proyecto de Machine Learning de extremo a extremo *(End-to-End Machine Learning Project)* ⭐
- **Objetivo:** Aprender la plantilla mental profesional que usarás en **todos** tus proyectos de ML (incluyendo tu Hito S2 del Sáb 12 dic).
- **Conceptos clave:** RMSE vs. MAE, `StratifiedShuffleSplit`, exploración de correlaciones, `SimpleImputer`, `OneHotEncoder`, `StandardScaler`, transformadores propios, `Pipeline`, `ColumnTransformer`, Cross-Validation, `GridSearchCV` / `RandomizedSearchCV`, guardar modelos con `joblib`.
- **Apoyo Udemy:** `Practical Machine Learning with Scikit-Learn` *(Adam Eubanks)*.
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `02_end_to_end_machine_learning_project.ipynb` reproducido **escribiendo el pipeline desde cero**
  - [ ] Ejercicios de código resueltos (probar SVR, `RandomizedSearchCV` y transformador custom)
  - [ ] Resumen propio creado

---

## Capítulo 3 · Clasificación *(Classification)* ⭐
- **Objetivo:** Dominar cómo evaluar correctamente clasificadores (especialmente cuando las clases están desbalanceadas).
- **Conceptos clave:** MNIST, Clasificación Binaria (`SGDClassifier`), Accuracy (¡y por qué engaña!), Matriz de Confusión, Precision, Recall, F1-Score, curva Precision/Recall, curva ROC y AUC, clasificación multiclase (OvR vs. OvO), multilabel y multioutput, análisis de errores.
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `03_classification.ipynb` ejecutado y experimentado (cambiando umbrales de decisión)
  - [ ] **Ejercicio estrella:** Resolver el reto del dataset **Titanic** (ejercicio 3) y/o clasificador de spam (ejercicio 4)
  - [ ] Resumen propio creado

---

## Capítulo 4 · Entrenamiento de modelos *(Training Models)* ⭐
- **Objetivo:** Abrir la "caja negra" de cómo un modelo aprende optimizando una función de costo. **Este capítulo es la base matemática directa de todo Deep Learning.**
- **Matemática *just-in-time*:** Derivadas parciales, gradiente, multiplicación de matrices, logaritmos (`Logaritmos` / `Mathematics`).
- **Conceptos clave:** Ecuación Normal, SVD, Batch / Stochastic / Mini-Batch Gradient Descent, Learning Rate, Regresión Polinómica, Curvas de Aprendizaje, Tradeoff Sesgo/Varianza (*Bias/Variance*), Regularización Ridge (L2), Lasso (L1), ElasticNet, Early Stopping, Regresión Logística (función sigmoide, *log-loss*) y Regresión Softmax (*cross-entropy*).
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `04_training_models.ipynb` ejecutado
  - [ ] **Ejercicio estrella:** Implementar Batch Gradient Descent con Early Stopping para Softmax Regression en **NumPy puro** (sin Scikit-Learn)
  - [ ] Resumen propio creado

---

## Capítulo 5 · Máquinas de Vectores de Soporte *(Support Vector Machines)*
- **Objetivo:** Comprender clasificadores de margen máximo y el poderoso "truco del kernel".
- **Conceptos clave:** Hard vs. Soft Margin (`C`), necesidad obligatoria de escalar features (`StandardScaler`), Kernel Polinómico, Kernel RBF Gaussiano (`gamma` y `C`), Regresión con SVM (`SVR` / `LinearSVR`), idea intuitiva del problema dual.
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `05_support_vector_machines.ipynb` ejecutado
  - [ ] Ejercicios conceptuales + comparar `LinearSVC`, `SVC` y `SGDClassifier`
  - [ ] Resumen propio creado

---

## Capítulo 6 · Árboles de Decisión *(Decision Trees)* ⭐
- **Objetivo:** Entender modelos no lineales interpretables que son los ladrillos de Random Forests y Gradient Boosting.
- **Conceptos clave:** Algoritmo CART, impureza de Gini vs. Entropía, complejidad computacional, hiperparámetros de regularización (`max_depth`, `min_samples_leaf`, `max_leaf_nodes`), Árboles de Regresión, inestabilidad ante rotaciones (y cómo ayuda PCA).
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `06_decision_trees.ipynb` ejecutado
  - [ ] Ejercicio de `make_moons` + GridSearch + construir manualmente un mini bosque (ejercicio 8)
  - [ ] Resumen propio creado

---

## Capítulo 7 · Aprendizaje por Conjuntos y Bosques Aleatorios *(Ensemble Learning and Random Forests)* ⭐
- **Objetivo:** Dominar los modelos más efectivos en la industria para **datos tabulares**.
- **Conceptos clave:** Hard vs. Soft Voting, Bagging y Pasting, evaluación Out-of-Bag (`oob_score`), Random Forests, Extra-Trees, Importancia de Features, **Boosting** (AdaBoost, Gradient Boosting, `HistGradientBoosting`, mención a XGBoost/LightGBM/CatBoost) y **Stacking**.
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `07_ensemble_learning_and_random_forests.ipynb` ejecutado
  - [ ] Ejercicio de Voting Classifier + Stacking sobre MNIST
  - [ ] Resumen propio creado

---

## Capítulo 8 · Reducción de Dimensionalidad *(Dimensionality Reduction)*
- **Objetivo:** Combatir la maldición de la dimensionalidad, comprimir datos y visualizar espacios de alta dimensión.
- **Conceptos clave:** Maldición de la dimensionalidad, Proyección vs. Manifold Learning, **PCA** (SVD, varianza explicada, elección de dimensiones, Randomized/Incremental PCA), Random Projection, LLE, t-SNE, UMAP (idea general).
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `08_dimensionality_reduction.ipynb` ejecutado
  - [ ] Ejercicio de medir aceleración de entrenamiento aplicando PCA (95% varianza) sobre MNIST
  - [ ] Resumen propio creado

---

## Capítulo 9 · Técnicas de Aprendizaje No Supervisado *(Unsupervised Learning Techniques)*
- **Objetivo:** Encontrar estructura oculta, segmentar clientes/imágenes y detectar anomalías sin etiquetas.
- **Conceptos clave:** K-Means (inicialización K-Means++, inercia, método del codo, Silhouette Score), segmentación de imágenes, aprendizaje semisupervisado con clustering, **DBSCAN**, Gaussian Mixture Models (**GMM**), detección de anomalías y selección de número de clusters (BIC/AIC).
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `09_unsupervised_learning.ipynb` ejecutado
  - [ ] Ejercicio de clustering + clasificación sobre Olivetti Faces o dataset propio
  - [ ] Resumen propio creado

---

➡️ Al completar los 9 capítulos (Lun 7 – Vie 11 dic), entrega el **Hito S2** el **Sáb 12 dic** en [[Semana 2 (7-13 dic) - Géron ML, Bajo Nivel-Redes, Cel Shading NPR y Perspectiva]], descansa el Dom 13 dic y continúa el Lun 14 dic con [[Parte II - Redes Neuronales y Deep Learning (Caps 10-19)]].
