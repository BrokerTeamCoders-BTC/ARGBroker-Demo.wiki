# **Base de Datos** 🗂

Diagrama de la Base de Datos del proyecto (**ARGBroker Demo**) solicitado por la carrera _"Desarrollo de Software"_ en el _Instituto Superior Politécnico Córdoba_ (ISPC).

## Diagrama:
![](https://github.com/BrokerTeamCoders-BTC/ARGBroker-Demo/blob/ac91606d41303df2afd0e00de3a305fc59629671/MediaDB/Diagrama%20ER_ProyectoIntegrador%20(1).png)

## Cuadro de Entidades y Atributos:

| Entidad | Descripción | Atributos |
|---------|-------------|-----------|
| Inversor | Almacena los datos correspondientes de cada usuario registrado. | * id_inversor<br> * id_tipo_documento<br> * documento<br> * mail<br> * nombre_apellido<br> * id_tipo_inversor<br> * perfil | 
| TipoDocumento | Registra el tipo de documento al que está asociado el inversor (DNI, CUIL, etc). | * id_tipo_documento<br> * nombre_tipo_documento<br> * formato |
| TipoInversor | Registra el tipo de inversor que es el usuario, según la Personalidad Fiscal (Ejemplo: Física, Jurídica). | * id_tipo_inversor<br> * nombre_tipo_inversor |
| Cuenta | Almacena los datos de cada cuenta asociada a cada usuario. | * numero_cuenta<br> * id_tipo_cuenta<br> * fecha_creacion<br> * id_inversor |
| SaldoXCuenta | Tabla que registra el saldo que tiene y el tipo de moneda/s que utiliza la cuenta. | * numero_cuenta<br> * id_moneda<br> * saldo<br> * id_saldo |
| TipoCuenta | Tabla utilizada para identificar el tipo de cuenta (Demo, NoDemo). | * id_tipo_cuenta<br> * tipo_cuenta |
| Moneda | Registra el tipo de moneda que se esta utilizando para operar. | * id_moneda<br> * nombre |
| Transaccion | Registra cada transacción realizadas en las cuentas de los inversores. | * id_transaccion<br> * id_tipo_transaccion<br> * id_moneda<br> * fecha_hora<br> * cantidad_acciones<br> * id_accion<br> * id_comision<br> * monto_total<br> * numero_cuenta |
| TipoTransaccion   | Define los diferentes tipos de transacciones que se pueden realizar. | * id_tipo_transaccion<br> * nombre |
| Comision | Define las comisiones aplicables a las transacciones. | * id_comision<br> * nombre<br> * porcentaje_aplicable |
| Accion | Almacena los datos de cada acción disponible en el mercado. | * id_accion<br> * simbolo<br> * nombre_empresa |
| PrecioXAccion | Almacena los precios de las acciones en el mercado a lo largo del tiempo. | * id_accion<br> * fecha_hora<br> * precio_actual_compra<br> * precio_actual_venta |
| DetalleAccion | Almacena el detalle diario de las acciones. | * id_accion<br> * fecha<br> * precio_apertura<br> * cantidad_compra_diaria<br> * cantidad_venta_diaria<br> * minimo_diario<br> * maximo_diario<br> * variacion_diaria<br> * ultimo_cierre |

## Cuadro de Claves y Relaciones:
| Atributo | Clave | Relación | Cardinalidad |
|----------|-------|----------|-------------|
| **id_inversor** | PK de la tabla **Inversor** | Es FK en la tabla **Cuenta** | Su cardinalidad es 1:N. Cada usuario puede tener asignada muchas cuentas, y cada cuenta le pertenece a un unico usuario. |
| **id_tipo_documento** | PK de la tabla **TipoDocumento** | Es FK en la tabla **Inversor** | Su cardinalidad es 1:N. Cada tipo de documento le pertenece  a un unico usuario, y cada usuario puede tener su cuenta asociada a multiples tipos de documento, ya sea cuil, dni, pasaporte, etc |
| **id_tipo_inversor** | PK de la tabla **TipoInversor** | Es FK en la tabla **Inversor** | Su cardinalidad es 1:N. Cada tipo de inversor puede estar asociado a un unico usuario, y cada usuario puede tener varios tipo de inversor, según su cuenta. Ya sea un tipo de inversor particular, o una empresa, organización etc. |
| **numero_cuenta** | PK de la tabla **Cuenta** | Es FK de las tablas **SaldoXCuenta** y **Transacción** | Sus cardinalidades son 1:N. Cada cuenta puede tener multiples saldos, y el saldo le pertenece a una unica cuenta. Cada cuenta puede realizar muchas transacciones, cada transacción esta realizada por una unica cuenta. |
| **id_tipo_cuenta** | PK de la tabla **TipoCuenta** | Es FK de la tabla **Cuenta** | Su cardinalidad es 1:N. Cada cuenta tiene un unico tipo de cuenta, el tipo de cuenta pueden tenerlo multiples cuentas. |
| **id_saldo** | PK de la tabla **SaldoXCuenta** |  |  | 
| **id_moneda** | PK de la tabla **Moneda** | Es FK de las tablas **SaldoXCuenta** y **Transaccion** | Su cardinalidad es 1:N. Cada moneda le puede pertenecer a muchos saldos por cuenta, cada saldo por cuenta tiene una unica moneda para operar. Cada moneda esta relacionada con muchas transacciónes, cada transacción tiene una unica moneda registrada. |
| **id_transaccion** | PK de la tabla **Transaccion** | | | 
| **id_comision** | PK de la tabla **Comision** | Es FK de la tabla **Transaccion** | Su cardinalidad es 1:N. Cada comisión puede estar relacionada con multiples transacciones, cada transacción puede estar relacionada con una unica comisión. |
| **id_tipo_transaccion** | PK de la tabla **TipoTransaccion** | Es FK de la tabla **Transaccion** | Su cardinalidad es 1:N. Cada tipo de transacción puede estar relacionada con multiples transacciones, cada transacción tiene un unico tipo de transacción. |
| **id_accion** | PK de las tablas **Accion** , **PrecioXAccion** y **DetalleAccion** | Es FK de las tablas **Transaccion**, **PrecioXAccion** y **DetalleAccion**. | Su cardinalidad es N:1. Cada acción esta relacionada con multiples transacciones, cada transacción esta relacionada con una unica acción. Cada accion puede tener multiples precios por acción, cada precio por acción le pertenece a una unica acción. Cada acción puede tener muchos detalles por acción cada detalle por acción le pertenece a una unica acción. |
| **fecha hora** | PK de la tabla **PrecioXAccion** | | |
| **fecha** | PK de la tabla **DetalleAccion** | | | 



       

## Explicación por tablas:
 
* **Inversor |** Almacena los datos de los usuarios. En donde cada usuario tiene un identificador único (**_“id_inversor”_**), el cuál es clave primaria de la tabla, y a su vez es clave foránea por la cual se relaciona con la tabla **Cuenta**: Los demás atributos son **_“documento”_**, **_“mail”_**, **_“nombre_apellido”_**, **_perfil_**, **_“id_tipo_documento”_**(relaciona la tabla **“TipoDocumento”**), **_“id_tipo_inversor”_**(relaciona la tabla **TipoInversor**)

* **Tipo de Documento |** Tabla que registra el tipo de documento al que está asociado el inversor (Ejemplo: DNI, CUIL, etc). Está relacionada con la tabla **“Inversor”** a través de la clave foránea **_“id_tipo_documento”_** (la cual es clave primaria en **_“TipoDocumento”_**). Los demás atributos de esta tabla son **_“nombre_tipo_documento”_** y **_“formato”_**.

* **TipoInversor |** Tabla que registra el tipo de inversor que es el usuario, según la Personalidad Fiscal. Declarado en el atributo **_“nombre_tipo_inversor”_**. Se relaciona con la tabla **“Inversor”** por medio de la clave foránea **_“id_tipo_inversor”_** (clave primaria de **TipoInversor**).

* **Cuenta |** Almacena los datos relacionados a la cuenta, la cual está identificada por medio de la clave primaria **_“numero_cuenta”_**(que también a su vez es clave foránea en la relación con **_“SaldoXCuenta”_** y con **_“Transaccion”_**). Cada cuenta está asociada a un único inversor por medio del atributo **_“id_inversor”_** , sus demás atributos son **_“fecha_creacion”_** y **_“id_tipo_cuenta”_** el cual es una clave foránea que la relaciona con **TipoCuenta**.

* **TipoCuenta |** Tabla utilizada para identificar el tipo de cuenta (Demo, NoDemo). Se identifica por su clave primaria **_“id_tipo_cuenta”_**, con la cual se relaciona la tabla “Cuenta” (al ser clave foránea en esta). Su otro atributo es **_“tipo_cuenta”_**.

* **SaldoXCuenta |**  Tabla que registra el saldo que tiene y el tipo de moneda/s que utiliza la cuenta. Está identificado por medio de la clave primaria **_“id_saldo”_**. Sus demás atributos son **_“saldo”_**, **_“id_moneda”_**(clave foránea con la que se relaciona con la tabla **Moneda**) y **_“numero_cuenta”_**(Clave foránea que la relaciona con la tabla **Cuenta**) en donde una cuenta puede tener muchos saldos, pero cada saldo pertenece a una única cuenta (N:1). 

* **Transaccion |** Tabla que documenta la información de las transacciones realizadas por el usuario. Está identificada por medio de la clave primaria  **_“id_transaccion”_**. Sus demás atributos son **_“id_tipo_transaccion”_**(clave foránea que la relaciona con **TipoTransaccion**), **_“id_moneda”_**(clave foránea que la relaciona con la tabla **Moneda**), **_“fecha_hora”_**, **_“cantidad_acciones”_**, **_“id_acciones”_**(clave foránea que la relaciona con **Acciones**), **_“id_ comisión”_**(clave foránea que la relaciona con la tabla **Comisión**), **_“monto total”_** y **_“numero_cuenta”_**(clave foránea que la relación a con la tabla **Cuenta**)

* **Moneda |** Tabla que registra el tipo de moneda que se esta utilizando para operar. Se identifica por medio de su clave primaria **_“id_moneda”_**(permite relacionar la tabla **Transaccion** y **SaldoXCuenta**, es clave foránea en ellas) y su otro atributo es **_“nombre”_**. 

* **TipoTransaccion |** Tabla que registra el tipo de transacción que el usuario realiza (Compra, Venta, etc). Se identifica por medio de su clave primaria **“id_tipo_transaccion”**(permite relacionar la tabla **Transaccion**, es clave foránea en ella) y su otro atributo es **_“nombre”_**.

* **Comision |** Tabla que registra los tipos y montos de comisión del broker. Está identificado mediante su clave primaria **_“id_comision”_**(que permite relacionar la tabla **Transaccion**, es clave foránea en ella) y sus demás atributos son **_“nombre”_** y **_“porcentaje_aplicable”_**.

* **Accion |** Tabla que registra la información general por acción disponible. Se identifica mediante su clave primaria **_“id_accion”_**(permite la relación con la tabla **Transaccion**, es clave primaria en ella) y sus demás atributos son **_“simbolo”_** y **_“nombre_empresa”_**.

* **PrecioXAcción |** Almacena el precio de cada acción a lo largo del tiempo. Se identifica mediante sus claves primarias **_“fecha_hora”_** y **_“id_accion”_**(que a su vez es clave foránea y la relaciona con la tabla **Accion**) y sus demás atributos son **_“precio_actual_compra”_** y **_“precio_actual_venta”_**.

* **DetalleAccion |** Tabla que guarda los detalles diarios de cada acción. Están identificadas mediante sus claves primarias **_“fecha”_** y **_“id_accion”_** (que a su vez es clave foránea y permite la relación con la tabla **Accion**) y sus demás atributos son **_“precio_apertura”_**, **_“cantidad_compra_diaria”_**, **_“cantidad_venta_diaria”_**, **_“minimo_diario”_**, **_“maximo_diario”_**, **_“variacion_diaria”_**, **_“ultimo_cierre”_**.
