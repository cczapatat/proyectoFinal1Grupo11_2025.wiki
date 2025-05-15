# Manual de Operación - Aplicativo Móvil SmartStock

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
2. Presionar botón "Ingresar"
3. Validación de credenciales

![Pantalla de Login](images/login.jpg)  
*Figura 1: Interfaz de autenticación*

**Notas**:
- Reestablecer contraseña mediante [procedimiento]
- Bloqueo después de X intentos fallidos

## 4. Módulo de Clientes
### 4.1 Lista de Clientes
**Procedimiento**:
1. Despliegue de clientes asignados
2. Filtros disponibles (zona, tipo cliente)
3. Búsqueda por nombre

![Listado de clientes](images/client_list.jpg)

### 4.2 Crear Cliente
**Procedimiento**:
1. Seleccionar ➕ en barra superior
2. Completar formulario obligatorio
3. Adjuntar documentos (opcional)
4. Confirmar creación

**Campos obligatorios**:
- Nombre comercial
- Tipo de cliente
- Geolocalización

## 5. Módulo de Visitas
### 5.1 Registrar Visita
**Procedimiento**:
1. Seleccionar cliente de la lista
2. Presionar "Registrar visita"
3. Ingresar observaciones
4. Adjuntar evidencias (fotos/video)
5. Confirmar registro

![Formulario visita](images/visit_form.jpg)

### 5.2 Listar Visitas
**Funcionalidades**:
- Filtrar por fecha/rango
- Ver detalle completo
- Exportar reporte (PDF/Excel)

## 6. Módulo de Productos
### 6.1 Consultar Productos
**Procedimiento**:
1. Acceder a menú "Productos"
2. Buscar por código/descripción
3. Ver stock disponible
4. Ver precios y promociones

![Consulta de productos](images/products.jpg)

## 7. Proceso de Pedidos
### 7.1 Crear Pedido
**Flujo completo**:
1. Seleccionar cliente
2. Agregar productos al carrito
3. Especificar cantidades
4. Aplicar descuentos (si aplica)
5. Confirmar pedido
6. Generar comprobante

**Validaciones**:
- Stock mínimo
- Límite de crédito

## 8. Multimedia
### 8.1 Cargar Video
**Instrucciones**:
1. Seleccionar opción "Adjuntar video"
2. Grabar nuevo o seleccionar existente
3. Comprimir archivo (automático)
4. Subir al servidor

**Especificaciones técnicas**:
- Duración máxima: X min
- Formato: MP4
- Tamaño máximo: XX MB

## 9. Configuración y Seguridad
### 9.1 Cerrar Sesión
**Procedimiento**:
1. Acceder a menú perfil
2. Seleccionar "Cerrar sesión"
3. Confirmar acción

**Notas de seguridad**:
- Sesión expira después de X minutos inactivo
- Registro de actividades en bitácora

## 10. Solución de Problemas
**Problemas comunes**:
- "Error de conexión": Verificar red móvil/WiFi
- "Sesión expirada": Volver a autenticarse
- "Almacenamiento lleno": Liberar espacio

## Anexos
- Contactos de soporte técnico
- Horarios de asistencia
- Glosario de términos técnicos

**Última actualización**: [Fecha]