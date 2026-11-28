# FuckDLPSGame-Store

FuckDLPSGame Store, una tienda de juegos para PS5 (`PPSA98520`) hecha con React sobre el framework `ps5-react`.

## Compilar

```sh
npm run setup        # una vez, después de clonar: instala las dependencias
npm run preview      # abre la app en una ventana en el PC
npm run dev          # igual, y se reinicia al guardar cambios en app/
npm run build:app    # compila la app de PS5 en ps5-react/dist/PPSA98520
npm run build        # además genera fdlps.exfat y update.zip (pide sudo para montar la imagen)
```

## Release

```sh
npm run release                        # compila, deja todo en 777 y genera PPSA98520.zip
npm run release -- --ip 192.168.1.90   # además lo despliega por FTP en /data/homebrew/PPSA98520
```

Opciones: `--port` (FTP, por defecto 2121) y `--skip-build` para empaquetar lo que ya hay en `ps5-react/dist`.
El zip contiene la carpeta `PPSA98520/` con todos los archivos en 777. El script solo imprime el comando
`gh release create`; publicar el release es un paso manual.

## Actualizaciones

La app consulta `releases/latest` de este repositorio y compara el tag con `VERSION` de `app/version.js`.
Si el tag es más nuevo, descarga el asset **`PPSA98520.zip`** (siempre ese nombre, sin versión). Para publicar
una actualización hay que subir `VERSION` y crear un release con un tag mayor (`v1.0.1`) que lleve ese zip.
La actualización desde el release solo aplica a la instalación como carpeta, no a la imagen exFAT.
