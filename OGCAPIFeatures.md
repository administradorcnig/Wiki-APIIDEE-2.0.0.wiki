**OGCAPIFeatures** (OGC API - FEATURES) es un [estándar OGC](https://www.ogc.org/standard/ogcapi-features/) que ofrece la capacidad de crear, modificar y consultar datos espaciales en la Web y especifica requisitos y recomendaciones para las API que desean seguir una forma estándar de compartir datos de entidades.

Para visualizar la fuente de datos OGCAPIFeatures, se pueden:

1.- Añadir en el constructor del mapa, tanto en modo cadena como objeto:  
``` javascript
// Ejemplo de capas OGCAPIFeatures en modo cadena 
const mapajs = IDEE.map({
  container: "map",
  center: { x: -965497.2717184591, y: 4166095.580546307 },
  zoom: 5,
  controls: ['backgroundlayers'],
  layers: ["OGCAPIFeatures*Capa*https://api-features.idee.es/collections/*falls*30"]
});
```
2.- O añadiéndolas con el método correspondiente (addOGCAPIFeatures o addLayers):
``` javascript
// Ejemplo de capas WFS en modo objeto
const layer = new IDEE.layer.OGCAPIFeatures({
  url: 'https://api-features.idee.es/collections/',
  name: 'falls',
  legend: 'Capa OGCAPIFeatures',
  limit: 20  
});

mapajs.addOGCAPIFeatures(layer);
```
Donde:
* **url**: url del servicio.      
* **name**: nombre de la capa en el servidor.  
* **legend**: indica el nombre que queremos que aparezca en el árbol de contenidos, si lo hay.
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario. 
  > *  No disponible para la implementación de CesiumJS. 
* **limit**: límite de features a mostrar en la capa.
* **bbox**: filtro para mostrar los resultados de un bbox específico.
* **format**:  formato de respuesta de los objetos geográficos. 
* **offset**: determina desde que número comenzará a leer los features.
* **id**: filtro por ID para un feature.  
* **maxExtent**: Restringe la visibilidad de la capa a una extensión.  
  > *  No disponible para la implementación de CesiumJS. 
* **conditional**: filtro de condiciones literales.
* **infoEventType**: _Opcional_ Parametriza el método de activación del popup para obtener la información de una feature ('click' / 'hover'), por defecto 'click'.
* **extract**: _Opcional_ Activa la consulta por clic en el objeto geográfico, por defecto _verdadero_.
  * Las capas OGCAPIFeatures cuentan con métodos get y set para modificar el extract.
```javascript
capa.extract = true; // activa consulta
capa.extract = false; // desactiva consulta
console.log(capa.extract); // muestra el estado de la propiedad
```
* **template**: _Opcional_ Plantilla que se mostrará al consultar un objeto geográfico.
  * Las capas OGCAPIFeatures cuentan con métodos get y set para modificar el template.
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
  * predefinedStyles: estilos predefinidos para la capa, aparecen en el selector de capas "LayerSwitcher" para cambiar el estilo de la capa.
  * style: estilo actual de la capa.
  * minZoom: Zoom mínimo aplicable a la capa.
    > * No disponible para la implementación de CesiumJS. 
  * maxZoom: Zoom máximo aplicable a la capa. 
    > * No disponible para la implementación de CesiumJS. 
  * displayInLayerSwitcher: Indica si la capa se muestra en el selector de capas.
  * visibility: Define si la capa es visible o no. Verdadero por defecto.
  * opacity: Opacidad de capa, por defecto 1.
  * minScale: Escala mínima.
  * maxScale: Escala máxima.
  * cql: filtro CQL (disponible para servicios PostgreSQL).
  * height: Define la altura del objeto geográfico. Puede ser un número o una propiedad.
   > *  Si se define la altura será constante para todos los puntos de los objetos geográficos de la fuente de datos.
   > *  Sólo disponible para geometrías poligonales.
   > *  Sólo disponible para la implementación de CesiumJS.
  * clampToGround: Define si el objeto geográfico se debe ajustar al suelo, por defecto falso.
   > *  Si se indica este parámetro el parámetro height se obviará.
   > *  Sólo disponible para la implementación de CesiumJS.



* **vendorOpts**: Opciones para la biblioteca base (el código se envía directamente a la librería base para ejecutar la funcionalidad). 
Ejemplo vendorOptions:
```javascript
new IDEE.layer.OGCAPIFeatures({}, {}, {
  source: new ol.source.Vector({
    format: new ol.format.GeoJSON(),
    url: 'https://api-features.idee.es/collections/portarea/items?f=json',
  }),
});
```
### Ejemplo completo de creación de capa OGCAPIFeatures:
```javascript
const layer = new IDEE.layer.OGCAPIFeatures({
  url: 'https://api-features.idee.es/collections/',
  name: 'falls',
  legend: 'Capa OGCAPIFeatures',
  limit: 20
}, {
  displayInLayerSwitcher: false, // no muestra capa en TOC
  // aplica un estilo a la capa
  style: new IDEE.style.Generic({point: {
    fill: {
      color: 'red',
    }
  }})
}, {
  opacity: 0.5 // aplica opacidad a la capa
});
```

Ejemplos:
- [Carga de una capa vectorial de un servicio OGCAPI-Features](https://componentes.idee.es/GaleriaEjemplos_API-IDEE/ejemplos/Capas_ogcapiFeatures01.html)
- [Aplicación de filtros and/or](https://componentes.idee.es/GaleriaEjemplos_API-IDEE/ejemplos/filtroAND_OR01.html)
- [Aplicación de filtros espaciales](https://componentes.idee.es/GaleriaEjemplos_API-IDEE/ejemplos/filtroEspacial01.html)
- [Aplicación de filtros personalizador por función](https://componentes.idee.es/GaleriaEjemplos_API-IDEE/ejemplos/filtroPersonalizado01.html)