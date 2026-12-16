![Anthony Zamora Martínez · anths3c · Detección y análisis de amenazas](./assets/anths3c.svg)

<p align="center">
  <strong>Valencia, España</strong> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/anthony-zamora-mart%C3%ADnez-5382b9235/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://github.com/anths3c/anthwatch-soc-lab">Laboratorio SOC</a> &nbsp; · &nbsp;
  <a href="https://github.com/anths3c/ai-security">Seguridad en IA</a>
</p>

Soy Anthony. En mi laboratorio con **Linux y Wazuh** escribo reglas de detección y pongo a prueba las alertas con conexiones reales. Documento qué ocurrió, qué evidencias encontré y qué dudas quedan por resolver.

## Tres fallos y un acceso correcto en 23 segundos

¿Alguien ha conseguido entrar o el usuario se ha equivocado de contraseña? Para investigar esa secuencia creé la regla `100100` de Wazuh, que relaciona los intentos SSH de una misma cuenta e IP.

Al repetir la prueba con `auth.log`, descubrí que **rsyslog agrupaba mensajes repetidos**. Corregí la configuración y comprobé que Wazuh recibía cada intento por separado.

**[Leer el caso completo →](https://github.com/anths3c/anthwatch-soc-lab/blob/main/docs/casos/003-ssh-fallos-seguidos-de-exito.md)** &nbsp; · &nbsp; [Ver las pruebas con auth.log](https://github.com/anths3c/anthwatch-soc-lab/tree/main/docs/validaciones/caso-003-auth-log)

## Proyectos

| Proyecto | Qué encontrarás |
| :--- | :--- |
| **[Anthwatch SOC Lab](https://github.com/anths3c/anthwatch-soc-lab)** | Reglas de Wazuh, pruebas de correlación y análisis de alertas en tres máquinas Ubuntu. |
| **[Anthwatch Triage Agent](https://github.com/anths3c/anthwatch-triage-agent)** | Un prototipo que usa Qwen3 en local para clasificar eventos SSH sintéticos. Python contrasta la respuesta con los registros originales. |
| **[Vigía](https://github.com/anths3c/vigia-anthwatch)** | Una aplicación con FastAPI, SQLite y Docker para investigar incidencias simuladas y documentar su evolución. |
| **[AI Security](https://github.com/anths3c/ai-security)** | Mis apuntes y ejercicios en español sobre aprendizaje automático, redes neuronales y seguridad en IA. |

## Formación

Soy técnico superior en **ASIR y DAW**. Curso la especialización en Ciberseguridad en el **CIPFP Cheste** y preparo la **OSCP** para entender mejor las técnicas de ataque y reconocer su rastro en los registros.
