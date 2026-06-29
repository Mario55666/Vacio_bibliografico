# Radar del vacío bibliográfico · MPI-DUAE

Tablero interactivo de vigilancia bibliográfica para la tesis doctoral sobre el **Modelo Pedagógico Integrado DUA-Experiencial (MPI-DUAE)**. Mapea el corpus de literatura contra el objeto exacto de estudio para mostrar, con datos, dónde la evidencia es sólida y dónde quedan vacíos que justifican la investigación.

- **Doctorante:** Mg. Mario Quiroz Martínez · Universidad Tecnológica del Perú · 2026
- **Objeto de estudio:** efecto del MPI-DUAE sobre competencias creativas y sentido de pertenencia inclusiva en estudiantes de Diseño de 1.er semestre de un IESP público de Lima Metropolitana
- **Archivo principal:** `radar_mpi_duae.html` (single-file, sin dependencias locales)

---

## Cómo abrirlo

Es un archivo HTML autónomo. Basta con abrirlo en cualquier navegador moderno (doble clic). Carga las fuentes y la librería de gráficos (Chart.js) desde CDN, por lo que requiere conexión a internet la primera vez. No necesita servidor, instalación ni build.

---

## Qué contiene

El tablero está organizado en secciones numeradas:

| # | Sección | Qué muestra |
|---|---------|-------------|
| 00 | Introducción | Resumen del modelo, el problema y la lógica de lectura |
| 01 | Índices clave de vacío | IST, IA, IPD, ITG calculados sobre el corpus |
| 02 | Seis contextos · doble semáforo | Cobertura por dimensión temática vs objeto exacto |
| 03 | Densidad temporal | Barras por año + anclas fundacionales (<2015) |
| 04 | Distribución del corpus | Categorías y enfoques metodológicos |
| 05 | Matriz de vacíos | Categoría × Enfoque, marcada por rol (núcleo/contexto) |
| 06 | Intersección temática | Los cuatro ejes del MPI-DUAE y su intersección |
| 07 | Tabla dinámica | Corpus completo, ordenable y filtrable |
| 08 | Recomendaciones por vacío | Estrategias de búsqueda para los paneles en rojo/ámbar |
| 09 | Autores seminales | Pilares teóricos por variable de investigación |
| 10 | Planteamiento del problema | Síntoma → vacío → pregunta + objetivos e hipótesis |
| 11 | Justificación del vacío | Argumento de originalidad |
| 12 | Diseño cuantitativo | Arquitectura cuasi-experimental derivada del corpus |

Los filtros de categoría de la barra superior se aplican en tiempo real a todas las secciones.

---

## El corpus: 119 referencias depuradas

El tablero trabaja sobre **119 referencias** de núcleo temático, no sobre conteos mayores que circularon en versiones previas. Conviene entender por qué.

### Procedencia

La fuente es `Tesis_doctoral.xml` (export EndNote/Zotero, 649 registros). Ese archivo mezclaba tres líneas de literatura distintas:

1. GenAI en educación superior
2. Involucramiento parental y rendimiento académico
3. El corpus MPI-DUAE propiamente dicho

Tras un filtro estricto por los ejes constitutivos del objeto (DUA/UDL · aprendizaje experiencial-Kolb · creatividad medida · pertenencia/seguridad psicológica) y la exclusión de fuentes GenAI-céntricas y parentales, el corpus temático real quedó en **119 referencias**, incluidas **9 obras fundacionales** reincorporadas con su año real: Kolb 1984, IMI 1986, Torrance 1988, Goodenow 1993, Edmondson 1999, WEMWBS 2007.

### Distribución

**Por categoría:**

| Categoría | Referencias |
|-----------|-------------|
| Competencias Creativas | 65 |
| Equidad e Inclusión | 26 |
| Estilos de Aprendizaje | 17 |
| Bienestar Psicosocial | 6 |
| Motivación Intrínseca | 5 |

**Por rol en el modelo:** 89 núcleo (entran al modelo estadístico) · 30 contexto (marco teórico).

**Actualidad:** 95 de 119 referencias (80%) son de 2021 o posterior. Rango temporal: 1984–2026.

