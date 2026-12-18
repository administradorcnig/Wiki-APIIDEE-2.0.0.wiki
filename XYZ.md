Las **capas XYZ** son servicios de información geográfica en forma de tesela. Cada tesela representa una combinación de tres parámetros. Las capas XYZ presentan la siguiente estructura:
```html
https://rts.larioja.org/mapa-base/rioja/{z}/{x}/{y}.png
```

En donde:
* {z} especifica el nivel de zoom.
* {x} el número de columna. 
* {y} el número de fila. 


En https://leaflet-extras.github.io/leaflet-providers/preview/ se pueden obtener distintos servicio XYZ.

Se pueden construir de varias maneras:

1.- Añadiéndolas en el constructor del mapa. Modo cadena:

```javascript
const mapa = IDEE.map({
  container: 'map',
  getfeatureinfo: 'plain',
  projection: 'EPSG:3857*m',
  layers: ["XYZ*AtlasDeCresques*https://www.ign.es/web/catalogo-cartoteca/resources/webmaps/data/cresques/{z}/{x}/{y}.jpg*true*true"],
  zoom: 7,
  center: [-491123.5838198825, 4868765.072772329],
});
```

2.- Con el método correspondiente (addXYZ/addLayers). Modo objeto:

```javascript
const xyz = new IDEE.layer.XYZ({
  url: 'https://tile.opentopomap.org/{z}/{x}/{y}.png',
  name: 'AtlasDeCresques',
  visibility: true,
});
mapa.addXYZ(xyz);
```

Donde:

* **url**: URL del servicio XYZ.
* **name**: Identificador de la capa.
* **legend**: Indica el nombre que queremos que aparezca en el árbol de contenidos, si lo hay.
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario.
* **maxExtent**: Restringe la visibilidad de la capa a una extensión.
* **visibility**: Indica si la capa estará por defecto visible o no.
* **displayInLayerSwitcher**: Indica si la capa se muestra en el selector de capas.
* **tileGridMaxZoom**: Zoom máximo de cuadrícula de mosaico. (Sobrescribe minZoom y maxZoom)
* **tileSize**: Tamaño de la tesela.
* **extract**: Indica si la capa es consultable. Por defecto falso. Tipo: `Boolean` o `String`. Consultar el apartado `Configuración del parámetro extract` para más información.
  * Las capas XYZ cuentan con métodos get y set para modificar el extract y con el método isExtractable().
```javascript
capa.extract = true; // activa consulta
capa.extract = false; // desactiva consulta
console.log(capa.extract); // muestra el estado de la propiedad
console.log(capa.isExtractable()); // true si la capa es consultable
```
* **attribution**: Atribución de la capa.
  * name. Nombre de la atribución
  * description. Descripción de la atribución.
  * url. URL de la atribución.
  * contentAttributions. Atribuciones por objetos geográficos, por defecto vacío. 
  * contentType. Tipo de url de “contentAttributions” (KML o GeoJSON).

* **options**: Parámetros opcionales para la capa.
  * opacity: Opacidad de capa, por defecto 1.
  * minZoom: Zoom mínimo aplicable a la capa.
  * maxZoom: Zoom máximo aplicable a la capa.
  * minScale: Escala mínima.
  * maxScale: Escala máxima.
  * crossOrigin: Atributo crossOrigin para las imágenes cargadas.
  > * No tiene efecto en Cesium.
* **vendorOptions**: Opciones para la biblioteca base (el código se envía directamente a la librería base para ejecutar la funcionalidad).  
 Ejemplo vendorOptions:
```javascript
new IDEE.layer.XYZ({}, {
  minZoom: 5,
  maxZoom: 10,
}, {
  source: new ol.source.XYZ({
    projection: 'EPSG:3857',
    url: 'https://tms-pnoa-ma.idee.es/1.0.0/pnoa-ma/{z}/{x}/{-y}.jpeg',
    tileSize: 256,
    crossOrigin: 'anonymus',
  }),
});
```

## Configuración del parámetro extract
Solo en capas **XYZ** admite la sintaxis avanzada descrita a continuación. 
Cuando el mapa tiene activo el control GetFeatureInfo y la capa XYZ es visible, al hacer clic se consulta el píxel según el valor de `extract` si está activo.

**Valores admitidos**
| Valor | Comportamiento |
|-------|----------------|
| `false` (por defecto) | La capa no es consultable. |
| `true` | Muestra **teselas** (Z/X/Y) y **colores** (RGBA + hexadecimal). No muestra elevación. |
| `''` (cadena vacía) | Equivalente a `true`: teselas y colores. |
| Cadena con opciones | Lista separada por comas, puntos y coma o espacios. Solo se muestran las opciones indicadas. |

**Opciones de la cadena** (se pueden combinar)
| Opción | Qué muestra |
|--------|-------------|
| `tiles` | Índice de tesela Z, X e Y en el punto clicado. |
| `colors` | Color del píxel: rojo, verde, azul, alfa y valor hexadecimal. |
| `elevation` | Elevación en metros, decodificada del RGB del píxel (formato Terrain RGB / MDT). Zoom mínimo de consulta por defecto: **15**. |
| `elevation:N` | Igual que `elevation`, pero con zoom mínimo de consulta **N** (por ejemplo `elevation:16`). |

**Elevación y zoom**
- La elevación se calcula con la fórmula: `elevación = -10000 + ((R × 256² + G × 256 + B) × 0,1)` (metros).
- Si el zoom del mapa es **menor** que el zoom mínimo de consulta (`15` o el valor de `elevation:N`), GetFeatureInfo lee la tesela a ese zoom mínimo en lugar del píxel renderizado a zoom bajo (mejor precisión en servicios MDT).
- Si el píxel es transparente (alfa = 0), se indica que no hay dato de elevación.
- Esta opción tiene sentido en servicios XYZ con elevación codificada en RGB (p. ej. MDT). En teselas solo ortofotográficas, el valor numérico no será una cota real.

**Ejemplo**
```javascript
  // Elevación con zoom mínimo 16
  new IDEE.layer.XYZ({
    url: 'https://xyz-mdt.idee.es/1.0.0/raster-dem/{z}/{x}/{y}.png',
    name: 'mdt',
    extract: 'elevation:16',
  });
```


### Ejemplo completo de creación de capa XYZ:
```javascript
const layer = new IDEE.layer.XYZ({
  url: 'https://tile.opentopomap.org/{z}/{x}/{y}.png',
  name: 'AtlasDeCresques',
  visibility: true,
}, {
  displayInLayerSwitcher: false, // No muestra la capa en el TOC
  minZoom: 5 // zoom mínimo aplicable a la capa.
}, {
  opacity: 0.5 // aplica opacidad a la capa
});

```
**Ejemplo funcional**
- [Utilización de servicio XYZ](https://componentes.idee.es/GaleriaEjemplos_API-IDEE/ejemplos/Capas_XYZ.html)


