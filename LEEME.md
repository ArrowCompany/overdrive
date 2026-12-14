# The Race of Arrow — cómo publicarlo

## 1. Crear el proyecto en Firebase (gratis)
1. Entra a https://console.firebase.google.com y toca **Agregar proyecto**. Nombre: `the-race-of-arrow`. Puedes desactivar Google Analytics.
2. En el menú **Compilación > Authentication** toca **Comenzar**, elige **Correo electrónico/contraseña** y actívalo.
3. En **Compilación > Firestore Database** toca **Crear base de datos**. Ubicación: la que sugiera (ej. `nam5`). Empieza en **modo de producción**.
4. En Firestore, pestaña **Reglas**: borra todo, pega el contenido de `firestore.rules` y toca **Publicar**.

## 2. Copiar la configuración al juego
1. En Firebase: engranaje ⚙ **Configuración del proyecto** > **Tus apps** > icono **</>** (Web). Nombre: `the-race-web`. No marques Hosting.
2. Te muestra un bloque `firebaseConfig`. Copia `apiKey`, `authDomain`, `projectId` y `appId`.
3. Abre `index.html` y, al inicio, reemplaza los `PEGA_AQUI` de `window.FIREBASE_CONFIG` con esos valores.
   (Esta clave es pública por diseño: lo que protege los datos son las reglas del paso 1.)

## 3. Subirlo a GitHub Pages
1. En GitHub (cuenta **arrowcompany**) crea el repositorio `the-race-of-arrow` (público).
2. Sube `index.html` y `board.jpg` (Add file > Upload files > Commit).
3. **Settings > Pages**: Source = *Deploy from a branch*, Branch = `main` / `(root)`. Guardar.
4. En 1–2 minutos queda en: `https://arrowcompany.github.io/the-race-of-arrow/`

## 4. Autorizar el dominio en Firebase
Authentication > **Settings** > **Dominios autorizados** > **Agregar dominio**: `arrowcompany.github.io`

## 5. ¡A jugar!
- Manda el link por WhatsApp. Cada amigo toca **Crear cuenta** una sola vez: correo, clave, nombre y color.
- Desde ahí entra directo. En iPhone: Compartir > **Agregar a pantalla de inicio** para tenerlo como app.
- Uno crea la sala (cuántos juegan y cuántas vueltas), los demás tocan **Entrar a la sala** y el anfitrión toca **Empezar carrera**.

Puntos por carrera: 1º 10 · 2º 7 · 3º 5 · 4º 3 · 5º 2 · 6º 1. El ranking se calcula del historial (todas las carreras o las últimas 10).
