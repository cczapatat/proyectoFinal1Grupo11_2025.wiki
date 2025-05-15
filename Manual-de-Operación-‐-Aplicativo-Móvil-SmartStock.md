## 1. Introducción
**SmartStock** es una solución móvil integral diseñada para potenciar la gestión comercial de equipos de ventas en terreno y permite a los clientes gestionar sus pedidos y consultar productos. La aplicación centraliza las siguientes operaciones clave:  

### Funcionalidades Principales  

#### 1. **Gestión de Clientes**  
- 📝 Registro de nuevos clientes (datos completos: nombre, tipo, dirección, contacto).  
- 📍 Registro de visitas.  

#### 2. **Órdenes de Compra**  
- 🛒 Creación rápida de pedidos vinculados a clientes.  
- 📊 Selección de productos con visualización de precios (unitarios/promocionales).  
- 💳 Configuración flexible de métodos de pago.  

#### 3. **Registro Multimedia**  
- 🎥 Carga de videos para recomendaciones personalizadas de las tiendas.  

#### 4. **Gestión de Inventario**  
- 📦 Consulta en tiempo real de stock por bodega.  
- 🔢 Detalles de productos: códigos, descripciones, precios y disponibilidad.  


#### 5. **Autogestión de Compras**  
- 🛒 Creación rápida de pedidos por parte de un cliente.  
- 📊 Selección de productos con visualización de precios (unitarios/promocionales).   

**Audiencia**: Vendedores, Compradores, supervisores y personal autorizado.


## 2. Requisitos del Sistema
- Dispositivos compatibles: Android 13.0
- Versión mínima requerida api: 31
- Conexión a Internet requerida: Sí
- Permisos necesarios: Cámara, Almacenamiento

