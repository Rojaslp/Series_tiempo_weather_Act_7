---
title: "Series de tiempo - Weather Long-term Time Series Forecasting (2020)"
author: "Laura Rojas Prado - Sebastian Ortiz Florez"
date: "2025-12-05"
site: bookdown::bookdown_site
documentclass: book
bibliography:
- book.bib
- packages.bib
description: |
  
link-citations: true
github-repo: "rstudio/bookdown-demo"

output:
  bookdown::gitbook:
    config:
      toc:
        collapse: section
  bookdown::pdf_book:
    latex_engine: xelatex
    keep_tex: true
---

# Base de datos

La base de datos fue obtenida a partir de la plataforma kaggle en el siguiente link:

<https://www.kaggle.com/datasets/alistairking/weather-long-term-time-series-forecasting?resource=download>

El tiempo se registra cada 10 minutos durante todo el año 2020 y comprende 20 indicadores meteorológicos medidos en una estación meteorológica del Instituto Max Planck. El conjunto de datos proporciona mediciones atmosféricas completas que incluyen temperatura del aire, humedad, patrones de viento, radiación y precipitación. Con más de 52.560 puntos de datos por variable (365 días × 24 horas × 6 mediciones por hora), este muestreo de alta frecuencia ofrece información detallada sobre los patrones climáticos y las condiciones atmosféricas. Las mediciones incluyen tanto parámetros meteorológicos básicos como cantidades derivadas como el déficit de presión de vapor y la temperatura potencial, lo que las hace adecuadas tanto para la investigación meteorológica como para aplicaciones prácticas.

## Variables a trabajar

| **Siglas (Variable)** | **Descripción** |
|--------------------------|----------------------------------------------|
| date | Fecha y hora de la observación. |
| p | Presión atmosférica en milibares (mbar). |
| T | Temperatura del aire en grados Celsius (°C). |
| Tpot | Temperatura potencial en Kelvin (K), que representa la temperatura que tendría una masa de aire si se llevara a un nivel de presión estándar. |
| Tdew | Temperatura de punto de rocío en grados Celsius (°C), indica la temperatura a la cual el aire se satura de humedad. |
| rh | Humedad relativa en porcentaje (%), muestra la cantidad de humedad presente en el aire respecto al máximo que puede contener a esa temperatura. |
| VPmax | Presión máxima de vapor en milibares (mbar), representa la presión máxima ejercida por el vapor de agua a la temperatura dada. |
| VPact | Presión actual de vapor en milibares (mbar), indica la presión real ejercida por el vapor de agua en el aire. |
| VPdef | Déficit de presión de vapor en milibares (mbar), mide la diferencia entre la presión máxima y la actual, utilizada para evaluar el potencial de secado. |
| sh | Humedad específica en gramos por kilogramo (g/kg), muestra la masa de vapor de agua por kilogramo de aire. |
| H2OC | Concentración de vapor de agua en milimoles por mol (mmol/mol) de aire seco. |
| rho | Densidad del aire en gramos por metro cúbico (g/m³), refleja la masa de aire por unidad de volumen. |
| wv | Velocidad del viento en metros por segundo (m/s), mide el movimiento horizontal del aire. |
| max. wv | Velocidad máxima del viento en metros por segundo (m/s), indica la velocidad más alta registrada durante el período. |
| wd | Dirección del viento en grados (°), representa la dirección desde la cual sopla el viento. |
| rain | Precipitación total en milímetros (mm), muestra la cantidad de lluvia durante el período de observación. |
| raining | Duración de la lluvia en segundos (s), registra el tiempo total durante el cual ocurrió precipitación. |
| SWDR | Radiación solar de onda corta descendente en vatios por metro cuadrado (W/m²), mide la radiación solar entrante. |
| PAR | Radiación fotosintéticamente activa en micromoles por metro cuadrado por segundo (µmol/m²/s), indica la cantidad de luz disponible para la fotosíntesis. |
| max. PAR | Radiación fotosintéticamente activa máxima registrada durante el período de observación en µmol/m²/s. |
| Tlog | Temperatura registrada en grados Celsius (°C), posiblemente proveniente de un sensor o registrador secundario. |
| OT | Probablemente hace referencia a una “marca de tiempo operativa” o a un desfase temporal; puede requerir aclaración según el contexto del conjunto de datos. |

## Justificación de la selección de la base de datos

En este proyecto se trabajará con información meteorológica histórica proveniente del conjunto de datos Weather — Long Term Time Series Forecasting que fueron proporcionados por el Instituto Max Planck, que contiene registros diarios de variables climáticas como temperatura, humedad, velocidad del viento, radiación solar y presión atmosférica. Este tipo de información permite analizar el comportamiento del clima a lo largo del tiempo y desarrollar modelos de pronóstico que anticipen su evolución futura. Se enfocará en variables como la temperatura, la precipitación entre otras, por su impacto directo en sectores como la agricultura, la gestión del agua, la energía y la planificación urbana. Pronosticar estas variables es fundamental porque permite anticipar condiciones futuras, detectar patrones estacionales y reducir la incertidumbre en la toma de decisiones. Además, aporta valor agregado al facilitar la planificación de siembras, riegos y cosechas, mejorar la estimación de la demanda energética, prevenir riesgos ambientales y diseñar estrategias de adaptación frente al cambio climático. En conjunto, el análisis de esta base de datos permitirá generar información predictiva útil y de alto valor estratégico para distintos sectores económicos y ambientales.

# Lectura BD


``` r
# Cargar datos
df <- read.csv("cleaned_weather.csv")
```

## Librerias


``` r
#install.packages("forecast")
library(dplyr)
```

```
## Warning: package 'dplyr' was built under R version 4.4.3
```

```
## 
## Attaching package: 'dplyr'
```

```
## The following objects are masked from 'package:stats':
## 
##     filter, lag
```

```
## The following objects are masked from 'package:base':
## 
##     intersect, setdiff, setequal, union
```

``` r
library(ggplot2)
```

```
## Warning: package 'ggplot2' was built under R version 4.4.3
```

``` r
library(zoo)
```

```
## Warning: package 'zoo' was built under R version 4.4.3
```

```
## 
## Attaching package: 'zoo'
```

```
## The following objects are masked from 'package:base':
## 
##     as.Date, as.Date.numeric
```

``` r
library(tseries)
```

```
## Warning: package 'tseries' was built under R version 4.4.3
```

```
## Registered S3 method overwritten by 'quantmod':
##   method            from
##   as.zoo.data.frame zoo
```

``` r
library(forecast)
```

```
## Warning: package 'forecast' was built under R version 4.4.3
```

``` r
library(tidyr)
```

```
## Warning: package 'tidyr' was built under R version 4.4.3
```

``` r
library(corrplot)
```

```
## Warning: package 'corrplot' was built under R version 4.4.3
```

```
## corrplot 0.95 loaded
```

``` r
library(tidyverse)
```

```
## Warning: package 'tidyverse' was built under R version 4.4.2
```

```
## Warning: package 'tibble' was built under R version 4.4.3
```

```
## Warning: package 'readr' was built under R version 4.4.2
```

```
## Warning: package 'purrr' was built under R version 4.4.3
```

```
## Warning: package 'stringr' was built under R version 4.4.3
```

```
## Warning: package 'forcats' was built under R version 4.4.3
```

```
## Warning: package 'lubridate' was built under R version 4.4.2
```

```
## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
## ✔ forcats   1.0.1     ✔ readr     2.1.5
## ✔ lubridate 1.9.4     ✔ stringr   1.5.2
## ✔ purrr     1.1.0     ✔ tibble    3.3.0
```

```
## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
## ✖ dplyr::filter() masks stats::filter()
## ✖ dplyr::lag()    masks stats::lag()
## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors
```

``` r
library(forcats)
library(prophet)
```

```
## Warning: package 'prophet' was built under R version 4.4.3
```

```
## Loading required package: Rcpp
```

```
## Warning: package 'Rcpp' was built under R version 4.4.3
```

```
## Loading required package: rlang
```

```
## Warning: package 'rlang' was built under R version 4.4.3
```

```
## 
## Attaching package: 'rlang'
## 
## The following objects are masked from 'package:purrr':
## 
##     %@%, flatten, flatten_chr, flatten_dbl, flatten_int, flatten_lgl,
##     flatten_raw, invoke, splice
```

## Exploración de la base de datos

### Estructura del dataset


``` r
# Vista general
head(df)
```

```
##                  date       p    T   Tpot  Tdew   rh VPmax VPact VPdef   sh
## 1 2020-01-01 00:10:00 1008.89 0.71 273.18 -1.33 86.1  6.43  5.54  0.89 3.42
## 2 2020-01-01 00:20:00 1008.76 0.75 273.22 -1.44 85.2  6.45  5.49  0.95 3.39
## 3 2020-01-01 00:30:00 1008.66 0.73 273.21 -1.48 85.1  6.44  5.48  0.96 3.39
## 4 2020-01-01 00:40:00 1008.64 0.37 272.86 -1.64 86.3  6.27  5.41  0.86 3.35
## 5 2020-01-01 00:50:00 1008.61 0.33 272.82 -1.50 87.4  6.26  5.47  0.79 3.38
## 6 2020-01-01 01:00:00 1008.44 0.34 272.84 -1.54 87.1  6.26  5.45  0.81 3.37
##   H2OC     rho   wv max..wv    wd rain raining SWDR PAR max..PAR  Tlog
## 1 5.49 1280.62 1.02    1.60 224.3    0       0    0   0        0 11.45
## 2 5.45 1280.33 0.43    0.84 206.8    0       0    0   0        0 11.51
## 3 5.43 1280.29 0.61    1.48 197.1    0       0    0   0        0 11.60
## 4 5.37 1281.97 1.11    1.48 206.4    0       0    0   0        0 11.70
## 5 5.42 1282.08 0.49    1.40 209.6    0       0    0   0        0 11.81
## 6 5.41 1281.84 0.63    1.32 188.0    0       0    0   0        0 11.91
```

``` r
# Dimensiones
dim(df)
```

```
## [1] 52696    21
```

``` r
# Estructura de los datos
str(df)
```

```
## 'data.frame':	52696 obs. of  21 variables:
##  $ date    : chr  "2020-01-01 00:10:00" "2020-01-01 00:20:00" "2020-01-01 00:30:00" "2020-01-01 00:40:00" ...
##  $ p       : num  1009 1009 1009 1009 1009 ...
##  $ T       : num  0.71 0.75 0.73 0.37 0.33 0.34 0.19 0.03 0.11 0.22 ...
##  $ Tpot    : num  273 273 273 273 273 ...
##  $ Tdew    : num  -1.33 -1.44 -1.48 -1.64 -1.5 -1.54 -1.65 -1.7 -1.61 -1.62 ...
##  $ rh      : num  86.1 85.2 85.1 86.3 87.4 87.1 87.4 88.1 88.1 87.4 ...
##  $ VPmax   : num  6.43 6.45 6.44 6.27 6.26 6.26 6.19 6.12 6.16 6.2 ...
##  $ VPact   : num  5.54 5.49 5.48 5.41 5.47 5.45 5.41 5.39 5.43 5.42 ...
##  $ VPdef   : num  0.89 0.95 0.96 0.86 0.79 0.81 0.78 0.73 0.73 0.78 ...
##  $ sh      : num  3.42 3.39 3.39 3.35 3.38 3.37 3.34 3.33 3.35 3.35 ...
##  $ H2OC    : num  5.49 5.45 5.43 5.37 5.42 5.41 5.37 5.35 5.38 5.38 ...
##  $ rho     : num  1281 1280 1280 1282 1282 ...
##  $ wv      : num  1.02 0.43 0.61 1.11 0.49 0.63 0.88 1.05 0.9 0.62 ...
##  $ max..wv : num  1.6 0.84 1.48 1.48 1.4 1.32 1.28 1.64 1.72 1.04 ...
##  $ wd      : num  224 207 197 206 210 ...
##  $ rain    : num  0 0 0 0 0 0 0 0 0 0 ...
##  $ raining : num  0 0 0 0 0 0 0 0 0 0 ...
##  $ SWDR    : num  0 0 0 0 0 0 0 0 0 0 ...
##  $ PAR     : num  0 0 0 0 0 0 0 0 0 0 ...
##  $ max..PAR: num  0 0 0 0 0 0 0 0 0 0 ...
##  $ Tlog    : num  11.4 11.5 11.6 11.7 11.8 ...
```

Se realiza la conversión de la columna date a formato fecha


``` r
df$date <- as.Date(df$date)
```

### Análisis de valores faltantes


``` r
colSums(is.na(df))
```

```
##     date        p        T     Tpot     Tdew       rh    VPmax    VPact 
##        0        0        0        0        0        0        0        0 
##    VPdef       sh     H2OC      rho       wv  max..wv       wd     rain 
##        0        0        0        0        0        0        0        0 
##  raining     SWDR      PAR max..PAR     Tlog 
##        0        0        0        0        0
```

### Estadísticos descriptivos por variable


``` r
summary(df)
```

