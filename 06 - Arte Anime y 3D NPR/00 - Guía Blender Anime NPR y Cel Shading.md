---
tipo: guia-arte-3d
tema: Arte y Animación 3D Estilo Anime (NPR / Cel Shading) en Blender
motor_render: Blender EEVEE (RTX 5070 Ti)
bloque_diario: 17:30 – 19:45 (2 h 15 m/día)
tags:
  - blender-npr
  - cel-shading
  - anime-3d
  - animacion
  - grease-pencil
---

# 🎨 Guía Maestra: Arte y Animación 3D Estilo Anime (NPR / Cel Shading) en Blender

← [[00 - 📱 Agenda Diaria (Móvil)]] | [[00 - Dashboard Ruta de Estudio]]

> [!tip] Por qué Blender + EEVEE + tu RTX 5070 Ti son el combo ideal para Anime 3D
> A diferencia del fotorrealismo (Cycles), el **NPR (*Non-Photorealistic Rendering*) / Cel Shading** brilla en **EEVEE en tiempo real** porque solo EEVEE ofrece el nodo `Shader to RGB`, permitiendo controlar con precisión quirúrgica cortes de sombra, colores estilizados, *outlines* y *bloom* estilo estudio japonés.

---

## 🧱 Los 6 Pilares Técnicos del 3D Anime en Blender (Semanas 1–6)

### 1. Shader Cel Shading Real (Semana 2)
- **Receta base (nodos en EEVEE):**
  `Diffuse BSDF` → `Shader to RGB` → `ColorRamp (Interpolation: Constant)` → `Mix Color` (Color Luz vs. Color Sombra).
- **Regla de oro del color anime:** nunca sombreado con gris/negro muerto. Desplaza el tono de la sombra ligeramente hacia **azul/violeta** en exteriores de día, o hacia **magenta/púrpura cálido** en piel y atardeceres.
- **Rim Light (luz de contorno):** usa `Layer Weight (Facing/Fresnel)` → `ColorRamp (Constant)` → suma/mezcla un borde luminoso fino que separa al personaje del fondo.

### 2. Outlines (Contornos 2D en 3D — Semana 2)
- **Método A — *Inverted Hull* (rápido y limpio para siluetas):**
  1. Agrega modificador `Solidify` con `Offset = 1` y marca **Flip Normals** + **Material Offset = 1**.
  2. En el slot 2 crea un material `Emission` oscuro (no negro puro, ej. marrón/azul oscuro) con **Backface Culling** activado.
  3. Usa un *Vertex Group* en `Solidify` para adelgazar líneas en la cara y engrosarlas en ropa/cabello.
- **Método B — *Grease Pencil Line Art Modifier* (líneas internas precisas):**
  - Añade `Grease Pencil → Scene Line Art` apuntando a tu colección; controla contornos, pliegues (*Crease*) e intersecciones, y añade un modificador `Noise` muy sutil para que parezca tinta hecha a mano.

### 3. El Secreto de los Rostros Anime 3D: Normales Personalizadas (Semana 3)
- En modelos 3D normales, la luz crea sombras triangulares feas en la nariz y pómulos al girar la cabeza.
- **Solución profesional (estilo *Guilty Gear / Genshin / Lightning Boy*):**
  1. Coloca una esfera suave (proxy) envolviendo la cabeza.
  2. Añade al rostro el modificador **`Data Transfer`** → Source: Esfera → `Face Corner Data → Custom Normals` (restringido al *Vertex Group* de la piel facial).
  3. Resultado: sombra limpia y suave tipo dibujo 2D desde casi cualquier ángulo de luz.

### 4. Escenarios Anime y Follaje Estilo Ghibli / Shinkai (Semana 4)
- **Árboles esponjosos anime:** crea un volumen base para la copa, usa **Geometry Nodes** (`Distribute Points on Faces` → `Instance on Points`) con tarjetas de hojas pintadas, y aplica `Data Transfer` de normales desde la copa redondeada para que las hojas reciban la luz como una masa unificada.
- **Cielos y atmósfera:** cúpula con degradado celeste + nubes pintadas o procedurales con bordes duros/suaves + **Compositor (`Glare: Fog Glow`)** para dar ese brillo cálido característico del cine anime.

### 5. Rigging y Animación *Limited Animation / On Twos* (Semana 5)
- **Rigging:** `Rigify` (Human Meta-Rig) + cadenas de huesos simples para mechones clave de cabello y ropa; corrige hombros/codos con *Weight Painting* y usa *Shape Keys* para parpadeo y expresiones faciales.
- **Estética de movimiento anime:**
  - Trabaja en **24 fps**, anima **pose-to-pose** (priorizando siluetas fuertes y legibles).
  - En las acciones rápidas/clímax, aplica **Stepped Interpolation (cada 2 frames = "on twos" / 12 fps)** en el *Graph Editor* (`Modifier → Stepped Interpolation, Step = 2`) — ¡ese simple detalle hace que una animación 3D deje de verse "robótica/CGI" y se sienta 100% anime!
  - Mantén la cámara suave (24 fps) mientras el personaje va *on twos* cuando quieras un look cinematográfico moderno.

### 6. Bonus de Sinergia: Python en Blender (`bpy`) (Semana 6)
- Como dominas Python, puedes automatizar en el editor *Scripting* de Blender variantes de iluminación (día/atardecer/noche), renders en lote o generación procedural de elementos de escenario.

---

## 📚 Recursos de Apoyo
- **Udemy (ya en tu cuenta):** `Blender la guía completa para novatos` *(Juan Fernando Urrego, Alex Zapata)* — ideal para Semana 1.
- **Referencias gratuitas top de NPR Anime en YouTube (en inglés — doble beneficio con tu Bloque 5!):** *Lightning Boy Studio* (Ghibli trees & Toon Shader), *Royal Skies* (rigging/animación rápida), *Kristof Dedene* (fondos estilo anime en Blender) y *Blender Studio*.
