---
name: indice
description: "Índice de los 66 formularios de Herencias, testamentos y donaciones — Actas, estatutos y escrituras y Contratos y pactos. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Herencias, testamentos y donaciones — Actas, estatutos y escrituras y Contratos y pactos: índice de formularios

> Plugin `formularios-herencias-y-donaciones-actas-y-contratos` · 66 formularios · normativa revisada el 25-11-2026.

## Qué es

Para las sucesiones: testamentos (también forales), aceptación y renuncia de la herencia, declaración de herederos, partición y división judicial, legítimas, colación, desheredación, albaceas y contadores-partidores, y donaciones.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-herencias-y-donaciones-actas-y-contratos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-herencias-y-donaciones`: Demandas y solicitudes I
- `formularios-herencias-y-donaciones-demandas-2`: Demandas y solicitudes II
- `formularios-herencias-y-donaciones-escritos-y-documentos`: Contestaciones y oposiciones, Recursos, Escritos de trámite y Comunicaciones y cartas

### Contratos, pactos y cláusulas (5)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0418 | Cláusula testamentaria de legado de pensión de alimentos | `clausula-testamentaria-legado-pension-alimentos-civ-0418` |
| CIV-0455 | Contrato por el que se ceden derechos hereditarios | `contrato-ceden-derechos-hereditarios-civ-0455` |
| CIV-0487 | Contrato de compromiso de venta de un tercio indiviso de una herencia | `contrato-compromiso-venta-tercio-indiviso-herencia-civ-0487` |
| CIV-2350 | Contrato de venta de la herencia por los herederos | `contrato-venta-herencia-herederos-civ-2350` |
| CIV-2399 | Contrato privado de cesión onerosa de derechos hereditarios | `contrato-privado-cesion-onerosa-derechos-hereditarios-civ-2399` |
### Estatutos, actas, certificaciones y escrituras (61)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0402 | Testamento con usufructo poderoso según el Derecho civil vasco | `testamento-usufructo-poderoso-segun-derecho-civil-vasco-civ-0402` |
| CIV-0403 | Testamento con poder testatorio según el Derecho civil vasco | `testamento-poder-testatorio-segun-derecho-civil-vasco-civ-0403` |
| CIV-0404 | Testamento otorgado por el comisario según el Derecho civil vasco | `testamento-otorgado-comisario-segun-derecho-civil-vasco-civ-0404` |
| CIV-0405 | Testamento hil buruko según el Derecho civil vasco | `testamento-hil-buruko-segun-derecho-civil-vasco-civ-0405` |
| CIV-0406 | Escritura de adjudicación de la herencia de confianza según el Derecho civil catalán | `escritura-adjudicacion-herencia-confianza-segun-civ-0406` |
| CIV-0407 | Escritura de fiducia colectiva según el Derecho civil aragonés | `escritura-fiducia-colectiva-segun-derecho-civil-civ-0407` |
| CIV-0408 | Escritura de fiducia sucesoria otorgada por un cónyuge según el Derecho civil aragonés | `escritura-fiducia-sucesoria-otorgada-conyuge-segun-civ-0408` |
| CIV-0414 | Escritura de poder especial entre cónyuges para otorgar la partición de herencia | `escritura-poder-especial-entre-conyuges-otorgar-civ-0414` |
| CIV-0417 | Testamento con legado para la educación de un beneficiario | `testamento-legado-educacion-beneficiario-civ-0417` |
| CIV-0420 | Testamento que delega en otro la facultad de mejorar | `testamento-delega-otro-facultad-mejorar-civ-0420` |
| CIV-0421 | Testamento que autoriza al tutor a hacer suyos los frutos de los bienes del tutelado | `testamento-autoriza-tutor-hacer-suyos-frutos-bienes-civ-0421` |
| CIV-0422 | Testamento que excluye a una persona del cargo de tutor | `testamento-excluye-persona-cargo-tutor-civ-0422` |
| CIV-0424 | Testamento con reconocimiento de hijo extramatrimonial | `testamento-reconocimiento-hijo-extramatrimonial-civ-0424` |
| CIV-0425 | Testamento con sustitución fideicomisaria a favor de un hijo o descendiente incapacitado | `testamento-sustitucion-fideicomisaria-favor-hijo-civ-0425` |
| CIV-0426 | Testamento abierto según el Derecho civil navarro | `testamento-abierto-segun-derecho-civil-navarro-civ-0426` |
| CIV-0427 | Acta de depósito de testamento según el Derecho navarro | `acta-deposito-testamento-segun-derecho-navarro-civ-0427` |
| CIV-0428 | Acta de notificación del pago de la legítima en metálico según el Derecho gallego | `acta-notificacion-pago-legitima-metalico-segun-derecho-civ-0428` |
| CIV-0429 | Testamento mancomunado según el Derecho civil gallego | `testamento-mancomunado-segun-derecho-civil-gallego-civ-0429` |
| CIV-0430 | Testamento por comisario según el Derecho civil gallego | `testamento-comisario-segun-derecho-civil-gallego-civ-0430` |
| CIV-0432 | Testamento con mejora de labrar y poseer según el Derecho gallego | `testamento-mejora-labrar-poseer-segun-derecho-gallego-civ-0432` |
| CIV-0433 | Testamento en ejercicio del poder testatorio según el Derecho gallego | `testamento-ejercicio-poder-testatorio-segun-derecho-civ-0433` |
| CIV-0434 | Acta de depósito de pacto de hermandad según el Derecho navarro | `acta-deposito-pacto-hermandad-segun-derecho-navarro-civ-0434` |
| CIV-0435 | Testamento con heredero de confianza según el Derecho navarro | `testamento-heredero-confianza-segun-derecho-navarro-civ-0435` |
| CIV-0438 | Acta de protocolización de testamento cerrado según el Derecho catalán | `acta-protocolizacion-testamento-cerrado-segun-derecho-civ-0438` |
| CIV-0439 | Testamento abierto con fiducia a favor del cónyuge según el Derecho catalán | `testamento-abierto-fiducia-favor-conyuge-segun-derecho-civ-0439` |
| CIV-0441 | Escritura de heredamiento simple según el Derecho catalán | `escritura-heredamiento-simple-segun-derecho-catalan-civ-0441` |
| CIV-0442 | Acta de protocolización instada por el párroco según el Derecho catalán | `acta-protocolizacion-instada-parroco-segun-derecho-civ-0442` |
| CIV-0443 | Capítulos matrimoniales con heredamiento cumulativo según el Derecho catalán | `capitulos-matrimoniales-heredamiento-cumulativo-segun-civ-0443` |
| CIV-0446 | Testamento mancomunado abierto según el Derecho aragonés | `testamento-mancomunado-abierto-segun-derecho-aragones-civ-0446` |
| CIV-0447 | Escritura de institución de heredero a favor de un tercero según el Derecho aragonés | `escritura-institucion-heredero-favor-tercero-segun-civ-0447` |
| CIV-0448 | Escritura de institución recíproca de heredero según el Derecho aragonés | `escritura-institucion-reciproca-heredero-segun-derecho-civ-0448` |
| CIV-0449 | Escritura de revocación de pacto sucesorio según el Derecho aragonés | `escritura-revocacion-pacto-sucesorio-segun-derecho-civ-0449` |
| CIV-0450 | Escritura de institución de heredero de presente según el Derecho aragonés | `escritura-institucion-heredero-presente-segun-derecho-civ-0450` |
| CIV-0452 | Testamento abierto otorgado por quien no tiene legitimarios | `testamento-abierto-otorgado-quien-no-tiene-legitimarios-civ-0452` |
| CIV-0453 | Testamento abierto con usufructo universal y cláusula de sustitución | `testamento-abierto-usufructo-universal-clausula-civ-0453` |
| CIV-0454 | Escritura de poder a un abogado para aceptar una herencia | `escritura-poder-abogado-aceptar-herencia-civ-0454` |
| CIV-0456 | Acta notarial de notoriedad para declarar herederos abintestato | `acta-notarial-notoriedad-declarar-herederos-abintestato-civ-0456` |
| CIV-0457 | Escritura de poder especial para actuaciones sucesorias | `escritura-poder-especial-actuaciones-sucesorias-civ-0457` |
| CIV-0459 | Escritura de renuncia a la herencia por legitimario preterido | `escritura-renuncia-herencia-legitimario-preterido-civ-0459` |
| CIV-0461 | Escritura de entrega del legado al legatario | `escritura-entrega-legado-legatario-civ-0461` |
| CIV-0462 | Testamento con legado, usufructo universal y contador partidor | `testamento-legado-usufructo-universal-contador-partidor-civ-0462` |
| CIV-0463 | Testamento con cláusula de desheredación | `testamento-clausula-desheredacion-civ-0463` |
| CIV-0465 | Testamento abierto con usufructo universal según el Derecho de Baleares | `testamento-abierto-usufructo-universal-segun-derecho-civ-0465` |
| CIV-0472 | Escritura de poder para aceptar herencias | `escritura-poder-aceptar-herencias-civ-0472` |
| CIV-0488 | Acta de comparecencia del contador y de las partes (art. 787.3 LEC) | `acta-comparecencia-contador-partes-art-787-3-lec-civ-0488` |
| CIV-2342 | Escritura de aceptación de la herencia a beneficio de inventario | `escritura-aceptacion-herencia-beneficio-inventario-civ-2342` |
| CIV-2343 | Escritura notarial de aceptación de la herencia | `escritura-notarial-aceptacion-herencia-civ-2343` |
| CIV-2344 | Escritura notarial de renuncia a la herencia | `escritura-notarial-renuncia-herencia-civ-2344` |
| CIV-2345 | Testamento ológrafo escrito y firmado de puño y letra por el testador | `testamento-olografo-escrito-firmado-puno-letra-testador-civ-2345` |
| CIV-2347 | Testamento cerrado otorgado ante notario | `testamento-cerrado-otorgado-ante-notario-civ-2347` |
| CIV-2349 | Escritura de donación onerosa o con carga para el donatario | `escritura-donacion-onerosa-carga-donatario-civ-2349` |
| CIV-2392 | Escritura de aceptación de herencia y adjudicación de los bienes a los herederos | `escritura-aceptacion-herencia-adjudicacion-bienes-civ-2392` |
| CIV-2394 | Testamento abierto que lega al cónyuge el tercio de libre disposición | `testamento-abierto-lega-conyuge-tercio-libre-civ-2394` |
| CIV-2395 | Testamento abierto con sustituciones vulgar y ejemplar de los herederos | `testamento-abierto-sustituciones-vulgar-ejemplar-civ-2395` |
| CIV-2396 | Testamento abierto de persona sin descendientes con sustitución fideicomisaria de residuo | `testamento-abierto-persona-sin-descendientes-civ-2396` |
| CIV-2397 | Escritura de venta de los derechos hereditarios que corresponden al vendedor | `escritura-venta-derechos-hereditarios-corresponden-civ-2397` |
| CIV-2398 | Escritura de aceptación, renuncia y adjudicación de herencia con un heredero con discapacidad | `escritura-aceptacion-renuncia-adjudicacion-herencia-civ-2398` |
| CIV-2401 | Poder especial para aceptar una herencia en nombre del poderdante | `poder-especial-aceptar-herencia-nombre-poderdante-civ-2401` |
| CIV-2402 | Testamento abierto de una persona soltera sin hijos ni legitimarios | `testamento-abierto-persona-soltera-sin-hijos-ni-civ-2402` |
| CIV-2403 | Testamento abierto de matrimonio con hijos menores que nombra contador-partidor y tutor | `testamento-abierto-matrimonio-hijos-menores-nombra-civ-2403` |
| CIV-2404 | Escritura de aceptación y adjudicación de la herencia al viudo y a los hijos | `escritura-aceptacion-adjudicacion-herencia-viudo-hijos-civ-2404` |
