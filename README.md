# A de Caamaño · Pedidos en mesa

App web de pedidos por mesa para el restaurante A de Caamaño (Boiro).
El cliente pide desde el móvil y el pedido llega a la pantalla de barra con el número de mesa.

- Cliente: la página principal. Cada mesa abre con `?mesa=12` (el QR de la mesa apunta a esa dirección).
- Barra: la misma página con `#barra` al final. Desde ahí se marca "Empezar" → "Servido" → "Quitar de la pantalla".
- Solo pedidos: la app no cobra ni muestra totales. La cuenta la lleva el camarero.
- Sin APK: todo es una página web. Cualquier cambio se sube a este repositorio y se ve al recargar.

Todo lo editable (carta, precios, enlaces de reseñas, canal de sincronización) está al principio del
archivo `index.html`, en los bloques `REST` y `CARTA`.

## Cómo se guardan los pedidos

Hay dos modos, según el bloque `FIREBASE` del principio de `index.html`:

- `databaseURL` vacío: canal público de pruebas (MQTT). Vale para probar, no para el restaurante:
  depende de un servidor público y de que el móvil del cliente no cierre la página.
- `databaseURL` relleno: base de datos propia del restaurante (Firebase Realtime Database).
  Los pedidos se guardan en la base, el cliente puede cerrar la página y la barra los ve igual.

### Poner en marcha la base de datos (una sola vez)

1. Entra en console.firebase.google.com con la cuenta de Google del restaurante y pulsa "Crear proyecto".
   Nombre: `pedidos-caamano`. Desactiva Google Analytics (no hace falta). Crear proyecto.
2. Menú de la izquierda: Compilación → Realtime Database → "Crear base de datos".
   Ubicación `europe-west1`. Elige "Empezar en modo bloqueado". Habilitar.
3. Pestaña "Reglas": borra lo que haya, pega el bloque de abajo y pulsa "Publicar".
4. Menú: Compilación → Authentication → "Comenzar" → pestaña "Sign-in method" → activa
   "Correo electrónico/Contraseña" → Guardar.
5. Pestaña "Users" → "Agregar usuario": correo `barra@adecaamano.app` y una contraseña.
   Ese correo y esa contraseña son los que se teclean en el ordenador de la barra.
6. Pestaña "Settings" → "User actions" → desmarca "Enable create (sign-up)" → Guardar.
   Así nadie puede crearse una cuenta nueva aunque tenga la clave pública de la app.
7. Rueda ⚙️ → "Configuración del proyecto" → "Tus apps" → icono web `</>` → nombre `pedidos` → Registrar app.
   Copia el bloque `firebaseConfig` y pega `databaseURL` y `apiKey` en el bloque `FIREBASE` de `index.html`.

No hace falta tarjeta: el plan gratuito sobra para un restaurante.

### Reglas de la base de datos

```json
{
  "rules": {
    "pedidos": {
      ".read": "auth.token.email === 'barra@adecaamano.app'",
      "$pid": {
        ".write": "auth.token.email === 'barra@adecaamano.app' || !data.exists()",
        ".validate": "newData.hasChildren(['id','mesa','items','ts'])"
      }
    },
    "estados": {
      ".read": true,
      "$pid": {
        ".write": "auth.token.email === 'barra@adecaamano.app'"
      }
    }
  }
}
```

Qué permite: el cliente crea un pedido nuevo sin cuenta, pero no puede leer los pedidos de otros ni
cambiar uno ya enviado. Solo la cuenta de la barra ve todos los pedidos, cambia estados y borra.
El cliente sí puede leer el estado de su pedido (el chip "En la barra / En preparación / Servido").

Si algún día cambia el correo de la barra, hay que cambiarlo en las reglas y en `FIREBASE.barraEmail`.
