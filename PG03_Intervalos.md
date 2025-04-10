En este apartado se presentan un resumen de los intervalos propuestos por los estudiantes y calculados a partir de los estadísticos percentil 25% y percentil 75% de los valores de sus mediciones. 
En este [vídeo](https://youtu.be/ZDrXkTPZ4-s) te enseña el procedimiento de medición con SourceMeter y este otro [vídeo](https://youtu.be/8Sxzlf5Z5ng) te enseña a calcular los valores umbrales de medidas utilizando el cuartil primero y tercero.

### Métricas de paquetes
***
| Aplicación | NA      |    | NCL     |     | NM     |    | TLOC  |    |
|:------------------:|:-----:|:-----:|:-----:|:-----:|:----:|:-----:|:------:|:-----:|
|            | Q1      | Q3     | Q1      | Q3     | Q1      | Q3     | Q1      | Q3     |
| DeltaChat | 0 | 0 | 1 | 9 | 7 | 53 | 151 | 1634 |
| Jitsi | 0 | 0 | 0 | 0 | 0 | 0,5 | 8444 | 8444 |
| ChatKit | 0 | 0 | 0 | 4 | 0 | 47 | 489 | 5367 |





### Métricas de clases
***
**Chidamber y Kemerer**

| Aplicación | WMC  |     | RFC  |     | CBO |     | CBOI |     | LCOM5 |     | DIT |     | NOC |     | TLOC |    |
|:----------:|:------:|:-----:|:------:|:-----:|:-----:|:-----:|:------:|:-----:|:--------:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|          | Q1   | Q3  | Q1   | Q3  | Q1  | Q3  | Q1   | Q3  | Q1     | Q3  | Q1  | Q3  | Q1  | Q3  | Q1  | Q3  |
| DeltaChat | 3 | 16 | 3 | 14 | 1 | 5 | 0 | 0 | 1 | 2 | 0 | 1 | 0 | 0 | 15 | 100 |
| Jitsi | 4    | 21,75 | 2    | 8,75 | 0   | 1   | 0    | 0   | 1      | 1   | 0   | 0   | 0   | 0   | 34,5 | 190  |
| ChatKit |     2    |    20     |    2     |    17     |    1     |    6     |     0     |  0 | 0 | 1 | 1 | 2 | 0 | 1 | 11 | 112 |
       

**Lorenz y Kidd** Tamaño por clases

| Aplicación | NPM |     | NLM |     | NLPM |     | NPA |     | NLA |     | NLPA |     | NA  |     | NM  |     | NOS |     | TLOC |     |
|:----------:|:-----:|:-----:|:-----:|:-----:|:------:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:------:|:-----:|
|          | Q1  | Q3  | Q1  | Q3  | Q1   | Q3  | Q1  | Q3  | Q1  | Q3  | Q1   | Q3  | Q1  | Q3  | Q1  | Q3  | Q1  | Q3  | Q1   | Q3  |
| DeltaChat | 1 | 7 | 2 | 8 | 1 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 10 | 3 | 34,75 | 15 | 100 |
| Jitsi    | 1,25| 7,5 | 1,25| 8   | 1    | 5,75| 0   | 0   | 0   | 0   | 0    | 0   | 0   | 0   | 2   | 8   | 8   | 40  | 34,5 | 190 |
| ChatKit |1|14|1|11|1|6|0|0|0|0|0|0|0|0|4|18|5|34|11|112|
  

### Métricas de métodos
***
| Aplicación | McCC  |    | TLOC  |    |
|:------------------:|:---:|:---:|:------:|:-----:|
|           | Q1 | Q3 | Q1 | Q3 |
| DeltaChat | 1 | 2 | 3 | 9  |
| Jitsi     | 1 | 3 | 4 | 14 |
| ChatKit   |1|1|11|112|


