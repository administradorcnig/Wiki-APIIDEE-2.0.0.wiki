*GeoPackageTile* es una capa de tipo ráster compuesta por teselas (tiles) que se almacenan dentro de un archivo *GeoPackage* (.gpkg). Este formato está definido por el estándar del Open Geospatial Consortium (OGC) y utiliza una base de datos SQLite para almacenar información geoespacial.

De esta forma se pueden añadir al mapa:
```javascript

fetch('https://componentes.idee.es/estaticos/Datos/gpkg/rivers.gpkg').then((response) => {
  const gpkg = new IDEE.layer.GeoPackage(response);
  gpkg.connector_.getTileProviders().then((providers) => {
  providers.forEach((provider) => {
     const gpkgTile = new IDEE.layer.GeoPackageTile({
        name: 'GeoPackage Tile',
      }, provider);
     mapa.addGeoPackageTile(gpkgTile);
     // También puede usarse mapa.addLayers(gpkgTile);
    });
  });
});
```

Donde:
* **name**: Nombre de la capa.
* **attribution**: Atribución de la capa.
  * name. Nombre de la atribución
  * description. Descripción de la atribución.
  * url. URL de la atribución.
  * contentAttributions. Atribuciones por objetos geográficos, por defecto vacío.
  * contentType. Tipo de url de “contentAttributions” (KML o GeoJSON).
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario.
* **legend**: Nombre asociado en el árbol de contenidos, si usamos uno.
* **tileLoadFunction**: Función de carga de las teselas.
* **opacity**: Opacidad de capa, por defecto 1.
* **visibility**: '_true_' si la capa es visible, '_false_' si queremos que no lo sea.
* **maxExtent**: La medida en que restringe la visualización a una región específica.
* **minZoom**: Zoom mínimo aplicable a la capa.
* **maxZoom**: Zoom máximo aplicable a la capa.
* **tileGridMaxZoom**: Zoom máximo de cuadrícula de la tesela.
* **displayInLayerSwitcher**: Indica si la capa se muestra en el selector de capas.
* **provider**: Proveedor de teselas para una capa ráster en un archivo GeoPackageTile.

Los métodos de mapa _getGeoPackageTile()_ y _removeGeoPackageTile(layer)_ permiten gestionar las capas GeoPackageTile existentes. De manera más general, análogamente puede hacerse _getLayers()_ y _removeLayers(layer)_.

* _removeGeoPackageTile([layer1, layer2])_
* _removeLayers([layer1, layer2])_
