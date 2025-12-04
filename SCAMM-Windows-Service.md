# Installer Service  o Service installer
Contiene el ip,puerto  de la  pc  donde serà instalado el servicio de windows.Tiene un dindentifier que es un nùmero que identifica al servcio.

# Installer Service Type
* AchievementPointActualSchedule.
* Broker.
* ServiceTitan.
* PrinterQueue.
* ServicePrinterManager.
* ServicePlc.
* Device.
* ServiceJobber



# Titán
Es el punto de enlace.Levanta un flujo por cada achievment de origen que esté en Status conected y no esté eliminado.En cada flujo se conecta al achievment.Existen dos tipos de comunicación:

**Comununicacíon Server**:
Se realizan varias subscripciones:
   * **ClientConnected**: Este evento ocurre cuando un cliente se conecta al achievment.
   * **ClientConnected**: Este evento ocurre cuando un cliente se desconecta al achievment.
   * **DataReceived**: Este evento ocurre cuando se envia un dato.

**ProcessInputMessageAsync**:En caso de que reciba una sequencia vacía envia un Mensaje de incorrecto.Sino parsea la sequencia acorde al layout trigger point del achievement origin.

**SetSequenceReceivedProperty**:Basado en las propiedades de SequenceReceived busca sus respectivos valores en el mensaje que llega.

 **ProcessValueReceived**: Convierte la sequencia recibida y la clasifica en los tipos de sequencias exitentes.Además da la respueta a COCOS si  la secuencia recibida es correcta,envia a sus destinos la secuencia en caso de estar correcta.

**Exist Sequence**
* **SequenceNotExist**: No existe sequencia con ese VIN para ese achievement.
      También ocurre cuando han pasado más de X horas o la diferencia de secuencias es mayor a Y, es recirculada.
      Por tanto se considera como que no existe (Es una secuencia recirculada, se debe tratar como nueva).
      Esto ocurre cuando se está probando un nuevo modelo: se construye, se despieza y se vuelve a construir
* **SequenceExistNotAchiev**:No existe sequencia en el achievment
* **SequenceAndAchievExist**,
* **SequenceDummy**:VIN vacio,IdSequence=0.
* **SequenceReprogrammed**:Cuando no cumple con los criterios de recirculada por Sequencia Planeada,
* **SequenceRecycled**: Ocurre cuando no cumple con los parámentros de recirculación.

# PLC
Se encarga de la comunicación de los plcs y las lámparas en las estaciones SCAMM.Recibe una mensaje en dependencia del flujo es que se ejecuta.

**Flujos**
Los flujos se conforman según el tipo de abasto secundario de la estación y en algunos casos el status del plc
* Ghost Plc:Se encarga del manejo de la lógica de los ghost plc.Verifica si la parte fue escaneada,actualiza las lámparas,envia señal por signal r a sus clientes y al mirror.Este flujo ocurre cuando el status del plc es Ghost.

   **Ghost PLC**: Un PLC virtual que emula el comportamiento de un PLC real para pruebas sin riesgo sobre la planta.

* Plc Flow: Verifica si la parte fue escaneada,se comunica con el servicio de device para el caso de que el mirror tenga configurarada una GoodConfirm,manda mensajes a sus destinos.Flujo por defecto del sistema.

* Plc Flow VIN:  Verifica si la parte fue escaneada,manda mensajes a sus destinos.Este flujo ocurre cuando el abasto secundario de la estación es Vin_Service.

* Plc Shooter Flow:  Verifica si la parte fue escaneada,manda mensajes a sus destinos.Este flujo ocurre cuando el abasto secundario de la estación es Qar_Service.

* PTL Flow:  .Este flujo ocurre cuando el abasto secundario de la estación es Primary_Supply.

**Destinos**
* **DestinationClient**:Recibe el mensaje del servicio plc y manda a apagar las lámparas.
* **DestinationPTLClient**:Recibe el mensaje del servicio plc y manda a activar la lámpara que le corresponde a esa parte.
* **DestinationPTLClient**:Recibe el mensaje del servicio plc y manda a apagar las lámparas.

**PlcResponse**
Recibe una trama  en byte del plc la cual tiene un codigo y en dependencia de ese code se ejecutan acciones.


**Estrategia de comunicación Ping-Pong**
* **PING** : Mensaje o señal que inicia uno de los lados.
* **PONG** : Respuesta que confirma que el mensaje fue recibido y procesado.
El ciclo se repite para mantener viva la comunicación, verificar que el enlace sigue activo o medir latencia.


# CertLabel Manual Elementos
**FixedCodeFileType**:Especifica el tipo de fichero.

**Fixed Codes**:

**Fixed Codes Value**:

**Fixed Codes Replace**:

**Fixed Codes Files**:

**Fixed Codes Achievement Point Confirm**:

**Fixed Codes Files Achievement**:

# Client Codes
Servicio que se encarga de los códigos de los clientes previamente configurados.
**Flujos**
**Secuencia Dummy**: No actualiza los códigos del cliente.

**Codes to Update**: Obtiene todos los códigos del achievment por el cual paso la secuencia.
   *  Caso SequenceAndAchievExist Achievment de especificación:
       1. Filtra de esos código cuales hay que actualizar (codesUpdate).
       2. Obtiene por el id de la secuencia los code values (codeValues).
       3. Extrae los codeValue que  ya no estan sus code y se van a eliminar (codeValueDelete). 
       4. Obtiene los Codes que no estan sus codeValue y se van a agregar (codeCreate).
       5. Obtiene los codeValueUpdates de los códigos que requieren actualización (codeValuesUpdate).
Según el id de code del codeValueUpdate que requiere actualizacion se corta el valor en la cadena.
Procesa client code buffers


