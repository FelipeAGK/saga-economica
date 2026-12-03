+++
date = '2026-12-03T14:40:00-05:00'
draft = false   # aprobado por Felipe el 3-dic-2026, 14:42
title = '¿Es verdad que todos vamos a pagar más por salud?'
slug = 'todos-vamos-a-pagar-mas-por-salud'
resaltado = 'pagar más por salud'
summary = 'La ponencia de la Ley de Rescate Económico modera una de las propuestas que más incomodidad generaban: el aumento en el aporte a salud por parte de los trabajadores. Pero ¿quiénes en realidad deben pagar más?'
tags = ['ley-de-rescate-economico', 'salud', 'salarios']
tema = 'Salud y salarios'
datos = 'cotizantes-por-tramo-2026.csv'
serie = 'Asalariados que cotizan por tramo de salarios mínimos, 2026'
estado = 'cerrada'
datos_nota = 'Una fila por tramo: personas, tarifa de salud hoy, con el texto radicado y con la ponencia, y aumento al mes y al año. Cálculo estático con el salario mínimo de 2026; los tramos de más de 10 mínimos tienen pocos encuestados.'
# Texto definitivo del comité editorial (docx del 3-dic-2026), análisis de Saga sin firma.
# Ocho correcciones decididas por Felipe el 3-dic (14:11): 8 % para más de 20 mínimos; la mediana de
# todos los que trabajan; independientes entre 4,5 y 8 millones; fuera el paréntesis del 0,9 %;
# «baja el cobro… entre 2 y 4 mínimos»; fuera «el límite inferior impuesto por el Congreso»;
# «(cálculos propios)»; trabajadores en vez de hogares. El abrebocas del empleador se cayó a propósito.
# Las tres normas: hoy (Ley 100 art. 204), texto radicado (Gaceta 1717/2026, arts. 20 y 21) y ponencia
# para primer debate del 2-dic-2026 (arts. 26 y 27). Gráficas: saga_svg.py (histograma_log, curvas_tramos).
# Cuaderno: 03-datos\geih\geih-umbrales-2026.ipynb. CSV de las gráficas, en este mismo bundle.

[ficha]
fuente = 'DANE, GEIH (microdatos) · Informe de ponencia del PL 477/26 (2-dic-2026) · Gaceta 1717/2026'
metodologia = 'Cálculo estático con el salario mínimo de 2026. Cotizante: aporta a pensión y paga salud en el régimen contributivo o especial'
cobertura = 'feb.–sep. 2026'

[validacion]
contra = 'Informalidad laboral que publica el DANE, 2026'
cifra = '+1,1 a +1,4 pp'
alcance = 'de diferencia en seis trimestres con el criterio de cotizante usado aquí'
+++

Cada que se presenta una reforma tributaria, en Colombia y en el mundo sale la misma voz: "que paguen los más ricos". Se llama justicia tributaria, redistribución, incluso progresividad fiscal. El problema aparece cuando en la sociedad muchos creen que hay más ricos a los que se les puede cobrar, mientras ellos se autoperciben más cerca de los ingresos bajos, aunque la realidad estadística muestre otra cosa.

En medio de esa discusión, la primera ponencia del proyecto de Ley de Rescate Económico radicada por el gobierno de De la Espriella muestra un acuerdo entre el Ministerio de Hacienda y los congresistas sobre un sector que necesita recursos con urgencia: la salud.

El proyecto original proponía que, para aquellos trabajadores que reciben más de dos salarios mínimos, el aporte de salud subiera desde el actual 4%, en rangos hasta llegar a 8% para quienes reciben más de 20 salarios mínimos al mes.

La ponencia moderó el efecto para quienes están más abajo en la tabla y lo endureció para quienes están más arriba, como muestra la tabla.

