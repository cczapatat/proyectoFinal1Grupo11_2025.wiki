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
<br>
<img src="https://github.com/user-attachments/assets/f0dca8b9-c458-45a9-b1da-f9c0fc908246" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
2. Presionar botón "Iniciar sesión"
3. Validación de credenciales
<br>
<img src="https://github.com/user-attachments/assets/5e62f0d9-e8f9-46fe-9597-4e83540945fb" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 1: Interfaz de autenticación*

**Notas**:
- Si el inicio de sesión es satisfactorio se vera un mensaje de Bienvenida

## 4. Módulo de Clientes
### 4.1 Lista de Clientes
**Procedimiento**:
1. Despliegue de clientes asignados
2. Datos disponibles (Nombre, tipo cliente, dirección)
<br>
<img src="https://github.com/user-attachments/assets/1daa74cb-2bfd-40e4-86e5-c9fb5d0446be" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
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
<br>
<img src="https://github.com/user-attachments/assets/d5a347b2-de6b-4c78-8788-cf54bf1a7d0d" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 4: Datos diligenciados*

4. Mensaje de confirmación
<br>
<img src="https://github.com/user-attachments/assets/e141b9c7-fa78-4e18-84a6-c9a31013e7d6" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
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
<br>
<img src="https://github.com/user-attachments/assets/801a15f8-a8e6-43bc-a916-49758b5f94fa" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 7: Visita diligenciada*

3. Presionar "Agregar productos"
4. Ingresar productos mostrados en la visita
<br>
<img src="https://github.com/user-attachments/assets/c4c2e91f-e90f-443f-884a-3f6610400167" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 8: Productos de la visita*

6. Confirmar registro presionando Crear
<br>
<img src="https://github.com/user-attachments/assets/54861432-0c83-4a8c-b4fd-287a5383c151" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 9: Visita diligenciada con productos*

7. Mensaje confirmación
<br>
<img src="https://github.com/user-attachments/assets/d3ab8265-6bf2-468e-8f69-becca82bf3e1" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 10: Mensaje confirmación*

### 5.2 Listar Visitas
**Procedimiento**:
1. Seleccionar en el menú de navegación la opción Listar visitas

