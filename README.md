# Prácticas de HTML, CSS y JavaScript

Repositorio de prácticas del curso de desarrollo web: lecciones de HTML, CSS y JavaScript, cada una en su propia carpeta con su página y su hoja de estilos. Incluye una copia estática de la página de la UNEG usada como ejercicio de maquetación.

## Contenido

```
CSS/
  Leccion_01 … Leccion_05_gradiente   # estilos, display, div, gradientes
html/
  Leccion_01 … Leccion_07             # estructura, enlaces, iframes, formularios
  UNEG - Universidad Nacional Experimental de Guayana.html
js/
  HolaMundo.js, TiposDeDatos.js, Operadores.js, Funciones.js
  Array.js, Objects.js, Clases.js, Excepciones.js, CallBack.js, PromesaJS.js
  DOM/                                # manipulación del DOM
  landingPage/                        # landing con HTML, CSS y JS
```

## Cómo usarlo

No hay build ni dependencias. Abre cualquier `index.html` en el navegador:

```bash
# desde la raíz del repo
start "html/Leccion_01/index.html"     # Windows
open "html/Leccion_01/index.html"      # macOS
xdg-open "html/Leccion_01/index.html"  # Linux
```

Para los scripts sueltos de `js/`, ábrelos en la consola del navegador o ejecútalos con Node:

```bash
node js/TiposDeDatos.js
```

## Notas

- `html/UNEG - ..._files/` son los recursos descargados de la página original (Bootstrap, jQuery, fuentes); solo sirven para que esa copia se vea igual.
- `js/Lasagna.java` es un archivo suelto que no pertenece a las prácticas de JavaScript.
- Material de estudio: el código está pensado para leerse y modificarse, no como librería.
