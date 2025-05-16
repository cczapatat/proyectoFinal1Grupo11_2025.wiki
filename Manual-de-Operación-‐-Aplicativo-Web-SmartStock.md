## **1. Introducción**
**SmartStock** es una solución web integral diseñada para potenciar la gestión interna de insumos. La aplicación centraliza las siguientes operaciones clave:  

### **Funcionalidades Principales Admin**

#### 1. **Asignar Clientes**
-  Asignación de de clientes previamente registrados a vendedores igualmente registrados con el fin de establecer un grupo de clientes que un vendedor pueda gestionar.

#### 2. **Productos**
- Gestionar productos de forma individual como registrarlos, listar y modificar.

##### 2.1. **Crear**
- Registrar un nuevo producto individual

##### 2.2. **Modificar**
- Modificar un previamente registrado

#### 3. **Masivos**
- Ingresar de forma masiva cambios en el sistema sobre productos y fabricantes.

##### 3.1. **Crear Fabricantes**
- Cargar un archivo csv con la información de múltiples fabricantes para que estos se registren en el sistema.

##### 3.2. **Crear Productos**
- Cargar un archivo csv con la información de nuevo productos para que estos se registren en el sistema.

##### 3.3. **Modificar Productos**
- Cargar un archivo csv con la información actualizada de productos previamente registrados los cuales serán modificados en el sistema.

#### 4. **Vendedores**
- Registrar un nuevo vendedor en el sistema.

#### 5. **Bodegas**
- Registrar una nueva bodega en el sistema.

#### 6. **Asignar Productos**
- Permitir asignar productos a diferentes bodegas, asignando cantidades lo cual posteriormente se convierte en el stock del sistema.

### **Funcionalidades Principales Vendedor**

#### 1. **Crear Pedido**
- Permite a un vendedor o admin crear una nueva solicitud de pedidos para un cliente en especifico, disponibilizando información del stock para su posterior selección.

#### 2. **Clientes**
- Gestión de visual de los clientes de un vendedor.

##### 2.1. **Listar**
- Permite conocer los clientes asignados de un vendedor.

##### 2.2. **Consultar**
- Permite conocer los diferentes productos ofrecidos por un fabricante.

#### 3. **Crear Alarma**
- Registrar una nueva alarma para estar monitoreando si un producto en especifico incremento o disminuyo su stock.

### **Configuraciones**

#### 1. Idiomas.
- Permite al sistema indicar el idioma de preferencia en el que se visualiza la información y la Web en general.

## 2. Requisitos del Sistema
- Navegadores última versión recomendada. 
- NodeJS versión 18.20.8.
- NPM versión 10.8.2.
- Conexión a Internet requerida: Sí

## 3. **Web Guía**

Ruta Web: [http://130.211.32.9](http://130.211.32.9)

### 3.1. **Login**

Una vez en la web, se debe diligenciar correo y contraseña, y posterior dar click en el botón _Iniciar Sesión_

<img width="1725" alt="image" src="https://github.com/user-attachments/assets/f6fa92bd-b55c-46d9-923c-55de60a0f4d5" />
<img width="1725" alt="image" src="https://github.com/user-attachments/assets/488e4727-7cfb-40c7-85ed-369977f9d6ca" />

Una vez en el sistema, observará un mensaje de éxito en la operación.

<img width="342" alt="image" src="https://github.com/user-attachments/assets/efd19406-1dbd-4cde-83f4-775a2137ea12" />

### 3.2 **Logout**

Estando dentro del sistema se cuenta con la funcionalidad de cerrar la sesión, para lo cual se debe dirigir al menú lateral derecho el cual se despliega al dar click sobre el icono superior derecho.
<img width="75" alt="image" src="https://github.com/user-attachments/assets/99c74486-4f38-4836-8f56-665ac8c53391" />

_Luego de desplegado el menú podrá navegar por todo el aplicativo_. Para cerrar la sesión se debe dirigir al final del menú lateral y dar click sobre el botón _Cerrar_.

<img width="252" alt="image" src="https://github.com/user-attachments/assets/6592a524-0410-45ec-892f-c53ea0830608" />
<img width="327" alt="image" src="https://github.com/user-attachments/assets/ee980fb2-ad5c-4e73-844b-00a2919a85d0" />

### 3.3 **Asignar Clientes**

### 3.4. **Productos**

#### 3.4.1. **Crear**

#### 3.4.2. **Modificar**

### 3.5. **Masivos**

#### 3.5.1. **Crear Fabricantes**

#### 3.5.2 **Crear Productos**

#### 3.5.3 **Modificar Productos**

### 3.6. **Vendedores**

### 3.7. **Bodegas**

Sobre el menú lateral se da click sobre **Bodegas**
<img width="1727" alt="image" src="https://github.com/user-attachments/assets/195e4c2a-2eb1-4343-800c-25cfb51d6158" />

Sobre la vista se deben diligenciar las información de cada campo, si algún campo es incorrecto o faltante el botón de _Crear_ no se activa.
<img width="1724" alt="image" src="https://github.com/user-attachments/assets/1201fdbf-6b68-4a30-81eb-f1c8f3db3628" />

Una vez diligenciada la información el botón se activará.
<img width="1725" alt="image" src="https://github.com/user-attachments/assets/b27c055f-434b-4e1b-889d-2f35e2c00dff" />

Una vez al dar click sobre el botón _Crear_, se visualiza un mensaje de éxito el cual indica que la bodega se creo correctamente.
<img width="325" alt="image" src="https://github.com/user-attachments/assets/64b01da2-6999-4057-8598-c22b87f26b71" />

### 3.8. **Asignar Productos**

### 3.9. **Crear Pedido**

### 3.10 **Clientes**

#### 3.10.1 **Listar**

#### 3.10.2 **Consultar**

#### 3.11 **Crear Alarma**

### 3.12. **Configuraciones**

#### 3.12.1. Idiomas.

En el menú lateral como último bloque se puede ajustar el idioma del aplicativo sobre tres idiomas región los cuales son: Español (CO), Inglés (UK) y Español (AR).

<img width="255" alt="image" src="https://github.com/user-attachments/assets/828a246d-9f7d-4c09-bcdc-e1e4b17353c4" />
