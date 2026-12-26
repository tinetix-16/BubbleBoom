# BubbleBoom

Juego de puzle para el móvil: arrastra una burbuja junto a las de su color. Con 4 o más juntas, explotan.

- **Niveles:** 14, cada uno con un modo distinto y un número limitado de jugadas. Se cambian en la lista `NIV`.
- **Piezas:** 5 juntas dan una doble rayada, 6 una con alas, 7 una multicolor y 8 una bomba. Se cambia en `MANO`.
- **Ayuda:** cada vez que fallas un nivel se pone un poco más fácil. Se cambia en `AYUDA`.

Se juega en https://tinetix-16.github.io/BubbleBoom/

El juego está en `index.html`, los muñecos en `munecos.js` y el jefe en `jefe.js`. En cada versión nueva hay que subir `app-version` en `index.html` y el número de `CACHE` en `sw.js`: así la app se actualiza sola.

La versión arcade anterior (v0.5) está en el historial, commit `c660d47`.
