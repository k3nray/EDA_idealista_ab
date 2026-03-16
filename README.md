# EDA – Test A/B Búsqueda con IA en Idealista

Análisis exploratorio de datos (EDA) sobre un experimento A/B realizado en el portal inmobiliario Idealista, comparando tres modalidades de búsqueda: búsqueda tradicional (control), búsqueda con IA por texto y búsqueda con IA por voz.

---

## Descripción del proyecto

El dataset contiene **75.000 sesiones** de usuarios en tres ciudades (Zaragoza, Porto y Firenze) distribuidas en tres grupos experimentales:

- `control` — búsqueda tradicional sin IA
- `AI_text` — búsqueda asistida por IA mediante texto
- `AI_voice` — búsqueda asistida por IA mediante voz

El objetivo del EDA es entender la calidad de los datos, la distribución de las variables clave y detectar patrones de comportamiento entre grupos antes de pasar a los tests estadísticos del notebook 2.

---

## Estructura del repositorio

```
├── 01_EDA_idealista_ab.ipynb   # Notebook principal de análisis exploratorio
└── README.md                   # Este archivo
```

---

## Cómo ejecutar el notebook

### Requisitos

- Python 3.8 o superior
- Jupyter Notebook o JupyterLab

### Instalación de dependencias

```bash
pip install pandas numpy matplotlib seaborn
```

### Ejecución

```bash
jupyter notebook 01_EDA_idealista_ab.ipynb
```

El dataset se carga automáticamente desde una URL pública — no necesitas descargar ningún archivo adicional.

---

## Conclusiones principales del EDA

### Calidad de los datos
- Dataset limpio sin valores nulos relevantes, excepto `floor` (~20% missing).
- Outliers detectados en `price_eur` y `price_per_m2` — son valores reales del mercado, no errores.

### Desbalance experimental
- El reparto por grupo NO es uniforme entre ciudades — Firenze y Porto tienen exceso de sesiones en el grupo control (~54% y ~45% respectivamente).
- Solo Zaragoza muestra un reparto equilibrado (~33% por grupo).
- Este desbalance debe controlarse en el análisis estadístico del notebook 2.

### Efecto de la IA
- A nivel global, `AI_voice` mejora la tasa de contacto un 67% respecto al control (10% vs 6%).
- El efecto varía significativamente por ciudad — no hay un ganador universal:
  - **Firenze**: la IA apenas tiene efecto en ninguno de los grupos.
  - **Porto**: `AI_text` supera a `AI_voice` (11% vs 8% de contacto).
  - **Zaragoza**: `AI_voice` es claramente superior (13% vs 6% de contacto).

### Efecto geográfico
- Zaragoza lidera en todas las métricas de engagement — posiblemente por la mayor familiaridad de los usuarios españoles con Idealista.
- Firenze tiene los inmuebles más caros pero el menor engagement.

### Perfil de usuario
- El 70% de sesiones provienen de dispositivos móviles — lo que favorece la búsqueda por voz.
- El 92% de sesiones no generan ningún contacto — la conversión es un evento poco frecuente.

---

## Próximos pasos

Los hallazgos de este EDA servirán de base para el **notebook 2**, donde se realizarán tests estadísticos para validar si las diferencias entre grupos son significativas y qué modalidad de búsqueda se recomienda implantar en cada mercado.
