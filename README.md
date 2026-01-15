# Análisis y Limpieza de Datos - Notebooks Explicativos

Este repositorio contiene notebooks de Jupyter que documentan paso a paso diversos procesos de análisis y limpieza de datos aplicados a archivos Excel de beneficiarios.

---

## 📓 Notebooks Disponibles

### 1. `duplicado_inco.ipynb`
**Propósito:** Identificar duplicados por ID y detectar inconsistencias en datos.

- Carga un archivo Excel y busca registros con el mismo "N. Identificación".
- Compara columnas clave (nombre, fecha de nacimiento, sexo, nacionalidad, etc.).
- Normaliza texto (minúsculas, espacios) para evitar falsos positivos.
- Genera un archivo `duplicidad_inconsistencia.xlsx` con los registros que tienen datos discrepantes.

---

### 2. `duplicidad_inversa.ipynb`
**Propósito:** Encontrar posibles duplicados de personas con diferentes IDs.

- **Duplicados Exactos:** Mismo nombre completo pero diferente número de identificación.
- **Duplicados Aproximados:** Nombres muy similares (≥80% de similitud) usando fuzzy matching.
- Utiliza técnica de **bloqueo** para optimizar comparaciones (agrupa por prefijo y longitud).
- Genera `Duplicados_Exactos.xlsx` y `Duplicados_Aproximados.xlsx`.

---

### 3. `gors.ipynb`
**Propósito:** Generar reportes de indicadores agrupados.

- Detecta automáticamente columnas por posición (Oficina, Sexo, FLR, Fecha, Status).
- Filtra registros por rango de fechas (configurable).
- Agrupa indicadores por Oficina, Sexo y Status.
- Separa resultados según "FLR Emergencia" (SI/NO).
- Genera `reporte_flr_si.xlsx` y `reporte_flr_no.xlsx`.

---

### 4. `l.duplicados.ipynb`
**Propósito:** Separar registros duplicados de únicos.

- Identifica duplicados basándose en dos columnas: "N. Identificación" + "Bien / Servicio".
- Divide el dataset en dos archivos:
  - `archivo_sin_duplicidad.xlsx` (registros únicos)
  - `archivo_con_duplicidad.xlsx` (registros duplicados)

---

### 5. `muestra_simple.ipynb`
**Propósito:** Calcular y extraer una muestra aleatoria representativa.

- Aplica filtros secuenciales:
  1. Códigos de servicio específicos (E18, S39, P33)
  2. Registros con teléfono o celular
  3. Rango de fechas (Julio-Agosto 2025)
- Calcula tamaño de muestra usando **fórmula de Cochran** (95% confianza, 5% error).
- Selecciona registros aleatoriamente con semilla reproducible.
- Genera `registros_encuestar.xlsx` y `muestra_aleatoria.xlsx`.

---

## ⚙️ Requisitos

- Python 3.x
- Librerías: `pandas`, `openpyxl`, `fuzzywuzzy` (para `duplicidad_inversa`)

## 📂 Archivo de Entrada

Todos los notebooks esperan un archivo **`ECHO2504.xlsx`** con una hoja llamada **"Base de Datos"** en el mismo directorio.
