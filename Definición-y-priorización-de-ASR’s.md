# Definición y priorización de ASR’s (Architecturally Significant Requirements)
[INDICE](https://github.com/Yineth-123/Dev-soft-EntregaProyecto/wiki/Entrega-proyecto-%E2%80%90-1)


<!--StartFragment--><html><head></head><body>
Atributo de Calidad | Escenario de Calidad | Nivel de Importancia
-- | -- | --
Seguridad | Si un usuario no autenticado intenta acceder a información, el sistema debe bloquearlo y registrar el intento. | Alta
Trazabilidad | Cada operación debe quedar registrada en un log de auditoría consultable. | Alta
Rendimiento | Las consultas y reportes deben generarse en menos de 3 segundos. | Alta
Escalabilidad | El sistema debe poder ampliarse para soportar más usuarios y operaciones sin cambios drásticos. | Media
Usabilidad | Los usuarios deben poder aprender a usar el sistema sin entrenamiento formal. | Media
Mantenibilidad | La estructura modular debe permitir la evolución del sistema sin reescribir su núcleo. | Alta
Disponibilidad | El sistema debe estar disponible el 99% del tiempo en jornada laboral. | Media

</body></html><!--EndFragment-->


# ARBOL DE PRIORIZACIÓN

                        Calidad del Sistema
                        /           \
                Seguridad           Rendimiento
               /        \                 \
     Autenticación     Trazabilidad     Escalabilidad
                               \
                            Mantenibilidad

