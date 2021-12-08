# 5 Diseño de Software

## 5.1 Modelo de datos

### 5.1.1 E1 - Ingredientes
* codigo
* nombre
* unidad_medida

### 5.1.2 E2 - Recetas
* id
* cantidad
* ingrediente
* producto

### 5.1.3 E3 - Productos
* codigo
* nombre
* descripcion
* imagen
* precio

### 5.1.4 E4 - Pedidos
* codigo
* comentario

### 5.1.5 E5 - Mesas
* codigo
* ubicacion
* descripcion

### 5.1.6 Modelo

<img src="https://i.ibb.co/fF0Lnww/MER.png" alt="MER" border="0">

## 5.2 Diagramas de secuencia
### 5.2.1 DS-1 Carrito de compras

**Cliente**
1. Buscar productos
3. Agregar producto al carrito
5. Modificar productos del carrito
6. Quitar productos del carrito
7.Realizar pedido

**Sistema**
<br/>&nbsp;&nbsp;&nbsp;
2. Listar productos
<br/>&nbsp;&nbsp;&nbsp;
4. Mostrar carrito
<br/>&nbsp;&nbsp;&nbsp;
8. Enviar pedido <br/>

**Restaurante**
<br/>&nbsp;&nbsp;&nbsp;
9. Entregar productos <br/>

<img src="https://i.ibb.co/hWtxs0b/DS-1.jpg" alt="DS-1" border="0">

### 5.2.2 DS-2 Login

**Cliente**
<br/>&nbsp;&nbsp;&nbsp;
2. Envía datos

**Sistema**
1. Muestra Formulario
3. Valida datos
4. Envía respuesta

<img src="https://i.ibb.co/8XCRtX5/DS-2.jpg" alt="DS-2" border="0">

## 5.3 Diagrama de clases