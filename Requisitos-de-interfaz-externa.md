# 6. Requisitos de interfaz externa

## 6.1 Interfaces de usuario.

La manera de operar con la aplicación es netamente dando click. Ninguna de las opciones está diseñada para ingresar información por teclado. Las calificaciones del servicio serán de selección múltiple y para aumentar la cantidad de producto lo hará con botones + y para disminuir, el botón -.

### 6.1.1 Interfaz Usuario IU-01
* **CU05:** BUSCAR PRODUCTOS
<img src="https://i.ibb.co/P674w7W/IU-1.jpg" alt="IU-1" border="0">

### 6.1.2 Interfaz Usuario IU-02
* **CU01:** AGREGAR AL CARRITO
* **CU02:** REALIZAR PEDIDO
* **CU03:** CANCELAR PEDIDO
<img src="https://i.ibb.co/BBYPKdX/IU-2.jpg" alt="IU-2" border="0">

### 6.1.3 Interfaz Usuario IU-03
* **CU04:** CONSULTAR PEDIDOS
* **CU11:** DESPACHAR PEDIDOS
<img src="https://i.ibb.co/r0KRPsD/IU-3.jpg" alt="IU-3" border="0">

### 6.1.4 Interfaz Usuario IU-04
* **CU09:** CRUD PRODUCTOS
* **CU08:** CRUD MESAS
<img src="https://i.ibb.co/p3nVSs2/IU-4.jpg" alt="IU-4" border="0">

### 6.1.5 Interfaz Usuario IU-05
* **CU09:** CRUD PRODUCTOS
<img src="https://i.ibb.co/58fGDDw/IU-5.jpg" alt="IU-5" border="0">

## 6.2 Interfaces de Hardware

Los tipos de dispositivos admitidos son únicamente tablets. 

## 6.3 Interfaces de Software

El sistema usará conexión local SQLite 3 y firebase para la comunicación web. No se tendrá conexión con ningún otro tipo de software.

**Los datos que se ingresarán al sistema son los siguientes:**
* Productos.
**Propósito:** Ingresar características, precios, imágenes, cantidad.
*Mesas.
**Propósito:** Crear nuevas mesas.

**Los datos de salida del sistema son los siguientes:**
* Productos.
**Propósito:** Visualizar productos.
* Pedidos.
**Propósito:** Consultar pedidos despachados y los existentes.

## 6.4 Interfaces de comunicaciones.

Las tablets deberán estar conectadas en red y establecer comunicación con el servidor de base de datos. Se usará estándar de comunicación HTTPS. No se establecerán protocolos de cifrado de datos.
