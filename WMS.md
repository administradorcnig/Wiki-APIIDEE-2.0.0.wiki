**WMS** (**W**eb **M**ap **S**ervice)  
WMS devuelve un mapa en formato imagen de un conjunto de capas ráster o vectoriales. Permitiendo la personalización de las capas mediante estilos. Se trata de un servicio dinámico. Definido por una URL, el servicio puede ofrecer una o muchas capas, individuales o agrupadas, cada una con un nombre propio. Hay varias formas de añadir capas WMS:  

1.- En el constructor del mapa:
``` javascript 
// En modo cadena 
  const map = IDEE.map({
            container: 'map',
            layers: ["WMS*Limite Administrativo*https://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeBoundary*false*true"],
            zoom: 5,
            maxZoom: 20,
            minZoom: 4,
            center: [-467062.8225, 4683459.6216],
            projection: 'EPSG:3857*m',
        });

// Instanciando la capa
const map2 = IDEE.map({
            container: 'map',
            layers: [
                new IDEE.layer.WMS({
                    url: 'https://www.ign.es/wms-inspire/unidades-administrativas?',
                    name: 'AU.AdministrativeBoundary',
                    legend: 'Limite administrativo',
                    tiled: false,
                }, {})
            ],
            zoom: 5,
            maxZoom: 20,
            minZoom: 4,
            center: [-467062.8225, 4683459.6216],
            projection: 'EPSG:3857*m',
        });
```  
2.- Mediante los métodos addWMS/addLayers:
```javascript
// Instanciamos el mapa
const map = IDEE.map({
    container: 'map',
    zoom: 5,
    maxZoom: 20,
    minZoom: 4,
    center: [-467062.8225, 4683459.6216],
    projection: 'EPSG:3857*m',
});

// Instanciamos la capa WMS
const layer = new IDEE.layer.WMS({
    url: 'https://www.ign.es/wms-inspire/unidades-administrativas?',
    name: 'AU.AdministrativeUnit',
    legend: 'Unidades Administrativas',
    tiled: false,
    visibility: false,
}, {})

// La añadimos al mapa
map.addLayers(layer);
// También puede usarse map.addWMS(layer)
// En caso de que tuvieramos layer1, layer2 podríamos hacer
// map.addLayers([layer1, layer2]) o map.addWMS([layer1, layer2])
// En este caso al tener el parámetro visibility como 'false' no se visualiza.
```    

Los parámetros del constructor de la capa son los siguientes:  
* **url**: URL del servicio WMS (Cambiarlo lanza una nueva petición de la capa). Este parámetro es obligatorio. 
* **name**: Nombre o nombres de las capas del servicio WMS coincidente con el parámetro "Layer" del archivo de capacidades del servicio. En el caso de ser más de una, es un string separado por comas cada una de las capas del servicio.  
* **legend**: Nombre asociado en el árbol de contenidos, si usamos uno.  
* **version**: Versión de la capa. Puede haber servicios WMS que no soporten la versión 1.3.0 del estándar OGC. En estos casos, hay que forzar la petición al servicio a la versión que soporta con el parámetro version.
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario. 
* **tiled**: '_true_' si queremos dividir la capa en teselas, '_false_' en caso contrario.  
> * Sobre la implementación de CesiumJS, será siempre '_true_'.
* **visibility**: '_true_' si la capa es visible, '_false_' si queremos que no lo sea. En este caso la capa sería detectada por las extensiones que hagan un listado de capas y aparecería como no visible.  
* **useCapabilities**: Define si se utilizará el capabilities para generar la capa. 
* **maxExtent**: Restringe la visibilidad de la capa a una extensión. 
* **attribution**: Atribución de la capa.
  * name. Nombre de la atribución
  * description. Descripción de la atribución.
  * url. URL de la atribución.
  * contentAttributions. Atribuciones por objetos geográficos, por defecto vacío. 
  * contentType. Tipo de url de “contentAttributions” (KML o GeoJSON).
* **displayInLayerSwitcher**: Indica si la capa se muestra en el selector de capas. 
* **extract**: _Opcional_ Indica si la capa es consultable con el control getfeatureinfo, por defecto _verdadero_. También puede indicarse en **options**; si se indica en los dos sitios, prevalece el de este objeto.
  * Las capas WMS cuentan con métodos get y set para modificar el extract y con el método isExtractable().
