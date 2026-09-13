# Pruebas de Sistema (HTTP) y Contract Testing (Pact)

## HTTP — `RegistryControllerIT`

| Método | Entrada | HTTP | Body |
|---|---|---|---|
| `shouldRegisterValidPerson` | id=100, edad=30, viva | 200 | `VALID` |
| `shouldReturnDuplicatedWhenIdAlreadyRegistered` | id=101 registrado dos veces | 200 | `DUPLICATED` |
| `shouldReturnUnderageWhenPersonIsMinor` | id=102, edad=17 | 200 | `UNDERAGE` |
| `shouldReturnDeadWhenPersonIsNotAlive` | id=103, `alive=false` | 200 | `DEAD` |
| `shouldReturnBadRequestWhenGenderIsNotValid` | `gender="X"` | 400 | `INVALID_INPUT` |
| `shouldReturnInvalidAgeWhenAgeIsImpossible` | id=105, edad=121 | 200 | `INVALID_AGE` |
| `shouldReturnInvalidWhenIdIsNotPositive` | id=0 | 200 | `INVALID` |
| `shouldReturnBadRequestWhenJsonIsMalformed` | JSON con llave sin cerrar | 400 | `MALFORMED_JSON` |
| `shouldReturnValidationErrorWhenGenderIsMissing` | sin campo `gender` | 422 | `VALIDATION_ERROR` |
| `shouldReturnValidationErrorWhenNameIsBlank` | `name=""` | 422 | `VALIDATION_ERROR` |

## Contract testing con Pact

### Consumidor — `CertificadoServicePactTest`

| Interacción | `given` (estado) | Entrada | Respuesta declarada | Assert del consumidor |
|---|---|---|---|---|
| `votanteValido` | sin votante id=900 | id=900, edad=30 | 200 `VALID` | `emitirCertificado(...)` = `"CERT-900"` |
| `votanteDuplicado` | ya existe id=901 | id=901, edad=40 | 200 `DUPLICATED` | certificado = `null` |
| `votanteMenorDeEdad` | sin votante id=902 | id=902, edad=17 | 200 `UNDERAGE` | certificado = `null` |

### Proveedor — `RegistraduriaProviderPactIT`

Lee el pacto de `target/pacts/` y reproduce las 3 interacciones contra la aplicación real
levantada (`@SpringBootTest(RANDOM_PORT)`), sin que el consumidor se levante nunca. Cada `given`
tiene su `@State` correspondiente (`sinVotante900`, `conVotante901`, `sinVotante902`), responsable
de dejar la base de datos en el estado que esa interacción necesita.
