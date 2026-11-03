<p align="center">
  <img src="https://componentes.idee.es/estaticos/imagenes/logos/API_IDEE/API_2/API_2.svg" height="152" />
</p>
<h1 align="center"><strong>API IDEE</strong> <small>🔌 IDEE.plugin.VectorsManagement</small></h1>

# Descripción

Plugin que permite el dibujo y edición de geometrías sobre un mapa, el cálculo de perfiles topográficos y áreas de influencia, así como su descarga.

| Herramienta abierta | Herramienta cerrada |
|:----:|:----:|
| ![Vectorsmanagement abierto](<img width="292" height="541" alt="verctormanaguement_abierto" src="https://github.com/user-attachments/assets/81f02322-bfd0-46e0-a8e4-0106201a6510" />) | ![Vectorsmanagement cerrado](<img width="537" height="541" alt="verctormanaguement_cerrado" src="https://github.com/user-attachments/assets/813173ed-5f1d-404e-9434-813ff5302b86" />) |

# Dependencias

Para que el plugin funcione correctamente es necesario importar las siguientes dependencias en el documento HTML:

Para uso de implementación OpenLayers:
- **vectorsmanagement.ol.min.js**
- **vectorsmanagement.ol.min.css**

Para uso de implementación Cesium:
- **vectorsmanagement.cesium.min.js**
- **vectorsmanagement.cesium.min.css**

```html
<link href="https://componentes.idee.es/api-idee/plugins/vectorsmanagement/vectorsmanagement.ol.min.css" rel="stylesheet" />
<script type="text/javascript" src="https://componentes.idee.es/api-idee/plugins/vectorsmanagement/vectorsmanagement.ol.min.js"></script>
```

# Uso del histórico de versiones

