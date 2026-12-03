# Lista de lanzamiento y operación

Antes de publicar, decide qué pruebas deben pasar en el entorno de pruebas y cuáles deben verificarse en el dominio final. Usa la lista en proyectos nuevos y despliegues con cambios relevantes.

- [ ] Las rutas principales, la página de error, HTTPS y las redirecciones funcionan en el dominio final.
- [ ] Se ha comprobado que la revisión esperada está activa en la web y en los servicios que cambian con ella.
- [ ] Se ha recorrido la acción principal hasta su efecto real. En formularios, compras o reservas, se ha comprobado el destino, el registro y la confirmación aplicables.
- [ ] Se han revisado datos de contacto, material publicado, textos legales y configuración de consentimiento según el proyecto.
- [ ] Las páginas públicas que deban descubrirse tienen los enlaces, sitemap y directivas previstos. El material privado requiere acceso autorizado.
- [ ] Si cambian datos persistentes, se han probado migración y restauración en un entorno aislado. Se conoce la compatibilidad con la versión anterior.
- [ ] Si hay tareas automáticas, alguien verificará su primera ejecución real y el aviso en caso de fallo.
- [ ] Se sabe quién recibe las alertas, cómo diagnosticar un fallo y dónde están las copias y el procedimiento de recuperación.
- [ ] Quedan registrados entorno, revisión, comprobaciones y pendientes. El equipo sabe qué impide publicar y qué puede esperar.

Amplía con las Partes 16, 17 y 20 y los casos de despliegue del [Anexo C](../guia-maestra-webs.md#anexo-c--pruebas-de-aceptación-y-regresión).
