El fichero **/facade/assets/css/miplugin.css** contendrá los estilos necesarios para la interfaz del plugin, usados en su [template](../wiki/templates-miplugin.html), mediante la especificación [CSS3](https://www.w3schools.com/css/). A partir de la definición de la clase '_m-plugin_', que la herramienta genera automáticamente, se pueden añadir los estilos específicos de los elementos html. Esto podrá incluir también estilos para contenedores, paneles, y otros elementos que puedan existir, por ejemplo:  

```css
 .m-plugin-container {
   position: absolute;
   top: 0.5em;
   right: 0.5em;
   text-align: left;
   overflow-y: auto !important;
   width: 100%;
}

.m-plugin-container ul {
   padding-left: 0;
   list-style: none;
   margin: 0;
}
```

Mediante la regla [@media](https://www.w3schools.com/cssref/css3_pr_mediaquery.asp), los plugins pueden ofrecer una interfaz diferente según las características del dispositivo que se esté usando. Esto permite, por ejemplo, establecer un estilo específico para móviles, donde el tamaño de la pantalla puede presentar limitaciones respecto a las interfaces de escritorio debido a sus dimensiones reducidas.
```css
@media only screen and (max-width: 768px) {
    .m-areas > div.m-area > div.m-panel.m-plugin.opened > button.m-panel-btn {
      background-color: transparent !important;
      // ...
      // otros atributos css3
   }
```
En los plugins se establece como norma general un ancho máximo de 768px para diferenciar entre interfaz móvil y de escritorio.