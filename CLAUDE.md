# Reglas del proyecto

Fuente única de reglas, versiones y pendientes. Las decisiones del proyecto están en docs/decisiones.md. Las skills en .claude/skills/ remiten aquí.

Arquetipo para proyectos del Ministerio de Educación de Chile (Mineduc).

## Cómo usar este arquetipo

1. Crea el repositorio del proyecto con «Use this template» desde el arquetipo, en la organización del equipo y con la visibilidad que indica la skill revision (configuracion-github.md). Agrega el arquetipo como remoto para actualizarlo después (ver «Actualizar desde el arquetipo»).
2. Revisa los valores por defecto y registra los cambios en docs/decisiones.md.
3. Completa los requisitos (skill requisitos) y la matriz de permisos.
4. Resuelve los pendientes antes de diseñar lo que dependa de ellos.

## Actualizar desde el arquetipo

El arquetipo mejora con lo que aprende cada proyecto. Para traer esas mejoras sin perder lo propio del proyecto:

1. El proyecto tiene el arquetipo como remoto: `git remote add arquetipo <dirección del arquetipo>`.
2. Al empezar cada etapa, o cuando el arquetipo publique cambios, compara: `git fetch arquetipo` y `git diff HEAD arquetipo/main -- .claude/skills .github .gitignore .gitattributes`.
3. Adopta los cambios en una rama y un pull request propios («Actualizar desde el arquetipo al <fecha>»). Nunca integres el arquetipo completo: solo los archivos genéricos.
4. Lo propio del proyecto no se reemplaza; se revisa a mano:
   - CLAUDE.md: copia las reglas nuevas, conservando los pendientes, nombres y valores del proyecto.
   - Archivos que solo existen en el proyecto: diseno-proyecto.md, requisitos-proyecto.md, la matriz de permisos completa, docs/decisiones.md y los planes en docs/.
5. Si una regla nueva del arquetipo choca con una decisión del proyecto, prevalece la decisión registrada; si conviene cambiarla, se decide y se registra.
6. Al revés: si el proyecto aprende algo útil para otros, propónlo al arquetipo con su propio pull request.

## Stack

| Componente | Versión o herramienta |
|---|---|
| Java | 21 |
| Spring Boot | 4.1.3 |
| Spring Modulith | 2.1.2 (importar su BOM) |
| PostgreSQL | 16 |
| JUnit Jupiter | 6 |
| Compilación | Maven |
| Pantallas | Thymeleaf con Bootstrap |
| Generación de PDF | API PDF del Mineduc, con plantillas HTML (.claude/skills/arquitectura/api-pdf.md) |

- Pruebas: Mockito, AssertJ, Testcontainers. Cobertura: JaCoCo.
- Repositorio: Git en GitHub. CI/CD: Jenkins Freestyle.
- Calidad y seguridad: Sonar, Dependency-Check, Trivy.
- Despliegue: Kubernetes con Portainer, desde Jenkins. Todo sistema pasa a producción en Kubernetes.
- Secretos: Vault. Monitoreo: Prometheus, Grafana Alloy, Loki, Grafana.
- No fijar a mano las versiones que gestiona Spring Boot sin justificarlo. No cambiar versiones sin aprobación.

## Criterios de bloqueo

- Quality Gate de Sonar, con cobertura mínima de 80 % sobre todo el proyecto.
- Dependency-Check y Trivy: bloquean vulnerabilidades altas y críticas.

## Reglas generales

- Nada de secretos en el código, los commits ni los logs.
- Nadie integra su propio cambio sin la aprobación de otra persona.
- No desplegar en producción sin aprobación de DevOps.
- Consumo de tokens: un chat por paso y las reglas de .claude/skills/planificar/ahorro-de-tokens.md.
- Nunca subir al repositorio planillas, volcados ni archivos con datos reales. Las pruebas usan datos anonimizados. Excepción: copias de fuentes oficiales públicas, sin datos personales, en docs/fuentes/ (ver datos-de-referencia.md en la skill arquitectura).

## Aprobaciones por etapa

Roles propuestos; confirma y anota el nombre en cada proyecto.

| Etapa | Aprueba | Nombre |
|---|---|---|
| Requisitos y matriz de permisos | Responsable del producto | <nombre> |
| Arquitectura y modelo de datos | Área de arquitectura | <nombre> |
| Pantallas | Responsable del producto, con usuarios | <nombre> |
| Plan de un cambio | Líder técnico | <nombre> |
| Código | Otra persona del equipo | <nombre> |
| Pruebas de aceptación | Responsable del producto | <nombre> |
| Migración de datos | Responsable del producto | <nombre> |
| Producción | DevOps | <nombre> |

Aprobación del código en GitHub:

