---
tipo: semana
semana: 2
fechas: Lun 7 – Dom 13 dic 2026
dias_plan: Días 7-13 (de 40)
estado: pendiente
tags:
  - semana-2
  - libro-geron
  - machine-learning
  - bajo-nivel
  - ciberseguridad
  - cel-shading
  - blender-npr
  - dibujo-anime
  - ingles
---

# 📅 Semana 2 (Lun 7 – Dom 13 dic): Géron ML, Bajo Nivel/Redes, Cel Shading NPR y Perspectiva

← [[Semana 1 (1-6 dic) - Python, C++, Linux-Bandit, Blender Base y Dibujo]] | [[00 - 📱 Agenda Diaria (Móvil)]] | [[Semana 3 (14-20 dic) - Géron Deep Learning, Memoria Volátil-DFIR, Personaje 3D y Anatomía]] →

> [!abstract] Meta de la Semana 2 (Entrega Sáb 12 dic)
> Dominar la **Parte I completa del libro de Géron (Caps. 1–9)**, profundizar en **C++ numérico + Bajo Nivel (`gdb`/ELF) + Redes Ethical Hacking**, dominar los **Shaders NPR / Cel Shading y Outlines en Blender EEVEE** y subir de nivel en rostro/cabello y **perspectiva de 3 puntos**.

---

## 🎯 Recursos Activos de Esta Semana
- **🧠 Bloque 1 (12:00–14:15):** **Libro Géron Parte I (Caps. 1–9)** + `~/proyectos/handson-ml3` + `MLflow` · Apoyo: `Practical ML with Scikit-Learn` y `Domina Python para la IA`
- **⚙️ Bloque 2 (15:00–17:00):** `Mathematical Algorithms in C++` · `Searching Algorithms in AI` · **Bajo Nivel Linux (`gdb`/ELF/memoria)** · `Learn Networking with respect to Ethical Hacking for 2024` (`nmap`/`tshark`/`scapy`)
- **🎨 Bloque 3 (17:30–19:45):** **Blender Anime NPR / Cel Shading** (`Shader to RGB` + `ColorRamp Constant`, *Inverted Hull Outlines*, *Grease Pencil Line Art*, *Rim Light*) · Ver [[00 - Guía Blender Anime NPR y Cel Shading]]
- **✏️ Bloque 4 (20:15–21:30):** Ojos, expresiones, cabello anime por volúmenes + **perspectiva de 3 puntos** para escenarios dinámicos
- **🇬🇧 Bloque 5 (21:30–22:15):** Inmersión diaria (45 min)

---

## 🗓️ Plan Día por Día

### Lun 7 dic (Día 7)
- [ ] **12:00–14:15 🧠:** **Géron Caps. 1 y 2** (End-to-End ML Project: `StratifiedShuffleSplit`, `ColumnTransformer`, `Pipeline`, `RandomizedSearchCV`) + notebook `02` registrado en `MLflow`.
- [ ] **15:00–17:00 ⚙️:** `Mathematical Algorithms in Computing using C++` (algoritmos numéricos y aritmética modular — base criptográfica).
- [ ] **17:30–19:45 🎨:** **Primer Shader Cel Shading (NPR) en Blender EEVEE:** `Diffuse BSDF` → `Shader to RGB` → `ColorRamp (Constant)` + color de sombra cálida/fría (nunca negro puro).
- [ ] **20:15–21:30 ✏️:** Estudio de **ojos anime** (construcción en 3D sobre la curvatura del cráneo, distintos estilos) y 6 expresiones básicas.
- [ ] **21:30–22:15 🇬🇧:** Shadowing + lectura de 2 págs de Géron en inglés + resumen diario en inglés.

### Mar 8 dic (Día 8)
- [ ] **12:00–14:15 🧠:** **Géron Cap. 3 (Clasificación)** — MNIST, Matriz de Confusión, Precision/Recall, F1, PR-AUC vs ROC-AUC en clases desbalanceadas (clave en seguridad).
- [ ] **15:00–17:00 ⚙️:** **Bajo Nivel en Linux con C/C++ y `gdb`:** compilar programas propios en C con `gcc -g -O0`, inspeccionar *stack frames*, registros (`info reg`), `x/20wx $rsp`, secciones ELF (`readelf`/`objdump`) y protecciones (ASLR, NX, canaries).
- [ ] **17:30–19:45 🎨:** **Outlines estilo Anime en Blender:** técnica #1 **Inverted Hull** (modificador `Solidify` + `Flip Normals` + material `Backface Culling` + grosor variable con *Vertex Groups*).
- [ ] **20:15–21:30 ✏️:** **Cabello anime por grandes masas/volúmenes** (jamás pelo por pelo): nacimiento del cabello, flujo, mechones primarios/secundarios y perspectiva.
- [ ] **21:30–22:15 🇬🇧:** Bloque diario de Inglés.

