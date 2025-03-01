# Semana 6

---
## Informe de avance de la ejecución de los experimentos.

Como avance en la ejecución de experimentos para la semana 6, de acuerdo al [plan de pruebas](https://uniandes-my.sharepoint.com/:b:/g/personal/c_zapatat_uniandes_edu_co/EVfmxt5MRvpChru4XCtU1TIBCGAO7fwB3A_KKf1WGz_zDA?e=qdXTuy) se realizo la construcción de los siguientes componentes y su respectivo despliegue en GCP, garantizando el correcto flujo base del experimento **_DISP-SCN1 - Disponibilidad - Registro de fabricantes_**<br>

_Se adjunta enlace al documento de experimentos_ _[PDF](https://uniandes-my.sharepoint.com/:b:/g/personal/c_zapatat_uniandes_edu_co/EVL8URrJpn9Fmv4G7U1MSGcBQCHAYe028Ry1x4sOAsaMmg?e=VE2NeW)_<br>

_Se añade referencia gráfica al experimento mencionado donde se visualizan los componente asociados_<br>
![DISP-SCN1 - Disponibilidad - Registro de fabricantes](https://github.com/user-attachments/assets/f9c01404-8cee-42e2-a6e0-050f36fbe522)<br>

### Componentes.

- [manufacture-api](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/tree/main/manufacture_api)
- [manufacture-worker](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/tree/main/manufacturers_worker)
- [massive-worker](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/tree/main/massive_worker)
- [document-manager](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/tree/main/document_manager)

### Despliegue en GCP

Para el despliegue en GCP, se usaron las siguientes API.<br>

- **Pub/Sub**<br>
![image](https://github.com/user-attachments/assets/a9b2b181-4ac0-4555-93f0-49736387921b)<br>
![image](https://github.com/user-attachments/assets/ad3ca32f-711f-4521-b19a-70b5f354d849)<br>
- Cloud Storage<br>
![image](https://github.com/user-attachments/assets/95c94139-8a67-4c36-bfa2-1db4e0ccef27)<br>

- **Cloud SQL**<br>
![image](https://github.com/user-attachments/assets/5670ff67-7598-453f-ba50-3b04902b3be0)<br>

- **Kubernetes**<br>
![image](https://github.com/user-attachments/assets/7bc0eca1-c55c-4e15-bf09-f5605dad1e9b)<br>
![image](https://github.com/user-attachments/assets/5d611506-c583-4213-b393-f999791ee2d5)<br>

### Despliegue en Kubernes

Como proceso de despliegue en Kubernes generamos una nueva carpeta de deployment el cual contiene los archivos guías para el correcto despliegue.<br>

- [deployment](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/tree/main/deployment)<br>

---
## Avance del prototipo  (mockup) web/móvil.

La herramienta seleccionada para la generación de los mockups fue **Figma**

- [Avance Mockup Web](https://www.figma.com/design/UX4jGxVLLvaIUUHQ5QW3Ir/ProyectoFinal1?node-id=0-1&p=f&t=HqjGc57T4PeICzS6-0)
- [Avance Navegación Web](https://www.figma.com/proto/UX4jGxVLLvaIUUHQ5QW3Ir/ProyectoFinal1?node-id=44-17527&p=f&t=HqjGc57T4PeICzS6-0&scaling=contain&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=44%3A17527)

- [Avance Mockup Móvil](https://www.figma.com/design/UX4jGxVLLvaIUUHQ5QW3Ir/ProyectoFinal1?node-id=38-9177&p=f&t=HqjGc57T4PeICzS6-0)

---
## Actualización del documento de arquitectura

Respecto al documento de arquitectura este no presento cambios, también se adjunta [PDF](https://uniandes-my.sharepoint.com/:b:/g/personal/c_zapatat_uniandes_edu_co/EeEKO3ndzuVOjT7yJAsM9wIBXkUN0B87Q1wZfQ4GpvDG3Q?e=ouR94R)

---
## Plan de trabajo y tablero

[Enlace](https://github.com/users/cczapatat/projects/3/views/7)<br>
_Las actividades planeadas de la semana se cerraron con éxito_