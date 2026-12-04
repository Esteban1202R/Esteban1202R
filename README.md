# Hola, soy Ian Esteban Ruiz Posso

Estudiante de **Ingeniería de Sistemas y Computación** en la Universidad de Cundinamarca y **técnico en Sistemas del SENA**. Me enfoco en **ciberseguridad**: monitoreo y respuesta (SOC), gestión de vulnerabilidades y seguridad de aplicaciones (AppSec).

Busco **práctica o cargo junior en ciberseguridad** en Bogotá o remoto.

## Proyecto destacado

### [authh](https://github.com/Esteban1202R/authh): e-commerce en microservicios con evaluación de seguridad propia

Tres microservicios en Java 21 y Spring Boot (auth, catálogo y notificaciones) con arquitectura hexagonal y PostgreSQL. Les hice una **evaluación de vulnerabilidades con OWASP Top 10:2025** con formato de informe MSSP:

- 11 hallazgos con puntaje **CVSS 3.1**, entre ellos un IDOR con toma de cuenta (9.1), recarga de saldo sin autenticación y un relay de SMS y correo abierto;
- pasos para reproducir cada hallazgo y un plan de remediación priorizado;
- correcciones con Spring Security + JWT, autorización por dueño y rol, autenticación entre microservicios y límite de intentos en el login, cada una con su prueba automática.

[Informe de seguridad](https://github.com/Esteban1202R/authh/blob/main/docs/seguridad/EVALUACION_SEGURIDAD.md)

## En construcción

Proyectos de ciberseguridad que estoy publicando uno a uno:

- **soc-detecciones:** detecciones de fuerza bruta y escaneo sobre logs, con búsquedas en Splunk (SPL) y MITRE ATT&CK.
- **vuln-prioritizer:** priorización de hallazgos de Nessus/OpenVAS con CVSS, EPSS y el catálogo KEV de CISA.
- **fortigate-auditor:** auditoría de configuraciones de firewall FortiGate frente a buenas prácticas e ISO 27001.
- **pentest-web-lab:** laboratorio propio de pentest web con OWASP Juice Shop e informe de hallazgos.
- **ai-alert-triage:** clasificación de tráfico de red con machine learning para apoyar el triage de alertas.

## Tecnologías

- **Seguridad:** OWASP Top 10, CVSS 3.1, revisión de código, control de acceso, JWT, Spring Security
- **Desarrollo:** Java 21, Spring Boot, Spring Data JPA, REST, PostgreSQL, Python, Git
- **Herramientas:** Postman, IntelliJ IDEA, Maven

## Contacto

- Correo: ieruiz@ucundinamarca.edu.co
- LinkedIn: [linkedin.com/in/esteban-ruiz-825676205](https://www.linkedin.com/in/esteban-ruiz-825676205/)