## 3. Acceso al Sistema
### 3.1 Login
**Procedimiento**:
1. Ingresar usuario y contraseña
![Screenshot_2025-05-14-19-49-39-800_com smartstock myapplication](https://github.com/user-attachments/assets/f0dca8b9-c458-45a9-b1da-f9c0fc908246)

2. Presionar botón "Iniciar sesión"
3. Validación de credenciales
<img src="https://github.com/user-attachments/assets/5e62f0d9-e8f9-46fe-9597-4e83540945fb" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
![Screenshot_2025-05-14-21-59-27-444_com smartstock myapplication](https://github.com/user-attachments/assets/5e62f0d9-e8f9-46fe-9597-4e83540945fb)*Figura 1: Interfaz de autenticación*

**Notas**:
- Si el inicio de sesión es satisfactorio se vera un mensaje de Bienvenida

## 4. Módulo de Clientes
### 4.1 Lista de Clientes
**Procedimiento**:
1. Despliegue de clientes asignados
2. Datos disponibles (Nombre, tipo cliente, dirección)

![Screenshot_2025-05-14-21-59-45-610_com smartstock myapplication](https://github.com/user-attachments/assets/1daa74cb-2bfd-40e4-86e5-c9fb5d0446be)
*Figura 2: Lista de clientes*
### 4.2 Crear Cliente
**Procedimiento**:
1. Seleccionar en el menú de navegación la opción Crear Cliente
![image](https://github.com/user-attachments/assets/ef9ff5dd-7474-4c75-b8ba-273b205b850c)
*Figura 3: Menú de navegación*
2. Completar formulario obligatorio
2.1 Diligenciar nombre del cliente
2.2 Diligenciar dirección del cliente
2.3 Diligenciar telefono del cliente
2.4 Diligenciar correo electronico del cliente
2.5 Seleccionar tipo del cliente(Supermercado, tienda de barrio)
2.6 Seleccionar zona del cliente(Sur,Norte,Este,Oeste,Centro,Noreste,Noroeste,Sureste,Suroeste)
3. Confirmar creación con el botón crear.
![Screenshot_2025-05-14-22-12-16-616_com smartstock myapplication](https://github.com/user-attachments/assets/d5a347b2-de6b-4c78-8788-cf54bf1a7d0d)
*Figura 4: Datos diligenciados*
4. Mensaje de confirmación
![Screenshot_2025-05-14-22-12-25-088_com smartstock myapplication](https://github.com/user-attachments/assets/e141b9c7-fa78-4e18-84a6-c9a31013e7d6)
*Figura 5: Mensaje confirmación*

**Campos obligatorios**:
- Nombre comercial
- Dirección
- Telefono(formato telefono)
- Correo Electronico(formato email)
- Tipo de cliente
- Zona

**Nota**
- Clave por defecto del cliente creado mediante el aplicativo smarstock es 1234567

## 5. Módulo de Visitas
### 5.1 Registrar Visita
**Procedimiento**:
1. Seleccionar en el menú de navegación la opción Registrar visita
![image](https://github.com/user-attachments/assets/ef9ff5dd-7474-4c75-b8ba-273b205b850c)
*Figura 6: Menú de navegación*
1. Seleccionar cliente de la lista
2. Diligenciar descripción de la visita.
![Screenshot_2025-05-14-22-16-46-950_com smartstock myapplication](https://github.com/user-attachments/assets/801a15f8-a8e6-43bc-a916-49758b5f94fa)
*Figura 7: Visita diligenciada*
3. Presionar "Agregar productos"
4. Ingresar productos mostrados en la visita
![Screenshot_2025-05-14-22-16-52-755_com smartstock myapplication](https://github.com/user-attachments/assets/c4c2e91f-e90f-443f-884a-3f6610400167)
*Figura 8: Productos de la visita*
6. Confirmar registro presionando Crear
![Screenshot_2025-05-14-22-16-57-583_com smartstock myapplication](https://github.com/user-attachments/assets/54861432-0c83-4a8c-b4fd-287a5383c151)
*Figura 8: Visita diligenciada con productos*
7. Mensaje confirmación
![Screenshot_2025-05-14-22-17-04-761_com smartstock myapplication](https://github.com/user-attachments/assets/d3ab8265-6bf2-468e-8f69-becca82bf3e1)
*Figura 9: Mensaje confirmación*


### 5.2 Listar Visitas
**Procedimiento**:
1. Seleccionar en el menú de navegación la opción Listar visitas
![image](https://github.com/user-attachments/assets/ef9ff5dd-7474-4c75-b8ba-273b205b850c)
*Figura 10: Menú de navegación*
2. Despliegue de las visitas realizadas en el día(Se despliegan las visitas del mismo dia)
![Screenshot_2025-05-14-22-17-13-626_com smartstock myapplication](https://github.com/user-attachments/assets/fc11295e-ad9c-4fdf-a764-0295651a23b7)
*Figura 11: Visitas realizadas*

## 6. Módulo de Productos
### 6.1 Consultar Productos
**Procedimiento**:
1. Seleccionar en el menú de navegación la opción Consultar Productos
![image](https://github.com/user-attachments/assets/ef9ff5dd-7474-4c75-b8ba-273b205b850c)
*Figura 12: Menú de navegación*
2. Buscar por bodega y producto
![Screenshot_2025-05-14-19-46-59-248_com smartstock myapplication](https://github.com/user-attachments/assets/a1578f15-cc2f-4018-bad0-a2f311ad25e2)
*Figura 13: Selección de bodega y producto
3. Ver stock disponible presionando buscar producto
![Screenshot_2025-05-14-19-47-02-419_com smartstock myapplication](https://github.com/user-attachments/assets/1506638f-7927-4058-985c-c11321406bb2)
*Figura 14: Producto con stock registrado
5. Ver mensaje sin Stock
![Screenshot_2025-05-14-19-47-15-058_com smartstock myapplication](https://github.com/user-attachments/assets/4a1907c8-e8f5-43c8-bd6c-0b1da7edebd5)
*Figura 14: Producto Sin stock registrado
6. Volver al menú principal al presionar volver

## 7. Proceso de Pedidos
### 7.1 Crear Pedido
**Flujo completo**:
1. Seleccionar en el menú de navegación la opción Crear Pedido
![image](https://github.com/user-attachments/assets/ef9ff5dd-7474-4c75-b8ba-273b205b850c)
*Figura 15: Menú de navegación*
2. Seleccionar cliente y fecha de entrega y tipo de pago
![Screenshot_2025-05-14-22-59-13-531_com smartstock myapplication](https://github.com/user-attachments/assets/50e7b6d7-f841-4f16-8611-2dfff179dc25)
*Figura 16: Selección de campos inicial*
2. Agregar productos al carrito presionando el botón, selecciona producto
![Screenshot_2025-05-14-22-59-22-139_com smartstock myapplication](https://github.com/user-attachments/assets/ff35a610-3b66-4c42-bcee-e1de420ddd5f)
*Figura 17: Selección de productos con cantidad*
3. Especificar cantidades
4. Revisar pedido
![Screenshot_2025-05-14-22-59-34-368_com smartstock myapplication](https://github.com/user-attachments/assets/5d175cf6-b55e-4335-861e-90f7fc5b16cf)
*Figura 17: Revisión de pedido*
6. Generar pedido presionando crear y confirmación
![Screenshot_2025-05-14-22-59-41-005_com smartstock myapplication](https://github.com/user-attachments/assets/9685b6cd-449f-4ca0-8419-287719ebfd0d)
*Figura 18: Mensaje confirmación*
**Validaciones**:
- Si el producto tiene stock igual a 0 no se puede agregar a la orden.
- Se recibe un mensaje de confirmación si el pedido fue creado exitosamente.

## 8. Multimedia
### 8.1 Cargar Video
**Instrucciones**:
1. Seleccionar en el menú de navegación la opción Cargar video
![image](https://github.com/user-attachments/assets/ef9ff5dd-7474-4c75-b8ba-273b205b850c)
*Figura 19: Menú de navegación*
2. Seleccionar cliente y fecha del video
2. Grabar nuevo video o seleccionar existente
3. Confirmación video precargado
![Screenshot_2025-05-14-19-48-08-080_com smartstock myapplication](https://github.com/user-attachments/assets/23a4d621-3a4f-44a0-acf3-f0a888dfb78f)
*Figura 20: Confirmación precarga video*
4. Subir al servidor presionando Cargar
![Screenshot_2025-05-14-19-48-15-381_com smartstock myapplication](https://github.com/user-attachments/assets/e119427f-113c-4d60-a224-b4548b792142)
*Figura 20: Confirmación carga de video*


**Especificaciones técnicas**:
- Duración máxima: 2 min
- Formato: MP4
- Tamaño máximo: 20 MB

## 9. Configuración y Seguridad
### 9.1 Cerrar Sesión
**Procedimiento**:
1. Seleccionar en el menú de navegación la opción Cerrar sesión
![image](https://github.com/user-attachments/assets/ef9ff5dd-7474-4c75-b8ba-273b205b850c)
2. Seleccionar "Cerrar sesión"
3. Confirmar acción
4. visualiza pantalla de inicio de sesión
![Screenshot_2025-05-14-21-59-27-444_com smartstock myapplication](https://github.com/user-attachments/assets/a5c9c2c8-8ad6-4bd7-904d-52306feac93a)

**Notas de seguridad**:
- Sesión expira después de 10 minutos inactivo

## 10. Solución de Problemas
**Problemas comunes**:
- "Error de conexión": Verificar red móvil/WiFi
- "Sesión expirada": Volver a autenticarse
- "Almacenamiento lleno": Liberar espacio

## Anexos
- Contactos de soporte técnico
- Horarios de asistencia
- Glosario de términos técnicos

**Última actualización**: [14-05-2025]