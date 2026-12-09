**DataIDEE** es el tipo de capa de la API para los servicios DataIDEE: servicios [OGC API - Features](https://www.ogc.org/standard/ogcapi-features/) que, además de consultar colecciones de objetos geográficos, permiten editarlas y pueden exigir autenticación.

La capa `IDEE.layer.DataIDEE` admite los mismos parámetros que la capa [OGCAPIFeatures](../wiki/OGCAPIFeatures). Además, añade autenticación por token, filtros CQL2, caché, carga por la extensión visible y edición. Está disponible para las implementaciones de OpenLayers y CesiumJS.

Para visualizar la fuente de datos DataIDEE, se pueden:

1.- Añadir en el constructor del mapa, tanto en modo cadena como objeto:
``` javascript
// Ejemplo de capas DataIDEE en modo cadena
const mapajs = IDEE.map({
  container: "map",
  center: { x: -965497.2717184591, y: 4166095.580546307 },
  zoom: 5,
  controls: ['backgroundlayers'],
  layers: ["DataIDEE*Estaciones*https://servidor/data-idee-api/ogc*estaciones*100"]
});
```
2.- O añadiéndolas con el método correspondiente (addDataIDEE o addLayers):
``` javascript
// Ejemplo de capas DataIDEE en modo objeto
const layer = new IDEE.layer.DataIDEE({
  url: 'https://servidor/data-idee-api/ogc',
  name: 'estaciones',
  legend: 'Capa DataIDEE',
  limit: 100
});

mapajs.addDataIDEE(layer);

// Obtener las capas DataIDEE del mapa
const capas = mapajs.getDataIDEE();
// Eliminarlas del mapa
mapajs.removeDataIDEE(capas);
```
Donde:
* **url**: url del servicio. Puede ser la raíz del servicio (`https://servidor/data-idee-api/ogc`) o su listado de colecciones (`https://servidor/data-idee-api/ogc/collections`).
* **name**: identificador de la colección en el servidor.
* **legend**: indica el nombre que queremos que aparezca en el árbol de contenidos, si lo hay.
* **isBase**: '_true_' si se quiere definir la capa como capa base, '_false_' en caso contrario.
  > *  No disponible para la implementación de CesiumJS.
* **limit**: límite de objetos geográficos a mostrar en la capa. El servicio puede aplicar su propio máximo por petición.
* **bbox**: filtro para mostrar los resultados de un bbox específico, en coordenadas geográficas (CRS84): `[minLon, minLat, maxLon, maxLat]`.
  > *  Si se activa la opción _bboxStrategy_, se ignora y se usa la extensión visible del mapa.
* **format**: formato de respuesta de los objetos geográficos (parámetro `f` de la petición). Si se omite, se usa el formato predeterminado del servicio.
* **offset**: determina desde qué número comenzará a leer los objetos geográficos.
* **id**: filtro por ID para un objeto geográfico. La capa carga solo ese objeto y no aplica los filtros.
* **maxExtent**: Restringe la visibilidad de la capa a una extensión.
  > *  No disponible para la implementación de CesiumJS.
* **conditional**: filtro de condiciones literales. Cada par `atributo: valor` del objeto se añade a la petición como parámetro, por ejemplo `{ tipo: 'meteorologica' }`.
* **infoEventType**: _Opcional_ Parametriza el método de activación del popup para obtener la información de un objeto geográfico ('click' / 'hover'), por defecto 'click'.
* **extract**: _Opcional_ Activa la consulta por clic en el objeto geográfico, por defecto _verdadero_.
  * Las capas DataIDEE cuentan con métodos get y set para modificar el extract.
```javascript
capa.extract = true; // activa consulta
capa.extract = false; // desactiva consulta
console.log(capa.extract); // muestra el estado de la propiedad
```
* **template**: _Opcional_ Plantilla que se mostrará al consultar un objeto geográfico.
  * Las capas DataIDEE cuentan con métodos get y set para modificar el template.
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

> :bulb: Las capas DataIDEE también cuentan con métodos get y set para _name_, _limit_, _bbox_, _format_, _offset_, _id_ y _conditional_. El nuevo valor se usa en la siguiente carga; para cargarlo en ese momento, se llama a `capa.refresh()`.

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
  * height: Define la altura del objeto geográfico. Puede ser un número o una propiedad.
   > *  Si se define la altura será constante para todos los puntos de los objetos geográficos de la fuente de datos.
   > *  Sólo disponible para geometrías poligonales.
   > *  Sólo disponible para la implementación de CesiumJS.
  * clampToGround: Define si el objeto geográfico se debe ajustar al suelo. Si las coordenadas son 3D, por defecto es falso; en caso contrario, verdadero.
   > *  Si se indica este parámetro el parámetro height se obviará.
   > *  Sólo disponible para la implementación de CesiumJS.
  * cache: Reutiliza las respuestas de peticiones idénticas. Por defecto _false_. Con _true_ guarda hasta 32 respuestas durante 60 segundos, con un máximo de 16 MB. También admite un objeto `{ ttlMs, maxEntries, maxBytes }` para fijar esos valores.
  * bboxStrategy: Carga solo los objetos de la extensión visible del mapa. Por defecto _false_. Ver el apartado «Carga por extensión visible y caché».
  * throttleMs: Intervalo mínimo, en milisegundos, entre el inicio de dos peticiones. Por defecto 0 (desactivado).
  * editingLimits: Límites de la zona de edición: `pageSize`, `maxFeatures`, `maxCoordinates` y `maxBytes`, enteros positivos. Por defecto 1000, 1000, 100000 y 10485760 (10 MB).
  * transactionParameters / transactionHeaders: Parámetros y cabeceras que se añaden a las peticiones de edición (altas, modificaciones y borrados). Son independientes de los parámetros de lectura.
  * dataideeDefaultProperties: Valores iniciales de los atributos en el formulario de altas. Se aplican después de los valores predeterminados del esquema de la colección y antes de lo que escriba el usuario.

* **vendorOpts**: Opciones para la petición de objetos geográficos y para la biblioteca base.
  * filter: Filtro CQL2. Una cadena se envía como `cql2-text` y un objeto, como `cql2-json`. Ver el apartado «Filtros CQL2».
  * filterLang: Fuerza el lenguaje del filtro (`cql2-text` o `cql2-json`).
  * cql: Alias heredado. Se envía como parámetro `filter`, sin indicar el lenguaje.
  * getFeature: Parámetros adicionales de la petición de objetos geográficos. Incluye el token de acceso (`token`), que solo necesitan las colecciones con autenticación. Ver el apartado «Autenticación».
  * tokenLocation: Dónde se envía el token: 'header' (por defecto) o 'query'. Cualquier otro valor produce un error.
  * contextToken: Token de contexto de la plataforma que integra la capa. Ver el apartado «Token de contexto».
  * source: Fuente de la biblioteca base. Con una fuente propia, la capa no admite la edición ni la opción _bboxStrategy_.

Ejemplo vendorOptions:
```javascript
new IDEE.layer.DataIDEE({
  url: 'https://servidor/data-idee-api/ogc',
  name: 'estaciones'
}, {}, {
  filter: { op: '=', args: [{ property: 'tipo' }, 'meteorologica'] },
  filterLang: 'cql2-json',
  getFeature: { token: tokenAutenticacion }
});
```
### Ejemplo completo de creación de capa DataIDEE:
```javascript
const layer = new IDEE.layer.DataIDEE({
  url: 'https://servidor/data-idee-api/ogc',
  name: 'estaciones',
  legend: 'Capa DataIDEE',
  limit: 500
}, {
  // aplica un estilo a la capa
  style: new IDEE.style.Generic({point: {
    fill: {
      color: 'red',
    }
  }}),
  bboxStrategy: true, // carga solo la extensión visible
  cache: true // reutiliza las respuestas durante 60 segundos
}, {
  filter: "tipo = 'meteorologica'", // filtro CQL2 en texto
  getFeature: { token: tokenAutenticacion } // token de acceso, si la colección lo exige
});

mapajs.addDataIDEE(layer);
```

**Filtros CQL2**
La opción _filter_ de vendorOpts admite un filtro [CQL2](https://docs.ogc.org/is/21-065r2/21-065r2.html) en texto o en JSON. La capa lo envía en los parámetros `filter` y `filter-lang` de la petición:

```javascript
// Filtro en texto (cql2-text)
const capaTexto = new IDEE.layer.DataIDEE({
  url: 'https://servidor/data-idee-api/ogc',
  name: 'estaciones'
}, {}, {
  filter: "tipo = 'meteorologica' AND altitud > 1000"
});

// Filtro en JSON (cql2-json)
const capaJSON = new IDEE.layer.DataIDEE({
  url: 'https://servidor/data-idee-api/ogc',
  name: 'estaciones'
}, {}, {
  filter: { op: '=', args: [{ property: 'tipo' }, 'meteorologica'] }
});
```
Con _filterLang_ se indica el lenguaje de forma explícita. Los filtros no se aplican cuando la capa tiene _id_.

**Autenticación**
Las colecciones que exigen autenticación necesitan un token de acceso, que se indica en `vendorOpts.getFeature.token`. Por defecto se envía en la cabecera `Authorization: Bearer <token>`. Con `tokenLocation: 'query'` se envía en la URL como `token=<token>`.

```javascript
const layer = new IDEE.layer.DataIDEE({
  url: 'https://servidor/data-idee-api/ogc',
  name: 'estaciones'
}, {}, {
  getFeature: { token: tokenAutenticacion }
});

layer.getToken(); // devuelve el token configurado
layer.setToken(nuevoToken); // cambia el token, descarta la caché y recarga la capa
layer.setToken(''); // elimina el token

layer.on(IDEE.evt.LOAD_UNAUTHORIZED, (capa) => {
  // el servicio ha rechazado el token
});
```
Si el servicio rechaza la petición (HTTP 401 o 403), la capa queda vacía, lanza el evento `IDEE.evt.LOAD_UNAUTHORIZED` ('load:unauthorized') y muestra un aviso al usuario, una sola vez por token.

> :bulb: El plugin [layerswitcher](../wiki/layerswitcher) permite añadir servicios DataIDEE, iniciar sesión en ellos y aplicar el token a sus capas.

**Token de contexto**
El token de contexto identifica a la plataforma que integra la capa, por ejemplo para dar permisos sobre capas compartidas. Se indica en `vendorOpts.contextToken` con una cadena o con una función. La función se llama en cada petición y puede devolver una cadena, _undefined_ o una promesa de ellas; quien la aporta se encarga de su caché y de su renovación.

* Se envía en la URL como `contextToken=<token>`, solo en las peticiones al mismo origen que el servicio.
* No depende del token de acceso ni de _tokenLocation_.
* Un valor vacío no se envía.
* No se guarda en la caché ni se incluye en la cadena de la API REST.
* Si la función falla, la petición no se hace y la carga termina con el evento `IDEE.evt.LOAD_ERROR`.

```javascript
const layer = new IDEE.layer.DataIDEE({
  url: 'https://servidor/data-idee-api/ogc',
  name: 'estaciones'
}, {}, {
  contextToken: () => obtenerTokenContexto()
});

layer.getContextToken().then((token) => {
  // token que se enviará en la siguiente petición
});
layer.setContextToken('nuevo-token'); // descarta la caché y recarga la capa
```

**Carga por extensión visible y caché**
Con la opción _bboxStrategy_, la capa pide solo los objetos de la extensión visible del mapa:

* Consulta el bbox visible (en CRS84) al terminar cada desplazamiento o zoom y al cambiar el tamaño del mapa.
* Tras cada carga correcta sustituye los objetos anteriores, sin acumular zonas.
* Mientras la capa está oculta no hace peticiones; al mostrarla, carga la zona visible.
* No es compatible con el parámetro _id_ ni con `vendorOpts.source`: en esos casos se produce un error al crear la capa.

Las opciones _throttleMs_ y _cache_ reducen el número de peticiones:

* _throttleMs_ fija el tiempo mínimo entre dos peticiones. Durante la espera solo se conserva la última consulta pendiente.
* Las peticiones idénticas en curso se comparten siempre, con o sin caché.
* _cache_ reutiliza solo las respuestas de peticiones idénticas. La caducidad empieza al recibir la respuesta y no se alarga con los accesos.

```javascript
const layer = new IDEE.layer.DataIDEE({
  url: 'https://servidor/data-idee-api/ogc',
  name: 'estaciones'
}, {
  bboxStrategy: true,
  throttleMs: 500,
  cache: { ttlMs: 30000, maxEntries: 16 }
});

layer.refresh(); // descarga datos nuevos, sin usar la caché, y la renueva
layer.clearCache(); // descarta las respuestas guardadas sin hacer una petición
```

**Errores de carga**
Si una carga falla, la capa lanza el evento `IDEE.evt.LOAD_ERROR` ('load:error') con el error y muestra un aviso al usuario. El aviso aparece una sola vez hasta la siguiente carga correcta, para que no se repita en cada desplazamiento del mapa. El evento se lanza siempre. Las cancelaciones y los rechazos del token no muestran este aviso.

```javascript
layer.on(IDEE.evt.LOAD_ERROR, (error) => {
  // motivo del fallo
});
```

**Edición**
Las capas DataIDEE permiten crear, modificar y borrar objetos geográficos de la colección, en OpenLayers y en CesiumJS. El plugin [vectorsmanagement](../wiki/vectorsmanagement) ofrece esta edición desde el visor. Para editar desde código, la capa dispone de estos métodos:

* **getEditingCapabilities()**: devuelve una promesa con lo que permite la colección: crear (`create`), modificar (`update`) y borrar (`delete`), el método de modificación (`updateMethod`: 'PATCH' o 'PUT'), el esquema de atributos (`schema`) y si el alta exige identificador (`clientAssignedId`).
* **beginEditing({ bbox })**: carga la zona de trabajo `bbox` (en CRS84) y pausa las recargas de la capa. Devuelve una promesa con los objetos de la zona, la sesión de edición (`session`) y `complete: false` si los límites dejaron fuera objetos de la zona. Falla si ya hay una edición en curso o si la colección es de solo lectura.
* **getEditingSession()**: devuelve la sesión de edición activa, o _null_.
* **createFeature(feature, options)**: crea un objeto geográfico GeoJSON en la colección.
* **getEditingFeature(id)**: lee un objeto del servidor para comprobar conflictos antes de guardar.
* **updateFeature(id, feature, method, etag, options)**: modifica un objeto geográfico. _method_ es 'PATCH' o 'PUT'.
* **deleteFeature(id, etag)**: borra un objeto geográfico por su identificador.
* **endEditing(refresh)**: termina la sesión de edición. Con _refresh_ (por defecto _true_) vuelve a cargar la capa.

Además:

* Los permisos se obtienen del registro de la colección en la API de mantenimiento del servicio (`writable`). Si no lo hay, se obtienen del documento OpenAPI y de las clases de conformidad de la colección.
* Si la colección publica `supportsNonAutogeneratedResourceIds: true`, el alta exige un identificador y se hace con PUT `/items/{id}`, después de comprobar que ese identificador no existe. En caso contrario, el alta se hace con POST `/items`.
* La zona de trabajo está limitada por el parámetro _limit_ y por la opción _editingLimits_.
* Con una fuente propia (`vendorOpts.source`), la capa no admite la edición.

```javascript
const capacidades = await layer.getEditingCapabilities();
if (capacidades.create) {
  await layer.beginEditing({ bbox: [-4.0, 40.3, -3.5, 40.6] });
  await layer.createFeature({
    type: 'Feature',
    geometry: { type: 'Point', coordinates: [-3.7, 40.4] },
    properties: { nombre: 'Nueva estación' }
  });
  await layer.endEditing();
}
```

**API REST**
El método `getRestLayer()` devuelve la cadena de la capa para la [API REST](../wiki/5.1.-Parametrización-API-REST), en formato clave=valor. Incluye los filtros (_filter_, _filterLang_ y _cql_), pero nunca las credenciales: ni el token de acceso ni el token de contexto.
 