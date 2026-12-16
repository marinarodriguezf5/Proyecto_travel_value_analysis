# 🌍 Travel Value Analysis: ¿Qué destinos ofrecen más por menos?

## 📌 Nuestra historia de datos

**Equipo:** Travel

**Tema:** Análisis de turismo, precios y características de destinos turísticos Europeos.

**Reto:** Analizar las diferencias de precios, volumen turístico y características de distintos destinos para descubrir cuáles ofrecen una mejor relación entre coste y experiencia turística.

### 🎯 Pregunta de investigación

**¿Qué destinos turísticos ofrecen más por menos?**

Queremos descubrir qué ciudades permiten disfrutar de una experiencia turística atractiva con un presupuesto más económico, teniendo en cuenta el volumen de visitantes, el gasto turístico, los precios del alojamiento y la duración de las estancias.

### 🔎 ¿Qué queremos descubrir?

- ¿Qué destinos reciben más turistas?
- ¿Qué países o ciudades generan un mayor gasto turístico?
- ¿Qué diferencias encontramos entre destinos?
- ¿Existe una relación entre el volumen de turistas y los precios?
- ¿Qué ciudades presentan una mejor relación entre coste y atractivo turístico?

---

## 📊 Fuente del dataset

**Dataset:** `dataset_turismo_200_registros_anuales_50_ciudades.csv`

**Origen:** Dataset sintético generado para fines educativos y de análisis de datos. Los valores no proceden directamente de estadísticas oficiales.

**Fuentes de referencia para futuras investigaciones con datos reales:**

- [Eurostat – Tourism Database](https://ec.europa.eu/eurostat/web/tourism/database)
- [UN Tourism – Tourism Statistics](https://www.unwto.org/tourism-statistics)
- [World Bank – International Tourist Arrivals](https://data.worldbank.org/indicator/ST.INT.ARVL)

---

## 📁 Descripción del dataset

El dataset contiene información turística de 50 ciudades pertenecientes a 26 países europeos, durante cuatro años consecutivos.

### Características generales

- **Número de filas:** 200 registros.
- **Número de columnas:** 15 variables.
- **Ciudades:** 50.
- **Países:** 26.
- **Periodo:** 2022–2025.
- **Frecuencia:** Anual.
- **Formato:** CSV.

### Variables más importantes

| Variable | Descripción |
|---|---|
| ciudad | Nombre de la ciudad turística |
| pais | País al que pertenece |
| anio | Año del registro |
| visitantes_internacionales_miles | Número de visitantes internacionales en miles |
| visitantes_nacionales_miles | Número de visitantes nacionales en miles |
| visitantes_totales_miles | Total de visitantes en miles |
| ingresos_turisticos_estimados_millones_eur | Ingresos turísticos estimados en millones de euros |
| precio_medio_alojamiento_eur_noche | Precio medio del alojamiento por noche |
| estancia_media_noches | Duración media de la estancia |
| ocupacion_hotelera_pct | Porcentaje de ocupación hotelera |
| gasto_diario_estimado_eur_persona | Gasto diario estimado por persona |
| gasto_estimado_por_viaje_eur_persona | Gasto estimado por viaje y persona |
| precio_comida_media_eur | Precio medio de comida |
| precio_transporte_publico_eur | Precio del transporte público |
| precio_entrada_atraccion_eur | Precio de entrada a una atracción |

---

## 🛠️ Herramientas utilizadas

- **Python:** Lenguaje de programación.
- **Google Colab:** Entorno de desarrollo.
- **Pandas:** Manipulación y limpieza de datos.
- **NumPy:** Operaciones numéricas.
- **Matplotlib:** Visualización de datos.
- **Seaborn:** Análisis visual y correlaciones.
- **GitHub:** Control de versiones y documentación del proyecto.

---

## 🔍 Nuestro análisis

### Gráfico 1 — Matplotlib: Comparación de visitantes por destino

**¿Qué representa?**

Compara el número total de visitantes de las distintas ciudades turísticas.

**¿Por qué hemos elegido este gráfico?**

El gráfico de barras permite comparar fácilmente los destinos y ordenar las ciudades según su volumen de visitantes.

**¿Qué observamos?**

[Completar después de realizar el análisis: identificar las ciudades con mayor y menor número de visitantes.]

### Gráfico 2 — Matplotlib: Evolución del turismo

**¿Qué representa?**

Muestra cómo ha evolucionado el número de visitantes en las ciudades seleccionadas durante el periodo 2022–2025.

**¿Por qué hemos elegido este gráfico?**

El gráfico de líneas permite visualizar tendencias, crecimiento y posibles cambios en el comportamiento turístico a lo largo del tiempo.

**¿Qué observamos?**

[Completar después del análisis: identificar las ciudades que presentan mayor crecimiento o disminución turística.]

### Gráfico 3 — ¿Los países que reciben más visitantes internacionales también generan un mayor gasto turístico?

**¿Qué representa?**

Nos permite analizar si existe una relación entre la cantidad de turistas internacionales que recibe un país y el gasto turístico que genera.

**¿Cómo se interpreta?**

- Puntos en la parte superior derecha: muchos visitantes y alto gasto turístico.
- Puntos en la parte inferior izquierda: menos visitantes y menor gasto.
- Puntos en la parte superior izquierda: menos visitantes, pero un gasto turístico elevado.
- Puntos en la parte inferior derecha: muchos visitantes, pero un gasto turístico relativamente bajo.

**¿Qué observamos?**
1. Recibir más turistas no siempre significa generar más gasto.

Se observan países con una cantidad relativamente elevada de visitantes, pero con un gasto turístico moderado. Por tanto, el volumen de turistas no explica por sí solo el gasto generado.

2. Existen destinos que generan un gasto elevado con menos visitantes.

Algunos puntos aparecen en la zona superior izquierda. Esto indica que determinados destinos pueden generar un gasto turístico importante sin necesitar recibir tantos visitantes como otros.

![Gráfico_Turistas_Gastos](seaborn.png)

---

## 💡 Nuestros descubrimientos

Esta sección recogerá los principales resultados obtenidos durante el análisis.

Queremos identificar:

1. Los destinos con mayor volumen de visitantes.
2. Las ciudades con mayores ingresos turísticos.
3. Los destinos con precios de alojamiento más económicos.
4. Las ciudades donde el gasto diario es menor.
5. Las posibles relaciones entre popularidad turística y precios.
6. Los destinos con mejor relación entre coste y experiencia turística.

**Conclusión del análisis:**

[Completar una vez finalizado el análisis exploratorio y la interpretación de los gráficos.]

---


## 📖 Nuestra historia en una frase

**«No se trata de viajar al destino más barato, sino de descubrir dónde podemos disfrutar más experiencias gastando menos dinero».**


---

## 🚀 Estado del proyecto

**En desarrollo – Data Analyst Bootcamp**

Este proyecto forma parte de nuestro aprendizaje en análisis de datos, aplicando técnicas de exploración, limpieza, visualización e interpretación de datos para responder preguntas de negocio relacionadas con el turismo.
