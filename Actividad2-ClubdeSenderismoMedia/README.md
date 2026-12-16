# Actividad web responsive - Club de Senderismo

## Ejercicio 1. Diagnóstico

Al revisar el CSS que tenía antes, vi algunos problemas que podían hacer que la página no se viera bien en móviles:

1. **El contenedor:** tenía un ancho de 960px. En una pantalla pequeña podía salirse de la pantalla.
2. **El menú:** los enlaces estaban en horizontal y el menú siempre se quedaba fijo arriba. En móvil tenía que estar en vertical y no quedarse pegado.
3. **Las tarjetas de rutas:** tenían un ancho fijo y estaban puestas con `inline-block`. En móvil no quedaban bien colocadas.
4. **La galería:** las fotos estaban colocadas con posiciones fijas y se podían montar unas encima de otras o quedar mal en pantallas pequeñas.
5. **Las opiniones:** la caja tenía scroll siempre, pero en tablet y ordenador tenían que verse todas sin tener que desplazarse dentro.
6. **El sello de nueva temporada:** tenía el mismo tamaño en todos los dispositivos, pero en móvil tenía que ser más pequeño.
7. **El botón de subir:** no tenía asegurado el tamaño mínimo de 44 x 44 px para poder pulsarlo bien.

## Ejercicio 2. Base responsive

He cambiado el CSS para que la página empiece adaptada a móvil y luego vaya cambiando según el tamaño de pantalla.

La etiqueta `viewport` ya estaba puesta en el HTML, así que la he dejado como estaba. También he cambiado el ancho del contenedor para que ocupe el espacio disponible, con un máximo de 960px.

He usado los dos puntos de corte que pide la actividad: 768px y 992px.

## Ejercicio 3. Cambios realizados

- **Móvil:** el menú aparece en vertical, las tarjetas y la galería van en una columna y las opiniones tienen una caja con scroll.
- **Tablet:** el menú aparece en horizontal y se queda arriba al hacer scroll. Las tarjetas y la galería pasan a dos columnas y las opiniones también.
- **Ordenador:** las tarjetas, la galería y las opiniones aparecen en tres columnas. La tarjeta del centro queda un poco más elevada y las polaroids tienen efecto al pasar el ratón por encima.

También he ajustado el sello y el botón de subir para que se adapten a cada tamaño.

## Ejercicio 4. Comprobaciones

Tengo que comprobar la página en estos tamaños: 360px, 768px, 992px y 1200px.

**Capturas:**
- Móvil (360px): añadir aquí `captura-360.png`.
- Ordenador (1200px): añadir aquí `captura-1200.png`.

También queda pendiente pasar el archivo `index.html` por el validador W3C para comprobar que no tenga errores.
