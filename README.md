# FFXIV Spanish — Texturas

Texturas del juego traducidas al castellano, listas para que **FFXIV Spanish Patcher** y el plugin
**FFXIV Spanish Translation Manager** las descarguen y las incluyan en el mod de Penumbra.

Este repositorio es un canal de distribución: no se edita a mano. Todo su contenido lo genera una
herramienta a partir de las fuentes `.psd` del proyecto de traducción.

## Contenido

```text
manifest.json                                    lista de texturas y diccionarios publicados
dictionaries.json                                qué texturas comparten diccionario (lo lee el exportador)
dict/zone-duty-1.zst                             un diccionario de compresión compartido
tex/ui/icon/124000/en/124308_hr1.tex.zst         una textura, en su ruta del juego
tex/ui/icon/124000/en/124308.tex.zst             su versión de baja resolución
```

- Cada fichero bajo `tex/` es una textura `.tex` del juego (formato BC7) comprimida con Zstandard.
- La ruta bajo `tex/`, sin la extensión `.zst`, es la ruta del juego que la textura sustituye.

## Diccionarios

Las texturas de un mismo estilo se parecen mucho entre sí. Un diccionario son unas cuantas de ellas
puestas una tras otra; el resto del grupo se comprime «contra» él y ocupa alrededor de una cuarta
parte menos. Cada textura sigue siendo un fichero propio, así que se descarga solo lo que cambia.

- El cliente descarga el diccionario una vez, antes que las texturas que lo necesitan.
- **Un diccionario publicado no se regenera nunca.** Cambiarlo obligaría a recomprimir y volver a
  descargar todo su grupo.
- Una textura nueva o rehecha del mismo estilo usa el diccionario que ya existe; si se parece
  menos, simplemente ahorra menos.
- Un estilo nuevo recibe un diccionario nuevo, con otro nombre, añadiendo una línea a
  `dictionaries.json`. Lo ya publicado no se toca.
- Una textura que no encaja en ningún grupo se publica sin diccionario.

## `manifest.json`

```json
{
  "schema": 2,
  "textures": [
    {
      "path": "ui/icon/124000/en/124308_hr1.tex",
      "sha256": "huella del fichero .tex.zst",
      "size": 149233,
      "vanillaSha256": "huella de la textura original del juego al exportar",
      "sourceSha256": "huella de la fuente .psd",
      "dictionary": "zone-duty-1"
    }
  ],
  "dictionaries": [
    { "name": "zone-duty-1", "sha256": "huella de dict/zone-duty-1.zst", "size": 3737928 }
  ]
}
```

- `schema`: versión del formato. Un cliente que no la conozca desactiva las texturas y pide
  actualizarse.
- `sha256` y `size`: sirven para descargar solo lo que cambió y para verificar cada descarga.
- `dictionary`: nombre del diccionario con el que se comprimió la textura; falta si no usa ninguno.
- `vanillaSha256`: si la textura original del juego ya no coincide (un parche la cambió), el
  cliente omite esa textura en vez de aplicar una versión desfasada.
- `sourceSha256`: solo lo usa la herramienta de exportación, para no rehacer lo que no cambió.

## Cómo se genera

Desde el repositorio del Patcher, con una instalación local del juego:

```bash
dotnet run --project tools/XivSpanish.TextureBuilder -c Release -- export
```

Sin opciones usa los repositorios hermanos (`../FFXIV-Spanish` como fuente, `../FFXIV-Spanish-Textures`
como destino) y detecta sola la instalación del juego. `--upstream`, `--out` y `--game` permiten
indicar otras rutas.

Después se revisa el diff y se hace commit y push a mano. Los clientes leen siempre la rama `main`.

## Aviso

Proyecto de aficionados, sin afiliación con Square Enix. Ver `NOTICE.md`.
