# Sprint 2 - Entrega Final

---

## Evidencias de Avance DevOps

- **Parametrización de integración continua / despliegue continuo:<br>**

Se establecen tres flujos de trabajo, el primero enfoca en la validación de pruebas unitarias y cobertura de código por cada componente; el segundo se enfoca en integrar el código de una rama _feature_ o _fix_ que cuenta con una **pull request** abierto sobre la rama principal (**main**) posterior a una revisión y aprobación de un compañero diferente a quien creo el **pull request**. El tercero se enfoca en garantizar el despliegue de la aplicación en ambiente productivo.
<br><br>

- - [push_feature_fix_branch](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/blob/main/.github/workflows/push_feature_fix_branch.yml)
1. Este workflow se dispara cuando se realiza un push en las ramas cuyo nombre tienen son de la forma `feature/HU**` `o fix/HU**`. De esta forma garantizamos que el proceso ejecutado de CI relacionados a validación de testing y coverage sean ejecutados solo en ramas feature o fix. 

2. Dentro de este workflow se ha establecidio condiciones para determinar si debemos proceder con la validacion segun el mensaje de confirmación o eventos especificos tales como _workflow_call_, _workflow_dispatch_ o _pull_request_review_. 

3. Tambien dentro del workflow hay una parametrizacion del servicio PostgreSQL con variables de entorno y un health check para asegurar que la base de datos esta lista antes de ser ejecutados los test 

4. Finalmente, dentro del workflow se hace validacion de coverage en testing haciendo uso del archivo `coverage.py `con un threadshold de 90%, con el fin de garantizar que el codigo desarrollado siempre cuente con un alto nivel de cobertura en pruebas unitarias. <br><br>


- - [merge_on_main_after_approved_pr](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/blob/main/.github/workflows/merge_on_main_after_approved_pr.yml)

1. El workflow configurado dentro de este archivo es disparado cuando un pull request es creado o editado. Asegurando que sea ejecutada la ejecucion de integración continua a partir de la validacion de pruebas unitarias y cobertura de codigo. 

2. Dentro del flujo de trabajo, hay un paso de validación que verifica si el pull request ha sido aprobado. Esta validación activa la ejecución de pruebas unitarias y la evaluación de la cobertura de código. Si ambas pruebas son exitosas, el código se fusiona con la rama main. De este modo, garantizamos que todo el código incorporado a main sea compatible con el existente, asegurando la calidad en términos de pruebas unitarias y cobertura.<br><br>

- - [deployment_to_production](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/blob/main/.github/workflows/deployment_to_production.yml)

1. El workflow configurado dentro de este archivo es disparado manualmente desde la interfaz de Github Actions. Para ello se esta requiriendo 2 entradas del usuario: **reason** y **tag**. El primero para dar visibilidad del motivo del despliegue y el segundo servirá como tag del despliegue

2. El siguiente paso es darle accesos de escritura y realizar cambios en pull request al action de Github. 

3. Despues dentro del workflow se realiza la clonacion del repo, hacer la configuracion del git, crear y configurar archivos de credenciales se realiza la configuración de imagenes Docker ejecutando el script  **build-images.sh** pasando como atributo la etiqueta ingresada<br><b>


## **Sprint Backlog y asignación por integrante**

