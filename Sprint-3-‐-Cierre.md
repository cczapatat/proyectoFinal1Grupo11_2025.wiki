# Sprint 3 - Cierre

---

## Configuración del Ambiente de DevOps

- **Parametrización de integración continua / despliegue continuo:<br>**

Se establecen tres flujos de trabajo, el primero enfoca en la validación de pruebas unitarias y cobertura de código por cada componente; el segundo se enfoca en integrar el código de una rama _feature_ o _fix_ que cuenta con una **pull request** abierto sobre la rama principal (**main**) posterior a una revisión y aprobación de un compañero diferente a quien creo el **pull request**. El tercero se enfoca en garantizar el despliegue de la aplicación en ambiente productivo.
<br><br>

- - [push_feature_fix_branch](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/blob/main/.github/workflows/push_feature_fix_branch.yml)
1. Este workflow se dispara cuando se realiza un push en las ramas cuyo nombre tienen son de la forma `feature/HU**` `o fix/HU**`. De esta forma garantizamos que el proceso ejecutado de CI relacionados a validación de testing y coverage sean ejecutados solo en ramas feature o fix. 

2. Dentro de este workflow se han establecido condiciones para determinar si debemos proceder con la validación según el mensaje de confirmación o eventos específicos tales como _workflow_call_, _workflow_dispatch_ o _pull_request_review_. 

3. También dentro del workflow hay una parametrización del servicio PostgreSQL con variables de entorno y un health check para asegurar que la base de datos está lista antes de ser ejecutados los test 

4. Finalmente, dentro del workflow se hace validación de coverage en testing haciendo uso del archivo `coverage.py `con un threadshold de 90%, con el fin de garantizar que el código desarrollado siempre cuente con un alto nivel de cobertura en pruebas unitarias. <br><br>


- - [merge_on_main_after_approved_pr](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/blob/main/.github/workflows/merge_on_main_after_approved_pr.yml)

1. El workflow configurado dentro de este archivo es disparado cuando un pull request es creado o editado. Asegurando que sea ejecutada la ejecución de integración continua a partir de la validación de pruebas unitarias y cobertura de código. 

2. Dentro del flujo de trabajo, hay un paso de validación que verifica si el pull request ha sido aprobado. Esta validación activa la ejecución de pruebas unitarias y la evaluación de la cobertura de código. Si ambas pruebas son exitosas, el código se fusiona con la rama main. De este modo, garantizamos que todo el código incorporado a main sea compatible con el existente, asegurando la calidad en términos de pruebas unitarias y cobertura.<br><br>

- - [deployment_to_production](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/blob/main/.github/workflows/deployment_to_production.yml)

1. El workflow configurado dentro de este archivo es disparado manualmente desde la interfaz de Github Actions. Para ello se esta requiriendo 2 entradas del usuario: **reason** y **tag**. El primero para dar visibilidad del motivo del despliegue y el segundo servirá como tag del despliegue

2. El siguiente paso es darle accesos de escritura y realizar cambios en pull request al action de Github. 

3. Después, dentro del workflow se realiza la clonación del repositorio, hacer la configuración del git, crear y configurar archivos de credenciales se realiza la configuración de imagenes Docker ejecutando el script  **build-images.sh** pasando como atributo la etiqueta ingresada<br><b>

<img width="942" alt="image" src="https://github.com/user-attachments/assets/cc61e1ff-7ed4-469f-a06d-d49091e35f1d" />

## **Sprint Backlog y asignación por integrante**