- GitHub no permite aprobar un pull request propio. Si Claude sube las ramas con la cuenta del responsable, ese responsable aparece como autor y no puede registrar la aprobación que exige «Código: otra persona del equipo».
- Cada proyecto elige una de estas formas y la registra en docs/decisiones.md:
  1. Cuenta de servicio para Claude (recomendada): Claude sube las ramas y abre los pull requests con una cuenta propia, sin permiso para integrar en la rama principal; el responsable revisa y aprueba en GitHub.
  2. Segundo revisor: otra persona del equipo aprueba cada pull request en GitHub.
- Mientras no exista ninguna de las dos, cada pull request indica en su descripción quién lo revisó y cuándo, y la protección de la rama principal no puede exigir aprobaciones (ver la skill revision).

## Criterio de terminado por tarea

- Cumple sus criterios de aceptación, con pruebas que citan el requisito.
- Pull request que cita el requisito, aprobado por otra persona.
- Controles de CLAUDE.md en verde.
- Documentación actualizada y sin datos reales ni secretos.

## Valores por defecto

- Referencia gráfica: la del Mineduc, https://staticv3.mineduc.cl/
- Autenticación: LDAP sobre conexión cifrada (LDAPS), más una cuenta de Administrador de emergencia propia del sistema.
- Inicio de sesión: reCAPTCHA v3 (por puntaje). NUNCA desafíos de identificar imágenes.
- Intentos de clave: máximo 3 fallidos. Al tercero, bloqueo de 15 minutos, con desbloqueo automático o antes por el Administrador. El contador se reinicia al ingresar bien.
- Puntaje de reCAPTCHA: mínimo 0,5, ajustable con el uso real. Con puntaje bajo, rechazar y permitir reintentar en 30 segundos.
- Claves de reCAPTCHA: las entrega el responsable del proyecto; la secreta va en Vault, nunca en el repositorio ni en un chat.
- Si Google no responde: se permite el ingreso con usuario y contraseña, se mantiene el límite de intentos y se genera una alerta.
- Mensaje de ingreso fallido: «No fue posible ingresar», sin revelar si el usuario existe.
- Generación de PDF: API PDF del Mineduc. Desarrollo local y QA usan https://webdockerdesa.mineduc.cl/api-pdf; producción tiene su propia URL. La URL se configura por ambiente, nunca fija en el código. Definición y uso en .claude/skills/arquitectura/api-pdf.md.
- Analítica de uso: Google Analytics. El ID de medición lo entrega el responsable del proyecto. Se miden pantallas visitadas, uso de las funciones principales, errores y dispositivos.

## Decisiones del proyecto

El registro está en docs/decisiones.md, una línea por decisión con fecha, número y quien aprueba. Las decisiones nuevas se agregan allí, no en este archivo (CLAUDE.md se carga completo en cada llamada de Claude). Léelo antes de planificar o cambiar un área ya decidida. Si una decisión cambia una regla de este archivo, la regla se actualiza aquí.

## Fuera de alcance

- Respaldos y recuperación de la base de datos. Es el mayor riesgo abierto: necesita un responsable antes de producción.

## Pendientes (no suponer respuestas)

- Datos del directorio LDAP: tipo de directorio, servidor y puerto (LDAPS), base de búsqueda, cuenta de servicio (su clave va en Vault) y quién la entrega.
- Cuál es el repositorio de artefactos (Nexus o Artifactory) y el registro de imágenes existentes, sus direcciones y cómo se autentica Jenkins en ellos (credenciales en Vault o en Jenkins, nunca en el repositorio).
- BLOQUEANTE para CI: GitHub no alcanza a Jenkins y Jenkins tampoco sale a GitHub, así que hoy no puede traer el código ni publicar estados. DevOps debe decidir cómo se conectan (propuesta: abrir solo salida de Jenkins hacia github.com por proxy o regla de firewall; alternativa: espejo interno del repositorio) y qué plugin detecta los pull requests.
- Cómo llegan a los pods las claves de Vault (propuesta: inyector de Vault, o External Secrets si no existe; Spring Cloud Vault solo si ninguno es posible) y cómo recibe la aplicación las propiedades del repositorio Git (Spring Cloud Config Server o copia al pod). Lo decide DevOps según lo instalado en el clúster.
- Revisión legal de datos personales y de Google Analytics: la solicita el responsable del producto al área jurídica antes de las pruebas de aceptación (consultar si el sistema trata datos personales y qué normas aplican, si Google Analytics puede usarse en un sistema del Estado dado que envía datos fuera del país, y plazos de conservación y accesos). Mientras no haya dictamen, Google Analytics queda desactivado por defecto, con un interruptor de configuración, y no recibe datos personales ni identificadores de usuario.
- API PDF: URL de producción, autenticación, sintaxis de las plantillas y quién las registra (detalle en .claude/skills/arquitectura/api-pdf.md).
- Responsable y frecuencia de revisión de las tablas paramétricas de fuente oficial y de la normativa que afecta al sistema.
