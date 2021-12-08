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
