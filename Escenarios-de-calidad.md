
# Especificación de Escenarios de Calidad 

## **Escenarios para el atributo: Disponibilidad**
### **Escenario 1 (ID: DISP-SCN1)**
| **ID:** DISP-SCN1 | **Atributo:** Disponibilidad | **Versión:** 001 |
|------------------|-----------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Final | Intento de registrar un fabricante y sus productos | Módulo de Proveedores | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se almacena correctamente la información de un fabricante y sus productos. | El proceso debe completarse en menos de 3 segundos. |

### **Escenario 2 (ID: DISP-SCN2)**
| **ID:** DISP-SCN2 | **Atributo:** Disponibilidad | **Versión:** 001 |
|------------------|-----------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Final | Intento de registrar fabricantes | Módulo de Proveedores | Operativo - Alta Carga |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema permite el registro continuo de fabricantes. | Debe garantizar operación 7x24x365 sin interrupciones. |

### **Escenario 3 (ID: DISP-SCN3)**
| **ID:** DISP-SCN3 | **Atributo:** Disponibilidad | **Versión:** 001 |
|------------------|-----------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Final | Intento de acceder a la aplicación en cualquier momento | Aplicación Móvil | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se garantiza el acceso sin interrupciones. | La aplicación debe estar operativa 7x24x365 sin fallos. |
---

## **Escenarios para el atributo: Integración**
### **Escenario 1 (ID: INT-SCN1)**
| **ID:** INT-SCN3 | **Atributo:** Integración | **Versión:** 001 |
|------------------|-------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Módulo de Compras | Solicitud de integración con módulo de ventas e inventarios | Plataforma de Gestión | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se obtiene la información y se sincronizan los datos. | La integración debe completarse en menos de 2 segundos. |
---


## **Escenarios para el atributo: Latencia**
### **Escenario 1 (ID: LAT-SCN1)**
| **ID:** LAT-SCN1 | **Atributo:** Latencia | **Versión:** 001 |
|------------------|-----------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Final | Solicitud de cálculo de optimización de compras | Módulo de Cálculo de Compras | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se genera el resultado de la optimización de compras. | El cálculo debe completarse en menos de 4 segundos. |



### **Escenario 2 (ID: LAT-SCN2)**
| **ID:** LAT-SCN2 | **Atributo:** Integración | **Versión:** 001 |
|------------------|-------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Aplicación Móvil | Consulta de disponibilidad de productos en tiempo real | Módulo de Inventarios | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se actualiza la disponibilidad de productos. | La información debe reflejarse en menos de 1 segundo. |

### **Escenario 3 (ID: LAT-SCN3)**
| **ID:** LAT-SCN3 | **Atributo:** Latencia | **Versión:** 001 |
|------------------|-----------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Final | Cálculo del tiempo de entrega de productos | Aplicación Móvil | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se genera el tiempo estimado de entrega y se notifica al usuario. | La notificación debe enviarse en menos de 2 segundos. |


### **Escenario 4 (ID: LAT-SCN4)**
| **ID:** LAT-SCN4 | **Atributo:** Latencia | **Versión:** 001 |
|------------------|-----------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Final | Registro de tenderos en la aplicación móvil | Módulo de Autenticación | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se completa el registro exitosamente. | El proceso debe completarse en menos de 1 segundo. |


### **Escenario 5 (ID: LAT-SCN5)**
| **ID:** LAT-SCN5 | **Atributo:** Latencia | **Versión:** 001 |
|------------------|-----------------------|-----------------|
| **Fuente**        | **Estímulo**                                        | **Artefacto**                 | **Ambiente**        |
| Usuario Final     | Solicitud para localizar un producto en la bodega   | Aplicación Web Logística      | Operativo - Normal  |
| **Respuesta**     | **Medida de la Respuesta**                          |
| El sistema localiza y muestra la ubicación del producto. | La localización debe completarse en menos de 1 segundo. |

### **Escenario 6 (ID: LAT-SCN6)**
| **ID:** LAT-SCN6 | **Atributo:** Latencia | **Versión:** 001 |
|------------------|-----------------------|-----------------|
| **Fuente**        | **Estímulo**                                       | **Artefacto**                 | **Ambiente**        |
| Encargado de Logística | Consulta de la ubicación de camiones en tiempo real | Aplicación Web Logística      | Operativo - Normal  |
| **Respuesta**     | **Medida de la Respuesta**                          |
| El sistema actualiza el mapa y la posición de los camiones. | La actualización debe realizarse en menos de 500 milisegundos. |

