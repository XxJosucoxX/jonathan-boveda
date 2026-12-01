---
tipo: metodologia
fase: 0
modalidad: Plan Integral 40 Días (1 Dic 2026 – 9 Ene 2027)
estado: activo
horario: 12:00 – 22:30 (sueño 23:00 – 07:00)
tags:
  - fase-0
  - horario
  - anti-burnout
  - setup-local
  - movil
---

# 🛡️ Fase 0: Horario 12:00–22:30, Setup Local y Sincronización Móvil

← [[00 - Dashboard Ruta de Estudio]] | [[00 - 📱 Agenda Diaria (Móvil)]]

> [!important] Por qué este horario de 12:00 a 22:30 SÍ es sostenible 40 días
> - **8 h de sueño fijas (`23:00 → 07:00`)** + **mañana libre (`07:00 → 12:00`)** para ejercicio, desayuno y vida personal.
> - **Alternancia cognitiva:** la primera mitad (`12:00–17:00`) es **analítica** (IA, C++, Bajo Nivel, Seguridad, K8s); la segunda (`17:30–21:30`) es **visual/creativa** (Blender 3D Anime NPR y Dibujo 2D); y cierras (`21:30–22:15`) con **Inglés activo** sin fatiga lógica.
> - **Cuidado de manos y ojos:** 5 min de estiramiento de muñecas/ojos cada 90 min (crítico cuando combinas teclado + tableta/mouse para dibujo y 3D).

---

## ⏰ Plantilla de Día Estándar (Lun a Sáb · 8 h netas)

- **07:00 – 12:00** · ☀️ Mañana libre (ejercicio, desayuno, descanso)
- **12:00 – 14:15** *(2 h 15 m)* · 🧠 **Bloque 1 — IA (Python + Libro Géron + PyTorch)**
- **14:15 – 15:00** *(45 m)* · 🍽️ Comida sin pantallas
- **15:00 – 17:00** *(2 h)* · ⚙️ **Bloque 2 — C++, Bajo Nivel, Ciberseguridad y Kubernetes**
- **17:00 – 17:30** *(30 m)* · 🚶 Pausa activa (caminar y cambiar de chip mental)
- **17:30 – 19:45** *(2 h 15 m)* · 🎨 **Bloque 3 — Arte & Animación 3D Anime en Blender (NPR / Cel Shading)**
- **19:45 – 20:15** *(30 m)* · 🥪 Cena ligera
- **20:15 – 21:30** *(1 h 15 m)* · ✏️ **Bloque 4 — Dibujo Anime y Escenarios Anime**
- **21:30 – 22:15** *(45 m)* · 🇬🇧 **Bloque 5 — Inglés Activo** *(15 m shadowing + 15 m lectura técnica + 15 m resumen hablado/escrito)*
- **22:15 – 22:30** *(15 m)* · 📱 Cierre en [[00 - 📱 Agenda Diaria (Móvil)]]
- **23:00 – 07:00** *(8 h)* · 😴 Sueño obligatorio

> [!tip] Reglas de oro anti-saturación
> 1. **Domingos (6, 13, 20, 27 dic y 3 ene):** cero teoría pesada nueva; descanso real o 1–2 h libres de dibujo/3D solo por disfrute.
> 2. **Festivos (24–25 dic y 31 dic–1 ene):** bloques flexibles a mitad de carga (no rompas tu descanso familiar).
> 3. **Velocidad 1.75x–2x en videos técnicos** y **100% subtítulos en inglés** (jamás en español) para multiplicar tu inmersión.

---

## 🖥️ Estado de Tu Estación Local (Arch Linux · RTX 5070 Ti 16 GB)

### ✅ Ya verificado y funcionando
- [x] **Hardware:** Ryzen 7 9800X3D (16 hilos) · 32 GB RAM · RTX 5070 Ti 16 GB VRAM (CUDA 13.5) · 535 GB NVMe libres.
- [x] **Python 3.12.16** aislado vía `uv` en `~/proyectos/ai-fullstack-30days/.venv` + 28 notebooks de `~/proyectos/handson-ml3`.
- [x] **Compilador y Bajo Nivel / Seguridad:** `g++ 16.2`, `gdb 18.1`, `nmap 7.993`, `tshark 4.7.4`, `trivy 0.76.2`.
- [x] **Contenedores & K8s:** `docker 29.10` (sin `sudo`), `docker-compose`, `docker-buildx`, `nvidia-container-toolkit`, `kubectl`, `minikube`, `terraform`.
- [x] **Ollama local activo** con NVIDIA `nemotron-3.5-bolt:e4b`, `nemotron-3-nano` y `nomic-embed-text`.
- [x] **Obsidian:** Plantillas (`05 - Plantillas`) y Marcadores configurados.

### 🔧 Pendientes rápidos para tus nuevos bloques (Arte Anime + Móvil + GitHub)
- [ ] **Reparar `blender` en Arch** *(actualmente falla por `libhiprt0300264.so` faltante)* e instalar **`krita`** (dibujo anime 2D gratis y nativo) + **`syncthing`** (sincronizar Obsidian gratis con tu teléfono):
  ```bash
  sudo pacman -Syu blender hiprt krita syncthing
  ```
- [ ] **Activar Syncthing** *(si usas Android — o activa Obsidian Sync si usas iOS)*:
  ```bash
  systemctl --user enable --now syncthing
  # Abre http://127.0.0.1:8384 y comparte /home/josuco/Documentos/Jonathan Boveda con tu teléfono
  ```
- [ ] **Conectar tu propia llave SSH y remoto en GitHub** para `~/proyectos/ai-fullstack-30days` *(eliminamos las llaves anteriores como pediste)*.
- [ ] *(En Semana 3 — 14 dic)* Instalar PyTorch y TensorFlow CUDA (`sm_120`) + `mlflow`, `scapy`, `volatility3` en tu `.venv` Python 3.12.

---

➡️ Arranca el **Mar 1 de diciembre**: [[Semana 1 (1-6 dic) - Python, C++, Linux-Bandit, Blender Base y Dibujo]]