```
##       date                  p                T              Tpot      
##  Min.   :2020-01-01   Min.   : 955.6   Min.   :-6.44   Min.   :266.2  
##  1st Qu.:2020-04-01   1st Qu.: 984.8   1st Qu.: 4.59   1st Qu.:278.6  
##  Median :2020-07-02   Median : 990.9   Median :10.23   Median :284.3  
##  Mean   :2020-07-01   Mean   : 990.0   Mean   :10.82   Mean   :284.8  
##  3rd Qu.:2020-10-01   3rd Qu.: 995.9   3rd Qu.:16.18   3rd Qu.:290.3  
##  Max.   :2021-01-01   Max.   :1020.1   Max.   :34.80   Max.   :309.1  
##       Tdew                rh             VPmax           VPact       
##  Min.   :-13.8100   Min.   : 21.16   Min.   : 3.77   Min.   : 2.090  
##  1st Qu.:  0.7775   1st Qu.: 58.82   1st Qu.: 8.48   1st Qu.: 6.460  
##  Median :  5.2600   Median : 75.40   Median :12.48   Median : 8.890  
##  Mean   :  5.4091   Mean   : 72.49   Mean   :14.49   Mean   : 9.677  
##  3rd Qu.:  9.7000   3rd Qu.: 87.90   3rd Qu.:18.42   3rd Qu.:12.050  
##  Max.   : 20.5000   Max.   :100.00   Max.   :55.67   Max.   :24.160  
##      VPdef             sh              H2OC             rho      
##  Min.   : 0.00   Min.   : 1.300   Min.   : 2.090   Min.   :1107  
##  1st Qu.: 1.17   1st Qu.: 4.070   1st Qu.: 6.530   1st Qu.:1184  
##  Median : 2.74   Median : 5.610   Median : 8.990   Median :1211  
##  Mean   : 4.81   Mean   : 6.111   Mean   : 9.782   Mean   :1211  
##  3rd Qu.: 6.44   3rd Qu.: 7.620   3rd Qu.:12.200   3rd Qu.:1237  
##  Max.   :42.10   Max.   :15.400   Max.   :24.530   Max.   :1319  
##        wv               max..wv             wd             rain         
##  Min.   :-9999.000   Min.   : 0.000   Min.   :  0.0   Min.   : 0.00000  
##  1st Qu.:    1.000   1st Qu.: 1.770   1st Qu.:141.1   1st Qu.: 0.00000  
##  Median :    1.770   Median : 3.000   Median :195.5   Median : 0.00000  
##  Mean   :    1.996   Mean   : 3.633   Mean   :176.9   Mean   : 0.01177  
##  3rd Qu.:    2.920   3rd Qu.: 4.850   3rd Qu.:226.7   3rd Qu.: 0.00000  
##  Max.   :   13.770   Max.   :22.900   Max.   :360.0   Max.   :11.20000  
##     raining            SWDR              PAR             max..PAR       
##  Min.   :  0.00   Min.   :   0.00   Min.   :   0.00   Min.   :-9999.00  
##  1st Qu.:  0.00   1st Qu.:   0.00   1st Qu.:   0.00   1st Qu.:    0.00  
##  Median :  0.00   Median :   2.82   Median :   9.67   Median :   13.12  
##  Mean   : 25.91   Mean   : 131.33   Mean   : 259.86   Mean   :  308.60  
##  3rd Qu.:  0.00   3rd Qu.: 182.90   3rd Qu.: 366.44   3rd Qu.:  434.26  
##  Max.   :600.00   Max.   :1115.29   Max.   :2131.76   Max.   : 2498.94  
##       Tlog      
##  Min.   : 6.90  
##  1st Qu.:15.24  
##  Median :20.44  
##  Mean   :21.52  
##  3rd Qu.:26.82  
##  Max.   :49.09
```

``` r
df %>%
  select(-date) %>%
  summarise(across(everything(),
                   list(media = mean,
                        sd = sd,
                        min = min,
                        max = max),
                   na.rm = TRUE))
```

```
## Warning: There was 1 warning in `summarise()`.
## ℹ In argument: `across(...)`.
## Caused by warning:
## ! The `...` argument of `across()` is deprecated as of dplyr 1.1.0.
## Supply arguments directly to `.fns` through an anonymous function instead.
## 
##   # Previously
##   across(a:b, mean, na.rm = TRUE)
## 
##   # Now
##   across(a:b, \(x) mean(x, na.rm = TRUE))
```

```
##    p_media     p_sd  p_min   p_max  T_media     T_sd T_min T_max Tpot_media
## 1 989.9892 9.207149 955.58 1020.07 10.81824 7.468671 -6.44  34.8   284.7969
##    Tpot_sd Tpot_min Tpot_max Tdew_media  Tdew_sd Tdew_min Tdew_max rh_media
## 1 7.616995   266.19   309.13   5.409105 5.956722   -13.81     20.5 72.48713
##      rh_sd rh_min rh_max VPmax_media VPmax_sd VPmax_min VPmax_max VPact_media
## 1 19.23026  21.16    100    14.48705  7.63296      3.77     55.67    9.676828
##   VPact_sd VPact_min VPact_max VPdef_media VPdef_sd VPdef_min VPdef_max
## 1 4.023504      2.09     24.16    4.810131  5.53932         0      42.1
##   sh_media    sh_sd sh_min sh_max H2OC_media  H2OC_sd H2OC_min H2OC_max
## 1 6.111159 2.561536    1.3   15.4   9.782341 4.082684     2.09    24.53
##   rho_media   rho_sd rho_min rho_max wv_media    wv_sd wv_min wv_max
## 1  1210.883 36.43022 1107.38 1318.52 1.995935 43.59693  -9999  13.77
##   max..wv_media max..wv_sd max..wv_min max..wv_max wd_media    wd_sd wd_min
## 1      3.632807   2.462467           0        22.9 176.8503 81.19484      0
##   wd_max rain_media   rain_sd rain_min rain_max raining_media raining_sd
## 1    360 0.01177319 0.1232892        0     11.2      25.90747   111.5034
##   raining_min raining_max SWDR_media  SWDR_sd SWDR_min SWDR_max PAR_media
## 1           0         600   131.3318 215.7351        0  1115.29  259.8634
##     PAR_sd PAR_min PAR_max max..PAR_media max..PAR_sd max..PAR_min max..PAR_max
## 1 422.7865       0 2131.76       308.6019    569.9568        -9999      2498.94
##   Tlog_media Tlog_sd Tlog_min Tlog_max
## 1   21.51521 7.79062      6.9    49.09
```

### Datos de la serie


``` r
# Primera fila
slice_head(df, n = 1)
```

```
##         date       p    T   Tpot  Tdew   rh VPmax VPact VPdef   sh H2OC     rho
## 1 2020-01-01 1008.89 0.71 273.18 -1.33 86.1  6.43  5.54  0.89 3.42 5.49 1280.62
##     wv max..wv    wd rain raining SWDR PAR max..PAR  Tlog
## 1 1.02     1.6 224.3    0       0    0   0        0 11.45
```


``` r
# Última fila
slice_tail(df, n = 1)
```

```
##         date      p    T   Tpot  Tdew   rh VPmax VPact VPdef   sh H2OC     rho
## 1 2021-01-01 978.24 2.01 276.89 -0.66 82.4  7.06  5.82  1.24 3.71 5.95 1235.71
##     wv max..wv    wd rain raining SWDR PAR max..PAR  Tlog
## 1 0.57    1.08 221.3    0       0    0   0        0 13.48
```

### Distribución y correlaciones


``` r
df %>%
  select(-date) %>%
  pivot_longer(cols = everything(),
               names_to = "variable",
               values_to = "valor") %>%
  ggplot(aes(valor)) +
  geom_histogram(bins = 30, fill = "steelblue") +
  facet_wrap(~variable, scales = "free") +
  theme_minimal()
```

<img src="index_files/figure-html/unnamed-chunk-9-1.png" width="672" />


``` r
# Correlación entre variables climáticas

matriz_cor <- cor(df %>% select(-date), use = "complete.obs")
corrplot(matriz_cor, method = "color", type = "upper")
```

<img src="index_files/figure-html/unnamed-chunk-10-1.png" width="672" />

# Analisis de series

| Componente | Qué muestra |
|--------------------------|----------------------------------------------|
| Serie original | Evolución completa con ruido |
| Promedio móvil | Suaviza la serie y revela la tendencia anual |
| Rezago | Muestra dependencia temporal (temperatura de hoy depende de la de ayer) |
| Estacionalidad | Patrón repetitivo semanal en el clima |

## Serie original (diaria)


``` r
# Promediar por día (en caso de que haya datos horarios)
daily <- df %>%
  group_by(date) %>%
  summarise(T = mean(T, na.rm = TRUE))

# Convertir a serie temporal (frecuencia diaria)
ts_T <- ts(daily$T, frequency = 7)  # 7 para capturar estacionalidad semanal
```




``` r
# Gráfico de la serie original
autoplot(ts_T) +
  ggtitle("Temperatura diaria") +
  xlab("Tiempo - Semanas") + ylab("Temperatura (°C)")+
  ylab("Temperatura (°C)") +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

<img src="index_files/figure-html/unnamed-chunk-13-1.png" width="672" />

## Promedio móvil (Media Móvil 7 días)


``` r
# Promedios móviles
daily$MA7 <- rollmean(daily$T, k = 7, fill = NA, align = "right")
daily$MA30 <- rollmean(daily$T, k = 30, fill = NA, align = "right")
```


``` r
ggplot(daily, aes(x = date)) +
  geom_line(aes(y = T, color = "Temperatura diaria"), size = 0.6) +
  geom_line(aes(y = MA7, color = "Media móvil 7 días"), size = 1) +
  geom_line(aes(y = MA30, color = "Media móvil 30 días"), size = 1) +
  labs(
    title = "Temperatura con Promedios Móviles",
    x = "Tiempo",
    y = "Temperatura (°C)",
    color = "Leyenda"
  ) +
  scale_color_manual(
    values = c(
      "Temperatura diaria" = "orange",
      "Media móvil 7 días" = "#4A90E2",
      "Media móvil 30 días" = "#003366"
    )
  ) +
  scale_x_date(
    date_breaks = "1 month",
    date_labels = "%b %Y"
  ) +
  theme_minimal() +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

```
## Warning: Using `size` aesthetic for lines was deprecated in ggplot2 3.4.0.
## ℹ Please use `linewidth` instead.
## This warning is displayed once every 8 hours.
## Call `lifecycle::last_lifecycle_warnings()` to see where this warning was
## generated.
```

```
## Warning: Removed 6 rows containing missing values or values outside the scale range
## (`geom_line()`).
```

```
## Warning: Removed 29 rows containing missing values or values outside the scale range
## (`geom_line()`).
```

<img src="index_files/figure-html/unnamed-chunk-15-1.png" width="100%" />

| Serie        | Qué muestra                                                  |
|-------------------------|-----------------------------------------------|
| T (original) | fluctuaciones reales día a día (ruido)                       |
| MA7          | tendencia suave a corto plazo, reduce variabilidad semanal   |
| MA30         | tendencia general del clima, eliminando ruido de corto plazo |

Con el promedio móvil se observa que la serie de temperatura presenta fluctuaciones diarias importantes, pero mantiene una tendencia más clara cuando se suaviza con ventanas móviles de 7 y 30 días. La MA7 revela variaciones semanales, mientras que la MA30 permite ver la tendencia de fondo eliminando gran parte del ruido diario, facilitando la detección de ciclos y patrones a mayor escala.

## Rezagos (Lag 30 días)


``` r
daily$T_lag1 <- lag(daily$T, 30)

ggplot(daily, aes(x = date)) +
  geom_line(aes(y = T, color = "Original"), alpha = 0.7, size = 0.8) +
  geom_line(aes(y = T_lag1, color = "Rezago (lag 30)"), alpha = 0.8, size = 0.8) +
  ggtitle("Temperatura vs Rezago 30 días") +
  ylab("Temperatura (°C)") +
  scale_color_manual(values = c("Original" = "orange", "Rezago (lag 30)" = "blue")) +
  scale_x_date(date_breaks = "1 months", date_labels = "%b %Y") +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

```
## Warning: Removed 30 rows containing missing values or values outside the scale range
## (`geom_line()`).
```

<img src="index_files/figure-html/unnamed-chunk-16-1.png" width="100%" />

La línea naranja representa los valores reales de temperatura día a día, mientras que la línea azul muestra la misma serie desplazada 30 días, es decir, con un rezago de un mes. Ambas curvas presentan un patrón estacional claro, con incrementos en verano y descensos en invierno. La similitud entre la serie original y su rezago confirma una fuerte dependencia temporal a 30 días, evidenciando autocorrelación en los datos. Este comportamiento indica que la temperatura sigue un patrón continuo y predecible a lo largo del tiempo, lo que es fundamental para entender su dinámica.

## Descomposición estacional


``` r
descomp <- decompose(ts_T, type = "additive")
```


``` r
autoplot(descomp) +
  labs(
    title = "Descomposición estacional aditiva (frecuencia semanal)",
    x = "Semanas",
    y = "Temperatura (°C)"
  ) +
  scale_x_continuous(
    breaks = seq(1, length(ts_T), by = 1),           # cada semana
    labels = seq(1, length(ts_T), by = 1)            # etiquetas semanales
  ) +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

```
## Scale for x is already present.
## Adding another scale for x, which will replace the existing scale.
```

<img src="index_files/figure-html/unnamed-chunk-18-1.png" width="100%" />

data → la serie original

trend → la tendencia a largo plazo

seasonal → los patrones que se repiten (por ejemplo, cada año o cada mes)

remainder → el ruido o variación aleatoria

La serie presenta un patrón estacional claro: las temperaturas aumentan progresivamente hacia los meses de verano y disminuyen en invierno, reflejando una tendencia anual marcada. La descomposición estacional aditiva permite separar tres componentes principales: la tendencia, que captura el aumento y disminución de la temperatura a lo largo del año; la estacionalidad, que refleja la repetición cíclica de estos comportamientos cada año; y el residuo, que presenta fluctuaciones pequeñas y sin patrón definido, indicando que la tendencia y la estacionalidad explican la mayor parte de la dinámica de la serie.

### Evaluación de estacionariedad


``` r
adf.test(ts_T)
```

```
## 
## 	Augmented Dickey-Fuller Test
## 
## data:  ts_T
## Dickey-Fuller = -1.4447, Lag order = 7, p-value = 0.8114
## alternative hypothesis: stationary
```

