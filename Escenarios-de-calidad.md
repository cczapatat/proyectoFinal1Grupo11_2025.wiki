
# Especificación de Escenarios de Calidad

## Atributos de Calidad

| **Atributo de Calidad** | **En qué situación es importante este atributo de calidad** |
|-------------------------|--------------------------------------------------------------|
| **Seguridad** | La plataforma debe proteger transacciones y datos de clientes, previniendo fraudes y accesos no autorizados en las operaciones de venta y distribución. |
| **Integración** | El sistema debe comunicarse con plataformas de ventas, inventario y logística en tiempo real para evitar discrepancias en los datos. |
| **Confidencialidad** | Se debe garantizar que solo personal autorizado pueda acceder a la información financiera y de clientes, asegurando cumplimiento de normativas de privacidad. |
| **Disponibilidad** | La solución debe estar operativa 24/7 para permitir la gestión continua de inventarios, ventas y logística sin interrupciones en todos los países donde opera CCP. |
| **Escalabilidad** | La infraestructura debe soportar el crecimiento del negocio, permitiendo la expansión de 30 a más de 100 bodegas sin afectar el rendimiento del sistema. |
| **Latencia** | Las consultas a inventarios y registros de pedidos deben realizarse en tiempo real, con tiempos de respuesta inferiores a 2 segundos para mejorar la experiencia del usuario. |


## **Escenarios para el atributo: 🔐 Seguridad**
### **Escenario 1 (ID: SEC-SCN1)**
| **ID:** SEC-SCN1 | **Atributo:** Seguridad | **Versión:** 001 |
|------------------|-----------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Administrador | Intento de acceso no autorizado a la plataforma | Sistema de Gestión de Usuarios | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se bloquea el intento de acceso y se genera una alerta de seguridad. | El bloqueo ocurre en menos de 0.5 segundos y la alerta se envía al administrador en tiempo real. |

### **Escenario 2 (ID: SEC-SCN2)**
| **ID:** SEC-SCN2 | **Atributo:** Seguridad | **Versión:** 001 |
|------------------|-----------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Final | Intento de acceso con credenciales inválidas más de 3 veces consecutivas | Sistema de Autenticación | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se bloquea la cuenta temporalmente y se notifica al usuario vía correo electrónico. | La notificación se envía en menos de 2 segundos tras el tercer intento fallido. |

---

## **Escenarios para el atributo: 🔁 Integración**
### **Escenario 1 (ID: INT-SCN1)**
| **ID:** INT-SCN1 | **Atributo:** Integración | **Versión:** 001 |
|------------------|-------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| API de Ventas | Solicitud de sincronización con el módulo de inventarios | Plataforma de Gestión | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se realiza la sincronización y se actualizan los datos de inventario. | La actualización se completa en menos de 1 segundo. |


### **Escenario 2 (ID: INT-SCN2)**
| **ID:** INT-SCN2 | **Atributo:** Integración | **Versión:** 001 |
|------------------|-------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| API de Pagos | Confirmación de pago por parte del cliente | Pasarela de Pagos | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se actualiza el estado del pedido y se notifica a logística. | El estado del pedido se actualiza en menos de 2 segundos. |

---

## **Escenarios para el atributo: ⛔️ Confidencialidad**

### **Escenario 1 (ID: CONF-SCN1)**
| **ID:** CONF-SCN1 | **Atributo:** Confidencialidad | **Versión:** 001 |
|------------------|----------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Administrador | Solicitud de acceso a información sensible | Módulo de Control de Acceso | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se verifica el rol del usuario antes de conceder acceso. | La verificación se completa en menos de 0.8 segundos. |


### **Escenario 2 (ID: CONF-SCN2)**
| **ID:** CONF-SCN2 | **Atributo:** Confidencialidad | **Versión:** 001 |
|------------------|----------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Final | Intento de descargar datos personales de clientes sin autorización | Sistema de Protección de Datos | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se bloquea la solicitud y se genera un registro de auditoría. | El bloqueo ocurre en menos de 1 segundo y la auditoría se registra en tiempo real. |

# Especificación de Escenarios de Calidad

## **Escenarios para el atributo: ✅ Disponibilidad**
### **Escenario 1 (ID: DISP-SCN1)**
| **ID:** DISP-SCN1 | **Atributo:** Disponibilidad | **Versión:** 001 |
|------------------|-----------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Final | Intento de acceder al sistema en horario pico | Servidor de Aplicaciones | Operativo - Alta Carga |
| **Respuesta** | **Medida de la Respuesta** |
| Se garantiza el acceso sin interrupciones. | La respuesta del sistema no debe superar los 2 segundos. |


### **Escenario 2 (ID: DISP-SCN2)**
| **ID:** DISP-SCN2 | **Atributo:** Disponibilidad | **Versión:** 001 |
|------------------|-----------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Sistema de Monitoreo | Detección de caída del sistema | Servidor de Recuperación | Operativo - Falla Simulada |
| **Respuesta** | **Medida de la Respuesta** |
| Se activa la recuperación automática del sistema. | El sistema debe reiniciarse en menos de 5 segundos. |

---

## **Escenarios para el atributo: ↗️ Escalabilidad**

### **Escenario 1 (ID: ESC-SCN1)**
| **ID:** ESC-SCN1 | **Atributo:** Escalabilidad | **Versión:** 001 |
|------------------|---------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Plataforma de Usuarios | Incremento repentino de usuarios concurrentes | Infraestructura en la Nube | Operativo - Alta Carga |
| **Respuesta** | **Medida de la Respuesta** |
| Se despliegan instancias adicionales de servidores. | El escalado ocurre en menos de 3 segundos. |

### **Escenario 2 (ID: ESC-SCN2)**
| **ID:** ESC-SCN2 | **Atributo:** Escalabilidad | **Versión:** 001 |
|------------------|---------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| API de Procesamiento | Aumento del volumen de datos procesados | Sistema de Procesamiento de Datos | Operativo - Alta Demanda |
| **Respuesta** | **Medida de la Respuesta** |
| Se activan procesos en paralelo para optimizar rendimiento. | El procesamiento se mantiene estable con tiempos de respuesta inferiores a 5 segundos. |


---

## **Escenarios para el atributo: 🔜 Latencia**
### **Escenario 1 (ID: LAT-SCN1)**
| **ID:** LAT-SCN1 | **Atributo:** Latencia | **Versión:** 001 |
|------------------|-----------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Final | Realiza una consulta de inventario | Sistema de Inventarios | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se obtiene la información del inventario. | La consulta se resuelve en menos de 1 segundo. |


### **Escenario 2 (ID: LAT-SCN2)**
| **ID:** LAT-SCN2 | **Atributo:** Latencia | **Versión:** 001 |
|------------------|-----------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| API Externa | Solicitud de datos de clientes | Sistema de Datos | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se obtiene la información solicitada. | La respuesta debe tardar menos de 0.5 segundos. |

---
