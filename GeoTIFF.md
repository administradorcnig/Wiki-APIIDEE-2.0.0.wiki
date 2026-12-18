**GeoTIFF** formato ráster que aprovecha un formato de archivo independiente de plataforma (TIFF) maduro añadiendo los metadatos necesarios para describir y utilizar datos de imágenes geográficas.


1.- En el constructor del mapa:
``` javascript 
// En modo cadena 
const map = IDEE.map({
  container: 'map',
  bbox: [268339.6976254622, 5219913.662610877, 347031.6182450511, 5241774.652700437],
  layers: ["OSM", "GeoTIFF*Capa*https://ftpcdd.cnig.es/Vuelos_2021/Vuelos_2021/catalunya_2021/Costa/01.VF/01.08_PNOA_2021_CAT_COSTA_22cm_VF_img8c_rgb_hu31/h50_0219_fot_002-0001_cog.tif"],
  projection: 'EPSG:3857*m',
});

// Instanciando la capa
const map2 = IDEE.map({
  container: 'map',
  bbox: [268339.6976254622, 5219913.662610877, 347031.6182450511, 5241774.652700437],
  layers: [ 'OSM', 
    new IDEE.layer.GeoTIFF({
      url: 'https://ftpcdd.cnig.es/Vuelos_2021/Vuelos_2021/catalunya_2021/Costa/01.VF/01.08_PNOA_2021_CAT_COSTA_22cm_VF_img8c_rgb_hu31/h50_0219_fot_002-0001_cog.tif',
      name: 'Nombre geotiff',
      legend: 'Leyenda geotiff',
  }, { 
    nodata: 0,
  })
],
  projection: 'EPSG:3857*m',
});
```  
2.- Mediante los métodos addGeoTIFF/addLayers:
```javascript
// Instanciamos el mapa
const map = IDEE.map({
  bbox: [268339.6976254622, 5219913.662610877, 347031.6182450511, 5241774.652700437],
  container: 'map',
  projection: 'EPSG:3857*m',
});

// Instanciamos la capa GeoTIFF
const layer = new IDEE.layer.GeoTIFF({
  url: 'https://ftpcdd.cnig.es/Vuelos_2021/Vuelos_2021/catalunya_2021/Costa/01.VF/01.08_PNOA_2021_CAT_COSTA_22cm_VF_img8c_rgb_hu31/h50_0219_fot_002-0001_cog.tif',
  name: 'Nombre geotiff',
  legend: 'Leyenda geotiff',
}, { 
  nodata: 0,
});

// La añadimos al mapa
map.addLayers(layer);
// También puede usarse map.addGeoTIFF(layer)
// En caso de que tuvieramos layer1, layer2 podríamos hacer
// map.addLayers([layer1, layer2]) o map.addGeoTIFF([layer1, layer2])
```    

Parámetros:
* **name**: nombre de la capa. 
* **url**: URL **http(s)** del COG/GeoTIFF en servidor. 
* **legend**: Nombre asociado en el árbol de contenidos, si usamos uno.  
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario.
* **blob**: GeoTIFF **en cliente**. No se usa a la vez que `url`. Admite:
  * instancia **`Blob`** o **`File`** (fichero en memoria);
  * cadena **`blob:...`** (URL objeto de `URL.createObjectURL`);
  * cadena **http(s)** — **retrocompatibilidad**: misma URL que iría en `url`, pero la capa descarga el `.tif` **completo** (más lento).
* **extract**: Indica si la capa es consultable. Por defecto verdadero.
* **attribution**: Atribución de la capa.
  * name. Nombre de la atribución
  * description. Descripción de la atribución.
  * url. URL de la atribución.
  * contentAttributions. Atribuciones por objetos geográficos, por defecto vacío.
  * contentType. Tipo de url de “contentAttributions” (KML o GeoJSON).  