Si el p-value \> 0.05, no rechazamos la hipótesis nula → la serie no es estacionaria.

Si el p-value \< 0.05, sí es estacionaria.

Como el valor p (0.8114) es mayor que 0.05, no se rechaza la hipótesis nula, lo que indica que la serie **no es estacionaria**. Esto coincide con la presencia de una tendencia y estacionalidad observadas en los gráficos iniciales. En este caso, el resultado esperado es p-value alto, porque la temperatura muestra una clara tendencia anual. Por lo tanto, debemos aplicar alguna técnica para hacerla estacionaria.

## Variabilidad


``` r
# Convertir la fecha a clase Date (si aún no lo está)
df$date <- as.POSIXct(df$date)

# Agrupar por día y calcular media y sd diaria
variabilidad <- df %>%
  group_by(fecha = as.Date(date)) %>%
  summarise(media_T = mean(T, na.rm = TRUE),
            sd_T = sd(T, na.rm = TRUE))

# Graficar relación media vs. desviación estándar
ggplot(variabilidad, aes(x = media_T, y = sd_T)) +
  geom_point(color = "blue", alpha = 0.5) +
  geom_smooth(method = "lm", se = FALSE, color = "red") +
  ggtitle("Relación entre el nivel promedio y la variabilidad diaria de la temperatura") +
  xlab("Temperatura promedio (°C)") +
  ylab("Desviación estándar diaria (°C)")+
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

```
## `geom_smooth()` using formula = 'y ~ x'
```

```
## Warning: Removed 1 row containing non-finite outside the scale range
## (`stat_smooth()`).
```

```
## Warning: Removed 1 row containing missing values or values outside the scale range
## (`geom_point()`).
```

<img src="index_files/figure-html/unnamed-chunk-20-1.png" width="100%" />

El gráfico muestra la relación entre la temperatura promedio diaria y la variabilidad diaria de la temperatura, medida como desviación estándar. Se observa una tendencia positiva clara, reflejada en la línea de regresión, que indica que a medida que aumenta la temperatura promedio, también se incrementa la variabilidad térmica diaria. Lo que supone que en días más cálidos la fluctuación de temperatura dentro del día es mayor. A pesar de esta tendencia, la dispersión de los datos alrededor de la línea ajustada indica que otros factores influyen en la variabilidad, por lo que la relación no es determinista (*el resultado siempre es el mismo bajo las mismas condiciones*), sino estadística (*el resultado puede variar y se describe mediante probabilidades*). El análisis abarca un rango amplio de temperaturas promedio, desde valores cercanos a 0 °C hasta más de 25 °C, mostrando que esta dinámica es consistente en distintas condiciones térmicas.

## Transformaciones

### Comprobación de transformación Box-Cox


``` r
ts_T_BoxCox <- ts_T

BoxCox.lambda(ts_T_BoxCox)
```

```
## Warning in guerrero(x, lower, upper): Guerrero's method for selecting a Box-Cox
## parameter (lambda) is given for strictly positive data.
```

```
## [1] 1.078335
```

Si λ ≈ 1 → no es necesario transformar.

Si λ ≠ 1 (por ejemplo 0 o 0.5) → se recomienda aplicar BoxCox(ts_T, lambda).

Para determinar si era necesaria una transformación de escala (como logarítmica o Box-Cox), se analizó la relación entre el nivel promedio y la variabilidad de la serie de temperatura. El gráfico de dispersión entre la media diaria y la desviación estándar diaria muestra una relación casi horizontal, lo cual indica que la varianza permanece constante a lo largo del tiempo.

Asimismo, el cálculo del parámetro de transformación Box-Cox (λ ≈ 1) confirma que no es necesaria ninguna transformación adicional.

### Comprobación de transformación logaritmica


``` r
# Ajustar la serie para que todos los valores sean positivos
min_T <- min(daily$T, na.rm = TRUE)
daily$T_log <- log(daily$T - min_T + 1)
```


``` r
ggplot(daily, aes(x = date)) +
  geom_line(aes(y = T, color = "Original"), linewidth = 0.6) +
  geom_line(aes(y = T_log, color = "Logarítmica"), linewidth = 0.6) +
  labs(
    title = "Comparación entre serie original y transformación logarítmica",
    x = "Fecha",
    y = "Valor (Temperatura o Log)",
    color = "Serie"
  ) +
  scale_color_manual(values = c("Original" = "orange", "Logarítmica" = "red")) +
  theme_minimal()+
  scale_x_date(date_breaks = "1 months", date_labels = "%b %Y") +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

<img src="index_files/figure-html/unnamed-chunk-23-1.png" width="100%" />

Se evaluó la necesidad de aplicar una transformación logarítmica para estabilizar la variabilidad de la serie de temperatura. Dado que la variable incluye valores negativos, se aplicó un logaritmo desplazado (log(T − min(T) + 1)).

En la comparación visual entre la serie original y la logarítmica, se observa que la transformación reduce la escala general de los valores, pero no modifica de forma sustancial la estructura temporal ni las fluctuaciones relativas. Las oscilaciones permanecen estables a lo largo del tiempo, lo que indica que la varianza de la serie es aproximadamente constante.

Aunque la transformación logarítmica comprime los valores más altos, no es necesaria en este caso, ya que la variabilidad de la temperatura no depende del nivel promedio, y la serie mantiene una dispersión uniforme a lo largo del año.

## Diferenciación


``` r
# Primera diferenciación
ts_T_diff <- diff(ts_T)

# Prueba de estacionariedad sobre la serie diferenciada
adf.test(ts_T_diff)
```

```
## Warning in adf.test(ts_T_diff): p-value smaller than printed p-value
```

```
## 
## 	Augmented Dickey-Fuller Test
## 
## data:  ts_T_diff
## Dickey-Fuller = -10.016, Lag order = 7, p-value = 0.01
## alternative hypothesis: stationary
```

Si el p-value \> 0.05, no rechazamos la hipótesis nula → la serie no es estacionaria.

Si el p-value \< 0.05, sí es estacionaria.

El test ADF sobre la serie diferenciada arrojó un p-value = 0.01, permitiendo rechazar la hipótesis nula y concluyendo que la serie diferenciada **es estacionaria**.


``` r
daily$T_diff <- c(NA, diff(daily$T))

ggplot(daily, aes(x = date)) +
  geom_line(aes(y = T, color = "Original"), size = 0.8, alpha = 0.7) +
  geom_line(aes(y = T_diff, color = "Diferenciada (1er orden)"), size = 0.8, alpha = 0.8) +
  labs(
    title = "Comparación entre serie original y diferenciada",
    x = "Fecha", y = "Temperatura (°C)",
    color = "Serie"
  ) +
  scale_color_manual(values = c("Original" = "orange", "Diferenciada (1er orden)" = "#584")) +
  theme_minimal()+
  scale_x_date(date_breaks = "1 months", date_labels = "%b %Y") +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

```
## Warning: Removed 1 row containing missing values or values outside the scale range
## (`geom_line()`).
```

<img src="index_files/figure-html/unnamed-chunk-25-1.png" width="100%" />

La gráfica compara la temperatura original con la serie diferenciada de primer orden; mientras la serie original muestra una clara tendencia estacional, la serie diferenciada elimina esa tendencia y queda centrada alrededor de cero con variaciones más constantes, lo que indica que la diferenciación logra que la serie sea más estacionaria y adecuada para análisis y modelado.

## Conclusión

La **descomposición** de la serie de temperatura revela una tendencia anual y un patrón estacional claro, mientras que la prueba de **estacionariedad (ADF)** confirma que la serie original **no es estacionaria** debido a esta estructura. La **variabilidad** es constante a lo largo del tiempo, lo que **descarta** la necesidad de transformaciones como **Box-Cox** o **logarítmicas** para estabilizar la varianza. Sin embargo, la **diferenciación** de primer orden resulta necesaria y efectiva para eliminar la tendencia y estacionalidad, logrando una serie **estacionaria** apta para modelado. Por tanto, solo se aplica **diferenciación** para controlar la tendencia, mientras que las **otras transformaciones no son necesaria*s*** dado el comportamiento observado de la serie.

# Modelos de pronóstico

## Suavizamiento exponencial

El suavizamiento exponencial es una técnica de pronóstico utilizada para reducir la variabilidad aleatoria de una serie temporal. Su principio se basa en asignar mayores ponderaciones a las observaciones más recientes, lo que permite que el modelo se adapte rápidamente a los cambios en la tendencia o en los patrones estacionales. Existen tres versiones principales del método: el suavizamiento simple, que modela únicamente el nivel de la serie; el método de Holt, que incorpora la tendencia; y el modelo Holt-Winters, que además considera la estacionalidad. Esta metodología resulta especialmente útil en series meteorológicas, donde los patrones de variación suelen presentar componentes tanto tendenciales como estacionales.

### Suavizamiento exponencial simple


``` r
library(forecast)

n <- length(ts_T)

# 30 días para test
train <- ts_T[1:(n - 30)]
test  <- ts_T[(n - 29):n]

# Serie temporal de entrenamiento
ts_train <- ts(train, frequency = 7, start = 1)

# Modelo SES con horizonte de 30 días
ses_T <- ses(ts_train, h = 30)

# Gráfico
autoplot(ses_T) +
  ggtitle("Pronóstico de temperatura - Suavizamiento Exponencial Simple") +
  xlab("Tiempo") + ylab("Temperatura (°C)") +
  theme_minimal()
```

<img src="index_files/figure-html/unnamed-chunk-26-1.png" width="672" />

En el gráfico, se observa que el modelo genera una línea suavizada que atenúa las fluctuaciones de corto plazo y refleja el comportamiento promedio de la temperatura en el tiempo. Sin embargo, al tratarse de un método que solo considera el nivel de la serie, no logra capturar de manera adecuada las variaciones estacionales ni las tendencias más prolongadas. El pronóstico tiende hacia un valor constante, mientras que las bandas de color azul representan el aumento de la incertidumbre a medida que se proyectan más periodos hacia el futuro.

#### Evaluación del modelo


``` r
Box.test(residuals(ses_T), lag = 20, type = "Ljung-Box")
```

```
## 
## 	Box-Ljung test
## 
## data:  residuals(ses_T)
## X-squared = 47.434, df = 20, p-value = 0.0005105
```

Se aplicó la prueba de Box-Ljung a los residuos del modelo de suavizamiento exponencial simple (SES) con el fin de verificar si existía autocorrelación en los errores del ajuste.

-   Estadístico X² = 47.434: mide el grado de desviación de los residuos respecto al comportamiento esperado bajo independencia. Un valor elevado indica la presencia de correlación entre los errores en distintos rezagos.

-   Grados de libertad = 20: corresponden al número de rezagos considerados en la prueba.

-   Valor p = 0.0005105: representa la probabilidad de obtener un estadístico igual o mayor al observado bajo la hipótesis de independencia.

Dado que el valor p es menor a 0.05, se **rechaza la hipótesis nula** de independencia de los residuos. Esto implica que el modelo SES no logra eliminar completamente la autocorrelación, es decir, aún quedan patrones temporales sin explicar.

Aunque el suavizamiento exponencial simple proporciona un ajuste razonable al capturar el nivel general de la serie, no describe de manera adecuada la estructura temporal completa.

### Suavizamiento exponencial doble (Holt)


``` r
# --- División de los datos ---
n <- length(ts_T)

# 30 días para test
train <- ts_T[1:(n - 30)]
test  <- ts_T[(n - 29):n]

# Serie temporal de entrenamiento
ts_train <- ts(train, frequency = 7, start = 1)

# --- Modelo Holt sobre entrenamiento ---
holt_T <- holt(ts_train, h = 30)

# --- Gráfico del pronóstico ---
autoplot(holt_T) +
  ggtitle("Pronóstico de temperatura - Modelo Holt (Suavizamiento Exponencial Doble)") +
  xlab("Tiempo") + ylab("Temperatura (°C)") +
  theme_minimal()
```

<img src="index_files/figure-html/unnamed-chunk-28-1.png" width="672" />

El gráfico presenta la proyección de la temperatura diaria mediante el método de suavizamiento exponencial doble de Holt, el cual incorpora tanto el nivel como la tendencia de la serie temporal. Se aprecia que el modelo reproduce de forma adecuada las fluctuaciones observadas en los datos históricos, capturando el aumento progresivo y la posterior disminución de la temperatura. En la zona de pronóstico, el intervalo de confianza se amplía gradualmente, lo que indica un incremento en la incertidumbre de las estimaciones a medida que se avanza en el horizonte temporal.

#### Evaluación del modelo


``` r
Box.test(residuals(holt_T), lag = 20, type = "Ljung-Box")
```

```
## 
## 	Box-Ljung test
## 
## data:  residuals(holt_T)
## X-squared = 47.399, df = 20, p-value = 0.0005161
```

Se aplicó la prueba de Box-Ljung a los residuos del modelo de suavizamiento exponencial doble de Holt para evaluar si los errores presentaban autocorrelación.

-   Estadístico X² = 47.399: mide cuánto difieren los residuos del comportamiento esperado bajo independencia. Un valor elevado sugiere que aún existe correlación entre los errores en distintos rezagos.

-   Grados de libertad = 20: corresponden al número de rezagos considerados en la prueba.

-   Valor p = 0.0005161: indica la probabilidad de observar un estadístico tan grande si los residuos fueran realmente independientes.

Dado que el valor p es menor a 0.05, **se rechaza la hipótesis nula** de independencia, concluyéndose que los residuos mantienen cierto grado de autocorrelación.

Aunque el modelo de Holt mejora el ajuste respecto al suavizamiento exponencial simple al incorporar la tendencia, no logra eliminar completamente la dependencia temporal.

## Holt-Winters

El modelo Holt-Winters se aplicó a la variable de temperatura diaria con el propósito de identificar y proyectar los patrones de comportamiento presentes en la serie. Este método resulta útil ya que la temperatura muestra variaciones tanto de tendencia como de estacionalidad a lo largo del tiempo. Mediante el suavizado exponencial triple que ofrece Holt-Winters, es posible capturar estos cambios y generar pronósticos más precisos. La ejecución de HoltWinters permite ajustar automáticamente los parámetros de nivel, tendencia y estacionalidad, adaptando el modelo a la dinámica propia de la serie climática analizada con los valores optimos.


``` r
# longitud total
n <- length(ts_T)

