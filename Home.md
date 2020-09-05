Welcome to the Infrastructure-de-production wiki!



lancer la machine docker
```bash
docker run -t --rm -p 8080:8080 -v //E:/programs/apache-tomcat-8.5.57/webapps/petclinic.war:/usr/local/tomcat/webapps/petclinic.war:ro tomcat:8.5-jre8-slim
```