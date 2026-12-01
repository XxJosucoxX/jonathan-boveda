---
tipo: semana
semana: 5
fechas: Lun 28 dic 2026 – Dom 3 ene 2027 (flexible 31 dic–1 ene)
dias_plan: Días 28-34 (de 40)
estado: pendiente
tags:
  - semana-5
  - ia-cpp
  - docker
  - kubernetes
  - k8s-security
  - terraform
  - animacion-anime
  - ilustracion-anime
  - ingles
---

# 📅 Semana 5 (28 dic – 3 ene): IA+C++, Docker/Kubernetes Security, Animación 3D e Ilustración

← [[Semana 4 (21-27 dic) - PyTorch-Adversarial ML-RAG, Escenarios 3D Anime y Fondos 2D]] | [[00 - 📱 Agenda Diaria (Móvil)]] | [[Semana 6 (4-9 ene) - Capstones Finales (Técnico + Creativo Anime) e Inglés]] →

> [!abstract] Meta de la Semana 5 (Entrega Sáb 2 ene)
> Unir **IA + C++** (extensión rápida `pybind11` o inferencia eficiente + mini-reproducción de paper), dominar **Docker GPU + Kubernetes (`minikube`) + K8s Security + Terraform local** aprovechando tu avance previo (7% Docker / 22% K8s), dar vida a tu personaje con **Rigging y Animación 3D Anime (*on twos* 12 fps)** y crear tu **primera ilustración 2D completa (personaje + escenario)**.

---

## 🎯 Recursos Activos de Esta Semana
- **🧠 Bloque 1 (12:00–14:15):** **IA + C++** (`pybind11` / inferencia C++ / cuantización) + lectura en 3 pasadas de 1 paper de arXiv (`cs.LG`/`cs.CR`) + **scripting Python en Blender** (bonus automatización!)
- **⚙️ Bloque 2 (15:00–17:00):** `Build & Deploy ML App` · **`Azure DevOps & Docker` (7%)** · **`Kubernetes for developers` (22%)** · **`Terraform` local** (`minikube` + `trivy` + K8s Security)
- **🎨 Bloque 3 (17:30–19:45):** **Rigging y Animación 3D Estilo Anime en Blender** (Rigify, *weight painting*, animación *pose-to-pose*, **Stepped 12 fps "on twos"**, física de cabello/ropa y cámara cinematográfica)
- **✏️ Bloque 4 (20:15–21:30):** **Ilustración Anime Completa** (integrar personaje + escenario con perspectiva, cel shading 2D, luz ambiental y *rim light*)
- **🇬🇧 Bloque 5 (21:30–22:15):** Redacción de documentación técnica en inglés + shadowing (45 min)

---

## 🗓️ Plan Día por Día

### Lun 28 dic (Día 28)
- [ ] **12:00–14:15 🧠:** **Puente Python ↔ C++ para IA:** construir una extensión rápida con **`pybind11`** (o C++20 llamando operaciones de preprocesamiento/tensores) y medir el *speedup* real en tu Ryzen 7 9800X3D.
- [ ] **15:00–17:00 ⚙️:** Retomar **`Azure DevOps & Docker` (desde 7%)** + `Build & Deploy ML App`: escribir `Dockerfile` multi-stage **non-root** con soporte GPU (`nvidia-container-toolkit`) para tus experimentos de Semana 4 y escanear con **`trivy image`**.
- [ ] **17:30–19:45 🎨:** **Rigging del Personaje 3D Anime:** generar armatura con **Rigify** (o huesos simples + huesos extra para cabello/falda), emparentar con *Automatic Weights* y corregir deformaciones clave (*Weight Painting* en hombros, codos y rostro).
- [ ] **20:15–21:30 ✏️:** **Ilustración Final — Boceto y Composición:** integrar tu personaje anime dentro de un escenario coherente (misma línea de horizonte y puntos de fuga) + definir dirección principal de la luz.
- [ ] **21:30–22:15 🇬🇧:** Bloque diario de Inglés.