# 30 días para test
train <- ts_T[1:(n - 30)]
test  <- ts_T[(n - 29):n]

# convertir el set de entrenamiento en serie temporal
ts_train <- ts(train, frequency = 7, start = 1)

hw_T <- HoltWinters(ts_train)
```

```
## Warning in HoltWinters(ts_train): optimization difficulties: ERROR:
## ABNORMAL_TERMINATION_IN_LNSRCH
```

``` r
pred_hw <- forecast(hw_T, h = 30)
```

### Ajuste del modelo


``` r
hw_T
```

```
## Holt-Winters exponential smoothing with trend and additive seasonal component.
## 
## Call:
## HoltWinters(x = ts_train)
## 
## Smoothing parameters:
##  alpha: 0.9112976
##  beta : 0.006339951
##  gamma: 1
## 
## Coefficients:
##           [,1]
## a   0.66183592
## b  -0.02106889
## s1 -1.37299045
## s2 -1.36918936
## s3 -0.79192769
## s4 -0.27090805
## s5 -0.66941855
## s6 -1.23460214
## s7 -0.62572481
```

*α (alpha)* → controla cuánto peso se da a los valores más recientes en el nivel de la serie.

-   alpha = 0.91 → el modelo da mucho peso a los valores recientes, lo que indica que la temperatura cambia rápido y las observaciones nuevas son más informativas

*β (beta)* → controla cuánto se suaviza la tendencia (si la temperatura sube o baja con el tiempo).

-   beta = 0.0063 → la tendencia cambia lentamente; el modelo considera que la dirección general (subida/bajada) es estable.

*γ (gamma)* → controla el ajuste de la estacionalidad (los patrones repetitivos, por ejemplo, diarios o semanales).

-   gamma = 1 → la estacionalidad varía mucho y el modelo la ajusta completamente a los valores más recientes.


``` r
# Gráfico del ajuste
plot(hw_T, main = "Ajuste del modelo Holt-Winters", ylab = "Temperatura (°C)", xlab = "Semanas")
```

<img src="index_files/figure-html/unnamed-chunk-32-1.png" width="100%" />

El modelo Holt-Winters reproduce adecuadamente la tendencia y la estacionalidad general de la temperatura semanal. Sin embargo, aunque visualmente el ajuste parece bueno, las pruebas de independencia de los residuos (Box-Ljung) indican que aún existen patrones no explicados por completo. Esto sugiere que el modelo describe bien el comportamiento global, pero podría mejorarse para capturar dependencias temporales más finas.


``` r
# ajustar con forecast::hw sobre ts_train
hw_forecast_obj <- hw(ts_train, seasonal = "additive", h = 30)

# autoplot con estilo idéntico a ses/holt
autoplot(hw_forecast_obj) +
  ggtitle("Pronóstico - Holt-Winters (forecast::hw)") +
  xlab("Tiempo") + ylab("Temperatura (°C)") +
  theme_minimal()
```

<img src="index_files/figure-html/unnamed-chunk-33-1.png" width="100%" />

El gráfico de pronóstico muestra la evolución prevista de la temperatura para las semanas siguientes al periodo observado, junto con los intervalos de confianza que reflejan la incertidumbre inherente a las predicciones. Esto permite visualizar no solo la tendencia esperada, sino también el rango probable en el que podrían encontrarse los valores futuros, facilitando la toma de decisiones informadas basadas en las condiciones climáticas proyectadas.

-   La línea negra representa la serie temporal histórica de temperaturas observadas.

-   La línea azul muestra el pronóstico de temperaturas para un periodo futuro (las semanas siguientes a los datos observados).

-   Las áreas sombreadas (gris claro y gris oscuro) representan los intervalos de confianza o incertidumbre del pronóstico, indicando un rango probable en el que podrían caer los valores futuros con diferentes niveles de confianza (por ejemplo, 80% y 95%).

### Interpretación de resultados


``` r
checkresiduals(hw_T, main = "Pronóstico de temperatura con Holt-Winters")
```

<img src="index_files/figure-html/unnamed-chunk-34-1.png" width="672" />

```
## 
## 	Ljung-Box test
## 
## data:  Residuals from HoltWinters
## Q* = 87.275, df = 14, p-value = 1.238e-12
## 
## Model df: 0.   Total lags used: 14
```

El gráfico permite evaluar la calidad del ajuste del modelo Holt-Winters a través de los residuos (observado – ajustado).

-   Primera gráfica (superior) se observa la serie de residuos a lo largo del tiempo, lo que permite identificar patrones o tendencias no capturados por el modelo. Se observa una serie de valores que suben y bajan alrededor de cero, lo cual es bueno porque los residuos deben centrarse en cero. No parece haber un patrón fuerte visible, lo que indica que el modelo capturó bien la mayoría de la estructura de la serie.

-   Segunda gráfica (inferior izquierda) muestra la función de autocorrelación (ACF) de los residuos, que ayuda a detectar si existen dependencias temporales; idealmente, las autocorrelaciones deberían estar dentro de los límites de confianza, indicando independencia. La mayoría de las barras están dentro de los límites azules, excepto algunas pequeñas. Lo cual indica que la mayoría de los residuos no están correlacionados, es decir, el modelo explicó bien la dependencia temporal.

-   Tercera gráfica, el histograma (inferior derecha) muestra la distribución de los residuos comparada con una distribución normal, para verificar si se comportan de manera aleatoria y con varianza constante. La forma del histograma se acerca bastante a la curva normal, lo que indica que los residuos están distribuidos de forma razonablemente aleatoria y sin sesgo.

### Evaluación del modelo

Para evaluar la independencia de los residuos se aplicó la prueba de Ljung-Box mediante la función checkresiduals(), la cual ajusta automáticamente los grados de libertad según los parámetros estimados del modelo Holt-Winters y selecciona un número apropiado de rezagos, lo que proporciona una verificación más robusta y evita sesgos en la detección de autocorrelación.

Estadístico Q\* = 87.275, que mide el grado de desviación de los residuos respecto al comportamiento esperado de una serie independiente.

Grados de libertad (df) = 14, correspondientes al número de rezagos considerados en la prueba.

Valor p = 1.238e-12, extremadamente bajo, lo que indica una probabilidad prácticamente nula de que los residuos sean independientes.

Dado que el valor p \< 0.05, se rechaza la hipótesis nula de independencia de los residuos, lo que evidencia que aún existen patrones temporales no explicados por el modelo. En otras palabras, el modelo no logra eliminar completamente la autocorrelación, sugiriendo que la estructura temporal de los datos no está totalmente capturada.

## Comparación de los modelos de pronostico SES (Simple), Holt (Doble), Holt-Winters (Triple)




``` r
# --- Calcular la longitud mínima ---
len_min <- min(
  length(fitted(ses_T)),
  length(fitted(holt_T)),
  nrow(hw_T$fitted)
)

# --- Tomar solo los últimos len_min valores de cada uno ---
comparacion <- data.frame(
  Fecha = tail(time(ts_train), len_min),
  Real  = tail(as.numeric(ts_train), len_min),
  SES   = tail(as.numeric(fitted(ses_T)), len_min),
  Holt  = tail(as.numeric(fitted(holt_T)), len_min),
  HW    = tail(as.numeric(hw_T$fitted[, "xhat"]), len_min)
)

# --- Pasar a formato largo para graficar ---
comparacion_long <- comparacion %>%
  tidyr::pivot_longer(cols = c(SES, Holt, HW),
                      names_to = "Modelo",
                      values_to = "Valor")

# --- Gráfico final ---
ggplot(comparacion_long, aes(x = Fecha)) +
  geom_line(aes(y = Real, color = "Real"), size = 0.8) +
  geom_line(aes(y = Valor, color = Modelo), linetype = "dashed", size = 0.7) +
  scale_color_manual(values = c(
    "Real" = "gray40",
    "SES"  = "blue",
    "Holt" = "green3",
    "HW"   = "red3"
  )) +
  labs(title = "Comparación de modelos de suavizamiento exponencial",
       x = "Tiempo", y = "Temperatura (°C)", color = "Serie / Modelo") +
  theme_minimal()
```

<img src="index_files/figure-html/unnamed-chunk-36-1.png" width="672" />


``` r
# --- SES ---
pred_ses <- forecast(ses_T, h = 30)
accuracy(pred_ses)
```

```
##                       ME     RMSE    MAE       MPE     MAPE      MASE
## Training set 0.001648273 2.458355 1.8797 -14.47207 38.45845 0.5151859
##                    ACF1
## Training set 0.07553811
```

``` r
# --- Holt ---
pred_holt <- forecast(holt_T, h = 30)
accuracy(pred_holt)
```

```
##                        ME     RMSE      MAE       MPE     MAPE      MASE
## Training set -0.001294208 2.458481 1.880005 -14.57713 38.53407 0.5152693
##                    ACF1
## Training set 0.07551587
```

``` r
# --- Holt-Winters ---
pred_hw <- forecast(hw_T, h = 30)
accuracy(pred_hw)
```

```
##                      ME     RMSE      MAE       MPE     MAPE      MASE
## Training set -0.2164117 2.697446 2.129923 -23.43468 50.62977 0.5837667
##                   ACF1
## Training set 0.1730374
```

| **Métrica** | **SES (Simple)** | **Holt (Doble)** | **Holt-Winters (Triple)** | **Interpretación** |
|-------------|-------------|-------------|-------------|--------------------|
| **ME** | 0.0069 | 0.0491 | -0.2164 | HW presenta ligera subestimación; los otros están casi sin sesgo. |
| **RMSE** | 2.4245 | 2.4294 | 2.6974 | SES y Holt muestran menor error cuadrático medio que HW. |
| **MAE** | 1.8350 | 1.8388 | 2.1299 | SES y Holt tienen errores absolutos más bajos. |
| **MPE (%)** | -6.16 | -5.10 | -23.43 | HW subestima con mayor sesgo promedio. |
| **MAPE (%)** | 45.92 | 45.09 | 50.63 | SES y Holt presentan mejor precisión relativa. |
| **MASE** | 0.5161 | 0.5172 | 0.5838 | Todos mejoran al modelo ingenuo; SES es el más eficiente. |
| **ACF1** | 0.0839 | 0.0844 | 0.1730 | SES y Holt tienen errores menos autocorrelacionados que HW. |

El modelo de suavizamiento exponencial simple (SES) mantiene el mejor desempeño general, con los menores valores de error (RMSE y MAE) y la menor autocorrelación residual, lo que indica un ajuste adecuado sin patrones sistemáticos no explicados. Esto sugiere que la serie presenta un comportamiento estable, sin tendencia ni estacionalidad significativa, por lo que un modelo simple resulta suficiente.

El modelo de Holt, que incorpora una tendencia, ofrece resultados prácticamente iguales al SES, confirmando que la tendencia no tiene un peso relevante en la dinámica de la serie.

Por el contrario, el modelo Holt-Winters muestra un deterioro del ajuste: mayor error (RMSE, MAE) y mayor correlación en los residuos, indicando sobreajuste. Esto se debe a que el componente estacional no encuentra una estructura periódica clara en los datos diarios de temperatura analizados.

Los resultados evidencian que un modelo simple (SES) es el más adecuado para representar y pronosticar el comportamiento de esta serie temporal.

# Modelos estacionarios

En este capítulo se analiza cómo preparar y modelar series de tiempo bajo el supuesto de estacionariedad. Primero se utiliza una regresión lineal con la variable tiempo para capturar posibles tendencias. Luego, se transforma la serie —por ejemplo mediante diferenciación hasta que la media, la varianza y la estructura de autocovarianza se consideran constantes en el tiempo. A partir de esta serie estacionaria se ajusta un modelo ARIMA que permite predecir valores futuros, cumpliendo con los pasos de identificación, estimación, diagnóstico y pronóstico.

## Uso de la variable tiempo en un modelo lineal

En este fragmento se crea una variable temporal t que representa el número de días transcurridos desde el inicio de los registros, lo que permite incorporar el componente del tiempo en el análisis. Luego se ajusta un **modelo lineal simple** lm(T \~ t) para estimar la tendencia de la variable de temperatura (T) a lo largo del tiempo. Finalmente, se calcula la predicción de esa tendencia mediante predict(), generando la variable T_pred, que contiene los valores ajustados del modelo. Este procedimiento permite identificar y modelar la tendencia lineal antes de aplicar transformaciones o verificar la estacionariedad de la serie.


``` r
daily <- daily %>%
  mutate(t = as.numeric(date - min(date)) + 1)  # variable tiempo

