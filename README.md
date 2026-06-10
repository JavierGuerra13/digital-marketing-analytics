# Digital Marketing Analytics — DigitalBoost

Análisis completo de una campaña de marketing digital para la agencia ficticia **DigitalBoost**, usando Python, SQL y Power BI.

---

## 📁 Estructura del proyecto

```
digital-marketing-analytics/
├── data/
│   ├── raw/                  # Dataset original de Kaggle
│   └── processed/            # Datos limpios y tablas de KPIs
├── notebooks/
│   ├── 01_eda.ipynb          # Análisis exploratorio
│   └── 02_sql.ipynb          # Análisis SQL con DuckDB
├── powerbi/
│   └── dashboard.pbix        # Dashboard interactivo
├── requirements.txt
└── README.md
```

---

## 📊 Dataset

**Fuente:** [Predict Conversion in Digital Marketing — Kaggle](https://www.kaggle.com/)

- 8.000 filas, 18 columnas (después de limpieza)
- Canales: Referral, PPC, SEO, Email, Social Media
- Tipos de campaña: Conversion, Retention, Consideration, Awareness

---

## 🔧 Stack tecnológico

| Herramienta | Uso |
|---|---|
| Python (pandas, matplotlib, seaborn) | EDA y limpieza de datos |
| DuckDB | Análisis SQL en memoria |
| Power BI Desktop | Dashboard interactivo |

---

## 📓 Notebooks

### 01_eda.ipynb — Análisis Exploratorio
- Carga y exploración inicial del dataset (8.000 filas, 20 columnas)
- Verificación de valores nulos → dataset sin nulos en ninguna columna
- Eliminación de columnas sin valor analítico (`AdvertisingPlatform`, `AdvertisingTool` — valores confidenciales en el 100% de los registros)
- Análisis de distribución de variables categóricas
- Visualizaciones: Conversion Rate por canal y por tipo de campaña, gasto promedio por canal
- Exportación del dataset limpio a `data/processed/`

### 02_sql.ipynb — Análisis SQL con DuckDB
Responde 5 preguntas de negocio usando SQL puro sobre el dataset limpio:

| Pregunta | Hallazgo |
|---|---|
| ¿Qué canal convierte mejor? | Referral y PPC lideran con 88,3% de CVR |
| ¿Qué canal tiene mejor CPA? | PPC tiene el CPA más bajo ($5.612) |
| ¿Qué tipo de campaña funciona mejor? | Campañas de Conversión: CVR 93,4%, CPA $5.312 |
| ¿Qué perfil de cliente convierte más? | Rango 35-44 años (CVR 89,6%) |
| ¿Dónde está el cuello de botella? | El CTR (~15%) es bajo — el problema es atraer clics, no convertirlos |

Exporta 4 tablas de KPIs a `data/processed/` para uso en Power BI.

---

## 📈 Dashboard Power BI

Dashboard de 2 páginas construido sobre las tablas procesadas.

**Página 1 — Performance**
- KPIs globales: CPA, Conversiones Totales, CTR, CVR
- Conversiones por Tipo de Campaña
- CPA por Canal
- CVR por Canal
- Tabla resumen por canal con formato condicional

**Página 2 — Segmentación de Audiencia**
- KPIs: Conversiones por género y rango etario líder
- CVR por Edad y Género (barras agrupadas)
- CVR por Género (gráfico de dona)
- CVR por Rango Etario

---

## 🔍 Principales hallazgos

1. **PPC es el canal más eficiente** — mejor CPA y alto CVR con el menor gasto promedio
2. **Las campañas de Conversión (BoFu) son las más rentables** — CVR 93,4% vs 85,6% del resto
3. **El rango 35-44 es el segmento más valioso** — lidera en CVR con 89,6%
4. **El género no diferencia la conversión** — Male y Female convierten a la misma tasa
5. **El cuello de botella está en el CTR** — el sistema convierte bien, el problema es atraer clics

---

## 🚀 Cómo ejecutar

```bash
# 1. Clonar el repositorio
git clone https://github.com/tu-usuario/digital-marketing-analytics.git
cd digital-marketing-analytics

# 2. Crear entorno virtual
python -m venv venv
venv\Scripts\activate  # Windows
source venv/bin/activate  # Mac/Linux

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Ejecutar notebooks en orden
# notebooks/01_eda.ipynb
# notebooks/02_sql.ipynb
```

---

## 👤 Autor

**Javier** — Analista de Datos  
[LinkedIn](#) · [GitHub](#)