**Tablero**: [Enlace](https://github.com/users/cczapatat/projects/3/views/13)<br><br>

## **Commits / pullrequest**

- - [Commits](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/commits/main/) sobre Main; Estos son mediante Pull Request o son commits asociados a la configuración de los workflows de Github Actions, de igual forma se pueden explorar los commits de otras ramas.
- - [Pull Requests](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/pulls?q=)<br><br>

## **Flujo de trabajo y estrategia de versionamiento**

Nuestro **flujo de trabajo** consiste en ramas feature/** y fix/** según las HU, no hay commits directos sobre la rama main a menos que sean para configuración de ambientes como los workflows actions, posterior a la finalización del desarrollo se genera un pull request desde la rama feature|fix/** a main el cual es revisado y aprobado mínimo por otro miembro del equipo.

### Ramas creadas durante el sprint
<img width="1156" alt="image" src="https://github.com/user-attachments/assets/07766881-6caf-4c0c-abc9-3040cb4b998e" />
<img width="1152" alt="image" src="https://github.com/user-attachments/assets/564246b3-1c21-4061-8c24-b666c9cff879" />

Para la **estrategia de versionamiento** decidimos usar Trunk Base (mayor información [enlace](https://www.atlassian.com/es/continuous-delivery/continuous-integration/trunk-based-development)), dado que nos ayuda a agilizar y promover la entrega continua, manteniendo código limpio y disponible para ser desplegado en todo momento.<br><br>

### Historial gráfico sobre Main
<img width="1485" alt="image" src="https://github.com/user-attachments/assets/60405f6f-dc4a-4c2b-8f3b-63711c57718a" />
<img width="1484" alt="image" src="https://github.com/user-attachments/assets/a3d3d3f1-bd63-4e57-9975-4c884443a942" />
<img width="1487" alt="image" src="https://github.com/user-attachments/assets/a334b583-644d-4b2d-9d1c-70a1196eb5a6" />


## **Ejecución de pruebas**
Para esta última semana del Sprint 3 de ejecución se garantizan pruebas unitarias sobre los componente trabajados en el Sprint usando Github Actions.<br>
En el siguiente enlace se pueden detallar ejecuciones a lo largo de la semana. [Enlace](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/actions/workflows/push_feature_fix_branch.yml)<br><br>
Y en la siguiente imagen se pueden observar la ejecución de pruebas unitarias exitosas de los diferentes componentes involucrados en las HU para el Sprint 3:

### Flujo General
!<img width="719" alt="image" src="https://github.com/user-attachments/assets/b4993608-c710-49a1-ba57-55d79c316d8d" />

### Componente de Document Manager
<img width="951" alt="image" src="https://github.com/user-attachments/assets/c0603a8d-b48f-4f56-92fc-bf9e7839ef77" />

### Componente de Stores
<img width="925" alt="image" src="https://github.com/user-attachments/assets/2460603d-b17b-49c8-9bb9-987cb18d5ebf" />

### Componente de Products
<img width="1015" alt="image" src="https://github.com/user-attachments/assets/8f0f3624-1095-4d16-b69d-dd7ca31ec9f1" />

### Componente de Product Worker
<img width="992" alt="image" src="https://github.com/user-attachments/assets/aca4537f-b0dd-476f-9032-6c245f6c2d04" />

### Componente de Massive
<img width="992" alt="image" src="https://github.com/user-attachments/assets/fb1b0a96-d7d0-4d7e-bc41-c209a41ef224" />

### Componente de Seller
<img width="1016" alt="image" src="https://github.com/user-attachments/assets/598d328a-9d84-459a-b782-186a29f51bec" />

### Componente de Client
<img width="969" alt="image" src="https://github.com/user-attachments/assets/184bc953-8e2b-4a91-854f-79bd37e9404d" />

### Componente de User Session Manager
<img width="953" alt="image" src="https://github.com/user-attachments/assets/f3ecabed-136d-4f28-ae71-2e94274190d2" />

### Componente de Stocks Api
<img width="996" alt="image" src="https://github.com/user-attachments/assets/b53d6fd8-9a25-4daf-a060-f6621ceea458" />

### Componente de Order
<img width="936" alt="image" src="https://github.com/user-attachments/assets/6f4fcf1b-2861-4edf-a69c-8d68acb89578" />

### Componente de Route
<img width="837" alt="image" src="https://github.com/user-attachments/assets/63985444-b89f-4a73-8755-238c83bf474e" />

### Componente de Video Api
<img width="968" alt="image" src="https://github.com/user-attachments/assets/c1aa546b-7833-4f45-aa34-be218b5e7d70" />

### Componente de Video Recommendation
<img width="1020" alt="image" src="https://github.com/user-attachments/assets/8f1422bd-79fe-4c46-8889-eaa40b306b99" />

### Componente de Visit
<img width="982" alt="image" src="https://github.com/user-attachments/assets/aa38c654-0fde-48aa-819f-2f997a729b2d" />

### Componente WEB
<img width="817" alt="image" src="https://github.com/user-attachments/assets/f9b02f7f-2275-423a-9998-db29d063cc8a" />

### Componente de Manufacture Api
<img width="1113" alt="image" src="https://github.com/user-attachments/assets/ff6d443f-1858-45d4-aca7-47c59fa8e96c" />

### Componente de Manufacture Worker
<img width="993" alt="image" src="https://github.com/user-attachments/assets/84663992-fe84-4c02-be66-f39f7d705bed" />

### Componente de Monitor
<img width="902" alt="image" src="https://github.com/user-attachments/assets/e02cd68c-a65f-4a53-9935-6dd581618c73" />

<br><br>

### **Aprobación de Pull Request**
<img width="842" alt="image" src="https://github.com/user-attachments/assets/34f26a68-f01c-47ed-8bae-4636720c3385" />

### **Deploy a Producción**
<img width="857" alt="image" src="https://github.com/user-attachments/assets/557fb070-0a2f-4abf-9123-bc920adb81f7" />

### Cypress:
También se garantiza la ejecución de pruebas E2E con Cypress para el componente Web:

#### Crear Alarma
<img width="1449" alt="Captura de pantalla 2025-05-16 a la(s) 9 16 55 p  m" src="https://github.com/user-attachments/assets/8afc7c39-6ac1-4175-8fbb-f9f1dc5145a7" />


### Espresso:
También se garantiza la ejecución de pruebas E2E con Expresso.

#### Consulta de disponibilidad de producto
![SearchProductStock](https://github.com/user-attachments/assets/73b8ca56-9f43-4a14-8f1d-c5b57067597d)

#### Notificación y Alertas por Stock
![image](https://github.com/user-attachments/assets/230b15f1-6b11-4a07-8a12-3d0323bafc58)


## **Peer review**

Tal como se mencionó en la semana anterior toda funcionalidad antes de ser integrada a la rama principal cuenta con un pull request, una revisión y aprobación por mínimo uno de los miembros del equipo, además la aprobación es necesaria para la ejecución de uno de los Github Actions.<br><br>

<img width="1181" alt="image" src="https://github.com/user-attachments/assets/b71c947b-c767-4bff-abe6-991e58e37d7b" />

## Evidencias de Avance Semanal - [Link](https://uniandes-my.sharepoint.com/:x:/g/personal/c_paradac_uniandes_edu_co/EcUBTbSwiIREo1XZbShECbUBZbyfU-LUq3xiCdE26A5ZsA?e=lWZS96) <br>

- **Burndown Chart**
Para el Sprint 3, estimamos ejecutar en total **41 story points**. Finalizando esta semana logramos ejecutar los últimos **14 story points**. Tal objetivo fue desarrollado a cabalidad tal y como se observa en la siguiente imagen:<br><br>

<img width="899" alt="image" src="https://github.com/user-attachments/assets/7385d874-11df-4961-8ffc-2a0acd062e2f" />

<br><br>

- **Velocity Time Chart**
Tal y como se mencionó previamente esta semana se tenia contemplado desarrollar **14 story points** lo cual se llevo con éxito. Esto se puede observar en la siguiente imagen:<br><br>

<img width="940" alt="image" src="https://github.com/user-attachments/assets/87e48d6f-792c-4117-adfa-e18e2a83cb5c" />

- **Business Value Chart**<br><br>
En esta semana 3 del Sprint 3, el valor de negocio estimado a entregar era aproximadamente de **14,29** para lograr un total acumulado **100**. Como se ha mencionado anteriormente, al lograr la ejecución de los puntos de historia estimados, dicho valor de negocio entregado se logró al finalizar esta semana: <br><br>

<img width="985" alt="image" src="https://github.com/user-attachments/assets/26d994e9-a9a9-4b7c-9efa-2c4544bfee4b" />

- **Release Burndown Chart**<br>
El sprint 3 comenzó con 41 puntos de historia faltantes. Al ejecutarse de manera exitosa cada una de las tareas, se cumple con el 100%:

<img width="795" alt="image" src="https://github.com/user-attachments/assets/cba34cd3-a531-4e8d-866c-ef31526d6c30" />

- **Code Coverage Chart** <br>

Para cada unos de los componentes backend se está contemplando una cobertura en pruebas unitarias mayor al 90%. Las siguientes imagenes evidencian que el código desarrollado es cubierto cubriendo tal condición: [Enlace](https://uniandes-my.sharepoint.com/:x:/r/personal/c_paradac_uniandes_edu_co/Documents/Proyecto%20II/Semana7/[Entregables-Semana7.xlsx](https://uniandes-my.sharepoint.com/:x:/r/personal/c_paradac_uniandes_edu_co/Documents/Proyecto%20II/Semana7/Entregables-Semana7.xlsx?d=wb44d01c588b04484a355d96d284409b5&csf=1&web=1&e=yOkQDJ&nav=MTVfezM0RDkzOTg1LUUwMEItNEU4OC1CMTZFLTUxREExQTQwRUNDQ30)?d=wb44d01c588b04484a355d96d284409b5&csf=1&web=1&e=yOkQDJ&nav=MTVfezM0RDkzOTg1LUUwMEItNEU4OC1CMTZFLTUxREExQTQwRUNDQ30)

<img width="1502" alt="image" src="https://github.com/user-attachments/assets/2718a42a-cea6-4303-a494-219a1583e3a1" />
<img width="1504" alt="image" src="https://github.com/user-attachments/assets/18608397-cf51-4188-a963-a1679860e609" />
<img width="1461" alt="image" src="https://github.com/user-attachments/assets/ce8490b5-0029-4c7c-a3fa-79e48c00837f" />


- **Retrospectiva** <br> [Enlace](https://miro.com/app/board/uXjVIHUpfvc=/?share_link_id=41593262623)
Finalizando Sprint hemos realizado al interior del equipo la retrospectiva del Sprint en donde salieron varios acuerdos y oportunidades de mejora a ser tenidas en cuenta para mejorar el flujo de trabajo y colaboración:

![DAKI - Retro Sprint 3-2](https://github.com/user-attachments/assets/a5f5b4fd-7e9d-4655-b50f-7bfb86d96d9c)

---

## Documentación del producto final.

### Documentación técnica del producto.

* **[Enlace](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/wiki/Documentaci%C3%B3n-T%C3%A9cnica-SmartStock)**

### Instructivo de usuario para el uso del producto

* **Aplicación Móvil**. **[Enlace](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/wiki/Manual-de-Operaci%C3%B3n-%E2%80%90-Aplicativo-M%C3%B3vil-SmartStock)**
* **Aplicación Web. [Enlace](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/wiki/Manual-de-Operaci%C3%B3n-%E2%80%90-Aplicativo-Web-SmartStock)**

---

## Tablero del Proyecto

* [Tablero Sprint 3](https://github.com/users/cczapatat/projects/3/views/13)
* [Plan de Trabajo](https://github.com/users/cczapatat/projects/3/views/7)

---

## Accesibilidad

* Se utiliza la prueba de accesibilidad de Android y se realizan las siguientes mejoras para el aplicativo mobile:
![image](https://github.com/user-attachments/assets/67cfb245-f1a3-4fef-8d07-06e3a1f3bcaa)
![image](https://github.com/user-attachments/assets/60bbe5bb-b096-4f78-80df-4ff23385464d)
![image](https://github.com/user-attachments/assets/6aca3711-bcb5-4fc7-b4b7-3534b59e221c)
