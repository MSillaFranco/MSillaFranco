# Estado técnico de la innovación en IA (fecha de referencia: 28 de noviembre de 2026)

## Cómo leer estas notas

Etiquetas de verificación usadas en cada dato:

- **Verificado (primaria)**: fuente independiente o documento técnico de la organización que lo produce (paper, preprint, organismo de investigación, comunicado de prensa de un tercero). Si solo vi el resumen o el fragmento que devolvió el buscador, lo indico.
- **Verificado (medio)**: reportado por un medio de referencia (Bloomberg, TechCrunch, Al Jazeera, Reuters, eWeek, etc.), no contrastado con la fuente original.
- **Autodeclarado**: afirmación de la propia empresa (blog, release notes, tarjeta de modelo). Las cifras de rendimiento son autodeclaradas salvo que se indique lo contrario.
- **Sin contrastar**: fecha o cifra que aparece solo en agregadores, blogs o resultados de búsqueda que no pude abrir. No la uso como dato firme.
- **Inferido**: conclusión mía a partir de los datos anteriores.

Limitación del método: solo pude leer dos páginas oficiales (release notes de Anthropic y la lista de modelos de Anthropic en su página de soporte). Los dominios openai.com y blog.google no resolvieron desde esta sesión (red bloqueada), así que todo lo de OpenAI y Google Gemini de 2026 viene de resultados de búsqueda y está sin contrastar en su mayoría. Algunas fuentes de búsqueda se contradicen entre sí; los conflictos se señalan donde aparecen.

---

## 1. ¿Qué modelos y capacidades se han lanzado o anunciado en 2026, y en qué fechas?

### Takeaway
Anthropic es el único laboratorio cuyo calendario de 2026 pude leer en una fuente oficial, y muestra una cadencia de lanzamientos de varios modelos al trimestre. OpenAI (GPT-5.5 en abril, familia GPT-5.6 en verano) y Google (Gemini 3.1 en febrero y marzo) tienen fechas reportadas por medios y agregadores, pero no pude confirmarlas en sus propias páginas. DeepSeek publicó V4 en abril de 2026 con cobertura de medios de referencia.

### Cited Findings

