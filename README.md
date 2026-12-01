# FFXIV Spanish — Texturas

Texturas del juego traducidas al castellano, listas para que **FFXIV Spanish Patcher** y el plugin
**FFXIV Spanish Translation Manager** las descarguen y las incluyan en el mod de Penumbra.

Este repositorio es un canal de distribución: no se edita a mano. Todo su contenido lo genera una
herramienta a partir de las fuentes `.psd` del proyecto de traducción.

## Contenido

```text
manifest.json                                    lista de texturas publicadas
tex/ui/icon/124000/en/124308_hr1.tex.zst         una textura, en su ruta del juego
tex/ui/icon/124000/en/124308.tex.zst             su versión de baja resolución
```

- Cada fichero bajo `tex/` es una textura `.tex` del juego (formato BC7) comprimida con Zstandard.
- La ruta bajo `tex/`, sin la extensión `.zst`, es la ruta del juego que la textura sustituye.

## `manifest.json`

```json
{
  "schema": 1,
  "textures": [
    {
      "path": "ui/icon/124000/en/124308_hr1.tex",
      "sha256": "huella del fichero .tex.zst",
      "size": 149233,
      "vanillaSha256": "huella de la textura original del juego al exportar",
      "sourceSha256": "huella de la fuente .psd"
    }
  ]
}
```

- `schema`: versión del formato. Un cliente que no la conozca desactiva las texturas y pide
  actualizarse.
- `sha256` y `size`: sirven para descargar solo lo que cambió y para verificar cada descarga.
- `vanillaSha256`: si la textura original del juego ya no coincide (un parche la cambió), el
  cliente omite esa textura en vez de aplicar una versión desfasada.
- `sourceSha256`: solo lo usa la herramienta de exportación, para no rehacer lo que no cambió.

## Cómo se genera

Desde el repositorio del Patcher, con una instalación local del juego:

```bash
dotnet run --project tools/XivSpanish.TextureBuilder -c Release -- export --upstream ../FFXIV-Spanish --game <carpeta game de FFXIV> --out ../FFXIV-Spanish-Textures
```

Después se revisa el diff y se hace commit y push a mano. Los clientes leen siempre la rama `main`.

## Aviso

Proyecto de aficionados, sin afiliación con Square Enix. Ver `NOTICE.md`.