lm_trend <- lm(T ~ t, data = daily)
summary(lm_trend)
```

```
## 
## Call:
## lm(formula = T ~ t, data = daily)
## 
## Residuals:
##     Min      1Q  Median      3Q     Max 
## -12.827  -5.081   0.034   4.901  15.704 
## 
## Coefficients:
##             Estimate Std. Error t value Pr(>|t|)    
## (Intercept) 8.951724   0.694955   12.88  < 2e-16 ***
## t           0.010017   0.003273    3.06  0.00237 ** 
## ---
## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
## 
## Residual standard error: 6.643 on 365 degrees of freedom
## Multiple R-squared:  0.02502,	Adjusted R-squared:  0.02235 
## F-statistic: 9.366 on 1 and 365 DF,  p-value: 0.002375
```

``` r
daily <- daily %>% mutate(T_pred = predict(lm_trend, newdata = daily))
```

El gráfico muestra cómo evoluciona la temperatura diaria durante el año 2020, con la línea naranja representando las observaciones reales y una línea azul punteada que muestra la tendencia lineal ajustada. Se aprecia una variabilidad considerable en la temperatura que va de niveles bajos al inicio del año a niveles más altos hacia la mitad, seguida de un descenso hacia el final del año. La línea de tendencia sugiere un ligero incremento promedio en la temperatura a lo largo del año, pero está claro que dicho ajuste lineal no captura las fluctuaciones pronunciadas que se observan por ejemplo, los máximos alrededor de los meses de verano y la bajada posterior en otoño. Esto indica que, aunque hay una tendencia ascendente, el comportamiento diario de la temperatura involucra patrones más complejos que solo un cambio lineal con el tiempo. Por tanto, para modelar esta serie con precisión, será necesario incluir transformaciones que permitan capturar variabilidad, estaciones u otras dinámicas, antes de aplicar un modelo que asuma estacionariedad.


``` r
ggplot(daily, aes(x = date)) +
  geom_line(aes(y = T), colour = "orange", size = 0.6) +
  geom_line(aes(y = T_pred), colour = "blue", linetype = "dashed", size = 0.8) +
  labs(title = "Temperatura diaria y tendencia lineal",
       x = "Fecha", y = "Temperatura (°C)") +
  scale_x_date(date_breaks = "1 month", date_labels = "%b %Y") +
  theme_minimal() +
  theme(axis.text.x = element_text(angle = 90, hjust = 1),
        plot.title = element_text(hjust = 0.5, face = "bold"))
```

<img src="index_files/figure-html/unnamed-chunk-39-1.png" width="672" />

## Ajuste de datos estacionarios

En esta sección se realizó una división cronológica de la serie temporal para separar el conjunto de entrenamiento y el de prueba. La variable n representa la longitud total de la serie ts_T, mientras que h=30 indica que los últimos 30 días de observaciones serán usados como conjunto de prueba.


``` r
n <- length(ts_T)
h <- 30  # horizonte de test: últimos 30 días (ajusta según tu caso)
train_ts <- ts_T[1:(n - h)]
test_ts  <- ts_T[(n - h + 1):n]
```

Se aplicó la prueba de raíz unitaria de **Augmented Dickey‑Fuller test (ADF)** sobre la serie de entrenamiento. El estadístico resultó en –1.2308 con un **p‑valor=0.9004**, lo que significa que **no se puede rechazar la hipótesis nula** de raíz unitaria y, por tanto, **la serie no es estacionaria** en su nivel.

### ADF - (Dickey-Fuller Test)


``` r
# Verificar estacionariedad en la serie de entrenamiento

adf_orig <- adf.test(train_ts, alternative = "stationary")
adf_orig
```

```
## 
## 	Augmented Dickey-Fuller Test
## 
## data:  train_ts
## Dickey-Fuller = -1.2308, Lag order = 6, p-value = 0.9004
## alternative hypothesis: stationary
```

A continuación, se aplicó la función ndiffs() que determinó que era necesario una **diferenciación** (d=1). Tras realizar la primera diferencia, se repitió la prueba ADF sobre la serie diferenciada, obteniéndose un valor de –9.8415 y un **p‑valor\<0.01**, lo cual indica que ahora sí **se rechaza la hipótesis nula** y se concluye que **la serie diferenciada es estacionaria**.

Este hallazgo confirma que la transformación mediante diferenciación fue necesaria y efectiva para preparar la serie antes del ajuste del modelo ARIMA.


``` r
# Número de diferencias necesarias

nd <- ndiffs(train_ts)
nd  # usualmente 1 o más
```

```
## [1] 1
```

``` r
# Diferenciación

train_diff <- diff(train_ts, differences = nd)

# Verificar estacionariedad después de diferenciar

adf_diff <- adf.test(train_diff, alternative = "stationary")
```

```
## Warning in adf.test(train_diff, alternative = "stationary"): p-value smaller
## than printed p-value
```

``` r
adf_diff
```

```
## 
## 	Augmented Dickey-Fuller Test
## 
## data:  train_diff
## Dickey-Fuller = -9.8415, Lag order = 6, p-value = 0.01
## alternative hypothesis: stationary
```

### ACF - (Autocorrelation Function)

El gráfico ACF de la serie diferenciada de temperatura muestra cómo se comportan las autocorrelaciones de la serie después de aplicar una diferencia para eliminar tendencia. En él se observa que, salvo el rezago 0 que siempre es 1, los valores de autocorrelación en los rezagos posteriores se mantienen dentro de las bandas de confianza (líneas azules), lo que indica ausencia de correlaciones significativas y, por tanto, evidencia de estacionariedad. Esto coincide con el resultado del test ADF (p-valor \< 0.01), confirmando que una sola diferenciación fue suficiente para estabilizar la media y eliminar la dependencia temporal, dejando la serie lista para el ajuste del modelo ARIMA.


``` r
# Gráfico de ACF para la serie diferenciada

acf(train_diff, main = "ACF: serie diferenciada de temperatura")
```

<img src="index_files/figure-html/unnamed-chunk-43-1.png" width="672" />

### PACF - (Partial Autocorrelation Function)

El gráfico PACF de la serie diferenciada de temperatura muestra las autocorrelaciones parciales en distintos rezagos una vez eliminada la tendencia. Se observa que la mayoría de los valores se mantienen dentro de las bandas de confianza, con algunos picos aislados cercanos al rezago 2, pero sin un patrón claro de corte o decrecimiento sistemático. Esto indica que, tras la diferenciación, la serie no presenta correlaciones parciales significativas ni estructura autorregresiva fuerte, lo que confirma que la serie se estabilizó adecuadamente.


``` r
# Gráfico de PACF para la serie diferenciada

pacf(train_diff, main = "PACF: serie diferenciada de temperatura")
```

<img src="index_files/figure-html/unnamed-chunk-44-1.png" width="672" />

Este comportamiento sugiere que el componente AR del modelo ARIMA debe ser de bajo orden, coherente con el ajuste final obtenido de un ARIMA(2,1,3).

| **Componente** | **Símbolo** | **Valor (p,d,q)** | **Descripción** |
|-------------|-------------|-------------|----------------------------------|
| Autorregresivo | p | 2 | Usa los dos valores previos de la serie diferenciada. |
| Diferenciación | d | 1 | Elimina la tendencia para hacer la serie estacionaria. |
| Media móvil | q | 3 | Usa los errores de los tres periodos anteriores. |

## ARIMA

El código ajusta un modelo ARIMA(2,1,3) sobre la serie temporal de entrenamiento train_ts usando la función auto.arima(), que identifica automáticamente los mejores parámetros de orden autorregresivo (p=2), diferenciación (d=1) y media móvil (q=3) con base en criterios estadísticos como el AIC. El resumen del modelo muestra los coeficientes estimados para las componentes AR y MA junto con sus errores estándar, además de los indicadores de ajuste (sigma², log-likelihood, AIC, AICc y BIC). Posteriormente, con forecast(model_arima, h = h), se genera el pronóstico para el horizonte h definido. Las métricas del conjunto de entrenamiento ME, RMSE, MAE, MAPE y MASE permiten evaluar la precisión del modelo, evidenciando un error promedio (RMSE) de 2.27 y una media de errores cercana a cero, lo que sugiere un ajuste razonablemente equilibrado sin sesgos sistemáticos en las predicciones.

### Modelado

En este código se ajustan dos modelos ARIMA para la serie de entrenamiento. El primero se obtiene con la función auto.arima(), que selecciona automáticamente los mejores parámetros del modelo según criterios estadísticos. El segundo se ajusta de forma manual como ARIMA(2,1,3) para comparar resultados. Finalmente, con forecast() se genera el pronóstico sobre el conjunto de prueba usando el modelo automático.


``` r
# Ajuste del modelo ARIMA sobre la serie de entrenamiento
# Modelo automatico:
model_arima <- auto.arima(train_ts, d = nd)

summary(model_arima)
```

```
## Series: train_ts 
## ARIMA(2,1,3) 
## 
## Coefficients:
##          ar1     ar2      ma1      ma2      ma3
##       0.1406  0.0643  -0.1489  -0.3908  -0.2020
## s.e.  0.4201  0.2236   0.4169   0.2226   0.1529
## 
## sigma^2 = 5.261:  log likelihood = -753.48
## AIC=1518.97   AICc=1519.22   BIC=1541.87
## 
## Training set error measures:
##                      ME     RMSE     MAE       MPE   MAPE     MASE         ACF1
## Training set 0.01271318 2.273215 1.74024 -23.58636 44.331 0.923087 -0.001520511
```

``` r
# Modelo manual
model_arima_manual <- Arima(train_ts, order = c(2,1,3))

summary(model_arima_manual)
```

```
## Series: train_ts 
## ARIMA(2,1,3) 
## 
## Coefficients:
##          ar1     ar2      ma1      ma2      ma3
##       0.1406  0.0643  -0.1489  -0.3908  -0.2020
## s.e.  0.4201  0.2236   0.4169   0.2226   0.1529
## 
## sigma^2 = 5.261:  log likelihood = -753.48
## AIC=1518.97   AICc=1519.22   BIC=1541.87
## 
## Training set error measures:
##                      ME     RMSE     MAE       MPE   MAPE     MASE         ACF1
## Training set 0.01271318 2.273215 1.74024 -23.58636 44.331 0.923087 -0.001520511
```

``` r
# Pronóstico para el conjunto de prueba

fc <- forecast(model_arima, h = h)
```

| Parámetro | Estimado | Error estándar | Interpretación |
|------------|------------|------------|-------------------------------------|
| ar1 | 0.1406 | 0.4201 | Baja influencia del primer rezago. |
| ar2 | 0.0643 | 0.2236 | Efecto del segundo rezago también débil. |
| ma1 | -0.1489 | 0.4169 | Primer término de media móvil poco significativo. |
| ma2 | -0.3908 | 0.2226 | Segundo término MA con influencia moderada. |
| ma3 | -0.2020 | 0.1529 | Tercer término con leve efecto correctivo de ruido. |



### Resultado obtenidos

La gráfica muestra la comparación entre los valores reales de temperatura y el pronóstico obtenido con el modelo **ARIMA** (2,1,3). La línea negra representa los datos históricos utilizados para el entrenamiento, mientras que la línea roja corresponde a los valores observados en el conjunto de prueba. La franja azul ilustra los intervalos de confianza del pronóstico, indicando el rango de incertidumbre asociado a las predicciones. Se observa que el modelo logra seguir la tendencia general de la serie, capturando las variaciones principales de la temperatura, aunque con una leve desviación en algunos puntos del periodo proyectado. Esto sugiere que el modelo tiene un desempeño adecuado para estimar la dinámica temporal, aunque podría mejorarse en la precisión de los valores puntuales.


``` r
autoplot(fc, series = "Pronóstico") +
  autolayer(test_ts, series = "Datos reales") +
  labs(title = "Pronóstico vs Datos reales",
       x = "Tiempo", y = "Temperatura (°C)") +
  scale_colour_manual(values = c("Pronóstico" = "blue", "Datos reales" = "red")) +
  theme_minimal() +
  theme(legend.position = "top",
        legend.title = element_blank())
```

<img src="index_files/figure-html/unnamed-chunk-47-1.png" width="672" />

### Evaluación del modelo


``` r
# Evaluación del pronóstico

accuracy(fc, test_ts)
```

```
##                      ME     RMSE      MAE       MPE     MAPE      MASE
## Training set 0.01271318 2.273215 1.740240 -23.58636  44.3310 0.9230870
## Test set     1.08440135 2.760561 1.803819 148.84637 180.4588 0.9568119
##                      ACF1 Theil's U
## Training set -0.001520511        NA
## Test set      0.676398039  1.464713
```

Los resultados del comando accuracy (fc, test_ts) muestran las métricas de desempeño del modelo ARIMA(2,1,3) tanto para el conjunto de entrenamiento como para el de prueba. En el entrenamiento, los errores fueron bajos (RMSE = 2.27, MAE = 1.74) y el sesgo medio (ME ≈ 0) indica que el modelo no presenta una tendencia sistemática a sobrestimar o subestimar los valores. El MAPE = 44.33% refleja un nivel de error moderado en la fase de ajuste, mientras que el MASE = 0.92 sugiere que el modelo mejora ligeramente frente a un pronóstico ingenuo. En el conjunto de prueba, los errores aumentan (RMSE = 2.76, MAE = 1.80), lo que es esperado por tratarse de datos no vistos. Sin embargo, el MAPE = 180.46% y el MPE = 148.85% evidencian una sobreestimación considerable de las temperaturas reales, indicando que el modelo pierde precisión fuera del rango de entrenamiento. En general, el ARIMA capta la tendencia de la serie, pero presenta una menor capacidad predictiva en los valores futuros, lo que sugiere revisar el orden del modelo o incorporar factores adicionales para mejorar su desempeño.

#### Analisis de los residuos


``` r
# Diagnóstico de residuos

checkresiduals(model_arima)
```

<img src="index_files/figure-html/unnamed-chunk-49-1.png" width="672" />

```
## 
## 	Ljung-Box test
## 
## data:  Residuals from ARIMA(2,1,3)
## Q* = 6.3055, df = 5, p-value = 0.2776
## 
## Model df: 5.   Total lags used: 10
```

El análisis de los residuos del modelo ARIMA(2,1,3) permite evaluar si el modelo se ajusta correctamente a la serie de tiempo.

En el gráfico superior se observan los residuos distribuidos alrededor de cero, sin una tendencia definida ni patrones evidentes. Esto indica que el modelo logró capturar la estructura general de la serie, aunque se presentan algunos valores extremos que reflejan momentos de mayor variabilidad.

En el gráfico inferior izquierdo, correspondiente a la función de autocorrelación (ACF), la mayoría de las barras se encuentran dentro de los límites de confianza. Esto sugiere que no existe autocorrelación significativa en los residuos, es decir, que no queda información temporal sin explicar por el modelo.

Finalmente, en el gráfico inferior derecho, el histograma de los residuos muestra una forma aproximadamente normal, centrada en cero. Esto indica que los errores se distribuyen de manera aleatoria y sin sesgo importante, aunque se aprecia una ligera desviación en las colas.

#### Test Shapiro‐Wilk


``` r
residuales <- residuals(model_arima)

