# Optimizador de comidas semanales con Algoritmo Genético

Proyecto de **ICC390 · Cómputo Evolutivo**.

Un algoritmo genético con **codificación binaria** que arma un menú semanal de 21 espacios (7 días × desayuno, comida y cena) para **minimizar el costo total**, cumpliendo objetivos nutricionales diarios y manteniendo variedad. El notebook también incluye dos líneas base (azar y voraz) y un método exacto (programación entera) para comparar.

Autores (según la propuesta del proyecto): José Alanis y Román Meza.

## Contenido del repositorio

```
.
├── optimizador_comidas_semanales.ipynb   # notebook principal
├── requirements.txt                      # dependencias
└── README.md
```

## Requisitos

- Python 3.10 o superior
- Jupyter (Notebook, JupyterLab o la extensión de Jupyter de VS Code)
- Librerías (ver `requirements.txt`):
  - `numpy`
  - `pandas`
  - `matplotlib` **3.9 o superior** (los boxplots usan el argumento `tick_labels`)
  - `scipy` **1.9 o superior** (la programación entera usa `scipy.optimize.milp`)
  - `notebook` o `jupyterlab`

## Instalación

```bash
# 1. Clonar el repositorio
git clone <URL-DEL-REPOSITORIO>
cd <NOMBRE-DEL-REPOSITORIO>

# 2. (Recomendado) crear un entorno virtual
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Instalar dependencias
pip install -r requirements.txt
```

## Ejecución

```bash
jupyter notebook optimizador_comidas_semanales.ipynb
# o bien
jupyter lab optimizador_comidas_semanales.ipynb
```

Luego, en Jupyter: **Kernel → Restart & Run All**, o ejecuta las celdas una por una en orden. Las celdas dependen unas de otras, así que hay que correrlas de arriba hacia abajo.

También se puede abrir en **Google Colab** subiendo el archivo `.ipynb` (Colab ya incluye todas las librerías necesarias).

> El notebook usa `display()` de IPython, así que debe ejecutarse dentro de Jupyter/Colab/VS Code, no como script con `python`.

## Parámetros que el usuario puede modificar

Al inicio del notebook (celda **1 · Parámetros del usuario**):

| Parámetro | Por defecto | Descripción |
|---|---|---|
| `N_RECETAS` | 30 | Número de recetas disponibles (mínimo 2). Los espacios de comida son siempre 21. |
| `CAL_MAX_DIA` | 2200 | Calorías máximas por día. |
| `PEDIR_POR_INPUT` | `False` | Si es `True`, el notebook pregunta `N_RECETAS` y `CAL_MAX_DIA` al ejecutarse. |

Otros parámetros de la misma celda:

| Parámetro | Por defecto | Descripción |
|---|---|---|
| `CAL_MIN_DIA` | `None` (75 % del máximo) | Meta mínima diaria de calorías. |
| `PROTEINA_MIN_DIA` | 50 | Gramos mínimos de proteína por día. |
| `PRESUPUESTO` | 1000 | Presupuesto semanal (MXN). |
| `MAX_REPETICIONES` | 3 | Veces máximas que una receta puede aparecer en la semana. |
| `TOL_CAL`, `TOL_PROT` | 50, 5 | Tolerancias para considerar una corrida exitosa. |
| `W_*` | ver notebook | Pesos de penalización (calorías, proteína, presupuesto, repeticiones, receta de desayuno fuera de desayuno). |
| `TAM_POB`, `N_GENERACIONES`, `P_CRUCE`, `P_MUTACION`, `K_TORNEO`, `N_ELITE` | 100, 50, 0.80, 0.01, 3, 2 | Hiperparámetros del algoritmo genético. `P_MUTACION` es la probabilidad de inversión **por bit**. |
| `SEMILLA`, `N_CORRIDAS` | 42, 30 | Semilla aleatoria y corridas por configuración en los experimentos. |

Si cambias los costos, las calorías o los pesos de penalización, revisa que la instancia siga siendo alcanzable (el notebook avisa en los casos más evidentes).

### Datos de las recetas

El catálogo (`CATALOGO`, 45 recetas con costo aproximado en MXN y valores nutricionales por porción) es **ilustrativo**. Para usar datos propios, reemplaza la lista en la celda **3 · Instancia** con tuplas `(nombre, costo, kcal, proteína, carbohidratos, grasas)`.

El conjunto `SOLO_DESAYUNO` de esa misma celda define qué recetas solo deben ir en el espacio de desayuno; si aparecen en comida o cena se penalizan.

## Estructura del notebook

| # | Sección |
|---|---|
| 1 | Parámetros del usuario |
| 2 | Librerías |
| 3 | Instancia: catálogo de recetas |
| 4 | Representación binaria y espacio de búsqueda |
| 5 | Función objetivo `F(S) = C(S) + P(S)` y aptitud `A(S) = 1/(1+F)` |
| 6 | Línea base 1: azar |
| 7 | Línea base 2: método voraz |
| 8 | Operadores genéticos (torneo, cruce de dos puntos, mutación por bit, reparación) |
| 9 | Ciclo del algoritmo genético |
| 10 | Una corrida monitoreada |
| 11 | Curva de convergencia |
| 12 | Mejor menú encontrado |
| 13 | Experimento: 30 corridas, azar vs. GA vs. voraz |
| 14 | Programación entera (método exacto) |
| 15 | Barrido de hiperparámetros (población × mutación × cruce) |
| 16 | Resumen final |

## Representación del individuo

Cada individuo es una cadena de `21 × B` bits, con `B = ceil(log2(R))` bits por gen (R = número de recetas). Cada bloque de `B` bits codifica el identificador de la receta de ese espacio. Si R no es potencia de 2, los genes que decodifican a un identificador inexistente se reparan reemplazándolos por una receta válida al azar.

## Tiempos y resultados de referencia

Con los parámetros por defecto, el notebook completo tarda aproximadamente de 1 a 2 minutos en una computadora normal. La mayor parte es la programación entera (hasta `MILP_TIEMPO_LIMITE` = 60 s) y el barrido de hiperparámetros (unos 30 s).

Resultados aproximados con la semilla por defecto (mediana de 30 corridas; pueden variar ligeramente según versiones de las librerías):

| Método | Mediana de F | Tasa de éxito |
|---|---|---|
| Azar | ≈ 1400 | 0 % |
| Voraz | ≈ 848 | 0 % |
| Algoritmo genético | ≈ 836 | ≈ 67 % |
| Programación entera (óptimo) | 785 | 100 % |

Estos valores dependen del catálogo de recetas y de los pesos de penalización usados.

## Notas

- La programación entera tiene un límite de tiempo; con muchas recetas puede no llegar al óptimo. Aumenta `MILP_TIEMPO_LIMITE` si lo necesitas, y la celda imprime la brecha de optimalidad (`mip_gap`).
- Para reproducir resultados exactos se usa `SEMILLA`; cambiarla cambia la selección de recetas y las corridas.
