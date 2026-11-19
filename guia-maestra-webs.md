# 📘 Documento Maestro para la Creación de Sitios Web Profesionales

> **Versión:** 1.5
> **Propósito:** Este documento es una guía viva, agnóstica de tecnología, pensada para dar a cualquier agente de IA (o a cualquier diseñador/desarrollador) el contexto necesario para construir un sitio web profesional, con identidad propia y sin aspecto de "hecho a medias con IA".

---

## Índice

*(Los enlaces funcionan en visores que soportan anclas de Markdown; si no, usa el número de parte como referencia.)*

- [Resumen Ejecutivo (Versión Corta)](#resumen-ejecutivo-versión-corta)
- [Parte 0 — Cómo usar este documento](#parte-0--cómo-usar-este-documento)
- [Parte 1 — Principios Rectores](#parte-1--principios-rectores)
- [Parte 2 — Anti-Vibecoding: Checklist Agresivo](#parte-2--anti-vibecoding-checklist-agresivo)
- [Parte 3 — Análisis de Competencia](#parte-3--análisis-de-competencia)
- [Parte 4 — Identidad y Diferenciación Visual](#parte-4--identidad-y-diferenciación-visual)
- [Parte 5 — Arquitectura de la Información y Estructura](#parte-5--arquitectura-de-la-información-y-estructura)
- [Parte 6 — Sistema de Diseño](#parte-6--sistema-de-diseño-agnóstico-de-herramienta)
- [Parte 7 — Contenido y Copywriting](#parte-7--contenido-y-copywriting)
- [Parte 8 — UX, Interacción y Microinteracciones](#parte-8--ux-interacción-y-microinteracciones)
- [Parte 9 — Accesibilidad](#parte-9--accesibilidad)
- [Parte 10 — Rendimiento y Optimización](#parte-10--rendimiento-y-optimización-principios-generales)
- [Parte 11 — Seguridad](#parte-11--seguridad)
- [Parte 12 — SEO y Metadatos](#parte-12--seo-y-metadatos)
- [Parte 13 — Responsive / Multidispositivo](#parte-13--responsive--multidispositivo)
- [Parte 14 — Elementos de Profesionalismo Obligatorios](#parte-14--elementos-de-profesionalismo-obligatorios)
- [Parte 15 — Proceso de Trabajo con IA](#parte-15--proceso-de-trabajo-con-ia-cómo-pedir-cosas-paso-a-paso)
- [Parte 16 — Checklist Final de Calidad](#parte-16--checklist-final-de-calidad)
- [Parte 17 — Requisitos Obligatorios para Salir a Producción](#parte-17--requisitos-obligatorios-para-salir-a-producción)
- [Parte 18 — Voz de Marca](#parte-18--voz-de-marca)
- [Parte 19 — Analítica y Medición](#parte-19--analítica-y-medición)
- [Parte 20 — E-commerce: Consideraciones Específicas](#parte-20--e-commerce-consideraciones-específicas)
- [Parte 21 — Sitios Multidioma](#parte-21--sitios-multidioma)
- [Parte 22 — Prompt Maestro para Empezar un Proyecto desde Cero](#parte-22--prompt-maestro-para-empezar-un-proyecto-desde-cero)
- [Anexo A — Herramientas Sugeridas: Plugins y Skills para Claude Code y Codex](#anexo-a--herramientas-sugeridas-plugins-y-skills-para-claude-code-y-codex)
- [Anexo B — Plantillas Legales Base (España/UE)](#anexo-b--plantillas-legales-base-españaue)

---

## Resumen Ejecutivo (Versión Corta)

Para cuando no se pueda pasar el documento completo como contexto: esto es lo mínimo irrenunciable, condensado de las Partes 2, 9, 11 y 17.

**Nunca:**
- Gradientes genéricos morado-azul, fondo blanco plano sin matices, colores arcoíris sin criterio.
- Iconos de librería genérica sin criterio, drop shadows o glassmorphism de moda sin razón de marca.
- Tarjetas idénticas en grid de 3, bento grids por defecto, franjas decorativas sin función real.
- Tipografías "de moda de IA" (Inter, Geist, Space Grotesk) usadas sin ninguna decisión de identidad.
- Copy de relleno genérico, em dashes en exceso, la muletilla "no es X, es Y", testimonios inventados.

**Siempre:**
- Un elemento visual de identidad propio y reconocible, derivado de la personalidad de marca.
- Un sistema de diseño coherente (tipografía, color, espaciado), nunca el default de la herramienta.
- HTTPS, cero enlaces rotos, formularios probados de extremo a extremo, cero placeholders en producción.
- 404 personalizada, robots.txt/sitemap correctos, metadatos completos en todas las páginas.
- Datos de contacto y legales consistentes en todo el sitio.
- Accesibilidad básica (contraste AA, navegación por teclado, alt text) y pruebas cross-browser antes de publicar.
- Formularios y accesos protegidos frente a spam, inyecciones y fuerza bruta; datos de usuario tratados con el mínimo necesario.

Para el detalle completo de cada punto: ver Parte 2 (anti-vibecoding), Parte 9 (accesibilidad), Parte 11 (seguridad) y Parte 17 (requisitos de producción).

---

## PARTE 0 — Cómo usar este documento

- Este documento es **agnóstico de tecnología**: no menciona frameworks, lenguajes ni librerías. Sirve igual para una landing en HTML puro que para una app en React, un sitio en WordPress o un e-commerce. La única excepción deliberada es el Anexo A (herramientas para Claude Code y Codex); los nombres de tipografías o librerías que aparecen en la Parte 2 son ejemplos de patrones a evitar, no recomendaciones.
- Está dividido en **partes independientes**. Puedes copiar una sola parte y pegarla como prompt cuando quieras que un agente de IA se enfoque solo en esa dimensión del proyecto (ej: "aplícame la PARTE 6 a este diseño").
- Al empezar un proyecto nuevo, lo ideal es pasar el documento **completo** como contexto inicial, y luego ir dando instrucciones concretas del proyecto (rubro, público, tono de marca).
- Este documento **no sustituye el brief del proyecto concreto** (nombre, sector, público objetivo, referencias). Es la capa de "estándares de calidad" que se aplica siempre, por encima de cualquier brief.
- Iremos añadiendo, corrigiendo y afinando secciones con el tiempo. Cuando algo no funcione en la práctica, se ajusta aquí.

---

## PARTE 1 — Principios Rectores

Estos son los principios que gobiernan cualquier decisión de diseño o desarrollo en el proyecto:

1. **Identidad antes que plantilla.** Ninguna decisión de diseño se toma "porque es lo normal" o "porque es lo que trae por defecto la herramienta". Todo debe poder justificarse en función de la marca y el usuario.
2. **Menos, pero mejor.** Se prioriza la claridad y la reducción de ruido visual e informativo frente a "meter más cosas".
3. **Coherencia sistemática.** Todo el sitio se rige por un sistema (de color, tipografía, espaciado, tono) definido una vez y aplicado sin excepciones injustificadas.
4. **El usuario primero.** Cada página tiene un objetivo claro para quien la visita (informarse, comprar, contactar, confiar). El diseño se subordina a ese objetivo.
5. **Terminado de verdad, no "aparentemente terminado".** Se cubren los casos límite: estados vacíos, errores, pantallas de carga, contenido largo/corto, distintos dispositivos. Un sitio profesional no se rompe cuando alguien se sale del camino esperado.
6. **Rendimiento y accesibilidad no son opcionales.** Son parte de la definición de "terminado", no un extra de última hora.

---

## PARTE 2 — Anti-Vibecoding: Checklist Agresivo

Este es uno de los focos más importantes del documento. "Vibecoding" aquí se refiere a esa sensación de sitio genérico, montado rápido con IA, que cualquiera reconoce a simple vista. Hay que perseguir activamente y eliminar estos patrones:

### 🚩 Señales delatoras a evitar SIEMPRE

**Visuales / diseño:**
- **Gradientes genéricos** (típicamente morado-azul) como fondo de hero o recurso decorativo por defecto, sin ninguna razón de marca.
- **Fondo blanco puro (#FFFFFF) plano**, sin matices ni ningún tono propio de marca — el "lienzo en blanco" que no dice nada.
- **Colores arcoíris / multicolor sin criterio**: cada icono, tarjeta o sección de un color distinto solo "para dar variedad", sin lógica de sistema de color.
- **Iconos de librerías genéricas de moda usados sin criterio** (ej: sets tipo Lucide u otros equivalentes), todos del mismo estilo, colocados como relleno visual sin aportar significado ni personalidad.
- **Drop shadows / sombras suaves flotantes en todo** (esa estética "SaaS genérico" de los últimos años) aplicadas por defecto, sin razón compositiva.
- **Liquid glass / glassmorphism** aplicado como efecto de moda porque "queda moderno", sin que aporte nada a la identidad del proyecto.
- **Tarjetas (cards) idénticas en grid de 3**, todas con: icono arriba, título centrado, párrafo corto, sin ninguna variación ni jerarquía.
- **Bento grid usado como estructura por defecto** cuando el contenido no pide realmente ese tipo de composición modular — se ha convertido en el nuevo "grid de 3 tarjetas".
- **Franjas o bandas de color decorativas** (arriba, en medio de secciones) sin ninguna función real, solo puestas "para que se vea diseñado".
- **Ventana de terminal/código como elemento decorativo**, usada como cliché visual de "producto tech" incluso cuando el proyecto no tiene nada que ver con desarrollo.
- **Tipografía "de moda de la IA"** (ej: Inter, Geist, Space Grotesk) usada por defecto sin ninguna decisión de identidad detrás — es reconocible precisamente porque la usa todo el mundo por igual.
- **Simetría perfecta y centrado absoluto en todo**, sin ningún punto de tensión o asimetría intencional.
- **Secciones inconexas apiladas verticalmente**, sin ningún hilo narrativo entre ellas (parece un checklist de secciones "obligatorias" pegadas una tras otra).
- **Paleta de color "segura" por defecto**: azul corporativo + gris + blanco, sin ningún color que la marca pueda reclamar como propio.
- **Micro-interacciones inexistentes o genéricas** (todo estático, o el típico hover que solo cambia opacidad).
- **Imágenes de stock reconocibles** (gente sonriendo en oficina, apretones de manos, "diversidad de stock").
- **Emojis usados como iconos** en interfaces "serias" (✅ 🚀 💡 en títulos o bullets).

**Copywriting / contenido:**
- **Copy de relleno tipo IA**: frases como "Soluciones innovadoras para un mundo en constante cambio" o "Llevamos tu negocio al siguiente nivel", sin ninguna especificidad real.
- **Em dashes (—) usados de forma masiva** en el texto: es uno de los delatores más claros de copy generado por IA y no revisado por una persona.
- **La estructura retórica "No es X, es Y"** repetida como recurso de escritura — reconocible al instante como muletilla de texto generado por IA.
- **Testimonios o reseñas falsas/inventadas**: nombres genéricos, cargos vagos, fotos de stock, citas que suenan a marketing y no a una persona real. Si no hay testimonios reales todavía, es mejor no inventarlos.
- **Botones y CTAs sin jerarquía**: todo del mismo color/tamaño, sin distinguir acción primaria de secundaria.

### ✅ Contramedidas obligatorias

- Definir **al menos un elemento visual "de firma"** propio del proyecto (una forma, un patrón, un tratamiento tipográfico, una manera concreta de tratar las imágenes) que no se vea en cualquier otro sitio.
- Introducir **asimetría deliberada** en al menos algunas secciones: composiciones no centradas, tamaños desiguales, ritmo visual variable.
- Variar la estructura de sección en sección: no repetir siempre el mismo patrón "título + texto + imagen".
- Cada bloque de texto debe decir algo **concreto y verificable** del proyecto real, nunca relleno genérico.
- La paleta de color debe incluir **al menos un color o combinación que sea reconocible y propio** de la marca, no solo "azul confianza".
- Revisar todo el copy final buscando específicamente em dashes en exceso, la muletilla "no es X, es Y" y cualquier testimonio o dato que no sea 100% real y verificable. Si aparecen, reescribir a mano.
- Revisar el resultado final con la pregunta: *"¿Podría esta pantalla pertenecer a cualquier otra empresa con solo cambiar el logo?"* Si la respuesta es sí, no está terminado.

---

## PARTE 3 — Análisis de Competencia

Paso previo a definir la identidad (Parte 4). El objetivo no es copiar a la competencia, sino asegurarse de que la identidad que se defina después no termine pareciéndose, sin querer, al "uniforme visual" de todo el sector.

- Identificar 2-3 competidores directos y reales del proyecto (no genéricos ni inventados).
- Revisar sus webs con foco en: paleta de color, tipografía, tono de voz, estructura de páginas y promesa principal.
- Detectar qué patrones se repiten entre ellos: eso es el "código visual" del sector. A partir de ahí, decidir conscientemente si el proyecto quiere sumarse a ese código o diferenciarse de él — pero como decisión deliberada, no por defecto.
- Anotar qué hace bien cada competidor (para no descartarlo por sistema) y qué hace de forma genérica o floja (para no repetirlo).
- El resultado de este análisis alimenta directamente los "referentes que sí y que no" de la Parte 4.

---

## PARTE 4 — Identidad y Diferenciación Visual

Antes de diseñar nada, se debe definir (o preguntar al usuario si falta):

- **Personalidad de marca** en 3-5 adjetivos (ej: "seria, cercana, artesanal" vs "audaz, técnica, minimalista"). Esto condiciona TODO lo demás.
- **Referentes que sí y referentes que no**: qué sitios admira el cliente/proyecto y cuáles quiere evitar parecerse (apoyarse en el análisis de competencia de la Parte 3).
- **Un concepto visual rector**: una idea que se repite y ata visualmente el sitio (puede ser una forma geométrica, un tratamiento de color, una metáfora visual del sector).

A partir de ahí se define el sistema de diseño (Parte 6), pero siempre derivado de esta identidad, nunca al revés.

---

## PARTE 5 — Arquitectura de la Información y Estructura

- Definir el **mapa de páginas/secciones** antes de diseñar: qué existe, por qué existe, y qué acción se espera del usuario en cada una.
- Cada página tiene **un objetivo principal único** (no competir con 3 CTAs igual de importantes).
- Jerarquía de contenido clara: lo más importante para el usuario va primero, no lo más importante para la empresa.
- Navegación simple y predecible: el usuario nunca debe preguntarse "¿dónde estoy?" o "¿cómo vuelvo?".
- **Migas de pan (breadcrumbs)** en cualquier sitio con más de un nivel de profundidad (categorías, blog, catálogo): ayudan a orientarse y refuerzan la estructura para buscadores.
- Longitud de página coherente con la intención (una landing de conversión no necesita el mismo scroll que un blog).

---

## PARTE 6 — Sistema de Diseño (agnóstico de herramienta)

### Tipografía
- Máximo 2 familias tipográficas (a veces 1 con varios pesos es suficiente).
- Escala tipográfica definida (tamaños con relación matemática clara, no valores aleatorios).
- Elegida por personalidad, no por default: ¿la marca es seria, juguetona, técnica, artesanal?

### Color
- Paleta con: 1 color primario, 1-2 secundarios, neutros para texto/fondo, y colores de estado (éxito/error/aviso).
- Contraste suficiente para legibilidad (ver Parte 9, Accesibilidad).
- Uso consistente: el color primario siempre significa lo mismo (acción, marca) en todo el sitio.

### Espaciado y ritmo
- Sistema de espaciado consistente (una escala, no valores sueltos).
- Suficiente aire/whitespace: el contenido respira, no se amontona.
- Ritmo vertical consistente entre secciones.

### Imágenes e iconografía
- Estilo visual único y consistente en todas las imágenes (tratamiento, filtro, recorte).
- Evitar stock genérico reconocible; preferir fotografía real, ilustración a medida, o tratamiento distintivo de stock.
- Iconos de un único set coherente en estilo (trazo, grosor, ángulos), usados con propósito, no como relleno.

### Componentes visuales
- Botones, tarjetas y formularios con estados definidos: normal, hover, activo, deshabilitado, foco, error.
- Sombras, bordes y radios de esquina consistentes en todo el sitio (un sistema, no decisiones sueltas).

### De las referencias visuales a una interfaz propia

- Reunir referencias concretas y anotar qué se quiere aprovechar de cada una: jerarquía, composición, tipografía, espaciado o comportamiento. Convertir esas decisiones en el sistema del proyecto antes de generar pantallas.
- Una captura puede servir para explicar una composición al agente, pero no define navegación, estados, semántica ni comportamiento responsive. Esos aspectos deben diseñarse y comprobarse expresamente.
- Adaptar las referencias a la identidad de marca y usar recursos propios o autorizados; no reproducir marcas, textos o imágenes ajenos como si fueran del proyecto.
- Auditar la interfaz resultante contra las Partes 2, 6, 9 y 13. Registrar el problema concreto y el criterio que incumple, corregirlo y volver a comprobarlo en el navegador. El Anexo A recoge recursos opcionales para este flujo.

---

## PARTE 7 — Contenido y Copywriting

- Cada titular debe comunicar un beneficio o hecho concreto, no una afirmación vacía.
- Tono de voz definido y consistente (formal/informal, técnico/cercano) en todos los textos (ver Parte 18 para el desarrollo completo de la voz de marca).
- Evitar relleno genérico de IA (ver Parte 2). Todo texto debe poder defenderse con la pregunta: *"¿esto es específico de este proyecto o podría estar en cualquier web?"*
- CTAs específicos y orientados a la acción real ("Reservar una llamada", no solo "Empezar").
- Longitud de texto adaptada al canal: escaneable en web, sin párrafos densos innecesarios.
- **Sección de FAQs**: resuelve objeciones y dudas frecuentes antes de que el usuario tenga que preguntar, y además ayuda al SEO.
- **Casos de estudio o ejemplos de resultados reales** cuando el proyecto lo permita: son mucho más persuasivos que las afirmaciones genéricas de la Parte 2.

### Contenido SEO asistido o automatizado

- Partir de preguntas reales del público y datos de búsqueda cuando estén disponibles. Definir la intención, el valor propio que aporta el artículo y su relación con un servicio o producto; no abrir un blog ni fijar una cuota de publicaciones por imitar otra web.
- Preparar borradores y revisar antes de publicar: hechos, fuentes, experiencia propia, voz de marca, derechos de uso, enlaces y metadatos. Asignar una persona responsable de la aprobación y de corregir o retirar contenido desactualizado.
- Evitar artículos repetitivos, páginas que compiten por la misma intención y publicación masiva sin valor añadido. La automatización debe ayudar a mantener contenido útil, no convertir el número de artículos en el objetivo. Ver la [orientación de Google sobre contenido generado con IA](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content).
- Separar borrador, aprobación y publicación; comprobar después la URL pública y su indexación según la Parte 12. Medir consultas, clics y conversiones durante un periodo definido (Parte 19): una gráfica de impresiones no demuestra por sí sola que una herramienta haya causado una mejora comercial.

---

## PARTE 8 — UX, Interacción y Microinteracciones

- Feedback visual ante cada acción del usuario (clic, envío de formulario, carga).
- **La acción principal (CTA) debe ser visible antes de hacer scroll** en las páginas de conversión: el usuario no debería tener que buscarla.
- **CTA fijo/sticky en móvil** cuando la conversión es un objetivo central de la página, para que la acción esté siempre a un toque de distancia mientras se hace scroll.
- Microinteracciones con propósito: guían la atención o confirman una acción, no son decoración gratuita.
- Estados de carga, vacío y error diseñados explícitamente (nunca dejarlos "en blanco" o por defecto del navegador).
- Formularios: validación clara, mensajes de error específicos y útiles, no genéricos.
- Recorrido de usuario sin fricciones ni callejones sin salida (todo enlace lleva a algo, todo botón hace algo).
- **Componentes nativos y compatibilidad**: preferir capacidades de la plataforma cuando cubran la necesidad y simplifiquen el mantenimiento. Revisar soporte en los navegadores objetivo y prever una alternativa cuando falte; usar una API reciente no garantiza por sí solo accesibilidad. Comprobar teclado, foco, cierre y retorno al elemento que abrió un diálogo o desplegable. Referencias concretas en el Anexo A.

### Animaciones, demos y mascotas cuando aporten valor

- Definir primero su función: explicar el producto, acompañar la incorporación de usuarios, comunicar un estado o reforzar la identidad. No convertir la animación o la mascota en un requisito de todas las webs.
- Preparar una referencia visual coherente con la marca y una especificación de estados y movimientos; conservar los originales editables y revisar las correcciones por escena o fotograma.
- Distinguir un recurso audiovisual exportado de una interacción real: un vídeo que representa botones o formularios no sustituye componentes funcionales y accesibles.
- Para integrarlo, comprobar transparencia o fondo, dimensiones, peso, carga y reproducción en los dispositivos objetivo. Ofrecer una versión estática cuando corresponda y respetar la preferencia de movimiento reducido (Partes 9 y 10).
- La información necesaria y las acciones principales deben seguir disponibles aunque el recurso no se cargue o no se reproduzca. Las herramientas de creación son opcionales y se recogen en el Anexo A.

---

## PARTE 9 — Accesibilidad

- Contraste de color conforme a estándares (mínimo AA de WCAG) en texto y elementos interactivos.
- Todo elemento interactivo navegable y operable por teclado.
- Textos alternativos descriptivos en imágenes con significado.
- Estructura semántica clara (jerarquía de encabezados lógica, no elegida por tamaño visual).
- Tamaños de texto y áreas táctiles suficientes, especialmente en móvil.
- El sitio debe seguir siendo usable con zoom ampliado y con lector de pantalla en sus flujos principales.
- **Respetar `prefers-reduced-motion`** (o el mecanismo equivalente): los usuarios sensibles al movimiento deben poder navegar sin animaciones agresivas ni parallax forzoso.
- **Si el proyecto incluye modo oscuro**, debe cumplir los mismos estándares de contraste y mantener la identidad de marca — no es solo "invertir colores".

### Obligación legal en la UE: Ley Europea de Accesibilidad (EAA)
- Desde el **28 de junio de 2025** se aplica la Directiva (UE) 2019/882, transpuesta en España por la **Ley 11/2023**. Para ciertos servicios ya no es solo una buena práctica.
- **A quién afecta**, entre otros: comercio electrónico (cualquier venta online a consumidores), servicios bancarios, transporte de pasajeros (webs y apps de venta de billetes, información de viaje), libros electrónicos y comunicaciones electrónicas.
- **Exención principal**: las microempresas que prestan servicios (menos de 10 personas empleadas y facturación o balance anual de 2 millones de euros o menos).
- **Referencia técnica**: la norma EN 301 549, que remite a **WCAG 2.1 nivel AA**. Como objetivo de diseño conviene apuntar directamente a WCAG 2.2 AA, que la incluye.
- Los servicios afectados deben **publicar información sobre cómo cumplen los requisitos de accesibilidad** (habitualmente, una declaración de accesibilidad enlazada desde el footer).
- Como el resto de cuestiones legales de este documento: dejar la estructura preparada y confirmar con un profesional si el proyecto concreto está obligado.

---

## PARTE 10 — Rendimiento y Optimización (principios generales)

- Los recursos (imágenes, fuentes, scripts) deben cargarse de forma optimizada para el peso final, sin bloquear la visualización del contenido principal.
- **Imágenes comprimidas y dimensionadas para su uso real**: evitar servir originales enormes para miniaturas; comprobar que la compresión conserva la calidad visual y que se entrega una resolución adecuada en móvil.
- Priorizar que el contenido visible al entrar se muestre lo antes posible.
- Evitar recursos innecesarios que no aporten valor real a la experiencia.
- Diseñar pensando en conexiones no siempre óptimas (no asumir banda ancha ilimitada).
- Las animaciones e interacciones no deben degradar la fluidez percibida del sitio.

### Objetivos medibles (Core Web Vitals)
"Carga rápido" no se puede comprobar; estos umbrales sí. Son métricas independientes de la tecnología usada y las que tienen en cuenta los buscadores:

| Métrica | Qué mide | Objetivo |
|---|---|---|
| **LCP** (Largest Contentful Paint) | Cuánto tarda en verse el contenido principal | ≤ 2,5 s |
| **INP** (Interaction to Next Paint) | Cuánto tarda la página en responder a un clic o toque | ≤ 200 ms |
| **CLS** (Cumulative Layout Shift) | Cuánto "salta" el contenido mientras carga | ≤ 0,1 |

- Medir **en móvil**, no solo en escritorio, y con una conexión limitada simulada.
- Antes de publicar: medición de laboratorio en las páginas principales (home, páginas de conversión, la plantilla más pesada).
- Después de publicar: datos de usuarios reales, donde el objetivo debe cumplirse en al menos el 75% de las visitas.
- Son mínimos, no metas: un sitio que los cumple justo no está "optimizado", solo aprobado.

---

## PARTE 11 — Seguridad

Principios generales de seguridad aplicables a cualquier proyecto, sea cual sea la tecnología. Incluye criterios de revisión; la implementación concreta depende de la arquitectura. El código generado por IA debe pasar las mismas comprobaciones que cualquier otro código.

- **Protección de datos en formularios**: cualquier dato que el usuario introduzca (contacto, login, pagos) debe transmitirse y almacenarse de forma segura, y solo debe pedirse la información realmente necesaria.
- **Riesgos de inyección** (de código, de comandos, de contenido malicioso): cualquier campo de entrada del usuario es una superficie de ataque potencial y debe tratarse con desconfianza por defecto, nunca asumiendo que el contenido introducido es seguro tal cual.
- **Protección frente a spam y bots** en formularios públicos (contacto, comentarios, registro): sin ninguna medida, es habitual que un sitio recién publicado empiece a recibir spam automatizado en cuestión de días.
- **Protección frente a fuerza bruta** en cualquier punto de acceso con autenticación (login, áreas privadas, paneles de administración): limitar los intentos repetidos de acceso es un mínimo, no un extra.
- **Verificación en dos pasos (2FA)** para cuentas de administración y accesos sensibles, con códigos de recuperación guardados de forma segura y un procedimiento de recuperación probado.
- **Cortafuegos y filtrado de ataques**: configurar las reglas de red y, cuando la exposición de la aplicación lo requiera, un cortafuegos de aplicaciones web (WAF). Comprobar que el filtrado no impide formularios, pagos o accesos legítimos; complementa la seguridad del código.
- **Gestión de sesiones y accesos**: si el sitio tiene login o áreas privadas, el acceso debe estar realmente restringido y verificado, no solo oculto de la navegación pública.
- **Mantenimiento y actualización**: cualquier componente, librería o plugin usado en el proyecto es una puerta de entrada potencial si queda desactualizado; debe preverse revisión periódica, no un "se instala y se olvida".
- **Componentes de procedencia fiable**: usar fuentes oficiales o proveedores verificables, evitar versiones pirateadas o manipuladas y retirar extensiones que ya no se utilicen.
- **Escaneo y alertas de seguridad**: programar comprobaciones de vulnerabilidades y, cuando se tenga acceso a los archivos, de malware e integridad. En sitios con CMS y plugins, establecer una revisión automatizada diaria como referencia, ajustada al riesgo y al servicio disponible. Asignar una persona que revise las alertas y actúe; un escaneo sin hallazgos no garantiza ausencia de ataques.
- **Copias automáticas fuera del hosting**: incluir archivos, datos y configuración necesarios para recuperar el servicio, con acceso restringido, versiones y frecuencia acorde a la pérdida de datos tolerable. Probar la restauración en un entorno separado y comprobar los avisos de fallo; una copia guardada solo en el mismo servidor no cubre su pérdida.
- **Acceso de administración con exposición reducida**: restringirlo cuando sea viable. Cambiar la URL habitual de acceso puede reducir ruido automatizado, pero es un refuerzo opcional que no sustituye autenticación, 2FA, actualizaciones ni límites de intentos. Comprobar que cualquier cambio conserva el acceso y la recuperación.
- **Principio de mínima exposición**: no dejar visible ni accesible públicamente información sensible (rutas internas, mensajes de error con detalle técnico, datos de configuración).
- Esto se suma a lo ya exigido en la Parte 17 (Producción): HTTPS, ausencia de errores técnicos visibles y posibilidad real de revertir cambios.

### Revisión del código y la configuración antes de publicar

- **Secretos fuera del repositorio y del navegador**: no publicar archivos de configuración con credenciales, claves privadas ni tokens en código, paquetes descargables o registros. Excluir un archivo del control de versiones no elimina exposiciones anteriores: revocar o rotar cualquier secreto filtrado. Distinguir claves públicas diseñadas para el cliente de credenciales privilegiadas; las públicas requieren las restricciones y permisos previstos por el proveedor.
- **Entradas y consultas**: validar datos en el servidor, utilizar consultas parametrizadas y evitar concatenar entradas en instrucciones de base de datos. Para mostrar contenido, aplicar escape según el contexto y sanear el HTML permitido con una solución mantenida; no interpretar entradas arbitrarias como HTML ejecutable.
- **Autenticación y autorización**: comprobar en el servidor tanto la identidad como el permiso sobre cada operación y recurso, incluidos paneles y APIs. Probar accesos sin sesión y con otra cuenta o rol; ocultar un botón no impide llamar a su endpoint.
- **Contraseñas**: si se gestionan directamente, guardarlas con un hash adaptativo específico para contraseñas y sal única mediante una biblioteca mantenida; nunca en texto plano ni con cifrado reversible. Admitir contraseñas largas, bloquear las habituales o comprometidas y verificar la política en el servidor. Si se delega la autenticación, comprobar también la configuración del proveedor.
- **Sesiones y tokens**: evitar identificadores de sesión y credenciales persistentes en almacenamiento del navegador accesible a scripts. Evaluar cookies seguras no accesibles desde scripts y la protección frente a peticiones entre sitios cuando la arquitectura lo permita; definir caducidad, revocación y cierre de sesión. No cambiar el almacenamiento sin revisar el flujo de autenticación completo.
- **Permisos entre orígenes**: permitir solo los orígenes, métodos y cabeceras necesarios. Una API pública sin credenciales puede requerir una política abierta; los endpoints privados necesitan autorización independiente. La política del navegador entre orígenes no sustituye el control de acceso del servidor.

Fuentes técnicas y ejemplos en el Anexo A. Estos controles completan los principios anteriores; una revisión automática sin hallazgos no constituye una garantía de seguridad.

---

## PARTE 12 — SEO y Metadatos

- Cada página con título y descripción únicos y descriptivos (no genéricos ni duplicados entre páginas).
- Jerarquía de encabezados coherente con el contenido real (un único H1 por página, con sentido).
- URLs legibles y descriptivas.
- Imágenes con texto alternativo relevante (beneficia SEO y accesibilidad a la vez).
- Metadatos para compartir en redes (vista previa con imagen, título y descripción propios).
- **Enlaces internos** entre páginas y contenidos relacionados: ayudan a la navegación y a que los buscadores entiendan la relación entre páginas.
- **Rastreo e indexación diferenciados**: robots.txt controla el rastreo; el sitemap ayuda a descubrir URLs. Ninguno sustituye una regla de exclusión del índice ni el control de acceso a contenido privado. Revisar también las directivas de indexación y las URL canónicas.
- **Datos estructurados (schema markup)** relevantes para el tipo de negocio (ej: esquema de negocio local con dirección, horario y contacto, si aplica), para mejorar cómo aparece en resultados de búsqueda.
- Estructura pensada para que buscadores entiendan de qué trata cada página sin ambigüedad.
- **Si el sitio tiene varios idiomas**, ver Parte 21 (URL por idioma, `hreflang`, metadatos traducidos).

### Comprobación de descubrimiento tras el lanzamiento

- Relacionar cada página de servicio con una necesidad o consulta real del público. Darle un título específico; evitar introducir todos los servicios y la marca de forma repetitiva en cada título.
- Verificar el sitio en la consola del buscador, enviar el sitemap e inspeccionar la portada y las páginas públicas prioritarias. Solicitar su rastreo cuando proceda y revisar después el estado; la solicitud no garantiza indexación ni posicionamiento.
- Comprobar que las páginas destinadas a búsqueda no conserven bloqueos del entorno de pruebas: robots.txt, directivas de exclusión, autenticación accidental o una URL canónica incorrecta. Mantener protegidas las áreas privadas.
- No usar robots.txt como sustituto de una directiva de exclusión del índice: si impide rastrear una página, el buscador puede no llegar a leer esa directiva.
- Si existe una actividad local que cumple los requisitos del servicio, mantener la ficha del negocio coherente con la web: nombre, categoría, dirección o zona de servicio, contacto y horario. Una actividad exclusivamente online no debe crear una ficha local por defecto.
- Separar los problemas de medición, indexación y demanda: «no veo visitas» no identifica por sí solo cuál falla. Aplicar también las comprobaciones de la Parte 19. Servicios y documentación de referencia en el Anexo A.

---

## PARTE 13 — Responsive / Multidispositivo

- Diseño pensado desde el contenido y la jerarquía, no solo "encoger" el diseño de escritorio.
- Puntos de ruptura definidos según el contenido, no valores arbitrarios copiados.
- Elementos táctiles con tamaño adecuado en móvil (nada de precisión de ratón exigida en touch).
- Verificar que ningún elemento se corte, solape o quede inaccesible en ningún tamaño intermedio, no solo en los extremos.
- El "acabado" visual y la identidad de marca se mantienen igual de cuidados en móvil que en escritorio (no es una versión de segunda categoría).

---

## PARTE 14 — Elementos de Profesionalismo Obligatorios

Un sitio no está "completo" profesionalmente si le falta alguno de estos elementos (adaptar según tipo de proyecto):

- **Footer completo**: enlaces legales, datos de contacto, navegación secundaria, redes sociales si aplica.
- **Páginas legales**: aviso legal, política de privacidad, cookies (si recoge datos) — al menos como estructura base a rellenar.
- **Términos y condiciones de uso**, además del aviso legal y la política de privacidad, cuando el proyecto implica registro, compra o prestación de un servicio.
- **Banner de cookies funcional**, no solo decorativo: debe permitir aceptar/rechazar de forma clara (no ocultar el rechazo detrás de varios clics), y bloquear cookies no esenciales hasta que haya consentimiento.
- **Recordatorio de cumplimiento normativo según la región del proyecto** (ej: RGPD en la UE, u otras normativas locales de protección de datos): no es necesario resolver el detalle legal en el propio diseño, pero sí dejar la estructura preparada (textos legales, consentimiento, gestión de datos de formularios) para que un profesional legal pueda revisarlo sin partir de cero. Ver Anexo B para plantillas base de partida.
- **Página o sección de contacto** clara y con múltiples vías si es posible.
- **Botón de mensajería visible si forma parte del canal comercial elegido**: comprobar que abre el contacto correcto en móvil y escritorio, que tiene nombre accesible y que no tapa contenido, controles ni avisos. Publicarlo solo si el negocio puede atender ese canal; no es obligatorio para toda web. Ver el ejemplo de WhatsApp en el Anexo A.
- **Página de error 404 diseñada** (no la del servidor por defecto), con salida clara hacia el sitio.
- **Favicon y metadatos de marca** (imagen al compartir el enlace, título de pestaña coherente).
- **Consistencia de marca en todos los puntos de contacto**: emails automáticos, mensajes de confirmación, etc., si el proyecto los incluye.
- **Formulario(s) de contacto/conversión funcionales y con confirmación clara** de envío.
- **Página de agradecimiento tras conversión** (envío de formulario, compra, suscripción): confirma que la acción se ha completado y aprovecha para guiar al siguiente paso.
- **Compromiso de tiempo de respuesta** en contacto/soporte (ej: "respondemos en menos de 24h"): reduce la incertidumbre del usuario.
- **Mapa e indicaciones de cómo llegar**, si el proyecto tiene ubicación física relevante para el usuario.
- **Reseñas o testimonios reales**, verificables, nunca inventados (ver Parte 2) — si aún no existen, mejor omitir la sección que rellenarla con contenido falso.
- **Foto(s) del equipo o de las personas reales detrás del proyecto**, cuando aporte confianza (especialmente en negocios de servicios).
- **Coherencia entre lo prometido y lo entregado**: si se menciona una sección, debe existir y estar terminada (nada de "próximamente" en secciones clave).

---

## PARTE 15 — Proceso de Trabajo con IA (cómo pedir cosas paso a paso)

Sugerencia de flujo para ir construyendo un proyecto usando este documento como base. Cada paso incluye un mini-checklist: no se avanza al siguiente paso hasta poder marcar todos sus puntos, para detectar fallos pronto en vez de al final.

**1. Contexto inicial**
Pegar el documento completo + brief del proyecto concreto (sector, público, personalidad de marca, referencias), idealmente con el Prompt Maestro de la Parte 22.
- [ ] ¿El agente tiene el documento completo, no solo un resumen?
- [ ] ¿El brief cubre sector, público objetivo y objetivo principal del sitio?

**2. Análisis de competencia**
Pedir la **Parte 3**: identificar competidores reales y detectar el "código visual" del sector.
- [ ] ¿Hay 2-3 competidores reales identificados (no genéricos)?
- [ ] ¿Se detectaron los patrones que se repiten entre ellos?

**3. Identidad y concepto visual**
Pedir la **Parte 1 + Parte 4**: que el agente proponga la identidad y concepto visual antes de generar nada, apoyándose en el análisis de competencia del paso anterior.
- [ ] ¿Hay 3-5 adjetivos de personalidad definidos?
- [ ] ¿Hay un elemento visual "de firma" propuesto, distinto de los competidores analizados?
- [ ] ¿Cada decisión viene justificada, no elegida "porque sí"?

**4. Validación de identidad**
Validar con el cliente/usuario antes de avanzar a diseño detallado. No seguir sin este visto bueno.
- [ ] ¿La identidad propuesta se ha aprobado explícitamente antes de continuar?

**5. Arquitectura de páginas**
Pedir la **Parte 5**: mapa de páginas y objetivo de cada una.
- [ ] ¿Cada página tiene un único objetivo principal claro?
- [ ] ¿La navegación entre páginas es predecible?

**6. Sistema de diseño**
Pedir la **Parte 6** aplicada al proyecto: tipografía, color, espaciado, coherente con la identidad ya validada. Definir también la **voz de marca (Parte 18)** antes de escribir textos.
- [ ] ¿Cada decisión del sistema de diseño se puede justificar por la identidad del paso 3, y no es un default de la herramienta?
- [ ] ¿Están definidos el tono, el trato (tú/usted) y el vocabulario propio de la marca?

**7. Construcción página por página**
Generar página por página, revisando siempre contra la **Parte 2 (anti-vibecoding)** antes de dar cada una por buena. Si hay venta online, aplicar también la **Parte 20 (e-commerce)**; si hay varios idiomas, la **Parte 21 (multidioma)**.
- [ ] ¿Cada página pasa la pregunta "¿podría ser de cualquier otra empresa?" con un NO?
- [ ] ¿El copy de cada página es específico del proyecto, sin relleno genérico?
- [ ] ¿Se ha abierto la página real en el navegador, recorrido sus acciones principales y revisado capturas en móvil y escritorio?
- [ ] ¿Los problemas visuales se han corregido y vuelto a comprobar contra el sistema de diseño, incluidos foco, error, carga y contenido largo?

**8. Accesibilidad, rendimiento, seguridad, SEO y analítica**
Pasada de las Partes 9, 10, 11, 12 y 19 (accesibilidad, rendimiento, seguridad, SEO y analítica) sobre el resultado ya construido.
- [ ] ¿Contraste y navegación por teclado comprobados?
- [ ] ¿LCP, INP y CLS medidos en móvil y dentro de los umbrales de la Parte 10?
- [ ] ¿Formularios y accesos protegidos frente a spam, inyecciones y fuerza bruta?
- [ ] ¿Metadatos (título, descripción) definidos en todas las páginas?
- [ ] ¿Está definido y medible el evento de éxito de cada página?

**9. Revisión final**
Revisión completa con el **Checklist de Calidad (Parte 16)** y los **Requisitos de Producción (Parte 17)**.

### Organización del proyecto y contexto del agente

- Mantener una estructura que exprese responsabilidades: interfaz, reglas de negocio, acceso a datos e integraciones, cuando existan. Usar nombres descriptivos y seguir las convenciones del proyecto; evitar archivos genéricos que mezclen funciones. Un sitio pequeño no necesita capas adicionales sin una necesidad real.
- Documentar en el repositorio un mapa breve de carpetas, decisiones de arquitectura, límites entre cliente y servidor y comandos reales de ejecución y comprobación. Indicar dónde deben ir cambios nuevos y cómo se configura el entorno con valores de ejemplo sin secretos.
- Dar a cada tarea un alcance, criterios de aceptación y una forma de verificar el resultado. Revisar el diff y ejecutar las comprobaciones relevantes; una segunda revisión, humana o con otro modelo, complementa las pruebas y debe justificar sus hallazgos con evidencia.
- Al cambiar de modelo o herramienta, revisar instrucciones y prompts heredados: conservar requisitos del producto y retirar restricciones que ya no tengan sentido solo tras comparar resultados con tareas representativas. Revisar las modificaciones propuestas; no asumir mejoras de calidad ni ahorro de tokens por el nombre del modelo.

### Integraciones y automatizaciones con alcance definido

- Elegir integraciones a partir de una necesidad concreta, el acceso que requieren y quién las mantendrá. Reutilizar capacidades existentes antes de añadir proveedores que dupliquen autenticación, datos o medición.
- Conceder permisos mínimos, separar pruebas y producción y guardar credenciales fuera del código. Revisar qué datos se envían a cada servicio, cómo se revoca el acceso y qué ocurre cuando no responde.
- Definir cuándo una automatización prepara un borrador y cuándo puede publicar, enviar comunicaciones o ejecutar acciones de negocio. Mantener aprobación humana donde se haya acordado y registrar el resultado; controlar reintentos para no duplicar publicaciones, mensajes o cobros.
- Antes de adoptar un conjunto de servicios, calcular el coste total con volumen esperado: dominio, hosting, almacenamiento, tráfico, correo, uso de IA, comisiones e impuestos aplicables. Anotar límites de planes gratuitos, alertas de consumo, responsable de facturación y una vía de exportación de los datos; una cifra promocional no es un presupuesto validado.

---

## PARTE 16 — Checklist Final de Calidad

Antes de dar un proyecto por terminado, repasar:

La revisión cubre presentación, funcionamiento y captación comercial. En los puntos condicionales, registrar «no aplica» con el motivo: una ficha local, un canal de mensajería, ciertos datos estructurados o una herramienta de analítica concreta no son requisitos universales. Las obligaciones legales se determinan según la actividad, el tratamiento de datos y la jurisdicción del proyecto.

- [ ] ¿Tiene un elemento visual de identidad propio, reconocible?
- [ ] ¿Pasaría la pregunta "¿podría ser de cualquier otra empresa?" con un NO rotundo?
- [ ] ¿Todos los textos son específicos del proyecto, sin relleno genérico?
- [ ] ¿Hay jerarquía clara de acciones (CTA primario vs secundario)?
- [ ] ¿Se ve y funciona bien en móvil, tablet y escritorio?
- [ ] ¿Cumple contraste y accesibilidad básica, y la Ley Europea de Accesibilidad si el proyecto está obligado (Parte 9)?
- [ ] ¿Cumple los umbrales de rendimiento en móvil (LCP, INP y CLS, Parte 10)?
- [ ] ¿Las imágenes están comprimidas, tienen dimensiones adecuadas y textos alternativos cuando aportan significado (Partes 9-10)?
- [ ] ¿Tiene todos los elementos de profesionalismo (Parte 14)?
- [ ] ¿Los estados límite (vacío, error, carga) están diseñados, no improvisados?
- [ ] ¿SEO básico cubierto en todas las páginas?
- [ ] ¿Los datos estructurados aplicables reflejan contenido real y se han validado? Si corresponde una ficha local, ¿sus datos coinciden con la web (Parte 12)?
- [ ] Si se ofrece mensajería comercial, ¿el botón es visible, funciona y no tapa otros elementos (Parte 14)?
- [ ] ¿Está preparado el seguimiento de descubrimiento e indexación de las páginas públicas tras publicar (Parte 12)?
- [ ] Si hay demos, animaciones o mascotas, ¿se han comprobado su peso, comportamiento móvil, alternativa estática y movimiento reducido (Partes 8-10)?
- [ ] ¿Formularios y accesos protegidos (Parte 11)?
- [ ] ¿Se ha revisado la ausencia de secretos expuestos y, si hay cuentas o datos privados, probado autorización, sesiones y tratamiento seguro de entradas (Parte 11)?
- [ ] ¿Están configurados el filtrado de ataques necesario, los límites de intentos y el segundo factor en administración (Parte 11)?
- [ ] ¿Hay responsable de actualizaciones y alertas de seguridad, componentes de origen fiable y copias automáticas externas cuya restauración se haya probado (Parte 11)?
- [ ] ¿La voz de marca es la misma en errores, confirmaciones y emails automáticos (Parte 18)?
- [ ] ¿Los eventos de conversión se pueden medir desde el primer día (Parte 19)?
- [ ] Si hay contenido o acciones automatizadas, ¿están definidos revisión, permisos, comprobación del resultado y control de duplicados (Partes 7 y 15)?
- [ ] ¿Se han documentado ejecución, mantenimiento, costes e integraciones, con alertas y una persona responsable (Partes 15 y 17)?
- [ ] Si es multidioma, ¿cada idioma está completo, revisado y bien enlazado entre versiones (Parte 21)?
- [ ] ¿Cumple todos los requisitos obligatorios de producción (Parte 17)?

---

## PARTE 17 — Requisitos Obligatorios para Salir a Producción

A diferencia del resto del documento (que en su mayoría implica decisiones de diseño/identidad), esto son **mínimos no negociables**. Da igual el tipo de proyecto, el estilo o la identidad elegida: sin esto, el sitio no está listo para publicarse.

- **Conexión segura (HTTPS)** en todo el sitio, sin excepción y sin contenido mixto (recursos servidos de forma insegura).
- **Redirección de HTTP a HTTPS** comprobada también en páginas interiores, manteniendo la ruta y los parámetros necesarios, sin bucles ni saltos hacia versiones inseguras.
- **Ningún enlace roto** ni página inacabada, vacía o "en construcción" accesible públicamente.
- **Todos los formularios probados de extremo a extremo**: se envían correctamente, llegan a destino y el usuario recibe una confirmación real.
- **Cero contenido de relleno/placeholder** en producción (Lorem ipsum, "texto de ejemplo", imágenes de marcador, datos ficticios de prueba).
- **Pruebas realizadas en los principales navegadores y tamaños de pantalla** antes de publicar, no solo verificado en el entorno de desarrollo.
- **Página 404 personalizada** activa, sustituyendo a la página de error por defecto del servidor.
- **robots.txt y sitemap presentes y correctos**, comprobando específicamente que no se esté bloqueando por error contenido que debería indexarse (o indexando lo que no debería).
- **Favicon y metadatos básicos** (título, descripción, imagen para compartir) presentes y correctos en todas las páginas, no solo en la home.
- **Datos de contacto y legales idénticos en todos los lugares donde aparecen** (footer, página de contacto, perfiles externos): cualquier inconsistencia (teléfono, horario, dirección) transmite falta de profesionalismo.
- **Sin errores visibles** en consola ni fallos técnicos detectables por un usuario o un buscador.
- **Posibilidad real de revertir a un estado anterior** antes de publicar cambios importantes, con copias automáticas externas y restauración comprobada según la Parte 11. En un sitio estático, conservar también los recursos y la configuración necesarios para volver a desplegarlo.
- **Correos del sitio que no acaben en spam**: los emails de formularios, confirmaciones y pedidos se envían desde el dominio propio, con los registros de autenticación del dominio configurados (SPF, DKIM y DMARC), y se comprueba que llegan a la bandeja de entrada de los principales proveedores, no solo que "se envían".
- **Monitorización de disponibilidad activa**: aviso automático si el sitio deja de responder, para enterarse antes que los usuarios.
- **Seguimiento de errores de producción**, cuando haya lógica de aplicación o integraciones: registrar fallos con contexto suficiente para investigarlos, asociarlos a la versión desplegada y avisar al responsable. Excluir contraseñas, tokens y datos personales innecesarios de los registros; comprobar que una alerta de prueba llega. La disponibilidad, los errores y las conversiones responden a preguntas diferentes.
- **Certificado HTTPS con renovación automática** (o aviso con antelación antes de que caduque): un certificado caducado muestra al visitante una advertencia de seguridad a pantalla completa.

---

## PARTE 18 — Voz de Marca

La voz de marca es el "cómo se habla", no el "qué se dice" (eso lo cubre la Parte 7). Debe definirse una vez y aplicarse en cualquier punto del proyecto donde haya texto, no solo en las páginas principales.

- Definir el tono en un eje claro (ej: formal ↔ cercano, serio ↔ divertido, técnico ↔ accesible) y situar dónde se posiciona el proyecto.
- Vocabulario propio: palabras o expresiones que la marca sí usa, y palabras que evita deliberadamente.
- Persona gramatical y trato consistente (tú/usted, primera persona del plural, etc.) en todo el sitio.
- La voz de marca se extiende más allá de las páginas principales: mensajes de error, confirmaciones, emails automáticos, notificaciones y textos de formularios deben sonar a la misma marca, no a "texto de sistema" genérico.
- Un mensaje de error robótico o genérico rompe la coherencia de marca tanto como un color fuera de sitio.

---

## PARTE 19 — Analítica y Medición

Sin definir qué se mide, es imposible saber si el sitio cumple su objetivo (Parte 5) una vez publicado.

- Definir, antes de lanzar, **qué evento o acción concreta representa el éxito** de cada página (ej: envío de formulario, clic en CTA, compra completada).
- Prever la posibilidad de medir esos eventos desde el primer día de publicación, no añadirlo "más adelante".
- Diferenciar métricas de vanidad (visitas totales) de métricas de negocio (conversiones, leads reales).
- Si el proyecto lo requiere, contemplar el consentimiento de medición dentro del banner de cookies (Parte 14), no como algo aparte.
- No es necesario elegir aquí la herramienta concreta de analítica (es una decisión técnica), pero sí dejar la estructura del sitio preparada para que cualquier herramienta pueda medir los eventos clave sin rehacer nada.

### Antes de concluir que la web no tiene visitas

- Validar la medición con una visita y una conversión de prueba identificables, verificando que llegan a los informes y que un mismo evento no se registra dos veces.
- Comprobar el comportamiento de la medición según las opciones de consentimiento aplicables; no interpretar las visitas medidas como un recuento completo de todos los usuarios.
- Contrastar las visitas y conversiones con los datos de impresiones, clics y estado de indexación de la consola del buscador. Distinguir entre un fallo del medidor, una página aún no indexada y contenido que no atrae búsquedas.
- Registrar la fecha de lanzamiento, el periodo observado y las incidencias pendientes para poder comparar resultados sobre una base conocida.

---

## PARTE 20 — E-commerce: Consideraciones Específicas

Esta parte solo aplica cuando el proyecto incluye venta online. El resto del documento se sigue aplicando igual; esto son añadidos específicos del caso.

- **Fichas de producto completas**: imágenes suficientes, descripción real (no solo specs), disponibilidad clara, precio y gastos visibles sin sorpresas al final.
- **Proceso de checkout lo más corto posible**, con el progreso visible (pasos claros) y sin pedir información innecesaria.
- **Estados del pedido claros** para el usuario: carrito, confirmación, procesando, enviado — con comunicación en cada paso.
- **Políticas de envío y devoluciones visibles antes de comprar**, no escondidas ni relegadas solo al final del checkout.
- **Métodos de pago con sellos de confianza reconocibles**, e indicación clara de que el pago es seguro.
- **Búsqueda y filtrado usable** si el catálogo tiene más de un puñado de productos.
- **Gestión de stock/disponibilidad honesta**: nunca permitir comprar algo que no se puede servir.
- **Accesibilidad como obligación legal**: en la UE, la venta online a consumidores entra en el ámbito de la Ley Europea de Accesibilidad salvo exención de microempresa (ver Parte 9). Todo el recorrido de compra (búsqueda, ficha, carrito, checkout y pago) debe poder completarse con teclado y lector de pantalla.
- Todo lo anterior se suma —no sustituye— a los requisitos de producción de la Parte 17 (HTTPS, formularios probados, etc.), que en e-commerce son aún más críticos por implicar pagos y datos personales.

---

## PARTE 21 — Sitios Multidioma

Esta parte solo aplica cuando el sitio existe en más de un idioma. Una traducción descuidada se nota tanto como el copy de relleno de la Parte 2, y en sectores como el turismo suele ser lo primero que ve el visitante extranjero.

### Decisión y alcance
- **Elegir los idiomas por mercado real**, no "por si acaso": cada idioma publicado es un sitio que hay que mantener.
- **Cada idioma publicado está completo**: nada de páginas a medio traducir, ni de mezclar idiomas en una misma página, ni de enlaces que llevan a contenido en otro idioma sin avisar.

### Traducción y localización
- **Traducción revisada por una persona nativa** (o con dominio real del idioma). La traducción automática sin revisión es un delator igual de claro que el copy genérico.
- **Localizar, no solo traducir**: formatos de fecha, hora, moneda, unidades, números de teléfono con prefijo internacional y referencias culturales adaptadas a cada mercado.
- **La voz de marca (Parte 18) se define para cada idioma**: el trato (tú/usted, *du/Sie*, *tu/vous*) y el tono no se trasladan literalmente de un idioma a otro.
- **Se traduce todo**, no solo el texto visible: títulos y descripciones (Parte 12), textos alternativos, URLs, mensajes de error y confirmación, emails automáticos, banner de cookies y textos legales.

### Estructura y SEO
- **Una URL propia por idioma** (ej: `/es/`, `/en/`, `/de/`). Cambiar el idioma solo con una cookie o un script sobre la misma URL impide que los buscadores indexen las demás versiones.
- **Etiquetas `hreflang`** (o el mecanismo equivalente): cada versión indica todas sus equivalentes en otros idiomas, incluida ella misma, más una versión por defecto (`x-default`).
- **Idioma declarado en cada página**, para que navegadores, traductores y lectores de pantalla lo pronuncien correctamente (ver Parte 9).
- **El sitemap incluye todas las versiones** de cada página.

### Selector de idioma
- **Visible y en el mismo sitio en todas las páginas**, con cada idioma escrito en su propia lengua ("English", "Deutsch", "Français").
- **Sin banderas como único indicador**: una bandera representa un país, no un idioma (el español no es solo España, el inglés no es solo Reino Unido).
- **Al cambiar de idioma, el usuario se queda en la página equivalente**, no se le devuelve a la home.
- **No redirigir automáticamente** según la ubicación o el idioma del navegador sin dejar elegir: como mucho, sugerir el idioma y recordar la elección del usuario.

### Diseño
- **Pensar el diseño para textos más largos**: el alemán o el francés pueden ocupar bastante más que el español o el inglés. Botones, menús y titulares no deben romperse ni cortarse en ningún idioma (comprobarlo, no suponerlo).
- **Si algún idioma se escribe de derecha a izquierda** (árabe, hebreo), la composición entera debe invertirse correctamente, no solo el texto.

---

## PARTE 22 — Prompt Maestro para Empezar un Proyecto desde Cero

Esta sección está pensada para copiarse y pegarse tal cual (rellenando los corchetes) al iniciar un proyecto nuevo con cualquier agente de IA, **justo después de pasarle el documento completo**. Su objetivo es dar el contexto mínimo imprescindible sin caer en respuestas genéricas: si algo no está definido, el propio prompt le pide al agente que pregunte en vez de inventar por defecto.

### 22.1 — Prompt Maestro Completo (recomendado para empezar cualquier proyecto)

```
Vas a ayudarme a diseñar y construir un sitio web profesional desde cero.

Antes de generar cualquier diseño, contenido o código, sigue estrictamente el
documento maestro que te he compartido justo antes de este mensaje (todas
sus partes): principios rectores, checklist anti-vibecoding, análisis de
competencia, identidad y diferenciación, arquitectura de información, sistema de diseño, contenido,
UX, accesibilidad, rendimiento, seguridad, SEO, responsive, elementos de
profesionalismo obligatorios, requisitos mínimos de producción, voz de
marca, analítica y (si aplica) e-commerce y multidioma. Ese documento tiene prioridad
sobre cualquier costumbre o patrón "por defecto" que uses habitualmente.

A continuación tienes el contexto del proyecto. Es información mínima: si
algo no está definido o es ambiguo, NO lo rellenes con algo genérico —
pregúntamelo directamente o propón 2-3 opciones concretas y justificadas
para que yo elija.

1. DATOS BÁSICOS
- Nombre del proyecto/marca: [ ]
- Sector/industria: [ ]
- Qué hace exactamente, en una frase clara y sin marketing vacío: [ ]
- Mercado/ubicación (país, idioma, alcance local o global): [ ]

2. PÚBLICO OBJETIVO
- Quién es el usuario típico que visitará esta web: [ ]
- Qué problema o necesidad concreta le resuelve el proyecto: [ ]
- Nivel de familiaridad de ese público con el sector/producto: [ ]

3. OBJETIVO PRINCIPAL DEL SITIO
- Acción principal que quiero que haga el usuario (comprar, reservar,
  contactar, informarse, suscribirse, etc.): [ ]
- Si hay más de un objetivo, cuál es el prioritario y cuáles secundarios: [ ]

4. IDENTIDAD Y PERSONALIDAD DE MARCA
- 3-5 adjetivos que describen la personalidad de la marca: [ ]
- Sitios/marcas que me gustan como referencia y qué me gusta de ellos: [ ]
- Sitios/estilos que quiero evitar explícitamente: [ ]
- ¿Ya existe identidad visual (logo, colores, tipografía) o hay que
  proponerla desde cero?: [ ]

5. DIFERENCIADORES Y CONTENIDO REAL
- Qué diferencia a este proyecto de su competencia, con hechos concretos
  (no adjetivos genéricos tipo "innovador" o "de calidad"): [ ]
- ¿Hay testimonios, casos de estudio o datos reales disponibles, o aún no
  existen? (si no existen, no se deben inventar — ver Parte 2): [ ]
- ¿Hay contenido/textos ya redactados o hay que crearlos desde cero?: [ ]

6. ALCANCE FUNCIONAL
- Páginas o secciones imprescindibles: [ ]
- Funcionalidades necesarias (formulario, reservas, tienda online, área de
  usuario, etc.): [ ]
- Idioma(s) en los que debe existir el sitio: [ ]

7. RESTRICCIONES
- Restricciones técnicas, de plazo o de presupuesto relevantes para las
  decisiones de diseño, si las hay: [ ]

---

Con esta información, sigue este proceso (Parte 15 del documento):

1. Haz primero un breve análisis de competencia (Parte 3): identifica 2-3
   competidores reales del sector y qué patrones visuales se repiten entre
   ellos.
2. Propón la identidad y el concepto visual rector (Partes 1 y 4) ANTES de
   generar ninguna pantalla, apoyándote en ese análisis. Explica el
   razonamiento de cada decisión y por qué encaja con este proyecto en
   concreto.
3. Espera mi validación antes de avanzar.
4. Propón la arquitectura de páginas y el objetivo de cada una (Parte 5).
5. Define el sistema de diseño concreto —tipografía, color, espaciado,
   iconografía e imaginería— coherente con la identidad ya validada
   (Parte 6).
6. Genera el contenido y las pantallas página por página, revisando cada
   una contra la checklist anti-vibecoding (Parte 2) antes de darla por
   buena.
7. Aplica accesibilidad, rendimiento, seguridad y SEO sobre lo ya
   construido (Partes 9, 10, 11 y 12). Si el sitio tiene más de un
   idioma, aplica también la Parte 21.
8. Verifica que estén cubiertos todos los elementos de profesionalismo
   obligatorios (Parte 14) y los requisitos mínimos de producción
   (Parte 17).
9. Antes de dar cualquier cosa por terminada, repasa el checklist final de
   calidad (Parte 16).

Recuerda en todo momento: nada de gradientes genéricos, iconos de librería
sin criterio, tarjetas idénticas, bento grids porque sí, copy de relleno,
em dashes en exceso ni testimonios inventados. Toda decisión debe poder
justificarse por la identidad de ESTA marca en concreto, nunca por ser
"lo normal" o "lo que se lleva".
```

### 22.2 — Versión Reducida (para arranques rápidos o proyectos pequeños)

```
Vas a diseñar un sitio web profesional desde cero, siguiendo estrictamente
el documento maestro que te acabo de pasar (todas sus partes), con especial
atención a la Parte 2 (anti-vibecoding) y la Parte 4 (identidad).

Contexto del proyecto:
- Proyecto/marca: [ ]
- Qué hace, en una frase: [ ]
- Público objetivo: [ ]
- Objetivo principal del sitio (qué quiero que haga el usuario): [ ]
- 3-5 adjetivos de personalidad de marca: [ ]
- Algo que lo diferencie realmente de la competencia: [ ]
- Páginas imprescindibles: [ ]

Si falta información relevante para tomar una buena decisión, pregúntame
antes de asumir algo genérico. Empieza proponiendo la identidad y el
concepto visual antes de diseñar ninguna pantalla.
```

---

## Anexo A — Herramientas Sugeridas: Plugins y Skills para Claude Code y Codex

> Esta es la única sección del documento que NO es agnóstica de tecnología, a propósito. Es una capa opcional de herramientas para cuando el proyecto se construya usando Claude Code o Codex (OpenAI) — no un requisito. El resto del documento (Partes 0-22) se sigue aplicando igual, se use o no alguna de estas herramientas.
>
> **Última revisión de este anexo: octubre de 2026.** El ecosistema de plugins de ambas herramientas cambia rápido: antes de instalar nada, conviene revisar el marketplace oficial de cada una, y revisar este anexo entero cada 3-6 meses. Las afirmaciones sobre popularidad o disponibilidad se refieren a la fecha de revisión.

### Funcionan en ambos (vía MCP, el estándar abierto que soportan los dos)
- **Playwright MCP** — deja que el agente navegue y vea visualmente lo que ha construido (capturas, verificación responsive, clics reales). Útil para las comprobaciones de la Parte 15 y la Parte 17.
- **Figma MCP** — si ya existe un diseño en Figma, el agente puede leerlo directamente en vez de que se lo describas.
- **Context7** — trae documentación actualizada de librerías/frameworks en el momento, evitando sintaxis desactualizada de su entrenamiento.
- **GitHub MCP** — gestión de repos, PRs e issues sin salir del agente.
- **Vercel MCP** — despliegue directo desde el propio flujo de trabajo.
- **Firecrawl** — convierte webs de referencia en texto limpio para que el agente las use como inspiración real, no como descripción vaga.

### Específico de Claude Code
- **`frontend-design`** (plugin oficial de Anthropic; de los más instalados a fecha de revisión): diseñado explícitamente para evitar la estética genérica de IA y producir UI distintiva — el que más encaja con el espíritu anti-vibecoding de la Parte 2.
- **`shadcn/ui`** — scaffolding de componentes desde el propio editor, coherente con tokens de diseño ya definidos.
- **`superpowers`** — impone un flujo disciplinado (brainstorm → spec → implementación → TDD), coherente con el proceso por fases de la Parte 15.
- **`code-review`** / **`code-simplifier`** — revisión y limpieza de código, más orientados a calidad técnica que a diseño.

### Específico de Codex
El ecosistema de plugins de Codex está más orientado a integraciones de herramientas (Figma, Vercel, Cloudflare, GitHub, Slack, Notion) que a plugins de diseño puro; a fecha de revisión no hay un equivalente directo a `frontend-design`.
- Integración oficial con **Figma** y **Vercel** desde el directorio.
- Capacidad nativa de **trabajar con el navegador** (disponible desde abril de 2026, según la información a fecha de revisión): permite ver y manipular en tiempo real lo que construye en frontend, no solo generar código a ciegas.

### Recomendación mínima para arrancar
Para empezar un proyecto con este documento: `frontend-design` (si se usa Claude Code) + Playwright MCP (verificación visual, Partes 15 y 17) + Context7 (evitar sintaxis desactualizada). El resto se añade según necesidad real del proyecto, no por defecto.

### Recursos incorporados desde los vídeos: diseño y comprobación web

Selección del 27 de octubre de 2026. Las ideas se integran en las Partes 6, 8, 12, 15, 16 y 19; los nombres de herramientas se mantienen aquí para conservar el carácter agnóstico del cuerpo de la guía. No se ha instalado ni probado ninguna herramienta como parte de esta revisión.

| Recurso | Aplicación en una web | Estado de la referencia |
|---|---|---|
| Taste Skill | Criterios visuales para orientar al agente antes de construir la interfaz. | Nombre mencionado en el vídeo 9; repositorio y versión exactos pendientes de identificar. |
| Guías de diseño web | Auditar lo construido contra criterios explícitos de diseño y accesibilidad. | Denominación del vídeo 9; no identifica inequívocamente una skill. Aplicar mientras tanto las checklists de esta guía. |
| Awesome Design | Referencias de tipografía, color, espaciado y componentes. | Nombre del vídeo 9; colección exacta y licencias pendientes de comprobar. |
| Image to Code | Usar capturas como referencia de composición y convertirlas en una interfaz adaptada al proyecto. | Nombre del vídeo 9; no se ha identificado una implementación concreta. Una captura no especifica interacciones ni responsive. |
| Playwright CLI | Navegar, ejecutar acciones y capturar el resultado para revisar y corregir la interfaz. | Existe un [repositorio oficial de Microsoft](https://github.com/microsoft/playwright-cli). Es una alternativa de acceso por línea de comandos; no es el mismo paquete que Playwright MCP, ya incluido en este anexo. Elegir según el entorno y comprobar el resultado real. |
| Huashu Motion | Preparar animaciones o demos de producto que después puedan incorporarse a una web. | [README del proyecto](https://github.com/alchaincyf/huashu-motion/blob/main/README.en.md) consultado: creación mediante código y revisión por fotograma. Validar requisitos y compatibilidad en el equipo antes de adoptarlo; exportar una demo no implementa una interfaz interactiva. |

**Mascotas y recursos animados (vídeo 10):** el creador describe un flujo con ChatGPT para el personaje, Artlist y Kling para animarlo, y Claude Code para preparar los archivos. Se incorpora la idea de producir un recurso propio e integrarlo con los controles de la Parte 8, no una receta de instalación. El prompt exacto no se recuperó y los costes, formatos, licencias y compatibilidad de ese flujo no se han validado. La mascota es un recurso opcional de marca.

### Servicios y fuentes para SEO y medición

- **Google Search Console:** inspección de URLs, seguimiento de indexación y envío de sitemap. La [documentación sobre solicitudes de rastreo](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl) aclara que solicitarlo no garantiza aparecer en resultados.
- **robots.txt y noindex:** la [documentación de Google sobre exclusión del índice](https://developers.google.com/search/docs/crawling-indexing/block-indexing) explica que el robot necesita poder acceder a la página para leer su regla noindex. El contenido privado requiere control de acceso.
- **Perfil de Empresa de Google (antes Google My Business):** solo para negocios que cumplan sus [criterios de elegibilidad](https://support.google.com/business/answer/13763036?hl=es); no es un paso obligatorio para toda web ni para negocios exclusivamente online.
- **Analytics o una alternativa adecuada al proyecto:** el vídeo 7 menciona Analytics. La guía mantiene abierta la elección del producto y exige comprobar visitas y conversiones reales de prueba, según la Parte 19.

### Ejemplos para contacto y seguridad operativa

Incorporación del 14 de noviembre de 2026 a partir de las dos listas facilitadas por el usuario (revisión previa al lanzamiento y seguridad). Se añade lo que faltaba y se mantienen los puntos ya cubiertos en sus partes correspondientes; no se ha facilitado un enlace al vídeo de estas listas.

- **WhatsApp:** opción de contacto comercial de la Parte 14 cuando el negocio lo utilice y pueda atenderlo. Validar el número con prefijo internacional y el destino del enlace en móvil y escritorio.
- **reCAPTCHA:** una opción para la protección antispam de la Parte 11, junto con otras medidas adecuadas al proyecto. Si se integra, [validar la respuesta en el servidor](https://developers.google.com/recaptcha/docs/verify); mostrar el componente en el navegador no basta. Comprobar accesibilidad, privacidad y funcionamiento del formulario ante errores o indisponibilidad del proveedor.
- **WordPress:** mantener actualizados el núcleo, los plugins y el tema, usar distribuciones oficiales o de proveedores fiables y evitar plugins o temas piratas (*nulled*). Programar revisión diaria de seguridad y alertas según la Parte 11; incluir archivos y base de datos en las copias automáticas externas y probar su restauración. Aplicar también filtrado de ataques, límites de intentos y 2FA en administración. Cambiar la URL de acceso es opcional y debe probarse con los plugins y los flujos de recuperación del sitio. Referencias: [seguridad de WordPress](https://developer.wordpress.org/advanced-administration/security/hardening/) y [copias de seguridad](https://developer.wordpress.org/advanced-administration/security/backup/).

### Fuentes y recursos del lote de doce vídeos (noviembre de 2026)

Revisión del 19 de noviembre de 2026 a partir del texto facilitado por el usuario, no de una reproducción independiente de los vídeos. La numeración de esta sección corresponde a ese lote de doce elementos y es distinta del lote de octubre citado más abajo. No se han instalado conectores ni probado los servicios anunciados.

| Vídeos del lote | Aportación y destino en la guía |
|---|---|
| 1 — BlogSEO y 3 — Kujira | Flujo editorial SEO con revisión, comprobación de indexación y medición (Partes 7, 12 y 19). Los productos se conservan como referencias del texto aportado: no se han validado su integración, resultados ni disponibilidad actual. No se trasladan instrucciones de conexión ni cuotas de publicación como requisitos. |
| 2 — Integraciones y 8 — Herramientas para una startup | Selección por necesidad, permisos, mantenimiento y coste total (Parte 15); seguimiento de errores (Parte 17). Figma, GitHub, Playwright y Context7 ya estaban contemplados en este anexo. El resto del mapa puede servir para comparar proveedores, no como lista de servicios que haya que contratar. |
| 4 — Arquitectura del proyecto | Nombres, responsabilidades y documentación que ayudan a orientar al agente (Parte 15), sin imponer carpetas ni lenguajes del ejemplo. |
| 5 — Revisión con otro modelo y 7 — Auditoría de prompts | Revisión independiente y evaluación de instrucciones al cambiar de modelo (Parte 15). El plugin citado como `codex-plugin-cc`, sus comandos y `/claude-api prompt-audit` quedan sin verificar; no se incluyen como instrucciones operativas ni se asume el ahorro anunciado. |
| 6 — Seguridad del código generado | Controles explícitos de secretos, consultas, HTML, contraseñas, sesiones, autorización y permisos entre orígenes (Parte 11). El material solo permite recuperar nueve fallos; no se presenta como la lista completa de veinte. |
| 9 — Automatización de marketing | Separación entre borrador y publicación, permisos, aprobación y control de reintentos (Parte 15). No se incorpora una arquitectura de siete agentes como requisito para una web. |
| 10 — Prácticas web actuales | Preferencia por capacidades nativas y comprobación de compatibilidad (Parte 8). El paquete denominado Modern Web Guidance y su instalación no se han identificado; se usan las fuentes de plataforma indicadas abajo. |
| 11 — OmniVoice y 12 — Ootto para Reels | Fuera del alcance principal de esta guía: producción de voz y gestión de Instagram. No se incorporan instrucciones, precios o promesas sin validar. Si sus recursos se integran después en una web, se aplican los controles de contenido, derechos, accesibilidad y rendimiento existentes. |

**Documentación primaria consultada para los criterios añadidos:**

- Seguridad: OWASP sobre [gestión de secretos](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html), [consultas parametrizadas](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html), [prevención de XSS](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html), [almacenamiento de contraseñas](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), [autenticación](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) y [almacenamiento del navegador y comunicación entre orígenes](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html). Como ejemplo técnico, las cookies de sesión suelen requerir `Secure`, `HttpOnly` y una política `SameSite` adecuada al flujo, además de protección CSRF donde corresponda; no basta con cambiar una opción de almacenamiento.
- Contenido: [Google Search Central sobre IA generativa](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content), para revisar exactitud, calidad y relevancia, incluidos metadatos.
- Plataforma web: [Baseline](https://web.dev/baseline) para consultar disponibilidad entre navegadores. Los ejemplos del vídeo (`dialog.showModal()`, CSS Grid y Popover API) deben evaluarse según su función y los dispositivos objetivo; Baseline no certifica la accesibilidad de una implementación.

### Procedencia y alcance de la incorporación de octubre de 2026

- [Vídeo 3: animaciones con Huashu Motion](https://vm.tiktok.com/ZN8DxCSrJ/): incorporado como recurso opcional para demos y animaciones web.
- [Vídeo 7: comprobaciones de una web sin visitas](https://vm.tiktok.com/ZGdCbEyrp/): incorporado a SEO y analítica, matizando indexación, títulos y elegibilidad de la ficha local.
- [Vídeo 9: recursos de diseño para agentes](https://vm.tiktok.com/ZGdCaaujs/): incorporado al flujo de referencias, auditoría y revisión en navegador; nombres ambiguos marcados como pendientes.
- [Vídeo 10: mascota para una aplicación](https://vm.tiktok.com/ZGdCLP7y1/): incorporado únicamente lo transferible a identidad y recursos visuales de una web.

Se dejan fuera de esta guía los vídeos 1 y 2 (edición y colecciones generales de vídeos), 4 (certificaciones y empleo), 5 (plugins de gestión empresarial), 6 (utilidades de Windows) y 8 (gestión editorial de Instagram). No describen directamente la construcción o validación de una web; siguen disponibles en el lote original para otras guías.

---

## Anexo B — Plantillas Legales Base (España/UE)

> ⚠️ **Esto no es asesoría legal.** Son plantillas de partida con la estructura habitual exigida por el RGPD (Reglamento UE 2016/679) y la LSSI-CE (Ley 34/2002, España), pensadas para rellenar con los datos concretos de cada proyecto y **revisar siempre con un profesional legal antes de publicar**. Cada negocio tiene particularidades (sector regulado, menores, datos especialmente protegidos, transferencias internacionales, etc.) que estas plantillas no cubren.
>
> **Fuera de España/UE**, esta base no es válida tal cual: cada país tiene su propio marco (ej. CCPA/CPRA en California, LGPD en Brasil, PIPEDA en Canadá). Hay que sustituir las referencias a RGPD/LSSI-CE/AEPD por la normativa y autoridad local correspondiente, idealmente con apoyo legal de esa jurisdicción.

### B1 — Aviso Legal

```
AVISO LEGAL

1. DATOS IDENTIFICATIVOS
En cumplimiento del artículo 10 de la Ley 34/2002, de Servicios de la
Sociedad de la Información y de Comercio Electrónico (LSSI-CE), se
informa:
- Titular: [Nombre/razón social]
- NIF/CIF: [ ]
- Domicilio: [ ]
- Email de contacto: [ ]
- Teléfono: [ ] (opcional)
- Datos registrales: [registro mercantil, si aplica]

2. OBJETO
El presente aviso legal regula el acceso y uso del sitio web [URL],
titularidad de [nombre del titular].

3. CONDICIONES DE USO
El acceso a este sitio web es gratuito y está sujeto a las presentes
condiciones. El usuario se compromete a hacer un uso adecuado de los
contenidos y servicios ofrecidos.

4. PROPIEDAD INTELECTUAL E INDUSTRIAL
Todos los contenidos del sitio (textos, imágenes, logotipos, diseño,
código fuente) son propiedad de [titular] o de terceros que han
autorizado su uso, y están protegidos por la normativa de propiedad
intelectual e industrial.

5. EXCLUSIÓN DE RESPONSABILIDAD
[Titular] no se hace responsable de las interrupciones del servicio
por causas ajenas, ni del uso que el usuario haga de la información
disponible en el sitio.

6. LEGISLACIÓN APLICABLE Y JURISDICCIÓN
Las presentes condiciones se rigen por la legislación española. Para
la resolución de cualquier controversia serán competentes los
juzgados y tribunales de [ciudad], salvo que la normativa de
consumidores y usuarios establezca otro fuero.

7. ENLACES RELACIONADOS
Política de Privacidad: [enlace]
Política de Cookies: [enlace]

Última actualización: [fecha]
```

### B2 — Política de Privacidad

```
POLÍTICA DE PRIVACIDAD

En cumplimiento del Reglamento (UE) 2016/679 (RGPD) y la Ley Orgánica
3/2018 de Protección de Datos Personales y garantía de los derechos
digitales (LOPDGDD), se informa de lo siguiente:

1. RESPONSABLE DEL TRATAMIENTO
- Identidad: [Nombre/razón social]
- NIF/CIF: [ ]
- Dirección: [ ]
- Email de contacto: [ ]
- (Si aplica) Delegado de Protección de Datos: [ ]

2. FINALIDAD DEL TRATAMIENTO
Los datos facilitados a través de [formulario de contacto / registro /
compra / newsletter — especificar cada uno] se tratan con las
siguientes finalidades:
- [Finalidad 1: ej. responder a solicitudes de contacto]
- [Finalidad 2: ej. gestionar el pedido/servicio contratado]
- [Finalidad 3: ej. enviar comunicaciones comerciales, si se ha dado
  consentimiento expreso]

3. LEGITIMACIÓN
La base legal para el tratamiento es: [consentimiento del interesado /
ejecución de un contrato / interés legítimo / obligación legal —
especificar cuál aplica a cada finalidad].

4. DESTINATARIOS
[Indicar si los datos se ceden a terceros: proveedores de hosting,
pasarelas de pago, herramientas de email marketing, etc. Especificar
cada uno y si hay transferencias fuera de la UE].

5. PLAZO DE CONSERVACIÓN
Los datos se conservarán mientras se mantenga la relación con el
usuario y, posteriormente, durante los plazos legalmente exigibles.

6. DERECHOS DE LAS PERSONAS INTERESADAS
El usuario puede ejercer sus derechos de acceso, rectificación,
supresión, oposición, limitación del tratamiento y portabilidad de los
datos escribiendo a [email de contacto], adjuntando copia de un
documento identificativo. Asimismo, tiene derecho a presentar una
reclamación ante la Agencia Española de Protección de Datos (AEPD) si
considera que el tratamiento no se ajusta a la normativa.

7. PROCEDENCIA DE LOS DATOS
Los datos tratados proceden directamente del propio interesado a
través de [formularios del sitio web].

8. MEDIDAS DE SEGURIDAD
[Titular] aplica las medidas técnicas y organizativas necesarias para
garantizar la seguridad de los datos tratados (ver también Parte 11
del documento base).

Última actualización: [fecha]
```

### B3 — Política de Cookies

```
POLÍTICA DE COOKIES

1. ¿QUÉ SON LAS COOKIES?
Las cookies son pequeños archivos que se instalan en el dispositivo
del usuario al navegar por este sitio web, con distintas finalidades.

2. TIPOS DE COOKIES UTILIZADAS EN ESTE SITIO
[Rellenar solo las que apliquen realmente al proyecto]

- Cookies técnicas/necesarias: imprescindibles para el funcionamiento
  del sitio. No requieren consentimiento.
  · [Nombre de la cookie] — [finalidad] — [duración]

- Cookies analíticas: permiten medir el uso del sitio de forma
  agregada. Requieren consentimiento previo.
  · [Nombre de la cookie] — [finalidad] — [duración] — [proveedor]

- Cookies de personalización: recuerdan preferencias del usuario
  (idioma, región, etc.). Requieren consentimiento si no son
  estrictamente necesarias.
  · [ ]

- Cookies publicitarias/de terceros: usadas para mostrar publicidad
  relevante o medir campañas. Requieren consentimiento explícito.
  · [Nombre] — [finalidad] — [duración] — [proveedor]

3. CONSENTIMIENTO
Al acceder al sitio, se muestra un banner que permite aceptar,
rechazar o configurar las cookies no esenciales, conforme al artículo
22.2 de la LSSI-CE y el RGPD. El sitio no instala cookies no esenciales
hasta que el usuario presta su consentimiento (ver también Parte 14
del documento base: banner de cookies funcional).

4. CÓMO GESTIONAR O DESACTIVAR LAS COOKIES
El usuario puede modificar su consentimiento en cualquier momento
desde [panel de configuración de cookies del sitio / enlace al panel],
o eliminar las cookies desde la configuración de su navegador.

5. ACTUALIZACIONES
Esta política puede actualizarse para adaptarse a cambios legislativos
o en las cookies utilizadas por el sitio.

Última actualización: [fecha]
```

### B4 — Términos y Condiciones

```
TÉRMINOS Y CONDICIONES [DE USO / DE CONTRATACIÓN — elegir según aplique]

1. OBJETO
Los presentes términos regulan [el uso del sitio web / la contratación
de los servicios / la compra de productos] a través de [URL],
titularidad de [nombre del titular].

2. CONDICIONES DE ACCESO Y USO
El acceso al sitio es [gratuito / requiere registro]. El usuario se
compromete a facilitar información veraz y a hacer un uso lícito del
sitio.

3. [Si hay registro de usuario] CUENTA DE USUARIO
El usuario es responsable de la confidencialidad de sus credenciales
de acceso y de toda actividad realizada desde su cuenta.

4. [Si hay compra/contratación] PROCESO DE CONTRATACIÓN
- Descripción del proceso de compra/reserva/contratación: [ ]
- Precios: [indicar si incluyen impuestos, gastos de envío, etc.]
- Forma de pago: [métodos aceptados]
- Confirmación del pedido: [cómo y cuándo se confirma]

5. [Si hay compra a consumidores] DERECHO DE DESISTIMIENTO
El usuario/consumidor dispone de un plazo de 14 días naturales para
desistir de la compra sin necesidad de justificación, conforme al Real
Decreto Legislativo 1/2007. [Detallar excepciones si las hay —
contenido digital, productos personalizados, etc.]

6. GARANTÍAS Y DEVOLUCIONES
[Política de garantías y devoluciones aplicable, si hay venta de
productos/servicios]

7. RESPONSABILIDAD
[Titular] no garantiza la disponibilidad continuada del sitio ni se
hace responsable de daños derivados de un uso indebido por parte del
usuario.

8. MODIFICACIÓN DE LOS TÉRMINOS
[Titular] podrá modificar estos términos, siendo aplicable la versión
vigente en el momento del uso o contratación.

9. LEGISLACIÓN APLICABLE Y JURISDICCIÓN
Estos términos se rigen por la legislación española. Para consumidores,
será de aplicación el fuero de su domicilio conforme a la normativa de
protección de consumidores y usuarios.

Última actualización: [fecha]
```

---

## Historial de cambios

- **1.5** (2026-11-19): incorporadas las aportaciones pertinentes del lote de doce vídeos: contenido SEO con revisión editorial (Parte 7), capacidades nativas y compatibilidad (Parte 8), controles de seguridad del código generado (Parte 11), organización del proyecto, revisión de prompts, integraciones, automatización y costes (Parte 15), checklist ampliado (Parte 16) y seguimiento de errores (Parte 17). Anexo A ampliado con trazabilidad del lote y fuentes primarias; herramientas, comandos, precios y resultados no verificados diferenciados de los criterios aplicables. Sin cambios en la numeración de partes.
- **1.4** (2026-11-14): revisadas las listas aportadas de veinte comprobaciones de lanzamiento y diez medidas de seguridad, sin duplicar los requisitos ya cubiertos. Añadidas compresión explícita de imágenes, mensajería comercial opcional, redirección a HTTPS, filtrado de ataques, 2FA, escaneos y alertas, componentes fiables, copias automáticas externas y restauración probada. Ampliado el checklist final y añadidos ejemplos de WhatsApp, reCAPTCHA y mantenimiento de WordPress en el Anexo A; matizado el alcance de cambiar la URL de administración y de los requisitos dependientes del proyecto.
- **1.3** (2026-10-27): incorporado contenido web de los vídeos 3, 7, 9 y 10: referencias visuales y auditoría de interfaces (Parte 6), demos y mascotas opcionales (Parte 8), descubrimiento e indexación tras el lanzamiento (Parte 12), revisión en navegador (Partes 15-16) y validación de medición (Parte 19). Anexo A ampliado con procedencia, Playwright CLI, Huashu Motion y recursos pendientes de identificar; diferenciados rastreo e indexación y matizada la elegibilidad de fichas locales. Sin cambios en la numeración de partes.
- **1.2** (2026-10-03): nueva Parte 21 (Sitios Multidioma); el Prompt Maestro pasa a ser la Parte 22. Añadidos umbrales medibles de rendimiento (Parte 10), Ley Europea de Accesibilidad (Partes 9 y 20), entregabilidad del correo, monitorización y renovación de HTTPS (Parte 17) y fecha de revisión en el Anexo A. Checklists de las Partes 15 y 16 actualizados. Añadido README al repositorio.
- **1.1** (2026-10-03): corregidas las anclas del índice para GitHub, la numeración de las subsecciones del Prompt Maestro (entonces Parte 21) y la referencia al banner de cookies del Anexo B3 (Parte 14). Ampliados el proceso de la Parte 15 y el checklist de la Parte 16 para cubrir seguridad, voz de marca, analítica y e-commerce.
- **1.0**: versión inicial.

---

*Documento en evolución — próximas revisiones a definir según lo que vayamos afinando juntos.*
