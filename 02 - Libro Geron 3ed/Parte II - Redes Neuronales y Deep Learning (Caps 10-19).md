---
tipo: guia-libro-parte
parte: II
capitulos: 10-19
semana_asociada: Semanas 3 y 4 (14-21 dic)
estado: pendiente
tags:
  - libro-geron
  - parte-2
  - deep-learning
  - tensorflow
  - keras
  - cnn
  - transformers
  - diffusion
---

# 📕 Libro Géron (3ª Ed.) — Parte II: Redes Neuronales y Deep Learning (Caps. 10–19)

← [[Parte I - Fundamentos de Machine Learning (Caps 1-9)]] | [[00 - Índice del Libro (Géron 3ª Ed.)]] | [[Semana 3 (14-20 dic) - Géron Deep Learning, Memoria Volátil-DFIR, Personaje 3D y Anatomía]] →

> [!important] Semanas 3 y 4 (Lun 14 – Lun 21 dic · 100% Local en RTX 5070 Ti 16 GB)
> Cobertura **completa de los 10 capítulos (Caps. 10–19)** corriendo localmente en tu **RTX 5070 Ti (16 GB VRAM · CUDA 13.5)** con `mixed_precision` — Caps. 10–17 en Semana 3 y Caps. 18–19 el Lun 21 dic (inicio de Semana 4).

---

## Capítulo 10 · Introducción a las Redes Neuronales Artificiales con Keras *(Intro to ANNs with Keras)* ⭐
- **Objetivo:** Dominar el Perceptrón Multicapa (MLP), Backpropagation y las 3 APIs de Keras.
- **Apoyo Udemy:** `Neural Networks Made Easy` *(Ben Gorman)*.
- **Conceptos clave:** Perceptrón, MLP, Backpropagation (regla de la cadena), API `Sequential`, API `Functional` (modelos complejos/múltiples entradas), API `Subclassing`, Callbacks (`ModelCheckpoint`, `EarlyStopping`), **TensorBoard**, ajuste de hiperparámetros con `KerasTuner`.
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `10_neural_nets_with_keras.ipynb` ejecutado
  - [ ] Entrenar un MLP en MNIST alcanzando >98% accuracy con curvas en TensorBoard (ejercicio 10)
  - [ ] Resumen propio creado

---

## Capítulo 11 · Entrenamiento de Redes Neuronales Profundas *(Training Deep Neural Networks)* ⭐
- **Objetivo:** Saber qué hacer cuando una red profunda no converge, se estanca o sobreajusta.
- **Conceptos clave:** Gradientes desvanecidos/explosivos, inicialización Glorot/He, funciones de activación (ReLU, LeakyReLU, ELU, SELU, GELU, Swish), **Batch Normalization**, Layer Normalization, Gradient Clipping, **Transfer Learning**, optimizadores (Momentum, Nesterov, RMSProp, Adam, **AdamW**, 1Cycle scheduling), regularización (L1/L2, **Dropout**, Monte Carlo Dropout, Max-Norm).
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `11_training_deep_neural_networks.ipynb` ejecutado
  - [ ] Ejercicio de entrenar red profunda en CIFAR-10 comparando BatchNorm, AdamW, 1Cycle y Dropout
  - [ ] Resumen propio creado

---

## Capítulo 12 · Modelos Personalizados y Entrenamiento con TensorFlow *(Custom Models and Training)* ⭐
- **Objetivo:** Dominar TensorFlow a bajo nivel (entender esto hará que pasar a **PyTorch en Semana 4** sea casi inmediato).
- **Conceptos clave:** Tensores y operaciones, integración con NumPy, pérdidas/métricas/capas/modelos custom, **diferenciación automática (`tf.GradientTape`)**, bucles de entrenamiento personalizados, `@tf.function` y grafos de cómputo.
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `12_custom_models_and_training_with_tensorflow.ipynb` ejecutado
  - [ ] Implementar una capa personalizada (`LayerNormalization`) y un custom training loop
  - [ ] Resumen propio creado

---

## Capítulo 13 · Carga y Preprocesamiento de Datos con TensorFlow *(Loading and Preprocessing Data)* ⭐
- **Objetivo:** Construir pipelines de datos rápidos que no dejen a la GPU esperando datos del disco.
- **Conceptos clave:** Data API (`tf.data.Dataset`: `shuffle`, `batch`, `map`, `prefetch`, `interleave`), formato `TFRecord` y Protocol Buffers, capas de preprocesamiento de Keras (`Normalization`, `StringLookup`, `TextVectorization`, `Embedding`), ecosistema `TFDS` y Hugging Face `datasets`.
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `13_loading_and_preprocessing_data_with_tensorflow.ipynb` ejecutado
  - [ ] Crear un pipeline `tf.data` eficiente para un dataset de imágenes o texto propio
  - [ ] Resumen propio creado

---

## Capítulo 14 · Visión por Computadora Profunda con CNNs *(Deep Computer Vision Using CNNs)* ⭐
- **Objetivo:** Dominar el procesamiento de imágenes moderno y **Transfer Learning visual**.
- **Apoyo Udemy:** `Object Detection Web App with TensorFlow, OpenCV and Flask` *(Yaswanth Sai Palaghat)*.
- **Conceptos clave:** Capas convolucionales, filtros/feature maps, stride/padding, Pooling, Data Augmentation, arquitecturas clásicas y modernas (LeNet, AlexNet, VGG, GoogLeNet, **ResNet** y skip connections, Xception, EfficientNet), **Transfer Learning** con modelos preentrenados, clasificación + localización, detección de objetos (YOLO/FCN) y segmentación semántica.
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `14_deep_computer_vision_with_cnns.ipynb` ejecutado
  - [ ] Hacer Transfer Learning con Xception/ResNet/EfficientNet sobre un dataset de imágenes real
  - [ ] Resumen propio creado

