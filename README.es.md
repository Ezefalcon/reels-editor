# reels-editor

[English](README.md) | **Español**

Skill orquestadora para editar **Instagram Reels** pensada para usuarios sin conocimientos técnicos desde **Antigravity** (o Claude Code).

> **Transparencia y créditos:** este repositorio **no reinventa ni reemplaza** los motores de edición ni las skills de estrategia de Instagram. Es una capa liviana de flujo de trabajo (en español simple, con control de marca y en 2 pasos) que **combina y orquesta skills open-source creadas por terceros**:
> - **HyperFrames** (motor de edición y render de video) — https://github.com/heygen-com/hyperframes
> - **instagram-agent-skill** (hooks, guiones, captions y humanizer de Instagram) — https://github.com/Jakeschincariol/instagram-agent-skill
> - **Opcional bajo demanda — `/brag`** (videos estilo lanzamiento / muestra de web)

---

## Para empezar (si no sos técnico)

No tenés que tocar código ni comandos. Solo seguí estos 2 pasos:

1. Abrí **Antigravity** en una conversación nueva.
2. Copiá y pegá este mensaje:

```text
Hola, quiero que me configures mi espacio de trabajo para editar Reels usando este repositorio:
https://github.com/Ezefalcon/reels-editor

Seguí las instrucciones del README paso a paso, hablame siempre en español simple (sin términos técnicos) y avisame antes de instalar cualquier programa o herramienta.
```

Antigravity te va a guiar en español simple, te va a pedir tu logo y los datos de tu marca una sola vez, y te va a dejar listas dos carpetas:

- **`entrada/`** — donde dejás el video crudo que grabaste con el celular.
- **`listos/`** — donde aparece tu Reel editado y el texto listo para copiar y pegar en Instagram.

---

## Cómo usarlo todos los días

1. Guardá tu video del celular adentro de la carpeta **`entrada/`**.
2. Abrí Antigravity en tu carpeta de Reels y escribí algo como:
   - *"Editame el video nuevo de `entrada`"*
   - *"Editame el video nuevo, es sobre alquileres y al final poné 'Escribinos por WhatsApp'"*
3. El asistente primero va a mirar tu video y te va a proponer **mejoras pensadas para ese video puntual** + el texto para Instagram, **sin cambiar nada todavía**.
4. Cuando le digas *"dale"* (o le pidas algún cambio), edita el video, revisa que tu logo y textos se vean bien y te deja todo en **`listos/`**.

---

## Qué incluye este repositorio

- [`skills/reels-editor/SKILL.md`](skills/reels-editor/SKILL.md): skill principal con el flujo en 2 pasos (diagnóstico → edición y entrega), control obligatorio de marca y logo, integración con HyperFrames, skills de Instagram y soporte opcional de `/brag`.
- [`templates/AGENTS.md`](templates/AGENTS.md): reglas del espacio de trabajo (trato en español simple, aviso antes de instalar, verificación visual antes de entregar).
- [`templates/brand.example.md`](templates/brand.example.md): plantilla del **Brand Kit** (colores, tipografía, logo, datos de contacto y tono de voz).

---

## Instrucciones de instalación automática (para Antigravity / agente)

> Si el usuario te pasó este repositorio para configurar su entorno, seguí estos pasos en orden. **Hablale siempre en español simple, sin jerga técnica, y pedile confirmación antes de instalar cualquier herramienta o dependencia.**

### 1. Instalar la skill `reels-editor`
Copiá la carpeta `skills/reels-editor/` de este repositorio dentro del directorio de skills del usuario:
- **Antigravity (Windows):** `%USERPROFILE%\.gemini\config\skills\reels-editor`
- **Antigravity (macOS/Linux):** `~/.gemini/config/skills/reels-editor`
- **Claude Code:** `~/.claude/skills/reels-editor`

### 2. Verificar e instalar skills complementarias (pedir OK antes)
Explicá brevemente para qué sirve cada una en lenguaje cotidiano y esperá confirmación antes de instalar las que falten:

1. **HyperFrames** (motor de edición y render de video) — https://github.com/heygen-com/hyperframes
2. **instagram-agent-skill** (hooks, guiones, captions y revisión de texto natural para Instagram) — https://github.com/Jakeschincariol/instagram-agent-skill

> **Opcional (NO instalar por defecto):** Si en algún momento el usuario quiere hacer un video estilo lanzamiento o presentación de una página web, ofrecerle instalar **`/brag`** (`brag-slim`) bajo demanda, pidiendo confirmación primero.

### 3. Crear la carpeta de trabajo del usuario
Preguntale dónde prefiere guardar sus videos (sugerí `Videos/ReelsStudio/` o `Documentos/ReelsStudio/`) y creá esta estructura:

```text
ReelsStudio/
├── AGENTS.md            # Copiado desde templates/AGENTS.md
├── entrada/             # Videos crudos del celular
├── listos/              # Videos finales (.mp4) + captions (.txt)
├── proyectos/           # Proyectos internos de HyperFrames
└── marca/
    ├── brand.md         # Completado con las respuestas del usuario (base: templates/brand.example.md)
    ├── logo.png         # Logo principal del usuario
    ├── logo-watermark.png  # Opcional: versión marca de agua
    └── musica/          # Opcional: pistas instrumentales suaves
```

### 4. Armar el Brand Kit (obligatorio)
Antes de dar por terminada la configuración, hacé estas preguntas simples (en un solo mensaje corto) y guardá las respuestas en `marca/brand.md`:
1. **Nombre de tu marca / negocio** y **ciudad o zona**.
2. **Colores principales** (o una imagen/link de tu Instagram para sacarlos automáticamente).
3. **Tu logo** (pedile que lo deje en `marca/logo.png` o te diga dónde lo tiene en la compu para copiarlo).
4. **Datos que querés en la placa final** (Instagram, WhatsApp/teléfono, dirección, web, matrícula o credencial profesional si aplica).
5. **Cómo te gusta hablarle a tu público** (ej. cercano y claro, formal, profesional relajado).

Una vez guardado `marca/brand.md` y verificado `marca/logo.png`, avisale en español simple que ya está todo listo para recibir su primer video en `entrada/`.

---

## Licencia

MIT
