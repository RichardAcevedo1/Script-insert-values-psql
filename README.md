# 📚 Students Database Import Script

Script en **Bash** para poblar una base de datos PostgreSQL (`students`)
a partir de archivos CSV (`courses.csv` y `students.csv`).

Este script automatiza la inserción de: - Carreras (`majors`) - Cursos
(`courses`) - Relación entre carreras y cursos (`majors_courses`) -
Estudiantes (`students`)

------------------------------------------------------------------------

## 🚀 Características

-   Limpia las tablas antes de insertar datos (`TRUNCATE`)
-   Evita duplicados comprobando si ya existen registros
-   Inserta relaciones entre carreras y cursos automáticamente
-   Maneja casos donde el estudiante no tiene carrera (NULL)

------------------------------------------------------------------------

## 🧱 Requisitos

Antes de usar el script necesitas:

-   PostgreSQL instalado
-   Base de datos llamada `students`
-   Usuario `freecodecamp` con acceso a la base de datos
-   Tablas creadas:
    -   `students`
    -   `majors`
    -   `courses`
    -   `majors_courses`
-   Archivos CSV:
    -   `courses.csv`
    -   `students.csv`

------------------------------------------------------------------------

## 📂 Estructura esperada de los CSV

### `courses.csv`

    major,course
    Computer Science,Algorithms
    Computer Science,Data Structures
    Mathematics,Calculus

### `students.csv`

    first_name,last_name,major,gpa
    John,Doe,Computer Science,3.5
    Jane,Smith,Mathematics,3.8
    Mike,Brown,,2.9

------------------------------------------------------------------------

## ⚙️ Uso

1.  Dale permisos de ejecución al script:

```{=html}
<!-- -->
```
    chmod +x insert_data.sh

2.  Ejecuta el script:

```{=html}
<!-- -->
```
    ./insert_data.sh

------------------------------------------------------------------------

## 🧠 Cómo funciona

1.  **Limpieza inicial**
    -   Vacía las tablas para evitar conflictos de datos
2.  **Carga de cursos**
    -   Inserta carreras si no existen
    -   Inserta cursos si no existen
    -   Relaciona carreras con cursos
3.  **Carga de estudiantes**
    -   Busca el `major_id`
    -   Si no existe, asigna `NULL`
    -   Inserta el estudiante con su GPA

------------------------------------------------------------------------

## ⚠️ Notas importantes

-   El script **no previene SQL injection**, ya que inserta valores
    directamente desde CSV.
-   Asegúrate de que los CSV estén bien formateados (sin comillas extra
    o caracteres especiales).
-   Si ejecutas el script varias veces, los datos se reiniciarán por el
    `TRUNCATE`.

------------------------------------------------------------------------

## 🛠 Posibles mejoras

-   Validación de datos antes de insertar
-   Uso de transacciones (`BEGIN / COMMIT`)
-   Manejo de errores más robusto
-   Soporte para otros delimitadores (ej. `;`)
-   Sanitización de inputs

------------------------------------------------------------------------

## 📄 Licencia

Uso libre para fines educativos y personales.