# 1. Test de normalidad: Shapiro‐Wilk
shapiro_res <- shapiro.test(residuales)
shapiro_res
```

```
## 
## 	Shapiro-Wilk normality test
## 
## data:  residuales
## W = 0.99258, p-value = 0.09244
```

La prueba de normalidad de Shapiro-Wilk se aplicó a los residuos del modelo con el fin de verificar si siguen una distribución normal, condición deseable para validar la adecuación del modelo ARIMA.

El estadístico obtenido fue W = 0.9926 con un valor p = 0.0924. Dado que este valor p es mayor que 0.05, no se rechaza la hipótesis nula de normalidad.

Esto indica que los residuos pueden considerarse aproximadamente normales, lo que respalda la validez del modelo y sugiere que las suposiciones estadísticas del ARIMA se cumplen de manera aceptable.

#### Test Ljung‑Box


``` r
# 2. Test de autocorrelación: Ljung‑Box

Box.test(residuales, lag = 20, type = "Ljung", fitdf = length(model_arima$coef))
```

```
## 
## 	Box-Ljung test
## 
## data:  residuales
## X-squared = 10.475, df = 15, p-value = 0.7888
```

La prueba de Ljung-Box se utilizó para evaluar si los residuos del modelo ARIMA presentan autocorrelación, es decir, si existen patrones sistemáticos que el modelo no logró capturar.

El resultado muestra un estadístico X² = 10.475 con 15 grados de libertad y un valor p = 0.7888. Como el valor p es mayor que 0.05, no se rechaza la hipótesis nula de independencia.

Esto significa que no hay evidencia de autocorrelación significativa en los residuos, por lo tanto, se concluye que el modelo ARIMA(2,1,3) logra capturar adecuadamente la estructura temporal de la serie y los errores pueden considerarse esencialmente aleatorios.

### Supuestos

Los principales supuestos del modelo **ARIMA** son los siguientes:

| **Supuesto** | **Descripción** |
|------------------|------------------------------------------------------|
| **Estacionariedad** | La serie debe presentar una media y varianza constantes a lo largo del tiempo; si no se cumple, se aplica diferenciación para eliminar tendencias. |
| **Ausencia de autocorrelación en los residuos** | Los errores del modelo deben comportarse como ruido blanco, es decir, sin correlaciones entre los distintos periodos. |
| **Normalidad de los residuos** | Los residuos deben aproximarse a una distribución normal, lo que garantiza inferencias válidas sobre los parámetros del modelo. |
| **Homocedasticidad** | La varianza de los errores debe mantenerse constante en el tiempo, sin presencia de heterocedasticidad. |
| **Especificación correcta del modelo** | La combinación de los términos autorregresivos (AR), de diferenciación (I) y de medias móviles (MA) debe capturar adecuadamente la estructura temporal de la serie. |

Estacionariedad: la serie debe ser estable en media y varianza a lo largo del tiempo. Este requisito se cumple mediante la diferenciación aplicada al modelo (d = 1), lo que permitió eliminar la tendencia y obtener una serie estacionaria.

Ausencia de autocorrelación en los residuos: los errores deben comportarse como ruido blanco, sin patrones temporales. El resultado del test de Ljung-Box (p-value = 0.7888) indica que no existe autocorrelación significativa, por lo que este supuesto se cumple.

Normalidad de los residuos: los residuos deben aproximarse a una distribución normal. La prueba de Shapiro-Wilk (p-value = 0.09244) no rechaza la hipótesis de normalidad, lo que sugiere que los errores presentan una distribución aproximadamente normal.

Varianza constante de los errores (homocedasticidad): los residuos no deben mostrar cambios sistemáticos en su dispersión. En la gráfica de residuos no se observan patrones o varianzas crecientes, por lo que este supuesto también se cumple.

En conjunto, con base en los resultados obtenidos y los gráficos analizados, se puede concluir que el modelo ARIMA(2,1,3) cumple adecuadamente con los supuestos requeridos, mostrando un buen ajuste para representar la dinámica temporal de la serie.

## Comparación entre el modelo lineal y el modelo ARIMA


``` r
# Crear dataframe con los valores ajustados y las fechas del conjunto de entrenamiento
fitted_df <- data.frame(
  date = daily$date[1:length(fitted(model_arima))],
  ARIMA_pred = fitted(model_arima)
)

# Unir las predicciones al dataframe original por la fecha
daily_compare <- left_join(daily, fitted_df, by = "date")
```

El gráfico muestra la evolución de la temperatura diaria a lo largo del año 2020 y compara tres componentes del análisis:

-   Línea naranja: valores reales observados de temperatura. Reflejan la variación diaria, con picos altos en los meses de mitad de año y descensos hacia finales.

-   Línea azul: tendencia lineal obtenida del modelo simple lm(T \~ t). Indica un aumento suave y sostenido de la temperatura promedio a medida que avanza el tiempo, sin capturar las fluctuaciones diarias ni estacionales.

-   Línea verde: valores ajustados por el modelo ARIMA(2,1,3), que reproduce con mayor precisión los movimientos de corto plazo de la serie, siguiendo más de cerca las subidas y bajadas reales.

En conjunto, el gráfico evidencia que el modelo lineal solo explica la tendencia general, mientras que el ARIMA logra adaptarse mejor a la dinámica temporal, capturando las variaciones y comportamientos cíclicos de la temperatura a lo largo del año.


``` r
# Gráfico comparativo con leyenda
ggplot(daily_compare, aes(x = date)) +
  geom_line(aes(y = T, colour = "Datos reales"), size = 0.6) +
  geom_line(aes(y = T_pred, colour = "Lineal"), linetype = "dashed", size = 0.8) +
  geom_line(aes(y = ARIMA_pred, colour = "ARIMA"), size = 0.7, na.rm = TRUE) +
  labs(
    title = "Comparación entre modelo lineal y ARIMA",
    x = "Fecha", y = "Temperatura (°C)",
    colour = "Modelos"
  ) +
  scale_colour_manual(
    values = c("Datos reales" = "orange",
               "Lineal" = "blue",
               "ARIMA" = "darkgreen")
  ) +
  scale_x_date(date_breaks = "1 month", date_labels = "%b %Y") +
  theme_minimal() +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),
    plot.title = element_text(hjust = 0.5, face = "bold"),
    legend.position = "bottom"
  )
```

<img src="index_files/figure-html/unnamed-chunk-53-1.png" width="672" />


``` r
# — Preparar datos de entrenamiento/modelos de suavizamiento —
len_min <- min(
  length(fitted(ses_T)),
  length(fitted(holt_T)),
  nrow(hw_T$fitted)
)

start_date   <- as.Date("2020-01-01")  # ajustar al inicio real de ts_train
n_train      <- length(ts_train)
Fecha_train_all <- seq.Date(from = start_date, by = "day", length.out = n_train)
Fecha_tail      <- tail(Fecha_train_all, len_min)

comparacion <- data.frame(
  Fecha = Fecha_tail,
  Real  = tail(as.numeric(ts_train),           len_min),
  SES   = tail(as.numeric(fitted(ses_T)),      len_min),
  Holt  = tail(as.numeric(fitted(holt_T)),     len_min),
  HW    = tail(as.numeric(hw_T$fitted[, "xhat"]), len_min)
) %>%
  pivot_longer(
    cols      = c(SES, Holt, HW),
    names_to  = "Modelo",
    values_to = "Valor"
  ) %>%
  mutate(Modelo = as.character(Modelo))  # asegurar carácter

# — Preparar datos de modelo lineal + ARIMA —
fitted_df <- data.frame(
  date       = daily$date[1:length(fitted(model_arima))],
  ARIMA      = as.numeric(fitted(model_arima))
)

daily_compare <- daily %>%
  left_join(fitted_df, by = "date") %>%
  mutate(
    Fecha = as.Date(date),
    Lineal = T_pred
  ) %>%
  select(Fecha, Lineal, ARIMA) %>%
  pivot_longer(
    cols      = c(Lineal, ARIMA),
    names_to  = "Modelo",
    values_to = "Valor"
  ) %>%
  mutate(Modelo = as.character(Modelo))  # asegurar carácter

# — Datos reales —
datos_reales <- data.frame(
  Fecha = as.Date(daily$date),
  Modelo = "Datos reales",
  Valor  = daily$T
) %>%
  mutate(Modelo = as.character(Modelo))  # asegurar carácter

# — Combinar todos los datos —
plot_data <- bind_rows(comparacion, daily_compare, datos_reales)

# — Gráfico único —
ggplot(plot_data, aes(x = Fecha, y = Valor, colour = Modelo, linetype = Modelo)) +
  geom_line(size = 0.8, na.rm = TRUE) +
  scale_colour_manual(values = c(
    "Datos reales" = "gray40",
    "SES"         = "blue",
    "Holt"        = "green3",
    "HW"          = "red3",
    "Lineal"      = "orange",
    "ARIMA"       = "darkgreen"
  )) +
  scale_linetype_manual(values = c(
    "Datos reales" = "solid",
    "SES"         = "dashed",
    "Holt"        = "dashed",
    "HW"          = "dashed",
    "Lineal"      = "dotted",
    "ARIMA"       = "solid"
  )) +
  labs(
    title  = "Comparación general de modelos frente a datos reales",
    x      = "Fecha",
    y      = "Temperatura (°C)",
    colour = "Serie / Modelo"
  ) +
  scale_x_date(date_breaks = "1 month", date_labels = "%b %Y") +
  theme_minimal() +
  theme(
    axis.text.x     = element_text(angle = 90, hjust = 1),
    plot.title      = element_text(hjust = 0.5, face = "bold"),
    legend.position = "bottom"
  )
```

<img src="index_files/figure-html/unnamed-chunk-54-1.png" width="672" />

# Modelos no estacionarios - No lineales

Son aquellos procesos de series temporales en los que, aunque el comportamiento no sigue una relación lineal entre observaciones pasadas y futuras, las propiedades estadísticas básicas (como la media y la varianza) permanecen constantes a lo largo del tiempo. A diferencia de los modelos lineales tradicionales, estos modelos permiten capturar dinámicas más complejas por ejemplo, transiciones suaves entre distintos estados o regímenes, dependencia condicional no lineal, o regresiones autoregresivas con funciones no lineales— sin sacrificar la estabilidad estadística.

## Prophet

Es una herramienta de pronóstico de series de tiempo desarrollada por el equipo de datos de Facebook, que modela los datos mediante una descomposición aditiva en diferentes componentes: tendencia no lineal (permitiendo cambios de “regímenes” o changepoints), estacionalidad periódica (diaria, semanal, anual, etc.) y efectos especiales como días festivos. Gracias a su diseño, es robusto frente a datos faltantes, valores atípicos y variaciones en la tendencia, lo que lo hace muy útil para pronosticar con flexibilidad y facilidad incluso cuando los patrones cambian con el tiempo

## Preparación de datos

Como nuestros datos están muestreados cada 10 minutos, calculamos cuántos registros corresponden a un día completo (24 h × 6 mediciones por hora) y definimos el horizonte de prueba en 30 días esto se traduce en h = 30 × registros_por_día filas. A partir de eso, dividimos el dataset de forma cronológica: los primeros datos constituyen el conjunto de entrenamiento (df_train) y las últimas h filas forman el conjunto de prueba (df_test). Esta división es clave en series de tiempo para validar que el modelo pronostique a partir de datos pasados sin “ver el futuro” durante el entrenamiento, lo que nos permite evaluar de forma realista su capacidad predictiva.


``` r
# Preparar dataframe para Prophet
df_prophet <- df %>%
  select(ds = date, y = T) %>%
  arrange(ds)

# Número de registros por día (cada 10 minutos = 6 registros/hora * 24 h)
registros_por_dia <- 24 * 6
h_dias <- 30
h <- h_dias * registros_por_dia  # horizonte en filas

# División Train/Test
df_train <- head(df_prophet, nrow(df_prophet) - h)
df_test  <- tail(df_prophet, h)

nrow(df_train); nrow(df_test)
```

```
## [1] 48376
```

```
## [1] 4320
```

## Modelado

En esta fase de modelado utilizamos Prophet para ajustar un modelo sobre la parte de entrenamiento de nuestros datos (df_train). La función prophet(df_train) construye un modelo aditivo donde se estiman automáticamente los componentes de tendencia, estacionalidad y error a partir de los datos de entrenamiento.


``` r
# Modelo automatico

modelo_prophet_T <- prophet(df_train)
```

```
## Disabling yearly seasonality. Run prophet with yearly.seasonality=TRUE to override this.
```

```
## Disabling daily seasonality. Run prophet with daily.seasonality=TRUE to override this.
```

Se construyó un modelo Prophet ajustado manualmente sobre los datos de entrenamiento, desactivando la estacionalidad anual y activando la semanal y diaria, con un enfoque multiplicativo para capturar cómo las estacionalidades afectan la tendencia. Se definieron 40 puntos de cambio de tendencia, lo que permite al modelo detectar hasta 40 momentos en los que la tendencia puede variar significativamente, y se ajustaron los parámetros de regularización para mejorar la estimación de la tendencia y las estacionalidades. Además, se incorporó una estacionalidad intradía personalizada con 20 términos de Fourier, lo que permite modelar patrones complejos dentro del día con mayor precisión. Finalmente, el modelo fue entrenado con la serie temporal completa de entrenamiento (df_train) para estimar todos los componentes de tendencia y estacionalidad.


``` r
# Modelo Manual