### Lectura crítica

La distribución no es decorativa: muestra los vacíos reales del proyecto.

- **Competencias Creativas** es el eje mejor cubierto (65 refs).
- **Bienestar Psicosocial (6)** y **Motivación Intrínseca (5)** son vacíos críticos. Esto respalda empíricamente la decisión de retirar motivación y bienestar del modelo estadístico y conservarlos solo como sustento teórico.
- La intersección simultánea de los cuatro ejes aplicada a un IESP de Lima es prácticamente nula: ese es el vacío que justifica el estudio.

---

## Los cuatro índices de vacío

| Índice | Qué mide | Estado |
|--------|----------|--------|
| **IST** · Saturación temática | % de categorías con cobertura mínima | Sólido (del corpus) |
| **IA** · Índice de actualidad | % de refs de los últimos 5 años | Sólido (del corpus) |
| **IPD** · Proximidad disciplinaria | Cercanía al objeto exacto, escala 0–3 | **Provisional (heurístico)** |
| **ITG** · Transferibilidad geográfica | Cercanía del país de la muestra a IESP-Lima | **Provisional (inferido)** |

### ⚠ Advertencia sobre IPD e ITG

Dos campos **no provienen de la fuente bibliográfica** y se derivaron de forma auxiliar. Deben leerse como provisionales hasta una codificación manual:

- **País (ITG):** se infiere de la afiliación y el abstract. Queda **no determinado en 69 de 119 referencias (58%)** porque el texto no menciona ubicación. Los conteos por país son aproximados.
- **IPD (proximidad 0–3):** es una **estimación heurística por palabras clave**, no la codificación manual definitiva. La distribución actual (IPD promedio ≈ 1.0; solo 4 refs alcanzan IPD ≥ 2) refleja que el corpus es transferible pero rara vez converge en el objeto exacto.

Estos dos índices requieren tu juicio experto para quedar firmes. La estructura del tablero ya está lista para recibir esa codificación.

---

## Diseño cuantitativo (resumen)

- **Tipo:** cuasi-experimental, dos grupos (GE/GC), medición pre-post. Sin aleatorización individual: las secciones-clase ya están formadas.
- **Modelo:** 3 variables (1 VI + 2 VD) para proteger la potencia estadística con n ≈ 150.
  - **VI:** aplicación del MPI-DUAE
  - **VD1:** competencias creativas (TTCT Figural)
  - **VD2:** pertenencia inclusiva (PSSM / PSBS)
  - **Covariable:** rendimiento previo
- Motivación (IMI) y bienestar (WEMWBS) se retiran del modelo y permanecen como sustento teórico.
- **Análisis:** ANCOVA (post controlando pre) · d de Cohen · fallback no paramétrico (Mann-Whitney / Wilcoxon). α = .05 · efecto esperado d ≥ 0.5 · potencia ≥ 0.80.

---

## Pendientes conocidos

Cuestiones de calidad de datos que aún requieren tu decisión:

- **3 referencias sin año** (incluida la fuente original de Kolb): no aparecen en la gráfica temporal ni en el cálculo de rango, pero sí en los conteos totales. Conviene asignarles su año real.
- **1 referencia retractada** (id en la tabla, título con prefijo "RETRACTED"): sigue contada en las 119. Se recomienda excluirla.
- **Codificación de país e IPD:** los 69 países "no determinados" y todos los valores de IPD esperan revisión manual.

---

## Aspectos técnicos

- **Tipografía:** Fredoka (títulos) + Plus Jakarta Sans (cuerpo) + DM Mono (etiquetas), vía Google Fonts.
- **Gráficos:** Chart.js vía CDN.
- **Datos:** array `REFS` embebido en el propio HTML; cada registro incluye `id`, `categoria`, `subcategoria`, `enfoque`, `anio`, `rol`, `ipd`, `pais`, `seminal`, `titulo`, `autores`, `revista`, `doi`.
- **Sin almacenamiento externo:** todo el estado vive en memoria durante la sesión.

Para modificar el corpus, edita el array `REFS` dentro de `radar_mpi_duae.html`. Los índices, gráficos y la matriz se recalculan solos al recargar.