Existe un histórico de versiones de todos los plugins de API-IDEE en [api-idee-legacy](https://github.com/Desarrollos-IDEE/API-IDEE/tree/master/api-idee-legacy/plugins) para hacer uso de versiones anteriores.

Ejemplo:

```html
<link href="https://componentes.idee.es/api-idee/plugins/vectorsmanagement/vectorsmanagement-1.0.0.ol.min.css" rel="stylesheet" />
<script type="text/javascript" src="https://componentes.idee.es/api-idee/plugins/vectorsmanagement/vectorsmanagement-1.0.0.ol.min.js"></script>
```

# Parámetros

El constructor se inicializa con un objeto JSON con los siguientes atributos:

- **position**: Ubicación del plugin sobre el mapa.
  - `left` (LEFT): a la izquierda.
  - `right` (RIGHT): a la derecha.
- **collapsed**: Indica si el plugin aparece colapsado inicialmente (`true`/`false`). Por defecto: `true`.
- **order**: Determina la prioridad visual dentro del contenedor. Un valor más alto desplaza el botón hacia el final del flujo.
- **selection**: Indica si se incluye la herramienta de selección de elementos (`true`/`false`). Por defecto: `true`.
- **addlayer**: Indica si se incluye la herramienta de creación de capas vectoriales (`true`/`false`). Por defecto: `true`.
- **analysis**: Indica si se incluye la herramienta de análisis (cálculo de perfil topográfico y área de influencia). Por defecto: `true`. Requiere que la herramienta de selección esté habilitada (`selection: true`).
- **creation**: Indica si se incluye la herramienta de dibujo (`true`/`false`). Por defecto: `true`.
- **download**: Indica si se incluye la herramienta de descarga de elementos y capas vectoriales (`true`/`false`). Por defecto: `true`.
- **edition**: Indica si se incluye la herramienta de edición de elementos (`true`/`false`). Por defecto: `true`. Para utilizar las operaciones de desplazamiento, rotación y escalado sobre entidades seleccionadas, debe estar habilitada también la herramienta de selección (`selection: true`).
- **help**: Indica si se incluye la herramienta de ayuda (`true`/`false`). Por defecto: `true`.
- **style**: Indica si se incluye la herramienta de edición de estilos (`true`/`false`). Por defecto: `true`.
- **snapping**: Configura el ajuste geométrico. Admite `true`, `false` u objeto de configuración. Por defecto: `true`.
  - `true`: activa el ajuste con las opciones predeterminadas.
  - `false`: desactiva el ajuste.
  - Si se pasa un objeto, sus propiedades se combinan con estos valores predeterminados:

    | Propiedad | Valor por defecto | Descripción |
    |---|:---:|---|
    | `vertex` | `true` | Ajuste a vértices. |
    | `edge` | `true` | Ajuste a segmentos. |
    | `intersection` | `false` | Ajuste a intersecciones. |
    | `pixelTolerance` | `10` | Tolerancia del ajuste, en píxeles. |
    | `allLayers` | `false` | Permite ajustar con elementos de todas las capas. |
    | `guides` | `false` | Muestra guías visuales de ajuste en las herramientas compatibles. |

    Ejemplo:

    ```javascript
    snapping: {
      intersection: true,
      allLayers: true,
      pixelTolerance: 15
    }
    ```
- **turf**: Indica si se incluye la herramienta de análisis espacial basada en Turf.js (`true`/`false`). Por defecto: `true`.

Además, el constructor JavaScript admite el parámetro **tooltip**, que permite personalizar el texto de ayuda del botón del plugin. Si no se indica, se utiliza el texto traducido del plugin. Este parámetro no forma parte de los parámetros posicionales de API-REST.

# Personalización (Tokens)

Este plugin es compatible con el sistema global de Tokens de diseño. Utiliza principalmente el token `primary` para los bordes de selección y `neutral` para los fondos. Para más información sobre cómo cambiar estos colores, consulta la sección de [Tokens de diseño](2.9.-Tokens-de-diseño).

# API-REST

```javascript
URL_API?vectorsmanagement=position*!collapsed*!order*!selection*!addlayer*!analysis*!creation*!download*!edition*!help*!style*!snapping*!turf
```

El orden de los parámetros es el indicado. Para `snapping` se puede indicar `true`, `false` o un objeto de configuración JSON.

Ejemplo:

```javascript
https://api-ideedes.grupotecopy.es/api-idee/?vectorsmanagement=left*!false*!1*!true*!true*!true*!true*!true*!true*!true*!true*!true*!true
```

# Ejemplo de uso

```javascript
const map = IDEE.map({
  container: 'map'
});

const mp = new IDEE.plugin.VectorsManagement({
  position: 'right',
  collapsed: true,
  order: 1,
  selection: true,
  addlayer: true,
  creation: true,
  edition: true,
  style: true,
  analysis: true,
  download: true,
  help: true,
  snapping: true,
  turf: true
});

map.addPlugin(mp);
```

### Ejemplos de uso API-REST en base64

Para la codificación en base64 del objeto con los parámetros del plugin podemos hacer uso de la utilidad `IDEE.utils.encodeBase64`.

Ejemplo:

```javascript
IDEE.utils.encodeBase64(obj_params);
```

```javascript
{
  "position": "right",
  "collapsed": true,
  "order": 1,
  "selection": true,
  "addlayer": true,
  "creation": true,
  "edition": true,
  "style": true,
  "analysis": true,
  "download": true,
  "help": true,
  "snapping": true,
  "turf": true
}
```

```text
https://api-ideedes.grupotecopy.es/api-idee/?vectorsmanagement=base64=eyJwb3NpdGlvbiI6InJpZ2h0IiwiY29sbGFwc2VkIjp0cnVlLCJvcmRlciI6MSwic2VsZWN0aW9uIjp0cnVlLCJhZGRsYXllciI6dHJ1ZSwiYW5hbHlzaXMiOnRydWUsImNyZWF0aW9uIjp0cnVlLCJkb3dubG9hZCI6dHJ1ZSwiZWRpdGlvbiI6dHJ1ZSwiaGVscCI6dHJ1ZSwic3R5bGUiOnRydWUsInNuYXBwaW5nIjp0cnVlLCJ0dXJmIjp0cnVlfQ==
```

Para crear etiquetas durante la digitalización de elementos vectoriales, se tiene que usar la herramienta de creación con la funcionalidad de texto activada. El campo se tiene que rellenar con el nombre de la propiedad y el valor con el formato `{{}}`, por ejemplo:

![Ejemplo](./src/facade/assets/images/image.png)

# 👨‍💻 Desarrollo

Para el stack de desarrollo de este componente se ha utilizado:

- Node.js Version: 14.16
- NPM Version: 6.14.11
- Entorno Windows.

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

Ejecutar el comando correspondiente a la implementación que se vaya a desarrollar:

```bash
npm run start:ol
```

```bash
npm run start:cesium
```

## 📂 Estructura del código / *Code scaffolding*

```text
/
├── src/                  # Código fuente
├── task/                 # EndPoints
├── test/                 # Testing
├── webpack-config/       # Webpack configs
└── ...
```

## 📌 Metodologías y pautas de desarrollo / *Methodologies and Guidelines*

Metodologías y herramientas usadas en el proyecto para garantizar el Quality Assurance Code (QAC):

- ESLint
  - [NPM ESLint](https://www.npmjs.com/package/eslint)
  - [NPM ESLint | Airbnb](https://www.npmjs.com/package/eslint-config-airbnb)

## ⛽️ Revisión e instalación de dependencias / *Review and Update Dependencies*

Para la revisión y actualización de las dependencias de los paquetes npm es necesario instalar de manera global el paquete/módulo `npm-check-updates`.

```bash
# Install and Run
npm i -g npm-check-updates
ncu
```

## Tabla de compatibilidad de versiones

[Consulta el api resourcePlugin](https://componentes.idee.es/api-idee/api/actions/resourcesPlugins?name=vectorsmanagement)
