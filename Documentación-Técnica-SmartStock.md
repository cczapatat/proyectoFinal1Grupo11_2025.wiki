## 0. Instalación

### Recursos necesarios
* **Cuenta de GCP**
* * Cluster de Kubernetes -> Para despliegue de componentes.
* * Maquina de EC2 -> Para desplegar Redis
* * Una instancia de Cloud SQL con Postgres 14. -> Desplegar la BD Postgres 14.
* * Pub/Sub -> Desplegar Tópicos para comandos y eventos.
* * Artifact Registry -> Para desplegar las diferentes versiones de los componentes contenerizados.
* * Cloud Storage -> Para Almacenar Archivos de masivos, Subir videos.
* * Redes/VPN

* **Cuenta de Firebase**
* * Realtime Database -> Para publicar alertas.

### Instalación.

#### Componentes backends

`pip install --upgrade --no-cache-dir pip==23.2.1`<br>
`pip install --no-cache-dir -r requirements.txt`<br>
`flask --app . run --host=0.0.0.0 --port={PORT}`<br>

#### Componente Web

##### Producción

`npm ci --quiet --no-optional --no-fund --no-audit --unsafe-perm=true --max-old-space-size=2048`<br>
`npx --max-old-space-size=2048 --max-workers=2 ng build --configuration production --no-progress --verbose --build-optimizer=false`<br>
`node server.js`

#### Local

`npm install`<br>
`ng serve --configuration development`

### Generación de Imagenes Docker.

`sh build-images.sh`

### Deploy en Kubernetes

`cd deployment`<br>
`sh run_k8s.sh`<br>

---

## 1. Introducción
**SmartStock** es una solución móvil integral diseñada para potenciar la gestión comercial de equipos de ventas en terreno y permite a los clientes gestionar sus pedidos y consultar productos. La aplicación centraliza las siguientes operaciones clave:  

### Funcionalidades Principales  

#### 1. **Gestión de Clientes**  
- 📝 Registro de nuevos clientes (datos completos: nombre, tipo, dirección, contacto).  
- 📍 Registro de visitas.  

#### 2. **Órdenes de Compra**  
- 🛒 Creación rápida de pedidos vinculados a clientes.  
- 📊 Selección de productos con visualización de precios (unitarios/promocionales).  
- 💳 Configuración flexible de métodos de pago.  

#### 3. **Registro Multimedia**  
- 🎥 Carga de videos para recomendaciones personalizadas de las tiendas.  

#### 4. **Gestión de Inventario**  
- 📦 Consulta en tiempo real de stock por bodega.  
- 🔢 Detalles de productos: códigos, descripciones, precios y disponibilidad.  


#### 5. **Autogestión de Compras**  
- 🛒 Creación rápida de pedidos por parte de un cliente.  
- 📊 Selección de productos con visualización de precios (unitarios/promocionales).   

**Audiencia**: Vendedores, Compradores, supervisores y personal autorizado.




## 2. Vision de arquitectura
[Objetivos y restricciones](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/wiki/Objetivos-y-restricciones)

