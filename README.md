# ByePass · cartas extra

Fotos y datos de las cartas que a [TCGdex](https://tcgdex.dev) todavía le faltan, para «Mi colección» de [byepass.cl](https://byepass.cl).
Se publican en `cartas.byepass.cl`:

- `extras.json`: la lista (`id`, `n` nombre, `s` set, `num`, `img`, `a` acabados si TCGdex no tiene la carta).
- `<set>/<número>/high.webp` (600 px) y `low.webp` (245 px).

Cuando TCGdex publica una carta con foto, el sitio usa la de TCGdex.

Para subir fotos: `python files/cartas-extra.py <carpeta> --subir` (ver el comentario al inicio del script).
