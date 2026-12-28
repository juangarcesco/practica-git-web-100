# Laboratorio Práctico de GitHub Web (100 Ejercicios con `.txt`)

Este repositorio documenta una práctica completa de **100 ejercicios secuenciales** diseñados exclusivamente para la **interfaz gráfica web de GitHub**, utilizando únicamente archivos de texto plano (`.txt`).

El escenario consiste en llevar una **Bitácora de Mantenimiento de una Flota / Proyecto** para comprender en la práctica el historial real, las ramas (`branches`), los Pull Requests (`PR`), la resolución de conflictos, los `Issues` y los `Releases`.

---
| # | Qué haces (en corto) | Qué significa realmente en palabras sencillas |
|---:|---|---|
| 1 | Crear repo practica-git-web-100 | Creas la carpeta principal del proyecto en la nube de GitHub. |
| 2 | Crear 00_indice.txt | Guardas tu primer archivo y creas el primer "punto de guardado" (commit). |
| 3 | Crear 01_resumen.txt | Agregas un segundo archivo de texto al proyecto. |
| 4 | Editar 01_resumen.txt | Modificas un archivo existente y guardas una nueva foto de cómo quedó. |
| 5 | Crear docs/reglas.txt | Al escribir docs/ creas una carpeta y un archivo adentro al mismo tiempo. |
| 6 | Crear docs/glosario.txt | Guardas otro archivo dentro de la misma carpeta docs. |
| 7 | Crear docs/pendientes.txt | Creas una lista de tareas dentro de la carpeta docs. |
| 8 | Crear logs/2026/enero.txt | Creas una carpeta dentro de otra carpeta (logs > 2026) con un archivo. |
| 9 | Editar enero.txt (Día 2) | Añades información nueva al mismo archivo y guardas el cambio. |
| 10 | Editar enero.txt (Día 3) | Vuelves a añadir texto para ir acumulando historial de cambios. |
| 11 | Crear logs/2026/febrero.txt | Creas un segundo archivo de registro en la misma subcarpeta. |
| 12 | Actualizar 00_indice.txt | Mantienes al día tu archivo índice para reflejar las nuevas carpetas. |
| 13 | Crear config/ajustes.txt | Creas una carpeta de configuración con un parámetro de ejemplo. |
| 14 | Renombrar a entorno.txt | Cambias el nombre de un archivo sin perder su contenido ni su historial. |
| 15 | Crear notas_rapidas.txt | Agregas un borrador temporal en la raíz para practicar cómo borrarlo luego. |
| 16 | Ver History de enero.txt | Abres la línea de tiempo para ver cuántas veces se editó ese archivo. |
| 17 | Ver el ID del commit | Miras exactamente qué letras/líneas se agregaron (en verde) en un guardado. |
| 18 | Usar Blame | Ves quién escribió cada línea específica del archivo y en qué fecha. |
| 19 | Usar Raw | Abres el texto puro sin la interfaz de GitHub (útil para copiar o enlazar). |
| 20 | Borrar notas_rapidas.txt | Eliminas el borrador; el borrado también queda guardado como un commit. |
| 21 | Marcar tarea 1 [HECHO] | Actualizas el estado de una tarea dentro de un archivo de texto. |
| 22 | Agregar regla 2 en reglas.txt | Amplías la documentación del proyecto. |
| 23 | Abrir lista de Commits | Ves el historial completo de todo el repositorio, no solo de un archivo. |
| 24 | Usar Browse files antiguo | Viajas en el tiempo para ver cómo eran las carpetas en el pasado. |
| 25 | Volver a la rama main | Regresas al presente (la versión actual y oficial del proyecto). |
| 26 | Crear rama feature/marzo | Sacas una copia de trabajo paralela para no dañar la versión oficial. |
| 27 | Crear marzo.txt en la copia | Agregas un archivo que solo existe en tu borrador feature/marzo. |
| 28 | Editar marzo.txt (Día 2) | Sigues trabajando y guardando avances dentro de tu borrador. |
| 29 | Editar marzo.txt (Día 3) | Terminas tus avances en la copia paralela. |
| 30 | Cambiar a main y comprobar | Confirmas que main sigue intacta y limpia, sin marzo.txt. |
| 31 | Crear rama docs/actualizacion-glosario | Sacas otra copia paralela independiente para editar el glosario. |
| 32 | Editar glosario (1ra línea) | Agregas un término nuevo en esa copia paralela. |
| 33 | Editar glosario (2da línea) | Agregas otro término (acumulas 2 guardados en esta rama). |
| 34 | Verificar glosario en main | Compruebas que en la versión oficial el glosario no ha cambiado aún. |
| 35 | Crear rama hotfix/entorno | Sacas una copia rápida para una corrección de emergencia (hotfix). |
| 36 | Cambiar produccion a mantenimiento | Aplicas la corrección dentro de la rama hotfix/entorno. |
| 37 | Editar 01_resumen.txt en main | Haces un cambio directo en la versión oficial mientras existen otras ramas. |
| 38 | Abrir pestaña Branches | Ves el panel de control con todas las copias paralelas abiertas. |
| 39 | Revisar ahead / behind | Ves cuántos guardados le faltan o le sobran a cada copia respecto a main. |
| 40 | Crear rama experimento/descartable | Haces una prueba desechable para aprender a cancelar trabajo luego. |
| 41 | Ir a Pull requests > New | Inicias la solicitud formal para revisar y juntar dos ramas. |
| 42 | base: main ← compare: feature/marzo | Le dices a GitHub: "quiero meter lo de feature/marzo dentro de main". |
| 43 | Crear el PR de marzo | Abres la ficha de revisión con un título y una explicación clara. |
| 44 | Comentar línea en Files changed | Dejas una nota de revisión en una línea exacta (como hacen los equipos). |
| 45 | Merge pull request | Apruebas y unes los cambios de feature/marzo dentro de main con todo su historial. |
| 46 | Delete branch (feature/marzo) | Borras la copia temporal porque su contenido ya está a salvo en main. |
| 47 | Crear PR de actualizacion-glosario | Pides permiso para meter los cambios del glosario en main. |
| 48 | Revisar pestaña Commits del PR | Compruebas que esa rama trae exactamente los 2 guardados que hiciste. |
| 49 | Squash and merge | Aplastas esos 2 guardados en 1 solo commit limpio al entrar a main. |
| 50 | Borrar rama del glosario | Limpias la rama que ya cumplió su función. |
| 51 | Crear PR de hotfix/entorno | Abres la solicitud para meter la corrección urgente en main. |
| 52 | Rebase and merge | Metes el cambio poniéndolo al final de la fila en línea recta (sin nudos en el gráfico). |
| 53 | Borrar rama hotfix/entorno | Limpias la rama de la corrección urgente. |
| 54 | Cerrar PR de experimento/descartable | Rechazas y cierras una propuesta sin mezclarla con main. |
| 55 | Borrar rama manualmente | Eliminas desde la lista de Branches la prueba que descartaste. |
| 56 | Agregar Prioridad: Seguridad en main | Preparas una línea base para provocar un choque controlado. |
| 57 | Crear rama conflicto-a | Sacas una copia desde ese punto exacto. |
| 58 | Cambiar línea a Velocidad en copia | Editas la misma línea en la rama paralela. |
| 59 | Cambiar línea a Estabilidad en main | Editas exactamente la misma línea en main (ahora ambas chocan). |
| 60 | Crear PR de conflicto-a → main | Intentas juntar dos versiones que se contradicen en la misma línea. |
| 61 | Ver aviso de conflicto | Aprendes a reconocer la alerta amarilla cuando Git no puede decidir solo. |
| 62 | Clic en Resolve conflicts | Abres el editor web para resolver el choque a mano. |
| 63 | Borrar marcas <<< === >>> | Eliges el texto final que debe quedar y eliminas los símbolos de error. |
| 64 | Mark as resolved > Commit | Le confirmas a GitHub que ya arreglaste el conflicto. |
| 65 | Fusionar PR y borrar conflicto-a | Completas la unión y limpias la rama. |
| 66 | Crear rama conflicto-borrado | Preparas otro tipo de choque: borrar vs. editar. |
| 67 | Borrar entorno.txt en la copia | Eliminas el archivo en la rama secundaria. |
| 68 | Editar entorno.txt en main | Mientras tanto, el mismo archivo sigue vivo y editado en main. |
| 69 | Abrir PR y ver el conflicto | Observas cómo GitHub te avisa que una rama borró lo que la otra editó. |
| 70 | Cerrar PR y borrar rama | Descartas el intento fallido para mantener el proyecto sano. |
| 71 | Crear Issue Crear reporte de abril | Creas un ticket/tarea pendiente (por ejemplo, el #1). |
| 72 | Crear Issue con etiqueta documentation | Aprendes a categorizar tareas usando etiquetas de colores (Labels). |
| 73 | Crear etiqueta roja urgente | Personalizas tus propias categorías de prioridad. |
| 74 | Crear Issue con urgente y bug | Le pones varias etiquetas a un mismo problema. |
| 75 | Crear Milestone Cierre Q1 2026 | Creas una meta o fecha límite que agrupa varias tareas. |
| 76 | Asignar los 3 Issues al Milestone | Metes tus tickets dentro de esa meta para medir el porcentaje de avance. |
| 77 | Crear logs/2026/abril.txt en main | Haces el trabajo que pedía el Issue de abril. |
| 78 | Escribir Closes #1 en el commit | Le ordenas a GitHub que cierre automáticamente la tarea #1 al guardar. |
| 79 | Verificar Issue cerrado solo | Compruebas que la automatización funcionó sin cerrarlo a mano. |
| 80 | Crear rama fix/indice | Vuelves a usar una copia paralela para la siguiente tarea. |
| 81 | Agregar abril.txt en 00_indice.txt | Actualizas el índice en esa rama. |
| 82 | Abrir PR con Fixes #2 | Vinculas el cierre automático de la tarea al momento de aprobar el PR. |
| 83 | Fusionar PR y comprobar #2 | Verificas que al fusionar con main, el Issue #2 se cerró solo. |
| 84 | Comentar mencionando enero.txt | Documentas la revisión dentro del propio ticket. |
| 85 | Cerrar Issue y ver Milestone al 100% | Completas la última tarea y ves la barra de progreso llena. |
| 86 | Abrir Releases > New release | Empiezas a publicar una versión oficial y congelada del proyecto. |
| 87 | Crear tag v1.0.0 | Le pones un número de versión estándar a ese punto de la historia. |
| 88 | Escribir título y descripción | Documentas qué trae de nuevo esta versión. |
| 89 | Publish release | Dejas la versión v1.0.0 publicada y disponible para descarga. |
| 90 | Marcar tarea 2 [HECHO] en main | Haces una mejora pequeña después de la versión 1.0.0. |
| 91 | Crear Release v1.0.1 | Usas un número de parche (+0.0.1) para cambios pequeños. |
| 92 | Usar Generate release notes | Dejas que GitHub redacte automáticamente la lista de cambios incluidos. |
| 93 | Descargar el .zip de v1.0.0 | Compruebas que puedes bajar cómo estaba el proyecto en una versión antigua. |
| 94 | Buscar palabra con / | Usas el buscador global del repositorio para hallar texto dentro de archivos. |
| 95 | Presionar t y escribir feb | Usas el atajo de teclado para saltar a cualquier archivo al instante. |
| 96 | Ver Insights > Network | Miras el mapa visual de todas las ramas, fusiones y commits que hiciste. |
| 97 | Ver Insights > Pulse | Revisas el resumen estadístico de actividad (PRs unidos, Issues cerrados). |
| 98 | Activar Automatically delete head branches | Configuras GitHub para que borre solo las ramas ya fusionadas y no te toque hacerlo a mano. |
| 99 | Anotar fecha final en 01_resumen.txt | Cierras tu bitácora dejando constancia del fin del laboratorio. |
| 100 | Publicar versión final v2.0.0 | Congelas tu proyecto terminado con una versión mayor oficial. |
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