---

## **Escenarios para el atributo: Mantenibilidad**
### **Escenario 1 (ID: MANT-SCN1)**
| **ID:** MANT-SCN1 | **Atributo:** Mantenibilidad | **Versión:** 001 |
|------------------|---------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Equipo de Desarrollo | Solicitud de modificación o actualización del algoritmo de cálculo de compras | Módulo de Cálculo de Compras | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se actualiza el algoritmo con mejoras o correcciones. | La modificación debe realizarse en menos de 30 horas/hombre. |

### **Escenario 2 (ID: MANT-SCN2)**
| **ID:** MANT-SCN2 | **Atributo:** Mantenibilidad | **Versión:** 001 |
|------------------|---------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Equipo de Cumplimiento | Modificación de reglas tributarias y legales de productos en distintos países | Módulo de Cumplimiento | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se actualizan las reglas de cumplimiento sin afectar la operación. | Los cambios deben realizarse en menos de 10 horas/hombre. |
---

## **Escenarios para el atributo: Escalabilidad**
### **Escenario 1 (ID: ESC-SCN1)**
| **ID:** ESC-SCN3 | **Atributo:** Escalabilidad | **Versión:** 001 |
|------------------|---------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Plataforma de Ventas | Procesamiento de pedidos | Módulo de Ventas | Operativo - Alta Carga |
| **Respuesta** | **Medida de la Respuesta** |
| Se procesan pedidos sin afectar el rendimiento del sistema. | Capacidad de procesar hasta 400 pedidos por minuto durante una hora. |

---

## **Escenarios para el atributo: Rendimiento**

### **Escenario 1 (ID: REND-SCN1)**
| **ID:** REND-SCN1 | **Atributo:** Rendimiento | **Versión:** 001 |
|------------------|--------------------------|-----------------|
| **Fuente**        | **Estímulo**                                    | **Artefacto**                 | **Ambiente**        |
| Usuario Final     | Generación de rutas de entrega de camiones      | Aplicación Web Logística      | Operativo - Normal  |
| **Respuesta**     | **Medida de la Respuesta**                      |
| El sistema genera rutas de entrega optimizadas. | El cálculo debe completarse en menos de 5 segundos. |

### **Escenario 2 (ID: REND-SCN2)**
| **ID:** REND-SCN2 | **Atributo:** Rendimiento | **Versión:** 001 |
|------------------|--------------------------|-----------------|
| **Fuente**        | **Estímulo**                                      | **Artefacto**                 | **Ambiente**        |
| Usuario Final     | Solicitud de recomendación para orden de compra   | Aplicación Web Logística      | Operativo - Normal  |
| **Respuesta**     | **Medida de la Respuesta**                        |
| El sistema entrega la solución óptima para la orden. | La recomendación debe completarse en menos de 2 segundos. |

---

## **Escenarios para el atributo: Seguridad**

### **Escenario 1 (ID: SEG-SCN1)**
| **ID:** SEG-SCN1 | **Atributo:** Seguridad | **Versión:** 001 |
|------------------|--------------------------|-----------------|
| **Fuente**        | **Estímulo**                                      | **Artefacto**                 | **Ambiente**        |
|  Usuario no autorizado     | Intento de acceso a datos sensibles   | Sistema de autenticación y autorización     | Operativo - Normal  |
| **Respuesta**     | **Medida de la Respuesta**                        |
| Bloqueo del acceso no autorizado. | El bloqueo debe ocurrir en menos de 1 segundo. |

### **Escenario 2 (ID: SEG-SCN2)**
| **ID:** SEG-SCN2 | **Atributo:** Seguridad | **Versión:** 001 |
|------------------|--------------------------|-----------------|
| **Fuente**        | **Estímulo**                                      | **Artefacto**                 | **Ambiente**        |
|  Usuario    | Inicio de sesión en un dispositivo no reconocido.   | Sistema de autenticación.    | Operativo - Normal  |
| **Respuesta**     | **Medida de la Respuesta**                        |
| Notificación al correo electrónico del usuario. | La notificación debe enviarse el 100% de las veces. |

