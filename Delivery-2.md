## 1. Architecture & Data 
### 1.1. Deployment Diagram
<img width="950" height="370" alt="Diagrama_despliegue drawio" src="https://github.com/user-attachments/assets/b5f504f6-f77e-4440-a613-cb7b07332ea3" />

### 1.2. Component Diagram 
<img width="950" height="270" alt="image" src="https://github.com/user-attachments/assets/76a8621a-d4c6-49b8-bb2b-3782acbe4918" />

### 1.3. Data Model

<img width="1052" height="607" alt="Modelo de datos" src="https://github.com/user-attachments/assets/2f33d2b6-935d-4612-b750-cb08bb9b07e0" />


## 2. Mockups

![Untitled (1)](https://github.com/user-attachments/assets/73e69fb6-d3ad-41f0-ad13-54ed3dfcebd5)

### 1. ¿Qué? – Principales grupos de contenido

•Homepage: acceso al sistema con inicio de sesión.

•Menú (Landing): listado de productos con descripción, precio y opción de agregar al carrito.

•Carrito: resumen de productos seleccionados, subtotal, impuestos y total.

•Confirmar pedido: formulario con datos adicionales (nombre cliente, mesa/para llevar, observaciones).

•Vista Admin: menú de gestión (activar/desactivar productos, eliminar productos, administrar usuarios, consultar historial).

### 2. ¿Dónde? – Estructura de la información

•Mesero:

Menú → Carrito → Confirmar pedido.

Flujo lineal y sencillo orientado al registro de órdenes.

•Administrador:

Menú Admin: activar/desactivar productos visibles al mesero.

Gestión backend: usuarios, historial, productos.

## Estructura jerárquica:

• Homepage (acceso)

   Vista Mesero

   Menú

   Carrito

   Confirmar pedido

•Vista Administrador

   Menú con opciones de control de productos

   Backend con gestión de usuarios e historial
### 3. ¿Cómo? – Interacción y visualización de la interfaz de usuario

•Flujo Mesero:

Ingresa → Menú (elige productos).

Carrito (ve el total y detalles).

Confirmar pedido (añade nombre del cliente/ mesa, consumir en el local/para llevar, observaciones).

Confirmar orden (pedido queda registrado en el sistema).

•Flujo Administrador:

Ingresa → Menú Admin.

Gestiona productos (activar/desactivar, eliminar).

Desde el backend: agrega usuarios, productos o consulta historial de pedidos.

### 3. Repository 
<img width="1448" height="606" alt="image" src="https://github.com/user-attachments/assets/e95f520c-bf09-4194-8d38-ac75a0ff6f21" />


