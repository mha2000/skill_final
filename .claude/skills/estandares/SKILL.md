---
name: estandares
description: Reglas de programación del equipo; úsala al escribir o modificar código.
---

# Estándares de programación

Versiones y herramientas: ver CLAUDE.md.

## Forma de trabajo

- Sigue el plan aprobado y el estilo del código existente.
- Una rama por tarea; sin commits directos a la rama principal.
- Commits pequeños y claros, que compilen y pasen las pruebas.
- Integra solo mediante pull request. Sin push forzado en ramas compartidas.
- Si se sube un secreto, avisa de inmediato para revocarlo.

## Código

- Cada módulo expone solo interfaces públicas.
- Mantén una prueba con ApplicationModules.verify() de Spring Modulith.
- Separa API, negocio, datos e integraciones.
- Valida entradas y maneja errores de forma consistente.
- Documenta los cambios de API con OpenAPI.
- Sin estado en memoria que deba compartirse entre réplicas.

## Base de datos

- Cada cambio va en una migración nueva. Nunca edites una aplicada.
- No elimines ni renombres columnas en la misma versión que deja de usarlas.
- Configura `spring.jpa.hibernate.ddl-auto=validate`: Hibernate compara las entidades con las tablas al partir y la aplicación no inicia si no coinciden. Nunca uses update ni create en un ambiente compartido.
- Tipos que Hibernate exige: la columna de orden de una lista (@OrderColumn) es int, no smallint.
- Fechas con hora: en la base, timestamptz; en Java, Instant con JPA. Con JdbcClient o JdbcTemplate pasa OffsetDateTime, porque el driver de PostgreSQL no acepta Instant como parámetro.
- Si el SQL se arma en el código (por ejemplo, un servicio genérico para varias tablas), los nombres de tabla y columna salen solo de definiciones del código, nunca de lo que envía el usuario. Los valores van siempre como parámetros, y una prueba verifica que esos nombres sean identificadores válidos.
- Los filtros, el orden y la paginación de una lista se resuelven en la base. El campo de orden sale de una lista permitida, no del texto recibido.

## Seguridad y logs

- Secretos en Vault. Sin criptografía propia.
- Logs en JSON, sin contraseñas, códigos, tokens ni datos personales.

Antes de terminar, ejecuta mvn clean verify y di qué no pudiste verificar.
