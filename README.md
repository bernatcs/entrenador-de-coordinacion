# 🥁 Entrenador de coordinación

App web sencilla (un solo archivo HTML) para entrenar la **coordinación de las dos manos** en percusión. Pensada para usar en clase: en el navegador del ordenador, tablet, móvil o proyector. Sin instalar nada.

> Pulsa **ESPACIO** (o toca la pantalla) y la app elige al instante una opción aleatoria. También funciona como **metrónomo** que va revelando qué tocar en cada pulso.

## Funciones

- **Opciones por filas:** escribe tus opciones, una por línea (manos, golpes, subdivisiones, números…).
- **Modo Manual (ESPACIO):** cada pulsación elige un resultado aleatorio al instante.
- **Secuencias (reordenaciones):** a partir de tus ítems genera ordenaciones aleatorias. Ej.: con `1, 2, 3, 4` y N=4 → `2 · 3 · 4 · 1`, `4 · 2 · 3 · 1`…
- **Metrónomo:** en cada clic muestra un ítem/secuencia aleatorio.
- **Anticipación (%):** el resultado aparece *antes* del clic, el porcentaje del pulso que elijas, para darte tiempo a prepararte.
- **Vista previa de los próximos:** muestra los siguientes resultados que vendrán.
- **Acelerando progresivo:** sube el tempo gradualmente, p. ej. de **55 a 105 BPM en 30 s** (con opción de repetir el ciclo).
- **Repetición:** casilla para permitir o evitar que se repita el mismo resultado seguido.
- **Layout estable:** el resultado se autoajusta dentro de una caja de tamaño fijo, así nada se mueve sea la palabra larga o corta.
- **Recuerda tu configuración** en el navegador entre sesiones.

## Cómo se usa

1. Abre `index.html` en el navegador (o la web publicada en GitHub Pages).
2. Escribe tus opciones, una por fila.
3. Elige **Ítem único** o **Secuencia**.
4. Modo **Manual**: pulsa `ESPACIO` o toca la pantalla.
   Modo **Metrónomo**: ajusta BPM, anticipación, próximos y acelerando, y pulsa **Empezar**.

## Despliegue (GitHub Pages)

Al ser un único archivo estático, se publica gratis con GitHub Pages. Pasos detallados en [`GUIA-GITHUB.md`](GUIA-GITHUB.md).

Resumen:
1. Crea un repositorio público y sube estos archivos.
2. `Settings` → `Pages` → *Source*: rama `main`, carpeta `/root`.
3. La URL pública aparece en unos minutos.

## Contribuir

Proyecto abierto a la comunidad de percusión y docencia. Ideas, mejoras y traducciones son bienvenidas:

- Abre un *Issue* para proponer ideas o reportar fallos.
- Envía un *Pull Request* con tus cambios.

Todo el código está en `index.html` (HTML + CSS + JavaScript, sin dependencias).

## Tecnología

HTML, CSS y JavaScript puro. El metrónomo usa la **Web Audio API** (clic con tiempo preciso). Sin librerías ni servidores.

## Licencia

[MIT](LICENSE) — libre para usar, modificar y compartir.
