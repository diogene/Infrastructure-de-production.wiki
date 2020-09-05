Welcome to the Infrastructure-de-production wiki!



lancer la machine docker
```bash
docker run -t --rm -p 8080:8080 -v C:/Users/dioge/OneDrive/Documents/personnel/cours/spring-framework-petclinic/target/petclinic.war:/usr/local/tomcat/webapps/petclinic.war:ro tomcat:8.5-jre8-slim
```