---

## Capítulo 15 · Procesamiento de Secuencias con RNNs y CNNs *(Processing Sequences)*
- **Objetivo:** Modelar datos secuenciales y series temporales.
- **Conceptos clave:** Neuronas recurrentes, Backpropagation Through Time (BPTT), forecasting univariado y multivariado, RNNs profundas, LayerNorm en RNNs, **LSTM**, **GRU**, convoluciones 1D causales y dilatadas (arquitectura **WaveNet**).
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `15_processing_sequences_using_rnns_and_cnns.ipynb` ejecutado
  - [ ] Ejercicios conceptuales + forecasting básico
  - [ ] Resumen propio creado

---

## Capítulo 16 · NLP con RNNs y Atención *(NLP with RNNs and Attention)* ⭐⭐⭐
- **Objetivo:** Entender a fondo la arquitectura **Transformer**, el corazón de todos los LLMs modernos (GPT, Gemini, Llama, Claude).
- **Apoyo Udemy:** `Natural Language Processing for Text Summarization` *(Jones Granatyr)*.
- **Conceptos clave:** Char-RNN, Análisis de Sentimiento, Masking, Encoder–Decoder para traducción, Beam Search, mecanismos de **Atención** (Bahdanau, Luong), **Arquitectura Transformer ("Attention Is All You Need")**: Positional Encoding, Scaled Dot-Product Attention, Multi-Head Attention, modelos BERT/GPT, Vision Transformers (ViT) y librería **Hugging Face `transformers`**.
- **Checklist:**
  - [ ] Lectura activa completada (tómate el tiempo necesario aquí; es el capítulo más influyente del libro)
  - [ ] Notebook `16_nlp_with_rnns_and_attention.ipynb` ejecutado
  - [ ] Dibujar en tu nota (o Canvas) el diagrama de Multi-Head Self-Attention explicado con tus palabras
  - [ ] Resumen propio creado

---

## Capítulo 17 · Autoencoders, GANs y Modelos de Difusión *(Autoencoders, GANs, and Diffusion Models)* ⭐
- **Objetivo:** Dominar los fundamentos de la **IA Generativa visual** (conecta directo con el curso de PyTorch de Semana 4).
- **Conceptos clave:** Autoencoders subcompletos, Stacked/Convolutional/Denoising/Sparse Autoencoders, **Variational Autoencoders (VAEs)** y espacio latente, **GANs** (Generador vs. Discriminador, problemas de entrenamiento, DCGAN, StyleGAN), **Denoising Diffusion Probabilistic Models (DDPM)** (proceso forward de ruido y reverse denoising).
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `17_autoencoders_gans_and_diffusion_models.ipynb` ejecutado en tu RTX 5070 Ti local
  - [ ] Comparar ventajas y limitaciones entre VAEs, GANs y Diffusion Models en tus notas
  - [ ] Resumen propio creado

---

## Capítulo 18 · Aprendizaje por Refuerzo *(Reinforcement Learning)* *(Opcional / Conceptual)*
- **Objetivo:** Conocer las bases de agentes que aprenden interactuando con un entorno (útil también para entender RLHF en LLMs).
- **Conceptos clave:** Agente, entorno, recompensas, descuento $\gamma$, Gymnasium/OpenAI Gym, Policy Gradients (REINFORCE), Procesos de Decisión de Markov (MDP), Q-Learning, Deep Q-Networks (DQN).
- **Nota anti-burnout:** Lee el capítulo para dominar los conceptos; haz los ejercicios de código solo si te sobra energía o te interesan videojuegos/robótica.
- **Checklist:**
  - [ ] Lectura conceptual completada
  - [ ] Resumen corto de conceptos clave creado

---

## Capítulo 19 · Entrenamiento y Despliegue de Modelos a Escala *(Training and Deploying at Scale)* ⭐
- **Objetivo:** Cerrar el libro con mentalidad de producción (puente directo hacia [[Semana 5 (28 dic-3 ene) - IA+C++, Docker-Kubernetes Security, Animación 3D e Ilustración]]).
- **Conceptos clave:** Formato `SavedModel`, **TensorFlow Serving** (REST y gRPC + Docker), despliegue en nube (Vertex AI / Cloud), **TFLite** (cuantización para móvil/edge), **TF.js** (modelos en navegador), entrenamiento acelerado en múltiples GPUs (`tf.distribute.MirroredStrategy`), paralelismo de datos vs. modelos.
- **Checklist:**
  - [ ] Lectura activa completada
  - [ ] Notebook `19_training_and_deploying_at_scale.ipynb` revisado/ejecutado
  - [ ] Resumen propio creado

---

🎉 **¡Libro completo de 19 capítulos dominado (Lun 21 dic)!** Continúa directo en [[Semana 4 (21-27 dic) - PyTorch-Adversarial ML-RAG, Escenarios 3D Anime y Fondos 2D]] con PyTorch, **Adversarial ML (FGSM/PGD/Backdoors)** y **RAG Local con NVIDIA Nemotron**.
