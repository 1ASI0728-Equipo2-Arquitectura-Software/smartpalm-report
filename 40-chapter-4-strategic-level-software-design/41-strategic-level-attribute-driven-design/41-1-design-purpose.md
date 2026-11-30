# 4.1. Strategic-Level Attribute-Driven Design.

### 4.1.1. Design Purpose

El propósito del proceso de Attribute-Driven Design (ADD) de Smart Palm es transformar las necesidades de los palmicultores e ingenieros agrónomos de la Amazonia peruana en decisiones arquitectónicas verificables. La solución debe reducir la dependencia de inspecciones manuales esporádicas y permitir que una lectura capturada en campo se convierta, aun bajo conectividad intermitente, en información técnica, una alerta o una recomendación agronómica oportuna.

El problema no se limita a presentar datos en una aplicación. Smart Palm debe operar en plantaciones con cobertura de red irregular, conservar las lecturas durante interrupciones, procesar umbrales cerca de la fuente y sincronizar la información sin duplicarla cuando regrese la conexión. Al mismo tiempo, debe ofrecer al Palm Grower una experiencia móvil simple para conocer el estado de sus cultivos y al Agronomist una experiencia web que le permita supervisar varias plantaciones, priorizar zonas críticas, ajustar umbrales y documentar recomendaciones e intervenciones.

El diseño también debe sostener el modelo de negocio SaaS de TempWise. La plataforma tiene que incorporar nuevos clientes, plantaciones y dispositivos sin comprometer el aislamiento de datos entre suscriptores; integrar pagos, notificaciones y fuentes agronómicas o climáticas externas; y permitir que las capacidades de mayor demanda evolucionen y se desplieguen de manera independiente. Por ello, para esta nueva versión se adopta una arquitectura de microservicios alineada con los bounded contexts identificados en el diseño estratégico de dominio, en reemplazo del monolito modular utilizado como referencia en el proyecto original.

#### Objetivos del diseño

El proceso ADD persigue los siguientes objetivos:

1. **Continuidad operativa en campo:** mantener la captura, validación y evaluación básica de lecturas cuando no exista conexión con la nube, con almacenamiento local de hasta 72 horas y sincronización posterior.
2. **Respuesta agronómica oportuna:** detectar condiciones fuera de umbral y comunicar alertas críticas con una latencia controlada cuando exista conectividad.
3. **Integridad y trazabilidad:** evitar pérdida, duplicación o desorden de lecturas durante reintentos y conservar la relación entre lectura, alerta, recomendación e intervención.
4. **Seguridad y aislamiento:** autenticar personas y dispositivos, aplicar autorización por rol y suscripción, y evitar el acceso cruzado a plantaciones de otros clientes.
5. **Evolución independiente:** separar las capacidades del dominio en microservicios desplegables por bounded context, con propiedad explícita de sus datos e integraciones.
6. **Escalabilidad focalizada:** permitir que la ingesta y el procesamiento sensorial escalen sin obligar a replicar los servicios de suscripción, recomendaciones o gestión de campo.
7. **Experiencia inclusiva y consistente:** ofrecer interfaces en español latinoamericano e inglés, accesibles y coherentes entre el Landing Page, la Web Application y la Mobile Application.

#### Alcance del proceso ADD

El alcance comprende los productos digitales y componentes que participan en el ciclo de monitoreo: Landing Page, Web Application, Mobile Application, dispositivos IoT, Edge API, API Gateway, broker de eventos y siete microservicios asociados a los bounded contexts **IoT Device Management**, **Sensor Data Processing**, **Alert & Notification**, **Agronomic Recommendation**, **Crop Monitoring Dashboard**, **Field Technical Management** y **Subscription & User Management**. También considera sus bases de datos independientes y las integraciones con Stripe, Firebase Cloud Messaging, parámetros agronómicos del INIA, Open-Meteo y la red LoRaWAN.

No se busca definir en esta sección el diseño interno de clases de cada microservicio. Ese detalle corresponde al diseño táctico. El resultado esperado aquí es un conjunto trazable de drivers, decisiones y escenarios medibles que sirva de fundamento para los diagramas C4, el despliegue y la posterior validación de la arquitectura.

#### Papel de las tecnologías emergentes en la propuesta de solución

La propuesta de arquitectura de Smart Palm integra de forma deliberada un conjunto de tecnologías emergentes seleccionadas para responder a los desafíos estructurales de la palmicultura amazónica —conectividad intermitente, monitoreo continuo en campo, crecimiento multi-tenant SaaS y brecha técnica entre el especialista y el agricultor— sin comprometer la mantenibilidad ni la confiabilidad operativa:

