---
tipo: semana
semana: 4
fechas: Lun 21 – Dom 27 dic 2026 (flexible 24-25 dic Navidad)
dias_plan: Días 21-27 (de 40)
estado: pendiente
tags:
  - semana-4
  - pytorch
  - adversarial-ml
  - rag
  - blender-escenarios
  - fondos-anime
  - ingles
---

# 📅 Semana 4 (Lun 21 – Dom 27 dic): PyTorch, Adversarial ML/RAG, Escenarios 3D Anime y Fondos 2D

← [[Semana 3 (14-20 dic) - Géron Deep Learning, Memoria Volátil-DFIR, Personaje 3D y Anatomía]] | [[00 - 📱 Agenda Diaria (Móvil)]] | [[Semana 5 (28 dic-3 ene) - IA+C++, Docker-Kubernetes Security, Animación 3D e Ilustración]] →

> [!abstract] Meta de la Semana 4 (Entrega Sáb 26 dic)
> Cerrar el libro de Géron (**Caps. 18–19**), dar el salto a **PyTorch + Adversarial ML (FGSM/PGD) + RAG Local con NVIDIA Nemotron**, construir un **Escenario 3D Anime completo en Blender** (follaje con Geometry Nodes + cielo Shinkai) y pintar tus primeros **Escenarios Anime en 2D** usando color atmosférico. *(24 y 25 dic tienen carga reducida/flexible por Navidad).*

---

## 🎯 Recursos Activos de Esta Semana
- **🧠 Bloque 1 (12:00–14:15):** **Géron Caps. 18 (RL) y 19 (Escala)** · **`Generative AI with PyTorch`** *(Javier Ideami)* en RTX 5070 Ti
- **⚙️ Bloque 2 (15:00–17:00):** **Adversarial ML en PyTorch (FGSM/PGD/Backdoors)** · **`AI Vector Database Bootcamp`** (RAG local con **Ollama + NVIDIA Nemotron** + OWASP LLM)
- **🎨 Bloque 3 (17:30–19:45):** **Escenario 3D Estilo Anime en Blender** (arquitectura modular, árboles/nubes NPR con Geometry Nodes, cielo estilizado y Compositor *Glare/Bloom*)
- **✏️ Bloque 4 (20:15–21:30):** `Photoshop para el Diseño Gráfico de CERO a PRO` *(técnicas de color, luz y composición aplicadas en Krita)* + **Fondos Anime 2D** (nubes, vegetación, perspectiva atmosférica y *paint-over* sobre blockout 3D)
- **🇬🇧 Bloque 5 (21:30–22:15):** Inmersión diaria (45 min)

---

## 🗓️ Plan Día por Día

### Lun 21 dic (Día 21)
- [ ] **12:00–14:15 🧠:** **Géron Caps. 18 (Reinforcement Learning) y 19 (Despliegue a Escala)** — 🎉 **Libro de 19 capítulos completado**.
- [ ] **15:00–17:00 ⚙️:** Inicio **`Generative AI with PyTorch`** — fundamentos PyTorch (`nn.Module`, `autograd`, `DataLoader`, `torch.bfloat16`) y tabla `TensorFlow vs PyTorch`.
- [ ] **17:30–19:45 🎨:** **Escenario 3D Anime — Blockout y Arquitectura:** diseñar una escena anime icónica (ej. callejón japonés, templo en colina o estación rural al atardecer) usando piezas modulares y cámara fija de referencia.
- [ ] **20:15–21:30 ✏️:** **Teoría del color para fondos anime:** saturación controlada, armonías de color (día despejado, *golden hour* atardecer, noche neón) y **perspectiva atmosférica** (lo lejano pierde contraste y adopta el color del cielo).
- [ ] **21:30–22:15 🇬🇧:** Bloque diario de Inglés.

