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

* [antes](profileS2)
* [después](Despues_s2)

### Conclusiones Uso de CPU

Las micro-optimizaciones aplicadas, permitieron mejorar el uso de CPU en todos los componentes de la aplicación, lo que permite confirmar, que las buenas practicas de programación, la refactorización y limpieza del código sumado al uso de procesamiento en paralelo por medio de corutinas, ayuda a mejorar el desempeño de la aplicación. 

a continuación, el resumen de los resultados 

| HU  | antes  | después  |
|---|---|---|
| listar albumes  | 80%  | 10%  |
| detalle album  | 28%  | 8% |
| listar artistas  | 34%  | 10%  |
| detalle artistas  | 28%  | 8% |
| crear album  | 48%  | 12%  |

### Conclusiones uso de memoria
Las micro-optimizaciones aplicadas, permitieron mejorar el uso de memoria en todos los componentes de la aplicación, lo que permite confirmar, que las buenas practicas de programación, evitar generar las referencias fuertes por medio de variables y la reducción del uso de ciclos for por mecanismos de mapping iterables, son amigables con la memoria.

| HU  | antes  | después  |
|---|---|---|
| listar albumes  | 107MB  | 99.8MB  |
| detalle album  | 108MB  | 101.4MB |
| listar artistas  | 115.4MB | 104.8MB  |
| detalle artistas  | 115.1MB  | 106.2MB |
| crear album  | 128MB  | 112.1MB | 



