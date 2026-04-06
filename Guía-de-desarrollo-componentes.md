# Guía de desarrollo de componentes  
Para desarrollar componentes en la API-IDEE:  
1. Crear una carpeta con el componente, esta carpeta se recomienda que esté en la raíz del proyecto.  
Este directorio tiene que contener un archivo pom.xml, que debe contener las dependencias necesarias para usar el componente y la sección del "parent", igual que tienen el resto de componentes. Con esta sección, nuestro componente puede heredar algunas propiedades del POM principal (artefacto padre).   

Por ejemplo, si se creara un nuevo componente llamado "api-idee-module", el archivo pom.xml quedaría de la siguiente forma:
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
   <modelVersion>4.0.0</modelVersion>
   <artifactId>api-idee-module</artifactId>
   <packaging>pom</packaging>
   <name>API IGN MODULE</name>
   <!-- SECCION DEL PARENT -->
   <parent>
     <groupId>es.ign.api</groupId>
      <artifactId>api-idee-parent</artifactId>
      <version>4.4.0</version>
      <relativePath>../api-idee-parent/pom.xml</relativePath>
   </parent>
   <!---->
</project>
```

Dependiendo del componente se tendrá que definir que dependencias y que proceso de "build" se necesita seguir. Por ejemplo, si se quiere cargar un componente de JavaScript quedaría de la siguiente forma:
```xml
   <build>
      <finalName>api-idee</finalName>
      <plugins>
         <plugin>
            <groupId>com.github.eirslett</groupId>
            <artifactId>frontend-maven-plugin</artifactId>
            <version>1.6</version>
            <configuration>
               <workingDirectory></workingDirectory>
            </configuration>
            <executions>
               <!-- INSTALL NODE AND NPM -->
               <execution>
                  <id>install node and npm</id>
                  <goals>
                     <goal>install-node-and-npm</goal>
                  </goals>
                  <phase>generate-resources</phase>
                  <configuration>
                     <nodeVersion>v12.18.4</nodeVersion>
                     <npmVersion>6.14.8</npmVersion>
                     <!--<nodeDownloadRoot>http://nodejs.org/dist/</nodeDownloadRoot>
                        <npmDownloadRoot>http://nodejs.org/dist/</npmDownloadRoot> -->
                  </configuration>
               </execution>
               <!-- RUNNING NPM -->
               <execution>
                  <id>run npm install</id>
                  <goals>
                     <goal>npm</goal>
                  </goals>
                  <phase>generate-resources</phase>
                  <configuration>
                     <arguments>install</arguments>
                  </configuration>
               </execution>
               <!-- RUNNING NPM BUILD -->
               <execution>
                  <id>run npm build</id>
                  <goals>
                     <goal>npm</goal>
                  </goals>
                  <phase>generate-resources</phase>
                  <configuration>
                     <arguments>run build</arguments>
                  </configuration>
               </execution>
            </executions>
         </plugin>
         <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-assembly-plugin</artifactId>
            <executions>
               <execution>
                  <id>packed build javascript</id>
                  <goals>
                     <goal>single</goal>
                  </goals>
                  <phase>package</phase>
                  <configuration>
                     <descriptors>
                        <descriptor>assembly/dist-resources.xml</descriptor>
                        <descriptor>assembly/doc-resources.xml</descriptor>
                        <descriptor>assembly/templates-resources.xml</descriptor>
                     </descriptors>
                  </configuration>
               </execution>
            </executions>
         </plugin>
      </plugins>
   </build>
``` 

Todo esto se realiza dentro de la etiqueta `<build>`, se usan los plugins necesarios para definir que versión de Node.js y de NPM se va a utilizar, genera el "build" con los archivos minificados, ... 

2. Se tiene que configurar el archivo pom.xml que se encuentra dentro de la carpeta api-idee-parent, añadiendo a la etiqueta modules un nuevo componente, por ejemplo "api-idee-module" que quedaría de la siguiente forma: 
```xml
   <modules>
      <module>../api-idee-js</module>
      <module>../api-idee-proxy</module>
      <module>../api-idee-database</module>
      <module>../api-idee-rest</module>
      <module>../api-idee-module</module>
   </modules>
```
