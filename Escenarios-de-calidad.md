
# Especificación de Escenarios de Calidad - Módulo de Proveedores Web

## **Escenarios para el atributo: Disponibilidad**
### **Escenario 1 (ID: DISP-SCN3)**
| **ID:** DISP-SCN3 | **Atributo:** Disponibilidad | **Versión:** 001 |
|------------------|-----------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Final | Intento de registrar un fabricante y sus productos | Módulo de Proveedores | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se almacena correctamente la información de un fabricante y sus productos. | El proceso debe completarse en menos de 3 segundos. |

### **Escenario 2 (ID: DISP-SCN4)**
| **ID:** DISP-SCN4 | **Atributo:** Disponibilidad | **Versión:** 001 |
|------------------|-----------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Final | Intento de registrar fabricantes | Módulo de Proveedores | Operativo - Alta Carga |
| **Respuesta** | **Medida de la Respuesta** |
| El sistema permite el registro continuo de fabricantes. | Debe garantizar operación 7x24x365 sin interrupciones. |

---

## **Escenarios para el atributo: Integración**
### **Escenario 1 (ID: INT-SCN3)**
| **ID:** INT-SCN3 | **Atributo:** Integración | **Versión:** 001 |
|------------------|-------------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Módulo de Compras | Solicitud de integración con módulo de ventas e inventarios | Plataforma de Gestión | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se obtiene la información y se sincronizan los datos. | La integración debe completarse en menos de 2 segundos. |

---

## **Escenarios para el atributo: Latencia**
### **Escenario 1 (ID: LAT-SCN3)**
| **ID:** LAT-SCN3 | **Atributo:** Latencia | **Versión:** 001 |
|------------------|-----------------------|-----------------|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario Final | Solicitud de cálculo de optimización de compras | Módulo de Cálculo de Compras | Operativo - Normal |
| **Respuesta** | **Medida de la Respuesta** |
| Se genera el resultado de la optimización de compras. | El cálculo debe completarse en menos de 4 segundos. |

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

## **Tabla de Referencias**
| **ID del Escenario** | **Descripción** |
|---------------------|-------------------|
| DISP-SCN3 | Registro de fabricantes y productos en menos de 3 segundos |
| DISP-SCN4 | Registro continuo de fabricantes 7x24x365 |
| INT-SCN3 | Integración con módulo de ventas e inventarios en menos de 2 segundos |
| LAT-SCN3 | Optimización de compras en menos de 4 segundos |
| MANT-SCN1 | Modificación de algoritmos en menos de 30 horas/hombre |
| MANT-SCN2 | Cambio en reglas tributarias en menos de 10 horas/hombre |