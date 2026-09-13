# Reflexión final

## ¿Qué capas fueron más difíciles de probar y por qué?

* La capa de infraestructura (`RegistryRepository`) fue la más difícil, no por escribir las pruebas en sí, sino por decidir contra qué motor probarlas. 
* H2 es rápida pero no es PostgreSQL, el mismo `SELECT "name"` resuelve distinto en cada uno porque el estándar SQL no fija a qué caja se pliega un identificador sin comillas. 
* La segunda dificultad fue la capa de entrega (`delivery`): ahí aparecieron los dos defectos reales del taller, y no porque el código "se viera mal" a simple vista, sino porque ninguna prueba anterior ejercitaba el camino de un campo ausente o vacío — un caso que no genera ninguna excepción visible (`name=""` se aceptaba silenciosamente como `VALID`) es más difícil de encontrar que uno que sí falla.

## ¿Qué beneficios se observan al usar mocks frente a H2 o base real?

* Los mocks permiten aislar exactamente la pregunta que se quiere responder sobre si Registry toma la decisión correcta y colabora bien con su puerto, sin que interfieran detalles de SQL, transacciones o arranque de una base de datos.
* Permiten simular escenarios complejos que una base de datos real raramente deja provocar a propósito, como un SQLException a mitad de una operación (shouldWrapPersistenceFailure).
* Presentan la limitación de que siempre responden lo que se les indica, por lo que no detectan errores en la implementación real, como un INSERT mal escrito en RegistryRepository.

## ¿Cómo se mejoraría el diseño de `RegistryController` o `RegistryRepository`?

* En RegistryController, la validación de forma (@NotBlank) y la de negocio (Registry.registerVoter) conviven en dos mecanismos distintos que requirieron coordinación manual para evitar conflictos, dejando id y age fuera de @Valid.
* El uso de un DTO más rico, con un tipo Gender en lugar de un String libre convertido con Gender.valueOf(...) dentro del controlador, movería la conversión y la posible IllegalArgumentException fuera de la lógica de negocio para volverla declarativa.
* En RegistryRepository, la separación de la conexión (getConnection) detrás de un DataSource inyectado, en lugar de construirla desde jdbcUrl, username y password en cada llamado, simplificaría las pruebas y alinearía el código con el manejo habitual de persistencia en Spring.

## ¿Qué se aprendió sobre integración continua al ejecutar las pruebas con Maven y JaCoCo?

* Las afirmaciones sobre que todo pasa y que está probado no equivalen a lo mismo, ya que mvn test reporta éxito sin haber ejecutado pruebas de integración al ignorar los archivos *IT.java por convención de Surefire.
* El mensaje BUILD SUCCESS de un mvn test en este proyecto no ofrece información sobre la ejecución de H2, PostgreSQL, HTTP ni Pact.
* Un porcentaje de cobertura no refleja automáticamente el valor real, pues el pom.xml original generaba dos reportes de JaCoCo separados (unitario e integración) que de forma individual no alcanzaban el 80 % exigido.
* Para obtener la cifra real combinada fue necesario fusionar explícitamente los dos archivos .exec.