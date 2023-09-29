# 📝 Convenciones y adopciones

## Siglas

- PR: Pull Request

## Idioma

- T**odo en el código, incluyendo clases, variables, constantes en inglés**
- Readme y notebooks **español**

Inglés para:

- Commits
- DocStrings
- Branches
- Código
- Pull Requests
- Comentarios

## Herramienta de seguimiento de proyecto

**GitHub** proyect para seguimiento del proyecto

**Notion** para compartir infromación

## Convención de escritura de commits y branches

- **Commits** con formato conventional commit
- **No alterar** el mensaje de commit de los merge, dejar el que se genera automáticamente
- Branches informar sobre qué sección se trabaja y qué tipo de branch es: “feat/user_creation”
- **Main branch debe ser estable**. Para mergear hacia master/main hay que estar suficientemente confiado de que va a andar todo y no va a haber regresiones (romperse cosas que ya andaban)

### Estructura

```
<tipo>: <descripción>
<BLANK LINE>
[cuerpo opcional]
<BLANK LINE>
[nota(s) al pie opcional(es)]

Ejemplo: 

"refactor: Modified addUsers() for testing performance

In users.py lines 23 - 30 were changed

Resolve: #11"
```

- En **<tipo>** se puede poner:
    - **fix**: corrige un error en la base del código
    - **feat**: introduce una nueva funcionalidad en la base del código
    - **style:** cambios que no afectan al significado del código (espacios en blanco, formato, falta de punto y coma, etc.)
    - **refactor:** refactorizacion del código en producción.
    - **docs**: solo cambio la documentación
- En **<descripción>**:
    - no debe contener mas de 50 caracteres
    - debe iniciar con una letra mayúscula
    - no terminar con un punto
    - hay que ser objetivos y muy importante
- En **[cuerpo opcional]**:
    - es opcional
    - se usan en caso de que el commit requiera una explicación y contexto
- En **[nota(s) al pie opcional(es)]**:
    - es opcional
    - es usado para el seguimiento de los IDs con incidencias. Por ejemplo: resuelve: #5 (issue número 5)
- En **funciones**:
    - Escribir con doble paréntesis al final: ()

## Convención de escritura de pull requests

- Un PR debe comunicar en qué consiste el cambio y por qué es necesario.
    - **Título**: poner "**WIP:** " si se hace el PR antes que este listo para revisión. Sino tiene que ser claro sobre qué esta cambiando
    - **Descripción**: debe indicar el por qué y el cómo del cambio y qué se cambió o agregó.
    - **Revisor**: etiquetar a la persona revisora
    - **Commits**: ayudan al revisor a entender los cambios
- Revisores:
    - Tener en cuenta el contexto indicado por el autor.
    - Proporcione comentarios constructivos.
    - Recuerda comentar las cosas buenas.
- Autores:
    - Aplique los cambios debidos a los comentarios de los revisores como commits adicionales, y subir una vez que el PR esté listo para fusionar.

## Convención para el código

### Estructura de carpetas

**proyect_name/** carpeta raíz del proyecto

README.md

- **src/** para imágenes
- **notebooks/** para guardar las notebooks
- **data/** para guardar datos
- **models/** para guardar pesos o archivos relacionados al modelo ML
- **utils/** contiene archivo [utils.py](http://utils.py) con funciones de ayuda
- **graphs/** contiene gráficos utilizados en el EDA

### Nombrado

- **Variables y funciones**: camelCase
- **Constantes**: FILE_PATH
- **Clases**: UnaClase

⚠️ *Usar el nombre justo implica que el nombre de la variable permita entender específicamente qué contiene dicha variable a cualquiera que esté mínimamente familiarizado con el código del proyecto*

### Docstring

```
'''
Guarda la calificación asociada a un texto en la base de datos.

Parameters:
texto (str): El texto al que se le asignará la calificación.
calificacion (int): La calificación a asignar al texto.

Returns:
None
'''
```

### Comentarios

- El código tiene que poder entenderse lo máximo posible sin comentarios
- Si todavía vemos beneficioso dejar un comentario, que sea claro y directo y esté bien cerca de lo que aclara.

## Code review

- Avisar al **reviewer** cuando un PR está listo para revisar.
- Si el PR se crea antes de estar listo poner al principio del título "**WIP:** ", y sacarlo cuando el PR se considere feature-complete, testeado y estable.
- Hacer **refactors** y **clean-ups** antes de considerar un PR como listo.
    - *Refactors* significa reestructurar el código fuente, alterando la estructura interna sin cambiar su comportamiento externo.
    - *Clean-ups* significa limpiar de códigos comentados que no se usan, acomodar, etc.
- Una vez que está aprobado, se recomienda que el **autor del PR sea quien lo mergee**.

⚠️ *El code review no supone entender hasta el último detalle cada línea de código ajena pero, sí incentiva a que tengamos una visión global del proyecto; queremos tener una idea clara de las partes que lo componen y cómo se relacionan.*

## Workflow en Github

1. **Fork** el repo del proyecto.
2. **Clonar** el repo forkeado.
3. **Ubicar** la rama correspondiente al **Issue** en el que se está trabajando.
4. Trabajar en local y commitiar cambios. Una vez llegada a la versión final de lo que estés trabajando **pushear** los cambios al repo forkeado.
5. Hacer un **PR** a la rama **Development** solicitando a un revisor la revisión.
6. Con la aprobación de tu revisor se puede **mergear.**
7. En cada **Daily**, si se considera posible **mergear** a la **Main**, se mergea.

## Roles

| Nombre | Me Gusta 😄 | No me Gusta 😒 |
| --- | --- | --- |
| Carla | Machine Learning, 
deploy del modelo,
documentar,
organizar | KPI
Dashboard
Video |
| Jerson | Machine Learning, BI, Data Analytics, KPI’s |  |
| René | Desarrollo Web  y Deploy
Data Engineer
ML
Video
 | KPIs
Dashboard
Storytelling (si me gusta pero no le se ) |
| Jeremías | Data Analytics
KPIs
Dashboard |  |
| David | BI - Data Analytics / ML
Video | No se jaja |
|  |  |  |