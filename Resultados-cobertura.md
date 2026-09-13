# Resultados — Cobertura (JaCoCo)

## Cómo se generó el número combinado

El `pom.xml` original ya declaraba `prepare-agent` / `report` (unitarias, Surefire) y
`prepare-agent-integration` / `report-integration` (integración/sistema, Failsafe), pero eso
produce dos reportes separados (`target/site/jacoco/index.html` y
`target/site/jacoco-it/index.html`), no un número global real. Se agregaron dos ejecuciones más:

- `jacoco:merge` — fusiona `jacoco.exec` (unitarias) y `jacoco-it.exec` (integración/sistema) en
  `jacoco-merged.exec`.
- `jacoco:report` sobre ese archivo fusionado — genera `target/site/jacoco-merged/index.html`,
  el reporte **combinado** real que exige la rúbrica.

## Cobertura global (con `mvn clean verify`, sin Docker)

| Paquete | Cobertura de instrucciones |
|---|---|
| **Total** | **82 %** |
| `application.usecase` (`Registry`, `RegistryPersistenceException`) | 100 % |
| `certificados` (`CertificadoService`, `RegistraduriaClient`) | 100 % |
| `config` (`RegistryConfig`) | 100 % |
| `domain.model` (`Person`, `Gender`, `RegisterResult`) | 96 % |
| `delivery.rest` (`RegistryController`, `RegistryExceptionHandler`) | 89 % |
| `domain.model.rq` (`PersonDTO`) | 100 % (tras eliminar un constructor sin usar, ver abajo) |
| `infrastructure.persistence` (`RegistryRepository`, `RegistryRecord`) | 56 % |
| `edu.unisabana.tyvs.registry` (`RegistryApplication`) | 37 % |


## Clases que no se pudieron cubrir por completo, y por qué

- **`RegistryApplication` (37 %)**: su único contenido es `main(String[] args)`, que arranca el
  servidor real. Las pruebas `@SpringBootTest` construyen el contexto de Spring a partir de la
  clase anotada con `@SpringBootConfiguration`, pero no llaman literalmente a `main(...)` — hacerlo
  levantaría un segundo servidor fuera del control de la prueba. Es el caso típico de clase de
  arranque que ninguna suite de pruebas debería forzar a cubrir artificialmente.

- **`RegistryRepository` / `infrastructure.persistence` (56 %)**: el código no cubierto es,
  sobre todo, la rama de `rollback()` en `save()` (solo se ejecuta si el `INSERT` falla a mitad
  de una transacción — un escenario de infraestructura real, difícil de forzar contra H2) y parte
  del camino que solo ejercita `RegistryRepositoryPostgresIT` (por ejemplo, el constructor de
  3 argumentos con usuario/contraseña, y `findById`). **Esta medición se hizo sin Docker
  disponible**, así que `RegistryRepositoryPostgresIT` se saltó (5 pruebas `Skipped`, no
  `Failed`) y ese código quedó sin ejercitar en este reporte. Al correr `mvn clean verify` con
  Docker activo, esa clase sube su cobertura de forma notable porque esas mismas 5 pruebas se
  ejecutan y usan precisamente esas rutas.

