# A de Caamaño · Pedidos en mesa

App web de pedidos por mesa para el restaurante A de Caamaño (Boiro).
El cliente pide desde el móvil y el pedido llega a la pantalla de barra con el número de mesa.

- Cliente: la página principal. Cada mesa abre con `?mesa=12` (el QR de la mesa apunta a esa dirección).
- Barra: la misma página con `#barra` al final. Desde ahí se marca "En preparación" / "Servido" y se cobra en "Caja".
- Sin APK: todo es una página web. Cualquier cambio se sube a este repositorio y se ve al recargar.

Todo lo editable (carta, precios, enlaces de reseñas, canal de sincronización) está al principio del
archivo `index.html`, en los bloques `REST` y `CARTA`.
