* # Secuencia:
Vehículos que se producen en planta.
* Tamaño de Sequencia:
* Estructura de una Secuencia 
[**Header**]|[**Códigos**]|[**Partes**]

***
* Header:Cabecera de la sequencia.
* Códigos:Códigos de las partes de la secuencia.Son 2000 códigos,cada código tiene 2 caracteres.Se usa como abreviatura de la parte.
* Partes:Partes de la secuencia.Son 2000 partes.Cada parte tiene 40 caracteres 10 para la descripción y 30 para la parte.
* Poswix:Define la posición específica de la parte.

***
# Sequence Properties
## VIN de Sequencia
VIN= ChassisType + ChassisNumber.
## EIM
Tiene una longitud de 18 caracteres.

EIM=EndItemPrefix+EndItemBase+EndItemSuffix

Sufix:

Destination:

Prefix:

Base:

IntColor:

ExtColor:

ModelYear:

DoukiNumber:

TrimSeq:

Chassis Number:

Chassis Number2:

Chassis Type:

CarSeries:

PDSN:

SequenceNumber:[10001-19999]
PlannedSequenceNumber:[0001-9999]


# Tipos de Sequencia
* **Reprogramadas-Recirculada**: Son unidades que por algún problema se reprograman tienen el mismo VIN, diferente secuencia planeada misma secuencia trim. En este caso el sistema debe considerarla como una nueva secuencia y explosionar todo nuevamente para que se muestre nuevamente en cada estación, en el caso de impresión se vuelve a imprimir.
* **Reenivio**: Son unidades que por algún problema se reprograman tienen el mismo VIN, diferente secuencia planeada misma secuencia trim. En este caso el sistema debe considerarla como una nueva secuencia y explosionar todo nuevamente para que se muestre nuevamente en cada estación, en el caso de impresion se vuelve a imprimir.
* **Recicladas**: Son unidades que se hacen scrap por lo que se vuelven a hacer de cero con mismo VIN diferente secuencia planeada diferente secuencia trim. En este caso el sistema debe considerarla como una nueva secuencia y explosionar todo nuevamente para que se muestre nuevamente en cada estacion, en el caso de impresion se vuelve a imprimir
* **Resecuenciada**:Unidades que se planifcaron producir en un momento y se producen en tiempo después.
* **Dummy**:

# Bloques de Secuencias
Agrupan las secuencias según el achievment.Contiene el número de secuencia de inicio,el número de secuencia del fin,el número de secuencia real(sequence number de la secuencia anterior a la que arribó) y el achievment.

# Buffers de Secuencias
Son las partes que se explosionan para las estaciones.

## Buffer Status
* Pending.
* On.
* Off.
* Error.
* OffForward.
* Recirculated.
* Hag.