# Aprendizaje Automático con Python — 2º DAM

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/)
[![Curso](https://img.shields.io/badge/Curso-2026--2027-green)]()

Repositorio oficial de materiales prácticos, cuadernos interactivos de **Google Colab** y recursos gráficos del módulo optativo **Aprendizaje Automático con Python** (2º curso del Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Multiplataforma — DAM — IES Julián Marías de Valladolid).

---

## Cómo utilizar este repositorio (Alumnado)

No necesitas instalar nada en tu equipo. Todos los cuadernos están preparados para ejecutarse directamente en la nube con **Google Colab**:

1. Haz clic en el botón **Open in Colab** de la sesión correspondiente en la tabla inferior.
2. Una vez abierto el cuaderno, ve al menú superior **Archivo → Guardar una copia en Drive** antes de empezar a escribir código *(los cambios hechos directamente sobre el enlace de GitHub no se guardan)*.
3. Ejecuta las celdas **en orden secuencial** de arriba hacia abajo (`Shift + Enter`).
4. Al finalizar la práctica o reto semanal, descarga o comparte tu copia desde Drive según las indicaciones de la plataforma del curso.

---

## Contenidos y cuadernos por Unidad de Trabajo

### UT1 — Entorno de trabajo y fundamentos de Python para datos
| Sesión | Contenidos principales | Cuaderno |
| :---: | :--- | :---: |
| **UT1S01** | Toma de contacto con Google Colab y repaso práctico de sintaxis básica de Python  | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angeldominguez-glitch/MLPython/blob/main/UT1/UT1S01.ipynb) |
| **UT1S02** | Introducción a Pandas, carga de archivos, inspección y filtrado básico de datos | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angeldominguez-glitch/MLPython/blob/main/UT1/UT1S02.ipynb) |
| **UT1S03** | Visualización de datos. Creación de gráficos de barras y de dispersión con Matplotlib y Seaborn | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angeldominguez-glitch/MLPython/blob/main/UT1/UT1S03.ipynb) |
| **UT1S04_addenda** | Guía de elección de gráficos | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angeldominguez-glitch/MLPython/blob/main/UT1/UT1S04_addenda.ipynb) |

### UT2 — Análisis Exploratorio de Datos (EDA) y Preprocesamiento
| Sesión | Contenidos principales | Cuaderno |
| :---: | :--- | :---: |
| **S01** | Carga, inspección y manipulación de datos con `Pandas` y `NumPy` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TU_USUARIO/TU_REPO/blob/main/UT2_eda_preprocesamiento/UT2_S01_pandas_eda.ipynb) |
| **S02** | Visualización exploratoria con `Matplotlib` y `Seaborn` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TU_USUARIO/TU_REPO/blob/main/UT2_eda_preprocesamiento/UT2_S02_visualizacion.ipynb) |
| **S03** | Limpieza, imputación de nulos, codificación (*Encoding*) y escalado | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TU_USUARIO/TU_REPO/blob/main/UT2_eda_preprocesamiento/UT2_S03_preprocesamiento.ipynb) |

### UT3 — Aprendizaje Supervisado I: Clasificación
| Sesión | Contenidos principales | Cuaderno |
| :---: | :--- | :---: |
| **S01** | Árboles de Decisión (`DecisionTreeClassifier`), Gini, poda e importancia de variables | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TU_USUARIO/TU_REPO/blob/main/UT3_clasificacion/UT3_S01_arboles.ipynb) |
| **S02** | K-Vecinos Más Cercanos (`KNeighborsClassifier`), distancias y escalado con `StandardScaler` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TU_USUARIO/TU_REPO/blob/main/UT3_clasificacion/UT3_S02_knn.ipynb) |
| **S03** | Evaluación avanzada (Matriz de Confusión, *Precision*, *Recall*, *F1*), Validación Cruzada y proyecto integral de *Churn* | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TU_USUARIO/TU_REPO/blob/main/UT3_clasificacion/UT3_S03_evaluacion_churn.ipynb) |

### UT4 — Aprendizaje Supervisado II: Regresión
*Próximamente: Regresión lineal, modelos basados en árboles para regresión y métricas numéricas (MAE, RMSE, $R^2$).*

### UT5 y UT6 — Próximas unidades
*Materiales en preparación.*

---

## Estructura del repositorio

```text
.
├── UT1_introduccion/
│   ├── img/
│   └── *.ipynb
├── UT2_eda_preprocesamiento/
│   ├── datasets/
│   ├── img/
│   └── *.ipynb
├── UT3_clasificacion/
│   ├── img/
│   └── *.ipynb
├── LICENSE
└── README.md
```

---

## Stack tecnológico

Todos los cuadernos utilizan las librerías estándar de ciencia de datos preinstaladas en Google Colab:
* **Manipulación numérica y tabular:** `NumPy`, `Pandas`
* **Visualización:** `Matplotlib`, `Seaborn`
* **Machine Learning:** `Scikit-Learn`

---

## Licencia y cómo citar este material

[![Licencia CC BY-NC 4.0](https://img.shields.io/badge/Licencia-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/deed.es)

Todo el contenido de este repositorio (cuadernos interactivos, código y recursos gráficos) está publicado bajo una licencia **[Creative Commons Reconocimiento-NoComercial 4.0 Internacional (CC BY-NC 4.0)](LICENSE.md)**. Puedes usarlo, compartirlo y adaptarlo libremente con fines educativos o personales siempre que cites la fuente original y **no lo utilices con fines comerciales**.

### Modelo de cita recomendado

Si reutilizas estos cuadernos o infografías en tus clases, apuntes o proyectos, utiliza la siguiente referencia:

> **DOMÍNGUEZ PEQUEÑO, Ángel T.** (2026). *Aprendizaje Automático con Python — Materiales docentes de 2º DAM* [Repositorio de GitHub]. Disponible en: [https://github.com/angeldominguez-glitch/MLPython](https://github.com/angeldominguez-glitch/MLPython) (Licencia CC BY-NC 4.0).

Si lo enlazas directamente desde otro cuaderno de Colab, web o repositorio en Markdown:

```markdown
Material basado en [Aprendizaje Automático con Python — 2º DAM](https://github.com/angeldominguez-glitch/MLPython) de Ángel T. Domínguez, bajo licencia [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.es).
```
