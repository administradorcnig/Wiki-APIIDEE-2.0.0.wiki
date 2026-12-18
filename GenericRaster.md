**GenericRaster** permite añadir cualquier tipo de capa raster pasando el objeto capa de la librería base como tercer parámetro.   
1.- En el constructor del mapa:
```javascript
// Si se usa la implementación de OL
const Layer = new ol.layer.Image({
    source: new ol.source.ImageWMS({
      url: 'http://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/wms?',
      params: { 'LAYERS': 'tematicos:Municipios' },
    }),
    legend: 'Capa WMS'
  });

// Si se usa la implementación de CesiumJS
CesiumSource = Cesium.SingleTileImageryProvider.fromUrl("https://www.ign.es/web/BibliotecaIGN/32-C-32_01.jpg", {
                    rectangle: Cesium.Rectangle.fromDegrees(-3.8947980908645614, 40.29483548863786, -3.4742277173294056, 40.54184119573114),
                });
const Layer = new Cesium.ImageryLayer.fromProviderAsync(CesiumSource2);

const GenericRaster = new IDEE.layer.GenericRaster({}, {}, Layer);

// Instanciando la capa
const map = IDEE.map({
            container: 'map',
            layers: [GenericRaster],
        });
```
2.- Mediante los métodos addLayers:
```javascript
const olLayer = new ol.layer.Image({
    source: new ol.source.ImageWMS({
      url: 'http://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/wms?',
      params: { 'LAYERS': 'tematicos:Municipios' },
    }),
    legend: 'Capa WMS'
  });

const GenericRaster = new IDEE.layer.GenericRaster({}, {}, olLayer);

map.addLayers(GenericRaster)
```

Parámetros:
* **Name**: nombre de la capa. 
* **legend**: Nombre asociado en el árbol de contenidos, si usamos uno.  
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario.
* **version**: Versión de la capa si la tiene.   
* **format**: Formato de la capa, por defecto image/png.
* **maxExtent**: Restringe la visibilidad de la capa a una extensión. 
* **attribution**: Atribución de la capa.
  * name. Nombre de la atribución
  * description. Descripción de la atribución.
  * url. URL de la atribución.
  * contentAttributions. Atribuciones por objetos geográficos, por defecto vacío. 
  * contentType. Tipo de url de “contentAttributions” (KML o GeoJSON).  

* **options**: Estas opciones se mandarán a la implementación de la capa.
  * styles: Estilos de la capa.
  * sldBody: Parámetros "ol.source.ImageWMS".
  * minZoom: Zoom mínimo aplicable a la capa.
  * maxZoom: Zoom máximo aplicable a la capa.
  * extract: Indica si la capa es consultable con el control getfeatureinfo, por defecto _verdadero_. Solo tiene efecto si la fuente es WMS o WMTS.
    > * Las capas GenericRaster cuentan con métodos get y set para modificar el extract y con el método isExtractable().
  * queryable: ⚠️ _Obsoleto_, usar **extract**. Se mantiene por compatibilidad y muestra un aviso en la consola.
  * crossOrigin: Atributo crossOrigin para las imágenes cargadas.
      > * No disponible para la implementación de CesiumJS. 
  * minScale: Escala mínima.
      > * No disponible para la implementación de CesiumJS. 
  * maxScale: Escala máxima.
      > * No disponible para la implementación de CesiumJS. 
  * minResolution: Resolución mínima.
      > * No disponible para la implementación de CesiumJS. 
  * maxResolution: Resolución máxima.
      > * No disponible para la implementación de CesiumJS. 
  * opacity: Opacidad de capa, por defecto 1.
  * visibility: '_true_' si la capa es visible, '_false_' si queremos que no lo sea. En este caso la capa sería detectado por los plugins de tablas de contenidos y aparecería como no visible.
  *displayInLayerSwitcher: Indica si la capa se muestra en el selector de capas.  


### Ejemplo:
```javascript

const olLayer = new ol.layer.Image({
    source: new ol.source.ImageWMS({
      url: 'http://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/wms?',
      params: { 'LAYERS': 'tematicos:Municipios' },
    }),
    legend: 'Capa WMS'
  });

const generic = new IDEE.layer.GenericRaster({
// name: 'Nombre de prueba',
// isBase: false,
// legend: 'capaGenericRaster',
// version: '1.2.0',
// maxExtent: [-952551.7366869409, 4498177.065457279, -669276.1098620776, 4562995.6654431075],
}, {
// visibility: false,
// opacity: 0.5,
// minZoom: 5,
// maxZoom: 7,
// format: 'image/jpeg',
// sldBody,
// styles: 'municipios_transparente',
// extract: false,
// minScale: 2000000,
// maxScale: 7000000,
// minResolution: 705.5551745557614,
// maxResolution: 2469.443110945165,
}, olLayer);
```

Ejemplos:
- [Capas ráster genéricas](https://componentes.idee.es/GaleriaEjemplos_API-IDEE/ejemplos/Capas_GenericRaster.html)