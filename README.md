# Homicidios dolosos y pandemia — Análisis en Python

Análisis de la evolución de los homicidios dolosos en Argentina entre 2017 y 2022, con foco en su relación con las medidas de aislamiento y distanciamiento adoptadas durante la pandemia de COVID-19. Incluye análisis descriptivo (por provincia, sexo, tipo de lugar y relación entre víctima e inculpado) y proyecciones mediante regresión lineal.

## Hipótesis

Explorar si existe una asociación entre los períodos de restricción a la circulación (ASPO/DISPO) y el número de homicidios dolosos, y caracterizar esa asociación por región y género.

## Metodología

Limpieza y unión de datasets con pandas, visualización con matplotlib y seaborn, y modelos de regresión lineal (scikit-learn) para proyectar tendencias por provincia y por sexo.

## Principal hallazgo y su límite

Los períodos de restricciones más estrictas coincidieron con aumentos en los homicidios, y la flexibilización con descensos — un patrón consistente con la hipótesis, pero no una prueba causal: con los datos disponibles no se pueden descartar otros factores que variaron en el mismo período (actividad económica, actividad policial, registro de casos). El notebook también señala una limitación metodológica propia de las proyecciones por regresión lineal: se ajustaron sobre apenas seis observaciones anuales, un período que incluye el propio shock que el trabajo busca explicar.

## Fuente de datos

Los datos no se incluyen en este repositorio. Provienen del **Sistema de Alerta Temprana (SAT)**, producido por la Dirección Nacional de Estadística Criminal, Ministerio de Seguridad de la Nación:

- [Estadísticas criminales de la República Argentina](https://www.argentina.gob.ar/seguridad/estadisticascriminales)

## Sobre este proyecto

Es la segunda iteración de esta pregunta de investigación. La primera versión, hecha en Power BI/Excel durante el curso de Data Analysis, está en [homicidios-dashboard-powerbi](https://github.com/efgarciacabrera/homicidios-dashboard-powerbi) — ahí el tratamiento causal es más laxo; en esta versión se incorporó un marco explícito de correlación vs. causalidad.
