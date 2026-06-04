# 📡 TelecomX — Análisis de Churn de Clientes (ETL + EDA)

Pipeline de Data Engineering y Análisis Exploratorio de Datos sobre clientes de una empresa de telecomunicaciones latinoamericana, con el objetivo de identificar los principales factores asociados a la evasión de clientes (**Churn**).

---

## 🎯 Objetivo

Construir un pipeline ETL completo y extraer insights accionables sobre el comportamiento de churn, sentando las bases para futuros modelos predictivos.

---

## 🔄 Pipeline

```
Datos JSON (API simulada)
        ↓
   Extracción (Pandas)
        ↓
   Limpieza y Transformación
        ↓
   Feature Engineering
        ↓
   Análisis Exploratorio (EDA)
        ↓
   Visualizaciones e Insights
```

---

## 📊 Contenido del análisis

- **Extracción** de datos desde archivo JSON simulando respuesta de API
- **Limpieza** de datos: valores nulos, tipos de datos, inconsistencias
- **Transformación** y creación de nuevas variables (feature engineering)
- **EDA** con estadísticas descriptivas y análisis de distribuciones
- **Visualizaciones** para identificar patrones de churn por segmento
- **Insights** orientados a estrategias de retención

---

## 🛠️ Stack tecnológico

| Herramienta | Uso |
|-------------|-----|
| Python 3 | Lenguaje principal |
| Pandas | Manipulación y limpieza de datos |
| NumPy | Operaciones numéricas |
| Matplotlib | Visualización de datos |
| Jupyter Notebook | Desarrollo y documentación interactiva |

---

## 📁 Estructura del repositorio

```
TelecomXJCT/
├── TelecomX_LATAM.ipynb       # Notebook principal con el pipeline completo
├── TelecomX_Data.json         # Dataset fuente (simulación de API)
└── TelecomX_diccionario.md    # Diccionario de variables del dataset
```

---

## 🚀 Cómo ejecutar

```bash
# Clonar el repositorio
git clone https://github.com/JuanCosco/TelecomXJCT.git
cd TelecomXJCT

# Instalar dependencias
pip install pandas numpy matplotlib jupyter

# Abrir el notebook
jupyter notebook TelecomX_LATAM.ipynb
```

---

## 👤 Autor

**Juan Armando Cosco Turín**  
[GitHub](https://github.com/JuanCosco)

## 🔗 Serie del proyecto

| Parte | Descripción | Repo |
|-------|-------------|------|
| Parte 1 | ETL + EDA | ← estás aquí |
| Parte 2 | ML Predictivo | [TelecomX2JCT](https://github.com/JuanCosco/TelecomX2JCT) |
