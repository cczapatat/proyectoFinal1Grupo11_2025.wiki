# Sprint 3 - Avance Inicial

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

![image](https://github.com/user-attachments/assets/895667d4-34fc-493f-9948-1217bd74546c)

## **Sprint Backlog y asignación por integrante**

**Tablero**: [Enlace](https://github.com/users/cczapatat/projects/3/views/13)<br><br>

## **Commits / pullrequest**

- - [Commits](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/commits/main/) sobre Main; Estos son mediante Pull Request o son commits asociados a la configuración de los workflows de Github Actions, de igual forma se pueden explorar los commits de otras ramas.
- - [Pull Requests](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/pulls?q=)<br><br>

## **Flujo de trabajo y estrategia de versionamiento**

Nuestro **flujo de trabajo** consiste en ramas feature/** y fix/** según las HU, no hay commits directos sobre la rama main a menos que sean para configuración de ambientes como los workflows actions, posterior a la finalización del desarrollo se genera un pull request desde la rama feature|fix/** a main el cual es revisado y aprobado mínimo por otro miembro del equipo.

### Ramas creadas durante la semana
![image](https://github.com/user-attachments/assets/f3e2827d-0aa2-40be-b38f-96e25af15fc2)

Para la **estrategia de versionamiento** decidimos usar Trunk Base (mayor información [enlace](https://www.atlassian.com/es/continuous-delivery/continuous-integration/trunk-based-development)), dado que nos ayuda a agilizar y promover la entrega continua, manteniendo código limpio y disponible para ser desplegado en todo momento.<br><br>

### Historial gráfico sobre Main
![image](https://github.com/user-attachments/assets/8d6c944f-4893-44b9-8645-a19101438071)

## **Ejecución de pruebas**
Para esta primer semana del Sprint 3 de ejecución se garantizan pruebas unitarias sobre los componente trabajados en el Sprint usando Github Actions.<br>
En el siguiente enlace se pueden detallar ejecuciones a lo largo de la semana. [Enlace](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/actions/workflows/push_feature_fix_branch.yml)<br><br>
Y en la siguiente imagen se pueden observar la ejecución de pruebas unitarias exitosas de los diferentes componentes involucrados en las HU para el Sprint 3:

### Flujo General
![image](https://github.com/user-attachments/assets/2c06a2aa-2f6b-43a6-bc7d-d1a7ee4615ff)

### Componente de Document Manager
<img width="1062" alt="image" src="https://github.com/user-attachments/assets/54236abd-569c-454a-a84e-96d5585f782c" />

### Componente de Stores
![image](https://github.com/user-attachments/assets/71f007f6-7011-44e9-8240-645057cc9429)

### Componente de Products
![image](https://github.com/user-attachments/assets/6472db1b-b132-4984-83e0-d1ba15937c5e)

### Componente de Product Worker
<img width="1023" alt="image" src="https://github.com/user-attachments/assets/e607a642-d139-4188-96a7-a6fdeca612f5" />

### Componente de Massive
![image](https://github.com/user-attachments/assets/efea6342-1329-489e-ac95-4d1cbf3640da)

### Componente de Seller
![image](https://github.com/user-attachments/assets/bd8908c5-5d4f-4bf5-85e4-669a5af4ad76)

### Componente de Client
![image](https://github.com/user-attachments/assets/e95dd819-9489-4d65-bba2-a39dfd3c7e66)

### Componente de User Session Manager
![image](https://github.com/user-attachments/assets/817a9f5a-9992-476f-b3e0-802b0c894ccd)

### Componente de Stocks Api
![image](https://github.com/user-attachments/assets/c515cb5a-f29e-4d0b-aa64-1d294c15163e)

### Componente de Order
![image](https://github.com/user-attachments/assets/213e1e74-7be1-4e80-9d90-4f5cd0c7d4bd)

### Componente de Route
![image](https://github.com/user-attachments/assets/06299fd4-f0da-48ab-9015-d29887c744ba)

### Componente de Video Api
![image](https://github.com/user-attachments/assets/75d52552-9a37-4472-98c8-02b854b86e0e)

### Componente de Video Recommendation
![image](https://github.com/user-attachments/assets/bc8d1e7d-46e3-4913-a6eb-882e49008a3e)

### Componente de Visit
![image](https://github.com/user-attachments/assets/bc7e66e3-626a-4572-bc34-7442292e661d)

### Componente WEB
![image](https://github.com/user-attachments/assets/6bdfe50c-c7d7-4673-81bd-5cb6ed990223)

### Componente de Manufacture Api
![image](https://github.com/user-attachments/assets/16a9ae90-c9cc-48fe-912a-1db118e0b1f6)

### Componente de Manufacture Worker
![image](https://github.com/user-attachments/assets/91a76bfc-7bf3-4510-afe0-6dd7d77a10a9)

<br><br>

### **Aprobación de Pull Request**

<img width="1029" alt="image" src="https://github.com/user-attachments/assets/1bb0e964-49ed-45da-a574-f6f5701b37bc" />

### **Deploy a Producción**

<img width="1031" alt="image" src="https://github.com/user-attachments/assets/2bcf8b2b-839d-40e8-a222-38134e758479" />

### Cypress:
También se garantiza la ejecución de pruebas E2E con Cypress para el componente Web:

![Captura de pantalla 2025-05-03 a la(s) 7 26 22 a  m](https://github.com/user-attachments/assets/99b300cf-1c69-48aa-a94e-78b105371b94)

### Espresso:
También se garantiza la ejecución de pruebas E2E con Expresso para el componente mobile en listar los clientes de un vendedor:
![TestListarClientesVendedorMobile](https://github.com/user-attachments/assets/03540c45-ba30-4858-992c-f2c312edc9e3)

También se garantiza la ejecución de pruebas E2E con Expresso para el componente mobile en crear recomendación de productos por video de tienda:
![CreaRecomendacionTest](https://github.com/user-attachments/assets/0c440e1f-0ad3-4adf-baa3-ad8c33e0347b)




## **Peer review**

Tal como se mencionó en la semana anterior toda funcionalidad antes de ser integrada a la rama principal cuenta con un pull request, una revisión y aprobación por mínimo uno de los miembros del equipo, además la aprobación es necesaria para la ejecución de uno de los Github Actions.<br><br>

![image](https://github.com/user-attachments/assets/d6e6a4fd-923f-4ef9-83c1-cb1a638257e1)


## Evidencias de Avance Semanal - [Link](https://uniandes-my.sharepoint.com/:x:/g/personal/c_paradac_uniandes_edu_co/EV1YdeBJqhZBogEApjb9dS8BNprLbb2scbQIK6WcelUMTg?e=2yaOmS) <br>

- **Burndown Chart**
Para el Sprint 3, estimamos ejecutar en total **41 story points**. Finalizando esta semana logramos ejecutar los primeros **16 story points**. Tal objetivo fue desarrollado a cabalidad tal y como se observa en la siguiente imagen:<br><br>

![image](https://github.com/user-attachments/assets/9620daaa-1b7c-4be1-8594-77399a19e6fb)

<br><br>

- **Velocity Time Chart**
Tal y como se mencionó previamente esta semana se tenia contemplado desarrollar **16 story points** lo cual se llevo con éxito. Esto se puede observar en la siguiente imagen:<br><br>

![image](https://github.com/user-attachments/assets/75c08e3b-23e6-4d86-bce4-090bdf558d3d)

- **Business Value Chart**<br><br>
En esta semana 1 del Sprint 3, el valor de negocio estimado a entregar era aproximadamente de **16,32** para lograr un total acumulado **74,48**. Como se ha mencionado anteriormente, al lograr la ejecución de los puntos de historia estimados, dicho valor de negocio entregado se logró al finalizar esta semana: <br><br>

![image](https://github.com/user-attachments/assets/cd0ad9c1-47ab-4088-a373-6d2d02a18fca)

---

## Tablero del Proyecto

* [Tablero Sprint 3](https://github.com/users/cczapatat/projects/3/views/13)
* [Plan de Trabajo](https://github.com/users/cczapatat/projects/3/views/7)