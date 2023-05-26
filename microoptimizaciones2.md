## Ajustes y buenas practicas 

### Las practicas implementadas durante el sprint anterior no hacen parte del detalle de esta página, para consultarlas por favor diríjase a [Micro optimizaciones Sprint 2](microoptimizaciones)


* Se utilizó memoria caché para almacenar temporalmente las imágenes y las respuestas de las peticiones, permitiendo un acceso más rápido en futuras solicitudes. Como resultado, se redujo la carga en el servidor y se mejoró el rendimiento general de la aplicación. Además, al disminuir la cantidad de solicitudes de red, se logró reducir el consumo de datos y mejorar la experiencia del usuario al cargar contenido de manera más eficiente.

* Se ajustaron los tipos de variables de "var" a "val", estableciendo que el valor no cambiará después de su asignación inicial. Esta modificación promovió la inmutabilidad en el código, lo cual brindó beneficios en términos de claridad, seguridad y rendimiento. Al utilizar variables inmutables, se evitó la posibilidad de cambios accidentales o inesperados en los datos, lo que facilitó el razonamiento sobre el comportamiento del programa y ayudó en la detección de errores.

* Se removieron los comentarios para reducir el tamaño del APK resultante. Aunque los comentarios son útiles para explicar el código y hacerlo más legible para los desarrolladores, en la fase final del desarrollo se decidió eliminarlos. Esta acción permitió reducir el tamaño del archivo APK, lo cual tiene beneficios al descargar e instalar la aplicación más rápidamente en los dispositivos de los usuarios. Además, se mejoró la experiencia de instalación y se redujo el consumo de datos.

* Se aplicaron las recomendaciones sugeridas por Lint, una herramienta de análisis de código estática. Siguiendo estas recomendaciones, se mejoró la calidad del código y se logró una mayor consistencia en el proyecto. Esto resultó en un código más limpio, menos propenso a errores y más fácil de mantener en el futuro. Al realizar estas acciones, se pudo aprovechar al máximo las capacidades de Lint para identificar y corregir posibles problemas y prácticas de codificación no óptimas en el código fuente.

## Evidencias

* Se adiciono el uso de memoria cache para las imágenes y las peticiones.
![1](https://github.com/Miltonbel/misomobile2023/assets/111300656/7f2fb84b-b889-4a55-97c4-be424e853de9)
![image](https://github.com/Miltonbel/misomobile2023/assets/111300656/671a1135-2742-4a1c-afd1-728949fc5f46)


* Se ajustaron tipos de variables var por val.
![image](https://github.com/Miltonbel/misomobile2023/assets/111078997/51fbde47-936d-43dd-ad8e-c94558a99111)

* Se removieron los comentarios para reducir el tamaño del APK.
![image](https://github.com/Miltonbel/misomobile2023/assets/111078997/26b78c47-c898-4fc9-82db-e90b78a2de60)

* Se realizaron recomendaciones sugeridas por Lint.
![image](https://github.com/Miltonbel/misomobile2023/assets/111078997/b79eedef-ae55-4d67-a877-7f2a4bf79830)