Tablero: [Enlace](https://github.com/users/cczapatat/projects/3/views/11)<br><br>

## **Commits / pullrequest**

- - [Commits](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/commits/main/) sobre Main; Estos son mediantes Pull Request o son commits asociados a la configuración de los workflows de Github Actions, de igual forma se pueden explorar los commits de otras ramas.
- - [Pull Requests](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/pulls?q=)<br><br>

## **Flujo de trabajo y estrategia de versionamiento**

Nuestro **flujo de trabajo** consiste en ramas feature/** y fix/** según las HU, no hay commits directos sobre la rama main a menos que sean para configuración de ambientes como los workflows actions, posterior a la finalización del desarrollo se genera un pull request desde la rama feature|fix/** a main el cual es revisado y aprobado mínimo por otro miembro del equipo.

### Ramas creadas durante la semana
<img width="1434" alt="Captura de pantalla 2025-04-25 a la(s) 10 56 16 p  m" src="https://github.com/user-attachments/assets/0c5f8746-2643-44d4-9584-7ec75816dbdb"/>
<br><br>
Para la **estrategia de versionamiento** decidimos usar Trunk Base (mayor información [enlace](https://www.atlassian.com/es/continuous-delivery/continuous-integration/trunk-based-development)), dado que nos ayuda a agilizar y promover la entrega continua, manteniendo código limpio y disponible para ser desplegado en todo momento.<br><br>

### Historial gráfico sobre Main
<img width="1456" alt="image" src="https://github.com/user-attachments/assets/9c6cf156-bb46-488e-91d0-23aad604a993" />
<img width="1453" alt="image" src="https://github.com/user-attachments/assets/6f4ef230-0528-4178-9909-25492f121819" />
<img width="1454" alt="image" src="https://github.com/user-attachments/assets/d157aa7b-6886-4f0b-9eb4-cb3e1bd89e4f" />
<img width="1457" alt="image" src="https://github.com/user-attachments/assets/8e15be33-8db4-4bc5-9768-45d335f882a2" />

## **Ejecución de pruebas**
Para esta segunda semana del Sprint 2 de ejecución se garantizan pruebas unitarias sobre los componente trabajados en el Sprint usando Github Actions.<br>
En el siguiente enlace se pueden detallar ejecuciones a lo largo de la semana. [Enlace](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/actions/workflows/push_feature_fix_branch.yml)<br><br>
Y en la siguiente imagen se pueden observar la ejecución de pruebas unitarias exitosas de los diferentes componentes involucrados en las HU para el Sprint 1:

### Flujo General
<img width="791" alt="Captura de pantalla 2025-04-25 a la(s) 11 02 52 p  m" src="https://github.com/user-attachments/assets/63dce327-cbd7-4e95-8bd9-2a21850c7f3c" />


<br><br>

### **Aprobación de Pull Request**
![image](https://github.com/user-attachments/assets/d57db6fa-8417-446d-91d1-a63cfb5bed69)

### **Deploy a Producción**
<img width="1321" alt="Captura de pantalla 2025-04-26 a la(s) 1 16 53 a  m" src="https://github.com/user-attachments/assets/d1f09d7d-ff6e-4725-8b88-48aa20c6f074" /> <br><br>



### Cypress:
También se garantiza la ejecución de pruebas E2E con Cypress para el componente Web:

#### Modificar un producto individual
<img width="1660" alt="image" src="https://github.com/user-attachments/assets/705f9df2-ac1b-4dae-9891-ab90762485f0" />

#### Listar clientes asignados a  un vendedor
<img width="1667" alt="image" src="https://github.com/user-attachments/assets/199c9e5b-6b6a-4ff3-9eb1-9c3d8d23a618" />

#### Asignar productos a bodega
<img width="1665" alt="image" src="https://github.com/user-attachments/assets/b9ec465e-0eb1-4695-8a53-c37486efec6c" />

#### Cargar Múltiples Productos
<img width="1667" alt="image" src="https://github.com/user-attachments/assets/0495f440-4daa-499c-bd95-34069ac222ac" />

#### Asignar Vendedor a Cliente
<img width="1663" alt="image" src="https://github.com/user-attachments/assets/3001e79f-ccda-458b-a228-ae01c8966e53" />

#### Crear Pedido Por Parte del Vendedor
<img width="1668" alt="image" src="https://github.com/user-attachments/assets/7aba4358-2fb8-495f-b90a-67e90157a9bb" />
<img width="1672" alt="image" src="https://github.com/user-attachments/assets/730d7735-0f68-4e27-894e-44aa5c485ed8" />


### Espresso:
También se garantiza la ejecución de pruebas E2E con Expresso para el componente mobile en la creación de una orden:
![image](https://github.com/user-attachments/assets/c44ac89b-b320-4266-821b-daf291495f09)


## **Peer review**

Tal como se mencionó en la semana anterior toda funcionalidad antes de ser integrada a la rama principal cuenta con un pull request, una revisión y aprobación por mínimo uno de los miembros del equipo, además la aprobación es necesaria para la ejecución de uno de los Github Actions.<br><br>
![Captura de pantalla 2025-04-03 a la(s) 9 30 33 p  m](https://github.com/user-attachments/assets/07c3884e-d650-43aa-ac08-6f14cd775d5f)
<br><br>


## Evidencias de Cierre de Sprint - [Link]() <br>

- **Burndown Chart**<br><br>
Para el Sprint 2, estimamos ejecutar en total **32 story points**. Finalizando esta semana logramos ejecutar lo **19 story points** restantes. Esto se observa en la siguiente imagen:<br><br>

<img width="907" alt="Captura de pantalla 2025-04-26 a la(s) 12 08 03 a  m" src="https://github.com/user-attachments/assets/0910d609-18ba-4a40-9bc7-8c18781cc9df" />


<br><br>


- **Velocity Time Chart**<br><br>
Tal y como se mencionó previamente esta semana se tenia contemplado desarrollar **19 story points** lo cual se llevo con éxito. Esto se puede observar en la siguiente imagen:<br><br>

<img width="947" alt="Captura de pantalla 2025-04-26 a la(s) 12 08 22 a  m" src="https://github.com/user-attachments/assets/352fd058-1fa9-48cd-86f3-63325c94ccc9" /><br><br>


- **Business Value Chart** <br>
En esta semana 2 del Sprint 2, el valor de negocio estimado a entregar era aproximadamente de **19,4** para lograr un total acumulado **58,6**. Como se ha mencionado anteriormente, al lograr la ejecución de los puntos de historia estimados, dicho valor de negocio entregado se logró al finalizar esta semana: <br><br>

<img width="990" alt="Captura de pantalla 2025-04-26 a la(s) 12 10 21 a  m" src="https://github.com/user-attachments/assets/db3f1217-b418-43c0-a2b5-2f384757d88c" /><br><br>

- **Release Burndown Chart**<br>
El sprint 2 comenzóo con 64 puntos de historia faltantes. Al ejecutarse de manera exitosa cada una de las tareas, el Sprint 3 se comenzará con la ejecución de los **33 puntos de historia faltantes para completar el 100% del proyecto:

<img width="805" alt="Captura de pantalla 2025-04-26 a la(s) 12 12 34 a  m" src="https://github.com/user-attachments/assets/716c8ce1-0612-4115-9f42-46ea26408e7c" /><br><br>

- **Code Coverage Chart** <br>

Para cada unos de los componentes backend se está contemplando una cobertura en pruebas unitarias mayor al 90%. Las siguientes imagenes evidencian que el codigo desarrollado es cubierto cubriendo tal condicion:

### Componente de Document Manager
<img width="1686" alt="Captura de pantalla 2025-04-25 a la(s) 11 04 06 p  m" src="https://github.com/user-attachments/assets/f466de24-d111-4c43-8d5e-1c11da91ef8c" />



### Componente de Store
<img width="1675" alt="Captura de pantalla 2025-04-25 a la(s) 11 04 24 p  m" src="https://github.com/user-attachments/assets/fbe6f26c-1797-4de6-8348-33a46bfa6cec" />



### Componente de Products
<img width="1683" alt="Captura de pantalla 2025-04-25 a la(s) 11 04 43 p  m" src="https://github.com/user-attachments/assets/87ee13b7-840f-4a33-9058-1302d2e39a00" />



### Componente de Products Worker
<img width="1671" alt="Captura de pantalla 2025-04-25 a la(s) 11 04 59 p  m" src="https://github.com/user-attachments/assets/1f9ccfae-28ac-4608-a1ba-b39735c682b3" />



### Componente de Massive Worker
<img width="1672" alt="Captura de pantalla 2025-04-25 a la(s) 11 05 23 p  m" src="https://github.com/user-attachments/assets/77946929-1e7e-4576-aa35-38fd0cf820aa" />



### Componente de Seller
<img width="1673" alt="Captura de pantalla 2025-04-25 a la(s) 11 06 14 p  m" src="https://github.com/user-attachments/assets/bcff70ff-d6fc-4e54-b898-5e3e24ebe77b" />



### Componente de Client
<img width="1688" alt="Captura de pantalla 2025-04-25 a la(s) 11 06 30 p  m" src="https://github.com/user-attachments/assets/e6a32898-930a-4eae-925a-2df147170279" />



### Componente de UserSessionManager
<img width="1673" alt="Captura de pantalla 2025-04-25 a la(s) 11 07 18 p  m" src="https://github.com/user-attachments/assets/5438efaf-c7dd-4142-9c1b-1b174833eef8" />



### Componente de StockApi
<img width="1669" alt="Captura de pantalla 2025-04-25 a la(s) 11 07 37 p  m" src="https://github.com/user-attachments/assets/de72a948-5dda-4b46-9a14-cb8e097c6f0b" />



### Componente de Order
<img width="1668" alt="Captura de pantalla 2025-04-25 a la(s) 11 07 52 p  m" src="https://github.com/user-attachments/assets/0a77deed-138f-4392-8302-b97cbe975f63" />



### Componente de Videos Api
<img width="1665" alt="Captura de pantalla 2025-04-25 a la(s) 11 08 15 p  m" src="https://github.com/user-attachments/assets/c3910ed2-d866-4889-b3b6-98e90cbe8073" />



### Componente de Video Recommendention Worker
<img width="1674" alt="Captura de pantalla 2025-04-25 a la(s) 11 08 33 p  m" src="https://github.com/user-attachments/assets/a07c27d3-0d13-4f66-b1f6-68a2a50d81de" />



### Componente Web
<img width="1665" alt="Captura de pantalla 2025-04-25 a la(s) 11 09 02 p  m" src="https://github.com/user-attachments/assets/a0848ccb-87bc-49ff-a9f5-06bc9c6224ab" /><br><br>


- **Retrospectiva** <br>
Finalizando Sprint hemos realizado al interior del equipo la retrospectiva del Sprint en donde salieron varios acuerdos y oportunidades de mejora a ser tenidas en cuenta para mejorar el flujo de trabajo y colaboración:

![Captura de pantalla 2025-04-26 a la(s) 12 22 42 a  m](https://github.com/user-attachments/assets/91dcb941-ddd1-4cf3-89d7-09e7ec498d3a)


---
## Historias de usuario detalladas del Sprint 3
### [Tablero Sprint 3 Con Historias de Usuario Detalladas](https://github.com/users/cczapatat/projects/3/views/13)
---

## Tablero del Proyecto

* [Tablero Sprint 2](https://github.com/users/cczapatat/projects/3/views/11)
* [Plan de Trabajo](https://github.com/users/cczapatat/projects/3/views/7)<br>