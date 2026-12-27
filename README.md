# Zenit Studio — web pública

Web pública de Zenit Studio en GitHub Pages: https://mikeljka.github.io/zenit-studio/

- `index.html`: portada bilingüe (EN por defecto, ES si el navegador está en español, o `?lang=es`) con la guía paso a paso para entrar en la beta cerrada, las tarjetas de los juegos y las preguntas frecuentes. `?juego=<id>` (o `#<id>`) resalta un juego; `?src=tt|ig|yt` marca de dónde viene la visita.
- `juegos.json`: datos de cada juego. Estados: `publicado`, `prueba_final` (12 testers y prueba de 14 días en marcha), `beta` (buscando testers: `testers` y `fecha_testers`), `lista`, `desarrollo`.
- `oxido/`: demo web de Óxido (hasta el día 15) y su política de privacidad. **No se edita a mano**: la publica el flujo «Zenit Studio: publicar web pública» del repositorio privado de desarrollo (MikelJka/Zenit) en cada cambio de Óxido.
- `scrap-empire/privacidad.html`: política de privacidad de Scrap Empire (copiada de `scrap-empire/public/privacidad.html` del repositorio de desarrollo).

Todo se publica desde `web-studio/` del repositorio de desarrollo con el flujo «Zenit Studio: publicar web pública»; no edites este repositorio a mano.

Aquí no hay código fuente de los juegos.
