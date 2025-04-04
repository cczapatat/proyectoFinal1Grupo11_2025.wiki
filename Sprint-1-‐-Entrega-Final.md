# Sprint 1 - Entrega Final

---

## Configuración del ambiente de trabajo DevOps

- **Parametrización de integración continua / despliegue continuo:<br>**

Se establecen dos flujos de trabajo, el primero enfoca en la validación de pruebas unitarias y cobertura de código por cada componente; el segundo se enfoca en integrar el código de una rama _feature_ o _fix_ que cuenta con una **pull request** abierto sobre la rama principal (**main**) posterior a una revisión y aprobación de un compañero diferente a quien creo el **pull request**<br><br>

- - [push_feature_fix_branch](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/blob/main/.github/workflows/push_feature_fix_branch.yml)
1. Este workflow se dispara cuando se realiza un push en las ramas cuyo nombre tienen son de la forma `feature/HU**` `o fix/HU**`. De esta forma garantizamos que el proceso ejecutado de CI relacionados a validación de testing y coverage sean ejecutados solo en ramas feature o fix. 

2. Dentro de este workflow se ha establecidio condiciones para determinar si debemos proceder con la validacion segun el mensaje de confirmación o eventos especificos tales como _workflow_call_, _workflow_dispatch_ o _pull_request_review_. 

3. Tambien dentro del workflow hay una parametrizacion del servicio PostgreSQL con variables de entorno y un health check para asegurar que la base de datos esta lista antes de ser ejecutados los test 

4. Finalmente, dentro del workflow se hace validacion de coverage en testing haciendo uso del archivo `coverage.py `con un threadshold de 90%, con el fin de garantizar que el codigo desarrollado siempre cuente con un alto nivel de cobertura en pruebas unitarias. <br><br>


- - [merge_on_main_after_approved_pr](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/blob/main/.github/workflows/merge_on_main_after_approved_pr.yml)

1. El workflow configurado dentro de este archivo es disparado cuando un pull request es creado o editado. Asegurando que sea ejecutada la ejecucion de integración continua a partir de la validacion de pruebas unitarias y cobertura de codigo. 

2. Dentro del flujo de trabajo, hay un paso de validación que verifica si el pull request ha sido aprobado. Esta validación activa la ejecución de pruebas unitarias y la evaluación de la cobertura de código. Si ambas pruebas son exitosas, el código se fusiona con la rama main. De este modo, garantizamos que todo el código incorporado a main sea compatible con el existente, asegurando la calidad en términos de pruebas unitarias y cobertura.<br><br>

## **Sprint Backlog y asignación por integrante**

Tablero: [Enlace](https://github.com/users/cczapatat/projects/3/views/10)<br><br>

## **Commits / pullrequest**

- - [Commits](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/commits/main/) sobre Main; Estos son mediantes Pull Request o son commits asociados a la configuración de los workflows de Github Actions, de igual forma se pueden explorar los commits de otras ramas.
- - [Pull Requests](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/pulls?q=)<br><br>

## **Flujo de trabajo y estrategia de versionamiento**

Nuestro **flujo de trabajo** consiste en ramas feature/** y fix/** según las HU, no hay commits directos sobre la rama main a menos que sean para configuración de ambientes como los workflows actions, posterior a la finalización del desarrollo se genera un pull request desde la rama feature|fix/** a main el cual es revisado y aprobado mínimo por otro miembro del equipo.

Para la **estrategia de versionamiento** decidimos usar Trunk Base (mayor información [enlace](https://www.atlassian.com/es/continuous-delivery/continuous-integration/trunk-based-development)), dado que nos ayuda a agilizar y promover la entrega continua, manteniendo código limpio y disponible para ser desplegado en todo momento.<br><br>

## **Ejecución de pruebas**

Como primer avance de ejecución se garantizan pruebas unitarias sobre los componente trabajados en el Sprint usando Github Actions.<br>
En el siguiente enlace se pueden detallar ejecuciones a lo largo de la semana. [Enlace](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/actions/workflows/push_feature_fix_branch.yml)<br><br>
Y en la siguiente imagen se pueden observar la ejecución de pruebas unitarias exitosas de los diferentes componentes involucrados en las HU para el Sprint 1
![image](https://github.com/user-attachments/assets/2c78811e-139b-41b5-80b7-41002c61bb81)<br>
![image](https://github.com/user-attachments/assets/565da5f1-5fa1-455d-aeb8-f3682fab7ad2)<br>
![image](https://github.com/user-attachments/assets/60e2959a-4088-4ea1-9f07-6f1c3860c0ac)<br><br><br>

## **Peer review**

Como se menciona anteriormente y se logra observar en la siguiente imagen, toda funcionalidad antes de ser integrada a la rama principal cuenta con un pull request, una revisión y aprobación por mínimo uno de los miembros del equipo, además la aprobación es necesaria para la ejecución de uno de los Github Actions.<br><br>
![image](https://github.com/user-attachments/assets/e9e62c04-f5c2-4c3d-946b-98ec86da1d23)<br><br>


## Evidencias de avance semanal - [Link](https://uniandes-my.sharepoint.com/:x:/g/personal/c_paradac_uniandes_edu_co/ESlabsOe4aBCmtQFjhPWWHcBbeeieqOKemmWC6zXvU-E1A?e=YG7gfv)<br>

- **Burndown Chart**
Como esta semana comenzamos el Sprint 1, para este sprint estimamos ejecutar **34 story points** incluyendo los 9 puntos de historia estimados que nos llevará hacer el alistamiento del ambiente. 

Finalizando esta semana logramos ejecutar los **17 story points** estimados tal y como se observa en la siguiente imagen:<br><br>

<img width="1200" alt="Captura de pantalla 2025-03-29 a la(s) 10 14 54 a  m" src="https://github.com/user-attachments/assets/39ab2601-2dcf-4140-ad9c-0b3269d86615" /><br><br>


- **Velocity Time Chart**
Tal y como se mencionó previamente esta semana se tenia contemplado terminar **17 story points**. Al término de la semana se logró tal objetivo tal y como se observa en la siguiente imagen:<br><br>
<img width="1200" alt="Captura de pantalla 2025-03-29 a la(s) 10 27 49 a  m" src="https://github.com/user-attachments/assets/c0a37f36-f1d8-40bc-b7f9-9e2128e420c9" /><br><br>


- **Business Value Chart**<br><br>
Como esta semana comenzamos el desarrollo del proyecto, el valor de negocio estimado a entregar era aproximadamente de **7,14* ya que parte del tiempo dedicado en la semana fue invertido en el alistamiento del ambiente. Como se ha mencionado anteriormente, al lograr la ejecución de los puntos de historia estimados, dicho valor de negocio entregado se logró al finalizar la semana: <br><br>

<img width="1200" alt="Captura de pantalla 2025-03-29 a la(s) 10 37 07 a  m" src="https://github.com/user-attachments/assets/370ac577-53ba-4624-ac68-01a7aabd0a45" />
 

---
<br><br>
## Tablero del Proyecto

* [Tablero Sprint 1](https://github.com/users/cczapatat/projects/3/views/10)
* [Plan de Trabajo](https://github.com/users/cczapatat/projects/3/views/7)<br>