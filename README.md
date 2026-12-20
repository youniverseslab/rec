<p align="center"><img src="assets/logo-512.png" width="120" alt="REC"></p>

<h1 align="center">REC</h1>
<p align="center"><b>Graba tu pantalla. Sin complicaciones.</b><br>En el navegador o como app para Windows 10/11.</p>

## REC web (esta página)

Abre la web publicada en GitHub Pages y graba directamente desde el navegador, sin instalar nada:

- **Pantalla, ventana, pestaña o área** (recortas la zona con el ratón)
- **Sonido del sistema** y/o **micrófono**, mezclados
- Calidad **Máxima / Alta / Media / Ligera**, 15–60 FPS, reducción a 1080p/720p/480p
- **MP4** (o WebM), **pausa**, cuenta atrás y **barra flotante** con Detener (Chrome/Edge)
- **Capturas** en PNG o JPG
- **Examinar**: guarda directamente en una carpeta (Chrome/Edge); si no, se descarga
- Atajos con la página activa: `Alt+R` grabar/detener · `Alt+S` captura · `Alt+P` pausa
- Todo ocurre en tu equipo: nada se sube a internet

Funciona en ordenador con Chrome, Edge o Firefox. Los móviles no permiten grabar la pantalla desde una web.

## REC para Windows

App de escritorio con atajos globales (`Ctrl+Alt+R`, `Ctrl+Alt+S`), codificación por GPU y GIF.

1. Descarga **[REC.zip](REC.zip)** y descomprímelo.
2. Doble clic en `instalar.bat`.
3. Abre **REC** desde el escritorio.

## Estructura

```
index.html, rec.js, rec.css   grabador web (GitHub Pages)
windows.html                  página de la app de Windows
assets/                       logo e iconos
lib/                          fix-webm-duration 1.0.6 (pone la duración a los WebM; copia idéntica a la de jsDelivr, con su licencia)
REC/                          código de la app de Windows
REC.zip                       la app lista para descargar
```

## Comprobación automática

En cada subida, GitHub ejecuta `node scripts/comprobar.mjs` (`.github/workflows/comprobar.yml`). Revisa que el JavaScript no tenga errores de sintaxis (también el de dentro de los HTML), que los JSON se puedan leer y que existan los archivos a los que apuntan los HTML, los CSS, el manifest y la lista del service worker. Si algo falla, la subida sale con una ✗ roja y llega un correo. Se puede lanzar a mano antes de subir. Es el mismo script en todas las apps del Lab que lo usan.

## Para otro chat o asistente que retome este proyecto

- Web publicada: https://youniverseslab.github.io/rec · repositorio: https://github.com/youniverseslab/rec
- Lee también el `CONTEXTO.md` del repositorio privado `youniverseslab/projects-datos` (cómo se trabaja en YOUNIVERSES Lab) y, al terminar, actualiza la ficha de REC en PROjects (estado y siguiente paso).
- `REC.zip` no es basura: es la descarga de la app de Windows que enlaza `windows.html`. Su contenido es el mismo que la carpeta `REC/`.
- Siguiente paso previsto: que la app de Windows sea un solo `.exe` portable (como Portals y el Programador), compilado por GitHub Actions, y que la web encaje con la estética del Lab.

## Licencia

El código de REC es software libre: puedes usarlo, estudiarlo, modificarlo y compartirlo bajo los términos de la [GNU General Public License, versión 3 o posterior](LICENSE). Si distribuyes una versión modificada, también debe ser software libre bajo la misma licencia y con su código disponible.

Copyright © 2026 YOUNIVERSES. El nombre, el logotipo y la marca YOUNIVERSES no forman parte de la licencia: no se pueden usar sin permiso (por ejemplo, para presentar como oficial una versión modificada).

Lo de terceros conserva su propia licencia:

- `lib/`: fix-webm-duration, con su licencia en esa carpeta.
