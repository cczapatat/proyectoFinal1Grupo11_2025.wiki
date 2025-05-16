# Manual de Usuario: SmartStock

## **1. Introducción**

**SmartStock** es una solución web integral diseñada para optimizar la gestión interna de insumos. Esta aplicación centraliza y facilita las siguientes operaciones clave dentro de su organización.

### **1.1. Funcionalidades Principales para Administradores (Admin)**

#### **1.1.1. Asignar Clientes a Vendedores**
Permite la asignación de clientes (previamente registrados en el sistema) a vendedores (igualmente registrados). Esta función ayuda a establecer y gestionar carteras de clientes específicas para cada vendedor.

#### **1.1.2. Gestión de Productos**
Administración individual de productos, incluyendo las siguientes acciones:
* **Crear Producto:** Registrar un nuevo producto en el sistema con todos sus detalles.
* **Listar Productos:** Visualizar la lista de productos existentes.
* **Modificar Producto:** Actualizar la información de un producto previamente registrado.

*(Nota: Las secciones detalladas para Crear y Modificar productos se encuentran más adelante en la guía web.)*

#### **1.1.3. Operaciones Masivas**
Facilita la carga y modificación masiva de información en el sistema, optimizando el tiempo para grandes volúmenes de datos relacionados con productos y fabricantes.

* **Crear Fabricantes Masivamente:** Cargar un archivo CSV con la información de múltiples fabricantes para registrarlos simultáneamente en el sistema.
* **Crear Productos Masivamente:** Cargar un archivo CSV con la información de nuevos productos para su registro masivo.
* **Modificar Productos Masivamente:** Cargar un archivo CSV con información actualizada de productos ya existentes para aplicar cambios de forma masiva.

#### **1.1.4. Gestión de Vendedores**
* **Registrar Vendedor:** Dar de alta a nuevos vendedores en el sistema, especificando sus datos y credenciales.

#### **1.1.5. Gestión de Bodegas**
* **Registrar Bodega:** Añadir nuevas bodegas al sistema, detallando su información relevante.

#### **1.1.6. Asignar Productos a Bodegas**
Permite asignar productos específicos a diferentes bodegas, definiendo las cantidades correspondientes. Estas asignaciones constituyen y actualizan el stock disponible en el sistema.

### **1.2. Funcionalidades Principales para Vendedores**

#### **1.2.1. Creación de Pedidos**
Un vendedor (o un administrador) puede generar nuevas solicitudes de pedidos para un cliente específico. El sistema muestra la información de stock disponible para facilitar la selección de productos.

#### **1.2.2. Gestión de Clientes**
Herramientas para la visualización y consulta de la información de los clientes asignados.

* **Listar Clientes Asignados:** Permite al vendedor ver la lista de clientes que tiene bajo su gestión.
* **Consultar Productos por Fabricante:** Permite visualizar los diferentes productos ofrecidos por un fabricante específico. *(Nota: Esta funcionalidad podría estar relacionada con la consulta de catálogo general más que con un cliente específico)*.

#### **1.2.3. Creación de Alarmas de Stock**
Registrar alertas para monitorear cambios (incrementos o disminuciones) en el stock de productos específicos.

### **1.3. Configuraciones Generales**

#### **1.3.1. Selección de Idioma**
El sistema permite al usuario seleccionar su idioma de preferencia para la visualización de la información y la interfaz web en general. Los idiomas disponibles son: Español (Colombia), Inglés (Reino Unido) y Español (Argentina).

## **2. Requisitos del Sistema**

* **Navegador Web:** Se recomienda utilizar la última versión de navegadores modernos (Ej: Chrome, Firefox, Edge, Safari).
* **NodeJS:** Versión 18.20.8 o superior.
* **NPM (Node Package Manager):** Versión 10.8.2 o superior.
* **Conexión a Internet:** Requerida para el acceso y funcionamiento de la aplicación.

## **3. Guía Web Detallada**