modelo_prophet_T_2 <- prophet(
  yearly.seasonality = FALSE,    # Desactiva la estacionalidad anual
  weekly.seasonality = TRUE,     # Activa la estacionalidad semanal
  daily.seasonality  = TRUE,     # Activa la estacionalidad diaria
  seasonality.mode = "multiplicative", # Estacionalidades afectan multiplicativamente la tendencia
  changepoint.prior.scale = 0.1,       # Controla la flexibilidad de la tendencia (valores bajos = más suave)
  seasonality.prior.scale = 15,        # Controla la fuerza de ajuste de las estacionalidades
  n.changepoints = 40                  # Número máximo de puntos de cambio de tendencia que el modelo puede detectar
)

modelo_prophet_T_2 <- add_seasonality(
  modelo_prophet_T_2,
  name = 'intradaily',  # Nombre de la nueva estacionalidad
  period = 1,           # Periodo de 1 día (en unidades normalizadas de Prophet)
  fourier.order = 20    # Número de términos de Fourier para capturar patrones intradía complejos
)

modelo_prophet_T_2 <- fit.prophet(modelo_prophet_T_2, df_train)
```

## Resultados obtenidos

A partir de los dos modelos Prophet construidos (automático y manual), se generaron las proyecciones de temperatura para el último mes. Ambos modelos muestran una tendencia similar, alcanzando picos extremos de temperatura en grados centígrados bajo cero.


``` r
# Prophet Automatico
# Crear dataframe futuro con horizonte h
future_T <- make_future_dataframe(modelo_prophet_T, periods = h)

# Generar pronóstico
forecast_T <- predict(modelo_prophet_T, future_T)

# Pronóstico correspondiente solo al tramo Test
pred_test_T <- forecast_T %>%
  select(ds, yhat) %>%
  filter(ds %in% df_test$ds)

pred_test_T
```

```
##            ds        yhat
## 1  2020-12-02  3.56163828
## 2  2020-12-03  3.67515802
## 3  2020-12-04  4.02955760
## 4  2020-12-05  3.43433061
## 5  2020-12-06  3.31856838
## 6  2020-12-07  2.82157643
## 7  2020-12-08  2.35577752
## 8  2020-12-09  2.54555439
## 9  2020-12-10  2.65907414
## 10 2020-12-11  3.01347371
## 11 2020-12-12  2.41824673
## 12 2020-12-13  2.30248449
## 13 2020-12-14  1.80549254
## 14 2020-12-15  1.33969363
## 15 2020-12-16  1.52947050
## 16 2020-12-17  1.64299025
## 17 2020-12-18  1.99738982
## 18 2020-12-19  1.40216284
## 19 2020-12-20  1.28640060
## 20 2020-12-21  0.78940865
## 21 2020-12-22  0.32360974
## 22 2020-12-23  0.51338661
## 23 2020-12-24  0.62690636
## 24 2020-12-25  0.98130593
## 25 2020-12-26  0.38607895
## 26 2020-12-27  0.27031672
## 27 2020-12-28 -0.22667524
## 28 2020-12-29 -0.69247415
## 29 2020-12-30 -0.50269728
## 30 2020-12-31 -0.38917753
## 31 2021-01-01 -0.03477795
```


``` r
# Prophet Manual
# Crear dataframe futuro con horizonte h
future_T_2 <- make_future_dataframe(modelo_prophet_T_2, periods = h)

# Generar pronóstico
forecast_T_2 <- predict(modelo_prophet_T_2, future_T_2)

# Pronóstico correspondiente solo al tramo Test
pred_test_T_2 <- forecast_T_2 %>%
  select(ds, yhat) %>%
  filter(ds %in% df_test$ds)

pred_test_T_2
```

```
##            ds          yhat
## 1  2020-12-02  3.8122853019
## 2  2020-12-03  3.6787328169
## 3  2020-12-04  3.6847718211
## 4  2020-12-05  3.4581376765
## 5  2020-12-06  3.2763488613
## 6  2020-12-07  3.0167808320
## 7  2020-12-08  2.8965552379
## 8  2020-12-09  2.8237163518
## 9  2020-12-10  2.6880979912
## 10 2020-12-11  2.6528117110
## 11 2020-12-12  2.4492860790
## 12 2020-12-13  2.2789638870
## 13 2020-12-14  2.0566591960
## 14 2020-12-15  1.9307872630
## 15 2020-12-16  1.8351474017
## 16 2020-12-17  1.6974631655
## 17 2020-12-18  1.6208516009
## 18 2020-12-19  1.4404344815
## 19 2020-12-20  1.2815789127
## 20 2020-12-21  1.0965375600
## 21 2020-12-22  0.9650192880
## 22 2020-12-23  0.8465784516
## 23 2020-12-24  0.7068283398
## 24 2020-12-25  0.5888914908
## 25 2020-12-26  0.4315828840
## 26 2020-12-27  0.2841939383
## 27 2020-12-28  0.1364159240
## 28 2020-12-29 -0.0007486869
## 29 2020-12-30 -0.1419904985
## 30 2020-12-31 -0.2838064859
## 31 2021-01-01 -0.4430686193
```


``` r
# --- Predicción con Prophet ---
# Crear dataframe para predicción (fechas del test)
future <- make_future_dataframe(modelo_prophet_T, periods = h, freq = "day")

# Generar pronóstico
forecast_T <- predict(modelo_prophet_T, future)

# Extraer sólo el pronóstico para el periodo test (últimos h días)
forecast_test <- forecast_T %>%
  filter(ds %in% df_test$ds) %>%
  select(ds, yhat, yhat_lower, yhat_upper)

# Agregar columna para identificar train/test en la serie real
df_prophet <- df_prophet %>%
  mutate(set = ifelse(ds %in% df_train$ds, "Train", "Test"))

# --- Gráfico ---

ggplot() +
  # Serie real completa (train + test) en negro fina
  geom_line(data = df_prophet, aes(x = ds, y = y, color = "Datos reales"), size = 0.6) +

  # Banda de incertidumbre para pronóstico test
  geom_ribbon(data = forecast_test, aes(x = ds, ymin = yhat_lower, ymax = yhat_upper),
              fill = "lightblue", alpha = 0.3) +

  # Línea pronóstico en azul para test
  geom_line(data = forecast_test, aes(x = ds, y = yhat, color = "Prophet"), size = 0.6) +

  # Colores manuales y leyenda
  scale_color_manual(values = c("Datos reales" = "black", "Prophet" = "#15F3D9")) +

  # Etiquetas y título
  labs(title = "Pronóstico de la Temperatura (T) con Prophet",
       x = "Fecha",
       y = "Temperatura (°C)",
       color = "Serie") +

  # Tema minimalista
  theme_minimal() +

  # Ajuste de leyenda y texto del eje X
  theme(legend.position = "top",
        axis.text.x = element_text(angle = 45, hjust = 1))
```

<img src="index_files/figure-html/unnamed-chunk-60-1.png" width="672" />


``` r
# --- Pronóstico Prophet solo sobre train ---
forecast_train <- predict(modelo_prophet_T, df_train)

ggplot() +
  # Serie real completa (train + test) en negro fina
  geom_line(data = df_prophet, aes(x = ds, y = y, color = "Datos reales"), size = 0.6) +

  # Banda de incertidumbre solo sobre train
  geom_ribbon(data = forecast_train,
              aes(x = ds, ymin = yhat_lower, ymax = yhat_upper),
              fill = "lightblue", alpha = 0.3) +

  # Línea pronóstico Prophet sobre train
  geom_line(data = forecast_train, aes(x = ds, y = yhat, color = "Prophet"), size = 0.6) +

  # Colores manuales y leyenda
  scale_color_manual(values = c("Datos reales" = "black", "Prophet" = "#15F3D9")) +

  # Etiquetas y título
  labs(title = "Ajuste del modelo Prophet sobre datos de entrenamiento",
       x = "Fecha",
       y = "Temperatura (°C)",
       color = "Serie / Modelo") +

  # Tema minimalista
  theme_minimal() +

  # Ajuste de leyenda y texto del eje X
  theme(
    legend.position = "top",
    axis.text.x = element_text(angle = 45, hjust = 1)
  )
```

<img src="index_files/figure-html/unnamed-chunk-61-1.png" width="672" />


``` r
#Componentes del Modelo
prophet_plot_components(modelo_prophet_T, forecast_T)
```

```
## Warning: `aes_string()` was deprecated in ggplot2 3.0.0.
## ℹ Please use tidy evaluation idioms with `aes()`.
## ℹ See also `vignette("ggplot2-in-packages")` for more information.
## ℹ The deprecated feature was likely used in the prophet package.
##   Please report the issue at <https://github.com/facebook/prophet/issues>.
## This warning is displayed once every 8 hours.
## Call `lifecycle::last_lifecycle_warnings()` to see where this warning was
## generated.
```

<img src="index_files/figure-html/unnamed-chunk-62-1.png" width="672" />

## Evaluación del modelo

MAE (Mean Absolute Error): Error promedio absoluto entre lo real y lo predicho. → Qué tan lejos, en promedio, están las predicciones.

RMSE (Root Mean Squared Error): Similar al MAE, pero penaliza más los errores grandes. → Qué tanto castiga al modelo por fallas grandes.

SMAPE (Symmetric Mean Absolute Percentage Error): Error porcentual relativo entre predicción y realidad. → Qué tan grande es el error en proporción a los valores reales.


``` r
# Unir test real con pronóstico
df_evaluacion_T <- df_test %>%
  left_join(pred_test_T, by = "ds")

# Métricas de desempeño
MAE_T_auto  <- mean(abs(df_evaluacion_T$y - df_evaluacion_T$yhat))
RMSE_T_auto <- sqrt(mean((df_evaluacion_T$y - df_evaluacion_T$yhat)^2))

# SMAPE: maneja valores cero sin generar Inf
SMAPE_T_auto <- mean(2 * abs(df_evaluacion_T$y - df_evaluacion_T$yhat) / 
                (abs(df_evaluacion_T$y) + abs(df_evaluacion_T$yhat))) * 100

# Mostrar resultados
data.frame(MAE_T_auto, RMSE_T_auto, SMAPE_T_auto)
```

```
##   MAE_T_auto RMSE_T_auto SMAPE_T_auto
## 1   2.945105    4.018685     111.3055
```


``` r
# Unir test real con pronóstico
df_evaluacion_T_2 <- df_test %>%
  left_join(pred_test_T_2, by = "ds")

# Métricas de desempeño
MAE_T_manual  <- mean(abs(df_evaluacion_T_2$y - df_evaluacion_T_2$yhat))
RMSE_T_manual <- sqrt(mean((df_evaluacion_T_2$y - df_evaluacion_T_2$yhat)^2))

# SMAPE: maneja valores cero sin generar Inf
SMAPE_T_manual <- mean(2 * abs(df_evaluacion_T_2$y - df_evaluacion_T_2$yhat) / 
                (abs(df_evaluacion_T_2$y) + abs(df_evaluacion_T_2$yhat))) * 100

data.frame(MAE_T_manual, RMSE_T_manual, SMAPE_T_manual)
```

```
##   MAE_T_manual RMSE_T_manual SMAPE_T_manual
## 1     2.809516      3.855596       106.9679
```

| **Métrica** | **Automático** | **Manual** | **Quién es mejor y por qué (explicado de forma simple)** |
|------------------|------------------|------------------|------------------|
| **MAE** | 2.9451 | **2.8095** | El modelo manual tiene un mejor desempeño, porque su error promedio es más bajo. Esto significa que, en general, sus predicciones están un poquito más cerca de los valores reales. |
| **RMSE** | 4.0187 | **3.8556** | El modelo manual tiene un mejor desempeño, ya que comete menos errores grandes. Si hay momentos donde la temperatura sube o baja inesperadamente, el modelo manual los maneja mejor. |
| **SMAPE** | 111.31% | **106.97%** | El modelo manual tiene un mejor desempeño, porque su error porcentual es menor. Esto muestra que, comparado con el tamaño real de la temperatura, se equivoca menos de forma relativa. |

## Comparación de los modelos

En esta gráfica, el modelo Prophet muestra un desempeño similar al de los modelos tradicionales como Holt-Winters y ARIMA, logrando capturar adecuadamente la tendencia general y la estacionalidad de la serie temporal. Sin embargo, no presenta mejoras significativas frente a estos modelos en términos de ajuste a las fluctuaciones diarias, y en algunos periodos específicos su predicción es menos precisa.




``` r
ggplot(plot_data, aes(x = Fecha, y = Valor, colour = Modelo, linetype = Modelo)) +
  geom_line(size = 0.8, na.rm = TRUE) +
  scale_colour_manual(values = c(
    "Datos reales" = "gray40",
    "SES"         = "blue",
    "Holt"        = "purple",
    "HW"          = "red3",
    "Lineal"      = "orange",
    "ARIMA"       = "darkgreen",
    "Prophet"     = "#00FFFF"
  )) +
  scale_linetype_manual(values = c(
    "Datos reales" = "solid",
    "SES"         = "dashed",
    "Holt"        = "dashed",
    "HW"          = "dashed",
    "Lineal"      = "dotted",
    "ARIMA"       = "solid",
    "Prophet"     = "solid"
  )) +
  labs(
    title  = "Comparación general de modelos frente a datos reales",
    x      = "Fecha",
    y      = "Temperatura (°C)",
    colour = "Serie / Modelo",
    linetype = "Serie / Modelo"  # para que leyendas tengan el mismo título
  ) +
  scale_x_date(date_breaks = "1 month", date_labels = "%b %Y") +
  theme_minimal() +
  theme(
    axis.text.x     = element_text(angle = 90, hjust = 1),
    plot.title      = element_text(hjust = 0.5, face = "bold"),
    legend.position = "bottom",
    legend.box     = "horizontal"
  ) +
  guides(
    colour = guide_legend(title = "Serie / Modelo"),
    linetype = guide_legend(title = "Serie / Modelo")
  )
