# Sprint 1 - Entrega Final

---

## Evidencias de avance DevOps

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

<img width="1237" alt="Captura de pantalla 2025-04-04 a la(s) 12 44 27 a  m" src="https://github.com/user-attachments/assets/117f0aef-c205-4cc8-bb5a-01d087e7b11f" />



## **Sprint Backlog y asignación por integrante**

Tablero: [Enlace](https://github.com/users/cczapatat/projects/3/views/10)<br><br>

## **Commits / pullrequest**

- - [Commits](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/commits/main/) sobre Main; Estos son mediantes Pull Request o son commits asociados a la configuración de los workflows de Github Actions, de igual forma se pueden explorar los commits de otras ramas.
- - [Pull Requests](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/pulls?q=)<br><br>

## **Flujo de trabajo y estrategia de versionamiento**

Nuestro **flujo de trabajo** consiste en ramas feature/** y fix/** según las HU, no hay commits directos sobre la rama main a menos que sean para configuración de ambientes como los workflows actions, posterior a la finalización del desarrollo se genera un pull request desde la rama feature|fix/** a main el cual es revisado y aprobado mínimo por otro miembro del equipo.

Para la **estrategia de versionamiento** decidimos usar Trunk Base (mayor información [enlace](https://www.atlassian.com/es/continuous-delivery/continuous-integration/trunk-based-development)), dado que nos ayuda a agilizar y promover la entrega continua, manteniendo código limpio y disponible para ser desplegado en todo momento.<br><br>


## **Ejecución de pruebas**
Para esta segunda semana del Sprint 1 de ejecución se garantizan pruebas unitarias sobre los componente trabajados en el Sprint usando Github Actions.<br>
En el siguiente enlace se pueden detallar ejecuciones a lo largo de la semana. [Enlace](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/actions/workflows/push_feature_fix_branch.yml)<br><br>
Y en la siguiente imagen se pueden observar la ejecución de pruebas unitarias exitosas de los diferentes componentes involucrados en las HU para el Sprint 1:

![Captura de pantalla 2025-04-03 a la(s) 9 33 05 p  m](https://github.com/user-attachments/assets/78e1d8cf-7dde-46da-bf63-036008fa7952)

<br><br>

![Captura de pantalla 2025-04-03 a la(s) 9 33 53 p  m](https://github.com/user-attachments/assets/3172b944-1751-4064-9919-fa997f7096ae)


<br><br>

### Cypress:
Tambien se garantiza la ejecución de pruebas E2E con Cypress para el componente Web:

![image (1)](https://github.com/user-attachments/assets/40d2fac0-0ae3-42c2-8a8b-a7c48bd86814)<br><br>
![image (2)](https://github.com/user-attachments/assets/279fe025-8f58-46cc-ae12-1794ef07aff1)<br><br>
![image](https://github.com/user-attachments/assets/254e752a-4fea-4d35-935f-d8a6c1164e7f)<br><br>
![image (3)](https://github.com/user-attachments/assets/152c543a-d0f3-4e57-a88b-151076227e7c)<br><br>
![image (4)](https://github.com/user-attachments/assets/b3504005-1540-4364-ad31-b9b6c1d9fa32)<br><br>
<img width="1714" alt="Captura de pantalla 2025-04-04 a la(s) 7 34 10 a  m" src="https://github.com/user-attachments/assets/b18db13a-981d-4d83-ac87-5d27000787f7" /><br>



### Espresso:
Tambien se garantiza la ejecución de pruebas E2E con Espresso para el componente Mobile:
![image](https://github.com/user-attachments/assets/d39b6c93-abcd-49ed-a8e0-6b37e5f7ae94)


## **Peer review**

Tal como se mencionó en la semana anterior toda funcionalidad antes de ser integrada a la rama principal cuenta con un pull request, una revisión y aprobación por mínimo uno de los miembros del equipo, además la aprobación es necesaria para la ejecución de uno de los Github Actions.<br><br>
![Captura de pantalla 2025-04-03 a la(s) 9 30 33 p  m](https://github.com/user-attachments/assets/07c3884e-d650-43aa-ac08-6f14cd775d5f)
<br><br>


## Evidencias de cierre de Sprint - [Link](https://uniandes-my.sharepoint.com/:x:/r/personal/c_paradac_uniandes_edu_co/Documents/Proyecto%20II/Semana2/Entregables-Semana2.xlsx?d=wb7f8a6a294024110ac4b55eac029243e&csf=1&web=1&e=QnBfcr) <br>

- **Burndown Chart**
Como esta semana comenzamos el Sprint 1, para este sprint estimamos ejecutar **34 story points** incluyendo los 9 puntos de historia estimados que nos llevará hacer el alistamiento del ambiente. 

Finalizando esta semana logramos ejecutar los **17 story points** restantes del sprint que fueron estimados tal y como se observa en la siguiente imagen:<br><br>

![Captura de pantalla 2025-04-03 a la(s) 9 21 25 p  m](https://github.com/user-attachments/assets/1ff8b2ad-1867-44c1-ad15-c27e946f332a)
<br><br>


- **Velocity Time Chart**
Tal y como se mencionó previamente esta semana se tenia contemplado desarrollar los otros **17 story points** faltantes dentro de la planeación. Al término de la semana se logró tal objetivo tal y como se observa en la siguiente imagen:<br><br>
![Captura de pantalla 2025-04-03 a la(s) 9 20 20 p  m](https://github.com/user-attachments/assets/9b3d509f-25c7-4f30-a66a-c18ab5c67ba8)



- **Business Value Chart**<br><br>
En esta semana 2 del Sprint 1, el valor de negocio estimado a entregar era aproximadamente de **18,37* incrementando significativamente el valor en comparación al 7,14 entregado en la semana Anterior. Como se ha mencionado anteriormente, al lograr la ejecución de los puntos de historia estimados, dicho valor de negocio entregado se logró al finalizar esta semana: <br><br>

![Captura de pantalla 2025-04-03 a la(s) 9 19 20 p  m](https://github.com/user-attachments/assets/728b2c1e-889c-41e7-a3ad-86d5967958b6)

- **Release Burndown Chart**<br><br>
Para el proyecto en general tenemos **98 puntos de historia** de los cuales se tiene contemplado ejecutar **34 puntos de historia**. Como Se ha mencionado previamente, al entregar tal cantidad de puntos comprometidos, vamos a comenzar el Sprint 2 con **64 puntos de historia** restantes. Estimamos finalizar el Sprint 2 con **33 puntos de historia pendientes**:

![Captura de pantalla 2025-04-03 a la(s) 9 48 01 p  m](https://github.com/user-attachments/assets/58dcdbd3-c813-4e23-a221-856a72eb2efd)

<br><br>

- **Code Coverage Chart**<br><br>

Para cada unos de los componentes backend se está contemplando una cobertura en pruebas unitarias mayor al 90%. Las siguientes imagenes evidencian que el codigo desarrollado es cubierto cubriendo tal condicion: 

![Captura de pantalla 2025-04-03 a la(s) 9 52 51 p  m](https://github.com/user-attachments/assets/0c347340-f68e-446b-8062-296b626750a9)<br><br>
![Captura de pantalla 2025-04-03 a la(s) 9 53 12 p  m](https://github.com/user-attachments/assets/db04cb6f-f264-4610-86e4-f684a45e435d)<br><br>
![Captura de pantalla 2025-04-03 a la(s) 9 53 43 p  m](https://github.com/user-attachments/assets/be1ce545-e98e-4bab-be9f-b31534e9ebad)<br><br>
![Captura de pantalla 2025-04-03 a la(s) 9 54 09 p  m](https://github.com/user-attachments/assets/5f5da3df-74b5-41ca-84b2-9a664d8c54b5)<br><br>
![Captura de pantalla 2025-04-03 a la(s) 9 54 26 p  m](https://github.com/user-attachments/assets/149c3b82-fbd9-4338-9b82-6f3fbe7b1f60)<br><br><br>

Para el componente Web se garantizó un porcentaje de cobertura en pruebas unitarias de por encima del **60%** tal y como se observa en la siguiente imagen:

![Captura de pantalla 2025-04-03 a la(s) 10 01 02 p  m](https://github.com/user-attachments/assets/e631a011-1cc5-4983-83ce-7097fb948c07)
<br><br>


- **Retrospectiva** [link](https://miro.com/welcomeonboard/SS9PS0ZubFEyVjMyR1N2Uk9YdUUxV211Ri9JOCtRa01kZzVCaGZzS29mcStPdnNKSVpaUHhjSHJ4YU9kRksvK1lmQXI4ZnN6TGhSQjkvd2pJSUl6UnF3cHl6aEkrRGpUNlZtYXM3b2FzTnk3NzYrNzhRd0trVnl3Z3FoMHVFQWh3VHhHVHd5UWtSM1BidUtUYmxycDRnPT0hdjE=?share_link_id=49268548987)

Finalizando Sprint hemos realizado al interior del equipo la retrospectiva del Sprint en donde salieron varios acuerdos y oportunidades de mejora a ser tenidas en cuenta para mejorar el flujo de trabajo y colaboración:

![DAKI - Retro Sprint 1](https://github.com/user-attachments/assets/1875f6bf-a462-4035-9446-b84eac7f6b56)

---
<br><br>

## Historias de usuario detalladas del Sprint 2
* [Tablero Sprint 2 Con Historias de Usuario Detalladas](https://github.com/users/cczapatat/projects/3/views/11)

---

## Tablero del Proyecto

* [Tablero Sprint 1](https://github.com/users/cczapatat/projects/3/views/10)
* [Plan de Trabajo](https://github.com/users/cczapatat/projects/3/views/7)<br>