![image](https://github.com/user-attachments/assets/ef9ff5dd-7474-4c75-b8ba-273b205b850c)

*Figura 11: Menú de navegación*

2. Despliegue de las visitas realizadas en el día(Se despliegan las visitas del mismo dia)
<br>
<img src="https://github.com/user-attachments/assets/fc11295e-ad9c-4fdf-a764-0295651a23b7" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 12: Visitas realizadas*

## 6. Módulo de Productos
### 6.1 Consultar Productos
**Procedimiento**:
1. Seleccionar en el menú de navegación la opción Consultar Productos

![image](https://github.com/user-attachments/assets/ef9ff5dd-7474-4c75-b8ba-273b205b850c)

*Figura 13: Menú de navegación*

2. Buscar por bodega y producto
<br>
<img src="https://github.com/user-attachments/assets/a1578f15-cc2f-4018-bad0-a2f311ad25e2" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 14: Selección de bodega y producto

3. Ver stock disponible presionando buscar producto
<br>
<img src="https://github.com/user-attachments/assets/1506638f-7927-4058-985c-c11321406bb2" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 15: Producto con stock registrado

5. Ver mensaje sin Stock
<br>
<img src="https://github.com/user-attachments/assets/4a1907c8-e8f5-43c8-bd6c-0b1da7edebd5" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 16: Producto Sin stock registrado

6. Volver al menú principal al presionar volver

## 7. Proceso de Pedidos
### 7.1 Crear Pedido
**Flujo completo**:
1. Seleccionar en el menú de navegación la opción Crear Pedido

![image](https://github.com/user-attachments/assets/ef9ff5dd-7474-4c75-b8ba-273b205b850c)

*Figura 17: Menú de navegación*

2. Seleccionar cliente y fecha de entrega y tipo de pago
<br>
<img src="https://github.com/user-attachments/assets/50e7b6d7-f841-4f16-8611-2dfff179dc25" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 18: Selección de campos inicial*

2. Agregar productos al carrito presionando el botón, selecciona producto
<br>
<img src="https://github.com/user-attachments/assets/ff35a610-3b66-4c42-bcee-e1de420ddd5f" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 19: Selección de productos con cantidad*

3. Especificar cantidades
4. Revisar pedido
<br>
<img src="https://github.com/user-attachments/assets/5d175cf6-b55e-4335-861e-90f7fc5b16cf" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 20: Revisión de pedido*

6. Generar pedido presionando crear y confirmación
<br>
<img src="https://github.com/user-attachments/assets/9685b6cd-449f-4ca0-8419-287719ebfd0d" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 21: Mensaje confirmación*

**Validaciones**:
- Si el producto tiene stock igual a 0 no se puede agregar a la orden.
- Se recibe un mensaje de confirmación si el pedido fue creado exitosamente.

## 8. Multimedia
### 8.1 Cargar Video
**Instrucciones**:
1. Seleccionar en el menú de navegación la opción Cargar video

![image](https://github.com/user-attachments/assets/ef9ff5dd-7474-4c75-b8ba-273b205b850c)

*Figura 22: Menú de navegación*

2. Seleccionar cliente y fecha del video
2. Grabar nuevo video o seleccionar existente
3. Confirmación video precargado
<br>
<img src="https://github.com/user-attachments/assets/23a4d621-3a4f-44a0-acf3-f0a888dfb78f" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 23: Confirmación precarga video*

4. Subir al servidor presionando Cargar
<br>
<img src="https://github.com/user-attachments/assets/e119427f-113c-4d60-a224-b4548b792142" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 24: Confirmación carga de video*

**Especificaciones técnicas**:
- Duración máxima: 2 min
- Formato: MP4
- Tamaño máximo: 20 MB

## 9. Configuración y Seguridad
### 9.1 Cerrar Sesión
**Procedimiento**:
1. Seleccionar en el menú de navegación la opción Cerrar sesión

![image](https://github.com/user-attachments/assets/ef9ff5dd-7474-4c75-b8ba-273b205b850c)

*Figura 25: Menú de navegación*

2. Seleccionar "Cerrar sesión"
3. Confirmar acción
4. visualiza pantalla de inicio de sesión
<br>
<img src="https://github.com/user-attachments/assets/a5c9c2c8-8ad6-4bd7-904d-52306feac93a" 
     alt="Captura de pantalla" 
     width="300" 
     style="display: block; margin: 0 auto; border: 1px solid #ddd; border-radius: 4px; padding: 5px;"/>
<br>
*Figura 26: Pantalla inicio de sesión*

**Notas de seguridad**:
- Sesión expira después de 10 minutos inactivo

## 10. Idiomas
La aplicación Smartstock soporta traducción automática si el dispositivo movil esta configurado en los siguientes idiomas-paises:
- ![Español-Colombia](https://github.com/user-attachments/assets/22d447fd-7002-45c0-853f-771f258d72e7) Español-Colombia
- ![Ingles-Estados Unidos](https://github.com/user-attachments/assets/52f0d627-ac82-45e9-b476-6fa202f68268) Ingles-Estados Unidos
- ![image](https://github.com/user-attachments/assets/811d14c5-2882-4a83-ab46-19033164fb4c) Español-España
- ![image](https://github.com/user-attachments/assets/8307a4f1-cc83-4579-8313-ec53bcb4eb6c) Frances-Francia
- ![image](https://github.com/user-attachments/assets/956b95ff-5233-47b8-9a6f-a1f759c21425) Portugues-Brasil

## 11. Accesibilidad
La aplicación smartstock es compatible con aplicaciones de accesibilidad como la suite de Accesibilidad de android.
Para configurar el lector de pantalla en Android, puedes seguir estos pasos:
1. Abre la app de Configuración del dispositivo y presiona Google Tu nombre Administrar tu Cuenta de Google. En la parte superior, presiona Información personal. En "Preferencias generales para la Web", presiona Accesibilidad. Activa o desactiva la opción Lector de pantalla.
2. Descarga la aplicación gratuita modo lectura desde Google Play Store. Accede a Ajustes > Accesibilidad. Busca y selecciona "Modo lectura". Activa el acceso directo. En la ventana emergente, permite que el servicio tenga control completo de tu dispositivo.
3. Con Reading mode, puedes personalizar tu experiencia de lectura de pantallas en Android. Cambia el contraste, el color y el tamaño de la fuente del texto sin modificar el contenido. También puedes usar la función de lectura en voz alta para escuchar el contenido.

## 12. Notificaciones:

El usuario recibirá notificaciones en tiempo real cuando el sistema de monitoreo de stock active una alarma. 

Para ver las notificaciones 
activas en sistema siga las siguientes pasos:



1. Seleccionar en el menú de navegación la opción Notificaciones

<img width="418" alt="Screenshot 2025-05-16 at 8 57 09 PM" src="https://github.com/user-attachments/assets/62f7c381-46c0-4ba9-90c2-2e8f6f287ecb" />

2. El pantalla se mostraran las notificaciones disponibles 

<img width="418" alt="Screenshot 2025-05-16 at 8 57 09 PM" src="https://github.com/user-attachments/assets/55353f39-6184-45b5-98fe-ba3d045bcab7" />


## 12. Solución de Problemas
**Problemas comunes**:
- "Error de conexión": Verificar red móvil/WiFi
- "Sesión expirada": Volver a autenticarse
- "Almacenamiento lleno": Liberar espacio

## Anexos
- Contactos de soporte técnico
- Horarios de asistencia
- Glosario de términos técnicos

**Última actualización**: [14-05-2025]