## **Objetivos de Negocio**

| **ID** | **Objetivo de Negocio** | **Descripción** | **Tiempo de Cumplimiento** | **Mejora Esperada al Negocio** | **Impacto en la Arquitectura** |
|--------|-------------------------|-----------------|----------------------------|--------------------------------|--------------------------------|
| OBJ-001 | Optimización del Inventario | Implementar un sistema automatizado para reducir pérdidas por sobreabastecimiento y desabastecimiento. | 16 semanas | Reducción del 60% en pérdidas por perecederos, mejora del 35% en tiempos de respuesta. | Integración con sistemas de ventas y logística, algoritmos de optimización con cálculos en menos de 4 segundos. |
| OBJ-002 | Mejora en la Eficiencia de Entregas | Desarrollo de un sistema de planificación de rutas y control de despacho de productos. | 16 semanas | Reducción del 10% en costos por errores de entrega, optimización de rutas en un 20%. | Planificación de rutas en menos de 5 segundos, visualización de camiones en tiempo real con actualización cada 500ms. |
| OBJ-003 | Expansión del Mercado | Digitalizar la fuerza de ventas con una plataforma móvil para mejorar cobertura. | 16 semanas | Aumento del 3% anual en crecimiento del mercado. | Disponibilidad 24/7 de la aplicación, procesamiento de hasta 400 pedidos por minuto en picos de carga. |
| OBJ-004 | Automatización de Procesos de Venta | Desarrollo de una aplicación móvil para registro de pedidos en tiempo real. | 16 semanas | Reducción del 15% en pedidos mal procesados, mejora en la experiencia del cliente. | Consultas en tiempo real con respuesta en menos de 2 segundos, sincronización con inventarios sin retrasos. |
| OBJ-005 | Gestión Eficiente de Proveedores | Crear un módulo de proveedores que permita una mejor negociación y optimización de compras. | 16 semanas | Reducción del 20% en costos de compra por volumen y optimización del stock. | Registro masivo de productos en menos de 3 segundos, integración con ventas y logística en menos de 2 segundos. |

---

## **Restricciones de Negocio**

| **ID** | **Restricción de Negocio** | **Descripción** | **Usuario que Expresa la Restricción** | **Justificación** | **Impacto en la Arquitectura** |
|--------|----------------------------|-----------------|----------------------------------|------------------------------|--------------------------------|
| RES-NEG-002 | Plazo Estricto | El prototipo debe estar listo en 16 semanas sin posibilidad de extensión. | Gerente de Proyecto | Garantizar acceso a inversión y continuidad del proyecto. | Diseño modular con entregas incrementales, MVP funcional dentro del plazo. |
| RES-NEG-003 | Cumplimiento Normativo | El sistema debe cumplir con normativas comerciales y tributarias de cada país. | Gerente de Cumplimiento Normativo | Evitar sanciones y garantizar operaciones legales. | Implementación de un módulo adaptable para normativas, cambios en menos de 10 horas/hombre. |
| RES-NEG-004 | Integración con Módulos de Ventas y Compras | La sincronización entre compras, ventas e inventarios debe ser inmediata. | Director de Compras | Evitar errores de abastecimiento y mejorar la gestión del stock. | Integración en menos de 2 segundos, optimización de cálculos de compras en menos de 4 segundos. |
| RES-NEG-005 | Seguridad en el Manejo de Datos | El sistema debe garantizar la protección de datos de clientes y transacciones. | Gerente de Seguridad de TI | Cumplir con normativas de protección de datos y evitar fraudes. | Implementación de encriptación, detección de fraudes en menos de 2 segundos. |

---

## **Restricciones Tecnológicas**

| **ID** | **Restricción Tecnológica** | **Descripción** | **Usuario que Expresa la Restricción** | **Justificación** | **Impacto en la Arquitectura** |
|--------|----------------------------|-----------------|----------------------------------|------------------------------|--------------------------------|
| RES-TEC-001 | Stack de tecnología | El sistema debe desarrollarse en el stack de Flask/Python | Gerente de TI | Se presenta un mayor dominio de esta tecnología en todos los integrantes del equipo | Implementación debe hacerse bajo los lineamientos de diseño de la tecnología seleccionada |
| RES-TEG-002 | Presupuesto y Recursos Humanos | El equipo se limita a 4 arquitectos por 8 semanas y 4 desarrolladores por 8 semanas. | Gerente General | Control de costos y optimización de recursos. | Priorización de funcionalidades críticas, optimización de recursos en el diseño del sistema. |

# Atributos de Calidad

| **Atributo de Calidad** | **En qué situación es importante este atributo de calidad** |
|-------------------------|--------------------------------------------------------------|
| **Seguridad** | La plataforma debe proteger transacciones y datos de clientes, previniendo fraudes y accesos no autorizados en las operaciones de venta y distribución. |
| **Integración** | El sistema debe comunicarse con plataformas de ventas, inventario y logística en tiempo real para evitar discrepancias en los datos. |
| **Confidencialidad** | Se debe garantizar que solo personal autorizado pueda acceder a la información financiera y de clientes, asegurando cumplimiento de normativas de privacidad. |
| **Disponibilidad** | La solución debe estar operativa 24/7 para permitir la gestión continua de inventarios, ventas y logística sin interrupciones en todos los países donde opera CCP. |
| **Escalabilidad** | La infraestructura debe soportar el crecimiento del negocio, permitiendo la expansión de 30 a más de 100 bodegas sin afectar el rendimiento del sistema. |
| **Latencia** | Las consultas a inventarios y registros de pedidos deben realizarse en tiempo real, con tiempos de respuesta inferiores a 2 segundos para mejorar la experiencia del usuario. |