| Salario (en mínimos) | Hoy | Texto radicado | Ponencia |
| --- | --- | --- | --- |
| Hasta 2 | 4 % | 4 % | 4 % |
| Más de 2 a 3 | 4 % | 5,5 % | 4,5 % |
| Más de 3 a 4 | 4 % | 5,5 % | 5 % |
| Más de 4 a 5 | 4 % | 6 % | 6 % |
| Más de 5 a 10 | 4 % | 6,5 % | 7 % |
| Más de 10 a 15 | 4 % | 7 % | 8 % |
| Más de 15 a 20 | 4 % | 7,5 % | 8,5 % |
| Más de 20 a 25 | 4 % | 8 % | 9 % |

- La tarifa se aplica a **todo** el salario, no al excedente: al cruzar un umbral, el descuento salta.
- En el texto para primer debate los artículos se renumeran: los 20 y 21 del radicado son ahora el 26 y 27 en la ponencia.
- Regiría desde el 1 de enero de 2027.

El resultado es un recaudo esperado por la medida que baja de $3,3 billones a $3,1 billones al año (cálculos propios), pero baja el cobro de cotizaciones a quienes están entre 2 y 4 mínimos.

## A quién toca

Imagine a un trabajador dependiente con un ingreso mensual de $2.000.000. Ese es el ingreso mediano de los asalariados en el país, por bajo que parezca. De acuerdo con los datos del mercado laboral que tiene el Departamento Administrativo Nacional de Estadística (DANE), mientras uno de cada tres asalariados que cotizan gana el mínimo, el 52 % gana hasta $ 2.000.000.

Y si se mira a todos los que trabajan, coticen o no, el ingreso mediano es el salario mínimo. Así las cosas, de 8,85 millones de asalariados que cotizan, 6,99 millones (79 %) ganan hasta 2 salarios mínimos y quedan igual con este cambio de la ley que debate el Congreso, y 1,86 millones (21 %) pagarían más.

| Tramo (en mínimos) | Personas (miles) | % de los cotizantes | Paga más |
| --- | --- | --- | --- |
| 1 (el mínimo) | 2.903 | 33 % | No |
| Más de 1 a 2 | 4.083 | 46 % | No |
| Más de 2 a 3 | 883 | 10 % | Sí |
| Más de 3 a 4 | 437 | 5 % | Sí |
| Más de 4 a 5 | 189 | 2 % | Sí |
| Más de 5 a 10 | 272 | 3 % | Sí |
| Más de 10 | 82 | 0,9 % | Sí |

Si lo vemos en una gráfica, podemos notar cómo la mayoría de los trabajadores colombianos están por detrás de la frontera invisible de los dos salarios mínimos, así que poner a pagar más únicamente a quienes ganan más de 10 salarios es acoger apenas al 0,9% de los trabajadores asalariados del país.

![Histograma de asalariados que cotizan según su salario en salarios mínimos de 2026, con los umbrales de la ponencia](cotizantes-por-salario.svg "La montaña está a la izquierda de la primera línea: cada línea punteada es un umbral y a la derecha de cada una queda cada vez menos gente. Las dos escalas son logarítmicas; sin ellas los tramos altos no se ven.")

## La regla de hoy

Hoy todos los asalariados pagan 4 % de su salario a salud, ganen uno o veinte salarios mínimos, y los independientes pagan 12,5 % sobre el 40 % de su ingreso.

- **Asalariado:** 4 % a su cargo y 8,5 % a cargo del empleador. La base es el salario, nunca menor de 1 salario mínimo ni mayor de 25 (Ley 100 de 1993, arts. 18 y 204).
- **Independiente:** 12,5 % completo a su cargo, sobre un ingreso base de cotización que es el 40 % de su ingreso mensual (Ley 2277 de 2022, art. 89), con piso de 1 salario mínimo.
- **Último cambio de tarifa:** la Ley 1122 de 2007 subió la cotización total de 12 % a 12,5 %. El medio punto fue del empleador; el 4 % del trabajador no cambió.
- **Antecedente del empleador:** desde 2014 (Ley 1607 de 2012) las empresas no pagan salud, SENA ni ICBF por trabajadores de menos de 10 salarios mínimos.

Estas normas, comparadas con lo que propone la ley de rescate, dejaría a los dependientes que reciben entre un salario mínimo y $3,5 millones al mes pagando los mismos entre $70.000 y $140.000 de hoy para asegurar su atención en el sistema de salud.

