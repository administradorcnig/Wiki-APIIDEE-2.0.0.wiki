**WFS** (**W**eb **F**eature **S**ervice) es un [estándar OGC](http://www.opengeospatial.org/standards/wfs) para la descarga y transferencia de información geográfica, donde los elementos geográficos o _features_ se transmiten en su totalidad al cliente.

Para visualizar la fuente de datos WFS en la API, se pueden:

1.- Añadir en el constructor del mapa, tanto en modo cadena como objeto:  
``` javascript
// Ejemplo de capas WFS en modo cadena 
const mapajs = IDEE.map({
  container: "map",
  center: { x: -965497.2717184591, y: 4166095.580546307 },
  zoom: 5,
  controls: ['backgroundlayers'],
  layers: ["WFST*Campamentos*http://geostematicos-sigc.juntadeandalucia.es/geoserver/sepim/ows?*sepim:campamentos*MPOINT"]
});
```
2.- O añadiéndolas con el método correspondiente:
``` javascript
//modo objeto
const layer = new IDEE.layer.WFS({
  url: "http://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/ows?",
  namespace: "tematicos",
  name: "Provincias",
  legend: "Provincias",
  geometry: 'MPOLYGON',
  ids:"3,4"
});
mapajs.addWFS(layer);

//modo cadena
mapajs.addWFS('WFST*Campamentos*http://geostematicos-sigc.juntadeandalucia.es/geoserver/sepim/ows?*sepim:campamentos*MPOINT');
```
Donde:
* **url**: url del servicio WFS.   
* **namespace**: workspace asociado a la capa.   
* **name**: nombre de la capa en el servidor.  
* **legend**: indica el nombre que queremos que aparezca en el árbol de contenidos, si lo hay.  
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario. 
  > *  No disponible para la implementación de CesiumJS. 
* **geometry**: Tipo de geometría: POINT, MPOINT, LINE, MLINE, POLYGON o MPOLYGON.
* **ids**: _Opcional_ - identificadores por los que queremos filtrar los features.
* **cql**: _Opcional_ - Sentencia CQL para filtrar los features. El método _setCQL(cadena_cql)_ refresca la capa aplicando el nuevo predicado CQL que reciba.  
* **height**: Define la altura del objeto geográfico. Puede ser un número o una propiedad.
   > *  Si se define la altura será constante para todos los puntos de los objetos geográficos de la fuente de datos.
   > *  Sólo disponible para geometrías poligonales.
   > *  Sólo disponible para la implementación de CesiumJS.
* **clampToGround**: Define si el objeto geográfico se debe ajustar al suelo, por defecto falso.
   > *  Si se indica este parámetro el parámetro height se obviará.
   > *  Sólo disponible para la implementación de CesiumJS.
* **maxExtent**: Restringe la visibilidad de la capa a una extensión.
  > * No disponible para la implementación de CesiumJS. 
* **version**: _Opcional_ - Versión del estandar a usar. Por defecto es 1.0.0.  
* **infoEventType**: _Opcional_ Parametriza el método de activación del popup para obtener la información de una feature ('click' / 'hover'), por defecto 'click'.
* **extract**: _Opcional_ Activa la consulta por clic en el objeto geográfico, por defecto _verdadero_.
  * Las capas WFS cuentan con métodos get y set para modificar el extract.
```javascript
capa.extract = true; // activa consulta
capa.extract = false; // desactiva consulta
console.log(capa.extract); // muestra el estado de la propiedad
```
* **template**: _Opcional_ Plantilla que se mostrará al consultar un objeto geográfico.
  * Las capas WFS cuentan con métodos get y set para modificar el template.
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
  * style: Define el estilo de la capa.
  * predefinedStyles: Estilos predefinidos para la capa, aparecen en el selector de capas "LayerSwitcher" para cambiar el estilo de la capa.
  * getFeatureOutputFormat: Formato de los objetos geográficos, por defecto 'application/json'.
      > * Para la implementación de CesiumJS, sólo se permite formato JSON/GeoJSON.
  * describeFeatureTypeOutputFormat: Describe el formato de salida de los objetos geográficos.
      > * Para la implementación de CesiumJS, sólo se permite formato JSON/GeoJSON.
  * vendor: Proveedor.
  * minZoom: Zoom mínimo aplicable a la capa.
      > * No disponible para la implementación de CesiumJS. 
  * maxZoom: Zoom máximo aplicable a la capa.
      > * No disponible para la implementación de CesiumJS. 
  * visibility: Define si la capa es visible o no. Verdadero por defecto.
  * displayInLayerSwitcher: Indica si la capa se muestra en el selector de capas.
  * opacity: Opacidad de capa, por defecto 1.
  * minScale: Escala mínima.
  * maxScale: Escala máxima.
* **vendorOpts**: Opciones para la biblioteca base (el código se envía directamente a la librería base para ejecutar la funcionalidad). Ejemplo vendorOptions:
```javascript
new IDEE.layer.WFS(
  {},
  {
    minZoom:. 5,
  },
  {
    source: new ol.source.Vector({
      url: 'https://geostematicos-sigc.juntadeandalucia.es/geoserver/wfs?service=WFS&version=1.0.0&request=GetFeature&typename=tematicos:comarcas&outputFormat=application%2Fjson&srsname=EPSG%3A3857',
      format: new ol.format.GeoJSON(),
    }),
  },
);
```

### Ejemplo completo de creación de capa WFS:
```javascript
const layer = new IDEE.layer.WFS({
  url: "http://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/ows?", 
  namespace: "tematicos",
  name: "Provincias",
  legend: "Provincias",
  geometry: 'MPOLYGON',
  ids: "3,4"
}, {
  // aplica un estilo a la capa
 style: new IDEE.style.Generic({polygon: {
    fill: {
      color: 'red'
    }
  }}),
  visibility: false // capa no visible en el mapa
}, {
  opacity: 0.5 // aplica opacidad a la capa
});
```

**Formato de salida**  
La API pide las capas WFS al servidor OGC en formato geojson usando por defecto como outputFormat '_application/json_'. Sin embargo, en función del tipo de servidor OGC que esté atendiendo las peticiones (Geoserver, Mapserver, etc.), puede que tenga asignando un nombre diferente. En ese caso, se puede establecer el valor del outputFormat para las peticiones getFeature y describeFeature, usando las opciones de usuario '**getFeatureOutputFormat**' y '**describeFeatureTypeOutputFormat**':  

``` javascript
lAguasSupRediam = new IDEE.layer.WFS({
  url: 'http://www.juntadeandalucia.es/medioambiente/mapwms/REDIAM_WFS_RN_Aguas?bbox=508887.12101065,4131323.42844933,509462.159552335,4131744.12235486',
  legend: 'Cursos de Agua Rediam',
  name: 'a_red_hidrografica',
  geometry: 'MLINE'
}, {
  getFeatureOutputFormat: 'geojson',
  describeFeatureTypeOutputFormat: 'geojson'
});
```

**Parámetros vendor**  
Algunos servidores de mapas son capaces de procesar en las peticiones OGC parámetros adicionales propios, conocidos como *vendor parameters*. En las capas WFS podemos especificar cualquier parámetro de este tipo si lo incluimos dentro de la estructura correspondiente en el segundo parámetro del constructor: 'vendor -> request OGC asociado -> parametro:valor', por ejemplo:  

``` javascript
const lAguasSupRediam = new IDEE.layer.WFS({
  url: 'http://www.juntadeandalucia.es/medioambiente/mapwms/REDIAM_WFS_RN_Aguas?bbox=508887.12101065,4131323.42844933,509462.159552335,4131744.12235486',
  legend: 'Cursos de Agua Rediam',
  name: 'a_red_hidrografica',
  geometry: 'MLINE'
 },{
  vendor:{
    getFeature: {
       'parametro1': 'valor1',
       'parametro2': 'valor2'
    }
 }
});
```  
El ejemplo anterior crearía peticiones getFeatures que incluirían los parámetros vendor especificados:  
``` javascript
http://...?request=getFeature&....&parametro1=valor1&parametro2=valor2
```  
**Ejemplo completo de vendor:**
```javascript
        const provincia = new IDEE.layer.WFS({
            url: "https://sig.asturias.es/servicios/services/UnidadesAdministrativas/MapServer/WFSServer",
            namespace: "UnidadesAdministrativas",
            name: "Asturias",
            legend: "Provincia",
            geometry: 'POLYGON',
            version:'2.0.0'
        }, {
            vendor: {
                getFeature: {
                    'outputFormat': 'GEOJSON' // añadirá a la petición getFeature el parámetro outputFormat con valor GEOJSON
                }
            }
        });
```


**Ejemplos funcionales**

* [Servicio Vectorial WFS](https://componentes.idee.es/GaleriaEjemplos_API-IDEE/ejemplos/Capas_WFS01.html)  

