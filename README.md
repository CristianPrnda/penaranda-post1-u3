# Post-contenido — Unidad 3: CSS3 Básico

## Descripción
Repositorio del laboratorio de la Unidad 3 de Programación Web —
Séptimo Semestre. Contiene dos partes: página de perfil con
selectores CSS avanzados, Box Model y posicionamiento
(`parte-1-perfil-css3/`) y dashboard responsivo con CSS Grid y
Flexbox (`parte-2-dashboard-grid/`).

## Parte 1 — Página de perfil
Página de perfil personal que implementa selectores CSS avanzados,
`box-sizing: border-box`, posicionamiento (fixed/relative/absolute),
una escala de espaciado con Custom Properties (`--space-3xs` a
`--space-3xl`), tipografía fluida con `clamp()` en el nombre de perfil
y formulario de contacto accesible con estados `:focus`. Ver
`parte-1-perfil-css3/`.

## Parte 2 — Dashboard con Grid y Flexbox
Dashboard responsivo con layout principal en CSS Grid
(`grid-template-areas`), sidebar y topbar en Flexbox, stat-cards con
Grid `auto-fill` responsivo, panel de contenido en proporción 2fr/1fr
con un tercer panel ("Notas del Sprint") posicionado mediante
colocación explícita de Grid (`grid-column: 1 / -1`), y tabla de
proyectos con franjas zebra vía `:nth-child(even)`. Sin frameworks
CSS externos. Ver `parte-2-dashboard-grid/`.

## Decisiones de diseño

### Parte 1 — Estrategia de especificidad para validación
Se eligió la **Estrategia A**: `input:invalid:not(:placeholder-shown)`.
Aprovecha la validación HTML5 nativa de los atributos `required` y
`type="email"`, y solo se activa después de que el usuario haya
escrito algo en el campo, evitando que los campos vacíos se muestren
en rojo al cargar la página. Su especificidad (0,0,2,0) es igual a la
de `input:focus` del Paso 7, por lo que ambas reglas conviven sin
necesidad de `!important`: cuando el campo tiene el foco activo, el
usuario ve el ring azul de `:focus`; al perder el foco con un valor
inválido, se activa el borde de error.

### Parte 2 — Breakpoint y estrategia de layout responsivo
Se eligió un breakpoint de **768px**, probado en DevTools (Toggle
device toolbar): por debajo de ese ancho el sidebar fijo de 220px
deja muy poco espacio para el contenido y la tabla de proyectos
dentro del panel 2fr/1fr empieza a cortar el texto de las columnas.
Se optó por la **Estrategia Grid** (redefinir `grid-template-areas`
a una sola columna: `"topbar" "sidebar" "main"`) en vez de la
Estrategia Flex, porque conserva las áreas nombradas ya definidas en
`.sidebar`, `.topbar` y `.dashboard-main` — no fue necesario tocar
sus reglas de `grid-area`, solo la definición de `.app-layout` dentro
del media query, lo que redujo el riesgo de romper el layout al pasar
de escritorio a móvil.

## Cómo visualizar el proyecto
1. Clonar el repositorio: `git clone https://github.com/CristianPrnda/penaranda-post1-u3.git`
2. Abrir la carpeta en Visual Studio Code
3. Clic derecho en `index.html` (de cada parte) → "Open with Live Server"

## Capturas de pantalla
![Página de perfil](parte-1-perfil-css3/img/captura-01.png)
![Dashboard - escritorio](parte-2-dashboard-grid/img/captura-01.png)
![Dashboard - móvil](parte-2-dashboard-grid/img/captura-02.png)