```javascript
capa.extract = true; // activa consulta
capa.extract = false; // desactiva consulta
console.log(capa.extract); // muestra el estado de la propiedad
console.log(capa.isExtractable()); // true si la capa es consultable
```
* **mergeLayers**: '_false_' si se quieren añadir al mapa las capas de un mismo servicio por separado, '_true_' en caso contrario (sólo es válido para capas WMS_FULL). Por defecto, verdadero. 
* **styles**: Nombre del estilo/Array de nombres de estilos. Por defecto vacío.
* **sldVersion**: SLD_VERSION para pasar a los servicios. Por defecto `1.1.0`.

* **options**: Estas opciones se mandarán a la implementación de la capa.
  * singleTile: Indica si la tesela es única o no. Sobrescribe el parámetro **tiled**
  > * Sin efecto sobre la implementación de CesiumJS
  * animated: Define si la capa está animada, el valor predeterminado es falso.
  * format: Formato de la capa, por defecto image/png.
  * styles: Estilos de la capa.
  * sldBody: Parámetros "ol.source.ImageWMS".
  * minZoom: Zoom mínimo aplicable a la capa.
  * maxZoom: Zoom máximo aplicable a la capa.
  * extract: Indica si la capa es consultable.
  * queryable: ⚠️ _Obsoleto_, usar **extract**. Se mantiene por compatibilidad y muestra un aviso en la consola.
  * crossOrigin: Atributo crossOrigin para las imágenes cargadas.
  * minScale: Escala mínima.
  > * Sin efecto sobre la implementación de CesiumJS
  * maxScale: Escala máxima.
  > * Sin efecto sobre la implementación de CesiumJS
  * minResolution: Resolución mínima.
  > * Sin efecto sobre la implementación de CesiumJS
  * maxResolution: Resolución máxima.
  > * Sin efecto sobre la implementación de CesiumJS
  * opacity: Opacidad de capa, por defecto 1.
  * ratio: Determina el tamaño de la solicitud de la imagen. 1 significa que las solicitudes de imágenes son del tamaño de la ventana gráfica del mapa, 2 significa el doble del ancho y alto de la ventana gráfica del mapa, y así sucesivamente. Debe ser 1 o superior. Por defecto: 1.
* **vendorOptions**: Opciones para la biblioteca base (el código se envía directamente a la librería base para ejecutar la funcionalidad).  

Ejemplo vendorOptions:
```javascript
new IDEE.layer.WMS({}, {
  minZoom: 5,
  styles: ‘default’
}, {
  source: new ol.source.ImageWMS({
    url: 'http://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/wms?',
      params: {
        'LAYERS': 'tematicos:Provincias',
        'TILED': false,
        ‘TRANSPARENT’: false,
        ‘STYLES’: ‘polygon’,
      },
      ratio: 1,
      serverType: 'geoserver'
  }),
})
```

### Ejemplo completo de creación de capa WMS:
```javascript
const layer = new IDEE.layer.WMS({
  url: 'https://www.ign.es/wms-inspire/unidades-administrativas?',
  name: 'AU.AdministrativeUnit',
  legend: 'Unidades Administrativas',
  tiled: false,
}, {
  maxZoom: 10, // aplica nivel máximo de zoom aplicable a la capa
  extract: false // capa no consultable
}, {
  opacity: 0.5, // aplica opacidad a la capa
  cql: "name_boundary LIKE '%Aragón%'",
  tileLoadFunction: <función>
})
```

Opcionalmente, pueden especificarse las **resoluciones mínima y máxima** de dibujado de las capas, con lo que se establecerían los niveles de zoom en los que sería visible. Esto se hace en un segundo array de opciones, mediante los parámetros 'maxResolution' y 'minResolution':  

```javascript
 const layerWMS = new IDEE.layer.WMS({
        url: 'http://www.callejerodeandalucia.es/servicios/base/wms?',
        name: 'CDAU_toponimia',
        legend: 'Toponimia',
        isBase: false,
        tiled: false
      },
      {
        maxResolution: 3270.877524508511,
        minResolution: 1635.4387622542556
      });
```   
Los métodos de mapa _getWMS()_ y _removeWMS(layer)_ permiten gestionar las capas WMS existentes.
De manera más general, análogamente puede hacerse _getLayers()_ y _removeLayers(layer)_.
- _removeWMS([layer1, layer2])_
- _removeLayers([layer1, layer2])_ 

**Ejemplos funcionales**
* <a href="https://componentes.idee.es/GaleriaEjemplos_API-IDEE/ejemplos/Capas_WMS.html" target="_blank">Utilización de servicio de visualización WMS</a>