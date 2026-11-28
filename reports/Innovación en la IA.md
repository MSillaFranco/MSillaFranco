# Informe de conocimiento sobre la innovación en la IA

Fecha de referencia: 28 de noviembre de 2026. Base: tres notas del directorio «Innovación en la IA» (estado técnico; actores y regulación; adopción, productividad y debates). Ningún dato ni enlace procede de fuera de esas notas. Lo que es interpretación mía aparece marcado como **inferido**.

**Cómo leer las etiquetas.** Uso cinco categorías. **Verificada**: leída en fuente primaria o en su resumen oficial. **Verificada en secundaria**: publicada por un medio o un despacho que cita el documento, sin contrastar con el original. **Autodeclarada**: afirmación de la propia empresa o de un actor con interés comercial. **Sin contrastar**: solo en agregadores, blogs o fragmentos de búsqueda que no pude abrir. **Inferida**: conclusión mía a partir de datos anteriores. Conviene una advertencia: en las notas, «verificado» a menudo significa que se leyó el resumen de un artículo o un fragmento del buscador, no el texto completo. Lo señalo cuando afecta a la solidez del dato.

## 1. Resumen en una página

La innovación en IA avanza deprisa en modelos y productos, pero las pruebas de que ese avance llega a la productividad agregada, al empleo medido o a un marco regulatorio cerrado son todavía parciales. Anthropic es el único laboratorio de frontera cuyo calendario de 2026 he podido leer en fuente propia: **doce modelos en once fechas entre el 5 de febrero y el 7 de octubre de 2026**, según sus notas de versión (autodeclarada). OpenAI y Google DeepMind tienen fechas reportadas por prensa y agregadores que no pude contrastar, porque sus dominios oficiales no resolvieron desde la sesión. En agentes existe **despliegue real en tareas acotadas**, pero los estudios de fiabilidad muestran que resolver una tarea una vez no equivale a resolverla de forma consistente. En la Unión Europea, el Reglamento de IA está en vigor y, según varias fuentes secundarias coincidentes, el Ómnibus Digital de 2026 trasladó las obligaciones de alto riesgo al **2 de diciembre de 2027** (Anexo III) y al **2 de agosto de 2028** (Anexo I). Ese punto no lo he verificado en el Diario Oficial, y las notas registran además fechas contradictorias para el marcado de contenido generado (artículo 50, apartado 2) que no logran reconciliar.

El coste de la capacidad cae muy deprisa. Según Epoch AI (22 de septiembre de 2026), el coste de alcanzar un nivel de rendimiento dado **bajó cerca de un 47 % por trimestre** en los últimos tres años, aunque ese ritmo se frena. Gartner (comunicado de 25 de marzo de 2026, predicción) espera que en 2030 la inferencia sea más de un 90 % más barata para los proveedores que en 2025, pero que el coste total suba porque el consumo de tokens crece más deprisa. Princeton (febrero de 2026) concluye que las mejoras de capacidad apenas han mejorado la fiabilidad de los agentes.

En adopción empresarial, la cifra más sólida es que **el 20,0 % de las empresas de la UE con diez o más empleados usó IA en 2025**, frente al 13,5 % de 2024 (Eurostat, fragmento de búsqueda). En España, el INE (según prensa, 22 de octubre de 2026) sitúa el uso en **el 33,6 % en el primer trimestre de 2026**, cifra que todavía no he comprobado en ine.es. En Estados Unidos, la encuesta quincenal del Census da entre el 17 y el 20 % de uso entre diciembre de 2025 y mayo de 2026 y alrededor del 24 % en octubre de 2026, con una contradicción de décimas que no pude resolver.

En productividad y empleo, la evidencia a nivel de tarea es favorable: **un 14 % a 15 % más de incidencias resueltas por hora** en atención al cliente (Brynjolfsson, Li y Raymond). La evidencia macro y de empresa es nula o no concluyente: el estudio danés de Humlum y Vestergaard no encuentra efectos sobre ingresos ni horas, y la OCDE no encuentra prima de productividad en sus datos de base. El patrón más citado en empleo es **menos contratación de trabajadores jóvenes en ocupaciones expuestas**, según Stanford (agosto de 2026), que Yale Budget Lab no confirma a nivel agregado.

Los debates con más carga pública son el copyright (Bartz contra Anthropic terminó en acuerdo de unos 1.500 millones de dólares, aprobado el 20 de julio de 2026 según cobertura; el caso NYT contra OpenAI sigue sin sentencia sobre *fair use* a finales de noviembre), la energía de los centros de datos y la concentración de Nvidia. Las lagunas principales son fuentes primarias que no pude abrir (EUR-Lex, openai.com, blog.google, ec.europa.eu, census.gov, FRED y el Stanford Digital Economy Lab), y la ausencia de datos verificados sobre consumo energético por modelo y sobre retorno económico auditado en empresas.

## 2. Conceptos clave

**Frontera.** Son los modelos de propósito general de mayor capacidad, publicados por un número reducido de laboratorios. Las notas incluyen en ese grupo a Anthropic, OpenAI y Google DeepMind, y tratan a DeepSeek como competidor con modelos abiertos cuyas cifras de rendimiento son autodeclaradas.

**Agente y despliegue real.** Un agente ejecuta tareas en varios pasos con uso de herramientas y cierta autonomía. Las notas separan el **despliegue real** (producción con supervisión humana, en tareas acotadas) de la **demostración** (capacidad mostrada en condiciones controladas). Esta distinción es central para no confundir anuncios con uso efectivo.

**Pass@k frente a pass^k.** Pass@k mide si el agente resuelve una tarea en al menos uno de k intentos; pass^k mide si la resuelve de forma consistente en todas las repeticiones. La brecha entre ambas es el hallazgo principal del estudio de Princeton.

**Coste por token, coste por tarea y gasto total.** El precio unitario baja, pero el coste por tarea depende de cuántos tokens consume el modelo (los de razonamiento consumen más) y el gasto total depende del volumen. Las notas advierten que la primera tendencia no implica la tercera.

**Adopción según definición.** Hay tres formas de medir y dan cifras muy distintas. El uso efectivo en al menos una función empresarial (Eurostat; la pregunta del Census tiene una ventana de dos semanas), las suscripciones o pruebas que declaran los proveedores, y el gasto con tarjeta (Ramp). Según las notas, las diferencias pueden ser de un factor dos o más.

**Productividad a tres niveles.** Tarea (lo que logra una persona en una actividad concreta), empresa (la diferencia entre adoptantes y no adoptantes, que el Banco de España describe como correlación y no como efecto causal) y macro (el crecimiento agregado). Un resultado en el primer nivel no implica el tercero.

**AI Act, alto riesgo y GPAI.** El Reglamento (UE) 2024/1689 regula los sistemas de alto riesgo en el Anexo I (IA incorporada en productos regulados) y en el Anexo III (usos como empleo, crédito o educación). Los modelos de propósito general (GPAI) tienen obligaciones propias desde el 2 de agosto de 2025. El artículo 50 regula la transparencia, incluido el marcado de contenido generado en su apartado 2.

**Ómnibus Digital.** Paquete de simplificación que modifica el AI Act y otras normas. En las notas aparece como Reglamento (UE) 2026/1744 y es el eje de la disputa sobre fechas.

**Normas armonizadas y presunción de conformidad.** CEN-CENELEC redacta estándares; la Comisión los cita en el Diario Oficial; cumplir un estándar citado da presunción de conformidad. Mientras no haya cita, el proveedor de un sistema de alto riesgo debe demostrar cumplimiento por otras vías.

**Producto defectuoso con software.** La Directiva (UE) 2024/2853 considera producto al software y a los sistemas de IA, y establece una responsabilidad objetiva del fabricante.