1. **Internet of Things (IoT) y Edge Computing:** los nodos sensores desplegados en los sectores de cultivo capturan continuamente variables críticas (temperatura ambiental, humedad del suelo, luminosidad y pH) mediante dispositivos embebidos y conectividad LoRaWAN hacia un **Edge Gateway / Edge API**. Procesar validaciones iniciales, detectar umbrales locales y almacenar lecturas en búfer hasta por 72 horas cerca de la fuente garantiza continuidad operativa cuando se interrumpe el enlace con la nube y asegura sincronización idempotente al restablecerse la conexión.
2. **Arquitectura de Microservicios Orientada a Eventos (EDA) con Domain-Driven Design (DDD):** la plataforma descompone el dominio en siete microservicios independientes desarrollados en **.NET 10**, expuestos mediante un **API Gateway (YARP)** y respaldados por bases de datos **PostgreSQL** aisladas por bounded context. La comunicación asíncrona entre servicios se articula sobre **RabbitMQ** aplicando los patrones **Transactional Outbox e Inbox**, lo cual desacopla la ingesta de alta frecuencia de los procesos agronómicos, administrativos y de facturación, evita la pérdida o duplicación de mensajes y habilita la escalabilidad selectiva.
3. **Computación Cloud-Native y Clientes Reactivos Multiplataforma:** el despliegue contenerizado con **Docker** permite evolucionar y escalar cada microservicio de manera autónoma, integrando servicios administrados externos (Stripe, Firebase Cloud Messaging, Open-Meteo y referencias agronómicas del INIA). En la capa de presentación, la **Web Application** construida en **Angular** (arquitectura reactiva basada en señales) y la **Mobile Application** en **Flutter** ofrecen experiencias diferenciadas, accesibles y bilingües (español e inglés) según el rol operativo.
4. **Inteligencia Artificial Agéntica con supervisión humana (*Human-in-the-Loop*):** la plataforma incorpora capacidades de IA generativa y agéntica ancladas a datos reales de telemetría, visitas de campo y recomendaciones publicadas, con el propósito de acelerar el análisis técnico del agrónomo y mejorar la comprensión práctica del palmicultor bajo estrictas salvaguardas de verificabilidad y control humano.

#### Uso e implementación de Inteligencia Artificial Agéntica en Smart Palm

A diferencia de un asistente conversacional genérico desconectado del negocio, la **IA Agéntica** aplicada en Smart Palm se diseñó como un conjunto de flujos especializados, acotados al dominio y respaldados por datos determinísticos provenientes de los propios microservicios. La integración utiliza el modelo **MiniMax-M3.1-Flash** desde los microservicios `AgronomyService` (**Agronomic Recommendation**) y `FieldService` (**Field Technical Management**), expuestos a través del API Gateway y consumidos desde la Web Application mediante el módulo **Asistente IA** (`/asistente-ia`), el widget **Asistente IA Agronómico** en el Dashboard (`/dashboard`) y la vista de detalle de recomendaciones (`/recomendaciones/:id`).

Se implementaron y desplegaron tres capacidades agénticas concretas:

| Capacidad agéntica | Microservicio y endpoint | Rol autorizado | Flujo de trabajo y valor aportado |
| :--- | :--- | :--- | :--- |
| **1. Diagnóstico IA de Sensores por Sector** | `AgronomyService` — `POST /api/v1/sectors/{sectorId}/recommendations/diagnosis` | `Agronomist` | Normaliza y valida unidades físicas (`C`, `%`, `lux`, `pH`) y calcula estadísticas determinísticas (`min`, `max`, `average`, `latest` y variables faltantes) antes de invocar al LLM. Genera un diagnóstico técnico que puede prellenar el formulario `/recomendaciones/new` para revisión y publicación humana. |
| **2. Borrador IA de Informe de Visita con Corroboración de Humedad** | `FieldService` — `POST /api/v1/field/visits/{visitId}/report-draft` | `Agronomist` | Consolida las observaciones registradas en una visita completada, consulta de forma cruzada a `IngestionService` para corroborar la humedad del suelo antes y después de la visita (medianas, variación en puntos porcentuales y contraste contra umbrales configurados) y redacta un borrador estructurado con citas verificables (`Obs #id`), verificaciones pendientes, fuentes y limitaciones. |
| **3. Explicación IA de Recomendación Publicada** | `AgronomyService` — `POST /api/v1/recommendations/{recommendationId}/explanation` | `PalmGrower` | Traduce una recomendación agronómica ya publicada (y su informe técnico asociado, si existe) a un lenguaje claro y práctico para el agricultor (`qué se recomendó`, `por qué`, `qué puntos requieren aclaración` y `preguntas sugeridas para el agrónomo`), reduciendo la brecha técnica en campo. |

Para preservar la confiabilidad y seguridad del dominio, toda la implementación agéntica respeta cuatro salvaguardas arquitectónicas:

- **Salidas de solo lectura y sin persistencia automática:** las respuestas de la IA se entregan con política `Cache-Control: no-store` y no modifican el estado de las bases de datos de dominio.
- **Principio estricto *Human-in-the-Loop*:** la IA asiste en la síntesis y redacción, pero nunca publica recomendaciones de forma autónoma ni ejecuta acciones sobre dispositivos en campo; toda decisión oficial requiere revisión y confirmación explícita del agrónomo.
- **Fundamentación determinística y trazabilidad (*grounding*):** los cálculos estadísticos de sensores y las métricas de corroboración de humedad se computan en código determinístico antes de la inferencia, y los hallazgos incluyen citas trazables a observaciones y fuentes reales.
- **Seguridad *fail-closed* y transparencia:** los endpoints validan JWT, rol y afiliación efectiva a la plantación antes de invocar al modelo, y la interfaz identifica explícitamente todo contenido generado por IA junto con sus limitaciones.

