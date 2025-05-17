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

Sobre el menú lateral, un click sobre _Asignar_
<img width="253" alt="image" src="https://github.com/user-attachments/assets/bf092527-edca-4dcc-ba78-214c7a385dd6" />

Posterior se visualiza una vista con el listado de Vendedores a la izquierda, los cuales están paginados y se puede navegar por las diferentes páginas y un listado de clientes a la derecha, los cuales están paginados y se puede navegar por las diferentes páginas.
<img width="1726" alt="image" src="https://github.com/user-attachments/assets/c830b532-3025-45e6-a393-c8fdbb27fe7e" />

Paso siguiente, sobre la lista de Vendedores se debe hacer click sobre un checkbox de la columna más a la izquierda de la lista de los vendedores, la cual pasa a tener un color naranja, indicando que vendedor esta seleccionado.

Al mismo tiempo al lado derecho se va sombreando automáticamente el checkbox de los clientes asociados al vendedor seleccionado, si el cliente no esta asociado se mostrara en blanco el checkbox
<img width="1726" alt="image" src="https://github.com/user-attachments/assets/12e2f0c0-141b-4200-9967-19b7a1012775" />

Ahora se puede seleccionar otro cliente del listado de la derecha y para asociarlo se da clic en el botón guardar
<img width="1726" alt="image" src="https://github.com/user-attachments/assets/f9c71ff2-34f5-4e11-aba6-96292f5fcf85" />

Si la operación es exitosa, se vera el mensaje que lo indica:
<img width="325" alt="image" src="https://github.com/user-attachments/assets/ddcee975-2bf1-47b4-ab4a-e0dabd72e505" />

Si el cliente estaba asociado a otro vendedor, dicha asociación sera reemplazada por la nueva selección siempre que se guarde. Con lo cual un cliente solo puede esta asociado a un vendedor, en este caso este vendedor no tiene asociados clientes.
<img width="1726" alt="image" src="https://github.com/user-attachments/assets/d158743c-9c7a-4b5d-9da2-6870f4955c16" />

### 3.4. **Productos**

#### 3.4.1. **Crear**

