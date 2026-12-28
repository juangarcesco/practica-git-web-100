QUEDE EN EL 75

# Laboratorio Práctico de GitHub Web (100 Ejercicios con `.txt`)

Este repositorio documenta una práctica completa de **100 ejercicios secuenciales** diseñados exclusivamente para la **interfaz gráfica web de GitHub**, utilizando únicamente archivos de texto plano (`.txt`).

El escenario consiste en llevar una **Bitácora de Mantenimiento de una Flota / Proyecto** para comprender en la práctica el historial real, las ramas (`branches`), los Pull Requests (`PR`), la resolución de conflictos, los `Issues` y los `Releases`.

---
| # | Qué haces (en corto) | Qué significa realmente en palabras sencillas | Pasos |
|---:|---|---|---|
| 1 | Crear repo practica-git-web-100 | Creas la carpeta principal del proyecto en GitHub. | 1. Inicia sesión en GitHub.<br>2. Haz clic en New repository.<br>3. Nombre: `practica-git-web-100`.<br>4. Elige Public o Private.<br>5. Deja desmarcado Add a README file.<br>6. Clic en Create repository. |
| 2 | Crear 00_indice.txt | Creas tu primer archivo y primer commit. | 1. Haz clic en creating a new file.<br>2. Nombre: `00_indice.txt`.<br>3. Contenido: `Bitácora General`.<br>4. Commit message: `init: crea archivo indice`.<br>5. Clic en Commit changes. |
| 3 | Crear 01_resumen.txt | Agregas un segundo archivo al proyecto. | 1. Add file > Create new file.<br>2. Nombre: `01_resumen.txt`.<br>3. Contenido: `Estado actual: En configuracion`.<br>4. Commit: `docs: agrega resumen inicial`. |
| 4 | Editar 01_resumen.txt | Modificas un archivo existente y guardas una nueva versión. | 1. Abre `01_resumen.txt`.<br>2. Clic en el lápiz (Edit this file).<br>3. Cambia el contenido por `Estado actual: Fase 1 iniciada`.<br>4. Commit: `docs: actualiza estado a fase 1`. |
| 5 | Crear docs/reglas.txt | Creas una carpeta y un archivo dentro de ella. | 1. Add file > Create new file.<br>2. Nombre: `docs/reglas.txt`.<br>3. Contenido: `1. No borrar historial`.<br>4. Commit: `docs: crea carpeta docs y reglas`. |
| 6 | Crear docs/glosario.txt | Agregas otro archivo dentro de docs. | 1. Add file > Create new file.<br>2. Nombre: `docs/glosario.txt`.<br>3. Contenido: `Commit: punto de guardado`.<br>4. Commit: `docs: agrega glosario base`. |
| 7 | Crear docs/pendientes.txt | Creas una lista de tareas del proyecto. | 1. Crea `docs/pendientes.txt`.<br>2. Escribe:<br>`1. Revisar logs de enero`<br>`2. Validar archivo de configuracion`<br>`3. Crear cierre de trimestre`.<br>3. Commit: `docs: lista de pendientes iniciales`. |
| 8 | Crear logs/2026/enero.txt | Creas carpetas anidadas y un archivo. | 1. Add file > Create new file.<br>2. Nombre: `logs/2026/enero.txt`.<br>3. Contenido: `Dia 1: Inicio de operaciones`.<br>4. Commit: `feat: crea registro de enero`. |
| 9 | Editar enero.txt (Día 2) | Añades información y guardas otro commit. | 1. Abre `logs/2026/enero.txt`.<br>2. Clic en el lápiz.<br>3. Agrega `Dia 2: Revision de equipo` en una nueva línea.<br>4. Commit: `feat: agrega dia 2 a enero`. |
| 10 | Editar enero.txt (Día 3) | Sigues acumulando cambios en el historial. | 1. Edita `logs/2026/enero.txt`.<br>2. Agrega `Dia 3: Sin novedades`.<br>3. Commit: `feat: agrega dia 3 a enero`. |
| 11 | Crear logs/2026/febrero.txt | Creas otro archivo dentro de la misma subcarpeta. | 1. Add file > Create new file.<br>2. Nombre: `logs/2026/febrero.txt`.<br>3. Contenido: `Dia 1: Auditoria`.<br>4. Commit: `feat: crea registro de febrero`. |
| 12 | Actualizar 00_indice.txt | Actualizas el índice con las carpetas existentes. | 1. Abre `00_indice.txt`.<br>2. Clic en Edit.<br>3. Agrega:<br>`Carpetas:`<br>`- docs/`<br>`- logs/2026/`.<br>4. Commit: `docs: actualiza indice con carpetas`. |
| 13 | Crear config/ajustes.txt | Creas una carpeta de configuración. | 1. Add file > Create new file.<br>2. Nombre: `config/ajustes.txt`.<br>3. Contenido: `modo=produccion`.<br>4. Commit: `chore: crea archivo de ajustes`. |
| 14 | Renombrar a entorno.txt | Cambias el nombre de un archivo sin cambiar su contenido. | 1. Abre `config/ajustes.txt`.<br>2. Clic en el lápiz.<br>3. Cambia el nombre a `config/entorno.txt` en la caja superior.<br>4. Commit: `chore: renombra ajustes a entorno`. |
| 15 | Crear notas_rapidas.txt | Creas un archivo temporal para practicar su eliminación. | 1. Regresa a la raíz.<br>2. Add file > Create new file.<br>3. Nombre: `notas_rapidas.txt`.<br>4. Contenido: `Borrador temporal`.<br>5. Commit: `chore: agrega notas temporales`. |
| 16 | Ver History de enero.txt | Consultas el historial de modificaciones de un archivo. | 1. Abre `logs/2026/enero.txt`.<br>2. Haz clic en History.<br>3. Comprueba que aparecen 3 commits. |
| 17 | Ver el ID del commit | Identificas los cambios específicos de un guardado. | 1. En History, busca `feat: agrega dia 2 a enero`.<br>2. Haz clic en su código SHA.<br>3. Revisa las líneas resaltadas en verde (diff). |
| 18 | Usar Blame | Identificas quién modificó cada línea y cuándo. | 1. Regresa a `enero.txt`.<br>2. Haz clic en Blame.<br>3. Comprueba qué commit creó cada una de las 3 líneas. |
| 19 | Usar Raw | Consultas el contenido puro de un archivo. | 1. Abre `enero.txt`.<br>2. Haz clic en Raw.<br>3. Observa el texto sin formato de GitHub.<br>4. Regresa con Atrás. |
| 20 | Borrar notas_rapidas.txt | Eliminas un archivo y guardas el borrado en el historial. | 1. Abre `notas_rapidas.txt`.<br>2. Menú de tres puntos (...).<br>3. Delete file.<br>4. Commit: `chore: elimina borrador temporal`. |
| 21 | Marcar tarea 1 [HECHO] | Actualizas el estado de una tarea. | 1. Abre `docs/pendientes.txt`.<br>2. Edita la primera línea a `[HECHO] 1. Revisar logs de enero`.<br>3. Commit: `docs: completa tarea 1`. |
| 22 | Agregar regla 2 en reglas.txt | Amplías la documentación del proyecto. | 1. Abre `docs/reglas.txt`.<br>2. Agrega `2. Usar ramas para cambios grandes`.<br>3. Commit: `docs: agrega regla de ramas`. |
| 23 | Abrir lista de Commits | Consultas el historial completo del repositorio. | 1. Regresa a la raíz del repositorio.<br>2. Haz clic en Commits, encima de la lista de archivos.<br>3. Explora los guardados. |
| 24 | Usar Browse files antiguo | Consultas cómo estaba el repositorio anteriormente. | 1. Busca el commit `chore: crea archivo de ajustes`.<br>2. Haz clic en Browse files (`<>`).<br>3. Explora la estructura de ese momento. |
| 25 | Volver a la rama main | Regresas a la versión oficial actual. | 1. Abre el selector de ramas.<br>2. Selecciona `main`.<br>3. Comprueba que estás en la versión actual. |
| 26 | Crear rama feature/marzo | Creas una copia paralela para trabajar sin afectar main. | 1. Abre el selector de ramas.<br>2. Escribe `feature/marzo`.<br>3. Clic en Create branch from main. |
| 27 | Crear marzo.txt en la copia | Creas un archivo que solo existe en esa rama. | 1. Comprueba que estás en `feature/marzo`.<br>2. Add file > Create new file.<br>3. Nombre: `logs/2026/marzo.txt`.<br>4. Contenido: `Dia 1: Inicio de trimestre`.<br>5. Commit: `feat: crea registro de marzo`. |
| 28 | Editar marzo.txt (Día 2) | Continúas trabajando en la rama paralela. | 1. Abre `marzo.txt`.<br>2. Agrega `Dia 2: Calibracion`.<br>3. Commit: `feat: agrega dia 2 a marzo`. |
| 29 | Editar marzo.txt (Día 3) | Realizas otro cambio en la misma rama. | 1. Edita `marzo.txt`.<br>2. Agrega `Dia 3: Prueba de carga`.<br>3. Commit: `feat: agrega dia 3 a marzo`. |
| 30 | Cambiar a main y comprobar | Verificas que los cambios de la rama no afectan main. | 1. Cambia el selector a `main`.<br>2. Abre `logs/2026/`.<br>3. Comprueba que `marzo.txt` no existe. |
| 31 | Crear rama docs/actualizacion-glosario | Creas otra copia independiente para actualizar el glosario. | 1. Desde main, abre el selector de ramas.<br>2. Escribe `docs/actualizacion-glosario`.<br>3. Crea la rama desde main. |
| 32 | Editar glosario (1ra línea) | Agregas un término nuevo en la rama paralela. | 1. Cambia a `docs/actualizacion-glosario`.<br>2. Edita `docs/glosario.txt`.<br>3. Agrega `Branch: linea paralela de desarrollo`.<br>4. Commit: `docs: agrega definicion de branch`. |
| 33 | Editar glosario (2da línea) | Agregas otro término y un segundo commit. | 1. Edita `docs/glosario.txt`.<br>2. Agrega `PR: solicitud para unir ramas`.<br>3. Commit: `docs: agrega definicion de PR`. |
| 34 | Verificar glosario en main | Compruebas que los cambios todavía no están en main. | 1. Cambia a `main`.<br>2. Abre `docs/glosario.txt`.<br>3. Comprueba que conserva únicamente una línea. |
| 35 | Crear rama hotfix/entorno | Creas una rama para una corrección urgente. | 1. Desde main, abre el selector de ramas.<br>2. Escribe `hotfix/entorno`.<br>3. Crea la rama. |
| 36 | Cambiar produccion a mantenimiento | Modificas la configuración en la rama hotfix. | 1. Cambia a `hotfix/entorno`.<br>2. Abre `config/entorno.txt`.<br>3. Cambia `modo=produccion` por `modo=mantenimiento`.<br>4. Commit: `fix: cambia entorno a mantenimiento`. |
| 37 | Editar 01_resumen.txt en main | Realizas un cambio directo en la rama oficial. | 1. Cambia a `main`.<br>2. Edita `01_resumen.txt`.<br>3. Agrega `Nota: Ramas paralelas activas`.<br>4. Commit: `docs: nota sobre ramas activas`. |
| 38 | Abrir pestaña Branches | Consultas las ramas existentes. | 1. Regresa a la raíz del repositorio.<br>2. Haz clic en Branches, junto al número de ramas.<br>3. Observa las ramas creadas. |
| 39 | Revisar ahead / behind | Comparas el avance de cada rama respecto a main. | 1. Entra en Branches.<br>2. Busca las columnas Ahead y Behind.<br>3. Compara los commits de cada rama. |
| 40 | Crear rama experimento/descartable | Creas una rama de prueba que luego descartarás. | 1. Desde main, crea `experimento/descartable`.<br>2. Crea `experimento.txt`.<br>3. Contenido: `Prueba temporal`.<br>4. Commit: `chore: prueba descartable`. |
| 41 | Ir a Pull requests > New | Inicias una solicitud para integrar cambios. | 1. Abre Pull requests.<br>2. Haz clic en New pull request. |
| 42 | base: main ← compare: feature/marzo | Indicas qué rama recibirá los cambios y cuál los aporta. | 1. Selecciona `base: main`.<br>2. Selecciona `compare: feature/marzo`.<br>3. Revisa las diferencias en verde. |
| 43 | Crear el PR de marzo | Creas la solicitud formal de integración. | 1. Clic en Create pull request.<br>2. Título: `feat: agrega registros de marzo`.<br>3. Descripción: `Se incluyen los tres primeros días de marzo.`<br>4. Confirma Create pull request. |
| 44 | Comentar línea en Files changed | Dejas una observación sobre una línea específica. | 1. Abre Files changed.<br>2. Busca `Dia 1: Inicio de trimestre`.<br>3. Pasa el mouse y haz clic en +.<br>4. Escribe `Revisado, formato correcto`.<br>5. Clic en Add single comment. |
| 45 | Merge pull request | Integras los cambios de feature/marzo en main. | 1. Abre Conversation.<br>2. Clic en Merge pull request.<br>3. Confirma con Confirm merge. |
| 46 | Delete branch (feature/marzo) | Eliminas una rama que ya cumplió su función. | 1. Después de fusionar el PR.<br>2. Clic en Delete branch.<br>3. Comprueba que se eliminó `feature/marzo`. |
| 47 | Crear PR de actualizacion-glosario | Solicitas integrar las modificaciones del glosario. | 1. Pull requests > New pull request.<br>2. Base: `main`.<br>3. Compare: `docs/actualizacion-glosario`.<br>4. Título: `docs: amplia glosario`.<br>5. Crea el PR. |
| 48 | Revisar pestaña Commits del PR | Compruebas los commits incluidos en una solicitud. | 1. Abre el PR del glosario.<br>2. Entra en Commits.<br>3. Verifica que aparecen exactamente 2 commits. |
| 49 | Squash and merge | Agrupas varios commits en uno solo. | 1. Regresa a Conversation.<br>2. Abre la flecha junto a Merge pull request.<br>3. Selecciona Squash and merge.<br>4. Clic en Confirm squash and merge. |
| 50 | Borrar rama del glosario | Eliminas la rama que ya fue integrada. | 1. Después de fusionar el PR.<br>2. Clic en Delete branch.<br>3. Comprueba que se eliminó `docs/actualizacion-glosario`. |
| 51 | Crear PR de hotfix/entorno | Solicitas integrar una corrección urgente. | 1. Pull requests > New pull request.<br>2. Base: `main`.<br>3. Compare: `hotfix/entorno`.<br>4. Título: `fix: actualiza modo de entorno`.<br>5. Crea el PR. |
| 52 | Rebase and merge | Integras cambios manteniendo un historial lineal. | 1. Abre el menú de fusión.<br>2. Selecciona Rebase and merge.<br>3. Clic en Confirm rebase and merge. |
| 53 | Borrar rama hotfix/entorno | Limpias la rama de corrección. | 1. Después de fusionar el PR.<br>2. Clic en Delete branch. |
| 54 | Cerrar PR de experimento/descartable | Rechazas una propuesta sin integrarla. | 1. Crea un PR con base `main` y compare `experimento/descartable`.<br>2. No lo fusiones.<br>3. Baja hasta el final.<br>4. Clic en Close pull request. |
| 55 | Borrar rama manualmente | Eliminas una rama descartada. | 1. Abre Branches.<br>2. Busca `experimento/descartable`.<br>3. Haz clic en el icono de papelera. |
| 56 | Agregar Prioridad: Seguridad en main | Preparas una línea que servirá para provocar un conflicto. | 1. Comprueba que estás en main.<br>2. Edita `01_resumen.txt`.<br>3. Agrega `Prioridad del mes: Seguridad`.<br>4. Commit: `docs: agrega prioridad seguridad`. |
| 57 | Crear rama conflicto-a | Creas una copia para provocar un conflicto. | 1. Desde main, abre el selector de ramas.<br>2. Escribe `conflicto-a`.<br>3. Crea la rama. |
| 58 | Cambiar línea a Velocidad en copia | Modificas una línea en la rama secundaria. | 1. Cambia a `conflicto-a`.<br>2. Edita `01_resumen.txt`.<br>3. Cambia Seguridad por Velocidad.<br>4. Commit: `docs: cambia prioridad a velocidad`. |
| 59 | Cambiar línea a Estabilidad en main | Modificas la misma línea en main para provocar el choque. | 1. Cambia a main.<br>2. Edita `01_resumen.txt`.<br>3. Cambia Seguridad por Estabilidad.<br>4. Commit: `docs: cambia prioridad a estabilidad`. |
| 60 | Crear PR de conflicto-a → main | Intentas unir dos versiones que se contradicen. | 1. Pull requests > New pull request.<br>2. Base: `main`.<br>3. Compare: `conflicto-a`.<br>4. Crea el PR. |
| 61 | Ver aviso de conflicto | Reconoces cuándo GitHub no puede unir cambios automáticamente. | 1. Abre el PR.<br>2. Busca el aviso `This branch has conflicts that must be resolved`. |
| 62 | Clic en Resolve conflicts | Abres el editor para solucionar el conflicto. | 1. Dentro del PR.<br>2. Clic en Resolve conflicts.<br>3. Espera a que aparezca el editor. |
| 63 | Borrar marcas <<< === >>> | Eliges qué contenido debe permanecer después del conflicto. | 1. Localiza las marcas `<<<<<<<`, `=======` y `>>>>>>>`.<br>2. Elimina las tres líneas de marcas.<br>3. Deja únicamente `Prioridad del mes: Estabilidad y Velocidad`. |
| 64 | Mark as resolved > Commit | Confirmas que solucionaste el conflicto. | 1. Clic en Mark as resolved.<br>2. Clic en Commit merge.<br>3. Espera a que GitHub registre la resolución. |
| 65 | Fusionar PR y borrar conflicto-a | Finalizas la integración de los cambios. | 1. Regresa al PR.<br>2. Clic en Merge pull request.<br>3. Confirma la fusión.<br>4. Borra `conflicto-a`. |
| 66 | Crear rama conflicto-borrado | Preparas un conflicto de eliminación frente a modificación. | 1. Desde main, abre el selector de ramas.<br>2. Crea `conflicto-borrado`. |
| 67 | Borrar entorno.txt en la copia | Eliminas un archivo en una rama secundaria. | 1. Cambia a `conflicto-borrado`.<br>2. Abre `config/entorno.txt`.<br>3. Menú de tres puntos > Delete file.<br>4. Commit: `chore: elimina entorno en rama`. |
| 68 | Editar entorno.txt en main | Modificas el mismo archivo en la rama oficial. | 1. Cambia a main.<br>2. Abre `config/entorno.txt`.<br>3. Cambia mantenimiento por produccion-v2.<br>4. Commit: `chore: actualiza entorno a v2`. |
| 69 | Abrir PR y ver el conflicto | Observas el conflicto entre borrar y modificar un archivo. | 1. Pull requests > New pull request.<br>2. Base: `main`.<br>3. Compare: `conflicto-borrado`.<br>4. Crea el PR y observa el aviso de conflicto. |
| 70 | Cerrar PR y borrar rama | Descartas el conflicto sin modificar main. | 1. Abre el PR.<br>2. Clic en Close pull request.<br>3. Ve a Branches.<br>4. Elimina `conflicto-borrado`. |
| 71 | Crear Issue: Crear reporte de abril | Creas una tarea pendiente dentro del repositorio. | 1. Issues > New issue.<br>2. Título: `Crear reporte de abril`.<br>3. Descripción: `Falta el archivo logs/2026/abril.txt`.<br>4. Clic en Create.<br>5. Anota el número del Issue. |
| 72 | Crear Issue con etiqueta documentation | Clasificas una tarea mediante etiquetas. | 1. Crea un nuevo Issue.<br>2. Título: `Actualizar indice general`.<br>3. En Labels, selecciona `documentation`.<br>4. Clic en Create. |
| 73 | Crear etiqueta roja urgente | Creas una categoría personalizada de prioridad. | 1. Issues > Labels.<br>2. Clic en New label.<br>3. Nombre: `urgente`.<br>4. Selecciona un color rojo.<br>5. Clic en Create label. |
| 74 | Crear Issue con urgente y bug | Asignas varias etiquetas a una tarea. | 1. Crea un nuevo Issue.<br>2. Título: `Revisar fallo en enero`.<br>3. Asigna las etiquetas `urgente` y `bug`.<br>4. Crea el Issue. |
| 75 | Crear Milestone Cierre Q1 2026 | Creas una meta que agrupa varias tareas. | 1. Issues > Milestones.<br>2. Clic en New milestone.<br>3. Título: `Cierre Q1 2026`.<br>4. Clic en Create milestone. |
| 76 | Asignar los 3 Issues al Milestone | Agrupas las tareas para medir el avance. | 1. Abre cada uno de los 3 Issues.<br>2. Busca Milestone en la barra derecha.<br>3. Selecciona `Cierre Q1 2026`. |
| 77 | Crear logs/2026/abril.txt en main | Realizas el trabajo solicitado en el Issue. | 1. Ve a Code.<br>2. Comprueba que estás en main.<br>3. Crea `logs/2026/abril.txt`.<br>4. Contenido: `Dia 1: Inicio de abril`. |
| 78 | Escribir Closes #1 en el commit | Vinculas un commit con el cierre automático de un Issue. | 1. Al guardar el archivo, escribe el mensaje `feat: agrega abril, Closes #1`.<br>2. Sustituye #1 por el número real del Issue.<br>3. Confirma el commit. |
| 79 | Verificar Issue cerrado solo | Compruebas que GitHub cerró automáticamente la tarea. | 1. Ve a Issues.<br>2. Busca `Crear reporte de abril`.<br>3. Comprueba que aparece como Closed. |
| 80 | Crear rama fix/indice | Creas una rama para solucionar una tarea. | 1. Ve a Code.<br>2. Abre el selector de ramas.<br>3. Crea `fix/indice` desde main. |
| 81 | Agregar abril.txt en 00_indice.txt | Actualizas el índice en una rama paralela. | 1. Cambia a `fix/indice`.<br>2. Edita `00_indice.txt`.<br>3. Agrega `abril.txt` en la lista de registros.<br>4. Commit: `docs: agrega abril al indice`. |
| 82 | Abrir PR con Fixes #2 | Vinculas un Pull Request con un Issue. | 1. Crea un PR desde `fix/indice` hacia main.<br>2. En la descripción escribe `Fixes #2`.<br>3. Sustituye #2 por el número real del Issue.<br>4. Crea el PR. |
| 83 | Fusionar PR y comprobar #2 | Compruebas que la fusión cerró automáticamente el Issue. | 1. Fusiona el PR.<br>2. Elimina `fix/indice`.<br>3. Ve a Issues.<br>4. Comprueba que el Issue del índice está cerrado. |
| 84 | Comentar mencionando enero.txt | Documentas una revisión dentro de un Issue. | 1. Abre el Issue `Revisar fallo en enero`.<br>2. Escribe `Revisado en logs/2026/enero.txt, no hay error`.<br>3. Clic en Comment. |
| 85 | Cerrar Issue y ver Milestone al 100% | Finalizas las tareas y completas la meta. | 1. Abre el Issue de enero.<br>2. Clic en Close issue.<br>3. Ve a Issues > Milestones.<br>4. Comprueba que `Cierre Q1 2026` está al 100%. |
| 86 | Abrir Releases > New release | Comienzas a publicar una versión oficial. | 1. Ve a Code.<br>2. Busca Releases en la columna derecha.<br>3. Clic en Create a new release. |
| 87 | Crear tag v1.0.0 | Asignas un número de versión al proyecto. | 1. Clic en Choose a tag.<br>2. Escribe `v1.0.0`.<br>3. Selecciona Create new tag: v1.0.0 on publish. |
| 88 | Escribir título y descripción | Documentas las novedades de la versión. | 1. Release title: `Versión 1.0.0 - Cierre Q1`.<br>2. Description: `Incluye estructura docs, logs de enero a abril y ajustes base.` |
| 89 | Publish release | Publicas oficialmente la versión 1.0.0. | 1. Revisa el tag y la descripción.<br>2. Clic en Publish release. |
| 90 | Marcar tarea 2 [HECHO] en main | Realizas una mejora después de publicar la versión inicial. | 1. Regresa a Code en main.<br>2. Edita `docs/pendientes.txt`.<br>3. Cambia la tarea 2 a `[HECHO] 2. Validar archivo de configuracion`.<br>4. Commit: `docs: completa tarea 2`. |
| 91 | Crear Release v1.0.1 | Publicas una versión de parche para cambios pequeños. | 1. Ve a Releases.<br>2. Clic en Draft a new release.<br>3. Crea el tag `v1.0.1`.<br>4. Título: `Versión 1.0.1`. |
| 92 | Usar Generate release notes | Generas automáticamente las notas de publicación. | 1. En la descripción del Release.<br>2. Clic en Generate release notes.<br>3. Revisa el contenido generado.<br>4. Clic en Publish release. |
| 93 | Descargar el .zip de v1.0.0 | Descargas una versión anterior del proyecto. | 1. Abre Releases.<br>2. Entra en `v1.0.0`.<br>3. Despliega Assets.<br>4. Descarga Source code (zip). |
| 94 | Buscar palabra con / | Buscas texto dentro del repositorio. | 1. Presiona `/` o haz clic en la lupa.<br>2. Escribe `Estabilidad`.<br>3. Presiona Enter.<br>4. Comprueba que aparece en `01_resumen.txt`. |
| 95 | Presionar t y escribir feb | Utilizas un atajo para encontrar archivos rápidamente. | 1. En Code, presiona `t`.<br>2. Escribe `feb`.<br>3. Presiona Enter.<br>4. Abre `logs/2026/febrero.txt`. |
| 96 | Ver Insights > Network | Visualizas gráficamente las ramas y fusiones. | 1. Ve a Insights.<br>2. En el menú izquierdo, selecciona Network.<br>3. Explora los commits, ramas y fusiones. |
| 97 | Ver Insights > Pulse | Consultas las estadísticas de actividad del repositorio. | 1. Ve a Insights.<br>2. Selecciona Pulse.<br>3. Revisa PRs fusionados, Issues cerrados y commits realizados. |
| 98 | Activar Automatically delete head branches | Automatizas la eliminación de ramas fusionadas. | 1. Ve a Settings > General.<br>2. Busca Pull Requests.<br>3. Activa Automatically delete head branches. |
| 99 | Anotar fecha final en 01_resumen.txt | Dejas constancia de la finalización del laboratorio. | 1. Ve a Code en main.<br>2. Edita `01_resumen.txt`.<br>3. Agrega `Laboratorio de 100 ejercicios completado el [fecha de hoy]`.<br>4. Commit: `docs: cierra laboratorio de 100 ejercicios`. |
| 100 | Publicar versión final v2.0.0 | Publicas la versión mayor definitiva del proyecto. | 1. Ve a Releases.<br>2. Clic en Draft a new release.<br>3. Crea el tag `v2.0.0`.<br>4. Título: `Versión 2.0.0 - Laboratorio Completado`.<br>5. Publica el Release. |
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
