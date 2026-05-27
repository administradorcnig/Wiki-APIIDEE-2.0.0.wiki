
<p align="center">
  <img src="https://componentes.idee.es/estaticos/imagenes/logos/API_IDEE/API_2/API_2.svg" height="152" />
</p>
<h1 align="center"><strong>API IDEE</strong> <small>🔌 IDEE.plugin.ShareMap</small></h1>

# Descripción

Plugin que permite copiar la url del mapa actual visualizado. Exporta la información de todas las capas cargadas en el mapa.

|  Herramienta abierta  |Herramienta cerrada|
|:----:|:----:|
|![Sharemap abierto](images/sharemap-abierto.png)|![Sharemap cerrado](images/sharemap-cerrado.png)|

# Dependencias

Para que el plugin funcione correctamente es necesario importar las siguientes dependencias en el documento html:
Para uso de implementación OpenLayers:
- **sharemap.ol.min.js**
- **sharemap.ol.min.css**

Para uso de implementación Cesium:
- **sharemap.cesium.min.js**
- **sharemap.cesium.min.css**


```html
 <link href="https://componentes.idee.es/api-idee/plugins/sharemap/sharemap.ol.min.css" rel="stylesheet" />
 <script type="text/javascript" src="https://componentes.idee.es/api-idee/plugins/sharemap/sharemap.ol.min.js"></script>
```

# Uso del histórico de versiones