Estando dentro del sistema, en el menu lateral debemos seleccionar la opcion *Productos* -> *Crear*: <br><br>
![Captura de pantalla 2025-05-16 a la(s) 7 45 48 p  m](https://github.com/user-attachments/assets/b9c81276-cf85-4d9c-ae7d-7ac8b6a6774d)
<br><br>

Esto desplegará un formulario como el que se observa en la siguiente Imagen. Para llenar de manera satisfactoria un producto tenga en cuenta las siguientes consideraciones: 

- El nombre es un campo texto que tiene una longitud entre 1 y 255 caracteres.
- La descripción es un campo de texto que tiene una longitud entre 1 y 255 caracteres.
- Precio Unitario: Campo numero que solo acepta numeros positivos.
- Si el producto tiene precio con promoción, deberá selecciónar el checkbox y en el campo precio con descuento ingresar un valor numerico que representa el descuento a realizar del producto. 
- El producto puede tener fecha de vecimiento. Si desea crear el producto con fecha de vencimiento esta debe ser una fecha futura. 
- El campo foto url solo permite url validas como valor. 
<br><br>
![Captura de pantalla 2025-05-16 a la(s) 7 55 51 p  m](https://github.com/user-attachments/assets/cc615586-9ee6-4dc9-ae06-44b6959bd0e8)
<br><br>
En caso de que un campo no sea diligenciado correctamente, aparecerá un mensaje de error y el boton crear no estará habilitado: 
<br><br>
![Captura de pantalla 2025-05-16 a la(s) 7 59 18 p  m](https://github.com/user-attachments/assets/7a7d7aa4-3f14-41fa-b567-680ba1bbfb46)
<br><br>

Si el formulario ha sido diligenciado correctamente el boton "crear" se habilitará como se observa en la siguiente imagen: 
<br><br>
![Captura de pantalla 2025-05-16 a la(s) 7 57 11 p  m](https://github.com/user-attachments/assets/82e1264e-e9a8-4168-aa83-956361f5d7e2)
<br><br>

Cuando se oprima el boton crear y si la creación del producto fue exitosa, podrá observar una notificacion que confirma tal accion en la parte inferior derecha de la pantalla, tal y como se observa en la siguiente imagen: 
<br><br>
<img width="1247" alt="Captura de pantalla 2025-05-16 a la(s) 8 02 46 p  m" src="https://github.com/user-attachments/assets/cf311570-a147-434e-bfa2-c2a0b9c45789" />
<br><br>


#### 3.4.2. **Modificar**
Estando dentro del sistema, en el menu lateral debemos seleccionar la opcion *Productos* -> *Editar*:
<br><br>
<img width="238" alt="Captura de pantalla 2025-05-16 a la(s) 8 07 59 p  m" src="https://github.com/user-attachments/assets/98c2d586-4f9a-46f2-957e-1ded33801f5c" />
<br><br>
Esto desplegara una lista con todos los productos como se observa en la siguiente imagen.
<br><br>
<img width="969" alt="Captura de pantalla 2025-05-16 a la(s) 8 11 06 p  m" src="https://github.com/user-attachments/assets/f096a21f-dd56-43db-b638-8f8230dee4bd" />
<br><br>
Al oprimir el boton "editar" con el que cuenta cada item de la lista de productos, observamos el formulario de edicion, tal y como se observa en la siguiente imagen: 
<br><br>
<img width="814" alt="Captura de pantalla 2025-05-16 a la(s) 8 12 18 p  m" src="https://github.com/user-attachments/assets/e3c5c56a-a5c4-4baa-ba92-4b813495ea2f" />
<br><br>
Al igual que crear producto, para llenar de manera satisfactoria un producto tenga en cuenta las siguientes consideraciones: 

- El nombre es un campo texto que tiene una longitud entre 1 y 255 caracteres.
- La descripción es un campo de texto que tiene una longitud entre 1 y 255 caracteres.
- Precio Unitario: Campo numero que solo acepta numeros positivos.
- Si el producto tiene precio con promoción, deberá selecciónar el checkbox y en el campo precio con descuento ingresar un valor numerico que representa el descuento a realizar del producto. 
- El producto puede tener fecha de vecimiento. Si desea crear el producto con fecha de vencimiento esta debe ser una fecha futura. 
- El campo foto url solo permite url validas como valor. 
<br><br>
<img width="814" alt="Captura de pantalla 2025-05-16 a la(s) 8 12 18 p  m" src="https://github.com/user-attachments/assets/2c7bc873-6395-4f1b-bba1-d318e8d1c38f" />
<br><br>
En caso de que un campo no sea diligenciado correctamente, aparecerá un mensaje de error y el boton crear no estará habilitado: 
<br><br>
<img width="819" alt="Captura de pantalla 2025-05-16 a la(s) 8 14 53 p  m" src="https://github.com/user-attachments/assets/ee59124f-1482-44e0-be1d-233ea21db9e8" />
<br><br>
Si el formulario ha sido diligenciado correctamente el boton "editar" se habilitará como se observa en la siguiente imagen:
<br><br>
<img width="818" alt="Captura de pantalla 2025-05-16 a la(s) 8 14 43 p  m" src="https://github.com/user-attachments/assets/1c2f016e-6430-42a4-8652-2e2e48880ba2" />
<br><br>
Cuando se oprima el boton editar y si la edicion del producto fue exitosa, podrá observar una notificacion que confirma tal accion en la parte inferior derecha de la pantalla, tal y como se observa en la siguiente imagen: 
<br><br>
<img width="1117" alt="Captura de pantalla 2025-05-16 a la(s) 8 20 58 p  m" src="https://github.com/user-attachments/assets/433ab0b5-5145-41e2-944b-c60eccf21e13" />

### 3.5. **Masivos**

#### 3.5.1. **Crear Fabricantes**
Estando dentro del sistema para crear de manera masiva Fabricantes, En el menu lateral, seleccionar la opcion "Masivos" -> "Crear Fabricantes":
<br><br>
<img width="240" alt="Captura de pantalla 2025-05-16 a la(s) 8 23 09 p  m" src="https://github.com/user-attachments/assets/a9dfd705-20aa-49bf-8098-261297a79ad7" />
<br><br>
Esto redirige a una pantalla como la siguiente. Tenga en cuenta las limitaciones y restricciones para que la carga masiva sea exitosa:
- Para la carga masiva solo se permite archivos con formato csv
- El tamaño maximo del documento es de 300MB
<br><br>
<img width="1004" alt="Captura de pantalla 2025-05-16 a la(s) 8 25 30 p  m" src="https://github.com/user-attachments/assets/418ce818-c7cf-49de-9e06-aa061cb0f524" />
<br><br>
Cuando se oprime el icono "upload" se abrirá una venta mediante para seleccionar desde el dispositivo el archivo que se desea cargar, tal y como se observa en la siguiente imagen: 
<br><br>
<img width="1434" alt="Captura de pantalla 2025-05-16 a la(s) 8 30 58 p  m" src="https://github.com/user-attachments/assets/e9b06000-19cb-49a4-a7d8-bde6c6261c89" />
<br><br>
Si el archivo cumple con las restricciones mencionadas anteriormente, aparecerá el boton "procesar" el cual cuando sea oprimido, si la carga es exitosa aparecerá un mensaje confirmando tal accion: 
<br><br>
<img width="1024" alt="Captura de pantalla 2025-05-16 a la(s) 8 34 37 p  m" src="https://github.com/user-attachments/assets/1dfaa2cb-37a9-4e43-a1df-a6be56179a91" />
<br><br>
<img width="1359" alt="Captura de pantalla 2025-05-16 a la(s) 8 38 51 p  m" src="https://github.com/user-attachments/assets/36413a8c-c8e9-4ebb-b24b-0bd7f7b5f5ae" />
<br><br>
NOTA: La carga masiva no garantiza que se realice de manera correcta la creacion masiva de los fabricantes. Esto va a depender exclusivamente del contenido persistido en el documento.

#### 3.5.2 **Crear Productos**
Estando dentro del sistema para crear de manera masiva Fabricantes, En el menu lateral, seleccionar la opcion "Masivos" -> "Crear Productos":
<br><br>
<img width="235" alt="Captura de pantalla 2025-05-16 a la(s) 8 45 56 p  m" src="https://github.com/user-attachments/assets/40cdfc57-7f47-457f-ab98-d50b375a8791" />

<br><br>
Esto redirige a una pantalla como la siguiente. Tenga en cuenta las limitaciones y restricciones para que la carga masiva sea exitosa:
- Para la carga masiva solo se permite archivos con formato csv
- El tamaño maximo del documento es de 300MB
<br><br>
<img width="1007" alt="Captura de pantalla 2025-05-16 a la(s) 8 48 49 p  m" src="https://github.com/user-attachments/assets/c566a06b-5086-4261-9739-df56a2eb51f1" />
<br><br>
Cuando se oprime el icono "upload" se abrirá una venta mediante para seleccionar desde el dispositivo el archivo que se desea cargar, tal y como se observa en la siguiente imagen: 
<br><br>
<img width="1575" alt="Captura de pantalla 2025-05-16 a la(s) 8 47 37 p  m" src="https://github.com/user-attachments/assets/627c5754-97d2-4061-a3da-3ebff6dc2d13" />
<br><br>
Si el archivo cumple con las restricciones mencionadas anteriormente, aparecerá el boton "procesar" el cual cuando sea oprimido, si la carga es exitosa aparecerá un mensaje confirmando tal accion: 
<br><br>
<img width="1028" alt="Captura de pantalla 2025-05-16 a la(s) 8 47 44 p  m" src="https://github.com/user-attachments/assets/699ca727-4da8-4360-96e4-2c67ceaba958" />
<br><br>
<img width="1728" alt="Captura de pantalla 2025-05-16 a la(s) 8 47 53 p  m" src="https://github.com/user-attachments/assets/1a8d213c-f3f6-451a-a34b-7cc93b813e7c" />
<br><br>
NOTA: La carga masiva no garantiza que se realice de manera correcta la creacion masiva de los productos. Esto va a depender exclusivamente del contenido persistido en el documento.

#### 3.5.3 **Modificar Productos**
Estando dentro del sistema para crear de manera masiva Fabricantes, En el menu lateral, seleccionar la opcion "Masivos" -> "Modificar Productos":
<br><br>
<img width="237" alt="Captura de pantalla 2025-05-16 a la(s) 8 46 16 p  m" src="https://github.com/user-attachments/assets/c8126314-cacf-4c30-989a-d17ddd5b05ba" />
<br><br>
Esto redirige a una pantalla como la siguiente. Tenga en cuenta las limitaciones y restricciones para que la edicion masiva sea exitosa:
- Para la edicion masiva solo se permite archivos con formato csv
- El tamaño maximo del documento es de 300MB
<br><br>
<img width="1008" alt="Captura de pantalla 2025-05-16 a la(s) 8 53 02 p  m" src="https://github.com/user-attachments/assets/ef73ba5b-2d93-482f-bb23-301792b239d4" />
<br><br>
Cuando se oprime el icono "upload" se abrirá una venta mediante para seleccionar desde el dispositivo el archivo que se desea cargar, tal y como se observa en la siguiente imagen: 
<br><br>
<img width="1569" alt="Captura de pantalla 2025-05-16 a la(s) 8 53 24 p  m" src="https://github.com/user-attachments/assets/1acdf2fa-6b86-4cac-becf-6573eb122456" />
<br><br>
Si el archivo cumple con las restricciones mencionadas anteriormente, aparecerá el boton "procesar" el cual cuando sea oprimido, si la carga es exitosa aparecerá un mensaje confirmando tal accion: 
<br><br>
<img width="1004" alt="Captura de pantalla 2025-05-16 a la(s) 8 53 33 p  m" src="https://github.com/user-attachments/assets/fbbce94c-fabc-4e30-8bc9-cbc051e1dc97" />
<br><br>
<img width="1376" alt="Captura de pantalla 2025-05-16 a la(s) 8 53 41 p  m" src="https://github.com/user-attachments/assets/455d666f-85c2-4790-be28-55c00abf8b38" />
<br><br>
NOTA: La carga masiva no garantiza que se realice de manera correcta la edicion masiva de los productos. Esto va a depender exclusivamente del contenido persistido en el documento.

### 3.6. **Vendedores**

#### 3.6.1 **Registrar vendedor**

Sobre el menú lateral se da click sobre **Vendedores**

![image](https://github.com/user-attachments/assets/ed181fd0-dcd1-4efe-a9b7-e4d80c2273e4)

Para empezar diligencie debidamente los campos de datos básicos del vendedor. 

* Nombre
* Telefono
* Correo electrónico 
* Contraseña
* Confirmar Contraseña
* Zona

![image](https://github.com/user-attachments/assets/89e83786-5827-4ed0-a1c9-505c52be987d)

Ingrese el valor de cuota esperada, con su respectiva moneda. Así mismo su meta trimestral. Para terminar ingrese las recomendaciones para desempeño.

![image](https://github.com/user-attachments/assets/67d75200-81c6-4956-bf78-ce109eca373a)

Haga click en crear para finalizar. En caso de que los valores sean correctos se mostrara un mensaje de confirmación, en caso contrario se mostrara un mensaje indicándole que debe corregir el campo indicado.

![image](https://github.com/user-attachments/assets/2d565105-1522-4782-bed7-d4f551c99084)

Al terminar el proceso correctamente se muestra el mensaje de confirmación 

 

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

Sobre el menú lateral se da click sobre **Asignar Productos**

<img width="264" alt="Screenshot 2025-05-16 at 4 24 15 PM" src="https://github.com/user-attachments/assets/4b52931d-2f85-4410-8a8f-a83b34b13185" />

#### Asignar un producto a una bodega

Al cargarse la pagina tendrá una vista en pantalla donde aparecerán las bodegas disponibles en lado izquierdo, y los productos listos para ser asignados al lado derecho.

![image](https://github.com/user-attachments/assets/9520313e-f9d4-4448-84ce-ee8de3847f92)

Para comenzar seleccione una bodega de la lista izquierda, haciendo click en la caja de selección al lado de cada bodega

![image](https://github.com/user-attachments/assets/d33f968b-596b-4c1c-8e6f-29ea42a675c2)

Luego seleccione de la lista derecha el producto que desea asignar a la bodega, haciendo doble click en el cuadro de selección, a continuación ingrese una cantidad con la que desea asignar de ese producto. En este caso estará asignado unidades al inventario.

![image](https://github.com/user-attachments/assets/32ab3664-a362-4a07-b2bd-8e8a75c3ef2d)

Nota: Asegurese de hacer doble click en cuadro de seleccion, hasta que el cuadro de texto de cantidad se habilite para entrar la cantidad de productos asignar.

Cuando haya terminado de asignar los diferentes productos a la bodega, haga click en guardar. En el botón que se encuentra en parte inferior central de pantalla. El proceso mostrará un mensaje dandole a saber si el proceso fue exitoso.

![image](https://github.com/user-attachments/assets/ca2ce9c5-0282-4963-bdeb-eb30f9bd110d)

#### Modificar una selección existente 

Al cargarse la pagina tendrá una vista en pantalla donde aparecerán las bodegas disponibles en lado izquierdo, y los productos listos para ser asignados al lado derecho.

![image](https://github.com/user-attachments/assets/9520313e-f9d4-4448-84ce-ee8de3847f92)

Para comenzar seleccione una bodega de la lista izquierda, haciendo click en la caja de selección al lado de cada bodega

![image](https://github.com/user-attachments/assets/d33f968b-596b-4c1c-8e6f-29ea42a675c2)

Al seleccionar una bodega, en la lista derecha se mostraran los productos con sus asignaciones ya existentes

![image](https://github.com/user-attachments/assets/f77faf35-fb0e-439e-b976-93da2297fdef)

En una de las cantidades ya existentes, actualize el valor que desee y haga luego click en guardar. El proceso mostrará un mensaje dandole a saber si el proceso fue exitoso.

![image](https://github.com/user-attachments/assets/ca2ce9c5-0282-4963-bdeb-eb30f9bd110d)

Nota: La selección se debe realizar bodega por bodega. Por lo que al momento de terminar de asignar la cantidad de productos a una bodega en especifica, asegúrese de hacer click en guardar, antes de continuar con la siguiente.

### 3.9. **Crear Pedido**

Sobre el menú lateral se da click sobre **Crear Pedido**
<img width="1725" alt="image" src="https://github.com/user-attachments/assets/4b6f2199-3596-4684-b2e9-f30d28b1509b" />

La vista tiene dos variaciones según el rol del usuario que ingreso sesión la vista anterior es cuando se es admin, el cual puede seleccionar un vendedor, pero cuando se ingresa como vendedor desparece el desplegable de seleccionar vendedor.
<img width="1725" alt="image" src="https://github.com/user-attachments/assets/64279a9f-19a4-4d8f-9a31-2bee1b712ce0" />

Sobre la vista lo primero a completar es la selección del vendedor, si el usuario registrado es rol vendedor el vendedor seleccionado será el mismo usuario.
<img width="1727" alt="image" src="https://github.com/user-attachments/assets/8c4db7d6-d42d-404b-af57-32123d949b75" />

Luego de seleccionado el vendedor se debe proceder a seleccionar el cliente.
<img width="1728" alt="image" src="https://github.com/user-attachments/assets/38621498-0786-49f3-a6e5-7211f40ac203" />

Paso siguiente, es seleccionar una fecha de entrega.
<img width="1728" alt="image" src="https://github.com/user-attachments/assets/5476b2a6-ebd7-4227-96a1-9d836cbdcb37" />

El siguiente paso es añadir productos, para lo cual se debe dar click sobre el botón con el signo de más.
<img width="1726" alt="image" src="https://github.com/user-attachments/assets/cee0aba3-5efc-45f4-bb6f-e7c2649836be" />

Lo cual desplegará un modal con productos, sus detalles principales y cantidades disponibles, sobre esta vista se puede navegar por las diferentes paginas que ofrece e ir seleccionando diferentes productos y ajustar las cantidades deseadas; y luego dar el botón _Agregar_
<img width="1726" alt="image" src="https://github.com/user-attachments/assets/3b7b7890-e8ca-4963-b639-11e8d4cafa2e" />

Con los productos agregados, siempre se puede volver al modal y agregar más o eliminar, también sobre la vista principal se pueden ajustar las cantidades o remover un producto.
<img width="1727" alt="image" src="https://github.com/user-attachments/assets/3c948c20-10fc-431f-a172-474f3e44c262" />

Como última selección, se debe elegir uno de los posibles métodos de pago, lo cual si toda la información fue completada el botón _Crear_ se activará.
<img width="1728" alt="image" src="https://github.com/user-attachments/assets/2be7ea9a-c003-4a10-be9c-80dd3600ffa9" />

Por último paso se debe dar click sobre el botón _Crear_, lo cual si la operación es correcta se visualiza un mensajes de éxito.
<img width="314" alt="image" src="https://github.com/user-attachments/assets/f226f3ce-a64d-40f4-9ece-1e7476756c1f" />

### 3.10 **Clientes**

#### 3.10.1 **Listar**

Sobre el menú lateral, un primer click sobre _Clientes_, y un segundo sobre _Listar_
<img width="253" alt="image" src="https://github.com/user-attachments/assets/3b8b4752-49ef-4578-9315-2ad0a389d129" />

Posterior se visualiza una vista con el listado de Vendedores a la izquierda, los cuales están paginados y se puede navegar por las diferentes páginas.
<img width="1726" alt="image" src="https://github.com/user-attachments/assets/e80b8058-6483-41c2-a4ed-42ad725c04d2" />

Paso siguiente, sobre la lista de Vendedores se debe hacer click sobre un checkbox de la columna más a la izquierda de la lista de los vendedores, la cual pasa a tener un color naranja, indicando que vendedor esta seleccionado.

Al mismo tiempo al lado derecho se cargan los clientes asociados al vendedor seleccionado, estos de igual forma están paginados y se puede navegar por las diferentes páginas.
<img width="1726" alt="image" src="https://github.com/user-attachments/assets/2a9b95d7-d5d4-4e8b-aa7c-c22ec171addb" />

Ahora se puede seleccionar otro vendedor, y de igual forma se cargaran los clientes en la lado derecho.

<img width="1726" alt="image" src="https://github.com/user-attachments/assets/72aeae02-4a97-451a-b08e-f88096c72790" />
<img width="1726" alt="image" src="https://github.com/user-attachments/assets/ca22d503-bd25-4d88-8c32-356269e446c9" />

#### 3.10.2 **Consultar**

Sobre el menú lateral, un primer click sobre _Clientes_, y un segundo sobre _Consultar_
<img width="253" alt="image" src="https://github.com/user-attachments/assets/0cf9bc10-e7ea-42b0-b341-4d4cd3629735" />

Posterior se visualiza una vista con el listado de Fabricantes a la izquierda, los cuales están paginados y se puede navegar por las diferentes páginas.
<img width="1726" alt="image" src="https://github.com/user-attachments/assets/e4e90736-a744-4557-96f5-ab9060748e7d" />

Paso siguiente, sobre la lista de Fabricantes se debe hacer click sobre un checkbox de la columna más a la izquierda de la lista de los fabricantes, la cual pasa a tener un color naranja, indicando que fabricante esta seleccionado.

Al mismo tiempo al lado derecho se cargar los productos asociados al fabricante seleccionado, estos de igual forma están paginados y se puede navegar por las diferentes páginas.

<img width="1726" alt="image" src="https://github.com/user-attachments/assets/97d152b3-cfff-47e4-a0c4-cbdc6097946d" />
<img width="1725" alt="image" src="https://github.com/user-attachments/assets/93285fcf-72be-4d87-9a64-f0d87ccf8508" />

Ahora se puede seleccionar otro fabricante, y de igual forma se cargaran los productos en la lado derecho.
<img width="1728" alt="image" src="https://github.com/user-attachments/assets/a2257eee-dab8-4175-81cf-c55440b44e21" />

O bien se puede volver a dar click sobre el mismo checkbox lo cual desaparece los productos.
<img width="1727" alt="image" src="https://github.com/user-attachments/assets/af95f60e-86a5-4190-a464-7729383dbae9" />

#### 3.11 **Crear Alarma**
Dentro del sistema, en el menu lateral seleccion "Crear Alarma":
<br><br>
<img width="241" alt="Captura de pantalla 2025-05-16 a la(s) 8 58 03 p  m" src="https://github.com/user-attachments/assets/4f52c4d5-1045-4036-bed8-f0c4f8b268fa" />
<br><br>
Esto abrirá un formulario como el de la siguiente imagen. Para crear de manera satisfactoria una alarma  tenga en cuenta las siguientes consideraciones: 

- Se debe seleccionar un fabricante.
- Se debe seleccionar un producto del fabricante seleccionado
- La alarma debe tener configurado al menos un valor minimo o valor maximo que funcionarán como umbrales para disparar la alarma.
- El valor minimo y valor maximo deben ser numeros enteros positivos
<br><br>
<img width="802" alt="Captura de pantalla 2025-05-16 a la(s) 8 59 47 p  m" src="https://github.com/user-attachments/assets/1c0b0783-8715-444c-b7bb-bb359f84e74b" />
<br><br>

En caso de que un campo no sea diligenciado correctamente, aparecerá un mensaje de error y el boton crear no estará habilitado: 
<br><br>
![Captura de pantalla 2025-05-16 a la(s) 9 04 24 p  m](https://github.com/user-attachments/assets/797dfcf3-fa3b-42b6-99e5-e08792b39555)
<br><br>

Si el formulario ha sido diligenciado correctamente el boton "crear" se habilitará como se observa en la siguiente imagen: 
<br><br>
![Captura de pantalla 2025-05-16 a la(s) 9 05 03 p  m](https://github.com/user-attachments/assets/0fed14fc-1610-4449-8bab-1883434ee85a)
<br><br>

Cuando se oprima el boton crear y si la creación de la alarma fue exitosa, podrá observar una notificacion que confirma tal accion en la parte inferior derecha de la pantalla, tal y como se observa en la siguiente imagen: 
<br><br>
<img width="1267" alt="Captura de pantalla 2025-05-16 a la(s) 9 06 24 p  m" src="https://github.com/user-attachments/assets/d86e8b7f-da6c-4349-95eb-4688b8716eca" />
<br><br>


### 3.12. **Configuraciones**

#### 3.12.1. Idiomas.

En el menú lateral como último bloque se puede ajustar el idioma del aplicativo sobre tres idiomas región los cuales son: Español (CO), Inglés (UK) y Español (AR).

<img width="255" alt="image" src="https://github.com/user-attachments/assets/828a246d-9f7d-4c09-bcdc-e1e4b17353c4" />