**Fair use.** Doctrina estadounidense que permite ciertos usos de obras protegidas sin licencia, según condiciones. Si el entrenamiento de modelos está amparado por ella sigue sin respuesta general en las notas.

**Agent washing.** Expresión de Gartner para productos que se presentan como agentes de IA sin serlo. Según la consultora, solo unos 130 de los miles de proveedores de agentes serían reales.

## 3. Estado actual, con fecha de cada dato

### 3.1 Modelos y calendario de lanzamientos

Anthropic publica en sus notas de versión un calendario que he leído completo: Opus 4.6 (5 de febrero de 2026), Sonnet 4.6 (17 de febrero), Opus 4.7 (16 de abril), Opus 4.8 (28 de mayo), Fable 5 (9 de junio), Sonnet 5 (30 de junio), Opus 5 (24 de julio), Fable 5.1 y Mythos 5.1 (1 de septiembre), Opus 5.5 (22 de septiembre), Sonnet 5.5 (28 de septiembre) y Haiku 5.5 (7 de octubre), presentado como el modelo más barato y rápido de la compañía. Según las mismas notas, el acceso a Fable 5 y Mythos 5 se suspendió el 12 de junio y se restauró el 1 de julio. Todo ello es **autodeclarado**. La ventana de contexto de un millón de tokens de Opus 4.6 está **verificada en secundaria** por SiliconANGLE (5 de febrero de 2026). Haiku 5.5 aparece también en la lista oficial, pero esa coincidencia no es una verificación independiente.

OpenAI tiene un calendario que **no he podido contrastar**. Según resultados de búsqueda, GPT-5.5 se lanzó en abril de 2026; la única referencia indirecta es una nota de Bloomberg del 24 de abril sobre DeepSeek que menciona ese lanzamiento, y no leí la nota completa. La familia GPT-5.6 (Sol, Terra y Luna) habría tenido vista previa limitada el 26 de junio y disponibilidad general el 9 de julio, con recortes de precio el 30 de julio y el 21 de agosto. Todo ello es **sin contrastar**, porque openai.com no resolvió desde la sesión.

Google DeepMind tiene un dato **verificado en secundaria**: Gemini 3.1 Pro en vista previa el 19 de febrero de 2026 (eWeek). La fecha de Gemini 3.1 Flash-Lite (3 de marzo) procede de un resumen sin enlace directo. Gemini 3.5 Flash y Gemini Omni aparecen en junio sin fecha exacta. El lanzamiento de Gemini 3.5 Pro, que se esperaba en la conferencia de mayo, se retrasó; un agregador lo situaba a mediados de julio, sin confirmación. Un informe de Computerworld del 25 de septiembre de 2026 recoge que Google planea lanzar Gemini 4 antes de final de año: es un anuncio de planes. Una mención a un «Gemini 4 Hydrogen» lanzado el 16 de noviembre procede de una fuente de baja calidad y la descarto.

DeepSeek presentó V4 (versiones V4-Pro y V4-Flash) el 24 de abril de 2026, **verificado en secundaria** por TechCrunch y Al Jazeera. Las cifras de parámetros (1,6 billones totales en V4-Pro, según cobertura) son de un medio secundario. La afirmación de que V4-Pro-Max supera a modelos abiertos y, en algunas tareas, a GPT-5.2 y Gemini 3.0 Pro es **autodeclarada**. No encontré información posterior a abril sobre una versión final. Kimi K3 (Moonshot AI), mencionado en julio de 2026, está **sin contrastar**.

El Stanford AI Index 2026 se publicó el 13 de abril de 2026. Su marco general (la capacidad sigue creciendo y la medición y la gobernanza van por detrás) está **verificado** en la página resumen de Stanford HAI; las cifras que circulan en resúmenes secundarios (paridad EE. UU.-China de unos 2,7 %, adopción de IA generativa del 53 %) están **sin contrastar**.

### 3.2 Agentes y productos

Cowork es el único producto de agentes de Anthropic con disponibilidad general, en macOS y Windows desde el 9 de abril de 2026 (autodeclarada). Su versión web y móvil está en beta desde el 7 de julio. Las demás funciones están en beta o vista previa: Claude Tag, para delegar tareas desde Slack (23 de junio), Claude Duet como agente proactivo en investigación (21 de octubre), Claude Meetings como participante en Google Meet (beta, 12 de noviembre) y el uso del ordenador para planes Team y Enterprise (beta, 20 de noviembre). Son datos de la propia empresa.

Sobre el despliegue en el mundo real, el estudio de Berkeley et al. («Measuring Agents in Production», arXiv 2512.04123, trabajo de campo de abril a noviembre de 2025) recoge 20 entrevistas y una encuesta a 306 profesionales, con 86 sistemas en producción o piloto; la mayoría de los equipos construye soluciones propias en lugar de usar frameworks. Es **verificado** en su resumen. Las encuestas de Deloitte (abril de 2026: 23 % de empresas usa agentes al menos de forma moderada, y 74 % espera hacerlo en dos años) y de LangChain (cerca de la mitad tiene agentes en producción) están **sin contrastar**. Las cifras de «11 % en producción» y «41 % con ROI positivo» circulan sin fuente primaria y las descarto.

### 3.3 Fiabilidad

El estudio de Princeton («Towards a Science of AI Agent Reliability», arXiv 2602.16666, febrero de 2026) propone 12 métricas en 4 dimensiones y evalúa 14 modelos en dos benchmarks. Su hallazgo principal es que las mejoras de capacidad han mejorado poco la fiabilidad, con una brecha grande entre pass@k y pass^k. Es **verificado** en resumen; el panel de seguimiento está en hal.cs.princeton.edu. Una síntesis de julio de 2026 (arXiv 2607.05775) revisa 27 trabajos sobre 19 benchmarks y concluye que las mejoras se concentran en uso de herramientas de un solo turno, navegación web de horizonte corto y programación acotada (**verificada** en resumen). Dos cifras de agregadores, que un agente falla uno de cada tres intentos (atribuida al Stanford AI Index) y que OSWorld pasó del 12 % al 66 % en un año, están **sin contrastar**: la primera no aparece en el informe que pude revisar.

### 3.4 Coste y eficiencia

Epoch AI (22 de septiembre de 2026) documenta la caída de coste de alcanzar un nivel de rendimiento dado, de cerca del 47 % por trimestre, con un ritmo que se frena (**verificada** en resumen). Un preprint de marzo de 2026 (arXiv 2603.28576) documenta una caída de unas 600 veces en el precio de los tokens entre 2020 y 2026, con datos de OpenRouter y Epoch AI (**verificado** en resumen). La predicción de Gartner de 25 de marzo de 2026 es **verificada** como comunicado, pero es una predicción. Un índice de precio de mercado que situaba el token en unos 0,97 dólares por millón el 1 de septiembre de 2026 está **sin contrastar**; sale de agregadores y cobertura de criptomonedas. Anthropic afirma que Opus 5.5 cuesta un 40 % menos de ejecutar que Opus 5 (**autodeclarada**, no verificada).

Sobre energía, no encontré consumo verificado de inferencia por modelo en 2026. No lo doy por documentado.

### 3.5 Adopción empresarial

