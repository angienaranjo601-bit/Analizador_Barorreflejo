# Analizador Barorreflejo

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24700805.svg)](https://doi.org/10.5281/zenodo.24700805)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Regresión amplitud de pulso → intervalo RR normalizada por la mediana, por fase respiratoria y con desplazamientos de latido.**

El Analizador Barorreflejo es una aplicación web de código abierto, en un único archivo HTML, que cuantifica el acople entre la amplitud de la onda de pulso y el intervalo RR siguiente como índice de la respuesta barorrefleja. Calcula la regresión latido a latido en la respiración completa, en la inspiración y en la espiración, con desplazamientos de 0 a 5 latidos, y resume la distribución de los puntos en cuatro cuadrantes. Incluye además un modo para registros de monitoreo ambulatorio de presión arterial (MAPA), en el que la presión es la variable X y la frecuencia cardíaca, o el RR, la variable Y.

Funciona sin conexión a internet: las librerías que usa están incluidas en el archivo.

Fue desarrollado en el marco de la tesis doctoral *Sincronización y Acoplamiento Cardiovascular-Respiratorio: Análisis Multimodal de la Regulación Autonómica* (Doctorado en Ciencias Biomédicas, Universidad Industrial de Santander).

> **English summary.** Analizador Barorreflejo is an open-source, single-file, offline web application that quantifies the beat-to-beat coupling between pulse-wave amplitude and the subsequent RR interval as a baroreflex index. Both variables are normalised to their median, and an ordinary least-squares regression is computed for the whole breath, inspiration and expiration at beat lags 0–5, with slope, intercept, r, R², 95 % CI, t-test and quadrant counts. An ambulatory blood-pressure (ABPM) mode regresses heart rate (or RR) on systolic, diastolic, mean and pulse pressure. Results are exported to a formatted Excel workbook. The interface is in Spanish.

---

## Método

Para cada par latido–onda se normalizan las dos variables respecto de su mediana:

- **X:** T = (Amp − mediana Amp) / mediana Amp
- **Y:** U = (RR − mediana RR) / mediana RR

La mediana de referencia puede ser la del **registro completo** (hoja *Todo*) o la de **cada hoja por separado**. Sobre los pares (T, U) se ajusta una regresión lineal por mínimos cuadrados y se informan la pendiente *b*, el intercepto *a*, *r*, *R²*, los errores estándar, el IC 95 % de *b* y de *a*, el estadístico *t* con su valor *p* bilateral (distribución *t*, *n* − 2 gl), *F* y la interpretación del signo de la pendiente. Se requieren al menos 3 pares.

**Desplazamientos.** En n+0 la onda *n* se empareja con el RR previo del latido *n*; en n+*k* (k = 1…5), la amplitud de la onda *n* se empareja con el RR *k* latidos después.

**Cuadrantes.** C1: T > 0, U > 0; C2: T > 0, U < 0; C3: T < 0, U < 0; C4: T < 0, U > 0. Los puntos que caen sobre los ejes no se asignan a ningún cuadrante.

**Pausa respiratoria.** Los latidos de la pausa pueden incluirse o excluirse de la respiración completa.

## Archivos de entrada

**Pulso (un libro de Excel por sujeto o por respiración).** Hojas *Todo* (o *Completo*), *Inspiración* y *Espiración*. Cada hoja contiene:

- un bloque base con los latidos del ECG (`N_Latido`, `RR_previo_ms`) y las ondas de pulso (`N_Onda`, `Amplitud_cruda`, `Fase_Respiratoria`), como los exporta EVOCADO INTEGRAL;
- bloques titulados `n+1` … `n+5` con `Amplitud_cruda`, `RR_previo_ms` y `Fase_Respiratoria_Pulso`.

El identificador del sujeto se toma del nombre del archivo (lo que precede a `_Pulso`, `_datos` o `_MAPA`). Los archivos de varias respiraciones de un mismo registro deben terminar en `.1`, `.2`, `.3`… (por ejemplo R1.1, R1.2) para que se calcule su variabilidad.

**MAPA.** Una hoja con la frecuencia cardíaca (FC) y al menos una presión: sistólica (SYS), diastólica (DIA), media (MAP) o de pulso (PP). La variable Y puede ser la FC (lpm) o el RR = 60 000 / FC (ms).

## Uso

1. Abra `Analizador_Barorreflejo.html` en un navegador actual (Chrome, Edge, Firefox o Safari). No requiere instalación ni internet.
2. Arrastre los archivos de los sujetos a la zona de carga.
3. Elija la mediana de referencia y si incluye la pausa respiratoria.
4. En la matriz de pendientes (fase × desplazamiento), haga clic en una celda para ver la dispersión y la regresión.
5. **Exportar Excel**: elija los desplazamientos y si incluye la hoja de gráficas.

## Salidas

| Modo | Hojas del Excel |
|---|---|
| Pulso | `RESUMEN`, `REG_INSPIRACION`, `REG_ESPIRACION`, `REG_COMPLETA`, `VARIABILIDAD` (pendientes entre respiraciones de un mismo registro: media, DE, EE, CV, mediana, rango, signos y significación), `NORM_MAX` (pares normalizados por el máximo global de cada desplazamiento) y `GRAFICAS` |
| MAPA | `RESUMEN`, `REG_SYS`, `REG_DIA`, `REG_MAP`, `REG_PP`, `NORM_MAX` y `GRAFICAS` |

---

## Cómo citar

> Naranjo-Garcia, A. S., & Conde-Cotes, C. A. (2026). *Analizador Barorreflejo: regresión amplitud de pulso–RR normalizada por la mediana* (Versión 1.0) [Software]. Universidad Industrial de Santander. https://doi.org/10.5281/zenodo.24700805

```bibtex
@software{naranjo_garcia_2026_analizador_barorreflejo,
  author    = {Naranjo-Garcia, Angie Sidney and Conde-Cotes, Carlos Arturo},
  title     = {{Analizador Barorreflejo: regresión amplitud de pulso–RR normalizada por la mediana}},
  year      = {2026},
  version   = {1.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24700805},
  url       = {https://doi.org/10.5281/zenodo.24700805}
}
```

## Autores

- **Angie Sidney Naranjo García**, Enf., MSc, PhD (c) — Universidad Industrial de Santander — [ORCID 0000-0002-1737-2148](https://orcid.org/0000-0002-1737-2148)
- **Carlos Arturo Conde Cotes**, MD, PhD — Universidad Industrial de Santander — [ORCID 0000-0002-1024-8953](https://orcid.org/0000-0002-1024-8953)

Grupo de Investigación en Neurociencias y Comportamiento UIS–UPB, Bucaramanga, Colombia.

## Software relacionado

- **EVOCADO INTEGRAL** — genera las tablas de latidos y ondas de pulso que usa este analizador. https://doi.org/10.5281/zenodo.24699957
- **Latencias en respiraciones aisladas** — https://doi.org/10.5281/zenodo.24700788
- **RespiRA** — https://doi.org/10.5281/zenodo.23535479

## Licencia

Copyright © 2026 Angie Sidney Naranjo García y Carlos Arturo Conde Cotes. Distribuido bajo la licencia **MIT** (ver [`LICENSE`](LICENSE)). Incluye SheetJS (Apache-2.0) y ExcelJS (MIT); ver [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md). Es una herramienta de investigación y no está destinada al diagnóstico clínico.