**Anthropic (fuente oficial, autodeclarado en cuanto a capacidades; fechas de lanzamiento documentadas por la propia empresa)**
- Calendario de modelos 2026 según las release notes oficiales: Opus 4.6 (2026-02-05), Sonnet 4.6 (2026-02-17), Opus 4.7 (2026-04-16), Opus 4.8 (2026-05-28), Fable 5 (2026-06-09), Sonnet 5 (2026-06-30), Opus 5 (2026-07-24), Fable 5.1 y Mythos 5.1 (2026-09-01), Opus 5.5 (2026-09-22), Sonnet 5.5 (2026-09-28), Haiku 5.5 (2026-10-07). — [Claude release notes](https://support.claude.com/en/articles/12138966-release-notes.md). Autodeclarado.
- Opus 4.6 incluyó ventana de contexto de 1M tokens y "adaptive thinking" según la cobertura de medios de febrero. Verificado (medio): [SiliconANGLE](https://siliconangle.com/2026/02/05/anthropic-rolls-claude-opus-4-6-1-million-token-context-support/).
- Las release notes indican que el acceso a Fable 5 y Mythos 5 se suspendió el 2026-06-12 y se restauró el 2026-07-01. Autodeclarado. [Claude release notes](https://support.claude.com/en/articles/12138966-release-notes.md).
- Haiku 5.5 aparece en la lista oficial. Es coherente con el identificador de modelo de esta sesión, pero eso no es una verificación independiente.

**OpenAI (sin contrastar en fuente primaria)**
- GPT-5.5 se lanzó en abril de 2026, según un resumen de cobertura sobre DeepSeek V4 que menciona su lanzamiento el mismo día. Verificado (medio) solo de forma indirecta: [Bloomberg, 24-abr-2026, sobre DeepSeek](https://www.bloomberg.com/news/articles/2026-04-24/deepseek-unveils-newest-flagship-a-year-after-ai-breakthrough). El texto de esa fuente menciona el lanzamiento de GPT-5.5 en esas fechas; no leí la nota completa.
- Familia GPT-5.6 (Sol, Terra, Luna): vista previa limitada el 26 de junio de 2026 y disponibilidad general el 9 de julio, según resultados de búsqueda que enlazan a openai.com. Sin contrastar: no pude abrir openai.com.
- Recortes de precio reportados: Luna -80% y Terra -20% el 30 de julio; Sol -20% o más en API el 21 de agosto (vigencia de tres meses). Sin contrastar.
- Afirmación de que una orden ejecutiva obliga a ofrecer modelos al gobierno hasta 30 días antes de su lanzamiento. Sin contrastar y poco fiable: aparece en un agregador y no la he podido confirmar. No la uso como hecho.
- Conflicto: un agregador asigna a OpenAI el lanzamiento del 24 de julio. Ese día corresponde a Claude Opus 5 según las release notes oficiales de Anthropic. Descarto esa atribución.

**Google DeepMind (sin contrastar salvo lo indicado)**
- Gemini 3.1 Pro en vista previa el 19 de febrero de 2026, y Gemini 3.1 Flash-Lite el 3 de marzo. Verificado (medio): [eWeek](https://www.eweek.com/fr/news/google-gemini-3-1-pro-launch-complex-reasoning/). La fecha de Flash-Lite procede de un resumen de búsqueda sin enlace directo.
- Gemini 3.5 Flash y Gemini Omni (vídeo multimodal) aparecen en junio de 2026 sin fecha exacta. Sin contrastar.
- Gemini 3.5 Pro: se esperaba en la conferencia de mayo y se retrasó. Un agregador dice que aparecería a mediados de julio. Sin contrastar; no confirmé su lanzamiento.
- Gemini 4: un informe de Computerworld del 25 de septiembre de 2026 dice que Google planea lanzarlo antes de final de año. Verificado (medio) como anuncio de planes. Un resultado de búsqueda menciona un "Gemini 4 Hydrogen" lanzado el 16 de noviembre; procede de una fuente de baja calidad y no lo tomo como dato.

**DeepSeek (verificado en medios de referencia; cifras de la propia empresa)**
- DeepSeek-V4, en versiones V4-Pro y V4-Flash, se presentó el 24 de abril de 2026. Verificado (medio): [TechCrunch](https://techcrunch.com/2026/04/24/deepseek-previews-new-ai-model-that-closes-the-gap-with-frontier-models/) y [Al Jazeera](https://www.aljazeera.com/amp/economy/2026/4/24/chinas-deepseek-unveils-latest-model-a-year-after-upending-global-tech).
- Según cobertura, V4-Pro tiene 1,6 billones de parámetros totales y 49.000 millones activos, y V4-Flash 284.000 millones totales y 13.000 millones activos. Las cifras proceden de un medio secundario; la especificación oficial no la leí. Verificado (medio) con reservas.
- La compañía afirma que V4-Pro-Max supera a otros modelos abiertos y en algunas tareas a GPT-5.2 y Gemini 3.0 Pro. Autodeclarado: [TechCrunch](https://techcrunch.com/2026/04/24/deepseek-previews-new-ai-model-that-closes-the-gap-with-frontier-models/).
- Contexto de 1 millón de tokens y ejecución sobre chips Ascend de Huawei, según cobertura de medios. Verificado (medio).
- No encontré información posterior a abril sobre una versión final de V4. Sin datos.

**Otros**
- Kimi K3 (Moonshot AI), de 2,8 billones de parámetros, se mencionó en julio de 2026. Sin contrastar (solo en un agregador).

**Índice de referencia independiente**
- Stanford AI Index 2026, publicado el 13 de abril de 2026. Resumen oficial: la capacidad sigue creciendo y la medición y la gobernanza van por detrás. Verificado (primaria) en el marco general: [Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report). No pude abrir el informe completo; las cifras que usan los resúmenes secundarios (paridad EE. UU.-China de unos 2,7 %, adopción de IA generativa del 53 %) están sin contrastar.

### Inferences
- La cadencia de Anthropic en 2026 es de varias versiones por trimestre. Si esa tendencia continúa, es razonable esperar nuevos modelos con poca antelación. Inferido.
- Los tres grandes laboratorios de EE. UU. publican modelos de categoría alta (flagship, media y económica) en familias. Inferido de las denominaciones Sol/Terra/Luna y Opus/Sonnet/Haiku, pendiente de confirmar en primaria.

### Gaps
- No pude abrir openai.com ni blog.google: el calendario de OpenAI y Google de 2026 está sin contrastar en fuente primaria. Hace falta permitir esos dominios para cerrar este punto.
- Estado de Gemini 3.5 Pro y de cualquier Gemini 4 publicado a noviembre de 2026: sin dato verificado.
- Cifras de rendimiento de todos los modelos: son autodeclaradas. No encontré benchmarks independientes en esta búsqueda.

---

## 2. ¿Qué avances en agentes y automatización tienen despliegue real y cuáles siguen en demostración?

### Takeaway
Los agentes tienen despliegue real en tareas acotadas (sobre todo programación y flujos de oficina), pero la fiabilidad en tareas largas sigue baja. Las funciones más recientes de Anthropic están en beta o en vista previa; solo Cowork tiene disponibilidad general (abril de 2026).

### Cited Findings

**Productos de agentes de Anthropic (calendario oficial, autodeclarado)**
- Cowork: programación de tareas (2026-02-25); acceso desde el teléfono en vista previa (2026-03-17); uso del ordenador en vista previa (2026-03-23); disponibilidad general en macOS y Windows (2026-04-09); versión web y móvil en beta (2026-07-07). [Release notes](https://support.claude.com/en/articles/12138966-release-notes.md).
- Claude Tag, para delegar tareas desde Slack (2026-06-23). Autodeclarado.
- Claude Duet, agente proactivo, en vista previa de investigación (2026-10-21). Autodeclarado.
- Claude Meetings, con Claude como participante en Google Meet, en beta (2026-11-12). Autodeclarado.
- Uso del ordenador en beta para planes Team y Enterprise (2026-11-20). Autodeclarado.
- Estado de conjunto: solo Cowork tiene disponibilidad general. El resto está en beta o vista previa. Verificado en la fuente oficial, en cuanto a estado de producto.

**Encuestas y estudios de despliegue**
- Berkeley et al., "Measuring Agents in Production" (arXiv 2512.04123): 20 entrevistas y una encuesta a 306 profesionales, con 86 sistemas en producción o piloto, trabajo de campo de abril a noviembre de 2025. La mayoría de los equipos construye sus propias soluciones en lugar de usar frameworks. Verificado (primaria, preprint). Leí el resumen de búsqueda, no el texto completo. [arXiv](https://arxiv.org/abs/2512.04123).
- Deloitte (abril de 2026, más de 3.200 líderes): el 23 % de las empresas usa agentes de IA al menos de forma moderada, y el 74 % espera llegar a ese nivel en dos años. Sin contrastar: cifra de un resumen; no abrí el informe de Deloitte.
- LangChain (más de 1.300 encuestados): cerca de la mitad dice tener agentes en producción. Sin contrastar: no abrí el informe.
- Las cifras de "11 % en producción" y "41 % con ROI positivo" circulan en blogs sin fuente primaria. Descarto esas cifras.

**Fiabilidad**
- Princeton, "Towards a Science of AI Agent Reliability" (arXiv 2602.16666): propone 12 métricas en 4 dimensiones y evalúa 14 modelos en dos benchmarks. Hallazgo principal: las mejoras de capacidad han mejorado poco la fiabilidad, y existe una brecha grande entre resolver una tarea una vez (pass@k) y resolverla de forma consistente en repeticiones (pass^k). Verificado (primaria, preprint). Leí el resumen. [arXiv](https://arxiv.org/html/2602.16666). Panel de seguimiento: [HAL Princeton](https://hal.cs.princeton.edu/reliability).
- Síntesis de julio de 2026 (arXiv 2607.05775): revisa 27 trabajos sobre 19 benchmarks y concluye que las mejoras se concentran en uso de herramientas de un solo turno, navegación web de horizonte corto y programación acotada. Verificado (primaria, preprint). Leí el resumen. [arXiv](https://arxiv.org/abs/2607.05775).
- Un artículo de VentureBeat atribuye al Stanford AI Index la cifra de que los agentes fallan aproximadamente uno de cada tres intentos en benchmarks estructurados, y errores de hasta el 42 % en evaluaciones muy usadas. Sin contrastar: no lo encontré en el informe.
- Tasa de éxito en OSWorld de unos 12 % a unos 66 % en un año, según resúmenes del Stanford AI Index. Sin contrastar.

### Inferences
- "Despliegue real" hoy significa sobre todo programación asistida y flujos acotados con supervisión humana. Las demostraciones de agentes autónomos de largo horizonte siguen fuera de producción en la mayoría de los casos. Inferido de los estudios de fiabilidad y de la disponibilidad de productos.
- La brecha entre pass@k y pass^k sugiere que los agentes que parecen capaces en demostraciones pueden fallar al repetir la tarea en producción. Inferido.

### Gaps
- No encontré estudios independientes sobre el impacto económico real de los agentes en 2026 con datos verificados.
- Las estadísticas de adopción dependen de definiciones de "producción" que varían mucho entre encuestas. No hay una cifra única fiable.

---

## 3. ¿Qué avances en eficiencia (coste, energía, modelos pequeños) están documentados?

### Takeaway
El coste por unidad de capacidad cae muy rápido según análisis independientes, pero el gasto total de inferencia puede subir porque el consumo de tokens crece más deprisa. Los modelos pequeños y económicos son una línea de producto activa. Los datos de energía son escasos.

### Cited Findings

**Coste**
- Epoch AI (22 de septiembre de 2026): el coste de alcanzar un nivel dado de rendimiento cayó cerca de un 47 % por trimestre en los últimos tres años, y ese ritmo se está frenando. Verificado (primaria, organismo de investigación). Leí solo el resumen del buscador, no el informe completo. [Epoch AI](https://epoch.ai/publications/the-plunging-price-of-thought).
- Gartner (25 de marzo de 2026): prevé que en 2030 ejecutar un LLM de un billón de parámetros costará a los proveedores más de un 90 % menos que en 2025, pero que el coste total de inferencia subirá porque el consumo crece más deprisa. Verificado (primaria, comunicado de prensa; es una predicción). [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-03-25-gartner-predicts-that-by-2030-performing-inference-on-an-llm-with-1-trillion-parameters-will-cost-genai-providers-over-90-percent-less-than-in-2025).
- Preprint de arXiv (marzo de 2026, 2603.28576): documenta una caída de unas 600 veces en el precio de los tokens entre 2020 y 2026, con datos de OpenRouter y Epoch AI. Verificado (primaria, preprint), pero solo leí el resumen de búsqueda, no el texto completo. [arXiv](https://arxiv.org/html/2603.28576v1).
- Índices de precio por token: un índice de mercado llegó a unos 0,97 dólares por millón de tokens el 1 de septiembre de 2026, tras una caída de cerca del 43 % desde finales de mayo. Sin contrastar: solo en agregadores y cobertura de criptomonedas.
- "La mitad del coste cada dos meses" (DEV Community, KuCoin): sin contrastar.

**Modelos pequeños y económicos**
- Claude Haiku 5.5 (7 de octubre de 2026), presentado como el modelo más barato y rápido de Anthropic. Autodeclarado: [release notes](https://support.claude.com/en/articles/12138966-release-notes.md).
- Anthropic afirma que Opus 5.5 cuesta un 40 % menos de ejecutar que Opus 5. Autodeclarado: [release notes](https://support.claude.com/en/articles/12138966-release-notes.md), en la entrada del modelo; no verifiqué la cifra.
- Gemini 3.1 Flash-Lite (3 de marzo de 2026) como la opción de menor coste de la familia Gemini 3. Verificado (medio) solo en parte: fecha de un resumen de búsqueda.
- Luna (familia GPT-5.6) con recorte de precio del 80 %. Sin contrastar.
- Dos modelos de NVIDIA para control de humanoides, SONIC (42 millones de parámetros, 20 de febrero de 2026), aparecen en cobertura de prensa. Sin contrastar.

**Energía**
- No encontré datos verificados de consumo energético por modelo en 2026. No lo doy por documentado.

### Inferences
- La eficiencia por token mejora mucho, pero el coste por respuesta correcta puede no bajar en tareas de razonamiento largo, porque los modelos de razonamiento usan más tokens. Inferido de la advertencia de Gartner y de la lógica de consumo. Hace falta un benchmark de coste por tarea para confirmarlo.

### Gaps
- Consumo energético de inferencia por modelo o por consulta, en fuentes primarias de 2026: no encontrado.
- Eficiencia de entrenamiento de los modelos de 2026 (costes de cómputo declarados): no encontrado en fuentes verificables.
- El informe completo de Epoch AI y el texto del preprint de arXiv 2603.28576 no se leyeron.

---

## 4. ¿Qué limitaciones técnicas reconocidas siguen abiertas?

### Takeaway
La limitación más documentada es la fiabilidad: los modelos puntúan alto en benchmarks pero fallan con frecuencia al repetir tareas, en horizontes largos o fuera de dominios estrechos. Los benchmarks mismos tienen problemas de medición. En IA física, la mayoría de los avances son demostraciones o planes, no despliegues.

### Cited Findings
- Princeton (arXiv 2602.16666): la capacidad (pass@k) y la fiabilidad (pass^k) divergen mucho en todos los modelos evaluados. Verificado (primaria, preprint, resumen). [arXiv](https://arxiv.org/html/2602.16666).
- Síntesis arXiv 2607.05775: los fallos recurrentes en uso de herramientas y planificación quedan ocultos por las cifras agregadas. Verificado (primaria, preprint, resumen). [arXiv](https://arxiv.org/abs/2607.05775).
- Stanford AI Index 2026: la medición y la gobernanza de la IA avanzan más despacio que la tecnología. Verificado (primaria, marco general). [Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report).
- Gartner: el aumento del consumo de tokens puede anular la caída de precios por token. Verificado (primaria, predicción). [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-03-25-gartner-predicts-that-by-2030-performing-inference-on-an-llm-with-1-trillion-parameters-will-cost-genai-providers-over-90-percent-less-than-in-2025).

**IA física (robótica)**
- Modelos fundacionales para robots anunciados en 2026: NVIDIA Isaac GR00T N1.6 (CES, enero); SONIC (febrero); AGIBOT GO-2 (9 de abril); Genesis AI GENE-26.5 (manos destreza); Galbot AstraBrain WAM; Matrix Robotics WAVE (WAIC, julio). Sin contrastar en fuente de la empresa: los datos vienen de prensa especializada y comunicados reproducidos por medios. Son afirmaciones de rendimiento autodeclaradas.
- Planes: LG presentará un humanoide bípedo basado en GR00T en el primer trimestre de 2027; el humanoide de referencia de NVIDIA y Unitree estará disponible a finales de 2026. Anuncios de planes, autodeclarados. Sin contrastar.
- Una startup planea desplegar 50.000 humanoides en 2027. Autodeclarado y sin contrastar; lo incluyo solo como señal de expectativa.

### Inferences
- En IA física, el paso de demostración a despliegue está todavía muy lejos según lo que documentan las fuentes. Inferido: no encontré datos verificados de despliegues comerciales a escala.
- Las limitaciones de fiabilidad en agentes son el principal freno para pasar de demo a producción. Inferido de la combinación de los estudios anteriores.

### Gaps
- Datos independientes de rendimiento de modelos de robótica en tareas reales: no encontrados.
- Multimodalidad (visión, audio, vídeo) en 2026: solo tengo una mención sin contrastar (Gemini Omni). No hice búsqueda específica sobre multimodal, así que este bloque queda sin cubrir.
- Seguridad y uso indebido de capacidades ciberofensivas: la cobertura de GPT-5.6 Sol lo menciona, pero no pude verificarlo en fuente primaria.

---

## Lista de fuentes primarias consultadas (leídas o con resumen verificado)

- [Claude release notes (Anthropic)](https://support.claude.com/en/articles/12138966-release-notes.md): leída completa. Autodeclarada.
- [Stanford HAI, AI Index 2026](https://hai.stanford.edu/ai-index/2026-ai-index-report): solo página de resumen. Verificada en el marco general.
- [Gartner, 25-mar-2026](https://www.gartner.com/en/newsroom/press-releases/2026-03-25-gartner-predicts-that-by-2030-performing-inference-on-an-llm-with-1-trillion-parameters-will-cost-genai-providers-over-90-percent-less-than-in-2025): resultado de búsqueda, no página completa.
- [arXiv 2512.04123, Measuring Agents in Production](https://arxiv.org/abs/2512.04123): resumen.
- [arXiv 2602.16666, Princeton](https://arxiv.org/html/2602.16666): resumen.
- [arXiv 2607.05775, síntesis de fallos de agentes](https://arxiv.org/abs/2607.05775): resumen.
- [arXiv 2603.28576, caída de precio de tokens](https://arxiv.org/html/2603.28576v1): resumen.
- [Epoch AI, 22-sep-2026](https://epoch.ai/publications/the-plunging-price-of-thought): resumen.

## Fuentes no accesibles desde esta sesión

- openai.com (lanzamientos de GPT-5.5 y GPT-5.6): error de resolución de DNS.
- blog.google (novedades de Gemini de julio de 2026): error de resolución de DNS.
- Otras fuentes oficiales de DeepSeek, Meta, Mistral y Z.ai no las consulté en esta sesión.

## Conflictos entre fuentes

- Opus 5.5: el resultado de búsqueda dice 25 de septiembre; la release note oficial dice 22 de septiembre. Uso la fecha oficial.
- Sonnet 4.8: una fuente de junio lo daba como rumor. Las release notes oficiales no listan ningún Sonnet 4.8. Descarto que exista según la fuente oficial.
- Opus 5 en julio: un agregador lo atribuye a OpenAI; la release note oficial lo atribuye a Anthropic (24 de julio). Uso Anthropic.
