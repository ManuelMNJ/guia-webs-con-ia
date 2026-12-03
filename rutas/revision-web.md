# Revisar una web existente con IA

Usa esta ruta para detectar problemas antes de publicar, revisar un cambio o decidir qué mejorar en una web que ya se usa. Puedes facilitar una URL, el código, capturas o una combinación. Anota qué partes se pueden comprobar con cada material.

## Prompt para copiar

```text
Revisa esta web usando la Guía Maestra para Webs y las listas adjuntas.
Necesito un diagnóstico. Mantén el código y el sitio en modo de lectura
durante la revisión.

URL, repositorio o capturas: [ ]
Objetivo de la web y público: [ ]
Recorridos o páginas prioritarias: [ ]
Entorno y versión: [producción, vista previa o local, si se conoce]
Accesos disponibles y acciones permitidas: [ ]
Qué me preocupa o qué ha cambiado: [ ]

Empieza por los recorridos que sostienen el objetivo de la web y revisa
una muestra de sus plantillas. Cuando tengas navegador autorizado,
recórrelas en móvil y escritorio. Si tienes acceso al código, úsalo
para confirmar causas cuando sea posible. Respeta las acciones
permitidas y deja pendientes las pruebas que requieran otros accesos.

Para cada hallazgo, indica dónde ocurre, qué comprobaste, qué pasó,
a quién afecta, cómo mejorarlo y cómo verificar la corrección. Distingue
hallazgos observados, hipótesis pendientes y puntos fuera del alcance.
Prioriza según el impacto real en el recorrido, los datos o la operación.

Entrega un resumen con los tres hallazgos más importantes, si los hay,
y un informe con los resultados y las comprobaciones pendientes.
Incluye lo necesario para que otra persona pueda repetir cada prueba.
```

Usa la [plantilla de informe](../plantillas/informe-de-revision.md) y elige las listas de [diseño y contenido](../listas/diseno-y-contenido.md), [calidad técnica](../listas/calidad-tecnica.md) y [lanzamiento y operación](../listas/lanzamiento-y-operacion.md). Para pruebas paso a paso, consulta el [Anexo C](../guia-maestra-webs.md#anexo-c--pruebas-de-aceptación-y-regresión).
