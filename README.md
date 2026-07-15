# EvalIES — Control de Evaluaciones

Aplicación de seguimiento de evaluaciones, promoción y titulación por niveles y grupos. Es una app de una sola página (HTML+JS): no necesita servidor ni instalación, funciona directamente en el navegador.

## 📦 Qué hay en esta carpeta

```
index.html        ← la aplicación (antes "Seguimiento_Evaluacion.html")
manifest.json      ← permite "Añadir a pantalla de inicio" en iPad como si fuera una app
icon-180.png        ← icono para el acceso directo en iPad (Apple)
icon-192.png        ← icono estándar / manifest
icon-512.png        ← icono de alta resolución / manifest
.nojekyll           ← indica a GitHub Pages que sirva los archivos tal cual
```

El propio HTML ya traía preparadas las etiquetas para "instalarse" como PWA; lo que faltaba era el `manifest.json` y los iconos a los que apuntaba, así que los he creado a juego con el logo ("IE") que ya usa la cabecera de la app.

## 🚀 Publicarla en GitHub Pages

1. Crea un repositorio nuevo en GitHub (público), por ejemplo `evalies`.
2. Sube el **contenido** de esta carpeta a la raíz del repositorio:
   ```
   git init
   git add .
   git commit -m "EvalIES"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/evalies.git
   git push -u origin main
   ```
   (O, sin terminal: en la página del repo, "Add file" → "Upload files" y arrastra todos estos archivos.)
3. En el repositorio, ve a **Settings → Pages**.
4. En "Build and deployment" → "Source", elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`. Guarda.
5. Espera 1-2 minutos. Tu app quedará publicada en:
   ```
   https://TU-USUARIO.github.io/evalies/
   ```

Es un repo público, así que la URL es visible para quien la tenga — no hay nombres de alumnos ni profesores en el código (la app arranca sin ningún dato cargado). Los datos que introduzcas se guardan **en el navegador/dispositivo**, no se suben a GitHub (más abajo hay detalle de cómo funciona el guardado).

## 📱 Usarla en el iPad como una app

1. Abre la URL de GitHub Pages en **Safari**.
2. Toca el icono de compartir (el cuadrado con la flecha hacia arriba).
3. Elige **"Añadir a pantalla de inicio"**.
4. Se creará un icono propio ("IE"); al abrirlo, la app se ve a pantalla completa, sin la barra de Safari.

## ✏️ Cambios hechos para que funcione bien en iPad

Sin tocar la lógica ni el diseño de la app:

- **`manifest.json` e iconos**: no existían todavía; se han creado para que las etiquetas PWA que ya traía el HTML funcionen de verdad.
- **Arrastrar y soltar con el dedo** (pestañas de grupo, lista de materias personalizadas): usan el estándar HTML5 drag & drop, que en iPad solo funciona de forma nativa con **Apple Pencil, trackpad o ratón Bluetooth**, no con el dedo. Se ha añadido un polyfill (`drag-drop-touch`, vía CDN) para que también funcione con el dedo, sin cambiar el comportamiento en ordenador.
- **Redimensionar columnas de las tablas** (arrastrando el borde de una cabecera) y **mover el panel flotante de "códigos compensatorios"**: estos dos NO usaban el estándar drag & drop sino su propio sistema basado en eventos de ratón, así que el polyfill anterior no los cubre. Se les ha añadido soporte táctil directamente en su código (equivalente exacto al de ratón, gesto de arrastre con el dedo), sin alterar el comportamiento con ratón.
- **Altura de pantalla**: se usa `100dvh` cuando el navegador lo soporta, para que la barra de Safari (que aparece/desaparece al hacer scroll) no deje huecos raros.

El resto de la interfaz ya era responsive (con sus propios puntos de ruptura `@media`) y no se ha tocado.

## 💾 Sobre el guardado de datos (importante)

La app ya traía dos mecanismos de guardado, y ambos siguen funcionando igual en iPad:

- **Autoguardado en `localStorage`** del navegador: siempre activo, es la red de seguridad. Es **por navegador y por dispositivo** — lo que hagas en el iPad no aparece automáticamente en tu ordenador.
- **Guardar / Abrir como archivo `.evalies`**: en un ordenador con Chrome o Edge, la app puede escribir directamente sobre el archivo elegido (File System Access API). **Safari en iPad no soporta esa función de ningún navegador** (es una limitación de iOS/iPadOS, no de esta app), así que ahí "Guardar" descarga un archivo `.evalies` nuevo cada vez (como una descarga normal) en vez de sobrescribir el mismo. La app ya detecta esto automáticamente y avisa con un mensaje ("Este navegador no soporta File System Access...") — no hay que hacer nada especial, simplemente en iPad usarás la carpeta "Archivos descargados" para localizar tus copias.

Recomendación en iPad: apóyate en el autoguardado para el día a día, y usa "Guardar como" de vez en cuando para tener una copia de respaldo descargada.

## 🖨️ Impresión / exportar a PDF

Los informes usan `window.print()`; en iPad esto abre el diálogo de compartir de Safari con la opción de guardar como PDF, igual que en un ordenador.

## 🔧 Requisitos

- Conexión a internet la primera vez que se carga (Google Fonts, Chart.js y el polyfill táctil se cargan por CDN). Una vez cargada, Safari la cachea, pero no está pensada para funcionar 100% sin conexión.
- Safari en iPadOS reciente (o cualquier navegador de escritorio moderno; en Chrome/Edge de escritorio se aprovecha además el guardado directo de archivo).
