# Conexiones a base de datos
En los properties de api-idee (api-idee-parent/src/main/filters) se encuentran tres propiedades relativas a la securización del servicio:
-  database.whitelist. Lista de dominios permitidos separados por ;
-  database.blacklist. Lista de dominios no permitidos separados por ;
-  database.list. Tipo de lista que se va a usar. Los valores posibles son white y black.

Esto se tendrá que modificar dentro del .war generado tras la compilación.

Por otro lado, en el archivo [config-databases.properties](https://github.com/Desarrollos-IDEE/API-IDEE/blob/develop/api-idee-database/src/main/resources/properties/config-databases.properties) se tienen que configurar otras propiedades como el nombre de la base de datos, contraseña, etc. 
```
datasource.names=nomenclator
datasource.hosts=*******
datasource.ports=5432
datasource.bds=*******
datasource.usernames=*******
datasource.passwords=*******

#Comunes
datasource.driverClassName=org.postgresql.Driver
datasource.hibernate.dialect=org.hibernate.spatial.dialect.postgis.PostgisDialect
datasource.maxPoolSize=3
```

### Creación del token
Para la creación del token se tienen que usar los atributos "host", "port", "name" (nombre de la base de datos), "password" y "user" con su valor correspondiente separados por &. Esto se tiene que encriptar en base64, por ejemplo utilizando btoa en javascript:
``` Javascript
bbddCodificada = btoa("host=localhost&port=8080&name=bdName&user=admin&password=admin")
```

Una vez codificados los parámetros de conexión a la base de datos, su utilización sería de la siguiente manera, por ejemplo, para la petición de sql y siendo {tabla} el nombre de la tabla a utilizar:
```
https://componentes.idee.es/api-idee/api/database/{bbddCodificada}/{tabla}/sql?token=true&......
```


# Configuración de la conexión (smtp), envío de emails.
El servicio de correo se puede configurar en los properties según el entorno de despliegue (api-idee-parent/src/main/filters). 

Las propiedades configurables son las siguientes:
-  **smtp.host**: host de la pasarela que usa el servicio de correo.
-  **smtp.port**: puerto de la pasarela que usa el servicio de correo.
-  **smtp.user**: usuario de la pasarela si requiere autenticación con usuario y contraseña.
-  **smtp.password**: contraseña de la pasarela si requiere autenticación con usuario y contraseña.
-  **smtp.remitente**: dirección de correo que aparecerá en el email como remitente.