```

<img src="index_files/figure-html/unnamed-chunk-66-1.png" width="672" />

# Redes neuronales recurrentes

Las redes neuronales son modelos computacionales inspirados en el funcionamiento del cerebro humano, que consisten en una red de nodos o "neuronas" interconectadas. Estas redes son capaces de aprender patrones y realizar predicciones o clasificaciones a partir de grandes volúmenes de datos. Se componen de capas de neuronas, donde cada capa procesa la información de manera jerárquica: la capa de entrada recibe los datos, las capas ocultas los procesan y la capa de salida produce la predicción o clasificación. Las redes neuronales son especialmente efectivas en tareas como el reconocimiento de patrones, el procesamiento de imágenes y el análisis de series temporales, siendo ampliamente utilizadas en problemas de aprendizaje automático.

## ELMAN

El modelo Elman es un tipo de red neuronal recurrente (RNN) que se utiliza para trabajar con datos secuenciales o temporales. A diferencia de las redes neuronales tradicionales, las redes Elman incluyen una capa adicional llamada capa de contexto, que almacena información de la secuencia pasada y la incorpora a la predicción actual. Esta estructura permite que el modelo capture dependencias temporales y patrones de largo plazo en los datos, lo que lo hace adecuado para tareas como la predicción de series temporales. Las redes Elman son especialmente útiles cuando se requiere que el modelo recuerde y utilice información de entradas previas para hacer predicciones precisas en función de secuencias de datos continuas.

## JORDAN

El modelo Jordan es otro tipo de red neuronal recurrente (RNN) similar a Elman, pero con una diferencia clave en su arquitectura. En lugar de utilizar una capa de contexto que retroalimenta información desde la capa oculta hacia sí misma, la red Jordan retroalimenta las salidas de la red hacia la capa oculta. Esta estructura le permite al modelo almacenar información sobre las salidas pasadas y utilizarla para influir en las predicciones futuras. El modelo Jordan es especialmente útil en tareas de predicción de series temporales, donde las salidas previas de un sistema afectan el comportamiento futuro. Al igual que otras redes recurrentes, su capacidad para manejar dependencias a largo plazo lo convierte en una herramienta potente para trabajar con datos secuenciales.

## Preparación de datos

En esta etapa, se trabajó con la serie de datos de temperatura diaria (T), la cual fue actualizada por el nombre "Temperatura". Posterior, fue normalizada para su posterior uso en el modelo de predicción. Lo anterior tiene como objetivo poner los datos en una escala comparable, lo cual es fundamental para el rendimiento del modelo, ya que los algoritmos de aprendizaje automático tienden a funcionar mejor cuando las variables tienen una escala similar.

Este proceso prepara la serie de datos para ser utilizada eficientemente en el modelo Elman, permitiendo que este aprenda de los patrones históricos de la temperatura y pueda predecir las temperaturas futuras en función de esos patrones.


## Modelado

El proceso de modelado se lleva a cabo mediante una red neuronal recurrente (RNN), utilizando la librería *rsnns* de R en este caso, específicamente con el modelo Elman. Para ajustar el modelo, se utilizan parámetros clave como la tasa de aprendizaje (learning rate), el número de neuronas en la capa oculta (hidden_dim), y el número de épocas de entrenamiento (num_epochs). La tasa de aprendizaje se establece en 0.1 para proporcionar más estabilidad al proceso de entrenamiento, y el modelo se configura con 5 neuronas en la capa oculta para capturar patrones complejos en la serie temporal. El modelo se entrena utilizando el conjunto de datos de entrenamiento escalado, donde las entradas (X_train) son secuencias del 90% de los datos, y la salida (Y_train) son las temperaturas correspondientes al restante 10% correspondiendo a 30 dias. 


## Red Neuronal ELMAN para la variable Temperatura


``` r
# ==========================================
# 1. Preparación de datos
# ==========================================

library(dplyr)
library(RSNNS)
```

```
## Warning: package 'RSNNS' was built under R version 4.4.3
```

``` r
# Cambiar nombre de la columna de temperatura
colnames(df)[colnames(df) == "T"] <- "Temperatura"

# Eliminar NA
df <- df %>% drop_na(Temperatura)

ts_T <- df$Temperatura

# ==========================================
# 2. Normalización Z-score
# ==========================================

mu <- mean(ts_T)
sdv <- sd(ts_T)

ts_norm <- (ts_T - mu) / sdv

# ==========================================
# 3. Train-test 90/10
# ==========================================

n <- length(ts_norm)
train_size <- round(0.9 * n)

train <- ts_norm[1:train_size]
test  <- ts_norm[(train_size + 1):n]

# ==========================================
# 4. Crear dataset supervisado con lag=24
# ==========================================

create_supervised <- function(x, lag = 24){
  X <- embed(x, lag + 1)
  Y <- X[, 1]
  X <- X[, -1]
  return(list(X = X, Y = Y))
}

lag <- 24
train_sup <- create_supervised(train, lag)
test_sup  <- create_supervised(test , lag)

train_in  <- train_sup$X
train_out <- train_sup$Y

test_in   <- test_sup$X
test_out  <- test_sup$Y

# ==========================================
# 5. Modelo Elman Mejorado
# ==========================================

set.seed(123)

modelo_elman <- elman(
  x = train_in,
  y = train_out,
  size = c(20),              # más neuronas
  learnFunc = "BackpropBatch",
  learnFuncParams = c(0.01), # tasa de aprendizaje
  maxit = 500,
  linOut = TRUE
)
```

```
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
```

```
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
## Warning in snnsObject$learnAllPatterns(expandedLearnFuncParams): SNNS error
## message in learnAllPatterns : SNNS-Kernel Network Topologic Error: Network
## contains cycle(s): 211 cycle(s) in the network. Unit #65 (con20) is the source
## unit.
```

``` r
# ==========================================
# 6. Predicciones Test
# ==========================================

pred_test <- predict(modelo_elman, test_in)

# Desnormalizar a grados reales
pred_test_real <- pred_test * sdv + mu
test_real <- test_out * sdv + mu

# ==========================================
# 7. Métricas de error
# ==========================================

rmse <- sqrt(mean((test_real - pred_test_real)^2))
mae  <- mean(abs(test_real - pred_test_real))

# MAPE corregido
# evitar división por cero
valid_idx <- test_real != 0

mape <- mean(abs((test_real[valid_idx] - pred_test_real[valid_idx]) / test_real[valid_idx])) * 100

cat("RMSE Test:", rmse, "\n")
```

```
## RMSE Test: 2.767061
```

``` r
cat("MAE Test:", mae, "\n")
```

```
## MAE Test: 1.784344
```

``` r
cat("MAPE Test:", mape, "%\n")
```

```
## MAPE Test: 104.6932 %
```

``` r
# ==========================================
# 8. Gráfica Real vs Predicho
# ==========================================

plot(test_real, type = "l", col = "blue", lwd = 2,
     main = "Red Elman - Predicción de Temperatura",
     xlab = "Tiempo Test", ylab = "Temperatura (°C)")

lines(pred_test_real, col = "red", lwd = 2)

legend("topleft",
       legend = c("Real", "Predicho (Elman)"),
       col = c("blue", "red"),
       lty = 1, lwd = 2)
```

<img src="index_files/figure-html/unnamed-chunk-67-1.png" width="672" />

## Evaluación del modelo - ELMAN

Al evaluar el desempeño del modelo de predicción de temperatura diaria empleando series temporales, se calcularon tres métricas clásicas sobre el conjunto de prueba (test): el Error Absoluto Medio (MAE), la Raíz del Error Cuadrático Medio (RMSE) y el Error Porcentual Absoluto Medio (MAPE).

RMSE → penaliza mucho los errores grandes; ideal para comparar modelos.

MAE → error promedio en grados.

MAPE → error porcentual; útil si la escala de temperatura no es muy pequeña.

* MAE ≈ 1,78 °C indica que, en promedio, las predicciones se desvían respecto al valor real en unos ± 1,78 grados Celsius.

* RMSE ≈ 2,77 °C sugiere que, la “magnitud típica” del error ronda aproximadamente los 3 °C. 

* MAPE ≈ 104,69 %, indica que, en promedio, las predicciones del modelo se desvían un 17% del valor real de la temperatura.

## Red neuronal JORDAN para la variable Temperatura


``` r
# ==========================================
#   Cargar librerías
# ==========================================
library(RSNNS)
library(ggplot2)


# Usar la variable Temperatura ya ajustada
ts_T <- df$Temperatura

# Convertir a serie temporal si deseas
ts_T <- ts(ts_T)

# ==========================================
#   Normalización Min-Max
# ==========================================
normalize <- function(x){
  return( (x - min(x)) / (max(x) - min(x)) )
}

denormalize <- function(x, minv, maxv){
  return( x*(maxv-minv) + minv )
}

ts_norm <- normalize(ts_T)

min_T <- min(ts_T)
max_T <- max(ts_T)

# ==========================================
#   Crear el dataset supervisado con delay (lag)
# ==========================================
lag <- 1   # paso anterior predice el siguiente

N <- length(ts_norm)

X <- ts_norm[1:(N-lag)]
Y <- ts_norm[(1+lag):N]

# ==========================================
#   Separar Train/Test 70-30
# ==========================================
train_size <- floor(0.9 * length(X))

X_train <- X[1:train_size]
Y_train <- Y[1:train_size]

X_test <- X[(train_size+1):length(X)]
Y_test <- Y[(train_size+1):length(Y)]

# Pasar a matriz (requerido por RSNNS)
X_train <- matrix(X_train, ncol = 1)
Y_train <- matrix(Y_train, ncol = 1)
X_test  <- matrix(X_test, ncol = 1)

# ==========================================
#   Modelo Jordan Neural Network
# ==========================================
set.seed(123)

modelo_jordan <- jordan(
  X_train, Y_train,
  size = 5,         # número de neuronas ocultas
  learnFuncParams = c(0.1),  # tasa de aprendizaje
  maxit = 500       # iteraciones
)

# ==========================================
#   Predicción
# ==========================================
pred_norm <- predict(modelo_jordan, X_test)

# Desnormalizar a grados reales
pred <- denormalize(pred_norm, min_T, max_T)
real <- denormalize(Y_test, min_T, max_T)

# ==========================================
#   GRÁFICA: Real vs Predicción Jordan
# ==========================================

# Crear eje temporal para el test
tiempo_real <- 1:length(ts_T)
tiempo_pred <- (train_size+1):(train_size+length(pred))

# Plot real
plot(tiempo_real, ts_T,
     type = "l",
     col = "blue",
     lwd = 2,
     xlab = "Tiempo",
     ylab = "Temperatura (°C)",
     main = "Temperatura Real vs Predicción Jordan")

# Añadir predicción
lines(tiempo_pred, pred,
      col = "red",
      lwd = 2)

# Leyenda
legend("topright",
       legend = c("Real", "Predicho"),
       col = c("blue", "red"),
       lty = 1,
       lwd = 2)
```

<img src="index_files/figure-html/unnamed-chunk-68-1.png" width="672" />

``` r
# ==========================================
# Gráfico zoom - Jordan
# ==========================================

plot(test_real,
     type = "l",
     col = "blue",
     lwd = 2,
     main = "Red Jordan - Predicción de Temperatura",
     xlab = "Tiempo Test",
     ylab = "Temperatura (°C)")

lines(pred,
      col = "red",
      lwd = 2)

legend("topleft",
       legend = c("Real", "Predicho (Jordan)"),
       col = c("blue", "red"),
       lty = 1,
       lwd = 2)
```

<img src="index_files/figure-html/unnamed-chunk-68-2.png" width="672" />

``` r
# ==========================================
#   MÉTRICAS SOBRE TODA LA SERIE
# ==========================================
RMSE <- sqrt(mean((real - pred)^2))
MAE  <- mean(abs(real - pred))
MAPE <- mean(abs((real - pred) / real)) * 100

cat("RMSE:", RMSE, "\n")
```

```
## RMSE: 0.2202016
```

``` r
cat("MAE :", MAE, "\n")
```

```
## MAE : 0.1547752
```

``` r
# evitar división por cero
valid_idx <- real != 0

MAPE <- mean(abs((real[valid_idx] - pred[valid_idx]) / real[valid_idx])) * 100
MAPE
```

```
## [1] 17.12926
```

``` r
cat("MAPE:", MAPE, "%\n")
```

```
## MAPE: 17.12926 %
```

## Evaluación del modelo - JORDAN

Al evaluar el desempeño del modelo de predicción de temperatura diaria empleando series temporales, se calcularon tres métricas clásicas sobre el conjunto de prueba (test): el Error Absoluto Medio (MAE), la Raíz del Error Cuadrático Medio (RMSE) y el Error Porcentual Absoluto Medio (MAPE).

RMSE → penaliza mucho los errores grandes; ideal para comparar modelos.

MAE → error promedio en grados.

MAPE → error porcentual; útil si la escala de temperatura no es muy pequeña.

* MAE ≈ 0,15 °C indica que, en promedio, las predicciones se desvían respecto al valor real en unos ± 0,15 grados Celsius.

* RMSE ≈ 0,22 °C sugiere que, la “magnitud típica” del error ronda aproximadamente 1°C. 

* MAPE ≈ 17,12 %, indica que, en promedio, las predicciones del modelo se desvían un 17% del valor real de la temperatura.
