# Comparador de fichas técnicas — Automotor.pe

Sitio estático publicado del comparador de vehículos nuevos de Automotor.pe.

**En vivo:** <https://llegastian11.github.io/automotor-comparador/>

Este repositorio contiene **sólo el build publicado**: `index.html` y `assets/`.
No incluye el código fuente.

## Probarlo en local

Son archivos estáticos: no hace falta instalar dependencias.

```bash
git clone https://github.com/llegastian11/automotor-comparador.git
cd automotor-comparador
python3 -m http.server 8080 --directory ..
```

Abre <http://localhost:8080/automotor-comparador/>. La URL lleva el nombre de la
carpeta porque el sitio está compilado con esa ruta base.

Dan igual la versión de Python y el sistema operativo: sirve cualquier servidor
de archivos estáticos. Lo único necesario es conservar la carpeta
`automotor-comparador` en la URL.

## Qué hace

- Compara de 2 a 4 versiones: resumen, dimensiones, rendimiento, seguridad,
  equipamiento y precio.
- Filtra por categoría (SUV, pickup, sedán, hatchback…) y por presupuesto.
- Sugiere versiones rivales de la misma categoría.
- Genera y descarga la comparativa en PDF.

## Qué no incluye

- El código fuente, las pruebas y el pipeline de extracción de fichas.
- El panel de administración: la ruta `/admin` existe en el bundle, pero
  necesita un backend que no se publica, así que no funciona en esta copia.
- Datos de mercado.

## Sobre las publicaciones

`assets/` se genera al compilar el proyecto fuente: el nombre de cada archivo
lleva un hash y se reemplaza en cada versión. **No edites el build a mano**,
porque cualquier cambio se pierde en la siguiente publicación.

Si encuentras un error o quieres proponer una mejora, abre un issue indicando
qué versiones comparabas y qué dato no coincide con su ficha.

## Datos

Las fichas y los precios salen de las fichas técnicas oficiales de cada marca.
Un dato que la ficha no declara se muestra como «No declarado en la ficha»: no
se supone ni se completa.
