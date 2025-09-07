## 1. Architecture & Data 
##  1.1. Deployment Diagram
<img width="950" height="370" alt="Diagrama_despliegue drawio" src="https://github.com/user-attachments/assets/b5f504f6-f77e-4440-a613-cb7b07332ea3" />

##  1.2. Component Diagram 
<img width="950" height="270" alt="image" src="https://github.com/user-attachments/assets/76a8621a-d4c6-49b8-bb2b-3782acbe4918" />

### 1.3. Data Model

<img width="1052" height="607" alt="Modelo de datos" src="https://github.com/user-attachments/assets/2f33d2b6-935d-4612-b750-cb08bb9b07e0" />

# 2. Mockups

<img width="872" height="591" alt="image" src="https://github.com/user-attachments/assets/4c28a466-c043-49af-9e1f-16771265573b" />
<img width="751" height="795" alt="image" src="https://github.com/user-attachments/assets/a119432c-46bb-4aad-90ad-bae421d8e069" />
<img width="940" height="723" alt="image" src="https://github.com/user-attachments/assets/d0e0a983-c79a-4d08-96ab-c44f5155e625" />
<img width="961" height="646" alt="image" src="https://github.com/user-attachments/assets/0367503a-e357-41e8-a58c-f020c7ecafe1" />

<img width="727" height="818" alt="image" src="https://github.com/user-attachments/assets/7575d181-58c5-415a-afdb-99a3752f5d80" />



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

# 3. Repository 
<img width="1448" height="606" alt="image" src="https://github.com/user-attachments/assets/e95f520c-bf09-4194-8d38-ac75a0ff6f21" />
##  4. Video
[video](https://youtu.be/Gw6Nx5mgFkQ?si=wnNC34rlWjB3TOtK)
# 5. Project Management
## Weekly Meetings

### Week 5:
After completing the presentation of the first deliverable, we met on Saturday to assign the coding tasks for the next sprint. The goal was to ensure that these tasks were related to one another, allowing each member to make progress independently while building on what had already been developed in Sprint 1. From the beginning, we prioritized the creation of the administrative profile so that it would not become a problem later, since delaying it could imply restructuring the entire system.

### Week 6:
This week, the team member responsible for the database began building the login module to capture the required user information. Meanwhile, the design team worked on improving the initial forms, which had been created in a very basic but functional way during Sprint 1. The improvements sought to preserve the original style while making the forms more user-friendly.

### Week 7:
The tasks for Deliverable #2 were divided among team members, and a meeting was held where the database lead explained the changes made after receiving the professor’s feedback. The adjustments included simplifying the system by distributing certain functionalities into separate apps in Django. Additionally, we verified that for the platform to work across multiple devices simultaneously, deployment would be necessary. However, we acknowledged that the current deployment method would be inefficient if the number of users increased significantly.

### Week 8:
The team carried out an internal feedback session focused on the design of the diagrams. We also divided the speaking parts for the video recording and agreed on the details that each member needed to improve in their assigned tasks. Finally, we discussed whether the use of React would be necessary, and we updated the GitHub repository with the items completed up to that point.

## Sprint Retrospective

### Continue doing (best practices):

* Assigning tasks equitably, which has allowed each member to stay focused on their responsibilities.

* Maintaining constant communication and providing feedback among team members, especially regarding deliverables.

* Preserving the collaborative spirit, which has been our main strength so far.

### Stop doing (process problems):

Working with insufficient documentation in the code. This sometimes makes it difficult to identify dependencies between components, and delays occur when one member cannot proceed without another’s progress.

### Start doing (process improvements):

* Documenting tasks more thoroughly in GitHub, including evidence of completed work, to clearly verify progress.

* Creating and updating new tasks in the repository for the details that still need to be finalized or improved.