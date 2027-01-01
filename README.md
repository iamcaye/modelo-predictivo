# Predicción del consumo eléctrico de un UAV

Estimación de la potencia eléctrica media por segundo de un dron DJI Matrice 100 durante el vuelo, a partir de telemetría de movimiento y condiciones operativas. Proyecto de la asignatura de Inteligencia Artificial de la Universidad Europea.

La tensión y la corriente solo se usan para calcular la variable objetivo, nunca como entradas del modelo. Se trata de una estimación contemporánea, no de un pronóstico de autonomía.

## Resultados

Métricas sobre 37 vuelos de prueba, no utilizados durante el entrenamiento:

| Modelo | MAE (W) | RMSE (W) | R² |
|---|---:|---:|---:|
| Media (referencia) | 185,25 | 233,49 | -0,010 |
| Regresión lineal | 139,07 | 166,53 | 0,486 |
| Random Forest | 21,11 | 35,78 | 0,976 |
| **MLP (elegido)** | **22,04** | **34,08** | **0,978** |

La MLP se eligió por su RMSE en validación, antes de evaluar la prueba, y reduce el RMSE un 85,4 % respecto a la referencia. Las variables más influyentes fueron la velocidad vertical, la velocidad angular y la altura relativa.

## Instalación y uso

Con [uv](https://docs.astral.sh/uv/):

```bash
git clone https://github.com/iamcaye/modelo-predictivo.git
cd modelo-predictivo
uv sync
uv run jupyter lab Prediccion_consumo_UAV.ipynb
```

Con `pip` (Python 3.12 o superior):

```bash
python -m venv .venv
source .venv/bin/activate  # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab Prediccion_consumo_UAV.ipynb
```

La primera ejecución descarga `flights.csv` (unos 107 MB) y comprueba su integridad mediante SHA-256. El notebook guarda las figuras como archivos PNG en la carpeta del proyecto.

## Metodología

1. **Calidad de los datos:** revisión de nulos, duplicados, infinitos, rangos y consistencia temporal.
2. **Preparación:** selección de la ruta R1 con parámetros nominales y agregación en intervalos de un segundo (33 996 intervalos de 181 vuelos).
3. **Partición por vuelo:** 115 vuelos de entrenamiento, 29 de validación y 37 de prueba, sin vuelos compartidos entre conjuntos.
4. **Modelado:** comparación de los cuatro modelos y selección por RMSE en validación.
5. **Interpretación:** importancia por permutación y agrupación exploratoria de vuelos con K-Means (k=8, elegido entre 2 y 10 por silhouette y contrastado con inercia, Calinski-Harabasz y Davies-Bouldin).

## Limitaciones

- Los datos corresponden a un único modelo de dron y una sola ruta, por lo que los resultados no son generalizables a otras plataformas.
- Vuelos de un mismo día pueden aparecer en distintas particiones.
- La agregación por segundo suaviza los picos de potencia.
- Los grupos de K-Means están poco separados (silhouette de 0,254) y son solo exploratorios.

## Datos

Rodrigues et al. (2021), *Scientific Data*, 8, 155: [artículo](https://doi.org/10.1038/s41597-021-00930-x) · [conjunto de datos original](https://doi.org/10.1184/R1/12683453).

El notebook usa una copia concatenada de los CSV, alojada en un [repositorio espejo](https://github.com/BrunoRichard98/Prediction_UAV_Energy_Consumption).
