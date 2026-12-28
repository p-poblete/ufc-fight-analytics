# UFC Fight Analytics

Paneles en Streamlit y un cuaderno de análisis exploratorio para estudiar peleadores y peleas de la UFC: estilos, formas de finalización, duración y cuotas de apuestas. Pensado para quien quiera explorar esos datos (equipos técnicos, aficionados, analistas).

El comparador de peleadores continúa como proyecto aparte en [ufc-fighter-compare](https://github.com/p-poblete/ufc-fighter-compare).

## Qué preguntas explora

- ¿Se relacionan las cuotas (favorito frente a no favorito) con la victoria?
- ¿Cómo se relaciona el arquetipo de un peleador (striker, grappler, balanceado) con la duración y la forma de finalización de sus peleas?
- ¿Qué atributos distinguen a unos peleadores de otros?

El planteamiento y las hipótesis están en [docs/ANALYSIS_DESIGN.md](docs/ANALYSIS_DESIGN.md) y [docs/PROJECT_CHARTER.md](docs/PROJECT_CHARTER.md). El proyecto muestra gráficos; todavía no publica conclusiones ni pruebas estadísticas sobre esas hipótesis.

## Funciones principales

**`src/app.py`** (panel de comparación)

- Selección de dos peleadores por género y división.
- Radar de métricas de combate, récord, finalizaciones y derrotas, historial de peleas.
- Métricas frente a duración de la pelea y distribución de tiempos.
- Retorno simulado apostando un importe fijo en cada pelea del peleador (cuota general, decisión, sumisión o KO/TKO).
- Duración y finalización por división, correlación de Pearson con las cuotas y PCA. Estas vistas aparecen después de elegir a los dos peleadores.

**`src/d_pca.py`** (panel de arquetipos)

- Proyecciones PCA, t-SNE y, opcionalmente, UMAP de los peleadores.
- K-Means sobre la proyección elegida, con K entre 2 y 6.
- Filtro por división, búsqueda de un peleador y comparación de los seleccionados en el mapa.

**`src/d_pca_web.py`** es una variante del anterior, con una carga de datos más simple (no reordena las peleas por fecha ni reconstruye el récord).

**`src/ufc_eda.ipynb`** es el cuaderno de exploración: revisión de datos, arquetipos, duración, tasa de victorias, finalizaciones, peleas por título y prototipos de los gráficos.

## Datos

[Ultimate UFC Dataset](https://www.kaggle.com/datasets/mdabbert/ultimate-ufc-dataset), de `mdabbert`, con licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Según su descripción, combina ufcstats.com, bestfightodds.com y rankings publicados en Kaggle.

Se descarga con `kagglehub` al arrancar; los datos no están en este repositorio. La versión descargada el 28/12/2026 tenía 7177 peleas, del 21/03/2010 al 28/03/2026. La descarga funcionó sin credenciales de Kaggle.

## Métodos

- Arquetipos por umbrales en la app y el cuaderno: *Striker* si conecta más de 4 golpes significativos por minuto; si no, *Grappler* si promedia más de 2 derribos; el resto, *Balanceado*.
- Arquetipos por agrupamiento en `d_pca.py`: variables estandarizadas, reducción a dos dimensiones y K-Means.
- Cuotas en formato americano; el retorno es la ganancia o pérdida de la apuesta simulada.

## Tecnologías

Python, Streamlit, pandas, NumPy, Plotly, scikit-learn, Matplotlib y kagglehub.

## Requisitos e instalación

Python 3 (probado con 3.12) y conexión a internet.

```bash
git clone https://github.com/p-poblete/ufc-fight-analytics.git
cd ufc-fight-analytics
python3 -m venv .venv
source .venv/bin/activate
pip install -r src/requirements.txt
```

Los paneles se ejecutan **desde `src/`**, porque `app.py` busca la imagen `perfil_vacio.png` en la carpeta actual:

```bash
cd src
streamlit run app.py      # comparación
streamlit run d_pca.py    # arquetipos
```

Opcional:

```bash
pip install umap-learn    # activa la proyección UMAP
pip install jupyter       # para abrir el cuaderno
jupyter notebook ufc_eda.ipynb
```

## Tests

No hay tests automatizados.

## Estructura

```text
src/
  app.py             panel de comparación
  d_pca.py           panel de arquetipos
  d_pca_web.py       variante del panel de arquetipos
  ufc_eda.ipynb      análisis exploratorio
  requirements.txt   dependencias
docs/                charter, diseño del análisis y evaluación
```

## Limitaciones

- En `app.py`, elegir en la pestaña de retorno un mercado distinto de «Odds Generales» produce un error (`KeyError`) en la pestaña de correlación e impide ver el PCA de abajo.
- El cuaderno no se ejecuta completo: fallan tres celdas (falta importar `mticker` y dos celdas de prototipos dependen de código que no está en el cuaderno).
- El retorno simulado no descuenta el margen de la casa ni informa intervalos de confianza o tamaño de muestra.
- Los umbrales de los arquetipos son fijos y no están justificados; los clústeres de K-Means no están validados (por ejemplo, con silueta).
- No se ha verificado que las métricas promedio del dataset excluyan información posterior a cada pelea.
- El PCA y la correlación de `app.py` usan solo las columnas de la esquina roja.
- La carga y limpieza de datos está duplicada entre los paneles.

Más detalle en la [evaluación del 16/11/2026](docs/evaluacion-2026-11-16.md).

## Autoría y licencia

Piero Poblete. Código bajo [licencia MIT](LICENSE). El dataset tiene su propia licencia (CC BY 4.0).