### Mié 9 dic (Día 9)
- [ ] **12:00–14:15 🧠:** **Géron Cap. 4 (Entrenamiento de Modelos)** — Gradient Descent, Bias/Variance, Ridge/Lasso, Logística/Softmax + implementar Softmax GD en NumPy puro.
- [ ] **15:00–17:00 ⚙️:** `Searching Algorithms in AI` (BFS/DFS, A*, heurísticas, minimax) + practicar con `nmap` y `tshark` en local.
- [ ] **17:30–19:45 🎨:** **Outlines técnica #2 — Grease Pencil (`Line Art` modifier):** trazos internos, pliegues, variación de grosor por profundidad de cámara y *Noise* sutil estilo dibujo a mano.
- [ ] **20:15–21:30 ✏️:** **Perspectiva de 3 puntos** (vistas épicas desde arriba/abajo: edificios, torres, pasillos) — 3 bocetos rápidos de composición.
- [ ] **21:30–22:15 🇬🇧:** Bloque diario de Inglés.

### Jue 10 dic (Día 10)
- [ ] **12:00–14:15 🧠:** **Géron Caps. 5 (SVMs) y 6 (Árboles de Decisión)** + notebooks `05` y `06` + contraste rápido en `Practical ML with Scikit-Learn`.
- [ ] **15:00–17:00 ⚙️:** `Learn Networking with respect to Ethical Hacking for 2024` (primera mitad: TCP/IP, handshake, puertos, DNS, HTTP/TLS, análisis de paquetes).
- [ ] **17:30–19:45 🎨:** **Iluminación NPR Anime:** combinar `Fresnel` / `Layer Weight` para **Rim Light** (luz de contorno), sombras estilizadas por color y pruebas de luz día vs atardecer sobre tu prop de Semana 1.
- [ ] **20:15–21:30 ✏️:** Retrato anime completo (cabeza + cuello + hombros + cabello + expresión) entintado limpio en Krita.
- [ ] **21:30–22:15 🇬🇧:** Bloque diario de Inglés.

### Vie 11 dic (Día 11)
- [ ] **12:00–14:15 🧠:** **Géron Caps. 7 (Ensembles), 8 (PCA) y 9 (No Supervisado / Detección de Anomalías)** + notebooks `07`, `08` y `09`.
- [ ] **15:00–17:00 ⚙️:** `Learn Networking with respect to Ethical Hacking` (segunda mitad: ARP/MITM conceptual, superficie de ataque, captura y filtrado de paquetes con `scapy`/`tshark`).
- [ ] **17:30–19:45 🎨:** **Mini-Escena NPR de práctica:** modelar un rincón anime sencillo (ej. escritorio escolar o parada de tren) aplicando tu **Shader Cel + Inverted Hull + Line Art + Rim Light**.
- [ ] **20:15–21:30 ✏️:** Boceto de escenario urbano anime (estación de tren o azotea) en perspectiva de 2–3 puntos con valores tonales simples (3 tonos: luz, medio, sombra).
- [ ] **21:30–22:15 🇬🇧:** Bloque diario de Inglés.

### Sáb 12 dic (Día 12) · 🛠️ Entrega Semana 2 (Hito S2)
- [ ] **12:00–17:00 🧠⚙️:** Terminar y subir a GitHub tu **Hito S2 Técnico**: Motor ML de Detección de Intrusiones/Anomalías (Scikit-Learn + Ensembles + GMM/IsolationForest + `MLflow` + *Ablation Study*).
- [ ] **17:30–21:30 🎨✏️:** Terminar y exportar tu **Hito S2 Creativo**: render final EEVEE de tu mini-escena NPR con Cel Shading + Outlines y tu lámina de retrato anime + boceto de escenario en perspectiva.
- [ ] **21:30–22:15 🇬🇧:** Explicación hablada de 3 min en inglés de tus resultados de ML y tu shader NPR.

### Dom 13 dic (Día 13) · 🌿 Descanso y Consolidación #2
- [ ] **0 teoría pesada nueva.** Descanso real; dibujo libre opcional.

---

➡️ Siguiente semana: [[Semana 3 (14-20 dic) - Géron Deep Learning, Memoria Volátil-DFIR, Personaje 3D y Anatomía]]