### Mar 22 dic (Día 22)
- [ ] **12:00–14:15 🧠:** **`Generative AI with PyTorch`** — GANs/Diffusion y **LLMs/Multimodal AI** corriendo localmente en tu RTX 5070 Ti (probar inferencia y hooks de activaciones).
- [ ] **15:00–17:00 ⚙️:** **Adversarial ML en PyTorch (desde cero):** implementar **FGSM** y **PGD** contra tu CNN de Semana 3 + entrenar **Adversarial Training** graficando *Robust Accuracy* vs $\epsilon$.
- [ ] **17:30–19:45 🎨:** **Follaje y Árboles Estilo Ghibli/Anime en Blender:** crear copas de árbol con **Geometry Nodes** (instanciando tarjetas/planos de hojas) + transferir normales desde una esfera suave para lograr el sombreado esponjoso anime.
- [ ] **20:15–21:30 ✏️:** **Pintura de cielos y nubes anime (estilo Makoto Shinkai / Ghibli):** degradados celestes, volumen en nubes con bordes suaves/duros y luz solar en Krita.
- [ ] **21:30–22:15 🇬🇧:** Bloque diario de Inglés.

### Mié 23 dic (Día 23)
- [ ] **12:00–14:15 🧠:** **`AI Vector Database Bootcamp`** — embeddings locales (`nomic-embed-text`), *chunking*, similitud coseno e indexación en Chroma/FAISS.
- [ ] **15:00–17:00 ⚙️:** Conectar tu RAG a **Ollama + NVIDIA Nemotron (`nemotron-3.5-bolt:e4b`)** + **OWASP Top 10 for LLMs**: probar y bloquear 10 ataques de *Prompt Injection* directo e indirecto (documentos envenenados).
- [ ] **17:30–19:45 🎨:** **Texturizado Estilizado y Cielo Anime en Blender:** shaders procedurales pintados (concreto, madera, pasto con *Noise + ColorRamp*), cúpula de cielo anime con nubes y partículas simples (pétalos/polvo flotando).
- [ ] **20:15–21:30 ✏️:** **Técnica Pro de Estudios Japoneses (*3D Blockout → 2D Paint-Over*):** exporta un render plano de tu escenario de Blender como base de perspectiva y píntalo encima en Krita agregando textura de pincel, luz atmosférica y detalles.
- [ ] **21:30–22:15 🇬🇧:** Bloque diario de Inglés.

### Jue 24 dic (Día 24 · 🎄 Horario Ligero por Nochebuena — 4 h máx.)
- [ ] **12:00–14:00 🧠⚙️:** Experimento de **Data Poisoning / Backdoor** en PyTorch + guardar métricas en `MLflow`.
- [ ] **14:30–16:30 🎨✏️:** **Compositor de Blender para Look Anime** (*Glare / Fog Glow* para luces cálidas, ajuste de color, líneas `Line Art` solo donde aportan) + avanzar tu fondo 2D en Krita.
- [ ] **Tarde/Noche:** 🎄 Libre para familia y Nochebuena.

### Vie 25 dic (Día 25 · 🎄 Navidad — Descanso / Opcional 2 h ligeras)
- [ ] Día libre de Navidad. Si te apetece en un rato tranquilo: pulir detalles del escenario 3D/2D sin presión.

### Sáb 26 dic (Día 26) · 🛠️ Entrega Semana 4 (Hito S4)
- [ ] **12:00–17:00 🧠⚙️:** **Hito S4 Técnico:** Suite de Adversarial ML (FGSM/PGD/Backdoor) + RAG Local NVIDIA Nemotron con evaluación cuantitativa de *Prompt Injection* (ASR) en GitHub.
- [ ] **17:30–21:30 🎨✏️:** **Hito S4 Creativo:** Render final en EEVEE de tu **Escenario 3D Anime NPR** (versión día + versión atardecer) **+** tu **Fondo Anime 2D** finalizado.
- [ ] **21:30–22:15 🇬🇧:** Explicación en inglés (3 min) de tu escena 3D y tus experimentos de AI Security.

### Dom 27 dic (Día 27) · 🌿 Descanso y Consolidación #4
- [ ] **0 teoría pesada nueva.** Descanso real.

---

➡️ Siguiente semana: [[Semana 5 (28 dic-3 ene) - IA+C++, Docker-Kubernetes Security, Animación 3D e Ilustración]]
