###  **API REST**

A continuación se muestran algunos ejemplos construidos con la [API REST](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/5.-API-REST): 

* [Ejemplo 1](https://componentes.idee.es/api-idee/?controls=scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers&center=-118114.81174504594,4397718.761898104&zoom=6&projection=EPSG:3857*m): 

    ```https://componentes.idee.es/api-idee/?controls=scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers&center=-118114.81174504594,4397718.761898104&zoom=6&projection=EPSG:3857*m```

    > - [Controles](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.2.-Controles-básicos-y-opciones): panzoom, scale, scaleline, panzoombar, location, getfeatureinfo, rotate y backgroundlayers.
    > - [Opciones](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.2.-Controles-básicos-y-opciones#Opciones): 
    >     + center=-118114.81174504594,4397718.761898104
    >     + zoom=6
    >     + projection=EPSG:3857*m



* [Ejemplo 2](https://componentes.idee.es/api-idee/?controls=scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers&center=-118114.81174504594,4397718.761898104&zoom=6&projection=EPSG:3857*m&plugins=vectors,measurebar,overviewmap&layers=WMTS*http://wmts-mapa-lidar.idee.es/lidar*EL.GridCoverageDSM*GoogleMapsCompatible*Modelo%20Digital%20de%20Superficies%20LiDAR*true*image/png*true*true*true,WMTS*https://www.ign.es/wmts/ign-base?*IGNBaseTodo*GoogleMapsCompatible*IGNBaseTodo*false*image/png*true*true*true,WMS*Limite%20administrativo*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeBoundary*true*false**1.1.1*true*true*true,WMS*Unidad%20administrativa*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeUnit*true*true**1.3.0*true*true*true,KML*Delegaciones*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*false*false*true&sharemap=https://componentes.idee.es/api-idee/*BR):


    ```https://componentes.idee.es/api-idee/?controls=scale,scaleline,panzoombar,panzoom,location,getfeatureinfo,rotate,backgroundlayers&center=-118114.81174504594,4397718.761898104&zoom=6&projection=EPSG:3857*m&plugins=vectors,measurebar,overviewmap&layers=WMTS*http://wmts-mapa-lidar.idee.es/lidar*EL.GridCoverageDSM*GoogleMapsCompatible*Modelo%20Digital%20de%20Superficies%20LiDAR*true*image/png*true*true*true,WMTS*https://www.ign.es/wmts/ign-base?*IGNBaseTodo*GoogleMapsCompatible*IGNBaseTodo*false*image/png*true*true*true,WMS*Limite%20administrativo*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeBoundary*true*false**1.1.1*true*true*true,WMS*Unidad%20administrativa*http://www.ign.es/wms-inspire/unidades-administrativas?*AU.AdministrativeUnit*true*true**1.3.0*true*true*true,KML*Delegaciones*https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml*false*false*true&sharemap=https://componentes.idee.es/api-idee/*BR```

    > - [Controles](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.2.-Controles-básicos-y-opciones): panzoom, scale, scaleline, panzoombar, location, getfeatureinfo, rotate y backgroundlayers.
    > - [Opciones](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.2.-Controles-básicos-y-opciones#Opciones): 
    >     + center=-118114.81174504594,4397718.761898104
    >     + zoom=6
    >     + projection=EPSG:3857*m    
    > - [Plugins](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.3.-Plugins): [vectors](https://github.com/Desarrollos-IDEE/API-IDEE/blob/master/api-idee-js/src/plugins/vectors/README.md), [measurebar](https://github.com/Desarrollos-IDEE/API-IDEE/blob/master/api-idee-js/src/plugins/measurebar/README.md), [overviewmap](https://github.com/Desarrollos-IDEE/API-IDEE/blob/master/api-idee-js/src/plugins/overviewmap/README.md) y [sharemap](https://github.com/Desarrollos-IDEE/API-IDEE/blob/master/api-idee-js/src/plugins/sharemap/README.md) (sharemap=https://componentes.idee.es/api-idee/*BR).
    > - [Capas](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.1.-Capas): 
    >     + WMTS Mapa LiDAR: https://wmts-mapa-lidar.idee.es/lidar.
    >     + WMTS Mapa base: https://www.ign.es/wmts/ign-base.
    >     + WMS Unidades administrativas: https://www.ign.es/wms-inspire/unidades-administrativas. Capas _AU.AdministrativeBoundary_ y _AU.AdministrativeUnit_.
    >     + Fichero KML Delegaciones IGN-CNIG: https://www.ign.es/web/resources/delegaciones/delegacionesIGN.kml.

### **Parametrización Visualizadores**

* [Ejemplo 3](https://www.ign.es/iberpix/visor/?zoom=14&srs=EPSG:4326&center=-7.1,38.68&layers=WMS*Limite*https://www.ign.es/wms-inspire/unidades-administrativas*AU.AdministrativeBoundary*true*false**1.3.0*true*true*true): Visualizador [IBERPIX](https://www.ign.es/iberpix/visor), que usa la API-IDEE para la construcción de sus mapas.
   
    ```https://www.ign.es/iberpix/visor/?zoom=14&srs=EPSG:4326&center=-7.1,38.68&layers=WMS*Limite*https://www.ign.es/wms-inspire/unidades-administrativas*AU.AdministrativeBoundary*true*false**1.3.0*true*true*true```

    > - [Opciones](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.2.-Controles-básicos-y-opciones#Opciones): 
    >     + center=-7.1,38.68
    >     + zoom=14
    >     + projection=EPSG:4326 
    > - [Capas](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.1.-Capas): 
    >     + WMS Unidades administrativas: https://www.ign.es/wms-inspire/unidades-administrativas. Capa _AU.AdministrativeBoundary_.
    
    En este ejemplo, el usuario especifica unos valores concretos sobre el nivel de zoom, SRS, centro y capas a mostrar en el mapa mediante la [parametrización de visualizadores](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/Parametrizaci%C3%B3n-visualizadores).
    También podemos acceder al visualizador Iberpix sin especificar parámetros. En caso de no indicar parámetros, se tomará los valores por defecto definidos dentro del mismo visualizador.



### **API JavaScript**

A continuación se muestran algunos ejemplos construidos con la API JavaScript:

* [Ejemplo 4](https://componentes.idee.es/api-idee/backimglayer.jsp)


    > * [Plugins](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.3.-Plugins):
    >      - [BackImgLayer](https://github.com/Desarrollos-IDEE/API-IDEE/blob/master/api-idee-js/src/plugins/backimglayer/README.md): new M.plugin.BackImgLayer({...});
    >      - [ShareMap](https://github.com/Desarrollos-IDEE/API-IDEE/blob/master/api-idee-js/src/plugins/sharemap/README.md): M.plugin.ShareMap({...});
    > * [Opciones](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.2.-Controles-básicos-y-opciones#Opciones): 
    >      - zoom:5
    >      - maxZoom:20
    >      - minZoom:4
    >      - center:[-467062.8225, 4683459.6216]

* [Ejemplo 5](https://componentes.idee.es/api-idee/visor.jsp)

    > * [Plugins](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.3.-Plugins):
    >      - [Attributions](https://github.com/Desarrollos-IDEE/API-IDEE/blob/master/api-idee-js/src/plugins/attributions/README.md): new M.plugin.attributions({...});
    >      - [ShareMap](https://github.com/Desarrollos-IDEE/API-IDEE/blob/master/api-idee-js/src/plugins/sharemap/README.md): M.plugin.ShareMap({...});
    >      - [ViewManagement](https://github.com/Desarrollos-IDEE/API-IDEE/blob/master/api-idee-js/src/plugins/viewmanagement/README.md): new M.plugin.ViewManagement({...});
    >      - [MouseSRS](https://github.com/Desarrollos-IDEE/API-IDEE/blob/master/api-idee-js/src/plugins/mousesrs/README.md): M.plugin.MouseSRS({...});
    >      - [TOC](https://github.com/Desarrollos-IDEE/API-IDEE/blob/master/api-idee-js/src/plugins/toc/README.md): M.plugin.TOC({...});
    > * [Controles](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.2.-Controles-básicos-y-opciones): panzoom, scale, scaleline, rotate, location, backgroundlayers y getfeatureinfo.
    > * [Capas](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.1.-Capas):
    >      - [WMS](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/WMS): new M.layer.WMS({...});
    >      - [WMTS](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/WMTS): new M.layer.WMTS({...});
    >      - [KML](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/KML): new M.layer.KML({...});

* [Ejemplo 6](https://componentes.idee.es/api-idee/WebSemantica.jsp)
    > * [Plugins](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.3.-Plugins):
    >      - [Attributions](https://github.com/Desarrollos-IDEE/API-IDEE/blob/master/api-idee-js/src/plugins/attributions/README.md): new M.plugin.Attributions({...});
    >      - [MouseSRS](https://github.com/Desarrollos-IDEE/API-IDEE/blob/master/api-idee-js/src/plugins/mousesrs/README.md): new M.plugin.attributions({...});
    > * [Control](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.2.-Controles-básicos-y-opciones): scale.
    > * [Capas](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/2.1.-Capas):
    >      - [WMTS](https://github.com/Desarrollos-IDEE/API-IDEE/wiki/WMTS): new M.layer.WMTS({...});


### **Más ejemplos**

A través de la [Galería de Ejemplos](https://componentes.idee.es/GaleriaEjemplos_API-IDEE/) se puede acceder a una gran variedad de visualizadores desarrollados con la API-IDEE. La Galería de Ejemplos permite modificar el código html y ejecutarlo, visualizando los resultados. 

La API se encuentra disponible en la siguiente [URL](https://componentes.idee.es/api-idee/).
