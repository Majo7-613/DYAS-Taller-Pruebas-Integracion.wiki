# Registraduría — Taller de Pruebas de Integración y Sistema

## Dominio

Este taller implementa una **Registraduría** simplificada: un servicio que recibe los datos de
una persona y decide si puede registrarse como votante. El caso de uso central es
`Registry.registerVoter(Person p)`, que aplica las siguientes reglas de negocio, en este orden:

1. Persona nula, o `id <= 0` → `INVALID`
2. Persona fallecida (`alive = false`) → `DEAD`
3. Edad imposible (`age < 0` o `age > 120`) → `INVALID_AGE`
4. Edad menor a 18 → `UNDERAGE`
5. Si el `id` ya existe en la base de datos → `DUPLICATED`
6. En cualquier otro caso, se guarda el votante → `VALID`

El orden importa: una edad imposible (`-1`) se descarta **antes** de preguntar si es menor de
edad, para no confundir un dato mal capturado con un menor real.

## Propósito del taller

Diseñar, implementar y ejecutar **pruebas de integración** y **pruebas de sistema** sobre esta
aplicación, usando JUnit, Mockito, H2, Testcontainers, Spring Boot Test y Pact, dentro de una
arquitectura limpia (`domain`, `application`, `infrastructure`, `delivery`).

## Integrante

María José Almanza Caviedes — mariaalmca@unisabana.edu.co

## Cómo ejecutar

```bash
cd registraduria
mvn test      # solo unitarias (Surefire): *Test.java
mvn verify    # unitarias + integración + sistema (Surefire + Failsafe): *Test.java + *IT.java
```

`RegistryRepositoryPostgresIT` (Testcontainers) requiere Docker corriendo; si Docker no está
disponible, esa clase se **salta** limpiamente (`@EnabledIf`), no falla el build.

---

## Tabla de contenidos

Orden sugerido de lectura:

1. [[Tipos-de-pruebas]] — diferencia entre unitarias, integración, sistema y contrato (Pact).
2. [[Arquitectura-limpia]] — capas del proyecto y por qué permiten sustituir colaboradores.
3. [[Pruebas-de-Integracion]] — `RegistryIT` (H2) y `RegistryRepositoryPostgresIT` (Testcontainers).
4. [[Pruebas-con-Mockito]] — `RegistryWithMockTest`, comparación con `RegistryIT`.
5. [[Pruebas-de-Sistema]] — `RegistryControllerIT` (HTTP) y contract testing con Pact.
6. [[Matriz-de-pruebas]] — tabla completa de casos, entradas y test que los valida.
7. [[Defectos-y-Diseno]] — los 2 defectos reales encontrados y decisiones de diseño tomadas.
8. [[Resultados-cobertura]] — cobertura JaCoCo combinada y por qué no llega (ni debe) al 100%.
9. [[Reflexion]] — reflexión final del taller.
10. [[Conclusiones]] — cierre.

El detalle línea a línea de cada defecto (entrada, esperado/obtenido, evidencia de log) vive en
[`defectos.md`](../defectos.md) en la raíz del repositorio, no en el Wiki.