#### Propuesta de integración de n8n para la automatización de procesos en Smart Palm

Como complemento estratégico a la arquitectura de microservicios —**planteado a nivel de diseño arquitectónico y sin formar parte de la implementación obligatoria actual**—, se identifica la incorporación de **n8n** como plataforma de automatización de flujos de trabajo (*workflow automation*) orientada a procesos operativos, notificaciones multicanal e integraciones externas.

##### Justificación arquitectónica

Introducir n8n en la arquitectura de Smart Palm responde a tres razones técnicas y de negocio:

1. **Desacoplamiento de la lógica operativa externa respecto al dominio core:** los microservicios DDD deben concentrar las invariantes de negocio (gestión de plantaciones, procesamiento de telemetría, evaluación de umbrales y ciclo de recomendaciones). Delegar a n8n las reglas cambiantes de enrutamiento de notificaciones, reintentos hacia servicios de terceros, escalamientos por SLA y sincronizaciones administrativas evita acoplar integraciones volátiles al código de los microservicios.
2. **Extensibilidad *low-code* sin redespliegues:** los requisitos de comunicación de los palmicultores y del equipo comercial de TempWise evolucionan con frecuencia (por ejemplo, incorporar canales como WhatsApp Business, Telegram, SMS, correo electrónico o conectores CRM/ERP). n8n permite diseñar, versionar y ajustar estos flujos visualmente sin recompilar ni redesplegar servicios .NET.
3. **Integración natural con la arquitectura orientada a eventos:** dado que Smart Palm ya publica eventos de dominio en **RabbitMQ** y expone contratos REST seguros a través del **API Gateway**, n8n puede operar como un consumidor desacoplado de eventos o dispararse mediante *webhooks* y horarios programados (*cron*), respetando el aislamiento de bases de datos y la autenticación del sistema.

##### Procesos de Smart Palm candidatos a automatizarse con n8n

| Proceso de Smart Palm | Disparador (*Trigger*) en n8n | Flujo automatizado propuesto | Beneficio operativo y arquitectónico |
| :--- | :--- | :--- | :--- |
| **1. Escalamiento multicanal de alertas críticas** | Evento de alerta crítica en RabbitMQ (`Alert & Notification`) | Envía aviso inmediato por WhatsApp/Telegram y correo al palmicultor y al agrónomo afiliado; espera un intervalo configurable (*Wait node*); consulta el estado de la alerta vía API Gateway y, si continúa sin reconocimiento (*unacknowledged*), escala la notificación a un coordinador técnico. | Reduce el tiempo de respuesta ante anomalías severas en campo sin sobrecargar el microservicio `AlertService` con lógica específica de cada proveedor de mensajería. |
| **2. Resúmenes agronómicos programados y recordatorios de visitas** | Disparador programado (*Cron* diario/semanal) | Consulta sectores con alertas recurrentes, recomendaciones pendientes y visitas técnicas próximas (`Field Technical Management`); agrupa la información por agrónomo y envía un resumen ejecutivo consolidado por correo o mensajería. | Facilita la priorización diaria de agrónomos que supervisan múltiples plantaciones simultáneamente. |
| **3. Difusión de recomendaciones y contexto climático previo a visitas** | Evento de recomendación publicada (`Agronomic Recommendation`) o *Cron* previo a visita | Notifica al palmicultor por su canal preferido cuando se publica una nueva recomendación con enlace directo a la explicación IA; adicionalmente, cruza visitas programadas con pronósticos de **Open-Meteo** para advertir lluvias intensas que puedan afectar inspecciones o aplicaciones en campo. | Aumenta la adopción efectiva de las recomendaciones y previene desplazamientos improductivos en condiciones climáticas adversas. |
| **4. Automatización del ciclo de suscripción y retención SaaS** | Webhook de Stripe / eventos de `Subscription & User Management` | Ejecuta recordatorios escalonados antes del vencimiento del plan, notifica cobros fallidos con enlace de actualización de pago y registra novedades comerciales en el CRM o panel operativo de TempWise. | Sostiene el modelo de negocio SaaS de TempWise reduciendo la deserción involuntaria sin añadir lógica comercial auxiliar a los microservicios técnicos. |

##### Límites y gobernanza de la integración con n8n

Para preservar la integridad de la arquitectura, n8n se concibe exclusivamente como una **capa de orquestación operativa y de integración externa**. En ningún caso reemplaza la evaluación de umbrales críticos en el Edge o en `AlertService`, ni altera directamente las bases de datos de los microservicios; toda interacción de lectura o actualización deberá realizarse exclusivamente mediante eventos de dominio en RabbitMQ o endpoints autenticados del API Gateway, manteniendo trazabilidad, control de acceso y autonomía entre bounded contexts.
