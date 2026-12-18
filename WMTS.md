**WMTS** (**W**eb **M**ap **T**ile **S**ervice) es un [estándar OGC](http://www.opengeospatial.org/standards/wmts) para servir información geográfica en forma de teselas pregeneradas a unas resoluciones específicas. La API-IDEE permite visualizar este tipo de servicios. 

1.- Añadiéndolas en el constructor del mapa. Ejemplo en modo cadena:
``` javascript
const mapajs = IDEE.map({
    container: "map",
    layers: ["WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*EPSG:25830*PNOA"],
    center: [363063, 4150610],
    zoom: '4',
    controls: ['backgroundlayers'],
    projection: 'EPSG:3857*m',
  });
```

2.- Con el método correspondiente (addWMTS/addLayers). Ejemplo en modo objeto:  
``` javascript
const layer = new IDEE.layer.WMTS({
    url: "http://www.ign.es/wmts/pnoa-ma",
    name: "OI.OrthoimageCoverage",
    matrixSet: "EPSG:25830",
    legend: "PNOA"
  },
  {
    format: 'image/png'
  });

  mapajs.addWMTS(layer);
```
``` javascript
const ocupacionSuelo = new IDEE.layer.WMTS({
        url: 'https://wmts-mapa-lidar.idee.es/lidar',
        name: 'EL.GridCoverageDSM',
        legend: 'Modelo Digital de Superficies LiDAR',
        matrixSet: 'GoogleMapsCompatible',
    }, {
        visibility: true,
});
  mapajs.addLayers(ocupacionSuelo);
```

Donde:  
* **url**: Url del servicio WMTS.
* **name**: Identifier de la Layer en el Capabilities del servicio.
* **matrixSet**: La matriz seleccionada de las definidas en el Capabilities del servicio.
* **legend**: Nombre que mostrará la capa en el árbol de contenido, si existe.
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario. 
* **useCapabilities**: Define si se utilizará el capabilities para generar la capa.  
* **extract**: _Opcional_ Indica si la capa es consultable con el control getfeatureinfo, por defecto _verdadero_. También puede indicarse en **options**; si se indica en los dos sitios, prevalece el de **options**.
  * Las capas WMTS cuentan con métodos get y set para modificar el extract y con el método isExtractable().
```javascript
capa.extract = true; // activa consulta
capa.extract = false; // desactiva consulta
console.log(capa.extract); // muestra el estado de la propiedad
console.log(capa.isExtractable()); // true si la capa es consultable
```
* **maxExtent**: Restringe la visibilidad de la capa a una extensión. 
* **attribution**: Atribución de la capa.
  * name. Nombre de la atribución
  * description. Descripción de la atribución.
  * url. URL de la atribución.
  * contentAttributions. Atribuciones por objetos geográficos, por defecto vacío. 
  * contentType. Tipo de url de “contentAttributions” (KML o GeoJSON).
 
* **options**: Estas opciones se mandarán a la implementación de la capa.
  * maxZoom: Zoom máximo aplicable a la capa.
  * minZoom: Zoom mínimo aplicable a la capa.
  * minScale: Escala mínima.
  > * No disponible para la implementación de CesiumJS.
  * maxScale: Escala máxima.
  > * No disponible para la implementación de CesiumJS.
  * minResolution: Resolucción mínima.
  > * No disponible para la implementación de CesiumJS.
  * maxResolution: Resolucción máxima.
  > * No disponible para la implementación de CesiumJS.
  * format: Formato. El formato por defecto es png.
  * crossOrigin: Atributo crossOrigin para las imágenes cargadas.
  > * No disponible para la implementación de CesiumJS.
  * visibility: Define si la capa es visible o no. Verdadero por defecto.
  * displayInLayerSwitcher: Indica si la capa se muestra en el selector de capas.
  * opacity: Opacidad de capa, por defecto 1.
  * extract: Indica si la capa es consultable.
  * queryable: ⚠️ _Obsoleto_, usar **extract**. Se mantiene por compatibilidad y muestra un aviso en la consola.
  * tileMatrixLabels: Lista de identificadores en TileMatrix para usar en solicitudes WMTS, uno por nivel de TileMatrix. 
  > * Solo disponible para la implementación de CesiumJS.


* **vendorOptions**. Opciones para la biblioteca base (el código se envía directamente a la librería base para ejecutar la funcionalidad).  
 
Ejemplo vendorOptions:
```javascript
new IDEE.layer.WMTS({}, {
  minZoom: 5
}, {
  source: new ol.source.WMTS({
    urls: ['https://servicios.idee.es/wmts/ocupacion-suelo'],
    layer: 'LC.LandCoverSurfaces',
    matrixSet: 'GoogleMapsCompatible',
    format: 'image/png',
    projection: ol.proj.get('EPSG:3857'),
    crossOrigin: 'anonymus',
    tileGrid: new ol.tilegrid.WMTS({
      origin: [-20037508.34, 20037508],
      resolutions: [156543.03390625, 78271.516953125, 39135.7584765625, 19567.8792382812, 9783.93961914062, 4891.96980957031, 2445.98490478515, 1222.99245239257, 611.496226196289, 305.748113098144, 152.874056549072, 76.4370282745361, 38.218514137268, 19.109257068634, 9.55462853431701, 4.7773142671585, 2.38865713357925, 1.19432856678962, 0.59716428339481, 0.298582141697405, 0.1492910708487025],
      matrixIds: ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '10', '11', '12', '13', '14', '15', '16', '17', '18', '19', '20'],
    }),
  }),
  tileLoadFunction: <funcion>,
});
```

### Ejemplo completo de creación de capa WMTS:
```javascript

const layer = new IDEE.layer.WMTS({
  url: "http://www.ign.es/wmts/pnoa-ma",
  name: "OI.OrthoimageCoverage",
  matrixSet: "EPSG:25830",
  legend: "PNOA"
}, {
  format: 'image/png' // formato de la imagen
}, {
  opacity: 0.5 // aplica opacidad a la capa
});
```

**Ejemplo funcional**
* [Utilización de servicio de visualización WMTS](https://componentes.idee.es/GaleriaEjemplos_API-IDEE/ejemplos/Capas_WMTS.html)

