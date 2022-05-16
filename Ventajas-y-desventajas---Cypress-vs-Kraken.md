## Cypress

### Ventajas
* Se puede ejecutar headless lo que implica que no gasta tanto recursos al  ejecutarse
* Hay mas documentación sobre esta herramienta
* Viene integrado con funciones para validar
### Desventajas
* No se pueden ejecutar pruebas en paralelo
* No se pueden realizar pruebas sobre dispositivos moviles
* No permite buscar un elemente usando un xpath

## Kraken 

### Ventajas
* Permite hacer pruebas de manera paralela o secuencial
* Al realizar la descripción de las pruebas en lenguaje natural es más sencillo que la prueba sea entendida.
* Se pueden hacer pruebas en dispostivos moviles
* Se puede buscar un elemento usando ya sea xpath o el selector de css

### Desventajas
* Es difícil de instalar
* Al realizar las pruebas con Kraken se genera muchos archivos temporales y la cantidad es significativa, consumiendo gran cantidad de memoria de almacenamiento
* Consume mas recursos al realizar pruebas
* No hay mucha documentación sobre esta herramienta
* Cuando se quiere realizar pruebas de regresión al ser en paralelo esto puede afectar cuando se haga la comparación debido a que una feature puede afectar una screenshot agregando informacion adicional en la pantalla
