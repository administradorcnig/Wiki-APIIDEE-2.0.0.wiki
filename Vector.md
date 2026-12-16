Las capas de tipo Vector son la base de todas las fuentes de datos vectoriales vectoriales, de esta capa heredan todas las capas vectoriales de la API-IDEE.
```JavaScript
const capaVectorial = new IDEE.layer.Vector({ 
      name: 'capaVectorial',
      legend: 'Capa Vector'
});
```
Para añadir los objetos geográficos (features) a la capa, se tienen que crear con [IDEE.Feature](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/features) e incluirlo a la capa utilizando el método ```addFeatures()```. 
```JavaScript
// Creamos feature
const feature= new IDEE.Feature("featurePrueba002", {
                  "type": "Feature",
                  "id": "prueba_pol_wfst.1985",
                  "geometry": {
                    "type": "Polygon",
                    "coordinates": [
                        [
                          [263770.72265536943,4085361.4590256726],
                          [230910.00600234355,4031901.3328427672],
                          [288293.77947248437,4017678.0840030923],
                          [263770.72265536943,4085361.4590256726]
                        ]
                      ]
                  },
                  "geometry_name": "geometry",
                  "properties": {
                    "cod_ine_municipio": "41091", 
                    "cod_ine_provincia": "-", 
                    "area": 1234,
                    "perimetro": 345, 
                    "cod_ine_comunidad": "-",
                    "nombre": "feature2",
                    "nom_provincia": "Cádiz",
                    "alias": "f2",
                    "nom_ccaa": "Andalucía"
                  }
              });
// lo añadimos a la capa
capaVectorial.addFeatures([feature])
```
 ⚠️  El parámetro extract en las capas vectoriales activa la consulta por clic en el objeto geográfico.

 ⚠️  Las capas Vector deben de estar previamente cargadas en el mapa antes de añadir los objetos geográficos.

 ⚠️  El Sistema de Coordenadas de Referencia del mapa determina el sistema utilizado para la visualización de los objetos geográficos, cuyas geometrías pueden estar definidas en un SCR diferente. Cuando ambos sistemas no coinciden, es necesario realizar la correspondiente transformación de coordenadas.

Parámetros:
* **name**: nombre de la capa.
* **legend**: leyenda de la capa.
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario. 
  > * No disponible para la implementación de CesiumJS. 
* **maxExtent**: Restringe la visibilidad de la capa a una extensión.
* **infoEventType**: _Opcional_ Parametriza el método de activación del popup para obtener la información de una feature ('click' / 'hover'), por defecto 'click'.
* **extract**: _Opcional_ Activa la consulta por clic en el objeto geográfico, por defecto _verdadero_.
  * Las capas Vector cuentan con métodos get y set para modificar el extract.
```javascript
capa.extract = true; // activa consulta
capa.extract = false; // desactiva consulta
console.log(capa.extract); // muestra el estado de la propiedad
```
* **template**: _Opcional_ Plantilla que se mostrará al consultar un objeto geográfico.
  * Las capas Vector cuentan con métodos get y set para modificar el template.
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
  * style. Define el estilo de la capa.
  * predefinedStyles: Estilos predefinidos para la capa, aparecen en el selector de capas "LayerSwitcher" para cambiar el estilo de la capa.
  * minZoom. Zoom mínimo aplicable a la capa.
      > * No disponible para la implementación de CesiumJS. 
  * maxZoom. Zoom máximo aplicable a la capa.
      > * No disponible para la implementación de CesiumJS. 
  * visibility. Define si la capa es visible o no. Verdadero por defecto.
  * displayInLayerSwitcher. Indica si la capa se muestra en el selector de capas.
  * opacity. Opacidad de capa, por defecto 1.
  * minScale: Escala mínima.
  * maxScale: Escala máxima.
  * height: Define la altura del objeto geográfico. Puede ser un número o una propiedad.
   > *  Si se define la altura será constante para todos los puntos de los objetos geográficos de la fuente de datos.
   > *  Sólo disponible para geometrías poligonales.
   > *  Sólo disponible para la implementación de CesiumJS.
  * clampToGround: Define si el objeto geográfico se debe ajustar al suelo, por defecto falso.
   > *  Si se indica este parámetro el parámetro height se obviará.
   > *  Sólo disponible para la implementación de CesiumJS.

### Ejemplo completo de creación de capa Vector:
```javascript
const capaVectorial = new IDEE.layer.Vector({
  name: 'capaVectorial'
}, {
  // aplica un estilo a la capa
  style: new IDEE.style.Generic({point: {
    radius: 5,
    fill: {
      color: 'red'
    }
  }}),
  minZoom: 10 // zoom mínimo aplicable a la capa
});
```
Ejemplo:
- [Carga de una capa vectorial](https://componentes.idee.es/GaleriaEjemplos_API-IDEE/ejemplos/Capas_vector.html)
