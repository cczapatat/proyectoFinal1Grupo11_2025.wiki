# Sprint 2 - Avance

---

## Configuracion del Ambiente de DevOps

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

Tablero: [Enlace](https://github.com/users/cczapatat/projects/3/views/11)<br><br>

## **Commits / pullrequest**

- - [Commits](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/commits/main/) sobre Main; Estos son mediantes Pull Request o son commits asociados a la configuración de los workflows de Github Actions, de igual forma se pueden explorar los commits de otras ramas.
- - [Pull Requests](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/pulls?q=)<br><br>

## **Flujo de trabajo y estrategia de versionamiento**

Nuestro **flujo de trabajo** consiste en ramas feature/** y fix/** según las HU, no hay commits directos sobre la rama main a menos que sean para configuración de ambientes como los workflows actions, posterior a la finalización del desarrollo se genera un pull request desde la rama feature|fix/** a main el cual es revisado y aprobado mínimo por otro miembro del equipo.

### Ramas creadas durante la semana
![image](https://github.com/user-attachments/assets/61ed1bb7-dd99-4fcf-ae66-c38427f32b9f)

Para la **estrategia de versionamiento** decidimos usar Trunk Base (mayor información [enlace](https://www.atlassian.com/es/continuous-delivery/continuous-integration/trunk-based-development)), dado que nos ayuda a agilizar y promover la entrega continua, manteniendo código limpio y disponible para ser desplegado en todo momento.<br><br>

### Historial gráfico sobre Main
![image](https://github.com/user-attachments/assets/72f24e2b-ba40-427c-be72-1973f0ef7bd9)
![image](https://github.com/user-attachments/assets/9fe930b4-5c92-4aa4-be24-b537ff7d9e0c)

## **Ejecución de pruebas**
Para esta segunda semana del Sprint 2 de ejecución se garantizan pruebas unitarias sobre los componente trabajados en el Sprint usando Github Actions.<br>
En el siguiente enlace se pueden detallar ejecuciones a lo largo de la semana. [Enlace](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/actions/workflows/push_feature_fix_branch.yml)<br><br>
Y en la siguiente imagen se pueden observar la ejecución de pruebas unitarias exitosas de los diferentes componentes involucrados en las HU para el Sprint 1:

### Flujo General
![image](https://github.com/user-attachments/assets/0313a688-801a-4a0f-af96-1cadc53227e8)

### Componente de Store
![image](https://github.com/user-attachments/assets/5896ba59-6b38-476f-ba8e-fef4f84ab09e)

### Componente de Products
![image](https://github.com/user-attachments/assets/28949cd3-e7cf-4027-b2ec-f87d95ddf1c5)

### Componente de Seller
![image](https://github.com/user-attachments/assets/13dcb314-5238-48b2-809f-8fea2e6faa15)

### Componente de Client
![image](https://github.com/user-attachments/assets/12b6aa94-c473-4453-8cd0-640115063a29)

### Componente de UserSessionManager
![image](https://github.com/user-attachments/assets/247d502d-68d9-4675-9ee5-4406b8948916)

### Componente de StockApi
![image](https://github.com/user-attachments/assets/d039352a-f210-4041-b0fd-32f74d3a9259)

### Componente de Order
![image](https://github.com/user-attachments/assets/e956b0da-a701-4f5c-be92-56fbed3778ae)

### Componente Web
![image](https://github.com/user-attachments/assets/c6021196-99f5-4123-aa94-deb04ee3765c)

<br><br>

### **Aprobación de Pull Request**

![image](https://github.com/user-attachments/assets/d57db6fa-8417-446d-91d1-a63cfb5bed69)

### **Deploy a Producción**

![image](https://github.com/user-attachments/assets/67dd81ec-5857-46ed-a11e-eb73bbdbeece)

### Cypress:
También se garantiza la ejecución de pruebas E2E con Cypress para el componente Web:

#### Edición de un Producto
![image](https://github.com/user-attachments/assets/83539b41-2125-49f5-bde4-45953ece6060)

#### Listar clientes de un vendedor
![image](https://github.com/user-attachments/assets/a2864e61-a4bd-4988-b32e-0c051ed90392)

#### Asociar clientes a un vendedor
![image](https://github.com/user-attachments/assets/caf7b0c3-3b53-4411-a04b-d6fe84e7e5be)

### Espresso:
También se garantiza la ejecución de pruebas E2E con Expresso para el componente mobile en la creación de una orden:
![image](https://github.com/user-attachments/assets/c44ac89b-b320-4266-821b-daf291495f09)


## **Peer review**

Tal como se mencionó en la semana anterior toda funcionalidad antes de ser integrada a la rama principal cuenta con un pull request, una revisión y aprobación por mínimo uno de los miembros del equipo, además la aprobación es necesaria para la ejecución de uno de los Github Actions.<br><br>
![Captura de pantalla 2025-04-03 a la(s) 9 30 33 p  m](https://github.com/user-attachments/assets/07c3884e-d650-43aa-ac08-6f14cd775d5f)
<br><br>


## Evidencias de Avance Semanal - [Link](https://uniandes-my.sharepoint.com/:x:/g/personal/c_paradac_uniandes_edu_co/Ee4W1CGzOSRFgJy15tSNgjsBvs47BSmpa-LSIdphyC0mfw?e=zsLxaj) <br>

- **Burndown Chart**
Para el Sprint 2, estimamos ejecutar en total **32 story points**. Finalizando esta semana logramos ejecutar los primeros **13 story points**. Tal objetivo fue desarrollado a cabalidad tal y como se observa en la siguiente imagen:<br><br>

<img width="905" alt="Captura de pantalla 2025-04-12 a la(s) 10 57 11 a  m" src="https://github.com/user-attachments/assets/2b851cf8-129b-4e0c-bd64-c41d07837a15" />

<br><br>


- **Velocity Time Chart**
Tal y como se mencionó previamente esta semana se tenia contemplado desarrollar **13 story points** lo cual se llevo con éxito. Esto se puede observar en la siguiente imagen:<br><br>

<img width="946" alt="Captura de pantalla 2025-04-12 a la(s) 10 58 35 a  m" src="https://github.com/user-attachments/assets/4f073bff-054c-488d-b261-f3943fd56510" />

- **Business Value Chart**<br><br>
En esta semana 1 del Sprint 2, el valor de negocio estimado a entregar era aproximadamente de **10,77** para lograr un total acumulado **38,77**. Como se ha mencionado anteriormente, al lograr la ejecución de los puntos de historia estimados, dicho valor de negocio entregado se logró al finalizar esta semana: <br><br>

<img width="992" alt="Captura de pantalla 2025-04-12 a la(s) 11 00 21 a  m" src="https://github.com/user-attachments/assets/af0ecaf5-19fd-4459-b532-3e36bfc689dc" />


---

## Tablero del Proyecto

* [Tablero Sprint 2](https://github.com/users/cczapatat/projects/3/views/11)
* [Plan de Trabajo](https://github.com/users/cczapatat/projects/3/views/7)<br>