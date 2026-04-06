**GenericVector** permite añadir cualquier tipo de capa vectorial pasando el objeto capa de la librería base como tercer parámetro.   
1.- En el constructor del mapa:
```javascript

// En el caso de usar la implementación de  OL
const Layer = new ol.layer.Vector({
  source: new ol.source.Vector({
    format: new ol.format.GeoJSON(),
    url: 'https://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=tematicos:Provincias&maxFeatures=50&outputFormat=application%2Fjson',
    strategy: ol.loadingstrategy.bbox,
  }),
});

// En el caso de usar la implementación de CesiumJS
const kml = "https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml"
const Layer  = Cesium.KmlDataSource.load(
                       kml,
                       {
                       clampToGround:true
                       }
);



const GenericVector = new IDEE.layer.GenericVector({}, {}, Layer)

// Instanciando la capa
const map = IDEE.map({
            container: 'map',
            layers: [GenericVector],
        });
```
2.- Mediante los métodos addLayers:
```javascript
const olLayer = new ol.layer.Vector({
  source: new ol.source.Vector({
    format: new ol.format.GeoJSON(),
    url: 'https://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=tematicos:Provincias&maxFeatures=50&outputFormat=application%2Fjson',
    strategy: ol.loadingstrategy.bbox,
  }),
});

const GenericVector = new IDEE.layer.GenericVector({}, {}, olLayer)

map.addLayers(GenericVector)
```

Parámetros:
* **name**: nombre de la capa. 
* **legend**: Nombre asociado en el árbol de contenidos, si usamos uno.  
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario. 
  > *  No disponible para la implementación de CesiumJS. 
* **visibility**: Indica la visibilidad de la capa.
* **styles**: Estilos de la capa.
* **maxExtent**: La medida en que restringe la visualización a una región específica.
  > *  No disponible para la implementación de CesiumJS. 
* **infoEventType**: Define si consultar la capa con un clic o con "hover".
* **ids**:  Opcional - identificadores por los que queremos filtrar los objetos geográficos.
  > *  No disponible para la implementación de CesiumJS. 
* **cql**: Opcional - Sentencia CQL para filtrar los objetos geográficos. El método setCQL(cadena_cql) refresca la capa aplicando el nuevo predicado CQL que reciba.
  > *  No disponible para la implementación de CesiumJS. 
* **extract**: _Opcional_ Activa la consulta por clic en el objeto geográfico, por defecto _verdadero_.
  * Las capas GenericVector cuentan con métodos get y set para modificar el extract.
```javascript
capa.extract = true; // activa consulta
capa.extract = false; // desactiva consulta
console.log(capa.extract); // muestra el estado de la propiedad
```
* **template**: _Opcional_ Plantilla que se mostrará al consultar un objeto geográfico.
  * Las capas GenericVector cuentan con métodos get y set para modificar el template.
```javascript
capa.template = `<div>My custom popup</div>`; // especifica la plantilla
console.log(capa.template); // muestra el estado de la propiedad
```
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
  > *  No disponible para la implementación de CesiumJS. 
  * maxZoom: Zoom máximo aplicable a la capa.
  > *  No disponible para la implementación de CesiumJS. 
  * queryable: Indica si la capa es consultable.
  * crossOrigin: Atributo crossOrigin para las imágenes cargadas.
  * minScale: Escala mínima.
  > *  No disponible para la implementación de CesiumJS. 
  * maxScale: Escala máxima.
  > *  No disponible para la implementación de CesiumJS. 
  * minResolution: Resolución mínima.
  > *  No disponible para la implementación de CesiumJS. 
  * maxResolution: Resolución máxima.
  > *  No disponible para la implementación de CesiumJS. 
  * opacity: Opacidad de capa, por defecto 1.
  * height: Define la altura del objeto geográfico. Puede ser un número o una propiedad.
   > *  Si se define la altura será constante para todos los puntos de los objetos geográficos de la fuente de datos.
   > *  Sólo disponible para geometrías poligonales.
   > *  Sólo disponible para la implementación de CesiumJS.
  * clampToGround: Define si el objeto geográfico se debe ajustar al suelo, por defecto falso.
   > *  Si se indica este parámetro el parámetro height se obviará.
   > *  Sólo disponible para la implementación de CesiumJS.

### Ejemplo:
```javascript

const olLayer = new ol.layer.Vector({
  source: new ol.source.Vector({
    format: new ol.format.GeoJSON(),
    url: 'https://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=tematicos:Provincias&maxFeatures=50&outputFormat=application%2Fjson',
    strategy: ol.loadingstrategy.bbox,
  }),
});


const generic = new IDEE.layer.GenericVector({
// name: 'Nombre de prueba',
// ids: '1,2',
// cql: "nombre LIKE '%ada%'",
// extract: true,
// infoEventType: 'hover',
// maxExtent: [-952551.7366869409, 4498177.065457279, -669276.1098620776, 4562995.6654431075],
// legend: 'capaGenericVector',
// maxExtent: [-952551.7366869409, 4498177.065457279, -669276.1098620776, 4562995.6654431075],
}, {
// visibility: false,
// opacity: 0.5,
// minZoom: 5,
// maxZoom: 7,
// minScale: 2000000,
// maxScale: 7000000,
// minResolution: 705.5551745557614,
// maxResolution: 2469.443110945165,
}, olLayer);
```


Ejemplos:
- [Capas vector genéricas](https://componentes.idee.es/GaleriaEjemplos_API-IDEE/ejemplos/Capas_GenericVector.html)