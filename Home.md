This application is a web application that allows the access and the manipulation of the services registered to AIoTES, and specifically the services of the [Query component](https://git.activageproject.eu/Data_Analytics/DL-Query_execution) that is part of the Data Lake. It is a portal that was created using [Liferay 6.1.1-ce-ga2](https://www.liferay.com/), Java 7 and Tomcat 7. The back-end of the application is implemented in Java. For the user interface the application uses [JSF](https://en.wikipedia.org/wiki/JavaServer_Faces) + [Primefaces](https://www.primefaces.org/) + JavaScript.

The application communicates through HTTP calls with the storing mechanism that is part of the Query component. That means that before deploying this application you have to ensure that the Query component is up and running. In case the Query component is running on a different machine you have to modify the [MainController](https://git.activageproject.eu/Deployment/IM-Service_manager/src/master/docroot/WEB-INF/src/org/activage/comtrollers/MainViewController.java) class (the static ***URL*** parameter).


**How to deploy it**
* Use an operating system with Java 7
* Download and install the following Liferay Portal version: liferay-portal-tomcat-6.1
* Download Liferay SDK and the provided source code. Import the project and create the corresponding WAR file
* Copy the created WAR file in the deploy folder of Liferay Portal and initialise the Tomcat

**Docker image use**

You can use this application by running the corresponding docker image available on the [Activage Docker Registry](https://docker-registry-activage.satrd.es/). You can run it using the provided docker-compose file. The application will be available at the following URL: [http://localhost:8080/web/activage/service-manager](http://localhost:8080/web/activage/service-manager). 

**How to use it**

For instructions of how to use it, please check the Poliformat platform and the corresponding course