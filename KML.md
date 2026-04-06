**KML** (**K**eyhole **IDEE**arkup **L**anguage). KML es un lenguaje de marcado basado en XML para representar datos geográficos en tres dimensiones. Fue desarrollado para ser manejado con Google Earth (originalmente Keyhole antes de ser adquirido por Google) y su gramática contiene muchas similitudes con la de GML.

Las fuentes de datos KML pueden ser estáticas o dinámicas
* **estática**: fichero servido a través de un servidor de aplicaciones
* **dinámica**: servicio que genera el KML al vuelo

Hay varias formas de añadir capas KML en el API:

1.- En el constructor del mapa:
``` javascript 
const mapajs = IDEE.map({
	  container:"map",
          controls: ['backgroundlayers'],
          projection: 'EPSG:3857*m',
          layers: ['KML*Delegaciones IGN*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*false']
});
```
2.- Mediante los métodos addKML/addLayers:
``` javascript

//modo objeto
const kml = new IDEE.layer.KML({
                url: 'https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml',
                name: "capaKML",
                extract: true
}); 
mapajs.addKML(kml);

//modo cadena
mapajs.addKML('KML*Delegaciones IGN*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*false');
```
Los parametros indicados corresponden a:
* **url**: url del fichero o servicio -> https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml
* **layers**: permite filtrar el fichero KML por nombre de carpetas (las distintas capas que tiene configurado el archivo)
* **name**: nombre de la capa que aparecerá en el selector de capa
* **maxExtent**: Restringe la visibilidad de la capa a una extensión.  
  > *  No disponible para la implementación de CesiumJS. 
* **legend**: Nombre asociado en el árbol de contenidos, si usamos uno.
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario. 
  > *  No disponible para la implementación de CesiumJS. 
* **visibility**: Define si la capa es visible o no.
* **label**: Etiquetado.
* **removeFolderChildren**: _opcional_ Oculta las carpetas descendientes de las carpetas filtradas, por defecto false.
* **infoEventType**: _Opcional_ Parametriza el método de activación del popup para obtener la información de una feature ('click' / 'hover'), por defecto 'click'.
* **extract**: _Opcional_ Activa la consulta por clic en el objeto geográfico, por defecto _verdadero_.
  * Las capas KML cuentan con métodos get y set para modificar el extract.
```javascript
capa.extract = true; // activa consulta
capa.extract = false; // desactiva consulta
console.log(capa.extract); // muestra el estado de la propiedad
```
* **template**: _Opcional_ Plantilla que se mostrará al consultar un objeto geográfico.
  * Las capas KML cuentan con métodos get y set para modificar el template.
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

* **options**: Parámetros que se pasarán a la implementación.
  * scaleLabel: Tamaño del etiquetado.
  * style: Define el estilo de la capa.
  * predefinedStyles: Estilos predefinidos para la capa, aparecen en el selector de capas "LayerSwitcher" para cambiar el estilo de la capa.
  * minZoom: Zoom mínimo aplicable a la capa.
    > * No disponible para la implementación de CesiumJS. 
  * maxZoom: Zoom máximo aplicable a la capa. 
    > * No disponible para la implementación de CesiumJS. 
  * displayInLayerSwitcher. Indica si la capa se muestra en el selector de capas.
  * opacity. Opacidad de capa, por defecto 1.
  * minScale: Escala mínima.
  * maxScale: Escala máxima.
  * extractStyles. Extrae estilos del KML.
  * height: Define la altura del objeto geográfico. Puede ser un número o una propiedad.
   > *  Si se define la altura será constante para todos los puntos de los objetos geográficos de la fuente de datos.
   > *  Sólo disponible para geometrías poligonales.
   > *  Sólo disponible para la implementación de CesiumJS.
  * clampToGround: Define si el objeto geográfico se debe ajustar al suelo, por defecto falso.
   > *  Si se indica este parámetro el parámetro height se obviará.
   > *  Sólo disponible para la implementación de CesiumJS.
* **vendorOptions**: Opciones para la biblioteca base (el código se envía directamente a la librería base para ejecutar la funcionalidad). Ejemplo vendorOptions:
```javascript
new IDEE.layer.KML({}, {
  minZoom: 5,
}, {
  source: new olsource.Vector({
    format: new ol.format.KML(),
    url: 'https://www.ign.es/resources/CaminoDeSantiago_PRE/rutas/04/04-Via%20de%20la%20Plata%20-%20Camino%20Moz%C3%A1rabe%20a%20Santiago.kml',
  }),
});
```
### Ejemplo completo de creación de capa KML:
``` javascript
const delegaciones = new IDEE.layer.KML({
  url: 'https://www.ign.es/web/resources/delegaciones/DelegacionesIGN-APICNIG.kml',
  name: "capaKML",
}, {
  visibility: true, // muestra la capa visible,
  maxZoom: 10, // zoom máximo aplicable a la capa
}, {
  opacity: 0.5   // aplica un opacidad a la capa
});
```
Los métodos de mapa _getKML(layer)_ y _removeKML(layer)_ permiten gestionar las capas KML existentes.  

**Simbologia**  

Algunas indicaciones respecto a la simbología de los KML:  
* Si la capa es puntual y dispone de simbología que usa imágenes externas, en el mapa se mostrarán las imágenes con su tamaño real. Puede reducirse o ampliarse definiendo un 'scale' en su estilo asociado.  
* Cada elemento de la capa KML se etiqueta por defecto con el valor de su atributo 'name'. Se puede modificar el estilo del etiquetado mediante un 'LabelStyle'. Para eliminarlo por completo, basta con especificar un scale 0.  


Ejemplo de estilo que reduce a la mitad el tamaño del icono, y elimina el etiquetado.  
```XML
<Style id="estilo1">
 <IconStyle>
  <scale>0.5</scale>
  <Icon>
    <href>url_imagen.png</href>
  </Icon>
 </IconStyle>
 <LabelStyle>
   <scale>0</scale>
 </LabelStyle>
</Style>
```

**Ejemplo funcional**
* [Carga de una capa vectorial de formato KML](https://componentes.idee.es/GaleriaEjemplos_API-IDEE/ejemplos/Capas_KML.html)
