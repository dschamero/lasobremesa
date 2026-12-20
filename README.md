# La Sobremesa

Juego de cartas con baraja española para jugar con amigos.

Esta es la web pública del juego:
- [Política de privacidad](https://dschamero.github.io/lasobremesa/privacidad.html)
- [Condiciones de uso](https://dschamero.github.io/lasobremesa/condiciones.html)
- [Jugar en el navegador](https://dschamero.github.io/lasobremesa/jugar/)

Contacto: lasobremesa.juego@gmail.com

Los textos se copian desde `docs/legal/` del repositorio del juego.

La carpeta `jugar/` es la versión web del juego (`npx expo export --platform web` con `experiments.baseUrl = /lasobremesa/jugar`). `.nojekyll` hace falta para que GitHub Pages sirva la carpeta `_expo`.

## Seguridad

GitHub Pages no deja poner cabeceras de seguridad, así que van como etiquetas `<meta>` en cada página: una política de contenido (CSP, solo deja cargar archivos de esta web, de Supabase y los avisos de Sentry) y `referrer: no-referrer`. Al regenerar `jugar/` o los textos legales, conserva esas dos líneas al principio de `<head>`. Si el juego empieza a usar otro servicio, hay que añadirlo a la CSP de `jugar/index.html` o no cargará.
