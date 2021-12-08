# 3. Requisitos Funcionales

## 3.1 RF-01

### 3.1.1 Identificador:
RF-01

### 3.1.2 Descripción:
Registrar la información de un producto nuevo.

### 3.1.3 Entradas
* **Código:** Código único del producto. Obligatorio. Campo alfanumérico (UUID).
* **Descripción:** Descripción del producto. Campo texto.
* **Ingredientes:** Campo ti
* **Imágenes:** Campo para subir imágenes del producto. Campo tipo texto.
* **Precio:** Precio del artículo. Tipo float.

### 3.1.4 Salidas
* Mensaje tipo alerta indicando que se ha agregado el producto con éxito.
* Mensaje tipo alerta indicando que falta información por suministrar.

### 3.1.5 Prioridad:
Alta

### 3.1.6 Casos de uso relacionados:
* CU-09
* CU-10


## 3.2 RF-02

### 3.2.1 Identificador:
RF-02

### 3.2.2 Descripción:
Registrar la información de una mesa nueva.

### 3.2.3 Entradas
* **Código:** Código único de la mesa. Obligatorio. Campo numérico.
* **Descripción:** Descripción de la mesa. Campo texto.
* **Ubicación:** Ubicación de la mesa en el establecimiento. Campo texto.

### 3.2.4 Salidas
* Mensaje tipo alerta indicando que la mesa se ha agregado con éxito.
* Mensaje tipo alerta indicando que falta información por suministrar.

### 3.2.5 Prioridad:
Alta

### 3.2.6 Casos de uso relacionados:
* CU-08


## 3.3 RF-03

### 3.3.1 Identificador:
RF-03

### 3.3.2 Descripción:
Consultar pedidos pendientes y despachados.

### 3.3.3 Entradas
* Sin entradas

### 3.3.4 Salidas
* Lista de pedidos pendientes y despachados con la respectiva mesa. Se mostrará: (código del pedido, productos del pedido, precios, mesa).

### 3.3.5 Prioridad:
Alta

### 3.3.6 Casos de uso relacionados:
* CU-04


## 3.4 RF-04

### 3.4.1 Identificador:
RF-04

### 3.4.2 Descripción:
Carrito de compras

### 3.4.3 Entradas
* Buscar producto.
* Modificar producto.
* Agregar al carrito de compras.
* Realizar pedido.
* Cancelar pedido.
* Consultar pedido.

### 3.4.4 Salidas
* Lista de productos seleccionados.
* El pedido se ha realizado con éxito.
* El pedido se ha cancelado con éxito.
* Lista de pedido realizado.

### 3.4.5 Prioridad:
Alta

### 3.4.6 Casos de uso relacionados:
* CU-01
* CU-05
* CU-06
* CU-07