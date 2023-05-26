# Reporte de micro optimizaciones y perfilamiento 

Para esta última iteración, las Funcionalidades: Crear artista, Asociar canción a album y asociar album a artista, no cuentan con información previa a la implementación de las micro-optimizaciones debido a que su desarrollo fue realizado con la base del sprint anterior y se construyeron teniendo en cuenta estas practicas.

## Pruebas realizadas: 

* Consultar listado de albumes
* Consultar detalle de album
* Consultar listado de artistas
* Consultar detalle de album
* Crear nuevo album
* Crear nuevo artista
* Asociar cancion a album
* Asociar album a artista

## Resultados

* [antes](ReporteS2)
* [después](Despues_s3)

### Conclusiones Uso de CPU

Las micro-optimizaciones aplicadas durante el sprint 2 sumado al manejo de cache para el sprint 3, permitieron mejorar el uso de CPU en todos los componentes de la aplicación de igual forma esto permitió solucionar el problema de carga de imágenes que afectaba el performance de la app, logrando luego de esta aplicación una mayor velocidad en la ejecución de las historias de usuario, lo que permite confirmar, que las buenas practicas de programación, la refactorización y limpieza del código sumado al uso de procesamiento en paralelo por medio de corutinas, ayuda a mejorar el desempeño de la aplicación. 

a continuación, el resumen de los resultados 

| HU  | antes  | después  |
|---|---|---|
| listar albumes  | 10%  | 6% |
| detalle album  | 8%  | 8% |
| listar artistas  | 10%  | 7%  |
| detalle artistas  | 8%  | 3% |
| crear album  | 12%  | 9%  |
| crear artista  | -  | 11%  |
| asociar canción a album  | -  | 11%  |
| asociar album a artista  | -  | 8%  |

### Conclusiones uso de memoria
Las micro-optimizaciones aplicadas durante el sprint 2 sumado al manejo de cache en el sprint 3, permitieron mejorar el uso de memoria en todos los componentes de la aplicación evitando las constantes llamadas a red de los diferentes servicios de BackEnd y reutilizando las respuestas previas, lo que permite confirmar, que las buenas practicas de programación, evitar generar las referencias fuertes por medio de variables, la reducción del uso de ciclos for por mecanismos de mapping iterables y el uso de cache son practicas amigables con la memoria.

| HU  | antes  | después  |
|---|---|---|
| listar albumes  | 99.8MB  | 65MB  |
| detalle album  | 101.4MB  | 95MB |
| listar artistas  | 104.8MB | 105MB  |
| detalle artistas  | 106.2MB  | 108MB |
| crear album  | 112.1MB  | 109MB |
| crear artista  | -  | 88MB  |
| asociar canción a album  | -  | 100MB  |
| asociar album a artista  | -  | 117MB  |
 