Existe un histórico de versiones de todos los plugins de API-IDEE en [api-idee-legacy](https://github.com/Desarrollos-IDEE/API-IDEE/tree/master/api-idee-legacy/plugins) para hacer uso de versiones anteriores.
Ejemplo:
```html
 <link href="https://componentes.idee.es/api-idee/plugins/sharemap/sharemap-1.0.0.ol.min.css" rel="stylesheet" />
 <script type="text/javascript" src="https://componentes.idee.es/api-idee/plugins/sharemap/sharemap-1.0.0.ol.min.js"></script>
```

# Parámetros

El constructor se inicializa con un JSON con los siguientes atributos:

- **position**: Indica la posición donde se mostrará el plugin.
  - 'left' (LEFT) - A la izquierda.
  - 'right' (RIGHT) - A la derecha.
- **order**: Determina la prioridad visual dentro del contenedor. Un valor más alto desplaza el botón hacia el final del flujo.
- **tooltip**: Texto que se muestra al dejar el ratón encima del plugin. Por defecto: Vistas predefinidas.
- **baseUrl**: Url sobre la que está montada la instancia. Por defecto: https://componentes.idee.es/api-idee/
- **urlAPI**: URL API o URL Visor (API verdadero o predeterminado, visor falso). Por defecto: false.
- **minimize**: Genera URL minificada. (por defecto: false).
- **title**: Título para la cabecera de la ventana (por defecto: 'Compartir Mapa').
- **text**: Texto del segundo título. (por defecto: 'HTML embebido').
- **shareLayer**: Define si se comparten todas las capas o ninguna, valor de tipo _Boolean_. Para que tenga efecto filterLayers, shareLayer debe estar como false o no definido. Por defecto: false.
- **btn**: Título para el botón Aceptar (por defecto: 'OK').
- **copyBtn**: Título para el botón copiar (por defecto: 'Copiar').
- **copyBtnHtml**: Título para el segundo botón. (por defecto: 'Copiar').
- **overwriteStyles**: Parámetro para sobreescribir los estilos. Si su valor es *true*, se aplicarán los estilos del parámetro *styles*. Si su valor es *false*, se aplicarán los estilos por defecto. Valor por defecto del parámetro: false. Colores por defecto:
  - primaryColor: '#71a7d3'
  - secondaryColor: '#ffffff'


# Personalización (Tokens):

Este plugin es compatible con el sistema global de Tokens de diseño. Utiliza principalmente el token primary para los bordes de selección y neutral para los fondos. Para más información sobre cómo cambiar estos colores, consulta la sección de [Tokens de diseño](2.9.-Tokens-de-diseño).

# API-REST

```javascript
URL_API?sharemap=position*order*tooltip*baseUrl*urlAPI*minimize*title*text*shareLayer*btn*copyBtn*copyBtnHtml*tooltipCopy*overwriteStyles
```

<table>
  <tr>
    <th>Parámetros</th>
    <th>Opciones/Descripción</th>
    <th>Disponibilidad</th>
  </tr>
  <tr>
    <td>position</td>
    <td>RIGHT/LEFT</td>
    <td>Base64 ✔️ | Separador ✔️</td>
  </tr>
  <tr>
    <td>order</td>
    <td>Número entero positivo</td>
    <td>Base64 ✔️  | Separador ✔️ </td>
  </tr>
  <tr>
    <td>tooltip</td>
    <td>Texto para el mensaje cuando se copia la cadena</td>
    <td>Base64 ✔️ | Separador ✔️ </td>
  </tr>
  <tr>
    <td>baseUrl</td>
    <td>URL instancia de api-idee</td>
    <td>Base64 ✔️ | Separador ✔️ </td>
  </tr>
  <tr>
    <td>minimize</td>
    <td>true/false</td>
    <td>Base64 ✔️ | Separador ✔️ </td>
  </tr>
  <tr>
    <td>title</td>
    <td>Título para la cabecera de la ventana</td>
    <td>Base64 ✔️ | Separador ✔️ </td>
  </tr>
  <tr>
    <td>btn</td>
    <td>Título para el botón Aceptar</td>
    <td>Base64 ✔️ | Separador ✔️ </td>
  </tr>
  <tr>
    <td>copyBtn</td>
    <td>Título para el botón copiar</td>
    <td>Base64 ✔️ | Separador ✔️ </td>
  </tr>
  <tr>
    <td>overwriteStyles</td>
    <td>true/false</td>
    <td>Base64 ✔️ | Separador ❌</td>
  </tr>
  <tr>
    <td>styles</td>
    <td>Estilos para color primario y secundario</td>
    <td>Base64 ✔️ | Separador ❌</td>
  </tr>
  <tr>
    <td>text</td>
    <td>Texto del segundo título</td>
    <td>Base64 ✔️ | Separador ✔️ </td>
  </tr>
  <tr>
    <td>copyBtnHtml</td>
    <td>Título para el segundo botón</td>
    <td>Base64 ✔️ | Separador ✔️ </td>
  </tr>
  <tr>
    <td>urlAPI</td>
    <td>true/false</td>
    <td>Base64 ✔️ | Separador ✔️ </td>
  </tr>
  <tr>
    <td>shareLayer</td>
    <td>true/false</td>
    <td>Base64 ✔️ | Separador ✔️ </td>
  </tr>
</table>

### Ejemplos de uso API-REST
```
https://api-ideedes.grupotecopy.es/api-idee/?sharemap=right*1*Compartir%20Mapa*https://componentes.idee.es/api-idee/*false*true*Compartir%20mapa%20title*Compartir%20mapa%20text*true*OK*copyBtn*copyBtnHtml*Copiado%20al%20portapapeles*false
```

```
https://api-ideedes.grupotecopy.es/api-idee/?sharemap=left*0*Enlace%20del%20Mapa*https://componentes.idee.es/api-idee/*true*false*Enviar%20Configuraci%C3%B3n*C%C3%B3digo%20Iframe*false*Cerrar*Copiar%20Enlace*Copiar%20HTML*%C2%A1Listo!*true
```

### Ejemplos de uso API-REST en base64

Para la codificación en base64 del objeto con los parámetros del plugin podemos hacer uso de la utilidad IDEE.utils.encodeBase64.
Ejemplo:
```javascript
IDEE.utils.encodeBase64(obj_params);
```

#### Ejemplo compartiendo todas las capas
Ejemplo de constructor del plugin:

```javascript
{
  position: "left",
  order: 0,
  tooltip: "Enlace del Mapa",
  baseUrl: "https://componentes.idee.es/api-idee/",
  urlAPI: true,
  minimize: false,
  title: "Enviar Configuración",
  text: "Código Iframe",
  shareLayer: false,
  btn: "Cerrar",
  copyBtn: "Copiar Enlace",
  copyBtnHtml: "Copiar HTML",
  tooltipCopy: "¡Listo!",
  overwriteStyles: true
}
```
```
https://api-ideedes.grupotecopy.es/api-idee/?sharemap=base64=eyJwb3NpdGlvbiI6ImxlZnQiLCJvcmRlciI6MCwidG9vbHRpcCI6IkVubGFjZSBkZWwgTWFwYSIsImJhc2VVcmwiOiJodHRwczovL2NvbXBvbmVudGVzLmlkZWUuZXMvYXBpLWlkZWUvIiwidXJsQVBJIjp0cnVlLCJtaW5pbWl6ZSI6ZmFsc2UsInRpdGxlIjoiRW52aWFyIENvbmZpZ3VyYWNpw7NuIiwidGV4dCI6IkPDb2RpZ28gSWZyYW1lIiwic2hhcmVMYXllciI6ZmFsc2UsImJ0biI6IkNlcnJhciIsImNvcHlCdG4iOiJDb3BpYXIgRW5sYWNlIiwiY29weUJ0bkh0bWwiOiJDb3BpYXIgSFRNTCIsInRvb2x0aXBDb3B5IjoiIUxpc3RvISIsIm92ZXJ3cml0ZVN0eWxlcyI6dHJ1ZX0=
```

# Ejemplo de uso

```javascript
const map = IDEE.map({
  container: 'map'
});

const mp = new ShareMap({
  baseUrl: 'https://componentes.idee.es/api-idee/',
  position: 'right',
  order: 0,
  tooltip: 'Compartir Mapa,
  minimize: true,
  title: 'Compartir mapa',
  text: 'Compartir mapa',
  btn: 'OK',
  copyBtn: 'Copiar',
  text: 'Compartir mapa',
  copyBtnHtml: 'Copiar',
  urlAPI: false,
  shareLayer: true,
  filterLayers: ['cosas1_poligono'],
  overwriteStyles: false,
  styles: {
    secondaryColor: '#272727',
  },
});

map.addPlugin(mp);
```

# 👨‍💻 Desarrollo

Para el stack de desarrollo de este componente se ha utilizado

* NodeJS Version: 14.16
* NPM Version: 6.14.11
* Entorno Windows.

## 📐 Configuración del stack de desarrollo / *Work setup*


### 🐑 Clonar el repositorio / *Cloning repository*

Para descargar el repositorio en otro equipo lo clonamos:

```bash
git clone [URL del repositorio]
```

### 1️⃣ Instalación de dependencias / *Install Dependencies*

```bash
npm i
```

### 2️⃣ Arranque del servidor de desarrollo / *Run Application*

```bash
npm start:ol
npm start:cesium
```

## 📂 Estructura del código / *Code scaffolding*

```any
/
├── src 📦                  # Código fuente
├── task 📁                 # EndPoints
├── test 📁                 # Testing
├── webpack-config 📁       # Webpack configs
└── ...
```
## 📌 Metodologías y pautas de desarrollo / *Methodologies and Guidelines*

Metodologías y herramientas usadas en el proyecto para garantizar el Quality Assurance Code (QAC)

* ESLint
  * [NPM ESLint](https://www.npmjs.com/package/eslint) \
  * [NPM ESLint | Airbnb](https://www.npmjs.com/package/eslint-config-airbnb)

## ⛽️ Revisión e instalación de dependencias / *Review and Update Dependencies*

Para la revisión y actualización de las dependencias de los paquetes npm es necesario instalar de manera global el paquete/ módulo "npm-check-updates".

```bash
# Install and Run
$npm i -g npm-check-updates
$ncu
```

## Tabla de compatibilidad de versiones   
[Consulta el api resourcePlugin](https://componentes.idee.es/api-idee/api/actions/resourcesPlugins?name=sharemap)