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
| **UT1S04** | —Addenda— Guía de elección de gráficos | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angeldominguez-glitch/MLPython/blob/main/UT1/UT1S04_addenda.ipynb) |

### UT2 — Introducción al *Machine Learning* y preparación de datos
| Sesión | Contenidos principales | Cuaderno |
| :---: | :--- | :---: |
| **UT2S05** | Ingeniería de características (preprocesamiento para IA) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angeldominguez-glitch/MLPython/blob/main/UT2/UT2S05.ipynb) |
| **UT2S06** | Fundamentos del Aprendizaje Automático, higiene avanzada del dato y particionado Train/Test con Scikit-Learn | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angeldominguez-glitch/MLPython/blob/main/UT2/UT2S06.ipynb) |

### UT3 — Aprendizaje Supervisado I: Clasificación
| Sesión | Contenidos principales | Cuaderno |
| :---: | :--- | :---: |
| **UT3S07** | Clasificación basada en reglas: Árboles de decisión (`DecisionTreeClassifier`) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angeldominguez-glitch/MLPython/blob/main/UT3/UT3S07.ipynb) |
| **UT3S08** | K-Vecinos Más Cercanos (`KNeighborsClassifier`), distancias y escalado con `StandardScaler` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angeldominguez-glitch/MLPython/blob/main/UT3/UT3S08.ipynb) |
| **UT3S09** | Evaluación avanzada (Matriz de Confusión, *Precision*, *Recall*, *F1*), Validación Cruzada y proyecto integral de *Churn* | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angeldominguez-glitch/MLPython/blob/main/UT3/UT3S09.ipynb) |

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

## Transparencia y uso de Inteligencia Artificial

En coherencia con la temática de este módulo y bajo principios de transparencia docente, la elaboración de los materiales de este repositorio ha contado con el apoyo de herramientas de Inteligencia Artificial generativa (principalmente **Claude**, **Google Gemini** y **Gemini Notebook**):

* **Contenidos teóricos y retos:** asistencia en la redacción de explicaciones, estructuración de sesiones y planteamiento de escenarios prácticos.
* **Código y datasets:** apoyo en la generación de conjuntos de datos sintéticos, plantillas de ejercicios en Python y *scripts* de visualización.
* **Elementos gráficos:** generación de las infografías y diagramas conceptuales incrustados en los cuadernos.

**Supervisión y autoría humana:** La planificación curricular, la selección pedagógica, la depuración, la ejecución y la validación técnica de todo el código y los resultados corresponden íntegramente al autor del repositorio. El uso de la IA en este proyecto sigue exactamente el mismo criterio que se exige en el aula: utilizarla como herramienta de apoyo y productividad, manteniendo siempre el rigor técnico, la guía y la verificación humana de cada salida.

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
