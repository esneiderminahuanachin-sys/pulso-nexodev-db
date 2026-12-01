# Pulso — NexoDev (Base de datos híbrida SQL Server y MongoDB)

Repositorio del proyecto de base de datos **Pulso**, estructurado con un enfoque híbrido:
- **SQL Server:** modelo relacional del sistema.
- **MongoDB:** base de datos documental `pulso` con las colecciones `webhook_events` e `issue_activity_logs`.
- **Modelo documental:** `pulso_documentos.json` (generado en Hackolade).

## Orden de ejecución (Anexo I)
1. Creación y configuración de la base de datos y tablas en SQL Server.
2. Creación y configuración de la base de datos `pulso` y sus colecciones en MongoDB.
3. Carga de datos iniciales / pruebas y consultas o validaciones.
4. Ejecución de los scripts de automatización o integración (si aplica).
