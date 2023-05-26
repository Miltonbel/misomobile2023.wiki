# Reporte de micro optimizaciones y perfilamiento 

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

Las micro-optimizaciones aplicadas, permitieron mejorar el uso de CPU en todos los componentes de la aplicación, lo que permite confirmar, que las buenas practicas de programación, la refactorización y limpieza del código sumado al uso de procesamiento en paralelo por medio de corutinas, ayuda a mejorar el desempeño de la aplicación. 

a continuación, el resumen de los resultados 

| HU  | antes  | después  |
|---|---|---|
| listar albumes  | 10%  | %  |
| detalle album  | 8%  | % |
| listar artistas  | 10%  | %  |
| detalle artistas  | 8%  | % |
| crear album  | 12%  | %  |
| crear artista  | -  | %  |
| asociar canción a album  | -  | %  |
| asociar album a artista  | -  | %  |

### Conclusiones uso de memoria
Las micro-optimizaciones aplicadas, permitieron mejorar el uso de memoria en todos los componentes de la aplicación, lo que permite confirmar, que las buenas practicas de programación, evitar generar las referencias fuertes por medio de variables y la reducción del uso de ciclos for por mecanismos de mapping iterables, son amigables con la memoria.

| HU  | antes  | después  |
|---|---|---|
| listar albumes  | 99.8MB  | MB  |
| detalle album  | 101.4MB  | MB |
| listar artistas  | 104.8MB | MB  |
| detalle artistas  | 106.2MB  | MB |
| crear album  | 112.1MB  | MB |
| crear artista  | -  | MB  |
| asociar canción a album  | -  | MB  |
| asociar album a artista  | -  | MB  |
 