---

## **Escenarios para el atributo: Integración**

### **Escenario 1 (ID: INT-SCN1)**
| **ID:** INT-SCN1 | **Atributo:** Integración | **Versión:** 001 |
|------------------|--------------------------|-----------------|
| **Fuente**        | **Estímulo**                                      | **Artefacto**                 | **Ambiente**        |
|  Usuario     |  Selección de productos de un pedido   | Sistema de Bodega | Operativo - Normal  |
| **Respuesta**     | **Medida de la Respuesta**                        |
| Sugerencia de selección optima de los productos | Los sistemas de productos y bodega se deberan integrar el 100% de las veces para dar la respuesta adecuada. |

### **Escenario 2 (ID: INT-SCN2)**
| **ID:** INT-SCN2 | **Atributo:** Integración | **Versión:** 001 |
|------------------|--------------------------|-----------------|
| **Fuente**        | **Estímulo**                                      | **Artefacto**                 | **Ambiente**        |
|  Administrador    | Actualización del catálogo de productos.   | Sistema de Stock.    | Operativo - Normal  |
| **Respuesta**     | **Medida de la Respuesta**                        |
| Sincronización automática con todas las bodegas. | La sincronización debe ocurrir el 100% de las veces. |

---

## **Tabla de Referencias**

| **ID del Escenario** | **Descripción**                                                      | **Artefacto**                  |
|----------------------|----------------------------------------------------------------------|--------------------------------|
| DISP-SCN1            | Registro de fabricantes y productos en menos de 3 segundos           | 🌐 Módulo de Proveedores       |
| DISP-SCN2            | Registro continuo de fabricantes 7x24x365                            | 🌐 Módulo de Proveedores       |
| DISP-SCN3            | Disponibilidad continua de la aplicación móvil                       | 📱 Aplicación Móvil            |
| INT-SCN1             | Integración con módulo de ventas e inventarios en menos de 2 segundos| 🔗 Plataforma de Gestión       |
| INT-SCN2             | Consulta de disponibilidad de productos en tiempo real               | 📱 Módulo de Inventarios       |
| LAT-SCN1             | Cálculo de optimización de compras en menos de 4 segundos            | 🧮 Lambda de Cálculo de Compras|
| LAT-SCN2             | Actualización de disponibilidad de productos en menos de 1 segundo   | 📱 Módulo de Inventarios       |
| LAT-SCN3             | Cálculo del tiempo de entrega de productos en menos de 2 segundos    | 📱 Aplicación Móvil            |
| LAT-SCN4             | Registro de tenderos en la aplicación móvil en menos de 1 segundo    | 📱 Módulo de Autenticación     |
| LAT-SCN5             | Localización de un producto en la bodega en menos de 1 segundo       | 🌐 Aplicación Web Logística    |
| LAT-SCN6             | Actualización en tiempo real de la ubicación de camiones en 500ms    | 🌐 Aplicación Web Logística    |
| MANT-SCN1            | Modificación de algoritmos en menos de 30 horas/hombre               | 🧮 Lambda de Cálculo de Compras|
| MANT-SCN2            | Cambios en reglas tributarias en menos de 10 horas/hombre            | ⚖️ Módulo de Cumplimiento      |
| ESC-SCN1             | Procesamiento de hasta 400 pedidos por minuto durante una hora       | 🌐 Módulo de Ventas            |
| REND-SCN1            | Generación de rutas de entrega optimizadas en menos de 5 segundos    | 🌐 Aplicación Web Logística    |
| REND-SCN2            | Recomendación para orden de compra en menos de 2 segundos            | 🌐 Aplicación Web Logística    |
| SEG-SCN1             | Cualquier operación sospechosa deberá ser detectada en menos de 2 segundos           | 🌐 Aplicación Web Logística    |
| SEG-SCN2             | Solo las personas encargadas para poder realizar las compras y autorizar las ventas deben poder realizar estas operaciones            | 🌐 Aplicación Web Logística    |
| INT-SCN1             | La aplicación le recomendará a los encargados de la bodega, la forma más óptima y rápida de seleccionar todos los productos de un pedido         | 📱 Módulo de Bodega |
| INT-SCN2             | El módulo de compras debe poderse integrar con el módulo de ventas e inventarios            | 🌐 Aplicación Web Logística    |