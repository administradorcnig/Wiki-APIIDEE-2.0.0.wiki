Si hemos seguido los pasos de https://github.com/Desarrollos-IDEE/API-IDEE/wiki/Tutorial-desarrollo-del-n%C3%BAcleo-de-API-IDEE---(Cliente), ya tendremos nuestro repositorio de API-IDEE en local. A partir de este punto, seguiremos los siguientes pasos para editar el código de un plugin ya creado. Usaremos como base para el ejemplo la extensión "modal":

1./ Vamos a la ruta del plugin:
```bash
    cd API-IDEE/api-idee-js/src/plugins/modal/
```

2. Instalamos las dependencias del plugin y arrancamos el servidor de desarrollo. Desde el navegador se puede acceder al desarrollo desde http://IP:Puerto/test/dev.html:
```bash
    npm i
    npm start 
```
3./ Dentro de la carpeta test, tenemos el archivo test.js, desde el cual se hace referencia al código mediante un "import" a api-idee-js\src\plugins\modal\src\facade\js\modal.js, archivo principal del plugin.

4./ Una vez terminado el desarrollo, validaremos el desarrollo con el comando:
```bash
    npm run check
```

5./ Para arreglar la mayoría de errores que se comenten durante el desarrollo, se puede ejecutar el siguiente comando:
```bash
    npm run fix
```

Este comando está relacionado con eslint. Si se tiene instalada la extensión en vscode (https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint), se pueden ir comprobando los errores según se va programando.

6./ El siguiente paso es compilar el plugin:
```bash
    npm run build
```

7./ Y por último, para comprobar que la compilación ha ido bien, se puede volver a levantar el servidor y esta vez acceder a http://IP:Puerto/test/prod.html
```bash
    npm start 
```

8./ Una vez comprobado que nuestro plugin se ha compilado bien, se puede proceder a realizar el _Pull Request_ al repositorio de API-IDEE