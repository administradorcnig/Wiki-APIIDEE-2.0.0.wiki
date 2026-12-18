Las capas **TMS** (Tile Map Service) son servicios de información geográfica en forma de *teselas* muy similares a las capas **XYZ**. El [protocolo TMS de OSGeo](https://wiki.osgeo.org/wiki/Tile_Map_Service_Specification) permite que las **teselas** usen índices numéricos y aporten metadatos para la configuración e investigación. Las capas TMS presentan la siguiente estructura:

```html
https://tms-ign-base.idee.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg
```
* {z} especifica el nivel de zoom.
* {x} el número de columna.
* {-y} el número de fila.

Se pueden construir de varias maneras.

1.- Añadiéndolas en el constructor del mapa. Modo cadena:

```javascript
const mapa = IDEE.map({
  container: 'map',
  getfeatureinfo: 'plain',
  projection: 'EPSG:3857*m',
  layers: ["TMS*TMSBaseIGN*https://tms-ign-base.idee.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg*true*false"],
  zoom: 7,
  center: [-491123.5838198825, 4868765.072772329],
});
```


2.- O añadiéndolas con el método correspondiente (addTMS/addLayers). Ejemplo en modo objeto:

```javascript
const tms = new IDEE.layer.TMS({
  url: 'https://tms-ign-base.idee.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg',
  name: 'TMSBaseIGN',
  visibility: true,
});
mapa.addTMS(tms);
```

Donde:

* **url**: Url del servicio TMS.   
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario.
* **maxExtent**: La medida en que restringe la visualización a una región específica, [x.min, y.min, x.max, y.max].
* **name**: Nombre de la capa. En este caso, a diferencia de los servicios WMS o WMTS, no es el nombre de la capa del servicio.
* **legend**: Indica el nombre que queremos que aparezca en el selector de capas, si lo hay.  
* **visibility**: Indica si la capa estará por defecto visible o no.  
* **displayInLayerSwitcher**: Indica si la capa se muestra en el selector de capas.  
* **tileGridMaxZoom**: Zoom máximo de cuadrícula de mosaico. (Sobrescribe minZoom y maxZoom)
* **tileSize**: Tamaño de la tesela. Por defecto 256.
* **extract**: _Opcional_ Indica si la capa es consultable con el control getfeatureinfo, por defecto _falso_. La consulta muestra el índice de la tesela (z/x/y) y el color del píxel pulsado.
  * Las capas TMS cuentan con métodos get y set para modificar el extract y con el método isExtractable().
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

* **options**: Estas opciones se mandarán a la implementación de la capa.
  * opacity: Opacidad de capa, por defecto 1.
  * minZoom: Zoom mínimo aplicable a la capa.
  * maxZoom: Zoom máximo aplicable a la capa.
  * crossOrigin: Atributo crossOrigin para las imágenes cargadas.
  > * No tiene efecto en Cesium.
  * minScale: Escala mínima.
  * maxScale: Escala máxima.

* **vendorOptions**: Opciones para la biblioteca base (el código se envía directamente a la librería base para ejecutar la funcionalidad).  

Ejemplo vendorOptions:
```javascript
new IDEE.layer.TMS({}, {
  minZoom: 5,
}, {
  source: new ol.source.XYZ({
    projection: 'EPSG:3857',
    url: 'https://tms-ign-base.ign.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg',
    tileSize: 256,
    crossOrigin: 'anonymus',
  }),
});
```

### Ejemplo completo de creación de capa TMS:
```javascript
const layer = new IDEE.layer.TMS({
  url: 'https://tms-ign-base.idee.es/1.0.0/IGNBaseTodo/{z}/{x}/{-y}.jpeg',
  name: 'TMSBaseIGN',
  visibility: true,
  isBase: false,
}, {
  displayInLayerSwitcher: false, // no muestra la capa en el TOC
  minZoom: 5 // zoom mínimo aplicable a la capa.
}, {
  opacity: 0.5 // aplica opacidad a la capa
});
```

Otros servicios TMS del IGN son:

```html
Servicio del Mapa: https://tms-mapa-raster.ign.es/1.0.0/mapa-raster/{z}/{x}/{-y}.jpeg
Servicio del PNOA: https://tms-pnoa-ma.ign.es/1.0.0/pnoa-ma/{z}/{x}/{-y}.jpeg
```

**Ejemplos funcionales**
* [Utilización de servicio de teselas ráster (TMS)](https://componentes.idee.es/GaleriaEjemplos_API-IDEE/ejemplos/Capas_TMS.html)

 

