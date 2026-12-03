# Proyecto nuevo con IA

Usa esta ruta cuando quieras construir una web que vaya a mantenerse y pueda salir a producción. Rellena el [brief](../plantillas/brief-web.md) y pásalo al agente junto con el prompt. Si ya tienes un repositorio, añade sus instrucciones de trabajo.

## Prompt para copiar

```text
Ayúdame a arrancar este proyecto web. Usa el brief adjunto y la Guía
Maestra para Webs si la he incluido.

Entrega que quiero ahora: [propuesta, primer recorrido funcional o
proyecto listo para una revisión de lanzamiento]
Repositorio o tecnología existente: [ruta o enlace, si aplica]
Personas que aprueban contenido, diseño y puesta en producción: [ ]

1. Lee primero el brief y, si existe, la estructura del repositorio,
   sus convenciones y sus comandos. Pregunta por lo que cambie el
   alcance o una decisión costosa de revertir.
2. Propón el mapa de páginas, el objetivo de cada página, el recorrido
   principal, la dirección visual y una primera entrega verificable.
   Expón las dependencias externas y los criterios para aceptar la
   entrega. Si he pedido validar la propuesta, espera mi respuesta.
3. Si la entrega incluye implementación, construye primero un tramo
   completo desde la pantalla inicial hasta el resultado esperado.
   Incluye los estados de carga, error y vacío que correspondan.
   Reutiliza el código y los patrones que ya usa el repositorio.
4. Comprueba el recorrido en los entornos disponibles. Revisa diseño,
   contenido y calidad técnica con las listas aplicables. Usa la lista
   de lanzamiento cuando la entrega vaya a producción.
5. Entrega cómo ejecutar y probar el proyecto, qué quedó implementado,
   qué comprobaste realmente y qué sigue pendiente. Si hay una
   integración simulada, identifícala donde afecte a la experiencia.
```

Consulta las listas de [diseño y contenido](../listas/diseno-y-contenido.md), [calidad técnica](../listas/calidad-tecnica.md) y [lanzamiento y operación](../listas/lanzamiento-y-operacion.md). La [Parte 22 de la guía completa](../guia-maestra-webs.md#parte-22--prompt-maestro-para-empezar-un-proyecto-desde-cero) contiene un prompt de arranque más detallado.
