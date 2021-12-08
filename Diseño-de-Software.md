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

### 5.3.1 E1 - Ingredientes
***Atrinutos***
* codigo
* nombre
* unidad_medida

***Metodos***
* getCodigo(): Integer
* getNombre(): String
* getUnidadMedida(): String
* setNombre(in nombre:String)
* setUnidadMedida(in unidad_medida:String)

### 5.3.2 E2 - Recetas
***Atrinutos***
* id
* cantidad
* ingrediente
* producto

***Metodos***
* getId()
* getCantidad(): Integer
* setCantidad(in cantidad:Integer)
* agregarIngrediente()
* quitarIngrediente()
* getIngredientes(): Ingredientes
* getProducto(): Productos

### 5.3.3 E3 - Productos
***Atrinutos***
* codigo
* nombre
* descripcion
* imagen
* precio

***Metodos***
* getCodigo(): Integer
* getNombre(): String
* getDescripcion(): String
* getImagen(): String
* getPrecio(): Float
* setNombre(in nombre:String)
* setDescripcion(in descripcion:String)
* setImagen(in url:String)
* setPrecio(in precio:Float)

### 5.3.4 E4 - Pedidos
***Atrinutos***
* codigo
* comentario

***Metodos***
* getCodigo(): Integer
* getComentario(): String
* setComentario(in comentario:String)
* agregarProducto()
* quitarProducto()
* getProductos(): Productos
* getMesa(): Mesas

### 5.3.5 E5 - Mesas
***Atrinutos***
* codigo
* ubicacion
* descripcion

***Metodos***
* getCodigo(): Integer
* getUbicacion(): String
* getDescripcion(): String
* setUbicacion(in ubicacion:String)
* setDescripcion(in descripcion:String)

### 5.3.6 Diagrama

<img src="https://i.ibb.co/d0LHczy/DC.png" alt="DC" border="0">