# 🏪 Proyecto de Análisis de Datos - **Alura Store**

## 📘 Descripción del Proyecto
Este proyecto forma parte del desafío de **Alura Data Science Latam**, cuyo objetivo es ayudar al **Sr. Juan** a decidir **cuál de las cuatro tiendas de la cadena Alura Store debe vender**, basándose en el análisis de datos relacionados con ventas, ingresos, calificaciones y costos de envío.

A través del uso de **Python (Pandas, Matplotlib y Folium)**, se exploraron, procesaron y visualizaron los datos para identificar **la tienda con el desempeño general más débil**.

---

## 🎯 Objetivo
Analizar y comparar el rendimiento de las cuatro tiendas con base en los siguientes indicadores:

- 💰 **Ingresos totales**  
- ⭐ **Calificaciones de clientes**  
- 🚚 **Costos de envío**  
- 🛍️ **Ventas por categoría**  
- 📦 **Productos más y menos vendidos**

---

## 🧩 Conjunto de Datos
Los archivos CSV utilizados corresponden a las cuatro tiendas:

| Tienda | Dataset |
|--------|----------|
| 🏬 Tienda 1 | [tienda_1.csv](https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/main/base-de-datos-challenge1-latam/tienda_1%20.csv) |
| 🏬 Tienda 2 | [tienda_2.csv](https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/main/base-de-datos-challenge1-latam/tienda_2.csv) |
| 🏬 Tienda 3 | [tienda_3.csv](https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/main/base-de-datos-challenge1-latam/tienda_3.csv) |
| 🏬 Tienda 4 | [tienda_4.csv](https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/main/base-de-datos-challenge1-latam/tienda_4.csv) |

Cada archivo incluye información sobre:  
- Productos, categorías y precios  
- Calificaciones y vendedores  
- Métodos de pago y cuotas  
- Costos de envío  
- Fechas, ubicaciones y coordenadas geográficas  

---

## ⚙️ Tecnologías Utilizadas
- 🐍 **Python 3**
- 📊 **Pandas** → análisis y manipulación de datos  
- 🎨 **Matplotlib** → visualización de resultados  
- 🌍 **Folium** → mapa interactivo de ventas  
- 💻 **Google Colab / Jupyter Notebook**

---

## 🔍 Análisis Realizados

### 1️⃣ Exploración Inicial de Datos  
Revisión de las columnas principales de cada tienda:  
productos, precios, ubicaciones, calificaciones, métodos de pago y coordenadas geográficas.  

### 2️⃣ Productos más y menos vendidos  
Se identificaron los 10 productos con mayor y menor demanda por tienda, representados en gráficos de barras horizontales.  

### 3️⃣ Ventas por Categoría  
Se analizaron las categorías más populares, destacando **Muebles** y **Electrónicos** como las más vendidas en todas las tiendas.  

### 4️⃣ Ingresos Totales  
Se calcularon los ingresos totales por tienda y se graficaron en un **gráfico de pastel**, mostrando su participación en el total de ingresos.  

### 5️⃣ Calificaciones Promedio  
Se evaluó la satisfacción del cliente mediante la calificación promedio, observando que **la Tienda 1 tiene la valoración más baja (3.98)**.  

### 6️⃣ Costo de Envío Promedio  
Se compararon los costos logísticos promedio, destacando que **la Tienda 1 tiene el envío más caro (₡26,018)**, mientras que **la Tienda 4** posee el más económico (₡23,459).  

### 7️⃣ Mapa Interactivo  
Se generó un **mapa de ventas con Folium**, mostrando la distribución geográfica de las compras por tienda en Colombia.  

---

## 📈 Visualizaciones Incluidas
- 📊 Gráficos de barras verticales y horizontales  
- 🥧 Gráficos circulares (pie charts)  
- 🌎 Mapas interactivos con coordenadas  
- 📉 Gráficos comparativos entre tiendas  

---

## 🧠 Conclusiones

| Criterio | Mejor tienda | Peor tienda |
|-----------|---------------|-------------|
| 💰 Ingresos Totales | Tienda 1 | Tienda 4 |
| ⭐ Calificación Promedio | Tienda 3 | Tienda 1 |
| 🚚 Costo de Envío | Tienda 4 | Tienda 1 |
| 🛍️ Ventas por Categoría | Tienda 3 | Tienda 1 |

📉 **Conclusión Final:**  
Aunque **la Tienda 1 presenta el mayor ingreso total (26.1%)**, también muestra el **peor rendimiento global** debido a:  
- Su **mayor costo de envío promedio**  
- Su **menor calificación de clientes (3.98)**  
- Una **menor eficiencia comercial** frente a las demás  

Por lo tanto, se recomienda que **el Sr. Juan considere vender la Tienda 1** y destinar esa inversión a **nuevas oportunidades con mayor potencial de crecimiento y rentabilidad**.

---

## ✍️ Autor
**Brainer José Fallas Prado**  
👨‍💻 Estudiante de Ingeniería Industrial | Data Science  
📍 Costa Rica 🇨🇷  
📧 *brainer.fallas@gmail.com*  
📊 Proyecto desarrollado para el desafío **Alura Data Science Latam 2025**
