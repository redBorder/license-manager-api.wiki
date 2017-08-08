Las licencias están asociadas a un _cluster_ en concreto, es decir, cada
contiene una identificación única para el _cluster_ al que está asociado.
Tratar de añadir una licencia generada para un _cluster_ diferente dará error.
En el caso del licenciamiento por organización, cada licencia estará asociada
a una pareja _cluster_-organización.

Los usuarios pertenecientes a un grupo puede realizar peticiones para los
_clusters_ asociados al grupo.

### _Pool_ de licencias

Cuando se acepta (por parte de un gestor) una petición, se generará un
*_pool_ de licencias*. Un _pool_ permite a los usuarios generar licencias
de forma autónoma. Un _pool_ sólo permite generar licencias asociadas al _cluster_
para el que ha sido aprobado.

Del _pool_ podrán extraerse licencias hasta que se agote o expire.

.Atributos de un _pool_ de licencias
[cols="p,3p,2p", options="header"]
|===============================================================================
| Atributo
| Descripción
| Posibles valores

| ID del _pool_
| Identifica de forma unívoca al _pool_
| UID

| ID del grupo
| Identifica el grupo al que pertenece el _pool_
| UID

| [[duracion-licencias]]Duración de licencias
| Tiempo de validez de las licencias generadas
| 1, 2, 12 o 36 meses

| Expiración
| Fecha antes de la cual debe haber sido activado
| Fecha

| Estado
| Indica el estado de validez del _pool_ de liciencias
| "Vigente", "Pendiente de aprobación", "Rechazado" o "Expirado"

| Límite diario
| Indica el número máximo de datos (en Megabytes) que pueden recibirse en un
  periodo de 24h.
| 500, 1500, 3000, 10000, 25000, 50000, 100000, 250000 o 500000 Megabytes

| Sensores
| Número de sensores de cada tipo.
| <<tipo-sensores>>


| Comentarios
| Notas añadidas por los usuarios
| Texto arbitrario
|===============================================================================

[[tipo-sensores]]
.Sensores de cada tipo que puede contener un _pool_
[options="header"]
|===============================================================================
2+^| Redborder                                           ^| Teldat
| Sesores IPS | 10, 25, 50, 100, 250, 500 o 1000     .2+^.^| Cualquier número
| Otros sensores | Cualquier valor
|===============================================================================

### Licencias

Para obtener una licencia se debe generar a través de un _pool_ de licencias.

[cols="p,3p,2p", options="header"]
|===============================================================================
| Atributo
| Descripción
| Posibles valores

| ID de licencia
| ID único de la liencia generada.
| UID

| ID de _Cluster_
| ID único del _cluster_ para el que la licencia es válido. Se toma el valor
  del _pool_ del cual se extrae
| UID

| ID de organización
| Sólo en caso de que la licencia se haya generado en
  <<modo-organizacion, modo organización>>. Limita la validez de la licencia a
  una organización dentro de un _cluster_.
| UID o vacío (campo opcional)

| Expiración
| Fecha en la que la licencia dejará de tener validez en el _cluster_. Se
  calcula en función de la duración de la
  <<duracion-licencias, duración de las
   licencias>> del _pool_ del que se ha
  extraído.footnote:[El periodo de validez de una licencia comienza en el
  momento que es generada.]
| Fecha

| Lista de sensores
| Sensores para los que es válida la licencia.
| Lista

| Cuota diaria
| Cantidad diaria de datos que permite enviar la licencia.
| Megabytes
|===============================================================================

### Licencias _trials_

Para cada _cluster_ debe ser posible generar una licencia de prueba válida
durante un mes. La licencia no tendrá ningún tipo de limitación durante el mes
en el que es válida.

Para cada _cluster_ sólo se permitirá generar una licencia _trial_.

[IMPORTANT]
La plataforma no debe olvidar nunca las organizaciones y _clusters_ aunque
hayan sido eliminados por un usuario, puesto que permitiría el abuso de las
licencias _trials_.

Como caso excepcional, las licencias _trials_ no son generadas a través de un
_pool_. Las licencias _trials_ podrán ser para _clusters_ de tipo Redborder o
Teldat.