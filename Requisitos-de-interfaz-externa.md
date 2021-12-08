# 6. Requisitos de interfaz externa

## 6.1 Interfaces de usuario.

La manera de operar con la aplicación es netamente dando click. Ninguna de las opciones está diseñada para ingresar información por teclado. Las calificaciones del servicio serán de selección múltiple y para aumentar la cantidad de producto lo hará con botones + y para disminuir, el botón -.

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
