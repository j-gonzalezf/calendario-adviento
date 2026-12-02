# Calendario de Adviento de películas 🎄

Una película navideña para cada día hasta Nochebuena. Cada casilla se abre el día que le toca: al abrirla aparece el póster y una ficha con la dirección, el reparto, la sinopsis y el tráiler en español.

Se publica en **https://j-gonzalezf.github.io/calendario-adviento**.

## Qué es

Un juego entre amigos para diciembre de 2026. Es **temporal**: se retira después del 25 de diciembre.

## Cómo está hecho

- **Una sola página estática** (`index.html`): HTML, CSS y JavaScript sin dependencias ni compilación. GitHub Pages la publica tal cual desde la rama `main`.
- **Las películas** están en el array `PELICULAS` de `index.html`. La lista, con los datos contrastados y los tráileres, está en `peliculas.md`.
- **Las casillas** se desbloquean según la fecha del dispositivo (del 1 al 24 de diciembre). Las que ya se han abierto se guardan en el navegador (`localStorage`).
- **Los tráileres** se cargan desde `youtube-nocookie.com` solo al pulsar «Ver tráiler».
- **La nieve** se dibuja en un `canvas`. Con «reducir movimiento» activado en el sistema no hay nieve ni animaciones.

## Pósters

Los pósters de `posters/` pertenecen a sus estudios y distribuidoras. Se usan en este juego personal, sin ánimo de lucro, durante unas semanas.

## Probar en local

Basta con abrir `index.html` en el navegador. Para probar un día concreto: `index.html?dia=10`. Para borrar las casillas abiertas: `index.html?reset`.
