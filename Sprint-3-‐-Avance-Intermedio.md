# Sprint 3 - Avance Intermedio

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

![image](https://github.com/user-attachments/assets/8923a5d6-3bd9-4f14-a119-f628d4ad06a3)

## **Sprint Backlog y asignación por integrante**

**Tablero**: [Enlace](https://github.com/users/cczapatat/projects/3/views/13)<br><br>

## **Commits / pullrequest**

- - [Commits](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/commits/main/) sobre Main; Estos son mediante Pull Request o son commits asociados a la configuración de los workflows de Github Actions, de igual forma se pueden explorar los commits de otras ramas.
- - [Pull Requests](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/pulls?q=)<br><br>

## **Flujo de trabajo y estrategia de versionamiento**

Nuestro **flujo de trabajo** consiste en ramas feature/** y fix/** según las HU, no hay commits directos sobre la rama main a menos que sean para configuración de ambientes como los workflows actions, posterior a la finalización del desarrollo se genera un pull request desde la rama feature|fix/** a main el cual es revisado y aprobado mínimo por otro miembro del equipo.

### Ramas creadas durante la semana
![image](https://github.com/user-attachments/assets/fa0c2c14-dcf7-4dc5-8775-c9abe7443c5f)

Para la **estrategia de versionamiento** decidimos usar Trunk Base (mayor información [enlace](https://www.atlassian.com/es/continuous-delivery/continuous-integration/trunk-based-development)), dado que nos ayuda a agilizar y promover la entrega continua, manteniendo código limpio y disponible para ser desplegado en todo momento.<br><br>

### Historial gráfico sobre Main
![image](https://github.com/user-attachments/assets/18a14ae5-d8c3-4790-b45d-5d68d433aa55)

## **Ejecución de pruebas**
Para esta primer semana del Sprint 3 de ejecución se garantizan pruebas unitarias sobre los componente trabajados en el Sprint usando Github Actions.<br>
En el siguiente enlace se pueden detallar ejecuciones a lo largo de la semana. [Enlace](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/actions/workflows/push_feature_fix_branch.yml)<br><br>
Y en la siguiente imagen se pueden observar la ejecución de pruebas unitarias exitosas de los diferentes componentes involucrados en las HU para el Sprint 3:

### Flujo General
![image](https://github.com/user-attachments/assets/c3842e6a-7639-4259-82d2-a004e9077990)

### Componente de Document Manager
![image](https://github.com/user-attachments/assets/071b2d08-6a4b-4d78-8d4e-87ba56032e5f)

### Componente de Stores
![image](https://github.com/user-attachments/assets/18139460-ea33-42f8-82aa-7637a044eabb)

### Componente de Products
![image](https://github.com/user-attachments/assets/fe452439-f8b6-4bd3-856f-596c79641f99)

### Componente de Product Worker
![image](https://github.com/user-attachments/assets/15661da8-49b0-4b3b-a978-944537400519)

### Componente de Massive
![image](https://github.com/user-attachments/assets/54e0389b-c187-4630-92b6-c8e0633f2359)

### Componente de Seller
![image](https://github.com/user-attachments/assets/3977291b-f09d-4789-97fe-c3422863fb37)

### Componente de Client
![image](https://github.com/user-attachments/assets/19ec057d-dbb8-4003-8ba7-620bd650b4db)

### Componente de User Session Manager
![image](https://github.com/user-attachments/assets/09b4a7d6-61e5-4438-930e-3497678df7c5)

### Componente de Stocks Api
![image](https://github.com/user-attachments/assets/b729a3fc-b877-4ac7-9eef-6c0cfc4cf38b)

### Componente de Order
![image](https://github.com/user-attachments/assets/efc0a96c-68ee-41d2-8255-f05e423a8bc3)

### Componente de Route
![image](https://github.com/user-attachments/assets/470d9c3b-78c8-4790-8bfe-d8e784ac3d4c)

### Componente de Video Api
![image](https://github.com/user-attachments/assets/dea6c7df-f741-4f68-8036-98c3da6b99ba)

### Componente de Video Recommendation
![image](https://github.com/user-attachments/assets/0137ad62-a0ba-42cd-916d-568e2670d729)

### Componente de Visit
![image](https://github.com/user-attachments/assets/a046ad25-47cd-4f04-a0a8-17ec1be5bb1e)

### Componente WEB
![image](https://github.com/user-attachments/assets/e5ee317c-b135-4e71-989f-8cf294521013)

### Componente de Manufacture Api
![image](https://github.com/user-attachments/assets/de7594a7-1d8c-4f98-904b-dcab2d5ac81a)

### Componente de Manufacture Worker
![image](https://github.com/user-attachments/assets/a3a6f998-bae6-47e8-9810-afe33674101e)

<br><br>

### **Aprobación de Pull Request**
![image](https://github.com/user-attachments/assets/2c9dd811-226d-451b-a876-c733c76ee75a)

### **Deploy a Producción**
![image](https://github.com/user-attachments/assets/eb9b7715-e004-450c-a0c1-9e83f191833e)

### Cypress:
También se garantiza la ejecución de pruebas E2E con Cypress para el componente Web:

#### Lista productos de un Fabricante
![image](https://github.com/user-attachments/assets/286757a3-ff14-4cfc-bc06-b77c6861d42b)

#### Modificar múltiples productos
![image](https://github.com/user-attachments/assets/25c82fcd-8716-482e-8d95-b97ef0c1799f)

### Espresso:
También se garantiza la ejecución de pruebas E2E con Expresso.

#### Crear recomendación de productos por video de tienda:
![CreaRecomendacionTest](https://github.com/user-attachments/assets/0c440e1f-0ad3-4adf-baa3-ad8c33e0347b)

#### Consulta de rutas de visita por fecha
![image](https://github.com/user-attachments/assets/68c6f21a-b650-4f94-9ac8-fdd3cb8cc8ae)

#### Consulta de disponibilidad de producto
![SearchProductStock](https://github.com/user-attachments/assets/73b8ca56-9f43-4a14-8f1d-c5b57067597d)


## **Peer review**

Tal como se mencionó en la semana anterior toda funcionalidad antes de ser integrada a la rama principal cuenta con un pull request, una revisión y aprobación por mínimo uno de los miembros del equipo, además la aprobación es necesaria para la ejecución de uno de los Github Actions.<br><br>

![image](https://github.com/user-attachments/assets/b0d39f53-1b89-44d9-920e-a80794eec4e1)


## Evidencias de Avance Semanal - [Link](https://uniandes-my.sharepoint.com/:x:/g/personal/c_paradac_uniandes_edu_co/EeJQ1kXSE6FDgQ0KxFCpX9ABzkqn6Xs9szs8TToP_FqICg?e=lYZlQ3) <br>

- **Burndown Chart**
Para el Sprint 3, estimamos ejecutar en total **41 story points**. Finalizando esta semana logramos ejecutar los segundos **11 story points**. Tal objetivo fue desarrollado a cabalidad tal y como se observa en la siguiente imagen:<br><br>

![image](https://github.com/user-attachments/assets/1f8884b7-27ae-436b-85e7-709594b5b390)

<br><br>

- **Velocity Time Chart**
Tal y como se mencionó previamente esta semana se tenia contemplado desarrollar **11 story points** lo cual se llevo con éxito. Esto se puede observar en la siguiente imagen:<br><br>

![image](https://github.com/user-attachments/assets/328dea58-a2ea-4d3c-837c-ba811bacd5b8)

- **Business Value Chart**<br><br>
En esta semana 2 del Sprint 3, el valor de negocio estimado a entregar era aproximadamente de **11,23** para lograr un total acumulado **85,71**. Como se ha mencionado anteriormente, al lograr la ejecución de los puntos de historia estimados, dicho valor de negocio entregado se logró al finalizar esta semana: <br><br>

![image](https://github.com/user-attachments/assets/c690b3b4-1d54-4107-a6fc-01bd9364a07c)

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