Para los independientes, quienes ganan entre un mínimo y $4 millones seguirán pagando $219.000 mensuales de cotización a salud. A quienes reciban entre $4,5 millones y hasta $8 millones no les sube su pago de cotización, como lo muestran las siguientes tablas.

Cotización a salud del trabajador en pesos al mes:

| Salario mensual | Hoy | Texto radicado | Ponencia | Cambio con la ponencia |
| --- | --- | --- | --- | --- |
| $ 1.750.905 (el mínimo) | $ 70.000 | $ 70.000 | $ 70.000 | $ 0 |
| $ 2.000.000 (la mediana) | $ 80.000 | $ 80.000 | $ 80.000 | $ 0 |
| $ 3.500.000 | $ 140.000 | $ 140.000 | $ 140.000 | $ 0 |
| $ 4.500.000 | $ 180.000 | $ 248.000 | $ 202.000 | + $ 22.000 |
| $ 6.000.000 | $ 240.000 | $ 330.000 | $ 300.000 | + $ 60.000 |
| $ 8.000.000 | $ 320.000 | $ 480.000 | $ 480.000 | + $ 160.000 |
| $ 12.000.000 | $ 480.000 | $ 780.000 | $ 840.000 | + $ 360.000 |
| $ 20.000.000 | $ 800.000 | $ 1.400.000 | $ 1.600.000 | + $ 800.000 |

- La ponencia alivia a quienes ganan entre 2 y 4 mínimos: en el tramo de 2 a 3, el aumento promedio baja de $ 65.000 a $ 22.000 al mes.
- De 5 mínimos hacia arriba la ponencia cobra más que el radicado: entre 5 y 10 mínimos, de $ 292.000 a $ 350.000 más al mes en promedio.
- Más de un tercio del recaudo nuevo ($ 1,15 de $ 3,1 billones) sale del tramo de 5 a 10 mínimos, donde hay 272 mil personas.

Cotización a salud de independientes por nivel de ingreso:

| Ingreso mensual | Base (40 %) | Hoy | Texto radicado* | Ponencia |
| --- | --- | --- | --- | --- |
| $ 4.000.000 | $ 1.750.905 (piso) | $ 219.000 | $ 228.000 | $ 219.000 |
| $ 8.000.000 | $ 3.200.000 | $ 400.000 | $ 432.000 | $ 400.000 |
| $ 12.000.000 | $ 4.800.000 | $ 600.000 | $ 672.000 | $ 624.000 |
| $ 20.000.000 | $ 8.000.000 | $ 1.000.000 | $ 1.160.000 | $ 1.080.000 |
| $ 30.000.000 | $ 12.000.000 | $ 1.500.000 | $ 1.800.000 | $ 1.680.000 |

\* **Supuesto aclaratorio:** el texto radicado no decía si el tramo se medía sobre el ingreso o sobre la base de cotización. Aquí se calcula sobre el ingreso, que tocaba a 672 mil personas ($ 0,29 billones). La ponencia aclaró que se mide sobre la base de cotización.

Lo que veríamos, entonces, es un sistema más escalonado de cotización a salud por parte de los trabajadores, con la mayoría de trabajadores manteniendo su estatus actual ya que el 79% de los asalariados están por debajo de los dos salarios mínimos.

![Cotización a salud del trabajador según su salario: hoy, con el texto radicado y con la ponencia](cotizacion-por-salario.svg "La línea gris es hoy; la punteada, el texto radicado; la lila, la ponencia. Hasta $ 3,5 millones las tres van juntas. Los escalones son los umbrales: la tarifa se aplica a todo el salario.")

La conclusión, entonces, es que es falso que todos los colombianos o que al menos una gran mayoría vayan a pagar más por cotizar al sistema contributivo de salud. Como está planteado el proyecto, que se enfrenta apenas a su primera votación en las Comisiones Económicas Conjuntas, este no sería un gasto adicional para un gran número de trabajadores formales.