### Modelo de contexto
![DiagramaContextoEntrega2](https://github.com/user-attachments/assets/7b5fd147-6f25-4e7a-9678-a105a6fa9689)
### Modelo de dominio
![Modelo de Dominio](https://github.com/user-attachments/assets/44936b62-6c36-46b0-86de-a37d8875f10b)
### Diagrama de componentes
![Modelo De Componentes](https://github.com/user-attachments/assets/36fc14b5-7421-4ef2-96d9-67ffcb418bfc)
### Diagrama de despliegue
![DespliegueSmartStock](https://github.com/user-attachments/assets/fbd1a2ed-928d-443b-a4d5-0c6bfaa11d0e)


## 3. Modelos de arquitectura, Patrones Detallados

### Diagramas del Diseño Detallado de Arquitectura
#### Modelo De Componentes Detallado 
![Modelo De Componentes Detallado](https://github.com/user-attachments/assets/e2dd128d-7558-47e7-93fd-2d29c5885f31)
<br>
[enlace](https://uniandes-my.sharepoint.com/:i:/g/personal/c_zapatat_uniandes_edu_co/EafIL0T3MbxKvAsat7SMX-cBDEFfAuN3pzeoTjvYbzKzhg?e=TyqNCc)

#### Modelo De Despliegue Detallado
![Modelo De Despliegue Detallado](https://github.com/user-attachments/assets/874e472f-e512-47f8-871b-bec9ae606f78)
<br>
[enlace](https://uniandes-my.sharepoint.com/:i:/g/personal/c_zapatat_uniandes_edu_co/ES6hEpRQCVVNsL3Sb6Whi08B1--xIUaXtDTi1-YNborh0Q?e=ZGjdl2)

#### Modelo de Información Detallado
![Modelo de Información Detallado](https://github.com/user-attachments/assets/d39b6bfe-60c1-4ae7-a26d-723e8ee4321f)
<br>
[enlace](https://uniandes-my.sharepoint.com/:i:/g/personal/c_zapatat_uniandes_edu_co/EaoJ_8ifM9hHmugXKWpEOkgBecEF4kA-w_qTH7l03IhRHA?e=3kWAvE)


## 4. Documento de arquitectura

Respecto al documento de arquitectura, este contiene información sobre las principales decisiones de diseño de arquitectura.  [PDF](https://uniandes-my.sharepoint.com/:b:/g/personal/c_zapatat_uniandes_edu_co/EeEKO3ndzuVOjT7yJAsM9wIBXkUN0B87Q1wZfQ4GpvDG3Q?e=ouR94R)

## 5. Estrategia de Pruebas

Respecto a la estrategia de pruebas que se utilizo durante la ejecución de todo el proyecto, se adjunta el siguiente documento que presenta a detalla las principales tareas y estrategias usadas.
[Documento](https://uniandes-my.sharepoint.com/:b:/g/personal/c_zapatat_uniandes_edu_co/EVfmxt5MRvpChru4XCtU1TIBCGAO7fwB3A_KKf1WGz_zDA?e=qdXTuy)


## 6. Despliegue en Kubernetes

Como proceso de despliegue en Kubernes generamos una nueva carpeta de deployment el cual contiene los archivos guías para el correcto despliegue.<br>

- [deployment](https://github.com/cczapatat/proyectoFinal1Grupo11_2025/tree/main/deployment)<br>

## 7. Frameworks y Ambientes

### Framework para pruebas

#### WEB Cypress
![image](https://github.com/user-attachments/assets/413cdd35-4a08-431a-9fcb-f6742cf34cbf)

Cypress es una herramienta de prueba front-end de próxima generación creada para la web moderna. Se abordan los puntos clave que enfrentan los desarrolladores y los ingenieros de control de calidad al probar aplicaciones modernas.

Los creadores de la herramienta hacen posible:

* Configurar pruebas
* Escribir pruebas
* Ejecutar pruebas
* Pruebas de depuración
Cypress se compara con mayor frecuencia con el selenio; sin embargo, Cypress es fundamental y arquitectónicamente diferente. Cypress no está sujeto a las mismas restricciones que Selenium.

Esto permite escribir pruebas más rápidas , más fáciles y más confiables .

#### MOBILE Espresso
<img src="https://github.com/user-attachments/assets/82319bb5-beaf-47e7-aa40-ae4b6d399aa9" alt="Description" width="200">

Las pruebas de Espresso exponen claramente las expectativas, las interacciones y las afirmaciones sin la distracción del contenido estándar, la infraestructura personalizada o los complicados detalles de implementación que se interponen en el camino.

Las pruebas de Espresso se ejecutan con una rapidez óptima. Te permiten dejar atrás esperas, sincronizaciones, tiempos inactivos y sondeos, mientras manipulan y afirman en la IU cuándo están en reposo.

#### PERFORMANCE Jmeter
<img src="https://github.com/user-attachments/assets/e3b4c554-b793-410b-851a-c0e350a000a1" alt="Description" width="200">

La aplicación Apache JMeter™ es un software de código abierto, una aplicación Java 100% pura diseñada para probar el comportamiento funcional de carga y medir el rendimiento. Originalmente fue diseñado para probar aplicaciones web, pero desde entonces se ha expandido a otras funciones de prueba.
Apache JMeter se puede utilizar para probar el rendimiento tanto en recursos estáticos como dinámicos, aplicaciones web dinámicas.
Se puede utilizar para simular una carga pesada en un servidor, grupo de servidores, red u objeto para probar su resistencia o analizar el rendimiento general bajo diferentes tipos de carga.
Las características de Apache JMeter incluyen:

* Capacidad para cargar y probar el rendimiento de muchas aplicaciones/servidores/tipos de protocolos diferentes:
* Web: HTTP, HTTPS (Java, NodeJS, PHP, ASP.NET,…)
* Servicios web SOAP/REST
* ftp
* Base de datos vía JDBC
* LDAP
* Middleware orientado a mensajes (MOM) a través de JMS
* Correo: SMTP(S), POP3(S) e IMAP(S)
* Comandos nativos o scripts de shell
* tcp
* Objetos Java

#### Funcionalidad y Performance: Postman
![image](https://github.com/user-attachments/assets/f141e92c-67a7-4b6e-93cd-de75de588272)

¿Qué es la herramienta Postman?
Postman es una plataforma de API integral diseñada para simplificar el proceso de creación, prueba y administración de API. Agiliza cada paso del ciclo de vida de la API, lo que facilita a los desarrolladores la creación de mejores API más rápido.
Postman es ampliamente utilizado por más de 5 millones de desarrolladores cada mes, ofreciendo una gama de funciones que se adaptan a varios aspectos del desarrollo de API.

Características clave de Postman
* Postman admite una amplia gama de métodos de solicitud HTTP, incluidos GET, POST, PUT, DELETE y PATCH. Esta versatilidad permite a los desarrolladores interactuar de forma exhaustiva con las API
* Los desarrolladores pueden manejar varios formatos de cuerpo de solicitud, como datos de formulario, datos codificados en URL, datos sin procesar y datos binarios. Esta flexibilidad se adapta a los diversos requisitos de las diferentes API 2 . 
* Autenticación simplificada: Postman simplifica la autenticación al proporcionar compatibilidad con varios métodos, como claves API, OAuth y Basic Auth. Esto agiliza el proceso de proteger las interacciones de la API 2 
* Pruebas de API organizadas Postman permite a los desarrolladores categorizar y administrar las solicitudes de API de manera eficiente mediante colecciones. Esta estructura organizada facilita el intercambio y la colaboración sin problemas dentro de los equipos de desarrollo. Además, Postman permite la automatización de las pruebas mediante el uso de JavaScript 2 . 
* Documentación eficiente: Postman se destaca en la generación de documentación de API directamente a partir de solicitudes y colecciones. Esta función proporciona un enfoque simplificado y centralizado para documentar las API, lo que beneficia tanto a los equipos de desarrollo internos como a las partes interesadas externas 2 .

### Framework para el componente web, alineado con test 
#### Angular
<img src="https://github.com/user-attachments/assets/4036cb6e-eaad-41c3-a879-0ff30b77dffc" alt="Description" width="100">

Para el proyecto final se realizará la implementación de la aplicación Web tipo SPA (Single Page Application) haciendo uso de Angular, ya que es un framework de desarrollo web que está bien estructurado, permite la creación de interfaces de usuario interactivas y escalables, cuenta con bastante soporte y que es una herramienta con la que el equipo se encuentra cómodo de trabajar, debido a los conocimientos adquiridos en las materias cursadas con anterioridad.


***
#### Cypress

Por otra parte, como framework de pruebas para la interfaz de usuario (GUI) se hara uso de Cypress, el cual dadas sus características permitirá realizar la creación diferentes pruebas, como lo son las pruebas de extremo a extremo (E2E), en donde el objetivo será validar flujos parciales o completos dentro de la aplicación.

### Framework para el componente móvil, alineado con tests
#### Kotlin
Para el proyecto final se realizara la plataforma Movil como una aplicacion Nativa en Android escrita en lenguaje `Kotlin`, esto nos permitira hacer mejor uso de las caracteristicas del dispositivo.
<br>
<img src="https://github.com/user-attachments/assets/ad0cdb87-2de1-407b-9537-57195d0b3142" alt="Description" width="200">

Si bien no es un framework como tal haremos, se hara uso de los paquetes de `AndroidJetPack` y `AndroidX`, las cuales son librerias que permiten  construir las aplicaciones de forma rapida, siguiendo los estandares que se utilizan en el mercado.

Tambie,se utilizara `Android Material Design`, que corresponde a la guia de diseño visual y componentes graficos oficial de Android.

Para el Framework de Pruebas, estaremos haciendo uso de `Espresso`, el cual nos permire hacer pruebas E2E y pruebas Unitarias ya que esta basado en el Framework de Automatizacion de Pruebas `JUnit` con el cual podres hacer tanto pruebas unitarias de las componentes movil, como pruebas de Navegacion.

### Framework el componente Web backend
#### Flask
<img src="https://github.com/user-attachments/assets/055bafb2-db36-4772-b3fd-1446b113d91d" alt="Description" width="100">

Flask es  Framework escrito en Python y concebido para facilitar el desarrollo de Aplicaciones Web bajo el patrón MVC.

Con Flask se tienen las herramientas necesarias para crear una aplicación web funcional la cual permite agregar nuevas funcionalidad de forma rapida medianta un conjunto muy grande extensiones (plugins) que se pueden instalar con Flask que le van dotando de funcionalidad la aplicación construida.
Por qué usar Flask
Flask es un Framework: Para desarrollar una App básica o que se quiera desarrollar de una forma ágil y rápida Flask puede ser muy conveniente, para determinadas aplicaciones no se necesitan muchas extensiones y es suficiente.
Incluye un servidor web de desarrollo: No se necesita una infraestructura con un servidor web para probar las aplicaciones sino de una manera sencilla se puede correr un servidor web para ir viendo los resultados que se van obteniendo.
Tiene un depurador y soporte integrado para pruebas unitarias: Si tenemos algún error en el código que se está construyendo se puede depurar ese error y se puede ver los valores de las variables. Además está la posibilidad de integrar pruebas unitarias.
Es compatible con Python3.
Es compatible con wsgi: Wsig es un protocolo que utiliza los servidores web para servir las páginas web escritas en Python.

### Ambiente cloud para backend, herramientas para test
El backend del proyecto se desarrollará en Google Cloud Platform que ofrece un conjunto de servicios modulares en la nube tales como computo, almacenamiento de datos, análisis de datos, aprendizaje automático, entre otros, junto con un conjunto de herramientas de gestión.
<br>
![image](https://github.com/user-attachments/assets/cffbc9bc-4f3d-46e1-893c-36ef83fac6a4)


Los principales servicios que se van a utilizar para el desarrollo del backend son los siguientes:

- **Computo:**
1. Compute Engine: Infraestructura como servicio para ejecutar máquinas virtuales Microsoft Windows y Linux.
1. Google Kubernetes Engine: entorno administrado para implementar aplicaciones con contenedores.
1. Cloud Run: plataforma de procesamiento administrada que permite ejecutar contenedores.
1. Cloud Functions: permite ejecutar código en respuesta a eventos sin tener que aprovisionar o administrar servidores.
- **Redes:**
1. VPC: nube privada virtual para gestionar la red de recursos de la nube definida por software.
1. Cloud Load Balancing: servicio gestionado y definido por software para equilibrar la carga del tráfico.
- **Almacenamiento y bases de datos:**
1. Cloud SQL: Servicio de base de datos relacional totalmente gestionado.
- **Asincronia:**
1. Pub/Sub: servicio de mensajería asíncrono y escalable que desacopla los servicios que producen mensajes de los servicios que los procesan.

### Ambientes de Desarrollo

#### Visual Studio Code

Visual Studio Code (también llamado VS Code) es un editor de código fuente desarrollado por Microsoft para Windows, Linux, macOS y Web. Incluye soporte para la depuración, control integrado de Git, resaltado de sintaxis, finalización inteligente de código, fragmentos y refactorización de código. También es personalizable, por lo que los usuarios pueden cambiar el tema del editor, los atajos de teclado y las preferencias. Es gratuito y de código abierto, aunque la descarga oficial está bajo software privativo e incluye características personalizadas por Microsoft.

#### Android Studio

Android Studio es el entorno de desarrollo integrado oficial para la plataforma Android. Fue anunciado el 16 de mayo de 2013 en la conferencia Google I/O, y reemplazó a Eclipse como el IDE oficial para el desarrollo de aplicaciones para Android. La primera versión estable fue publicada en diciembre de 2014.

Está basado en el software IntelliJ IDEA de JetBrains y ha sido publicado de forma gratuita a través de la Licencia Apache 2.0. Está disponible para las plataformas GNU/Linux, macOS, Microsoft Windows y Chrome OS. Ha sido diseñado específicamente para el desarrollo de Android.

Desde el 7 de mayo de 2019, Kotlin es el lenguaje preferido de Google para el desarrollo de aplicaciones de Android. Aun así, Android Studio admite otros lenguajes de programación, como Java y C ++.


#### Google SDK de Cloud Shell

Crea y administra recursos y servicios de Google Cloud directamente en la línea de comandos o mediante secuencias de comandos con la Google Cloud CLI. Gracias a una amplia compatibilidad con la plataforma y cobertura de servicio, podrás realizar tareas comunes en la plataforma con mayor rapidez y controlar tus recursos en la nube a gran escala.

Algunas Caracteristicas:
* Organiza los recursos de Google Cloud de forma detallada y a gran escala
* Emuladores locales para acelerar el desarrollo de software
* Instaladores multiplataforma o ejecutarse en Cloud Shell basado en la Web
* Implementa aplicaciones en App Engine o Cloud Functions
* Texto de ayuda incorporado y documentación web integral

#### Firebase

Sobre Firebase implementamos Firebase Realtime Database con el objetivo de publicar alarmas en tiempo real, donde el backend publica un nuevo evento y el dispositivo lo captura y lo evidencia.

<img width="473" alt="image" src="https://github.com/user-attachments/assets/c50da802-a58f-4f8a-a3bb-70fbb0fadaa7" />

