# Consulta a DevOps

Puntos que el proyecto no puede resolver solo. Cada uno trae la pregunta, el motivo y la opción que recomendamos. Al recibir la respuesta, se registra en docs/decisiones.md y se quita de los pendientes de CLAUDE.md.

No respondas con claves, tokens ni URLs secretas: indica dónde están guardados, no su valor.

## Bloqueante

### 1. Conexión entre GitHub y Jenkins

- Situación: GitHub no alcanza a Jenkins y Jenkins tampoco sale a GitHub.
- Motivo: sin esa conexión Jenkins no puede traer el código ni publicar el estado de cada pull request, y la rama principal no puede exigir controles en verde.
- Preguntas:
  1. ¿Se puede abrir solo la salida de Jenkins hacia github.com, por proxy o regla de firewall?
  2. Si no, ¿se puede montar un espejo interno del repositorio?
  3. ¿Qué plugin de Jenkins detecta los pull requests?
- Recomendamos: abrir solo la salida de Jenkins hacia github.com. Jenkins consulta cada pocos minutos; no se expone Jenkins hacia afuera.

## Datos que solo DevOps tiene

### 2. Repositorio de artefactos y registro de imágenes

- Situación: ya existen, pero no sabemos cuáles son.
- Preguntas:
  1. ¿Es Nexus o Artifactory? ¿Cuál es su dirección?
  2. ¿Cuál es la dirección del registro de imágenes y su ruta para este sistema?
  3. ¿Cómo se autentica Jenkins? Indica dónde se guardan las credenciales.
  4. ¿El registro de imágenes lo escanea Trivy?

### 3. Secretos en los pods

- Situación: las claves sensibles (base de datos, cuenta del directorio y reCAPTCHA) van en Vault. El resto de la configuración va en el repositorio Git interno de propiedades, una carpeta por entorno.
- Preguntas:
  1. ¿El clúster tiene inyector de Vault, External Secrets u otro componente de integración?
  2. ¿Cómo recibe la aplicación las propiedades del repositorio Git: Spring Cloud Config Server o copia al pod?
  3. ¿Quién crea la ruta del sistema en Vault y el rol de acceso del pod?
- Recomendamos: inyector de Vault; External Secrets si no existe; Spring Cloud Vault solo si ninguno es posible.

### 4. Directorio LDAP

- Situación: el ingreso es por LDAPS, con doble factor exigido por el directorio.
- Preguntas:
  1. ¿Qué tipo de directorio es (Active Directory u otro)?
  2. ¿Cuál es el servidor, el puerto LDAPS y la base de búsqueda?
  3. ¿Quién entrega la cuenta de servicio? Su clave va en Vault.
  4. ¿El certificado del servidor lo firma una entidad que el sistema ya reconoce?

### 5. API PDF del Mineduc

- Situación: desarrollo y QA usan el servicio de desarrollo; producción tiene su propia URL.
- Preguntas:
  1. ¿Cuál es la URL de producción?
  2. ¿Cómo se autentica el sistema ante el servicio?

## Confirmaciones y avisos

### 6. Webhook de Portainer y manifiestos

- Situación: Jenkins despliega llamando a un webhook de Portainer, con una URL por entorno. Los manifiestos son Kustomize, con mínimo 2 réplicas en producción, rolling update y comprobaciones de salud.
- Pregunta: ¿el webhook respeta esos manifiestos o los reemplaza con una configuración propia de Portainer?

### 7. Repositorio de propiedades con claves en texto plano

- Situación: el repositorio Git interno de propiedades guarda claves en texto plano, y quedan en su historial. Este sistema no las usará: sus claves sensibles van en Vault.
- Aviso: conviene que DevOps evalúe moverlas a Vault y rotarlas, porque limpiar el historial de Git no las deja sin riesgo.

### 8. Respaldos y recuperación de la base de datos

- Situación: están fuera del alcance del proyecto y no tienen responsable. Es el mayor riesgo abierto.
- Preguntas:
  1. ¿Quién respalda y restaura PostgreSQL en producción?
  2. ¿Con qué frecuencia y cuánto tiempo se conservan los respaldos?
  3. ¿Quién puede ejecutar una restauración cuando una reversa de despliegue lo requiera?
- Sin esto no debería pasar nada a producción.