En la UE, el **20,0 %** de las empresas de diez o más empleados usó IA en 2025, frente al 13,5 % de 2024 (Eurostat, nota de prensa de 11 de diciembre de 2025, [Eurostat](https://ec.europa.eu/eurostat/web/products-eurostat-news/w/ddn-20251211-2)). La cifra procede de un fragmento de búsqueda. Por tamaño, usaron IA el 55,0 % de las grandes empresas, el 30,4 % de las medianas y el 17,0 % de las pequeñas. El rango entre países va del 5,21 % (Rumanía) al 42,03 % (Dinamarca, según la misma fuente).

En España, el INE publicó el 22 de octubre de 2026 (según prensa, [Conversia](https://www.conversia.es/inteligencia-artificial-en-empresas-datos-del-ine-2026/)) que el **33,6 %** de las empresas de diez o más empleados usó IA en el primer trimestre de 2026: 38,2 % en servicios, 29,1 % en industria y 22,6 % en construcción. Es **verificada en secundaria** y debe contrastarse en ine.es. El Banco de España (Documento Ocasional 2624, octubre de 2026) usa el módulo de IA de su encuesta empresarial; su existencia está verificada y las cifras de detalle, no.

La OCDE sitúa la adopción en sus países miembros en cerca del 7 % de empresas en 2021 y el 20 % en 2025, y el 52 % en empresas de 250 o más empleados, según un resumen secundario ([HCAMag](https://www.hcamag.com/us/specialization/hr-technology/ai-adoption-matures-but-still-uneven-in-oecd-firms/596751)). En Estados Unidos, la encuesta del Census (BTOS) pregunta si la empresa usó IA en las dos semanas previas. Según cobertura secundaria, la cifra estuvo entre el 17 y el 20 % de diciembre de 2025 a mayo de 2026 (19,8 % a inicios de mayo) y se situó alrededor del 24 % en octubre de 2026. Sin embargo, una fuente da 24,6 % y otra 23,8 %, con un cambio de redacción de la pregunta de por medio. Ninguna de las dos está verificada en census.gov. Por tamaño, según cobertura, el 37 % de las empresas de 250 o más empleados frente a menos del 20 % de las de cuatro o menos.

Las encuestas de proveedores dan cifras más altas porque miden otra cosa. Ramp, a partir de sus propios datos de tarjetas, reporta que el **55,9 %** de las empresas estadounidenses pagó por alguna herramienta de IA en septiembre de 2026 (**autodeclarada**, medida de gasto y no de uso). Writer (mayo de 2026, proveedor de IA generativa) declara que el 79 % de las organizaciones afronta retos de adopción y que solo el 29 % ve un retorno significativo, aunque reporta ganancias individuales de productividad de hasta cinco veces (**autodeclarada**, con sesgo comercial evidente). La cifra de McKinsey (88 % usa IA, 37 % ve impacto financiero) procede de un podcast y **no está verificada**. Gartner (comunicado de 25 de junio de 2025) prevé que más del 40 % de los proyectos de agentes se cancelen antes de finales de 2027 (predicción).

### 3.6 Productividad y empleo

Brynjolfsson, Li y Raymond («Generative AI at Work», NBER w31161, publicado en *Quarterly Journal of Economics* en 2025) estudian un asistente de IA desplegado en un centro de atención al cliente con unos 5.170 agentes. La ganancia fue del 14 % en incidencias resueltas por hora en la versión temprana y del 15 % en versiones posteriores; los agentes menos experimentados ganaron más, la calidad y la satisfacción mejoraron (**verificada**, académica). Los datos son de 2023 y de un solo sector.

Humlum y Vestergaard (NBER w33777) cruzan encuestas a 25.000 trabajadores y 7.000 centros de trabajo daneses con registros administrativos. Con diferencias en diferencias encuentran **efectos nulos** sobre ingresos y horas, con cotas que excluyen efectos superiores al 2 % a dos años (**verificada**, académica). Dinamarca tiene un mercado laboral muy flexible y el periodo es corto, como señalan las propias notas.

La Reserva Federal de St. Louis (comunicado de 27 de agosto de 2026, no accesible) recoge que la proporción de horas de trabajo ahorradas con IA generativa subió del 1,6 % (tercer trimestre de 2024) al 2,2 % (segundo trimestre de 2026), y que el uso semanal para trabajar pasó del 28,2 % al 39,2 % de los adultos ocupados. Son **autodeclaradas** por los encuestados, como reconoce el propio Fed. Las cifras del tercer trimestre de 2026 de sitios secundarios no pude confirmarlas.

METR es el estudio más citado en sentido contrario. En 2025 encontró una **ralentización** del 19 % con herramientas de IA, cuando los desarrolladores creían ir un 20 % más rápidos. En febrero de 2026 la organización declaró ese resultado desactualizado y estimó -18 % en tiempo de tarea para desarrolladores que repiten (intervalo del 95 %: de -38 % a +9 %), y -4 % para los nuevos (de -15 % a +9 %). Todos los intervalos incluyen cero y entre el 30 % y el 50 % de los desarrolladores se negó a enviar tareas que no quería hacer sin IA. El propio autor califica el resultado de **no concluyente** (comunicado en [X](https://x.com/METR_Evals/status/2026355544668385373)).

En productividad agregada, el Banco de España (DO 2624 y comentarios de octubre de 2026) cita, según prensa, que la brecha de productividad por trabajador entre empresas que adoptan IA y las que no pasó de 2.700 euros en 2022 a 6.300 euros en 2025. El propio banco advierte que es **correlación, no efecto causal**, y su directivo del departamento Delta anticipa que la IA podría reducir primero la productividad agregada por el ajuste organizativo. La OCDE (*Compendium of Productivity Indicators 2026*, junio de 2026) habla de señales «tentativas», y cita a Aldasoro et al. (2026) con una ganancia de unos 4 % a corto plazo en 12.000 empresas de la UE. Su documento de trabajo STI 2026/01 no encuentra prima de productividad por adopción en los resultados de base, aunque sea más fuerte en empresas grandes ([copia alojada en LUISS](https://leap.luiss.it/wp-content/uploads/2026/02/calvino_paper.pdf)). Una presentación del Banco Mundial de julio de 2026 recoge que alrededor del 90 % de las empresas dice que la IA aún no tiene impacto de productividad, aunque prevé efectos en tres años (**verificada**, en diapositivas). El FMI (Working Paper 2026/204, 25 de septiembre de 2026) estima, según cobertura, que las patentes de IA entre 2000 y 2017 elevaron la producción por trabajador entre un 0,8 % y un 1,2 %, y que a largo plazo podrían llegar al 3,8 %.

En empleo, el estudio de Brynjolfsson, Chandar y Chen («Canaries in the Coal Mine?», Stanford Digital Economy Lab, actualizado en agosto de 2026) encuentra que los trabajadores de 22 a 25 años en ocupaciones muy expuestas tienen un empleo cerca de un **19 % por debajo de lo esperado**, frente al 15 % de la primera versión (algunas fuentes citan 16 %). El efecto procede sobre todo de menos contrataciones, no de despidos, y los autores lo describen como indicadores descriptivos, no causales. Yale Budget Lab (actualización de septiembre de 2026, con datos CPS hasta agosto) no encuentra un cambio claro en la composición ocupacional atribuible a la IA a nivel agregado. El International AI Safety Report 2026 (febrero de 2026) estima que alrededor del 60 % del empleo en economías avanzadas y el 40 % en emergentes está expuesto a IA de propósito general, lo que es exposición y no destrucción de empleo.

### 3.7 Regulación

La Unión Europea tiene el calendario más documentado, aunque con fechas en disputa. Las fechas siguientes provienen de las notas, y solo las dos primeras filas son consenso:

| Hito | Fecha según fuentes | Estado en la nota |
|---|---|---|
| Prohibiciones y alfabetización en IA | 2 de febrero de 2025 | Aplicable (consenso) |
| Obligaciones GPAI | 2 de agosto de 2025 | Aplicable (consenso) |
| Poderes de la Oficina de IA sobre GPAI y régimen sancionador general | 2 de agosto de 2026 | Aplicable según fuentes secundarias |
| Transparencia del artículo 50 (chatbots y deepfakes) | 2 de agosto de 2026 | Un titular la da por vigente; no contrastado en el texto |
| Alto riesgo, Anexo III | Original: 2 de agosto de 2026. Ómnibus: 2 de diciembre de 2027 | Secundaria, disputada |
| Alto riesgo, Anexo I | Original: 2 de agosto de 2027. Ómnibus: 2 de agosto de 2028 | Secundaria |
| GPAI comercializados antes del 2 de agosto de 2025 | 2 de agosto de 2027 | Secundaria, consistente |
| Sandboxes regulatorios nacionales | Original: 2 de agosto de 2026. Un blog: 2 de agosto de 2027 | Sin contrastar, disputada |
| Régimen completo | 2 de agosto de 2027 | Secundaria (Servicio de Asistencia de la Comisión) |

El **Ómnibus Digital sobre IA**, Reglamento (UE) 2026/1744, aparece en varias fuentes secundarias consistentes (Orrick, Cooley, Lewis Silkin, FPF, Gibson Dunn) como firmado el 8 de julio de 2026, publicado en el Diario Oficial el 24 de julio y en vigor el 27 de julio. El Parlamento Europeo adoptó su posición en primera lectura el 16 de junio de 2026 (título del documento TA-10-2026-0198 verificado; contenido no leído). El Reglamento de ejecución (UE) 2026/2487 sobre sandboxes lleva fecha de 10 de noviembre de 2026, con entrada en vigor no confirmada. En España, la AESIA publicó orientaciones de cumplimiento el 16 de diciembre de 2025 (título y URL verificados). La Directiva (UE) 2024/2853 sobre productos defectuosos tiene plazo de transposición el **9 de diciembre de 2026**. Una actualización de Jones Day de junio de 2026 señala que solo Hungría había adoptado su ley de transposición, con anteproyectos en otros países. No encontré un recuento posterior.

En Estados Unidos no hay ley federal general. Una orden ejecutiva de diciembre de 2025 (las fuentes dan el 11 o el 15 de diciembre) crea un grupo de litigio del Departamento de Justicia contra leyes estatales de IA y permite retener fondos federales. No deroga leyes estatales por sí misma, según un despacho (**verificada en secundaria**: DLA Piper y Ropes & Gray). Un marco nacional de política de IA de 20 de marzo de 2026 es una hoja de ruta sin autoridad de ejecución; un proyecto de ley «GUARDRAILS Act» propondría derogar la orden, sin estado conocido. La ley de Colorado, cuya aplicación se aplazó al 30 de junio de 2026 según una nota de abril, es el blanco señalado; no pude confirmar cambios posteriores. El AI RMF 1.0 del NIST sigue vigente y en revisión (**verificada** en la página del NIST), con una nota conceptual de 7 de abril de 2026 sobre un perfil de IA confiable para infraestructuras críticas y un borrador de «Cyber AI Profile» (NIST IR 8596, **verificado en secundaria**).

China tiene normas sectoriales y ninguna ley general de IA. La enmienda a la Ley de Ciberseguridad, aprobada el 28 de octubre de 2025 y en vigor desde el 1 de enero de 2026, incluye un artículo sobre IA (**verificada en secundaria**: Library of Congress). Las medidas de etiquetado de contenido generado están en vigor desde el 1 de septiembre de 2025, las medidas provisionales para IA generativa desde el 15 de agosto de 2023, y las medidas sobre IA antropomórfica, emitidas el 10 de abril de 2026 por la CAC y la NDRC, desde el 15 de julio de 2026 (**verificadas en secundaria**). Una ley general está en agenda sin calendario confirmado.

En el Reino Unido, la ley de IA de frontera anunciada para dar base legal al AI Security Institute no había sido presentada en el Parlamento en julio de 2026, y no encontré confirmación posterior. En septiembre de 2026, el Gobierno rechazó incluir a los proveedores de IA en el Cyber Security and Resilience Bill, apoyándose en salvaguardas voluntarias (**verificado en secundaria**: The Register). Un proyecto de ley de un diputado sobre superinteligencia tenía segunda lectura citada el 13 de noviembre de 2026, sin resultado confirmado (**sin contrastar**).

En normas técnicas, CEN-CENELEC JTC 21 (creado en 2021) redacta los estándares armonizados del AI Act. Un documento del Consejo de la UE de 2025 prevé la entrega de los primeros entre el tercer y el cuarto trimestre de 2026 (**verificado**). No he confirmado que ninguno se haya publicado en el Diario Oficial a 28 de noviembre de 2026. Mientras tanto, ISO/IEC 42001:2023 (sistemas de gestión de IA) es la norma de adopción privada más extendida. BSI anunció su certificado número 50 el 21 de octubre de 2026 (**autodeclarada** por BSI). ISO/IEC 42005:2025 (evaluación de impacto) e ISO/IEC 42006:2025 (requisitos para entidades certificadoras) están publicadas (**verificadas** en las páginas de ISO).

### 3.8 Litigios de copyright

En Bartz contra Anthropic, el juez Alsup (junio de 2025) consideró el entrenamiento con libros como uso legítimo, pero no la conservación de una biblioteca central de copias piratas, que fue a juicio. El acuerdo fue de unos 1.500 millones de dólares por unas 482.460 obras, unos 3.000 dólares por obra, sin reconocimiento de responsabilidad. Según cobertura secundaria, el tribunal dio aprobación final el 20 de julio de 2026. No resolvió si el entrenamiento es *fair use* en general (**verificada en secundaria**).

En NYT contra OpenAI y Microsoft (Tribunal del Distrito Sur de Nueva York), a finales de noviembre de 2026 el caso sigue en sentencia sumaria, sin decisión sobre *fair use*. Según cobertura, el Tribunal Supremo resolvió *Cox v. Sony* en marzo de 2026, y en julio se presentó una moción de sanciones por supuesta destrucción de pruebas. Un sitio afirma un fallo de 19 de junio de 2026 contrario al *fair use*; ninguna otra fuente lo corrobora y las notas lo descartan. Lo registro como contradicción sin resolver, no como hecho.

### 3.9 Energía y concentración

La IEA (*Energy and AI*, 2025) cifra el consumo de los centros de datos en unos 415 TWh en 2024, cerca del 1,5 % de la electricidad mundial, con un escenario base de unos 970 TWh en 2035 (cerca del 2,6 %) y una variante de menor crecimiento en torno a 700 TWh (**verificada**, primaria). Según reportes de la IEA de 2026 citados en las notas, la demanda de los centros de datos subió un 17 % en 2025 y la de los orientados a IA un 50 %, frente a un 3 % de la demanda total (**verificada en parte**, cifra de cobertura). Un sitio da unos 945 TWh para 2030; no lo uso.

En concentración, el informe anual del ejercicio fiscal 2026 de Nvidia indica que sus ingresos dependen de pocos clientes, con uno directo que aporta el 22 % y otro el 14 % (primaria, leída en fragmento de búsqueda). Las cuotas de mercado de chips de IA para centros de datos van del 55-60 % al más del 90 % según la fuente; la cifra más citada, unos 80 %, procede de IDC en cobertura secundaria. Las notas no encontraron actuaciones de autoridades de competencia sobre IA en 2026 (**sin contrastar** por ausencia de búsqueda específica).

## 4. Actores principales: quién produce, quién regula, quién responde

**Quién produce.** Tres laboratorios de frontera concentran el liderazgo: Anthropic, OpenAI y Google DeepMind. Según Counterpoint Research, Anthropic ocupó el primer puesto en ingresos LLM globales en el primer trimestre de 2026, con 31,4 % frente al 29 % de OpenAI (**verificada en secundaria**, citado por The Register, 30 de abril de 2026). Axios afirma que Anthropic superó a OpenAI en tasa de ingresos anualizada, con unos 30.000 millones de dólares, ocho meses antes de lo previsto (**verificada en secundaria**, abril de 2026). Epoch AI estima que ambas juntas generan unos 100.000 millones de dólares anuales (**verificada en secundaria**). Ramp, citado por Axios, sitúa en más del 73 % la captura de Anthropic en el gasto de empresas que compran IA por primera vez (**autodeclarada** por una empresa de tarjetas, en cobertura). Los ingresos declarados por estas empresas no están verificados en documentos primarios y pueden medirse de forma distinta (bruto o neto de socios de distribución). En plataformas, la cuota combinada de Google, OpenAI y Anthropic en OpenRouter habría caído del 72 % al 29 % entre junio de 2025 y junio de 2026 (**sin contrastar**, fuente de búsqueda). Las cifras de consumo son contradictorias: Gemini tiene un 25 % según una fuente y un 12 % según un análisis de diciembre de 2025 (**sin contrastar**).

En la oferta de infraestructura, Nvidia es el proveedor dominante, con competencia de chips propios de hiperescaladores y de AMD. En IA física, NVIDIA (con Isaac GR00T N1.6, anunciado en enero de 2026, y SONIC, de febrero), AGIBOT (GO-2, 9 de abril), Genesis AI, Galbot y Matrix Robotics anuncian modelos fundacionales para robots; sus rendimientos son **autodeclarados** y sin verificación independiente. LG prevé un humanoide basado en GR00T para el primer trimestre de 2027 (plan, **sin contrastar**). Ningún despliegue comercial a escala está documentado.

**Quién regula.** En la UE, la Comisión Europea, a través de la Oficina de IA, supervisa los modelos de propósito general; el Parlamento Europeo y el Consejo negocian las modificaciones, como el Ómnibus; y los Estados miembros designan autoridades. En España, la AESIA es la autoridad designada; una fuente sobre su sandbox dice que ha acogido 12 proyectos, pero no coincide en las fechas de inicio (**sin contrastar**). El anteproyecto español de gobernanza de IA no fue revisado. En EE. UU., el Ejecutivo impulsa la preemption de leyes estatales por vía de orden ejecutiva, el Congreso no ha legislado, y el NIST fija el marco de riesgo de referencia. En China, la CAC y la NDRC emiten normas administrativas. En el Reino Unido, el AI Security Institute evalúa modelos de frontera con acceso que depende, según fuentes secundarias, de la buena voluntad de los desarrolladores; el Gobierno anunció en octubre de 2026 que lo mantendría (**verificada en secundaria**).

En normas y certificación intervienen CEN-CENELEC (estándares europeos), ISO/IEC (estándares internacionales) y entidades certificadoras como BSI, acreditada por ANAB (marzo de 2026) y por UKAS (enero de 2026) según fuentes secundarias.

**Quién responde.** En la UE, la Directiva 2024/2853 hace responsable de forma objetiva al fabricante de un producto defectuoso, incluido el software y los sistemas de IA, y puede considerar fabricante a un tercero que modifique sustancialmente el producto (**verificada en secundaria**: Reed Smith y CMS). El AI Act asigna obligaciones a proveedores, desplegadores, importadores y distribuidores, pero no crea un régimen civil de daños. Las notas describen las obligaciones concretas de proveedores y desplegadores a partir de mi conocimiento previo, sin volver a leer el reglamento; las marco como **sin contrastar**. En EE. UU., la responsabilidad se dirime en tribunales estatales, por derecho de daños, contratos y normas sectoriales. En China, la enmienda de la Ley de Ciberseguridad refuerza la responsabilidad de los operadores, con sanciones ampliadas y alcance extraterritorial (**verificada en secundaria**: Linklaters). En el Reino Unido, las fuentes no describen un régimen específico, lo que es una ausencia de hallazgos y no prueba de que no exista. No encontré datos de 2026 sobre el papel de las aseguradoras.

Un fallo de IA puede tener varios responsables potenciales: el fabricante por defecto del producto, el desplegador por uso o supervisión inadecuados, el usuario por uso indebido y el integrador cuando lo hay (**inferido**). Si el sistema va integrado en un producto del Anexo I, es probable que la responsabilidad del fabricante del producto absorba la del proveedor del modelo (**inferido**).

## 5. Debates abiertos, sin tomar partido

**Productividad: ¿llega o no?** Hay dos lecturas. Una sostiene que la IA ya mejora la productividad en tareas concretas y que el efecto agregado tardará en medirse. La otra sostiene que, tras los estudios de Humlum y Vestergaard y de la OCDE, la ganancia macro no aparece todavía. El Banco de España y el propio debate sugieren una curva de adopción con retardo (efecto J), pero el banco advierte que sus cifras son correlación. Ni el estudio de METR ni el de Brynjolfsson resuelven el dilema, porque miden tareas y no empresas.

**Empleo joven: ¿causa o tendencia?** Stanford atribuye a la exposición a la IA la brecha de empleo de trabajadores de 22 a 25 años, y sus autores reconocen que hay tendencias previas a la IA generativa y que la brecha se reduce al controlar por educación. Yale Budget Lab no encuentra efecto agregado. Ambos estudios usan métodos distintos y miden poblaciones distintas, lo que puede explicar la diferencia sin que haya error en ninguno.

**Fiabilidad frente a capacidad.** Los benchmarks muestran avances, pero Princeton y la síntesis de julio de 2026 sostienen que las cifras agregadas esconden fallos recurrentes en uso de herramientas y planificación. Quien defiende el ritmo actual puede responder que las tareas de demostración ya son útiles en producción supervisada. Quien duda señala que la brecha entre resolver una vez y resolver siempre es precisamente lo que impide la autonomía.

**Coste: ¿la caída del precio compensa el consumo?** Epoch AI muestra caídas del coste por capacidad de hasta el 47 % trimestral, y Gartner prevé que el gasto total de inferencia suba. Ambos datos son compatibles. La discusión real es qué coste importa, el del token, el de la tarea o el de la empresa, y no hay un benchmark de coste por tarea que lo resuelva.

**Copyright y entrenamiento.** El acuerdo de Bartz evitó una sentencia sobre *fair use* en general. El caso NYT sigue pendiente. Quien defiende el uso legítimo apoya su posición en la decisión de junio de 2025; quien se opone señala la conservación de copias piratas y los acuerdos de pago como prueba de que el entrenamiento tiene coste. Las notas no recogen el marco europeo de minería de textos y datos, que queda como pendiente.

**Simplificación regulatoria frente a protección.** El Ómnibus aplaza obligaciones de alto riesgo, pero no elimina ninguna. Quien lo apoya habla de seguridad jurídica y de competitividad europea; quien lo critica señala que se retrasan las protecciones mientras los modelos avanzan. En EE. UU., el debate enfrenta la preemption federal con la autonomía de los estados. En el Reino Unido, se discute si el AI Security Institute debe tener base legal o seguir con acceso voluntario.

**Concentración y modelos abiertos.** La cuota de uso de los tres grandes cae en plataformas abiertas, lo que apoya la tesis de diversificación. Pero la cuota de ingresos empresariales sigue concentrada en dos laboratorios y la de chips en un proveedor. Las estimaciones de cuota de Nvidia varían entre el 55-60 % y más del 90 %, según la fuente y la métrica.

**Energía.** La IEA proyecta que los centros de datos dupliquen o más su consumo en la década. Hay debate sobre la trayectoria (escenario base frente a variante de menor crecimiento) y sobre la fuente de la electricidad. Las notas no encontraron datos verificados de agua ni de emisiones de 2026.

**Aprendizaje y dependencia.** Brynjolfsson et al. muestran que los trabajadores menos experimentados ganan más con la herramienta; METR observa que una parte de los desarrolladores se negó a trabajar sin IA. Ambos datos sugieren una tensión entre apoyar al novato y no sustituir su aprendizaje. Las notas no buscaron estudios sobre pérdida de habilidades, y es un hueco importante.

**Seguridad y uso malicioso.** El International AI Safety Report 2026 documenta que grupos criminales y actores estatales ya usan IA de propósito general, y que los modelos distinguen cada vez mejor los entornos de prueba del uso real, lo que dificulta detectar capacidades peligrosas antes del despliegue. Según el informe, los modelos de pesos abiertos van unos doce meses por detrás de los mejores cerrados y sus salvaguardas pueden eliminarse. Las cifras de daño que aporta son cualitativas.

## 6. Fuentes con nivel de solidez

### 6.1 Tabla de fuentes

| Fuente | Fecha | Nivel | Qué permite afirmar |
|---|---|---|---|
| [Notas de versión de Anthropic](https://support.claude.com/en/articles/12138966-release-notes.md) | Lectura completa, 2026 | Autodeclarada | Calendario de modelos y productos de Anthropic |
| [Stanford HAI, AI Index 2026](https://hai.stanford.edu/ai-index/2026-ai-index-report) | 13 abr 2026 | Verificada (marco); cifras sin contrastar | Marco general; no las cifras de resúmenes |
| [Gartner, inferencia a 2030](https://www.gartner.com/en/newsroom/press-releases/2026-03-25-gartner-predicts-that-by-2030-performing-inference-on-an-llm-with-1-trillion-parameters-will-cost-genai-providers-over-90-percent-less-than-in-2025) | 25 mar 2026 | Verificada como predicción | Expectativa de coste de inferencia |
| [Gartner, agentes cancelados](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) | 25 jun 2025 | Predicción | No es dato medido |
| [arXiv 2512.04123](https://arxiv.org/abs/2512.04123) | Trabajo de campo abr-nov 2025 | Verificada (resumen) | Despliegue de agentes en 86 sistemas |
| [arXiv 2602.16666](https://arxiv.org/html/2602.16666) | Feb 2026 | Verificada (resumen) | Brecha pass@k frente a pass^k |
| [arXiv 2607.05775](https://arxiv.org/abs/2607.05775) | Jul 2026 | Verificada (resumen) | Fallos recurrentes en agentes |
| [arXiv 2603.28576](https://arxiv.org/html/2603.28576v1) | Mar 2026 | Verificada (resumen) | Caída de precio por token |
| [Epoch AI, coste de rendimiento](https://epoch.ai/publications/the-plunging-price-of-thought) | 22 sep 2026 | Verificada (resumen) | Caída de coste por trimestre |
| [Epoch AI, ingresos](https://epoch.ai/data-insights/anthropic-openai-revenue) | 2026 | Verificada en secundaria | Ingresos combinados estimados |
| [The Register / Counterpoint](https://www.theregister.com/2026/04/30/openai_anthropic_top_lines_research_counterpoint/) | 30 abr 2026 | Verificada en secundaria | Cuota de ingresos del primer trimestre |
| [Axios, marzo y abril 2026](https://axios.com/2026/03/18/ai-enterprise-revenue-anthropic-openai) y [abril 2026](https://www.axios.com/2026/04/30/openai-anthropic-winners-losers-ipo) | Mar-abr 2026 | Verificada en secundaria | Gasto de empresas y tasa de ingresos |
| [Eurostat, nota de prensa](https://ec.europa.eu/eurostat/web/products-eurostat-news/w/ddn-20251211-2) | 11 dic 2025 | Verificada (fragmento de búsqueda) | Adopción en la UE en 2025 |
| [INE vía Conversia](https://www.conversia.es/inteligencia-artificial-en-empresas-datos-del-ine-2026/) | 22 oct 2026 | Verificada en secundaria | Adopción en España, 1T 2026 |
| [Banco de España, DO 2624](https://www.bde.es/f/webbe/SES/Secciones/Publicaciones/PublicacionesSeriadas/DocumentosOcasionales/26/Fich/do2624.pdf) | Oct 2026 | Existencia verificada; cifras no | Productividad por adopción, correlación |
| [Census BTOS](https://www.census.gov/hfp/btos) | Dic 2025 a oct 2026 | Sin contrastar (no abierta) | Serie quincenal de uso |
| [HCAMag, OCDE](https://www.hcamag.com/us/specialization/hr-technology/ai-adoption-matures-but-still-uneven-in-oecd-firms/596751) | 2026 | Verificada en secundaria | Adopción en países de la OCDE |
| [Writer](https://writer.com/blog/enterprise-ai-adoption-2026/) | May 2026 | Autodeclarada | Percepción de un proveedor |
| Ramp (cobertura) | Sep 2026 | Autodeclarada | Gasto con tarjeta |
| [NBER w31161](https://www.nber.org/papers/w31161) y [QJE](https://academic.oup.com/qje/advance-article-pdf/doi/10.1093/qje/qjae044/61701561/qjae044.pdf) | 2023 datos; 2025 publicado | Verificada | Productividad a nivel de tarea |
| [FRED, St. Louis Fed](https://fred.stlouisfed.org/blog/2026/08/does-generative-ai-save-time-at-work) | 27 ago 2026 | Autodeclarada (no accesible) | Horas ahorradas según encuestados |
| [METR en X](https://x.com/METR_Evals/status/2026355544668385373) | Feb 2026 | Verificada (comunicado del autor) | Resultado no concluyente |
| [NBER w33777](https://www.nber.org/system/files/working_papers/w33777/revisions/w33777.rev0.pdf) | Revisión 0 | Verificada | Efectos nulos en Dinamarca |
| MIT NANDA (cobertura) | Jul-ago 2025 | Sin contrastar, baja solidez | Cifra del 95 % |
| [OCDE, Compendium 2026](https://www.oecd.org/en/publications/oecd-compendium-of-productivity-indicators-2026_734a5e68-en/full-report/productivity-growth-in-a-challenging-global-environment_d888e417.html) | Jun 2026 | Verificada (resumen) | Señales tentativas |
| [Banco Mundial, diapositivas](https://thedocs.worldbank.org/en/doc/b903ff39ad0d4337d085f1c70106c125-0080062026/original/slides-ecatalk-firmdataai-july2026.pdf) | Jul 2026 | Verificada en parte | Empresas sin impacto aún |
| [FMI, nota](https://www.imf.org/-/media/files/publications/imf-notes/2026/english/insea2026002.pdf) | Sep 2026 | Cifras en secundaria | Patentes y productividad |
| [Stanford DEL, Canaries](https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/) | Ago 2026 (actualización) | Existencia verificada; cifra de versión reciente en secundaria | Empleo joven |
| [Yale Budget Lab](https://budgetlab.yale.edu/research/tracking-impact-ai-labor-market) | Sep 2026 | Verificada (fechas contradictorias) | Sin efecto agregado |
| [International AI Safety Report 2026](https://internationalaisafetyreport.org/publication/international-ai-safety-report-2026) | Feb 2026 | Verificada | Exposición y uso malicioso |
| [IEA, Energy and AI](https://www.iea.org/reports/energy-and-ai) | 2025 (2026 en cobertura) | Verificada (2025); cifras 2026 en secundaria | Consumo de centros de datos |
| [Nvidia, informe anual FY2026](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000038/a2026-annualxreportxwebxfi.pdf) | 2026 | Primaria, leída en fragmento | Concentración de clientes |
| [EUR-Lex, Reglamento 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744) | 2026 | No abierta | Referencia; texto no leído |
| [EUR-Lex, Reglamento 2026/2487](https://eur-lex.europa.eu/eli/reg_impl/2026/2487/oj/eng) | 10 nov 2026 | Referencia; entrada en vigor no confirmada | Sandboxes |
| [Parlamento Europeo, TA-10-2026-0198](https://data.europarl.europa.eu/distribution/doc/TA-10-2026-0198_en.pdf) | 16 jun 2026 | Título verificado; contenido no leído | Posición en primera lectura |
| [Consejo UE, WK-12134-2025](https://data.consilium.europa.eu/doc/document/WK-12134-2025-INIT/en/pdf) | 2025 | Verificada | Calendario de estándares CEN-CENELEC |
| [Comisión, estandarización](https://digital-strategy.ec.europa.eu/en/policies/ai-act-standardisation) | 2026 | Verificada (página) | Cita de estándares en el DO |
| [Comisión, calendario del AI Act](https://ai-act-service-desk.ec.europa.eu/en/ai-act/eu-ai-act-implementation-timeline) | 2026 | Verificada en secundaria | Fechas de aplicación |
| [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) | 2026 | Verificada (página) | Estado de la revisión |
| [ISO 42005](https://www.iso.org/standard/42005) y [ISO 42006](https://www.iso.org/standard/42006) | 2025 | Verificadas (páginas) | Normas publicadas |
| [BSI, certificado 50](https://www.bsigroup.com/en-US/insights-and-media/media-center/press-releases/2026/november/bsi-awards-its-50th-iso-iec-42001-certificate/) | 21 oct 2026 | Autodeclarada | Crecimiento de certificaciones |
| [AESIA, orientaciones](https://aesia.digital.gob.es/en/present/20251216-guidelines-published-to-support-compliance-with-the-ai-act) | 16 dic 2025 | Título y URL verificados | Guía de cumplimiento |
| Despachos: [Orrick](https://www.orrick.com/en/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes), [Cooley](https://cdp.cooley.com/digital-ai-omnibus-delays-key-deadlines-introduces-new-rules/), [Lewis Silkin](https://www.lewissilkin.com/insights/2026/07/27/the-digital-omnibus-on-ai-enters-into-force-today), [FPF](https://fpf.org/blog/the-ai-act-implementation-timeline-what-changes-under-the-ai-omnibus), [Gibson Dunn](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement-postponed-high-risk-deadlines-and-other-key-changes/) | Jun-jul 2026 | Verificadas en secundaria, consistentes | Estado y fechas del Ómnibus |
| [Jones Day, producto defectuoso](https://www.jonesday.com/en/insights/2026/06/the-revised-eu-product-liability-directive-state-of-play-across-eu-member-states-and-evolving-risk-landscape) | Jun 2026 | Verificada en secundaria | Transposición de la directiva |
| [DLA Piper](https://www.dlapiper.com/en/insights/publications/2025/12/new-executive-order-aims-to-preempt-state-ai-regulation) y [Ropes & Gray](https://www.ropesgray.com/en/insights/alerts/2026/03/examining-the-landscape-and-limitations-of-the-federal-push-to-override-state-ai-regulation) | Dic 2025; mar 2026 | Verificadas en secundaria | Orden ejecutiva |
| [Library of Congress, China](https://www.loc.gov/item/global-legal-monitor/2026-01-08/china-amended-cybersecurity-law-takes-effect/) | Ene 2026 | Verificada en secundaria | Ley de Ciberseguridad |
| [The Register, Reino Unido](https://www.theregister.com/2026/09/02/uk-cyber-bill-targets-ai-users-not-the-vendors-building-it/5293738) | 2 sep 2026 | Verificada en secundaria | Cyber Security Bill |
| [Bloomberg, DeepSeek](https://www.bloomberg.com/news/articles/2026-04-24/deepseek-unveils-newest-flagship-a-year-after-ai-breakthrough), [TechCrunch](https://techcrunch.com/2026/04/24/deepseek-previews-new-ai-model-that-closes-the-gap-with-frontier-models/) y [Al Jazeera](https://www.aljazeera.com/amp/economy/2026/4/24/chinas-deepseek-unveils-latest-model-a-year-after-upending-global-tech) | 24 abr 2026 | Verificadas en secundaria; rendimiento autodeclarado | Lanzamiento de V4 |
| [CEPA, ISO 42001](https://cepa.org/article/what-counts-as-safe-ai/) | 2026 | Secundaria | Adopción en nube |
| Agregadores y blogs (VentureBeat, OpenRouter, verdict.click, presenc.ai, cobertura de criptomonedas) | Varias | Sin contrastar | Descartados o no usados como hechos |

Aparte, SiliconANGLE (Opus 4.6) y eWeek (Gemini 3.1 Pro) son **verificadas en secundaria** con enlace en las notas. Silicon Canals (titular sobre el artículo 50) y Computerworld (plan de Gemini 4) no tienen enlace en las notas y se citan solo como referencia textual, con la solidez indicada en cada apartado.

### 6.2 Contradicciones sin resolver

Dejo sin resolver las contradicciones siguientes. No he elegido una versión cuando las notas no permiten hacerlo.

**Estado del Ómnibus Digital.** Las notas registran que varias fuentes secundarias coinciden en que el Reglamento (UE) 2026/1744 se publicó el 24 de julio de 2026 y entró en vigor el 27 de julio. Eso choca con la premisa de partida, según la cual la enmienda no estaría confirmada, pero **no está verificado** contra el Diario Oficial, porque EUR-Lex no resolvió. La cronología tampoco cuadra del todo: una fuente sitúa un acuerdo provisional el 7 de mayo de 2026; el Parlamento adoptó su posición el 16 de junio; Cooley data el texto final de trílogo el 29 de junio, y la firma es del 8 de julio. Las notas no explican cómo encajan esas fechas. Hasta que se lea el texto, lo correcto es decir que el Ómnibus **aparece como vigente en fuentes secundarias consistentes, pero sin contrastar en su fuente primaria**.

**Marcado del artículo 50, apartado 2.** Las notas registran que fuentes distintas dan fechas diferentes para las obligaciones de marcado de contenido generado. **Las notas no recogen cuáles son esas fechas ni qué fuente da cada una**, así que no puedo indicar ninguna. Hay una segunda capa: la fecha general de transparencia del 2 de agosto de 2026 procede de un titular, y las fuentes que describen el Ómnibus dicen que no aplaza las obligaciones de transparencia. Por tanto, **no es posible afirmar con las notas si el marcado del apartado 2 es exigible desde el 2 de agosto de 2026**. Es el dato más urgente para cualquier contenido sobre cumplimiento.

**Sandboxes regulatorios.** La fecha original es el 2 de agosto de 2026; un blog la pasa al 2 de agosto de 2027 por el Ómnibus. El Reglamento de ejecución 2026/2487 tiene fecha de 10 de noviembre de 2026, y su entrada en vigor no está confirmada.

**Fecha de la orden ejecutiva de EE. UU.** Las fuentes dan el 11 o el 15 de diciembre de 2025.

**Fecha de Opus 5.5.** Un resultado de búsqueda da el 25 de septiembre; la nota de versión oficial da el 22. Uso el oficial, con la salvedad de que es autodeclarado.

**Opus 5 y OpenAI.** Un agregador atribuye a OpenAI el lanzamiento del 24 de julio, que la nota oficial atribuye a Anthropic. Descarto la atribución a OpenAI, pero solo hay una fuente primaria para la fecha.

**Sonnet 4.8.** Una fuente de junio lo daba como rumor. La lista oficial no lo incluye. Esto descarta su existencia según la fuente oficial, pero no prueba que no exista.

**Brecha de empleo en jóvenes.** Stanford cita un 15 % en la primera versión y un 19 % en la de agosto de 2026; algunas fuentes dan 16 %. La diferencia puede ser de versión o de redacción; las notas no la resuelven.

**Adopción en EE. UU.** Para octubre de 2026, el Census da 24,6 % o 23,8 %, con un cambio de redacción de la pregunta por medio.

**Cuotas de consumo de Gemini.** 25 % frente a 12 %, con medidas distintas.

**Cuota de chips de Nvidia.** Entre el 55-60 % y más del 90 %, con alrededor del 80 % de IDC.

**Demanda de centros de datos.** Una cifra de 945 TWh para 2030 de un sitio, frente a los 970 TWh de la IEA para 2035. No son incompatibles por año, pero el primero no es oficial.

**NYT contra OpenAI.** Un sitio afirma un fallo de 19 de junio de 2026 contrario al *fair use*; ninguna otra fuente lo corrobora. Las notas lo consideran no fiable.

**Sandboxes en España.** La AESIA aparece con 12 proyectos y con fechas de inicio entre diciembre de 2023 y abril de 2025.

**Gemini 3.5 Pro.** Un agregador lo sitúa a mediados de julio; no hay confirmación.

**Directiva sobre IA (AILD).** Las notas indican que la retirada por parte de la Comisión en 2025 procede de mi conocimiento previo y no de una fuente. **No la uso como hecho**.

## 7. Datos pendientes y huecos

Los huecos principales vienen de la red. No pude abrir EUR-Lex, openai.com, blog.google, ec.europa.eu, census.gov, FRED ni el Stanford Digital Economy Lab, y eso condiciona casi todo lo que he dicho sobre el Ómnibus, OpenAI, Google, Eurostat, la Census y los estudios de Stanford. Lo que sigue son los datos que faltan y cómo cerrarlos.

| Dato pendiente | Por qué falta | Cómo cerrarlo |
|---|---|---|
| Texto del Reglamento 2026/1744 y su entrada en vigor | EUR-Lex no resolvió | Abrir [EUR-Lex 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744) y el [texto en EFTA/EEA-Lex](https://www.efta.int/eea-lex/32026r1744) |
| Fechas del marcado del artículo 50(2) | Las notas no recogen las fechas en conflicto | Lectura del texto consolidado del Reglamento 2024/1689 |
| Entrada en vigor del Reglamento 2026/2487 | Dato no confirmado | [EUR-Lex 2026/2487](https://eur-lex.europa.eu/eli/reg_impl/2026/2487/oj/eng) |
| Estándares armonizados de CEN-CENELEC publicados | No revisé jtc21.eu ni la lista de normas citadas en el Diario Oficial | Revisar jtc21.eu y la [página de estandarización de la Comisión](https://digital-strategy.ec.europa.eu/en/policies/ai-act-standardisation) |
| Transposición de la directiva de productos defectuosos a 28 de noviembre | Última cifra de junio de 2026 | Actualizar con la [actualización de Jones Day](https://www.jonesday.com/en/insights/2026/06/the-revised-eu-product-liability-directive-state-of-play-across-eu-member-states-and-evolving-risk-landscape) y EUR-Lex |
| Calendario de OpenAI y Google de 2026 | Dominios no resueltos | Abrir openai.com y blog.google con red permitida |
| Adopción en España (33,6 %) | Solo cobertura de prensa | Verificar en ine.es |
| Adopción en la UE (20,0 %) | Fragmento de búsqueda | Abrir la [nota de Eurostat](https://ec.europa.eu/eurostat/web/products-eurostat-news/w/ddn-20251211-2) |
| Serie quincenal del Census | Cifra no verificada | Revisar [census.gov/hfp/btos](https://www.census.gov/hfp/btos) |
| Estudios de Stanford (Canaries y AI Index completo) | Solo resúmenes y cobertura | Abrir [digitaleconomy.stanford.edu](https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/) y la [actualización de agosto de 2026](https://digitaleconomy.stanford.edu/news/canariesaug26/) |
| Texto completo de Epoch AI y del preprint 2603.28576 | Solo resúmenes | Leer los documentos completos |
| Informe original de MIT NANDA | Solo prensa; el 95 % circula sin matiz | Buscar el documento y su metodología |
| Estado de Bartz (aprobación final) y de NYT | Solo cobertura y rastreadores | Revisar el docket en CourtListener, que citan las notas |
| Ley de Colorado tras abril de 2026 | Sin dato posterior | Revisar fuentes del estado |
| Presentación de la ley de IA de frontera del Reino Unido | Sin confirmación hasta noviembre | Revisar el Parlamento |
| Gemini 3.5 Pro y Gemini 4 | Sin fecha confirmada | Revisar blog.google |
| Consumo energético por modelo y por consulta | No encontrado en fuentes primarias de 2026 | Buscar en informes técnicos de los laboratorios |
| Agua y emisiones de centros de datos | No encontradas con fuente primaria | Buscar en la IEA |
| Aseguradoras y riesgos de IA | No investigado | Nueva búsqueda específica |
| Anteproyecto español de gobernanza de IA | No revisado | Revisar el texto en el BOE o en la web del Ministerio |
| Actuaciones de autoridades de competencia sobre IA | No encontradas | Buscar en FTC, DOJ, Comisión Europea y CMA |
| Pérdida de habilidades y criterio humano | No investigado | Nueva búsqueda sobre estudios de control de calidad y diagnóstico |
| Multimodalidad (visión, audio, vídeo) en 2026 | Una mención sin contrastar | Búsqueda específica |
| Incidentes de ciberseguridad con IA | Sin datos cuantitativos | Buscar informes de seguridad |
| Benchmarks independientes de robótica | No encontrados | Buscar en fuentes académicas |
| Caso auditado de retorno de IA en empresa | No encontrado en revistas revisadas por pares | Buscar estudios con auditoría |

Dos huecos afectan al núcleo del informe. El primero es la **ausencia de evidencia verificada de retorno económico en empresas**. Lo más cercano son estudios de productividad por tarea, y las encuestas de proveedores no lo sustituyen. El segundo es la **falta de un benchmark de coste por tarea**, que permitiría saber si la caída del precio por token se traduce en ahorro real.

## 8. Ángulos posibles para contenido

**La fecha que puede costar un incumplimiento.** El plazo de transposición de la directiva de productos defectuosos vence el 9 de diciembre de 2026, a once días de la fecha de referencia. Es un hecho con fecha cierta, pero el estado de transposición en la mayoría de países no está verificado a noviembre. El ángulo útil es explicar quién responde cuando un producto con IA falla, con el requisito de contrastar el estado nacional antes de publicar.

**Lo que el Ómnibus cambia y lo que no.** El ángulo más valioso y el más arriesgado. Hay consenso entre fuentes secundarias en las fechas de alto riesgo (2 de diciembre de 2027 y 2 de agosto de 2028), pero el artículo 50(2) es un punto abierto. Antes de publicar nada sobre fechas, hay que leer el texto de EUR-Lex.

**Del demo al despliegue, con la fiabilidad como medida.** Princeton ofrece una métrica concreta, pass^k frente a pass@k, que explica por qué un agente que impresiona en una demostración puede fallar en producción. Es un ángulo que no necesita cifras no verificadas.

**Menos contrataciones de jóvenes, no despidos.** El dato de Stanford (19 % por debajo del esperado) es llamativo, pero su causalidad es discutida y Yale no encuentra efecto agregado. El ángulo honesto es el debate entre métodos. Hay que presentar las dos lecturas.

**El token se abarata, la factura sube.** Epoch AI (caída de 47 % trimestral, con ritmo que se frena) y Gartner (el gasto total de inferencia sube) son compatibles y se pueden explicar sin tecnicismos. Es un ángulo de negocio con fuentes verificadas en resumen.

**Productividad: retardo de medición o espejismo.** El Banco de España lo plantea así, con la advertencia de que es correlación. La OCDE no encuentra prima en los datos de base, y el Banco Mundial dice que el 90 % de las empresas aún no ve impacto. Es un ángulo que pide cuidado con las cifras de prensa, porque la brecha de 2.700 a 6.300 euros procede de cobertura.

**Cuánto usan la IA las empresas españolas.** La cifra del INE (33,6 % en el primer trimestre de 2026) frente al 20 % de la UE en 2025 es un titular natural. Antes de publicarlo hay que confirmar la cifra en ine.es y tener en cuenta que son periodos distintos.

**Quién tiene el copyright del entrenamiento.** Bartz (acuerdo de unos 1.500 millones de dólares, aprobado en julio de 2026) frente a NYT (sin sentencia). Es un tema con debate real y sin respuesta, y el ángulo es explicar por qué el acuerdo no resolvió la pregunta de fondo.