* **visibility**: 'true' si la capa es visible, 'false' si queremos que no lo sea. En este caso la capa sería detectado por los plugins de tablas de contenidos y aparecería como no visible.
* **maxExtent**: Restringe la visibilidad de la capa a una extensión.
* **projection**: Proyección de fuente.
* **displayInLayerSwitcher**: Indica si la capa se muestra en el selector de capas.   
* **extract**: _Opcional_ Indica si la capa es consultable con el control getfeatureinfo, por defecto _verdadero_. La consulta devuelve el valor de cada banda en el punto pulsado.
  * Las capas GeoTIFF cuentan con métodos get y set para modificar el extract y con el método isExtractable().
```javascript
capa.extract = true; // activa consulta
capa.extract = false; // desactiva consulta
console.log(capa.extract); // muestra el estado de la propiedad
console.log(capa.isExtractable()); // true si la capa es consultable
```

* **options**: Estas opciones se mandarán a la implementación de la capa.
  * predefinedStyles: Array de estilos IDEE.style.Raster, aparecen en el selector de capas "LayerSwitcher" para cambiar el estilo de la capa.
  * minZoom: Zoom mínimo aplicable a la capa.
  * maxZoom: Zoom máximo aplicable a la capa.
  * minScale: Escala mínima.
  * maxScale: Escala máxima.
  * minResolution: Resolución mínima.
  * maxResolution: Resolución máxima.
  * convertToRGB: Al leer archivos GeoTIFF con el fin de mostrarlos como imágenes RGB, si se configura esta opción como "true", se convertirán otros espacios de color (YCbCr, CMYK) a RGB. Si se configura la opción como "auto", las imágenes CMYK, YCbCr, CIELab e ICCLab se convertirán automáticamente a RGB.
  * nodata: Sobreescribe el parámetro nodata del dato original.
  * bands: Bandas a mostrar en forma de array y como número, si el array esta vacío muestra todas.
  * min: El valor mínimo de los datos de las bandas. Si se proporciona un array, los valores corresponden a las bandas en el archivo (no el option bands)
  * max: El valor máximo de los datos de las bandas. Si se proporciona un array, los valores corresponden a las bandas en el archivo (no el option bands)
  * cacheSize: Tamaño de cache para las peticiones por partes de COG.
  * blockSize: Tamaño de cada parte para las peticiones por partes de COG.
  * normalize: Normalización de los datos de banda para visualización (por defecto `true`).
  * opacity: Opacidad de capa, por defecto 1.
  * styles: Estilos de la capa (IDEE.style.Raster u objeto que se enviará internamente a vendorOptions).

* **vendorOptions**: Opciones para la biblioteca base (el código se envía directamente a la librería base para ejecutar la funcionalidad).  
 
Ejemplo vendorOptions:
```javascript
new IDEE.layer.GeoTIFF(
  {},
  {
    convertToRGB: false,
    nodata: 99,
  },
  {
    source: new ol.source.GeoTIFF({
      sources: [
        {
          url: 'https://ftpcdd.cnig.es/Vuelos_2021/Vuelos_2021/catalunya_2021/Costa/01.VF/01.08_PNOA_2021_CAT_COSTA_22cm_VF_img8c_rgb_hu31/h50_0219_fot_002-0001_cog.tif',
          nodata: 0,
        },
      ],
      convertToRGB: true,
      projection: 'EPSG:25831',
      normalize: true,
    }),
  },
);
```

### Ejemplo:
```javascript
const layer = new IDEE.layer.GeoTIFF({
  url: 'https://ftpcdd.cnig.es/Vuelos_2021/Vuelos_2021/catalunya_2021/Costa/01.VF/01.08_PNOA_2021_CAT_COSTA_22cm_VF_img8c_rgb_hu31/h50_0219_fot_002-0001_cog.tif',
  name: 'Nombre geotiff',
  legend: 'Leyenda geotiff',
  isBase: false,
  visibility: true,
  maxExtent: [299487.4297775584, 5224273.407288137, 317192.1564541124, 5228878.738242318],
}, {
  minZoom: 11,
  maxZoom: 13,
  convertToRGB: false,
  nodata: 0,
  style: new IDEE.style.Raster({
    gamma: 0.5,
  }),
}, {
  opacity: 0.3
});
```