# Laboratorio 1 Bloque 1

### Profesor: Milton Alfonso Martínez Negrete

### Integrantes
### Juan Jose Vasquez
### Sebastian Giraldo
### Santiago Alvarez
### Yesid Rivera

### 1. Proceda a cargar el archivo y asignarle el nombre datos.
datos <- read.csv("BaseLaboratorio1.csv") ;datos
### La ruta depende del directorio donde esté ubicado el archivo BaseLaboratorio1.csv

### 2. Imprima las primeras seis filas del objeto denominado datos.
head(datos)
### El comando head imprime las primeras 6 filas de la variable datos.

### 3. Explorar las variables que conforman a datos con la función str().
str(datos)

### 4. Clasificar las variables de la base de datos entre categóricas y cuantitativas. Además, para las variables categóricas definir si son nominales u ordinales, y para las cuantitativas si son discretas o continuas.

### La base de datos de investigación consta de siete variables. Dos de ellas son categóricas (Year y Country), mientras que las demás son cuantitativas y están relacionadas con la producción anual de energía en un período que abarca desde 2000 hasta 2023 en diez países. En total, hay 240 registros, y cada país tiene 24 registros a lo largo de los diez años de estudio.

### Year -> Variable Categórica o cualitativa nominal porque solo nos sirve para clasificar los datos en años.
### Country -> Variable Categórica o cualitativa nominal porque solo nos sirve para clasificar los datos en países.
### SolarEnergy -> Variable cuantitativa continua.
### WindEnergy -> Variable cuantitativa continua.
### HydroEnergy -> Variable cuantitativa continua.
### OtherRenewableEnergy -> Variable cuantitativa continua.
### TotalRenewableEnergy -> Variable cuantitativa continua.

### 5. Para las variables de naturaleza cualitativa identificadas, presentar la distribución de frecuencias (absoluta, relativa, porcentual) y comentar los resultados.

### Instalamos el paquete Summarytools para hacer uso de la función freq

install.packages("summarytools")
library(summarytools)

### Tabla de frecuencias variable "Year"
freq(datos$Year)
### Tabla de frecuencias variable "Country"
freq(datos$Country)

### En las tablas se pudo observar que la cantidad de observaciones tomadas fue la misma durante todos los años en los distintos paises, cada año se tomaban 10 observaciones y por pais en total se tomaron 24 observaciones durante los 24 años, osea 1 por año para cada país.

### 6. Comparar las distribuciones de las variables producción anual de energía solar, eólica y hidráulica en cada una de los países.


par(mfrow=c(1,3))
hist(datos$SolarEnergy, main="SolarEnergy")
grid()
hist(datos$WindEnergy, main="WindEnergy")
grid()
hist(datos$HydroEnergy, main="HydroEnergy")
grid()

### Se presenta la distribución de frecuencia a partir de los siguientes datos:

### Gráfico Energía Solar
library(tidyverse)
library(ggplot2)
ggplot(datos, aes(x=SolarEnergy, color=Country)) + 
geom_histogram( fill = "white", alpha=0.5, position="identity") + theme_bw() + xlab("Energía Solar") + ylab("Frecuencia")

### Gráfico Energía Eólica
library(tidyverse)
library(ggplot2)
ggplot(datos, aes(x=SolarEnergy, color=Country)) + 
geom_histogram( fill = "white", alpha=0.5, position="identity") + theme_bw() + xlab("Energía Eólica") + ylab("Frecuencia")

### Gráfico Energía Hidraúlica
library(tidyverse)
library(ggplot2)
ggplot(datos, aes(x=SolarEnergy, color=Country)) + 
geom_histogram( fill = "white", alpha=0.5, position="identity") + theme_bw() + xlab("Energía Hidraúlica") + ylab("Frecuencia")

### Podemos observar una producción anual de energías renovables que se mantiene constante para cada país.

### 7. A partir de la información de la base de datos, presente un resumen de los resultados encontrados a partir de tablas y gráficos que permitan comparar información entre distintas variables.

### Haciendo uso de la función summary() obtenemos un resumen de los datos de la base de datos.
summary(datos)

### Year: Los datos abarcan desde el año 2000 hasta el 2023.
### Country: Hay datos de 10 países distintos.
### SolarEnergy: La generación de energía solar varía entre 104.56 y 996.97.
### WindEnergy: Varía entre 206.02 y 1487.07.
### HydroEnergy: Varía entre 320.66 y 1983.86.
### OtherRenewableEnergy: Varía entre 54.88 y 499.87.
### TotalRenewableEnergy: Varía entre 910.38 y 4628.16.

### Aquí están los gráficos de líneas que muestran la evolución de cada tipo de energía renovable a lo largo de los años para diferentes países:

### Instalar las librerías necesarias (si no están instaladas)
install.packages("ggplot2")
install.packages("dplyr")

### Cargar las librerías
library(ggplot2)
library(dplyr)

### SolarEnergy: Muestra un incremento en la generación de energía solar en la mayoría de los países con el tiempo.

ggplot(datos, aes(x = Year, y = SolarEnergy, color = Country)) +
geom_line() +
ggtitle("Evolución de Energía Solar") +
xlab("Año") +
ylab("Energía Solar") +
theme_minimal()

### WindEnergy: Similar a la energía solar, la generación de energía eólica ha crecido en muchos países, aunque la tendencia varía.

ggplot(datos, aes(x = Year, y = WindEnergy, color = Country)) +
  geom_line() +
  ggtitle("Evolución de Energía Eólica") +
  xlab("Año") +
  ylab("Energía Eólica") +
  theme_minimal()

### HydroEnergy: La producción de energía hidroeléctrica muestra variaciones dependiendo del país, con algunos manteniendo niveles constantes y otros con incrementos o decrementos.

ggplot(datos, aes(x = Year, y = HydroEnergy, color = Country)) +
geom_line() +
ggtitle("Evolución de Energía Hidroeléctrica") +
xlab("Año") +
ylab("Energía Hidroeléctrica") +
theme_minimal()

### OtherRenewableEnergy: Esta categoría muestra una variabilidad notable entre los países y a lo largo de los años.

ggplot(datos, aes(x = Year, y = OtherRenewableEnergy, color = Country)) +
  geom_line() +
  ggtitle("Evolución de Otras Energías Renovables") +
  xlab("Año") +
  ylab("Otras Energías Renovables") +
  theme_minimal()
