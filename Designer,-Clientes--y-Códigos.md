# **Códigos**
Representa determinado atributo de la secuencia,indica que longitud tiene,donde empieza y termina.

# **Codes Values**
Representan los valores que tiene determinado código,para determinada sequencia en determinado achievment.

# **Códigos de Cliente**
Códigos que se van a visualizar en el cliente.Pueden ser del header,una parte o un código.

# Tipos de Confirmación de Códigos de Cliente
* **None**: No se confirma
* **OCR**: SCanner de imágenes.
* **Dispositivo**: Sensor en línea de producción que envia una señal
* **Touch**: Requiere de touch en la lámpara.
* **BCR Scanner**: Scaneo de codigo de barras o codigo QR.

# Modo de Confirmación Client Code
* None
* Single:Lee y confirma.
* Múltiple: En una misma lectura puede leer muchas cosas y se confirma todo lo que se lee del QR.

# **Reemplazo de Códigos**
Indica que texto debe comparar de ese código y por que valor será cambiado según su tipo de reemplazo.

# Grupos de Confirmación
Solo se muestra cuando es BCR Scanner.Es para hacer transformaciones cuando se lee del scanner.Se compone de:

*  **Condiciones de Confirmación de Código del Cliente**
Indica bajo que condiciones sera confirmado determinado client code en un cliente.

*  **Confirmación de Código del Cliente**
Compara ya sea por lo que lea o por la logitud de lo que lea y asigna el valor configurado cuando se cumple la condición.

Para que un client code sea confirmado satisfactoriamente,debe cumplir con las condiciones en caso que las tenga y si tiene confirmaciones tb debe cumplir con las mismas.Sino tiene ni condiciones ni confirmaciones entonces verifica que el valor escaneado se corresponda con el code value.

# **Cliente**
# **Tipos de Cliente**
      * **Standard**:Estación normal.
      * **Printer**:Recibe la secuencia a medida que va avanzando la producción.
      * **Pokayoke**:Son los plc.
      * **Device**:

**Snp**
Indica el número de secuencias,por la que se va a ir avanzando.En caso de que la estación opere en modo reversa,indica el número de secuencias que tienen que invertir para que cada parte se corresponda con la secuencia.
* Par o impar:Es para la lectura de un código de barra que dice par o impar cada vez que se confirme una secuencia,el número de secuencia es que define si tienes que scanear un par o un impar.


**Layout**:Representa la pantalla donde se visualizarán los códigos de ese cliente.

**Tipo de avance**
  * BySequence:Indica que se avanzará de secuencia en secuencia hacia delante o hacia atrás.
  * ByGroup:Muestra la información de cada grupo e indica que el avance sería de grupos de secuencias.
  * ByPage:Se utiliza para las tablas.

# Offset
En dependencia del tipo de avance indica cuanto se desplazará en la tabla teniendo en cuenta la secuencia confirmada.



# **Layout Client**
Representan las pantallas para visualizar los code values de determinado código en un cliente.

# **Broker**
No necesariamente un cliente tiene que llevar un broker,el broker es quien reenvia la secuencia.

# Modo de confirmación Cliente

   **Por Secuencia**: Va de secuencia en secuencia.

   **Por Reverse Group**:Primero debe confirmar todo los elementos que pertenecen a ese reverse group y luego es que le cambia el status a confirmado.

# Buffer Min
Mínimo número de partes con los que se debe abastecer la estación. 

# Color de secuencia abierta y cerrada
Indica que color van a tener la secuencia que este en esos estatus.

# Valor de secuencia vacia
Indica que valor por defecto va a tener cuando el code value esta vacio.

# Confirmaciones
* Touch:Confirma uno solo código de la secuencia.
* Manual:Confirma todos los códigos de la secuencia.

# Autodummy
Para brincar secuencias dummy en automático.Por defecto es en true.


# Reverse Group 
Organiza las secuencias para determinado cliente,su cantidad de elementos esta dada por el snp del Cliente al que pertence.

# Reverse Group Item 
Compone los reverse groups,los items se van agrupando según se vayan creando los grupos.El orden se le pone en dependencia del Reverse Mode Type, que puede ser ASC o Desc.

# Current Sequence.
 
Es la primera sequencia del primer grupo que este abierto,que no halla sido confirmada. 






