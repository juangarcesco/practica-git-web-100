# Laboratorio Práctico de GitHub Web (100 Ejercicios con `.txt`)

Este repositorio documenta una práctica completa de **100 ejercicios secuenciales** diseñados exclusivamente para la **interfaz gráfica web de GitHub**, utilizando únicamente archivos de texto plano (`.txt`).

El escenario consiste en llevar una **Bitácora de Mantenimiento de una Flota / Proyecto** para comprender en la práctica el historial real, las ramas (`branches`), los Pull Requests (`PR`), la resolución de conflictos, los `Issues` y los `Releases`.

---

## Tabla de Contenidos

* [Fase 1: Configuración Inicial y Primeros Commits (1 – 15)](#fase-1-configuración-inicial-y-primeros-commits-ejercicios-1--15)
* [Fase 2: Navegación del Historial, Blame y Borrado (16 – 25)](#fase-2-navegación-del-historial-blame-y-borrado-ejercicios-16--25)
* [Fase 3: Trabajo con Ramas (Branches) desde la Web (26 – 40)](#fase-3-trabajo-con-ramas-branches-desde-la-web-ejercicios-26--40)
* [Fase 4: Pull Requests (PR) y Fusión (Merge) (41 – 55)](#fase-4-pull-requests-pr-y-fusión-merge-ejercicios-41--55)
* [Fase 5: Provocar y Resolver Conflictos de Fusión (56 – 70)](#fase-5-provocar-y-resolver-conflictos-de-fusión-merge-conflicts-ejercicios-56--70)
* [Fase 6: Issues, Etiquetas, Hitos y Vinculación Automática (71 – 85)](#fase-6-issues-etiquetas-hitos-milestones-y-vinculación-automática-ejercicios-71--85)
* [Fase 7: Etiquetas de Versión (Tags) y Releases (86 – 93)](#fase-7-etiquetas-de-versión-tags-y-releases-ejercicios-86--93)
* [Fase 8: Búsqueda Avanzada, Permisos, Seguridad y Limpieza Final (94 – 100)](#fase-8-búsqueda-avanzada-permisos-seguridad-y-limpieza-final-ejercicios-94--100)

---

### Fase 1: Configuración Inicial y Primeros Commits (Ejercicios 1 – 15)
*Objetivo: Crear la estructura base, entender los commits directos en `main` y organizar carpetas desde la web.*

- [ ] **1.** Inicia sesión en GitHub. Haz clic en el botón verde **New** (o en el icono `+` arriba a la derecha > **New repository**).
  - **Repository name:** `practica-git-web-100`
  - **Visibilidad:** Public o Private (a tu elección).
  - **Add a README file:** déjalo **desmarcado**.
  - Haz clic en **Create repository**.
- [ ] **2.** En la pantalla inicial del repo vacío, haz clic en el enlace azul **creating a new file**.
  - **Nombre del archivo:** `00_indice.txt`
  - **Contenido:** `Bitácora General`
  - Haz clic en **Commit changes...**, escribe el mensaje: `init: crea archivo indice` y confirma en el botón verde.
- [ ] **3.** Haz clic en **Add file** > **Create new file**.
  - **Nombre del archivo:** `01_resumen.txt`
  - **Contenido:** `Estado actual: En configuracion`
  - **Commit message:** `docs: agrega resumen inicial`
- [ ] **4.** Haz clic sobre `01_resumen.txt` y luego en el icono del **lápiz** (Edit this file).
  - **Cambio:** reemplaza `En configuracion` por `Fase 1 iniciada` (la línea debe quedar: `Estado actual: Fase 1 iniciada`).
  - **Commit message:** `docs: actualiza estado a fase 1`
- [ ] **5.** Vuelve a la raíz del repositorio > **Add file** > **Create new file**.
  - **Nombre del archivo:** escribe `docs/reglas.txt` (al escribir `/` GitHub crea la carpeta `docs/` automáticamente).
  - **Contenido:** `1. No borrar historial`
  - **Commit message:** `docs: crea carpeta docs y reglas`
- [ ] **6.** Estando dentro de la carpeta `docs/` (o desde la raíz usando `docs/`), haz clic en **Add file** > **Create new file**.
  - **Nombre del archivo:** `docs/glosario.txt`
  - **Contenido:** `Commit: punto de guardado`
  - **Commit message:** `docs: agrega glosario base`
- [ ] **7.** Crea otro archivo en `docs/`:
  - **Nombre del archivo:** `docs/pendientes.txt`
  - **Contenido:**
    ```text
    1. Revisar logs de enero
    2. Validar archivo de configuracion
    3. Crear cierre de trimestre
    ```
  - **Commit message:** `docs: lista de pendientes iniciales`
- [ ] **8.** Desde la raíz, haz clic en **Add file** > **Create new file** para crear carpetas anidadas:
  - **Nombre del archivo:** `logs/2026/enero.txt`
  - **Contenido:** `Dia 1: Inicio de operaciones`
  - **Commit message:** `feat: crea registro de enero`
- [ ] **9.** Abre `logs/2026/enero.txt` y haz clic en el lápiz para editarlo.
  - **Agrega al final en una nueva línea:** `Dia 2: Revision de equipo`
  - **Commit message:** `feat: agrega dia 2 a enero`
- [ ] **10.** Vuelve a editar `logs/2026/enero.txt`:
  - **Agrega al final en una nueva línea:** `Dia 3: Sin novedades`
  - **Commit message:** `feat: agrega dia 3 a enero`
- [ ] **11.** Desde la raíz (o dentro de `logs/2026/`), crea un archivo nuevo:
  - **Nombre del archivo:** `logs/2026/febrero.txt`
  - **Contenido:** `Dia 1: Auditoria`
  - **Commit message:** `feat: crea registro de febrero`
- [ ] **12.** Abre `00_indice.txt` y edítalo para que quede así:
  ```text
  Bitácora General

  Carpetas:
  - docs/
  - logs/2026/
  ```
  - **Commit message:** `docs: actualiza indice con carpetas`
- [ ] **13.** Desde la raíz, crea un archivo nuevo:
  - **Nombre del archivo:** `config/ajustes.txt`
  - **Contenido:** `modo=produccion`
  - **Commit message:** `chore: crea archivo de ajustes`
- [ ] **14.** Abre `config/ajustes.txt` y haz clic en el lápiz.
  - En la caja superior del nombre del archivo, cambia `ajustes.txt` por `entorno.txt` (la ruta debe decir `config/entorno.txt`). No cambies el contenido.
  - **Commit message:** `chore: renombra ajustes a entorno`
- [ ] **15.** Regresa a la raíz del repositorio y crea un archivo temporal:
  - **Nombre del archivo:** `notas_rapidas.txt`
  - **Contenido:** `Borrador temporal`
  - **Commit message:** `chore: agrega notas temporales`

---

### Fase 2: Navegación del Historial, Blame y Borrado (Ejercicios 16 – 25)
*Objetivo: Auditar cambios línea por línea, leer diffs y gestionar eliminaciones.*

- [ ] **16.** Navega a `logs/2026/enero.txt` y haz clic en el botón **History** (icono de reloj arriba a la derecha del archivo). Confirma que aparecen 3 commits.
- [ ] **17.** En esa lista de historial, haz clic en el **código corto alfanumérico (Commit SHA)** correspondiente a `feat: agrega dia 2 a enero`. Revisa la línea resaltada en verde (*diff*).
- [ ] **18.** Regresa a la vista normal de `logs/2026/enero.txt` y haz clic en el botón **Blame** (arriba a la izquierda del contenido). Verifica qué commit creó cada una de las 3 líneas.
- [ ] **19.** En `logs/2026/enero.txt`, haz clic en **Raw** (arriba a la derecha) para ver el archivo en texto plano puro. Luego regresa con el botón "Atrás" del navegador.
- [ ] **20.** Ve a la raíz, abre `notas_rapidas.txt`, haz clic en el menú de tres puntos `...` (arriba a la derecha) y elige **Delete file**.
  - **Commit message:** `chore: elimina borrador temporal`
- [ ] **21.** Abre `docs/pendientes.txt` y edítalo para cambiar la tarea 1 a: `[HECHO] 1. Revisar logs de enero`.
  - **Commit message:** `docs: completa tarea 1`
- [ ] **22.** Abre `docs/reglas.txt` y agrega en una nueva línea: `2. Usar ramas para cambios grandes`.
  - **Commit message:** `docs: agrega regla de ramas`
- [ ] **23.** Ve a la raíz del repositorio y haz clic en el botón de **Commits** (encima de la lista de archivos a la derecha, icono de reloj con el número total).
- [ ] **24.** Busca el commit `chore: crea archivo de ajustes` y haz clic en el botón **Browse files** (icono `<>` a la derecha de ese commit) para explorar cómo lucía el repositorio en ese momento exacto.
- [ ] **25.** Haz clic en el selector de ramas/commits (arriba a la izquierda) y selecciona `main` para volver al presente.

---

### Fase 3: Trabajo con Ramas (Branches) desde la Web (Ejercicios 26 – 40)
*Objetivo: Aislar cambios en paralelo sin alterar la rama principal `main`.*

- [ ] **26.** En la raíz del repositorio, haz clic en el botón selector de ramas (`main`). Escribe `feature/marzo` y haz clic en **Create branch: feature/marzo from 'main'**.
- [ ] **27.** Verifica que el selector muestra `feature/marzo`. Haz clic en **Add file** > **Create new file**.
  - **Nombre:** `logs/2026/marzo.txt`
  - **Contenido:** `Dia 1: Inicio de trimestre`
  - **Commit message:** `feat: crea registro de marzo`
- [ ] **28.** En `feature/marzo`, edita `logs/2026/marzo.txt` agregando en una nueva línea: `Dia 2: Calibracion`.
  - **Commit message:** `feat: agrega dia 2 a marzo`
- [ ] **29.** En `feature/marzo`, edita `logs/2026/marzo.txt` agregando en una nueva línea: `Dia 3: Prueba de carga`.
  - **Commit message:** `feat: agrega dia 3 a marzo`
- [ ] **30.** Cambia el selector de ramas de vuelta a `main`. Entra a `logs/2026/` y confirma que `marzo.txt` **no existe** en `main`.
- [ ] **31.** Estando en `main`, abre el selector de ramas, escribe `docs/actualizacion-glosario` y haz clic en **Create branch: docs/actualizacion-glosario from 'main'**.
- [ ] **32.** En `docs/actualizacion-glosario`, edita `docs/glosario.txt` y agrega en una nueva línea: `Branch: linea paralela de desarrollo`.
  - **Commit message:** `docs: agrega definicion de branch`
- [ ] **33.** En `docs/actualizacion-glosario`, edita `docs/glosario.txt` y agrega en una nueva línea: `PR: solicitud para unir ramas`.
  - **Commit message:** `docs: agrega definicion de PR`
- [ ] **34.** Cambia el selector a `main`. Abre `docs/glosario.txt` y comprueba que sigue teniendo únicamente 1 línea.
- [ ] **35.** Desde `main`, crea una tercera rama llamada `hotfix/entorno`.
- [ ] **36.** En `hotfix/entorno`, edita `config/entorno.txt` cambiando `modo=produccion` por `modo=mantenimiento`.
  - **Commit message:** `fix: cambia entorno a mantenimiento`
- [ ] **37.** Cambia el selector a `main`. Edita `01_resumen.txt` agregando en una nueva línea: `Nota: Ramas paralelas activas`.
  - **Commit message:** `docs: nota sobre ramas activas`
- [ ] **38.** Ve a la pestaña de ramas haciendo clic en **Branches** (encima de la lista de archivos, al lado del número de ramas).
- [ ] **39.** Revisa las columnas **Ahead** (commits adelantados) y **Behind** (commits atrasados) de cada rama respecto a `main`.
- [ ] **40.** Desde `main`, crea una rama llamada `experimento/descartable`. Agrega un archivo `experimento.txt` con el texto `Prueba temporal` y haz commit (`chore: prueba descartable`). No la borres todavía.

---

### Fase 4: Pull Requests (PR) y Fusión (Merge) (Ejercicios 41 – 55)
*Objetivo: Integrar cambios de forma segura y probar los 3 tipos de fusión en GitHub.*

- [ ] **41.** Ve a la pestaña **Pull requests** (menú superior) y haz clic en el botón verde **New pull request**.
- [ ] **42.** Selecciona `base: main` y `compare: feature/marzo`. Desplázate hacia abajo para revisar los cambios en verde.
- [ ] **43.** Haz clic en **Create pull request**.
  - **Título:** `feat: agrega registros de marzo`
  - **Descripción:** `Se incluyen los tres primeros días de marzo.`
  - Haz clic en **Create pull request**.
- [ ] **44.** Dentro del PR, abre la pestaña **Files changed**. Pasa el mouse sobre la línea `Dia 1: Inicio de trimestre`, haz clic en el signo `+` azul que aparece a la izquierda, escribe `Revisado, formato correcto` y haz clic en **Add single comment**.
- [ ] **45.** Vuelve a la pestaña **Conversation** del PR. Haz clic en **Merge pull request** > **Confirm merge**.
- [ ] **46.** Haz clic en el botón **Delete branch** que aparece justo después de fusionar para eliminar `feature/marzo`.
- [ ] **47.** Ve a **Pull requests** > **New pull request**. Selecciona `base: main` y `compare: docs/actualizacion-glosario`. Título: `docs: amplia glosario`. Créalo.
- [ ] **48.** En este PR, abre la pestaña **Commits** y verifica que se muestran exactamente 2 commits.
- [ ] **49.** Vuelve a **Conversation**. En el botón verde **Merge pull request**, haz clic en la flecha desplegable de la derecha y selecciona **Squash and merge** > **Confirm squash and merge** (agrupa los 2 commits en 1 solo).
- [ ] **50.** Haz clic en **Delete branch** para borrar `docs/actualizacion-glosario`.
- [ ] **51.** Crea un nuevo PR con `base: main` y `compare: hotfix/entorno`. Título: `fix: actualiza modo de entorno`.
- [ ] **52.** En el botón desplegable de fusión, elige **Rebase and merge** > **Confirm rebase and merge**.
- [ ] **53.** Haz clic en **Delete branch** para borrar `hotfix/entorno`.
- [ ] **54.** Crea un PR con `base: main` y `compare: experimento/descartable`. **No lo fusiones**: desplázate hasta abajo y haz clic en **Close pull request**.
- [ ] **55.** Ve a la lista de **Branches** del repositorio y haz clic en el icono de la papelera junto a `experimento/descartable` para borrarla manualmente.

---

### Fase 5: Provocar y Resolver Conflictos de Fusión (Merge Conflicts) (Ejercicios 56 – 70)
*Objetivo: Entender por qué ocurren los conflictos y resolverlos desde el editor web.*

- [ ] **56.** Asegúrate de estar en `main`. Edita `01_resumen.txt` agregando al final en una nueva línea: `Prioridad del mes: Seguridad`.
  - **Commit message:** `docs: agrega prioridad seguridad`
- [ ] **57.** Desde `main`, crea una nueva rama llamada `conflicto-a`.
- [ ] **58.** En `conflicto-a`, edita `01_resumen.txt` cambiando la línea `Prioridad del mes: Seguridad` por: `Prioridad del mes: Velocidad`.
  - **Commit message:** `docs: cambia prioridad a velocidad`
- [ ] **59.** Cambia a `main`. Edita **exactamente la misma línea** en `01_resumen.txt` para que diga: `Prioridad del mes: Estabilidad`.
  - **Commit message:** `docs: cambia prioridad a estabilidad`
- [ ] **60.** Ve a **Pull requests** > **New pull request** con `base: main` y `compare: conflicto-a`. Créalo.
- [ ] **61.** Observa el recuadro de advertencia que dice **This branch has conflicts that must be resolved**.
- [ ] **62.** Haz clic en el botón **Resolve conflicts** para abrir el editor de conflictos de GitHub.
- [ ] **63.** Localiza las marcas `<<<<<<< conflicto-a`, `=======` y `>>>>>>> main`. Borra esas 3 líneas de marcas y deja únicamente:
  ```text
  Prioridad del mes: Estabilidad y Velocidad
  ```
- [ ] **64.** Haz clic en **Mark as resolved** (arriba a la derecha) y luego en el botón verde **Commit merge**.
- [ ] **65.** Ya de vuelta en el PR, haz clic en **Merge pull request** > **Confirm merge** y borra la rama `conflicto-a`.
- [ ] **66.** Desde `main`, crea una nueva rama llamada `conflicto-borrado`.
- [ ] **67.** En `conflicto-borrado`, abre `config/entorno.txt`, menú `...` > **Delete file**.
  - **Commit message:** `chore: elimina entorno en rama`
- [ ] **68.** Cambia a `main`, abre `config/entorno.txt` y edítalo cambiando `mantenimiento` por `produccion-v2`.
  - **Commit message:** `chore: actualiza entorno a v2`
- [ ] **69.** Crea un PR desde `conflicto-borrado` hacia `main`. Observa que GitHub detecta el conflicto de "archivo modificado vs archivo eliminado" y muestra qué acciones permite la web.
- [ ] **70.** Cierra este PR con **Close pull request** sin fusionar, y borra la rama `conflicto-borrado` desde la pestaña **Branches**.

---

### Fase 6: Issues, Etiquetas, Hitos (Milestones) y Vinculación Automática (Ejercicios 71 – 85)
*Objetivo: Usar GitHub como gestor de tareas conectado a los commits y PRs.*

- [ ] **71.** Ve a la pestaña **Issues** > **New issue**.
  - **Título:** `Crear reporte de abril`
  - **Descripción:** `Falta el archivo logs/2026/abril.txt`
  - Haz clic en **Create** (anota su número, por ejemplo `#1`).
- [ ] **72.** Crea un segundo Issue:
  - **Título:** `Actualizar indice general`
  - En la barra derecha, haz clic en **Labels** y selecciona `documentation`.
  - Haz clic en **Create** (anota su número, por ejemplo `#2`).
- [ ] **73.** Ve a **Issues** > **Labels** > **New label**.
  - **Label name:** `urgente`
  - **Color:** elige un tono rojo.
  - Haz clic en **Create label**.
- [ ] **74.** Crea un tercer Issue:
  - **Título:** `Revisar fallo en enero`
  - Asigna las etiquetas `urgente` y `bug` en la barra derecha. Créalo.
- [ ] **75.** Ve a **Issues** > **Milestones** > **New milestone**.
  - **Title:** `Cierre Q1 2026`
  - Haz clic en **Create milestone**.
- [ ] **76.** Abre cada uno de los 3 Issues creados y, en la barra derecha bajo **Milestone**, asígnalos a `Cierre Q1 2026`.
- [ ] **77.** Ve a la pestaña **Code**, confirma que estás en `main` y crea el archivo `logs/2026/abril.txt`.
  - **Contenido:** `Dia 1: Inicio de abril`
- [ ] **78.** Al hacer commit, usa este mensaje (reemplazando `#1` por el número real de tu Issue de abril):
  `feat: agrega abril, Closes #1`
- [ ] **79.** Ve a la pestaña **Issues** y confirma que `Crear reporte de abril` se cerró automáticamente gracias a la palabra clave `Closes`.
- [ ] **80.** En la pestaña **Code**, crea una nueva rama desde `main` llamada `fix/indice`.
- [ ] **81.** En `fix/indice`, edita `00_indice.txt` agregando `abril.txt` en la lista de registros. Commit: `docs: agrega abril al indice`.
- [ ] **82.** Crea un Pull Request desde `fix/indice` hacia `main`. En la descripción del PR escribe:
  `Fixes #2` *(usa el número real del issue "Actualizar indice general")*.
- [ ] **83.** Fusiona el PR y borra la rama `fix/indice`. Ve a **Issues** y comprueba que el Issue `#2` ahora está cerrado.
- [ ] **84.** Abre el Issue `Revisar fallo en enero` y escribe un comentario: `Revisado en logs/2026/enero.txt, no hay error`. Haz clic en **Comment**.
- [ ] **85.** Haz clic en **Close issue** (o *Close as not planned*). Ve a **Issues** > **Milestones** y verifica que `Cierre Q1 2026` muestra **100% complete**.

---

### Fase 7: Etiquetas de Versión (Tags) y Releases (Ejercicios 86 – 93)
*Objetivo: Congelar versiones oficiales del proyecto y generar paquetes descargables.*

- [ ] **86.** En la pestaña **Code** (raíz del repo), busca **Releases** en la columna derecha y haz clic en **Create a new release**.
- [ ] **87.** Haz clic en **Choose a tag**, escribe `v1.0.0` y selecciona **Create new tag: v1.0.0 on publish**.
- [ ] **88.** Completa los campos:
  - **Release title:** `Versión 1.0.0 - Cierre Q1`
  - **Description:** `Incluye estructura docs, logs de enero a abril y ajustes base.`
- [ ] **89.** Haz clic en **Publish release**.
- [ ] **90.** Regresa a **Code** (`main`), edita `docs/pendientes.txt` y marca la tarea 2 como `[HECHO] 2. Validar archivo de configuracion`.
  - **Commit message:** `docs: completa tarea 2`
- [ ] **91.** Ve de nuevo a **Releases** > **Draft a new release**. Crea el tag `v1.0.1` y pon como título `Versión 1.0.1`.
- [ ] **92.** En la descripción, haz clic en el botón **Generate release notes** para que GitHub genere automáticamente el resumen de PRs fusionados. Publica con **Publish release**.
- [ ] **93.** En la página de Releases, ve a `v1.0.0`, despliega **Assets** y descarga el archivo `Source code (zip)` para comprobar cómo se empaqueta ese punto exacto de la historia.

---

### Fase 8: Búsqueda Avanzada, Permisos, Seguridad y Limpieza Final (Ejercicios 94 – 100)
*Objetivo: Dominar los atajos, la analítica del repositorio y la configuración automática.*

- [ ] **94.** Presiona la tecla `/` (o haz clic en la lupa de búsqueda superior), escribe `Estabilidad` y presiona Enter. Confirma que encuentra la línea dentro de `01_resumen.txt`.
- [ ] **95.** Estando en la vista de archivos (**Code**), presiona la tecla `t` (o haz clic en **Go to file**), escribe `feb` y presiona Enter para saltar al instante a `logs/2026/febrero.txt`.
- [ ] **96.** Ve a la pestaña **Insights** > **Network** (menú izquierdo) para explorar el gráfico visual de todas las ramas, fusiones y commits que realizaste.
- [ ] **97.** En **Insights** > **Pulse**, revisa el resumen de actividad (cuántos PRs se fusionaron, cuántos Issues se cerraron y cuántos commits se hicieron).
- [ ] **98.** Ve a **Settings** > **General**. Desplázate a la sección *Pull Requests* y marca la casilla **Automatically delete head branches** (esto automatiza el borrado de ramas tras cada PR fusionado).
- [ ] **99.** Vuelve a **Code**, edita `01_resumen.txt` en `main` agregando al final en una nueva línea:
  `Laboratorio de 100 ejercicios completado el [fecha de hoy]`
  - **Commit message:** `docs: cierra laboratorio de 100 ejercicios`
- [ ] **100.** Ve a **Releases** > **Draft a new release** y publica la versión final con tag `v2.0.0` y título `Versión 2.0.0 - Laboratorio Completado`.