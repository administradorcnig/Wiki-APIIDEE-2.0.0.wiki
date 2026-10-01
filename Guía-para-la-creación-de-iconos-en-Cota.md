**Cota** es el sistema de diseño que define los componentes y elementos de interfaz utilizados para la creación de visualizadores dentro de la API-IDEE. Su objetivo es homogeneizar el desarrollo tanto a nivel técnico como de accesibilidad, siguiendo estándares y buenas prácticas.

Dentro de Cota existe una librería de iconos normalizados que garantiza la coherencia visual y funcional en todos los desarrollos, [Repositorio de iconos Cota](https://github.com/Desarrollos-IDEE/icons_cota).

**Requisitos para la creación de iconos**
A la hora de incluir iconos en la librería de iconos del sistema de diseño Cota es imprescindible tener en cuenta los siguientes puntos:

- Los iconos deben de estar contenidos en un área de 24px x 24px.
- Esta área debe de estar vacía, no contener ningún fondo de color y el icono centrado.
- Debe de haber un espacio de seguridad dentro de este contenedor de 2px como mínimo con los márgenes.

![alt text](https://componentes.idee.es/estaticos/imagenes/wiki/medidas.png)

- El grosor del icono debe de ser, por norma general entorno a 1,4 px.
- Los iconos son a línea, no va rellenos a no ser que sea explícitamente necesario.

![alt text](https://componentes.idee.es/estaticos/imagenes/wiki/relleno.png)

- Los iconos finales tienen que estar formados por un polígono cerrado sin borde, solo relleno y nunca los _.svg_ finales deben de contener líneas de vectores.

![alt text](https://componentes.idee.es/estaticos/imagenes/wiki/poligono.png)

- El código del archivo _.svg_ debe de estar lo más limpio posible, con la etiqueta `<svg>` directamente, sin detalles.
```
<svg width="24" height="24" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">
  <path d="M12.0027 2.9987c-4.9607 0-8.9985 4.0374-8.9985 8.9985 0 4.9612 4.0378 8.9985 8.9985 8.9985 4.9614 
0 8.9985-4.0373 8.9985-8.9985 0-4.961-4.037-8.9985-8.9985-8.9985Zm0 1.469c4.169 0 7.5295 3.361 7.5295 7.5295 
0 4.1684-3.3606 7.537-7.5295 7.537-4.168 0-7.5371-3.3686-7.5371-7.537 0-4.1685 3.3691-7.5294 7.537-7.5294Z"/>
</svg>
```
- A modo de referencia y consulta, el sistema de diseño Cota tiene el siguiente [Repositorio de iconos de Cota](https://github.com/Desarrollos-IDEE/icons_cota/) donde se pueden ver una gran cantidad de iconos normalizados y su código.

**Cada icono se debe de entregar con las siguientes versiones.** 

Hay 4 versiones de cada icono para que puedan ser usados en cada estado:
 - **currentColor**: ![#000000](https://img.shields.io/badge/-000000?style=flat&logoColor=white) Color heredado del css ( `fill="currentColor"`) - Icono principal
  - **White**: ![#ffffff](https://img.shields.io/badge/-ffffff?style=flat&logoColor=black) Blanco #ffffff - Para fondos oscuros
  - **Disabled**: ![#ced4da](https://img.shields.io/badge/-ced4da?style=flat&logoColor=black) Gris 40 #ced4da - Estados deshabilitados o inactivos
  - **Default**: ![#495057](https://img.shields.io/badge/-495057?style=flat&logoColor=white) Gris 70 #495057 - Estados disponibles o neutros