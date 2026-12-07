---
name: indice
description: "Índice de los 43 formularios (parte 4 de 8) de escritos procesales civiles (demanda, contestación, prueba, vista, recusación, encabezamientos). Úsala cuando el usuario pida un escrito de esta materia y no esté claro qué formulario usar: elige la skill del formulario adecuado. Requiere Jurisprudenciator."
---

# Escritos procesales civiles: índice de formularios (parte 4 de 8)

## Paso 0: Jurisprudenciator en esta skill (obligatorio)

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

## Cómo elegir

Busca por tipo de documento y título. Cada formulario es una skill de este plugin (`/modelos-proceso-civil-espana-parte-4:<skill>`). Si dudas entre dos, elige el más reciente o el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md`.

**Este plugin es la parte 4 de 8** de «Escritos del proceso civil (LO 1/2025) · España». Aquí están: Solicitudes y expedientes (parte). Si el formulario que se necesita no aparece en este índice, está en otra parte: `modelos-proceso-civil-espana` (Demandas, interposiciones y peticiones iniciales, Recursos e impugnaciones (parte)); `modelos-proceso-civil-espana-parte-2` (Recursos e impugnaciones (parte), Contestaciones, oposiciones y alegaciones (parte)); `modelos-proceso-civil-espana-parte-3` (Contestaciones, oposiciones y alegaciones (parte), Solicitudes y expedientes (parte)); `modelos-proceso-civil-espana-parte-5` (Solicitudes y expedientes (parte), Escritos de trámite (parte)); `modelos-proceso-civil-espana-parte-6` (Escritos de trámite (parte)); `modelos-proceso-civil-espana-parte-7` (Escritos de trámite (parte), Actos y resoluciones de la Administración o del órgano judicial, Contratos, escrituras y documentos (parte)); `modelos-proceso-civil-espana-parte-8` (Contratos, escrituras y documentos (parte), Comunicaciones, requerimientos y reclamaciones, Otros). En ese caso, dilo al usuario y pídele que active o instale esa parte; no improvises el escrito sin su formulario.

## Cómo usar el formulario elegido

Invoca su skill. Si esa skill no aparece en tu lista de skills disponibles (puede pasar cuando hay muchas skills instaladas), lee directamente su fichero `SKILL.md`: está en `skills/<skill>/SKILL.md` dentro de este plugin, en la carpeta hermana de la de esta skill `indice` (`../<skill>/SKILL.md`). Síguelo igual que si la hubieras invocado, con el «Texto del formulario» que lleva al final y el `marco.md` de esta skill `indice`.

## Solicitudes y expedientes (43)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 696 | Convocatoria de la asamblea general de obligacionistas | 2015 | `convocatoria-asamblea-general-obligacionistas-696` |
| 731 | Fijación judicial del plazo para cumplir una obligación | 2015 | `fijacion-judicial-plazo-cumplir-obligacion-731` |
| 737 | Habilitación para comparecer en juicio por imposibilidad de hecho | 2015 | `habilitacion-comparecer-juicio-imposibilidad-hecho-737` |
| 746 | Extracción de órganos de donantes vivos | 2015 | `extraccion-organos-donantes-vivos-746` |
| 752 | Defensor del desaparecido | 2015 | `defensor-desaparecido-752` |
| 763 | Caducidad del expediente: solicitud | 2015 | `caducidad-expediente-solicitud-763` |
| 767 | Acumulación de expedientes ante el mismo órgano judicial | 2015 | `acumulacion-expedientes-ante-mismo-organo-judicial-767` |
| 771 | Acumulación de expedientes ante órganos judiciales distintos | 2015 | `acumulacion-expedientes-ante-organos-judiciales-771` |
| 774 | Beneficio de mayoría de edad: solicitud | 2015 | `beneficio-mayoria-edad-solicitud-774` |
| 786 | Suspender al representante del ausente hasta la comparecencia | 2015 | `suspender-representante-ausente-hasta-comparecencia-786` |
| 790 | Nombramiento inmediato de defensor del desaparecido antes de la comparecencia | 2015 | `nombramiento-inmediato-defensor-desaparecido-antes-790` |
| 797 | Habilitación para comparecer en juicio por negativa a representar: inicio del expediente | 2015 | `habilitacion-comparecer-juicio-negativa-representar-797` |
| 798 | Testimonio de la resolución final del expediente para el Registro Civil | 2015 | `testimonio-resolucion-final-expediente-registro-civil-798` |
| 841 | Remisión al tribunal competente de la prueba anticipada practicada | 2015 | `remision-tribunal-competente-prueba-anticipada-841` |
| 853 | Medidas civiles junto con la orden de protección | 2013 | `medidas-civiles-junto-orden-proteccion-853` |
| 859 | Declaración judicial del derecho a justicia gratuita por inactividad del Colegio | 2013 | `declaracion-judicial-derecho-justicia-gratuita-859` |
| 871 | Copia del acta y de la grabación de la vista | 2013 | `copia-acta-grabacion-vista-871` |
| 872 | Presencia en el reconocimiento pericial | 2013 | `presencia-reconocimiento-pericial-872` |
| 877 | Nombramiento de perito tasador | 2013 | `nombramiento-perito-tasador-877` |
| 884 | Aprobación de transacción (general) | 2013 | `aprobacion-transaccion-general-884` |
| 886 | Suspensión del curso del procedimiento principal | 2013 | `suspension-curso-procedimiento-principal-886` |
| 889 | Interrogatorio domiciliario: solicitud | 2013 | `interrogatorio-domiciliario-solicitud-889` |
| 891 | Autorización de entrada en lugar cerrado con auxilio de la fuerza pública | 2013 | `autorizacion-entrada-lugar-cerrado-auxilio-fuerza-891` |
| 902 | Proposición de prueba testifical | 2013 | `proposicion-prueba-testifical-902` |
| 906 | Requerimiento al ocupante para que presente sus títulos | 2013 | `requerimiento-ocupante-presente-titulos-906` |
| 910 | Alzamiento de la suspensión por renuncia al documento controvertido | 2013 | `alzamiento-suspension-renuncia-documento-controvertido-910` |
| 912 | Acumulación a proceso universal: solicitud | 2013 | `acumulacion-proceso-universal-solicitud-912` |
| 928 | Prueba anticipada solicitada por el demandado con el proceso ya iniciado | 2013 | `prueba-anticipada-solicitada-demandado-proceso-ya-928` |
| 940 | Reparación del quebranto en condena de no hacer | 2013 | `reparacion-quebranto-condena-no-hacer-940` |
| 951 | Testimonio de la sentencia: solicitud | 2013 | `testimonio-sentencia-solicitud-951` |
| 954 | Intervención de las partes en el reconocimiento de personas | 2013 | `intervencion-partes-reconocimiento-personas-954` |
| 964 | Cambio de fecha del juicio por enfermedad de parte o coincidencia de señalamientos | 2013 | `cambio-fecha-juicio-enfermedad-parte-coincidencia-964` |
| 966 | Adición a un documento público | 2013 | `adicion-documento-publico-966` |
| 982 | Prueba anticipada solicitada por el demandante con el proceso ya iniciado | 2013 | `prueba-anticipada-solicitada-demandante-proceso-ya-982` |
| 994 | Citación a juicio de personas que aclaren la testifical de personas jurídicas o entidades públicas | 2013 | `citacion-juicio-personas-aclaren-testifical-personas-994` |
| 1006 | Comparecencia del perito en el juicio o vista | 2013 | `comparecencia-perito-juicio-vista-1006` |
| 1007 | Testimonio de documentos públicos no escritos exhibidos ante el LAJ | 2013 | `testimonio-documentos-publicos-no-escritos-exhibidos-1007` |
| 1010 | Concurrencia con la prueba de testigos | 2013 | `concurrencia-prueba-testigos-1010` |
| 1011 | Concurrencia con el reconocimiento pericial | 2013 | `concurrencia-reconocimiento-pericial-1011` |
| 1012 | Concurrencia con el interrogatorio de parte | 2013 | `concurrencia-interrogatorio-parte-1012` |
| 1013 | Designación de perito por el tribunal: solicitud | 2013 | `designacion-perito-tribunal-solicitud-1013` |
| 1021 | Citación a comparecencia para constituir la administración | 2013 | `citacion-comparecencia-constituir-administracion-1021` |
| 1028 | Suspensión del plazo para valorar la pretensión | 2013 | `suspension-plazo-valorar-pretension-1028` |
