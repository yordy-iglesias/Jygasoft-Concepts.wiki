* Secuencia:Vehículos que se producen en planta.
* Tamaño de Sequencia:
* Estructura de una Secuencia 
[**Header**]|[**Códigos**]|[**Partes**]

***
* Header:Cabecera de la sequencia '.
* Códigos:Códigos de las partes de la secuencia.Son 2000 códigos,cada código tiene 2 caracteres.
* Partes:Partes de la secuencia.Son 2000 partes.Cada parte tiene 40 caracteres 10 para la descripción y 30 para la parte.

***
Tipos de Sequencia
* **Reprogramadas**: Son unidades que por algún problema se reprograman tienen el mismo VIN, diferente secuencia planeada misma secuencia trim. En este caso el sistema debe considerarla como una nueva secuencia y explosionar todo nuevamente para que se muestre nuevamente en cada estación, en el caso de impresion se vuelve a imprimir.
* **Recicladas**: Son unidades que se hacen scrap por lo que se vuelven a hacer de cero con mismo VIN diferente secuencia planeada diferente secuencia trim. En este caso el sistema debe considerarla como una nueva secuencia y explosionar todo nuevamente para que se muestre nuevamente en cada estacion, en el caso de impresion se vuelve a imprimirñ
* **Recirculadas**: son unidades que se sacan de linea de produccion y luego se vuelven a meter tiene mismo VIN mismo planeada diferente secuencia trim. En este caso no se considera la misma secuencia y solo se actualiza el dato del numero de la secuencia y el orden en que se muestra en la estacion, no se vuelve a imprimir   No se hace mas nada.
* **Resecuenciada**
