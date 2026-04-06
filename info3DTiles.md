# + info sobre servicio 3D Tiles

**3D Tiles** es un formato abierto diseñado para la **transmisión y visualización eficiente de grandes conjuntos de datos geoespaciales 3D heterogéneos**. Fue desarrollado por **CesiumJS** y aprobado como estándar comunitario por el **Open Geospatial Consortium (OGC)**.

Está optimizado para representar datos como:

- Fotogrametría
- Modelos BIM/CAD
- Edificios 3D
- Nubes de puntos
- Entidades instanciadas

---

## 🧬 Características clave

- **Basado en glTF**: Utiliza glTF como formato base para la geometría y texturas.
- **Jerarquía espacial**: Organiza los datos en una estructura de mosaicos (teselas) para permitir el *streaming progresivo*.
- **Interactividad**: Soporta metadatos por entidad para permitir selección, filtrado y estilo dinámico.
- **Escalabilidad**: Diseñado para funcionar desde vistas globales hasta interiores de edificios.
- **Extensible**: Admite extensiones para funcionalidades avanzadas como compresión, estilos, y más.

---

## 📁 Estructura del formato

Un dataset 3D Tiles se compone de:

- `tileset.json`: archivo raíz que define la jerarquía de tiles y sus propiedades.
- Archivos `.b3dm`, `.i3dm`, `.pnts`, `.cmpt`,  etc., que contienen los datos binarios de cada tesela.

### Tipos de teselas:

| Tipo     | Descripción                              |
|----------|------------------------------------------|
| `.b3dm`  | Batched 3D Model (glTF + metadatos)       |
| `.i3dm`  | Instanced 3D Model                        |
| `.pnts`  | Nube de puntos                            |
| `.cmpt`  | Composite tile (combinación de otros tipos) |

---

## 🧰 Usos comunes

- Visualización de ciudades 3D en navegadores web.
- Integración de modelos BIM en entornos SIG.
- Exploración de datos LiDAR o fotogrametría.
- Aplicaciones de simulación y análisis urbano.

---

## 🧪 Herramientas y visualizadores

- [**CesiumJS**: visualizador web con soporte nativo para 3D Tiles.](https://sandcastle.cesium.com/?src=3D%20Tiles%20Inspector.html&label=3D%20Tiles)
- [**3D Tiles Tools**: conjunto de herramientas CLI para generar y manipular tilesets.](https://github.com/CesiumGS/3d-tiles-tools)
- [**Otros recursos**: conjunto de documentación para el uso y creación de 3DTiles](https://github.com/CesiumGS/3d-tiles/blob/main/RESOURCES.md#generators)

---

## 📚 Recursos oficiales

- [Especificación oficial en GitHub](https://github.com/CesiumGS/3d-tiles)
- [Documentación de Cesium sobre 3D Tiles](https://cesium.com/why-cesium/3d-tiles/)
- [Estándar OGC 3D Tiles 1.1](https://docs.ogc.org/cs/22-025r4/22-025r4.html)
---

> 📝 **Nota**: 3D Tiles no es un formato de modelado 3D general, sino una solución especializada para la visualización eficiente de datos espaciales a gran escala.

