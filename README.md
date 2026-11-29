# Web-scraping--DataBase | ETL de catálogo de libros

Proyecto académico de extracción, transformación y carga (ETL) de un catálogo de libros mediante Python y Jupyter Notebook. Extrae información de Books to Scrape, limpia los datos con Pandas, incorpora metadatos candidatos de Google Books y los almacena en SQLite.

## Arquitectura

```mermaid
flowchart TD
    A[Books to Scrape] --> B[Requests y BeautifulSoup]
    B --> C[Pandas: limpieza]
    C --> D[Enriquecimiento de autores]
    E[Google Books API] --> D
    F[Respaldo JSON] --> D
    D --> G[(SQLite)]
    G --> H[Consultas SQL e indices]
```

## Funcionalidades

- Recorrido de categorías y páginas del catálogo.
- Extracción de títulos, precios en libras, disponibilidad y valoración.
- Conversión de precios y ratings a valores numéricos.
- Reutilización del respaldo JSON y consulta opcional a Google Books para autores faltantes.
- Carga transaccional de cuatro tablas relacionadas.
- Ocho consultas SQL, incluyendo JOIN, GROUP BY, HAVING, subconsultas y RANK.
- Comparación orientativa de tiempos de consulta antes y después de crear un índice.

## Tecnologías

| Tecnología | Responsabilidad |
| --- | --- |
| Python 3.12 | Lógica del pipeline |
| Requests | Peticiones HTTP con timeout |
| BeautifulSoup | Extracción de HTML |
| Pandas | Limpieza y análisis tabular |
| Google Books API | Enriquecimiento opcional |
| SQLite3 | Persistencia relacional |
| Jupyter Notebook | Ejecución por etapas |

## Modelo relacional

```mermaid
erDiagram
    CATEGORIAS ||--o{ LIBROS : clasifica
    LIBROS ||--o{ LIBRO_AUTOR : tiene
    AUTORES ||--o{ LIBRO_AUTOR : participa
```

- Categorias: identificador y nombre único.
- Libros: identificador, título, precio, disponibilidad, rating y categoría.
- Autores: identificador y nombre único.
- Libro_autor: relación muchos a muchos, con clave primaria compuesta.

La conexión activa las claves foráneas. Los registros sin autor disponible quedan sin relación en la tabla intermedia.

## Estructura

- basededatos.ipynb: pipeline completo y consultas.
- autores_por_libro.json: respaldo histórico de candidatos de autor por título.
- libros.db: base SQLite incluida como ejemplo.
- requirements.txt: dependencias.
- README.md: documentación.

## Instalación y ejecución

```bash
git clone https://github.com/victornuneez/Web-scraping--DataBase.git
cd Web-scraping--DataBase
python -m venv .venv
```

Activar con `.\.venv\Scripts\Activate.ps1` en PowerShell o `source .venv/bin/activate` en Linux/macOS.

```bash
python -m pip install -r requirements.txt
```

Opcionalmente, configurar una clave propia de Google Books antes de iniciar Jupyter:

PowerShell:

```powershell
$env:GOOGLE_BOOKS_API_KEY = "tu-clave"
```

Linux/macOS:

```bash
export GOOGLE_BOOKS_API_KEY="tu-clave"
```

No reutilizar la clave histórica publicada ni subir claves al repositorio. Sin clave se reutilizan los candidatos del JSON local y se dejan sin autor los títulos faltantes.

```bash
python -m jupyter notebook basededatos.ipynb
```

Ejecutar las celdas en orden desde la raíz del repositorio. La extracción necesita acceso a Internet. Las consultas de Google Books requieren una clave válida cuando se configura; los fallos HTTP detienen el enriquecimiento para no confundirlos con resultados válidos.

**Importante:** la carga reemplaza el contenido de las cuatro tablas del catálogo en una transacción. Conservá una copia de libros.db y del JSON si necesitás preservar los resultados anteriores. No es un historial acumulativo.

## Consultas y resultados

El notebook incluye consultas de libros por precio y valoración, relaciones con categorías y autores, promedios, ranking por categoría, comparación con el promedio y frecuencia de autores. Los resultados pueden explorarse también con DB Browser for SQLite.

## Alcance y limitaciones

El catálogo de Books to Scrape es un sitio de práctica. Los metadatos de autor son candidatos, no identidades verificadas: la búsqueda por título puede confundir ediciones u obras homónimas. El respaldo histórico puede contener títulos con codificación anterior o coincidencias imprecisas. La cantidad extraída depende de la fuente y no se garantiza una cifra fija. La medición de índices es orientativa. No se implementa exportación CSV ni se requiere SQLAlchemy.

## Autor

Victor Nuñez