### Mar 29 dic (Día 29)
- [ ] **12:00–14:15 🧠:** **Inferencia eficiente e Investigación:** fundamentos de cuantización (FP16/BF16/INT8/GGUF) + elegir **1 paper corto de arXiv** (Adversarial ML o IDS/RAG) y aplicar lectura en 3 pasadas para tu Capstone de Semana 6.
- [ ] **15:00–17:00 ⚙️:** Retomar **`Kubernetes for developers` (desde 22%)**: Deployments, Services, **Kubernetes Jobs** (correr entrenamientos/evaluaciones ML en `minikube`), ConfigMaps, Secrets y probes `/health`.
- [ ] **17:30–19:45 🎨:** **Principios de Animación Estilo Anime en Blender:** *Blocking pose-to-pose* de una acción corta (ej. caminar, girar mirando a cámara o sacar espada, 3–5 segundos) cuidando silueta, anticipación y *follow-through*.
- [ ] **20:15–21:30 ✏️:** **Ilustración Final — Lineart Limpio:** entintado con variación de grosor de línea (más gruesa en sombras/primer plano, más fina en detalles y fondo) en Krita.
- [ ] **21:30–22:15 🇬🇧:** Bloque diario de Inglés.

### Mié 30 dic (Día 30)
- [ ] **12:00–14:15 🧠:** Empezar a prototipar la reproducción del experimento núcleo del paper elegido en PyTorch (RTX 5070 Ti + `MLflow`).
- [ ] **15:00–17:00 ⚙️:** **Kubernetes Security (Red/Blue Team en `minikube`):** endurecer Pods (`runAsNonRoot`, `allowPrivilegeEscalation: false`, `drop: ["ALL"]`), configurar **RBAC mínimo** y **`NetworkPolicies`** aislando servicios + auditar con `trivy config k8s/`.
- [ ] **17:30–19:45 🎨:** **El Look de Animación Japonesa (*Limited Animation / On Twos*):** convertir curvas clave a interpolación **Constant / Stepped (12 fps / cada 2 frames)** en partes rápidas, pulir *timing/spacing* y agregar movimiento secundario en cabello/ropa.
- [ ] **20:15–21:30 ✏️:** **Ilustración Final — Colores Base y Fondo:** rellenar flats limpios del personaje y bloquear valores/color del escenario detrás para asegurar contraste de lectura.
- [ ] **21:30–22:15 🇬🇧:** Bloque diario de Inglés.

### Jue 31 dic (Día 31 · 🎆 Horario Ligero por Fin de Año — 4 h máx.)
- [ ] **12:00–14:00 ⚙️:** Bloques esenciales de **`Deploy Infra in the Cloud using Terraform`** + escribir `terraform/` local contra `kreuzwerker/docker` o `hashicorp/kubernetes` (`init → plan → apply → destroy`).
- [ ] **14:30–16:30 🎨✏️:** Integrar tu personaje animado dentro de tu **Escenario 3D Anime** (Semana 4) y configurar el movimiento de cámara + cel shading en tu ilustración 2D.
- [ ] **Tarde/Noche:** 🎆 Libre para celebrar Año Nuevo.

### Vie 1 ene (Día 32 · 🎆 Año Nuevo — Descanso / Opcional 2 h ligeras)
- [ ] Día libre de Año Nuevo. Si quieres, dibuja o ajusta cámaras en Blender con calma.

### Sáb 2 ene (Día 33) · 🛠️ Entrega Semana 5 (Hito S5)
- [ ] **12:00–17:00 🧠⚙️:** **Hito S5 Técnico:** Clúster local **`minikube`** endurecido (K8s Security + `trivy` limpio) corriendo tu Job ML/Adversarial + inferencia RAG + código **`terraform/`** reproducible + módulo `pybind11` C++.
- [ ] **17:30–21:30 🎨✏️:** **Hito S5 Creativo:** Render de prueba de tu **clip animado 3D anime (3–5 s)** en EEVEE **+** tu **Ilustración Anime 2D completa** (cel shading + luz ambiental + rim light + efectos).
- [ ] **21:30–22:15 🇬🇧:** Escribir en inglés el `README.md` de tu clúster K8s.

### Dom 3 ene (Día 34) · 🌿 Descanso y Consolidación #5
- [ ] **0 teoría pesada nueva.** Último descanso antes de la gran semana final (4–9 ene).

---

➡️ Recta final: [[Semana 6 (4-9 ene) - Capstones Finales (Técnico + Creativo Anime) e Inglés]]
