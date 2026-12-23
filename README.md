# Blue Team y Respuesta a Incidentes — Fintech Segura Digital, S.A. de C.V.

Análisis de ciberseguridad orientado a la operación de **Blue Team** y **Security Operations Center (SOC)** desarrollado como trabajo de estancia profesional del TSU en Ciberseguridad (ESIT). La entidad analizada (**Fintech Segura Digital, S.A. de C.V.**) corresponde a un escenario ficticio del sector banca Fintech con fines académicos y de portafolio.

> **Nota de alcance:** Este repositorio documenta el análisis arquitectónico, operativo, de requerimientos y de riesgos del escenario. No incluye implementación productiva en la organización.

## Marcos de referencia
- **ISO/IEC 27001** — Gestión de la seguridad de la información.
- **ISO/IEC 27035** — Gestión de incidentes de seguridad de la información.
- **NIST Cybersecurity Framework (CSF)** — Buenas prácticas para detección, respuesta y resiliencia.

## Contexto y entorno tecnológico
La organización opera en un entorno híbrido (*on-premise* y nube) con servidores de aplicaciones críticas, bases de datos financieras, servicios web expuestos, correo corporativo y accesos remotos vía VPN. Su stack de monitoreo y defensa contempla:
- **SIEM** (centralización, correlación y alertas).
- **EDR / Antivirus** (visibilidad, aislamiento y contención en endpoints).
- **Firewalls perimetrales y WAF** (control de tráfico y protección web).
- **Seguridad de correo electrónico** (filtros antispam y anti-phishing).

## Actores y procesos clave
- **Roles:** Analistas SOC / Blue Team, IR Lead, Administradores de sistemas/redes/aplicaciones, Responsables de negocio, Comunicación institucional y Legal/Cumplimiento.
- **Flujo operativo:** Monitoreo y correlación → Triage por severidad → Escalamiento (L1, L2, L3) → Contención → Erradicación → Recuperación → Comunicación → Cierre y lecciones aprendidas.

## Activos críticos identificados
| Activo | Criticidad | Función principal |
| :--- | :--- | :--- |
| Plataforma SIEM | Crítica | Centralización y correlación de eventos de seguridad |
| Servidores de aplicaciones críticas | Crítica | Soporte de servicios financieros digitales y procesos centrales |
| Bases de datos financieras | Crítica | Almacenamiento de información financiera, credenciales y datos personales |
| Servicios de correo corporativo | Crítico | Comunicación interna y externa con intercambio de documentación relevante |
| Consolas de EDR y antivirus | Alta | Detección, investigación y contención en estaciones de trabajo y servidores |
| Firewalls y WAF | Alta | Control perimetral y protección de servicios web expuestos |
| Documentación de procedimientos y playbooks | Alta | Estandarización operativa y reducción de dependencia del conocimiento tácito |

## Brechas y escenarios de riesgo principales
- **Vulnerabilidades detectadas:** Inventario de activos desactualizado, ingesta/configuración inconsistente de logs, falta de priorización de alertas, playbooks incompletos, roles sin formalizar y ausencia de métricas MTTD/MTTR.
- **Escenarios críticos:**
  - *Phishing / Malware* → Correo y endpoints (por falta de playbooks documentados).
  - *Ransomware* → Servidores y bases de datos (por logs inconsistentes y detección lenta).
  - *Intrusión web* → Aplicaciones críticas (por segmentación de red insuficiente).

## Requerimientos priorizados (REQ-01 a REQ-10)
| ID | Tipo | Requerimiento | Prioridad |
| :--- | :--- | :--- | :--- |
| REQ-01 | Funcional | Correlacionar eventos críticos en el SIEM en tiempo casi real | Alta |
| REQ-02 | Funcional | Contar con proceso formal de triage y clasificación por severidad | Alta |
| REQ-03 | Funcional | Mantener playbooks documentados por tipo de incidente | Alta |
| REQ-04 | Funcional | Implementar un canal oficial de comunicación para incidentes | Media |
| REQ-05 | Funcional | Definir escalamiento claro por niveles (L1/L2/L3) | Alta |
| REQ-06 | No funcional | MTTD máximo de 15 minutos para incidentes críticos | Alta |
| REQ-07 | No funcional | MTTR inicial menor a 1 hora para incidentes críticos | Alta |
| REQ-08 | No funcional | Enviar logs al SIEM desde al menos el 90% de los activos críticos | Alta |
| REQ-09 | No funcional | Disponibilidad mínima del 99% en herramientas de monitoreo | Media |
| REQ-10 | No funcional | Registrar y auditar todas las acciones ejecutadas durante un incidente | Alta |

## Matriz de Riesgo (BT-01 a BT-10)
![Matriz de Riesgo](assets/matriz-riesgo.jpeg)

| ID | Riesgo (Pre-mitigación) | Nivel inicial | Área / Ubicación | Mitigación / Remediación | Nivel post-mitigación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| BT-01 | Incidentes no detectados por mala correlación SIEM | Extremo | SOC / Monitoreo | Ajustar reglas de correlación, integrar logs críticos y dashboards | Alto |
| BT-02 | Respuesta tardía a incidentes críticos | Muy Alto | Respuesta a Incidentes | Definir SLA, medir MTTD/MTTR y seguimiento por tickets | Alto |
| BT-03 | Saturación de alertas (*alert fatigue*) | Extremo | SOC | Clasificación de alertas y automatización de triage | Medio |
| BT-04 | Falta de procedimientos documentados | Muy Alto | Gestión de Incidentes | Documentar y aprobar playbooks | Medio |
| BT-05 | Roles y responsabilidades no claros | Alto | Coordinación IR | Definir RACI y capacitar al personal | Bajo |
| BT-06 | Errores humanos en análisis de incidentes | Alto | Blue Team | Capacitación continua y simulacros | Bajo |
| BT-07 | Comunicación deficiente durante incidentes | Alto | Gestión de Incidentes | Canales oficiales y plantillas | Bajo |
| BT-08 | Uso indebido de cuentas privilegiadas | Alto | Gestión de Accesos | Monitoreo de cuentas privilegiadas | Alto |
| BT-09 | Logs incompletos o mal configurados | Muy Alto | SIEM / Monitoreo | Revisión periódica de logs y retención | Medio |
| BT-10 | Falta de revisión post-incidente | Alto | Gestión Post-Incidente | Procedimiento formal de lecciones aprendidas | Bajo |

## Documentación incluida
- `docs/analisis-completo.md` — Desarrollo íntegro del documento (introducción, objetivos, entorno, actores, procesos, conclusiones y glosario).
- `assets/matriz-riesgo.png` — Captura original de la matriz de riesgos.
- `original/Trabajo_Estancia_Profesional.docx` — Documento fuente (recomendable adjuntar también su exportación en PDF para vista previa directa en GitHub).
```[cite: 1]
