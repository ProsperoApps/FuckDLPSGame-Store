# Changelog — FuckDLPSGame Store

Cada release de GitHub usa este archivo como cuerpo (`body`) del release.
El diálogo de actualización en la app lo parsea y muestra como lista.

**Formato:** una línea por cambio. El CI toma todo lo que hay bajo
"Próxima release" hasta "## Archivo" y lo publica como notas del release.

---

## Próxima release

- La app queda en cinco idiomas: inglés, francés, portugués de Portugal, español y japonés. Se quitan las otras quince traducciones; quien tuviera guardado uno de esos idiomas pasa a inglés
- Los juegos Unity (IL2CPP) que se cerraban al segundo de abrirse, con `SIGSEGV` y `RIP 0x0`, ya arrancan: algunos volcados traen `Il2cppUserAssemblies.prx` con otra mayúscula de la que pide el `eboot` (`Il2CppUserAssemblies.prx`), Windows no lo distingue y la consola sí. Al extraer, la app le da al archivo el nombre que el juego abre, como hace PS5Upload
- Nuevo ajuste **Conservar archivos tras extraer** (apagado por defecto) y botón **Volver a extraer** en Descargas: con el ajuste activo, el RAR o ZIP descargado no se borra y el juego se puede extraer otra vez sin volver a descargarlo; borra la carpeta publicada en `homebrew/` y repite la extracción
- Se usa `fdlps` en el logo, la imagen local `fdlps.exfat` y el directorio de datos `fdlps-store`.
- La tienda recupera paquetes incompletos de `/data/downloads/packages` después de un reinicio inesperado y muestra **Retomar** en Descargas y en la página del juego cuando identifica una única fuente del catálogo.
- FIXED LINKS AND OTHER PROBLEMS
- Las fuentes de DLPSGame (posts de downloadgameps3) leen sus enlaces del navegador del sistema y los muestran en una lista con el título de cada uno, para elegir el host; se puede volver a la lista si un enlace está caído; al pulsar «Abrir página del host» de nuevo el post se lee otra vez y el aviso de enlaces aparece solo cuando termina la lectura
- Se quita el aviso de inicio con las redes sociales: la app abre directamente en la tienda
- La música de fondo viene desactivada por defecto; se activa en Ajustes
- Nuevo tema de colores inspirado en DLPSGame (azul sobre fondo azul marino) y se quitan los degradados blancos sobre el fondo del título del juego, el final de géneros populares y el visor de capturas

## Archivo

El historial de versiones anteriores vive en las releases de GitHub
(https://github.com/ProsperoApps/FuckDLPSGame-Store/releases).