**Ruta de Acceso Web:** [http://130.211.32.9](http://130.211.32.9)

### **3.1. Inicio de Sesión (Login)**

Al acceder a la ruta web, se mostrará la pantalla de inicio de sesión.
1.  Ingrese su **correo electrónico** registrado en el campo correspondiente.
2.  Ingrese su **contraseña** en el campo correspondiente.
3.  Haga clic en el botón **_Iniciar Sesión_**.

<img width="700" alt="Pantalla de login - campos vacíos" src="https://github.com/user-attachments/assets/f6fa92bd-b55c-46d9-923c-55de60a0f4d5" />
<br/>
*Ejemplo con campos diligenciados:*
<img width="700" alt="Pantalla de login - campos diligenciados" src="https://github.com/user-attachments/assets/488e4727-7cfb-40c7-85ed-369977f9d6ca" />

Tras una autenticación exitosa, observará un mensaje de confirmación.
<img width="350" alt="Mensaje de inicio de sesión exitoso" src="https://github.com/user-attachments/assets/efd19406-1dbd-4cde-83f4-775a2137ea12" />

### **3.2. Cierre de Sesión (Logout)**

Para cerrar la sesión activa en el sistema:
1.  Haga clic en el ícono de menú ubicado en la esquina superior derecha de la pantalla para desplegar el menú lateral.
    <img width="75" alt="Icono de menú superior derecho" src="https://github.com/user-attachments/assets/99c74486-4f38-4836-8f56-665ac8c53391" />
2.  Una vez desplegado el menú lateral, navegue hasta el final del mismo.
    <img width="250" alt="Menú lateral desplegado" src="https://github.com/user-attachments/assets/6592a524-0410-45ec-892f-c53ea0830608" />
3.  Haga clic en el botón **_Cerrar Sesión_** (puede aparecer como "Cerrar").
    <img width="300" alt="Botón Cerrar Sesión en menú lateral" src="https://github.com/user-attachments/assets/ee980fb2-ad5c-4e73-844b-00a2919a85d0" />

_Nota: El menú lateral desplegado también permite la navegación a las diferentes funcionalidades del aplicativo._

### **3.3. Asignar Clientes a Vendedores (Admin)**

Esta funcionalidad permite a los administradores asignar o reasignar clientes a los vendedores registrados.

1.  En el menú lateral, haga clic en la opción **_Asignar_** (o "Asignar Clientes").
    <img width="250" alt="Opción Asignar en menú lateral" src="https://github.com/user-attachments/assets/bf092527-edca-4dcc-ba78-214c7a385dd6" />

2.  Se mostrará una vista con dos listados principales:
    * **Lista de Vendedores (izquierda):** Muestra los vendedores registrados, con opciones de paginación si la lista es extensa.
    * **Lista de Clientes (derecha):** Muestra los clientes registrados, también con paginación.
    <img width="700" alt="Vista de asignación de clientes a vendedores" src="https://github.com/user-attachments/assets/c830b532-3025-45e6-a393-c8fdbb27fe7e" />

3.  **Seleccione un Vendedor:** En la lista de vendedores (izquierda), haga clic en el checkbox de la primera columna correspondiente al vendedor deseado. La fila del vendedor seleccionado se resaltará (por ejemplo, en color naranja).
    Al seleccionar un vendedor, los clientes actualmente asignados a él se marcarán automáticamente (checkbox sombreado) en la lista de clientes (derecha). Los clientes no asociados a ese vendedor mostrarán su checkbox en blanco.
    <img width="700" alt="Vendedor seleccionado y clientes asociados resaltados" src="https://github.com/user-attachments/assets/12e2f0c0-141b-4200-9967-19b7a1012775" />

4.  **Asignar/Reasignar Clientes:**
    * Para asignar un nuevo cliente al vendedor seleccionado, marque el checkbox del cliente deseado en la lista de la derecha.
    * Para desasociar un cliente, desmarque su checkbox (si aplica, dependiendo de la lógica de la interfaz).
    * Una vez realizados los cambios, haga clic en el botón **_Guardar_**.
    <img width="700" alt="Seleccionando un nuevo cliente para asociar y botón guardar" src="https://github.com/user-attachments/assets/f9c71ff2-34f5-4e11-aba6-96292f5fcf85" />

5.  Si la operación es exitosa, se mostrará un mensaje de confirmación.
    <img width="350" alt="Mensaje de operación exitosa" src="https://github.com/user-attachments/assets/ddcee975-2bf1-47b4-ab4a-e0dabd72e505" />

    **Importante:** Un cliente solo puede estar asociado a un vendedor a la vez. Si asigna un cliente que ya estaba asociado a otro vendedor, esta asociación previa será reemplazada por la nueva al guardar los cambios.
    <img width="700" alt="Ejemplo de vendedor sin clientes asociados" src="https://github.com/user-attachments/assets/d158743c-9c7a-4b5d-9da2-6870f4955c16" />

### **3.4. Gestión de Productos (Admin)**
*(Esta sección describe cómo acceder a las funcionalidades de productos. Las subsecciones detallan las operaciones específicas.)*

#### **3.4.1. Crear Producto**
*(Contenido pendiente de agregar: Pasos detallados e imágenes para crear un producto)*

#### **3.4.2. Modificar Producto**
*(Contenido pendiente de agregar: Pasos detallados e imágenes para modificar un producto)*

### **3.5. Operaciones Masivas (Admin)**
*(Esta sección describe cómo acceder a las funcionalidades de carga masiva.)*

#### **3.5.1. Crear Fabricantes Masivamente**
*(Contenido pendiente de agregar: Pasos detallados e imágenes para la carga masiva de fabricantes)*

#### **3.5.2. Crear Productos Masivamente**
*(Contenido pendiente de agregar: Pasos detallados e imágenes para la carga masiva de productos)*

#### **3.5.3. Modificar Productos Masivamente**
*(Contenido pendiente de agregar: Pasos detallados e imágenes para la modificación masiva de productos)*

### **3.6. Gestión de Vendedores (Admin)**

#### **3.6.1. Registrar Nuevo Vendedor**

1.  En el menú lateral, haga clic en la opción **_Vendedores_**.
    <img width="250" alt="Opción Vendedores en menú lateral" src="https://github.com/user-attachments/assets/ed181fd0-dcd1-4efe-a9b7-e4d80c2273e4" />

2.  Se mostrará un formulario para ingresar la información del nuevo vendedor. Diligencie los campos de datos básicos:
    * Nombre
    * Teléfono
    * Correo electrónico
    * Contraseña
    * Confirmar Contraseña
    * Zona
    <img width="700" alt="Formulario de registro de vendedor - Datos básicos" src="https://github.com/user-attachments/assets/89e83786-5827-4ed0-a1c9-505c52be987d" />

3.  Complete la información adicional:
    * Valor de cuota esperada (y su respectiva moneda).
    * Meta trimestral.
    * Recomendaciones para desempeño.
    <img width="700" alt="Formulario de registro de vendedor - Información adicional" src="https://github.com/user-attachments/assets/67d75200-81c6-4956-bf78-ce109eca373a" />

4.  Haga clic en el botón **_Crear_** para finalizar el registro.
    * Si todos los datos son correctos, se mostrará un mensaje de confirmación.
    * Si hay errores o campos incompletos, el sistema indicará qué campos deben corregirse.
    <img width="700" alt="Botón crear vendedor y posible mensaje de error" src="https://github.com/user-attachments/assets/2d565105-1522-4782-bed7-d4f551c99084" />

5.  Al completar el proceso correctamente, se mostrará un mensaje de confirmación.
    *(Imagen del mensaje de confirmación faltante o es la misma que la anterior. Se recomienda añadir una específica si es diferente.)*

### **3.7. Gestión de Bodegas (Admin)**

#### **3.7.1. Registrar Nueva Bodega**

1.  En el menú lateral, haga clic en la opción **_Bodegas_**.
    <img width="250" alt="Opción Bodegas en menú lateral" src="https://github.com/user-attachments/assets/195e4c2a-2eb1-4343-800c-25cfb51d6158" />

2.  Se presentará un formulario para ingresar los datos de la nueva bodega. Diligencie toda la información requerida en cada campo.
    * El botón **_Crear_** permanecerá desactivado si algún campo obligatorio está incompleto o contiene información incorrecta.
    <img width="700" alt="Formulario de creación de bodega - Campos por diligenciar" src="https://github.com/user-attachments/assets/1201fdbf-6b68-4a30-81eb-f1c8f3db3628" />

3.  Una vez que toda la información haya sido diligenciada correctamente, el botón **_Crear_** se activará.
    <img width="700" alt="Formulario de creación de bodega - Botón Crear activado" src="https://github.com/user-attachments/assets/b27c055f-434b-4e1b-889d-2f35e2c00dff" />

4.  Haga clic en el botón **_Crear_**. Se mostrará un mensaje de éxito confirmando que la bodega ha sido creada correctamente.
    <img width="350" alt="Mensaje de bodega creada exitosamente" src="https://github.com/user-attachments/assets/64b01da2-6999-4057-8598-c22b87f26b71" />

### **3.8. Asignar Productos a Bodegas (Stock)**

Esta funcionalidad permite asignar cantidades de productos a las bodegas, lo que actualiza el inventario (stock) del sistema.

1.  En el menú lateral, haga clic en **_Asignar Productos_**.
    <img width="260" alt="Opción Asignar Productos en menú lateral" src="https://github.com/user-attachments/assets/4b52931d-2f85-4410-8a8f-a83b34b13185" />

#### **3.8.1. Asignar un Producto Nuevo a una Bodega**

1.  Al cargar la página, verá una interfaz con:
    * **Bodegas Disponibles (izquierda):** Listado de las bodegas registradas.
    * **Productos para Asignar (derecha):** Listado de productos disponibles para ser asignados.
    <img width="700" alt="Vista inicial de Asignar Productos a Bodegas" src="https://github.com/user-attachments/assets/9520313e-f9d4-4448-84ce-ee8de3847f92" />

2.  **Seleccione una Bodega:** En la lista de la izquierda, haga clic en el checkbox junto a la bodega a la cual desea asignar productos.
    <img width="700" alt="Seleccionando una bodega de la lista" src="https://github.com/user-attachments/assets/d33f968b-596b-4c1c-8e6f-29ea42a675c2" />

3.  **Seleccione y Asigne Productos:**
    * En la lista de productos (derecha), haga **doble clic** en el checkbox del producto que desea asignar.
    * Esto habilitará un campo de texto para ingresar la **cantidad** de ese producto que se asignará a la bodega seleccionada. Ingrese la cantidad.
    <img width="700" alt="Ingresando cantidad para un producto a asignar" src="https://github.com/user-attachments/assets/32ab3664-a362-4a07-b2bd-8e8a75c3ef2d" />
    * **Nota:** Asegúrese de hacer doble clic en el checkbox hasta que el campo de cantidad se active.
    * Repita este paso para todos los productos que desee asignar a la bodega seleccionada.

4.  **Guarde los Cambios:** Una vez haya terminado de asignar productos y cantidades para la bodega seleccionada, haga clic en el botón **_Guardar_** (ubicado generalmente en la parte inferior central de la pantalla).
    Se mostrará un mensaje indicando si el proceso fue exitoso.
    <img width="700" alt="Botón Guardar y mensaje de éxito tras asignar productos" src="https://github.com/user-attachments/assets/ca2ce9c5-0282-4963-bdeb-eb30f9bd110d" />

#### **3.8.2. Modificar una Asignación Existente**

1.  Acceda a la página de **_Asignar Productos_** como se describió anteriormente.
    <img width="700" alt="Vista inicial de Asignar Productos a Bodegas" src="https://github.com/user-attachments/assets/9520313e-f9d4-4448-84ce-ee8de3847f92" />

2.  **Seleccione la Bodega:** Haga clic en el checkbox de la bodega cuyas asignaciones de productos desea modificar.
    <img width="700" alt="Seleccionando una bodega de la lista" src="https://github.com/user-attachments/assets/d33f968b-596b-4c1c-8e6f-29ea42a675c2" />
    Al seleccionar la bodega, la lista de productos (derecha) mostrará las cantidades actualmente asignadas para esa bodega.
    <img width="700" alt="Productos con cantidades existentes asignadas a la bodega" src="https://github.com/user-attachments/assets/f77faf35-fb0e-439e-b976-93da2297fdef" />

3.  **Modifique las Cantidades:**
    * Localice el producto cuya cantidad desea modificar.
    * Haga doble clic en su checkbox (o directamente en el campo de cantidad si está habilitado) y actualice el valor de la cantidad.
    * Repita para otros productos si es necesario.

4.  **Guarde los Cambios:** Haga clic en el botón **_Guardar_**. Se mostrará un mensaje indicando el resultado de la operación.
    <img width="700" alt="Mensaje de éxito tras modificar asignación de productos" src="https://github.com/user-attachments/assets/ca2ce9c5-0282-4963-bdeb-eb30f9bd110d" />

    **Nota Importante:** Las asignaciones y modificaciones se realizan bodega por bodega. Asegúrese de hacer clic en **_Guardar_** después de completar los cambios para una bodega específica antes de seleccionar y trabajar con otra bodega.

### **3.9. Crear Pedido (Vendedor/Admin)**

Esta funcionalidad permite la creación de nuevas solicitudes de pedido.

1.  En el menú lateral, haga clic en **_Crear Pedido_**.
    <img width="700" alt="Opción Crear Pedido en menú lateral" src="https://github.com/user-attachments/assets/4b6f2199-3596-4684-b2e9-f30d28b1509b" />

2.  **Variaciones de la Vista por Rol:**
    * **Administrador:** La vista incluye un selector para elegir el **Vendedor** para el cual se creará el pedido.
        <img width="700" alt="Vista Crear Pedido para Administrador - Selector de Vendedor" src="https://github.com/user-attachments/assets/8c4db7d6-d42d-404b-af57-32123d949b75" />
    * **Vendedor:** La vista no muestra el selector de vendedor, ya que el pedido se asocia automáticamente al vendedor que ha iniciado sesión.
        <img width="700" alt="Vista Crear Pedido para Vendedor" src="https://github.com/user-attachments/assets/64279a9f-19a4-4d8f-9a31-2bee1b712ce0" />

3.  **Complete la Información del Pedido:**
    * **Seleccionar Vendedor (Admin):** Si es administrador, seleccione el vendedor correspondiente.
    * **Seleccionar Cliente:** Elija el cliente para el cual se está creando el pedido.
        <img width="700" alt="Seleccionando el cliente para el pedido" src="https://github.com/user-attachments/assets/38621498-0786-49f3-a6e5-7211f40ac203" />
    * **Seleccionar Fecha de Entrega:** Escoja la fecha deseada para la entrega del pedido.
        <img width="700" alt="Seleccionando la fecha de entrega" src="https://github.com/user-attachments/assets/5476b2a6-ebd7-4227-96a1-9d836cbdcb37" />

4.  **Añadir Productos al Pedido:**
    * Haga clic en el botón con el signo de más (**+**) para añadir productos.
        <img width="700" alt="Botón para añadir productos al pedido" src="https://github.com/user-attachments/assets/cee0aba3-5efc-45f4-bb6f-e7c2649836be" />
    * Se abrirá una ventana modal (popup) mostrando la lista de productos disponibles, sus detalles principales y las cantidades en stock.
    * En esta ventana modal, puede navegar por las páginas de productos, seleccionar los productos deseados y ajustar las cantidades.
    * Haga clic en el botón **_Agregar_** dentro de la modal para incluir los productos seleccionados en el pedido.
        <img width="700" alt="Modal para seleccionar productos y cantidades" src="https://github.com/user-attachments/assets/3b7b7890-e8ca-4963-b639-11e8d4cafa2e" />

5.  **Revisar y Ajustar Productos:**
    * Una vez agregados, los productos aparecerán en la vista principal del pedido.
    * Puede volver a abrir la modal para agregar más productos.
    * En la vista principal, también puede ajustar las cantidades de los productos ya agregados o removerlos del pedido si es necesario.
        <img width="700" alt="Productos agregados al pedido con opciones de ajuste" src="https://github.com/user-attachments/assets/3c948c20-10fc-431f-a172-474f3e44c262" />

6.  **Seleccionar Método de Pago:** Elija uno de los métodos de pago disponibles en el desplegable correspondiente.
    * Una vez que toda la información requerida esté completa (vendedor, cliente, fecha, productos y método de pago), el botón **_Crear_** se activará.
        <img width="700" alt="Seleccionando método de pago y botón Crear activado" src="https://github.com/user-attachments/assets/2be7ea9a-c003-4a10-be9c-80dd3600ffa9" />

7.  **Finalizar Creación del Pedido:** Haga clic en el botón **_Crear_**. Si la operación es correcta, se mostrará un mensaje de éxito.
    <img width="350" alt="Mensaje de pedido creado exitosamente" src="https://github.com/user-attachments/assets/f226f3ce-a64d-40f4-9ece-1e7476756c1f" />

### **3.10. Gestión de Clientes (Vendedor)**

#### **3.10.1. Listar Clientes Asignados**

Esta funcionalidad permite a los vendedores (y administradores) visualizar los clientes asignados a un vendedor específico.

1.  En el menú lateral, haga clic en **_Clientes_** y luego en la subopción **_Listar_**.
    <img width="250" alt="Opción Clientes > Listar en menú lateral" src="https://github.com/user-attachments/assets/3b8b4752-49ef-4578-9315-2ad0a389d129" />

2.  Se mostrará una vista con:
    * **Lista de Vendedores (izquierda):** Si el usuario es Admin, podrá ver la lista de vendedores. Si es Vendedor, esta lista podría no aparecer o mostrar solo al vendedor logueado. La lista está paginada.
        <img width="700" alt="Vista inicial de Listar Clientes - Lista de Vendedores" src="https://github.com/user-attachments/assets/e80b8058-6483-41c2-a4ed-42ad725c04d2" />

3.  **Seleccione un Vendedor:** En la lista de vendedores (si está disponible y es aplicable), haga clic en el checkbox de la primera columna del vendedor deseado. La fila se resaltará.
    * Al seleccionar un vendedor, la lista de la derecha se actualizará mostrando los **clientes asociados** a ese vendedor. Esta lista de clientes también está paginada.
    <img width="700" alt="Vendedor seleccionado y sus clientes asociados listados a la derecha" src="https://github.com/user-attachments/assets/2a9b95d7-d5d4-4e8b-aa7c-c22ec171addb" />

4.  Puede seleccionar otro vendedor de la lista (si aplica) para ver sus clientes asociados.
    <img width="700" alt="Seleccionando otro vendedor para listar sus clientes" src="https://github.com/user-attachments/assets/72aeae02-4a97-451a-b08e-f88096c72790" />
    <img width="700" alt="Clientes del nuevo vendedor seleccionado" src="https://github.com/user-attachments/assets/ca22d503-bd25-4d88-8c32-356269e446c9" />

#### **3.10.2. Consultar Productos por Fabricante**

Esta funcionalidad permite visualizar los productos asociados a un fabricante específico.

1.  En el menú lateral, haga clic en **_Clientes_** y luego en la subopción **_Consultar_**.
    <img width="250" alt="Opción Clientes > Consultar en menú lateral" src="https://github.com/user-attachments/assets/0cf9bc10-e7ea-42b0-b341-4d4cd3629735" />

2.  Se mostrará una vista con:
    * **Lista de Fabricantes (izquierda):** Muestra los fabricantes registrados, con opciones de paginación.
        <img width="700" alt="Vista inicial de Consultar Productos por Fabricante - Lista de Fabricantes" src="https://github.com/user-attachments/assets/e4e90736-a744-4557-96f5-ab9060748e7d" />

3.  **Seleccione un Fabricante:** En la lista de fabricantes (izquierda), haga clic en el checkbox de la primera columna correspondiente al fabricante deseado. La fila del fabricante seleccionado se resaltará.
    * Al seleccionar un fabricante, la lista de la derecha se actualizará mostrando los **productos asociados** a ese fabricante. Esta lista de productos también está paginada.
    <img width="700" alt="Fabricante seleccionado y sus productos asociados" src="https://github.com/user-attachments/assets/97d152b3-cfff-47e4-a0c4-cbdc6097946d" />
    <img width="700" alt="Detalle de productos del fabricante seleccionado" src="https://github.com/user-attachments/assets/93285fcf-72be-4d87-9a64-f0d87ccf8508" />

4.  Puede seleccionar otro fabricante para ver sus productos, o volver a hacer clic en el checkbox del fabricante ya seleccionado para ocultar/limpiar la lista de productos.
    <img width="700" alt="Seleccionando otro fabricante" src="https://github.com/user-attachments/assets/a2257eee-dab8-4175-81cf-c55440b44e21" />
    <img width="700" alt="Vista con productos deseleccionados al hacer clic de nuevo en el fabricante" src="https://github.com/user-attachments/assets/af95f60e-86a5-4190-a464-7729383dbae9" />

### **3.11. Crear Alarma de Stock (Vendedor)**
*(Contenido pendiente de agregar: Pasos detallados e imágenes para crear una alarma de stock)*

### **3.12. Configuraciones**

#### **3.12.1. Selección de Idioma**

En la parte inferior del menú lateral, encontrará el bloque de configuración de idioma.
1.  Haga clic en la opción de idioma deseada.
2.  El sistema permite seleccionar entre tres variantes de idioma:
    * Español (CO) - Español de Colombia
    * Inglés (UK) - Inglés del Reino Unido
    * Español (AR) - Español de Argentina
3.  La interfaz del aplicativo se actualizará al idioma seleccionado.
    <img width="250" alt="Opciones de selección de idioma en menú lateral" src="https://github.com/user-attachments/assets/828a246d-9f7d-4c09-bcdc-e1e4b17353c4" />

---
