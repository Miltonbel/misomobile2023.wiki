# Diseño de arquitectura 

## Modelo de contexto
![image](https://user-images.githubusercontent.com/111367151/235335482-4601304d-2e28-4dac-9095-c530ee631b0d.png)


## Modelo de componentes
![image](https://user-images.githubusercontent.com/111367151/235334699-63091116-311c-4dca-b9fe-0819aaa763dd.png)

## Modelo de paquetes
![image](https://user-images.githubusercontent.com/111367151/235334707-9e82f283-1fb3-40bd-9ef0-ca63e7e97b03.png)

### Packages
> **com.expamle.vinyls**: Paquete principal donde se aloja toda la aplicación

> **com.example.vinyls.{module_name}**: Aquí se crean los archivos correspondientes a la capa view y viewModel por cada modulo (artist, album, ...) 

> **com.example.vinyls.model**: Aquí se crean todos los componentes de la capa model, en la raiz de este paquete encontramos los repository de cada modulo

> **com.example.vinyls.model.local**: Aquí se crean todos los componentes relacionados a los DAOS de BD y cache

> **com.example.vinyls.model.network**: Aquí se crean todos los componentes relacionados a los ADAPTERS

### Modelo de datos (clases)
![image](https://user-images.githubusercontent.com/111367151/235334804-c592ab77-d3eb-470f-a7c4-72336ef83da2.png)
