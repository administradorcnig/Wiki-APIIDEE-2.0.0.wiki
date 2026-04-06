El fichero **/facade/assets/css/fonts.css** contendrá la definición de estilos de la fuente aplicada en el plugin y usados en su [template](../wiki/templates-miplugin.html), mediante la especificación [CSS3](https://www.w3schools.com/css/).

Ejemplo:
```css
@font-face {
  font-family: 'miplugin';
  src:  url('../fonts/miplugin.eot?dmhqn9');
  src:  url('../fonts/miplugin.eot?dmhqn9#iefix') format('embedded-opentype'),
    url('../fonts/miplugin.ttf?dmhqn9') format('truetype'),
    url('../fonts/miplugin.woff?dmhqn9') format('woff'),
    url('../fonts/miplugin.svg?dmhqn9#miplugin') format('svg');
  font-weight: normal;
  font-style: normal;
  font-display: block;
}

[class^="m-miplugin-icons-"], [class*=" m-miplugin-icons-"] {
  /* use !important to prevent issues with browser extensions that change fonts */
  font-family: 'miplugin' !important;
  speak: never;
  font-style: normal;
  font-weight: normal;
  font-variant: normal;
  text-transform: none;
  line-height: 1;

  /* Better Font Rendering =========== */
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.m-miplugin-icons-query-support:before {
  font-family: 'miplugin' !important;
  content: "\e800";
}

```

Nota: los ficheros de fuente deben estar creados en la carpeta fonts.