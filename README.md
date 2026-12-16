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

### Gráfico 1 — Matplotlib: Comparacion diez paises mas costosos para visitar

**¿Qué representa?**

Tomando una media de los datos analizados se encontraron los paises que representa un costo mayor para los turistas, esta dato
abarca hospedaje, comida y el ingreso a alguna atracción.

**¿Por qué hemos elegido este gráfico?**

Este grafico horizontal se escoge debido a que parte de nuestro objetivo con este ejercicio es orientar a los turistas sobre que destino o ciudad le podria demandar una inversión superior a la hora de planificar sus vacaciones, dada la facilidad que ofrece de comparar los datos nos parece acorde a la información.

**¿Qué observamos?**

Se observa que las 10 ciudades mas costosas de Europa son: Zurich, Ginebra, Londres, Oslo, Paris, Copenhague, Reikiavik, Venecia, Amsterdam y Estocolmo.
Como dato curioso encontramos que aunque las ciudades mas costosas de visitar son reconocidas popularmente, sin embargo Reikiavik no
se encontraba en el radar y registra en nuestros datos como la séptima mas costosa por encima de Venecia y Amsterdan

<img width="843" height="397" alt="image" src="https://github.com/user-attachments/assets/fccd89cb-8443-4528-bd09-e33e20fd33f9" />

### Gráfico 2 — Matplotlib: Comparacion diez paises mas econimicos para visitar

**¿Qué representa?**

Las ciudades aparecen ordenadas de menor a mayor coste, permitiendo identificar los destinos turísticos más económicos y comparar las diferencias de precios entre ellos para el periodo 2022–2025.

**¿Por qué hemos elegido este gráfico?**

Su formato horizontal facilita la lectura de los nombres de las ciudades y la comparación de los costes, permitiendo observar que Sarajevo es el destino más económico, mientras que Zagreb presenta el coste más elevado dentro de esta selección, comparando sus costes medios durante los cuatro años analizados

**¿Qué observamos?**

Observamos que las ciudades más económicas para visitar se concentran principalmente en Europa Central, Oriental y los Balcanes. Sarajevo presenta el coste medio más bajo, seguida de Sofía y Bucarest. Por el contrario, Zagreb, Estambul y Varsovia muestran costes relativamente superiores dentro de este grupo.

Esto indica que los destinos de Europa Central y Oriental pueden ofrecer alternativas turísticas más económicas en comparación con otras regiones mas populares de Europa.

<img width="842" height="372" alt="image" src="https://github.com/user-attachments/assets/325266dc-8eb8-49c8-a205-8966e881e74a" />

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

### Gráfico 4 — Madrid vs. Barcelona: Visitantes totales e ingresos turísticos estimados (2022–2025)

#### ¿Qué representa?
Compara **Madrid** y **Barcelona** lado a lado entre `2022` y `2025` en dos métricas: **visitantes totales (en millones)** a la izquierda e **ingresos turísticos estimados (en millones de €)** a la derecha[cite: 2].

#### ¿Cómo se interpreta?
* **Gráfico izquierdo (`Visitantes Totales (Millones)`):** Muestra cómo evolucionó el volumen total de visitantes cada año en ambas ciudades
* **Gráfico derecho (`Ingresos Turísticos (Millones €)`):** Muestra cómo evolucionaron los ingresos turísticos estimados cada año
* **Comparación entre ambas barras por año:** Permite comprobar si la ciudad con más visitantes en un año determinado es también la que genera mayores ingresos turísticos estimados[cite: 2]

#### ¿Qué observamos?
1. **Barcelona genera mayores ingresos turísticos estimados que Madrid en los cuatro años (`2022–2025`).** Por ejemplo, en `2022` Barcelona alcanza `952,6 M €` frente a los `704,6 M €` de Madrid, y en `2025` llega a `1.160,4 M €` frente a los `1.018,4 M €` de Madrid.
2. **El volumen de visitantes cambia con el tiempo y Madrid supera a Barcelona en `2025`.** Barcelona empieza por delante en `2022` (`1,10 M` frente a `1,00 M`), se mantienen muy parejas en `2023–2024`, y en `2025` Madrid registra `1,56 M` de visitantes totales frente a los `1,43 M` de Barcelona.
3. **Más visitantes no significa automáticamente más ingresos turísticos.** Incluso cuando Madrid recibe más visitantes totales en `2025`, Barcelona sigue obteniendo mayores ingresos turísticos estimados (`1.160,4 M €` frente a `1.018,4 M €`)[cite: 2].

![Madrid vs. Barcelona visitantes totales e ingresos turísticos estimados](grafico_4.png)

## 💡 Nuestros descubrimientos

Esta sección recogerá los principales resultados obtenidos durante el análisis.

Queremos identificar:

1. Los destinos con mayor volumen de visitantes:  Londres, Paris , Roma, Estambul, Madrid, Barcelona, Praga, Berlin, Budapest, Milan 
2. Las ciudades con mayores ingresos turísticos:Londres, Paris, Barcelona, Roma, Madrid, Amsterdam, Venecia, Niza, Lisboa, Milan.
3. Las ciudades donde el gasto diario es menor: Sarajevo, Sofia, Bucarest, Belgrado, Cracovia, Tesalonica, Budapest, Varsovia, Estambul y Zhagreb.
4. Los destinos con mejor relación entre coste y experiencia turística: No se puede analizar por que faltan datos datos de experiencia turistica.

**Conclusión del análisis:**

El análisis revela una gran brecha turística entre Europa del Este y Oeste, las 10 ciudades más costosas se concentran en Europa Occidental y Nórdica (lideradas por Suiza, Reino Unido y Escandinavia y las 10 más económicas se ubican en Europa Central y Oriental.

Aunque el Data set no indica la oferta turística de estas ciudades podemos afirmar que la Europa Occidental se destaca por los grandes iconos mundiales (París: Torre Eiffel, Londres: Big Ben, Venecia: góndolas, Ámsterdam: canales y molinos), el turismo financiero, urbano de lujo (Zúrich, Ginebra) y el turismo de naturaleza exclusiva (Reikiavik, Oslo), mientras que en la Europa Central y Oriental se destaca el patrimonio histórico y arquitectónico a bajo costo (Budapest, Cracovia, Estambul, Sarajevo, Belgrado), turismo cultural emergente y gastronomía asequible. Así que con las variables que manejamos los destinos de Europa Central y Oriental ofrecen mas por menos!

---


## 📖 Nuestra historia en una frase

**«No se trata de viajar al destino más barato, costoso o de moda, sino de planificar segun nuestros gustos y preferencias buscando dónde podemos disfrutar estas experiencias gastando menos dinero».**

---

## 🚀 Estado del proyecto

**Finalizado – Data Analyst Bootcamp**

Este proyecto forma parte de nuestro aprendizaje en análisis de datos, aplicando técnicas de exploración, limpieza, visualización e interpretación de datos para responder preguntas de negocio relacionadas con el turismo.
