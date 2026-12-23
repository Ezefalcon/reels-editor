---
name: reels-editor
description: >-
  Edita Instagram Reels de punta a punta para usuarios no técnicos usando un
  flujo adaptativo en 2 pasos (diagnóstico y propuesta -> edición, verificación
  visual y entrega). Integra HyperFrames para edición/render, las skills de
  Instagram (ig-reel, ig-caption, ig-human) para hooks y copies humanos, aplica
  obligatoriamente el Brand Kit y logo de marca, y ofrece /brag bajo demanda
  para videos estilo lanzamiento o muestra de web.
---

# Reels Editor — Flujo adaptativo de edición para Instagram

Esta skill es una **capa orquestadora** que combina skills existentes (**HyperFrames** para edición/render y **`instagram-agent-skill`** para ganchos y copies de Instagram, más **`/brag`** opcional bajo demanda) dentro de un flujo simple en 2 pasos orientado a usuarios no técnicos, asegurando siempre la identidad visual de la marca.

## Reglas innegociables

1. **Comunicación clara:** hablale siempre al usuario en español simple, sin jerga técnica (no mencionar HTML, CSS, GSAP, FFmpeg, JSON, comandos ni rutas técnicas a menos que lo pida).
2. **Permiso antes de instalar:** nunca instales programas, librerías, fuentes ni skills sin explicar primero qué es y para qué sirve y recibir el OK explícito.
3. **Nunca editar sin aprobar el plan:** cada video es distinto. Siempre presentá primero un diagnóstico con propuestas concretas y esperá confirmación antes de tocar el video.
4. **Control obligatorio de Brand Kit y Logo:** antes de proponer o editar, verificá `marca/brand.md` y `marca/logo.png`. **Nunca** inventes colores genéricos ni omitas el logo.

---

## Paso 0: Verificación de marca y dependencias

Antes de empezar con cualquier video:

1. **Brand Kit:**
   - Leé `marca/brand.md` (si existe en el workspace).
   - Verificá que exista `marca/logo.png` (y `marca/logo-watermark.png` si se usa).
   - Si falta el Brand Kit o el logo, pedile al usuario los datos faltantes en un mensaje corto antes de diseñar nada.
2. **Skills activas:**
   - Para edición y render de video: usar **HyperFrames** (`hyperframes`, `talking-head-recut`, `embedded-captions`, `hyperframes-animation`, `hyperframes-audio`).
   - Para ganchos, estructura de Reel y texto de Instagram: usar **`ig-reel`**, **`ig-caption`** y **`ig-human`** (de `instagram-agent-skill`).
   - **Opción `/brag` bajo demanda:** si el pedido del usuario es hacer un video promocional de una página web, lanzamiento de producto o presentación sin persona hablando a cámara, ofrecer la opción de usar **`/brag`** (o `brag-slim`). Si no está instalado, avisar qué es y pedir permiso para descargarlo antes de usarlo.

---

## Paso 1: Diagnóstico adaptativo y propuesta (NO editar todavía)

Cuando el usuario pida editar un video (por ejemplo, el archivo más reciente en `entrada/` o un archivo que comparta):

1. **Analizar el material real:**
   - Revisar duración, orientación (9:16 vertical 1080×1920), audio/transcripción, pausas, cortes bruscos, ritmo e iluminación/encuadre.
   - Identificar qué tipo de video es sin forzar un molde rígido (ej.: consejo hablando a cámara, tour de propiedad/producto, novedad, testimonio, anuncio rápido, muestra de sitio web).
2. **Armar la propuesta en español simple:**
   - **3 a 4 mejoras concretas para ese video puntual**, explicando *por qué* ayudan en Instagram (ej.: suavizar un corte brusco, reforzar los primeros 3 segundos con un título limpio, sumar subtítulos en un tramo largo sin apoyo visual, equilibrar música suave, acelerar la placa final).
   - **Confirmación de marca:** confirmar brevemente que se usarán los colores, tipografía, logo y datos de `marca/brand.md` (y preguntar si quiere cambiar el llamado a la acción final para este video).
   - **Propuesta de copy para Instagram:** usando `ig-reel`, `ig-caption` e `ig-human`, proponer un caption listo para publicar (primera línea fuerte que sobreviva el corte de *"... más"*, cuerpo natural y humano, CTA claro y 3 hashtags relevantes).
3. **Frenar y pedir OK:** preguntar si aprueba la propuesta tal cual o si quiere sacar/cambiar algo antes de editar.

---

## Paso 2: Edición, verificación visual y entrega

Solo después de recibir el OK del usuario:

1. **Construir / editar en HyperFrames** (en `proyectos/<nombre-video>/`):
   - **Tipografía:** cargar explícitamente la fuente de `marca/brand.md` (Google Fonts o archivo local en `assets/`) para evitar fallbacks del sistema.
   - **Zonas seguras de Instagram Reels (1080×1920):**
     - Mantener textos clave y subtítulos por encima del área de caption inferior y alejados del margen derecho (botones de like/comentar/compartir).
     - **Nunca tapar la cara** de la persona que habla.
   - **Estética limpia:** priorizar texto legible sobre sombreado suave en lugar de tarjetas/cajas invasivas, salvo que el usuario pida tarjetas explícitamente.
   - **Branding obligatorio:** aplicar la paleta exacta de `marca/brand.md` en palabras clave, divisores, lower-third y placa final; incluir siempre `logo.png` (y watermark si corresponde) en la placa final.
   - **Audio:** si se agrega música de fondo, aplicar *ducking* suave para que la voz se escuche siempre protagonista y clara.
2. **Chequeo de calidad antes de entregar (obligatorio):**
   - Ejecutar la validación de HyperFrames (`check`) y revisar capturas de los momentos clave (inicio/hook, desarrollo, transición y placa final).
   - Confirmar visualmente en las capturas:
     - El logo se ve nítido y bien proporcionado.
     - Los colores y la tipografía coinciden con `marca/brand.md`.
     - Ningún texto tapa la cara ni se corta fuera de la zona segura.
     - La placa final deja al menos 2.5–3 segundos cómodos de lectura.
3. **Render y entrega en `listos/`:**
   - Exportar el `.mp4` final en `listos/<nombre-claro>.mp4`.
   - Guardar el caption aprobado en `listos/<nombre-claro>-instagram.txt`.
   - Avisar al usuario en español simple qué se hizo, compartir los archivos listos y preguntar si quiere ajustar algo.
