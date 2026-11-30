### 7.2.2. Sprint 2

#### 7.2.2.1. Sprint Planning 2

La planificación de TF1 se centró en el control de acceso, la telemetría IoT, la asistencia agronómica y la preparación del despliegue. La tabla presenta una reconstrucción orientativa del Sprint Planning. La hora, la modalidad y la asistencia son referenciales.

| Field | Value |
| --- | --- |
| Sprint # | Sprint 2 — Trabajo Final (TF1) |
| Sprint Planning Background | El trabajo de TF1 dio continuidad a la WebApp, al Gateway y a los microservicios integrados en Sprint 1. |
| Date | 2026-11-26 |
| Time | 11:00 a. m. |
| Location | Reunión virtual. |
| Prepared By | Víctor Manuel Rojas Reategui. |
| Attendees (to planning meeting) | Víctor Rojas, Camila Conde, Mauricio Muñoz, Jeremy Paucar y Kenyi Ramirez. |
| Sprint 1 Review Summary | Sprint 1 integró el Landing Page, la WebApp y el API Gateway con los microservicios. Sprint 2 dio continuidad a esa base con cambios de acceso, telemetría y servicios agronómicos. |
| Sprint 1 Retrospective Summary | La integración de los productos fue el principal avance. Como mejora para el siguiente sprint, se identificó la necesidad de revisar los permisos por rol y comprobar los flujos entre servicios antes del despliegue. |
| Sprint Goal & User Stories | Completar los cambios técnicos de acceso, gestión de dispositivos, umbrales y asistencia agronómica descritos en el Sprint Backlog. |
| Sprint 2 Goal | Integrar los cambios de los servicios y el Gateway en develop y documentar cada tarea con su evidencia versionada. |
| Sprint 2 Velocity | 18 SP estimados para planificación, sin compromiso. |
| Sum of Story Points | 18 SP en cuatro historias técnicas, contados una vez por historia. |

**Historias técnicas vinculadas al Sprint 2**

| Order | User Story Id | Title | Description | Story Points |
| --- | --- | --- | --- | --- |
| 1 | TS002 | Exponer un API RESTful para la gestión de alertas y umbrales | Como desarrollador, quiero exponer un API RESTful para la gestión de alertas y umbrales técnicos, para que el frontend web y la aplicación móvil puedan consultar alertas activas, su historial, y permitir al agrónomo personalizar los umbrales por zona. | 5 |
| 2 | TS003 | Exponer un API RESTful para observaciones, recomendaciones y reportes | Como desarrollador, quiero exponer un API RESTful para la gestión de observaciones técnicas, recomendaciones agronómicas y reportes, para soportar el registro y consulta de estos artefactos desde el frontend web y la aplicación móvil. | 5 |
| 3 | TS004 | Implementar autenticación y control de acceso seguro | Como desarrollador, quiero implementar un mecanismo de autenticación y control de acceso basado en roles, para proteger la información de usuarios, plantaciones, dispositivos y registros de monitoreo. | 5 |
| 4 | TS006 | Exponer un API RESTful para la gestión de dispositivos IoT | Como desarrollador, quiero exponer un API RESTful que permita registrar, consultar, actualizar y desasociar dispositivos IoT, para que los frontends puedan gestionar el inventario de dispositivos y su estado operativo. | 3 |

Los puntos corresponden a las historias técnicas del Product Backlog y se contabilizan una sola vez.

#### 7.2.2.2. Sprint Backlog 2

El Sprint Backlog reúne diez tareas técnicas implementadas y versionadas. El equipo confirmó el registro y la aceptación para su alcance de las historias TS002, TS003, TS004 y TS006. Las horas son estimaciones retrospectivas y el responsable de referencia se identifica por la autoría de los commits relacionados.

**Sprint Board:** https://trello.com/b/wxZuKrtR/smartpalm-sprint-2-tf1

![Tablero público de Sprint 2 con diez tareas en Done](../../assets/chapter7/sprint-2/backlog/trello-sprint-2.jpg)

| Sprint # | User Story Id | User Story Title | User Story Description | Work-Item / Task Id | Work-Item / Task Title | Work-Item / Task Description | Estimation (Hours) | Assigned To | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sprint 2 | TS006 | Exponer un API RESTful para la gestión de dispositivos IoT | Como desarrollador, quiero exponer un API RESTful que permita registrar, consultar, actualizar y desasociar dispositivos IoT, para que los frontends puedan gestionar el inventario de dispositivos y su estado operativo. | [TF1-01](https://trello.com/c/uedOMvgi) | Inventario IoT filtrado por propietario y afiliación | Inventario filtrado por propietario y afiliación. [72c07ce](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/commit/72c07ce60f2c997c3051ab0ae24ab42c587dcdf5) | 6 | Jeremy Paucar | Done |
| Sprint 2 | TS006 | Exponer un API RESTful para la gestión de dispositivos IoT | Como desarrollador, quiero exponer un API RESTful que permita registrar, consultar, actualizar y desasociar dispositivos IoT, para que los frontends puedan gestionar el inventario de dispositivos y su estado operativo. | [TF1-02](https://trello.com/c/LEPHw25C) | Conectividad del gateway derivada de ingestión | Estado del gateway basado en ingestión reciente. Aporta una señal agregada. [42be1aa](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/commit/42be1aad214cb1b7113bc7913365ed3eb1627f8e) · [9d7862b](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/9d7862b3d29efb16d9fda97713da78bf218dd620) | 8 | Jeremy Paucar | Done |
| Sprint 2 | TS002 | Exponer un API RESTful para la gestión de alertas y umbrales | Como desarrollador, quiero exponer un API RESTful para la gestión de alertas y umbrales técnicos, para que el frontend web y la aplicación móvil puedan consultar alertas activas, su historial, y permitir al agrónomo personalizar los umbrales por zona. | [TF1-03](https://trello.com/c/IDuEjBPg) | Umbrales gestionados por agrónomos afiliados | Lectura y modificación autorizadas de umbrales por dispositivo. US021 define criterios por plantación o zona. [3257bbb](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/3257bbb0e7ede33036c01dfdefda873d8f69d341) | 8 | Jeremy Paucar | Done |
| Sprint 2 | TS004 | Implementar autenticación y control de acceso seguro | Como desarrollador, quiero implementar un mecanismo de autenticación y control de acceso basado en roles, para proteger la información de usuarios, plantaciones, dispositivos y registros de monitoreo. | [TF1-04](https://trello.com/c/sJ9SvBKC) | Consultas de telemetría limitadas al ámbito autorizado | Consultas con alcance por dispositivo, gateway y sector. Sustentan el acceso a lecturas para tendencias e historial. [76f7969](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/76f79699cdb993aef982627cd1dbc2d777c012fb) | 8 | Jeremy Paucar | Done |
| Sprint 2 | TS002 | Exponer un API RESTful para la gestión de alertas y umbrales | Como desarrollador, quiero exponer un API RESTful para la gestión de alertas y umbrales técnicos, para que el frontend web y la aplicación móvil puedan consultar alertas activas, su historial, y permitir al agrónomo personalizar los umbrales por zona. | [TF1-05](https://trello.com/c/TSsOrEnh) | Compatibilidad de eventos Crop en Ingestion, Alert y Field | Compatibilidad con contratos y envoltorios de eventos de Crop. [762683a](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/762683ad917cdc1bc44bab3e31f312cee27941c3) · [fb12b5d](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/commit/fb12b5d41d2044b4d7cf6f5ead0a6d1a84fae1ba) · [6b35326](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/commit/6b3532613fe2a296e487d7a245f4f317abe53b6e) · [9873e69](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/9873e695110de7d66e8f10613863d5e4da437363) | 10 | Jeremy Paucar | Done |
| Sprint 2 | TS003 | Exponer un API RESTful para observaciones, recomendaciones y reportes | Como desarrollador, quiero exponer un API RESTful para la gestión de observaciones técnicas, recomendaciones agronómicas y reportes, para soportar el registro y consulta de estos artefactos desde el frontend web y la aplicación móvil. | [TF1-06](https://trello.com/c/eBbtb1Qp) | Normalización de lecturas para diagnóstico agronómico | Normalización de lecturas de entrada a partir de variable, unidad y período. [a847712](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/a8477120dd3acf7ab8f5211446e3a979abcd8417) | 4 | Jeremy Paucar | Done |
| Sprint 2 | TS004 | Implementar autenticación y control de acceso seguro | Como desarrollador, quiero implementar un mecanismo de autenticación y control de acceso basado en roles, para proteger la información de usuarios, plantaciones, dispositivos y registros de monitoreo. | [TF1-07](https://trello.com/c/MXcx1g1T) | Autorización de recomendaciones e informes | Control de autor y acceso a plantaciones en recomendaciones e informes de Agronomy. El flujo de registro tiene persistencia propia. [b4d3b0a](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/b4d3b0ace5eeb115f6f21fd936be6e566b4e6d19) · [RecommendationCommandService.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API/Application/Internal/CommandServices/RecommendationCommandService.cs) | 7 | Jeremy Paucar | Done |
| Sprint 2 | TS004 | Implementar autenticación y control de acceso seguro | Como desarrollador, quiero implementar un mecanismo de autenticación y control de acceso basado en roles, para proteger la información de usuarios, plantaciones, dispositivos y registros de monitoreo. | [TF1-11](https://trello.com/c/3cq1UBhQ) | Identidad y acceso en visitas e intervenciones | Identidad del actor y acceso a plantación en visitas e intervenciones. [3a1990c](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/3a1990c06688cd901c07c27a1b3eb29b0444b68c) · [1eb45d2](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/1eb45d2e51f0a0fa57dba822e1b41a5084239343) | 8 | Jeremy Paucar | Done |
| Sprint 2 | TS004 | Implementar autenticación y control de acceso seguro | Como desarrollador, quiero implementar un mecanismo de autenticación y control de acceso basado en roles, para proteger la información de usuarios, plantaciones, dispositivos y registros de monitoreo. | [TF1-12](https://trello.com/c/aLetxQXP) | Autenticación de conectividad en API Gateway | Autenticación exigida para la consulta de conectividad. [36d80cd](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/36d80cd1b60f751fc411500ef4ec1f8ad1646330) | 3 | Jeremy Paucar | Done |
| Sprint 2 | TS004 | Implementar autenticación y control de acceso seguro | Como desarrollador, quiero implementar un mecanismo de autenticación y control de acceso basado en roles, para proteger la información de usuarios, plantaciones, dispositivos y registros de monitoreo. | [TF1-15](https://trello.com/c/kQ8dn2dh) | Variables internas de servicios y configuración JWT del Gateway | Resolución de URL internas y uso de la variable JWT como alternativa de configuración. [923f518](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/923f5183f6dc220edef846c27c31b5515acdea2a) · [4344f06](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/4344f063a6c243d9a4fc603293ed10ef8e91407f) | 5 | Víctor Rojas | Done |

**Esfuerzo estimado del backlog:** 67 horas.

#### 7.2.2.3. Development Evidence for Sprint Review

Se revisaron los 14 repositorios de la organización, incluido el del informe. La tabla identifica la rama y revisión consultadas y muestra la actividad posterior al cierre de TB2, incluido el trabajo integrado mediante merges.

| Repositorio | Rama predeterminada | Rama examinada | SHA | Commits posteriores a TB2 | Criterio |
| --- | --- | --- | --- | --- | --- |
| edge-api | fix/update-authentication-flow | main | [c0f89c5213fb](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/edge-api/tree/c0f89c5213fb5d9d27b1ae75919b9467a7be62ce) | 0 | `main` contiene la rama predeterminada y los cambios posteriores de Edge. |
| edge-node | main | main | [b18084f3c5a0](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/edge-node/tree/b18084f3c5a09e7b18757dc9dddf105ccf1eb17c) | 0 | `main` es la referencia integrada. |
| SmartPalm-LandingPage | main | main | [2dda812c7b5d](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-LandingPage/tree/2dda812c7b5d88d37976cb4235cd14faa24eb024) | 0 | `main` es la referencia integrada. |
| SmartPalm-MobileApp | main | develop | [d7f207c07c74](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-MobileApp/tree/d7f207c07c74bd039c763e973a457cba4dea1a05) | 0 | `main` y `develop` coinciden. |
| smartpalm-report | main | main | [c41952c651a7](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/smartpalm-report/tree/c41952c651a7baa956f14337768c4475ec805a0d) | 0 | Rama local de partida: be9aea9. Revisión pública TB2. |
| SmartPalm-WebApp | main | develop | [8c0df0eb387a](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-WebApp/tree/8c0df0eb387ae606d82bb6682376b0ffec893de5) | 2 | `develop` contiene el incremento posterior a TB2. |
| SmartPalm.AgronomyService | main | develop | [9b77c7e0b3ca](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/tree/9b77c7e0b3cab84e763326d2697132c0f0fe828a) | 6 | `develop` contiene el incremento posterior a TB2. |
| SmartPalm.AlertService | main | develop | [f472650d3559](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/tree/f472650d35597d87ee9f8b008870a7308330cc44) | 5 | `develop` contiene el incremento posterior a TB2. |
| SmartPalm.ApiGateway | main | develop | [a732540845e6](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/tree/a732540845e60771e46397a1b861984f3d89938d) | 8 | `develop` contiene el incremento posterior a TB2. |
| SmartPalm.CropService | main | develop | [c0c8315e1233](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.CropService/tree/c0c8315e123390f727048f0a42a8b29155e3c2e7) | 3 | `develop` contiene el incremento posterior a TB2. |
| SmartPalm.DeviceService | main | develop | [ee4dd8819e04](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/tree/ee4dd8819e048c54d91090e93489c827a4c00a66) | 6 | `develop` contiene el incremento posterior a TB2. |
| SmartPalm.FieldService | main | develop | [e9d1d1605022](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/tree/e9d1d1605022fa8c3df45b260cc2d626ff397a8b) | 12 | `develop` contiene el incremento posterior a TB2. |
| SmartPalm.IdentityService | main | develop | [3e7fe663b9c9](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IdentityService/tree/3e7fe663b9c9fbb2e63cc7e4d24663895512a48a) | 2 | `develop` contiene el incremento posterior a TB2. |
| SmartPalm.IngestionService | main | develop | [7da8bb6da6aa](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/tree/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b) | 8 | `develop` contiene el incremento posterior a TB2. |

Las ramas auxiliares de producto consultadas están contenidas en `main`, `develop` o ambas. En WebApp y en los ocho proyectos .NET, `develop` contiene los commits posteriores al corte. Cada uno conserva en `main` un commit de merge que queda fuera de la ascendencia de `develop`. En el informe público, `feature/65-applications-prototyping` queda fuera de la ascendencia de ambas ramas principales.

##### Cambios en el incremento

Los archivos enlazan al código de la revisión examinada. Cada commit conserva su diff en GitHub.

| Producto | Commit | Fecha | Mensaje Git | Comportamiento comprobado en código | Archivos |
| --- | --- | --- | --- | --- | --- |
| DeviceService | [72c07ce](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/commit/72c07ce60f2c997c3051ab0ae24ab42c587dcdf5) | 27/11 | fix(device): restrict gateway inventory by affiliation | El propietario accede a su inventario. El agrónomo recibe dispositivos dentro de su afiliación activa. | [EdgeGatewaysController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/blob/ee4dd8819e048c54d91090e93489c827a4c00a66/SmartPalm.DeviceService.API/Interfaces/REST/Controllers/EdgeGatewaysController.cs) · [CropAffiliationClient.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/blob/ee4dd8819e048c54d91090e93489c827a4c00a66/SmartPalm.DeviceService.API/Infrastructure/Configuration/CropAffiliationClient.cs) |
| DeviceService | [42be1aa](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/commit/42be1aad214cb1b7113bc7913365ed3eb1627f8e) | 27/11 | fix(device): derive connectivity from ingestion events | El estado conectado se deriva de una ingestión reciente. El heartbeat actualiza un registro distinto. | [EdgeGateway.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/blob/ee4dd8819e048c54d91090e93489c827a4c00a66/SmartPalm.DeviceService.API/Domain/Model/Aggregates/EdgeGateway.cs) · [SensorReadingsIngestedConsumer.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/blob/ee4dd8819e048c54d91090e93489c827a4c00a66/SmartPalm.DeviceService.API/Infrastructure/Messaging/SensorReadingsIngestedConsumer.cs) |
| IngestionService | [3257bbb](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/3257bbb0e7ede33036c01dfdefda873d8f69d341) | 27/11 | feat(ingestion): allow affiliated agronomists to manage device thresholds | El agrónomo afiliado puede leer y modificar umbrales del dispositivo dentro de su ámbito. | [AgronomicThresholdController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/SmartPalm.IngestionService.API/Interfaces/REST/Controllers/AgronomicThresholdController.cs) · [IngestionCommandService.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/SmartPalm.IngestionService.API/Application/Internal/CommandServices/IngestionCommandService.cs) |
| IngestionService | [76f7969](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/76f79699cdb993aef982627cd1dbc2d777c012fb) | 27/11 | fix(ingestion): scope telemetry reads by affiliation | Las consultas de dispositivo, gateway y sector delimitan el acceso por rol, propietario y afiliación. | [IngestionQueryService.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/SmartPalm.IngestionService.API/Application/Internal/QueryServices/IngestionQueryService.cs) · [SectorDataController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/SmartPalm.IngestionService.API/Interfaces/REST/Controllers/SectorDataController.cs) |
| IngestionService | [762683a](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/762683ad917cdc1bc44bab3e31f312cee27941c3) | 27/11 | fix(ingestion): align sector integration event contracts with crop service | El contrato de eventos de asignación y retiro de sector se ajustó a los campos y tiempos emitidos por Crop. | [SectorAssignedIntegrationEvent.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/SmartPalm.IngestionService.API/Domain/Model/Events/SectorAssignedIntegrationEvent.cs) · [CropEventContractTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/SmartPalm.IngestionService.API.Tests/Domain/CropEventContractTests.cs) |
| IngestionService | [9d7862b](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/9d7862b3d29efb16d9fda97713da78bf218dd620) | 27/11 | fix(ingestion): identify gateway generation in events | El evento de ingestión incorpora la generación del gateway. | [SensorReadingsIngestedIntegrationEvent.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/SmartPalm.IngestionService.API/Domain/Model/Events/SensorReadingsIngestedIntegrationEvent.cs) · [IngestionCommandService.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/SmartPalm.IngestionService.API/Application/Internal/CommandServices/IngestionCommandService.cs) |
| AlertService | [fb12b5d](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/commit/fb12b5d41d2044b4d7cf6f5ead0a6d1a84fae1ba) | 27/11 | fix(alert): unwrap crop integration event envelopes in consumer | El consumidor de Alert obtiene el contenido de eventos Crop con envoltorio. | [IntegrationEventConsumer.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/blob/f472650d35597d87ee9f8b008870a7308330cc44/SmartPalm.AlertService.API/Infrastructure/Messaging/Consumers/IntegrationEventConsumer.cs) |
| AlertService | [6b35326](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/commit/6b3532613fe2a296e487d7a245f4f317abe53b6e) | 27/11 | fix(alert): tolerate sectors without assigned iot device mac | La proyección admite sectores sin MAC de dispositivo asignado. | [SectorProjection.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/blob/f472650d35597d87ee9f8b008870a7308330cc44/SmartPalm.AlertService.API/Domain/Model/Entities/SectorProjection.cs) |
| AgronomyService | [a847712](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/a8477120dd3acf7ab8f5211446e3a979abcd8417) | 27/11 | fix(agronomy): normalize diagnosis sensor readings | DiagnosisSummary normaliza variables y unidades, valida rangos y excluye lecturas fuera del período. | [DiagnosisSummary.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API/Domain/Services/DiagnosisSummary.cs) · [DiagnosisController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API/Interfaces/REST/Controllers/DiagnosisController.cs) |
| AgronomyService | [b4d3b0a](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/b4d3b0ace5eeb115f6f21fd936be6e566b4e6d19) | 27/11 | fix(agronomy): enforce caller and plantation access | Los controladores validan el autor y el acceso al sector antes de operaciones de recomendaciones e informes. | [RecommendationsController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API/Interfaces/REST/Controllers/RecommendationsController.cs) · [ReportsController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API/Interfaces/REST/Controllers/ReportsController.cs) · [AgronomyAuthorizationService.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API/Application/Internal/DomainServices/AgronomyAuthorizationService.cs) |
| AgronomyService | [2e63aa9](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/2e63aa9ce42bbbfc709ca3cbbb55ec56e4322744) | 28/11 | feat(agronomy): explain published recommendations to growers | El backend genera una explicación de una recomendación de sector publicada para su propietario. Devuelve la explicación en la respuesta, sin persistirla. | [RecommendationExplanationsController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API/Interfaces/REST/Controllers/RecommendationExplanationsController.cs) · [RecommendationExplanationService.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API/Application/Internal/QueryServices/RecommendationExplanationService.cs) |
| FieldService | [9873e69](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/9873e695110de7d66e8f10613863d5e4da437363) | 27/11 | fix(field): unwrap integration event envelopes in consumer | El consumidor de Field admite el contenido de eventos de integración con envoltorio. | [IntegrationEventConsumer.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API/Infrastructure/Messaging/Consumers/IntegrationEventConsumer.cs) |
| FieldService | [3a1990c](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/3a1990c06688cd901c07c27a1b3eb29b0444b68c) | 27/11 | fix(field): enforce actor and plantation access | El actor autenticado y la afiliación delimitan el acceso a visitas e intervenciones. | [FieldAuthorizationService.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API/Application/Internal/DomainServices/FieldAuthorizationService.cs) · [FieldVisitsController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API/Interfaces/REST/Controllers/FieldVisitsController.cs) · [InterventionsController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API/Interfaces/REST/Controllers/InterventionsController.cs) |
| FieldService | [f8144ef](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/f8144efc0c3607686e5d1f8796f0ea1d7d8a7ebd) | 28/11 | feat(field): generate read-only AI drafts for completed visits | El agrónomo asignado y afiliado obtiene un borrador a partir de observaciones de una visita completada. La operación devuelve un objeto JSON sin guardar ni publicar el borrador. | [ReportDraftController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API/Interfaces/REST/Controllers/ReportDraftController.cs) · [ReportDraftService.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API/Application/Internal/QueryServices/ReportDraftService.cs) |
| FieldService | [e9d1d16](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/e9d1d1605022fa8c3df45b260cc2d626ff397a8b) | 28/11 | feat(field): clarify soil moisture explanations in visit drafts | El borrador distingue la dirección del cambio de humedad del nivel respecto del umbral. El contraste requiere muestras suficientes del mismo sensor. | [ReportSoilMoisture.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API/Application/Internal/QueryServices/ReportSoilMoisture.cs) · [IngestionSoilMoistureReader.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API/Infrastructure/ExternalServices/IngestionSoilMoistureReader.cs) |
| ApiGateway | [36d80cd](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/36d80cd1b60f751fc411500ef4ec1f8ad1646330) | 27/11 | fix(gateway): require authentication for connectivity | La ruta de conectividad exige autenticación. | [appsettings.json](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/blob/a732540845e60771e46397a1b861984f3d89938d/src/SmartPalm.ApiGateway/appsettings.json) · [ConnectivityAuthorizationTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/blob/a732540845e60771e46397a1b861984f3d89938d/tests/SmartPalm.ApiGateway.Tests/ConnectivityAuthorizationTests.cs) |
| ApiGateway | [76c7e92](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/76c7e9234604e8b85a8b5fafd15fd164f57334ee) | 28/11 | feat(gateway): route visit report drafts with an isolated timeout | El borrador de visita usa un clúster con un timeout de actividad independiente de 60 segundos. | [appsettings.json](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/blob/a732540845e60771e46397a1b861984f3d89938d/src/SmartPalm.ApiGateway/appsettings.json) · [GatewayConfigurationTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/blob/a732540845e60771e46397a1b861984f3d89938d/tests/SmartPalm.ApiGateway.Tests/GatewayConfigurationTests.cs) |
| SmartPalm-WebApp | [c2f1f5f](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-WebApp/commit/c2f1f5f0bf44e942ad7cadf5e3296f27f1944065) | 27/11 | build(webapp): inject production apiUrl from API_URL env var and fix admin subscription lookup | El build admite API_URL y la consulta administrativa usa el identificador del usuario seleccionado. | [write-env.mjs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-WebApp/blob/8c0df0eb387ae606d82bb6682376b0ffec893de5/scripts/write-env.mjs) · [admin-api.service.ts](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-WebApp/blob/8c0df0eb387ae606d82bb6682376b0ffec893de5/src/app/platform-admin/infrastructure/admin-api.service.ts) |

##### Capacidades anteriores al corte

 El alcance en los siguientes productos se constató por lectura de código. La columna de actividad permite identificar los productos sin cambios del período.

| Producto | Capacidad versionada | Archivos |
| --- | --- | --- |
| MobileApp | El panel toma hasta dos plantaciones y tres alertas del estado de sus proveedores; la lista de plantaciones abre el detalle con sectores y da acceso a lecturas cuando el sector tiene un dispositivo. | [DashboardContent.dart](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-MobileApp/blob/d7f207c07c74bd039c763e973a457cba4dea1a05/lib/feature/dashboard/presentation/pages/DashboardContent.dart) · [PlantationListPage.dart](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-MobileApp/blob/d7f207c07c74bd039c763e973a457cba4dea1a05/lib/feature/plantation/presentation/pages/PlantationListPage.dart) · [PlantationDetailPage.dart](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-MobileApp/blob/d7f207c07c74bd039c763e973a457cba4dea1a05/lib/feature/plantation/presentation/pages/PlantationDetailPage.dart) · [DeviceReadingsPage.dart](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-MobileApp/blob/d7f207c07c74bd039c763e973a457cba4dea1a05/lib/feature/gateway/presentation/pages/DeviceReadingsPage.dart) |
| MobileApp | La pantalla de alertas solicita la carga a su proveedor y el adaptador HTTP consulta GET /api/v1/alerts. | [AlertsPage.dart](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-MobileApp/blob/d7f207c07c74bd039c763e973a457cba4dea1a05/lib/alert/presentation/pages/AlertsPage.dart) · [AlertHttpDataSourceImpl.dart](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-MobileApp/blob/d7f207c07c74bd039c763e973a457cba4dea1a05/lib/alert/data/datasource/AlertHttpDataSourceImpl.dart) |
| MobileApp | Reportes muestra el mensaje fijo «No hay datos registrados aún». El adaptador que llama a /reports existe en el árbol, pero ReportsPage no inicia la carga ni usa su proveedor. | [ReportsPage.dart](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-MobileApp/blob/d7f207c07c74bd039c763e973a457cba4dea1a05/lib/report/presentation/pages/ReportsPage.dart) · [ReportHttpDataSourceImpl.dart](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-MobileApp/blob/d7f207c07c74bd039c763e973a457cba4dea1a05/lib/report/data/datasource/ReportHttpDataSourceImpl.dart) |
| LandingPage | El HTML separa la entrada para agricultores y la navegación a la página de agrónomos. El enlace «Descargar App» de la cabecera utiliza #. | [index.html](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-LandingPage/blob/2dda812c7b5d88d37976cb4235cd14faa24eb024/index.html) |
| edge-api | El código incluye sincronización con la API cloud y normalización temporal; main integra los cambios respecto de la rama predeterminada. | [services.py](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/edge-api/blob/c0f89c5213fb5d9d27b1ae75919b9467a7be62ce/telemetry/application/services.py) · [cloud_client.py](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/edge-api/blob/c0f89c5213fb5d9d27b1ae75919b9467a7be62ce/telemetry/infrastructure/cloud_client.py) · [time.py](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/edge-api/blob/c0f89c5213fb5d9d27b1ae75919b9467a7be62ce/telemetry/domain/time.py) |
| edge-node | El firmware recibe registros de sensores, los mantiene en un buffer y envía lotes HTTP a Edge API. | [TelemetryServer.cpp](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/edge-node/blob/b18084f3c5a09e7b18757dc9dddf105ccf1eb17c/TelemetryServer.cpp) · [ReadingBuffer.cpp](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/edge-node/blob/b18084f3c5a09e7b18757dc9dddf105ccf1eb17c/ReadingBuffer.cpp) · [EdgeApiClient.cpp](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/edge-node/blob/b18084f3c5a09e7b18757dc9dddf105ccf1eb17c/EdgeApiClient.cpp) |
| CropService | El controlador de sectores expone asignación, consulta y retiro. El incremento examinado de Crop corresponde a configuración de despliegue. | [PlantationSectorsController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.CropService/blob/c0c8315e123390f727048f0a42a8b29155e3c2e7/SmartPalm.CropService.API/Interfaces/REST/Controllers/PlantationSectorsController.cs) · [Dockerfile](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.CropService/blob/c0c8315e123390f727048f0a42a8b29155e3c2e7/Dockerfile) |
| IdentityService | El listado público de planes y la consulta administrativa de suscripción están en controladores distintos. El incremento examinado de Identity corresponde a activos Docker e inicialización. | [SubscriptionsController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IdentityService/blob/3e7fe663b9c9fbb2e63cc7e4d24663895512a48a/SmartPalm.IdentityService.API/Interfaces/REST/Controllers/SubscriptionsController.cs) · [AdminSubscriptionsController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IdentityService/blob/3e7fe663b9c9fbb2e63cc7e4d24663895512a48a/SmartPalm.IdentityService.API/Interfaces/REST/Controllers/AdminSubscriptionsController.cs) · [IdentityDatabaseInitializer.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IdentityService/blob/3e7fe663b9c9fbb2e63cc7e4d24663895512a48a/SmartPalm.IdentityService.API/Infrastructure/Persistence/EFC/Configuration/IdentityDatabaseInitializer.cs) |

**Alcance de las historias.** En US016, el flujo de diagnóstico resume lecturas y devuelve análisis. La persistencia de recomendaciones corresponde a `HandleAsync(CreateRecommendationCommand)`, que agrega la entidad y guarda los cambios. La validación de US016 incluye también su presentación al productor. En US017, el borrador de Field se devuelve en JSON y el controlador de informes técnicos de Agronomy opera sobre sus propios registros. El criterio de US017 especifica un documento descargable. En US027, la explicación backend opera sobre una recomendación publicada y exige acceso del productor propietario. La app móvil incluye plantaciones, sectores y alertas. [Flujo de registro](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API/Application/Internal/CommandServices/RecommendationCommandService.cs).

##### Commits por repositorio

«—» indica que el commit no contiene un cuerpo adicional.

##### SmartPalm-WebApp

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm-WebApp | `develop` | [8c0df0e](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-WebApp/commit/8c0df0eb387ae606d82bb6682376b0ffec893de5) | Merge branch 'fix/webapp-cloud-deployment' into develop | — | 2026-11-27 |
| SmartPalm-WebApp | `develop` | [c2f1f5f](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-WebApp/commit/c2f1f5f0bf44e942ad7cadf5e3296f27f1944065) | build(webapp): inject production apiUrl from API_URL env var and fix admin subscription lookup | — | 2026-11-27 |

##### SmartPalm.AgronomyService

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.AgronomyService | `develop` | [9b77c7e](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/9b77c7e0b3cab84e763326d2697132c0f0fe828a) | Merge remote-tracking branch 'SmartPalm.AgronomyService/develop' into develop | — | 2026-11-28 |
| SmartPalm.AgronomyService | `develop` | [2e63aa9](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/2e63aa9ce42bbbfc709ca3cbbb55ec56e4322744) | feat(agronomy): explain published recommendations to growers | — | 2026-11-28 |
| SmartPalm.AgronomyService | `develop` | [b4d3b0a](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/b4d3b0ace5eeb115f6f21fd936be6e566b4e6d19) | fix(agronomy): enforce caller and plantation access | — | 2026-11-27 |
| SmartPalm.AgronomyService | `develop` | [a847712](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/a8477120dd3acf7ab8f5211446e3a979abcd8417) | fix(agronomy): normalize diagnosis sensor readings | — | 2026-11-27 |
| SmartPalm.AgronomyService | `develop` | [d1f6e82](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/d1f6e82301331036be956d225c6d73de3dd0fdb8) | Merge branch 'prepare-deployment' into develop | — | 2026-11-25 |
| SmartPalm.AgronomyService | `develop` | [dd95bfd](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/dd95bfd734dd2e3a22872f4013916d1cd39cb507) | chore(deploy): prepare configuration and docker assets for coolify deployment | — | 2026-11-22 |

##### SmartPalm.AlertService

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.AlertService | `develop` | [f472650](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/commit/f472650d35597d87ee9f8b008870a7308330cc44) | Merge remote-tracking branch 'SmartPalm.AlertService/develop' into develop | — | 2026-11-28 |
| SmartPalm.AlertService | `develop` | [6b35326](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/commit/6b3532613fe2a296e487d7a245f4f317abe53b6e) | fix(alert): tolerate sectors without assigned iot device mac | — | 2026-11-27 |
| SmartPalm.AlertService | `develop` | [fb12b5d](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/commit/fb12b5d41d2044b4d7cf6f5ead0a6d1a84fae1ba) | fix(alert): unwrap crop integration event envelopes in consumer | — | 2026-11-27 |
| SmartPalm.AlertService | `develop` | [1c725f0](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/commit/1c725f051b47a2e9b9d56b42ac930dc75cceebd6) | Merge branch 'prepare-deployment' into develop | — | 2026-11-25 |
| SmartPalm.AlertService | `develop` | [e305abd](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/commit/e305abd69c5429802786f0c78df81174127ad238) | chore(deploy): prepare configuration and docker assets for coolify deployment | — | 2026-11-22 |

##### SmartPalm.ApiGateway

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.ApiGateway | `develop` | [a732540](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/a732540845e60771e46397a1b861984f3d89938d) | Merge branch 'develop' of https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway into develop | — | 2026-11-28 |
| SmartPalm.ApiGateway | `develop` | [76c7e92](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/76c7e9234604e8b85a8b5fafd15fd164f57334ee) | feat(gateway): route visit report drafts with an isolated timeout | — | 2026-11-28 |
| SmartPalm.ApiGateway | `develop` | [36d80cd](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/36d80cd1b60f751fc411500ef4ec1f8ad1646330) | fix(gateway): require authentication for connectivity | — | 2026-11-27 |
| SmartPalm.ApiGateway | `develop` | [5342643](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/5342643ba7089644bed16b96e25670810d61bf51) | fix(gateway): allow more time for agronomy diagnosis | — | 2026-11-27 |
| SmartPalm.ApiGateway | `develop` | [b5491e1](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/b5491e1908bb9f68f4e84a0d037cd4b56445143c) | Merge branch 'prepare-deployment' into develop | — | 2026-11-25 |
| SmartPalm.ApiGateway | `develop` | [4344f06](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/4344f063a6c243d9a4fc603293ed10ef8e91407f) | fix(gateway): fallback to JWT_KEY when Jwt:Key is empty in appsettings | — | 2026-11-22 |
| SmartPalm.ApiGateway | `develop` | [923f518](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/923f5183f6dc220edef846c27c31b5515acdea2a) | feat(gateway): map clean service url environment variables for coolify | — | 2026-11-22 |
| SmartPalm.ApiGateway | `develop` | [35b09c6](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/35b09c6d44cabecfb98fe6dd45be391188e34308) | chore(deploy): prepare configuration and docker assets for coolify deployment | — | 2026-11-22 |

##### SmartPalm.CropService

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.CropService | `develop` | [c0c8315](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.CropService/commit/c0c8315e123390f727048f0a42a8b29155e3c2e7) | Merge branch 'prepare-deployment' into develop | — | 2026-11-25 |
| SmartPalm.CropService | `develop` | [9e92f17](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.CropService/commit/9e92f17423fbbf392954d9dfe3bd3fe12b0d4d52) | fix(docker): install curl for coolify healthcheck | — | 2026-11-22 |
| SmartPalm.CropService | `develop` | [cf8986d](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.CropService/commit/cf8986d2e3da94056bc87dc6a6aaf4abb816ef7c) | chore(deploy): prepare configuration and docker assets for coolify deployment | — | 2026-11-22 |

##### SmartPalm.DeviceService

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.DeviceService | `develop` | [ee4dd88](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/commit/ee4dd8819e048c54d91090e93489c827a4c00a66) | Merge remote-tracking branch 'SmartPalm.DeviceService/develop' into develop | — | 2026-11-28 |
| SmartPalm.DeviceService | `develop` | [42be1aa](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/commit/42be1aad214cb1b7113bc7913365ed3eb1627f8e) | fix(device): derive connectivity from ingestion events | — | 2026-11-27 |
| SmartPalm.DeviceService | `develop` | [72c07ce](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/commit/72c07ce60f2c997c3051ab0ae24ab42c587dcdf5) | fix(device): restrict gateway inventory by affiliation | — | 2026-11-27 |
| SmartPalm.DeviceService | `develop` | [f529a6d](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/commit/f529a6d96c7a29794c0ab31997c63bf9069488af) | Merge branch 'prepare-deployment' into develop | — | 2026-11-25 |
| SmartPalm.DeviceService | `develop` | [6f26b30](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/commit/6f26b3019ca2640e4e38a90016a89e2e54ad2f30) | fix(docker): install curl for coolify healthcheck | — | 2026-11-22 |
| SmartPalm.DeviceService | `develop` | [6dcc934](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/commit/6dcc934f8c08192be6a7b72afb3af33d656f20ec) | chore(deploy): prepare configuration and docker assets for coolify deployment | — | 2026-11-22 |

##### SmartPalm.FieldService

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.FieldService | `develop` | [e9d1d16](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/e9d1d1605022fa8c3df45b260cc2d626ff397a8b) | feat(field): clarify soil moisture explanations in visit drafts | — | 2026-11-28 |
| SmartPalm.FieldService | `develop` | [e3ebed3](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/e3ebed3e52c15bf373fc516536f03afeae9d963a) | feat(field): distinguish configured moisture level from direction | — | 2026-11-28 |
| SmartPalm.FieldService | `develop` | [6d89416](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/6d894161c942a5fa28d80a56f2c913d38fcf8212) | feat(field): read authorized current soil moisture thresholds | — | 2026-11-28 |
| SmartPalm.FieldService | `develop` | [0af73bf](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/0af73bfba2643604795267eb53e9e4aae5fc5ec9) | feat(field): corroborate irrigation notes with measured soil moisture | — | 2026-11-28 |
| SmartPalm.FieldService | `develop` | [ad44243](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/ad442438aa8314416deb4cfc6969bd57d2c41c51) | feat(field): read caller-scoped soil moisture from ingestion | — | 2026-11-28 |
| SmartPalm.FieldService | `develop` | [f8144ef](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/f8144efc0c3607686e5d1f8796f0ea1d7d8a7ebd) | feat(field): generate read-only AI drafts for completed visits | — | 2026-11-28 |
| SmartPalm.FieldService | `develop` | [3a1990c](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/3a1990c06688cd901c07c27a1b3eb29b0444b68c) | fix(field): enforce actor and plantation access | — | 2026-11-27 |
| SmartPalm.FieldService | `develop` | [1eb45d2](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/1eb45d2e51f0a0fa57dba822e1b41a5084239343) | fix(field): enforce jwt subject on intervention endpoints | — | 2026-11-27 |
| SmartPalm.FieldService | `develop` | [a3c6ef6](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/a3c6ef61666893c3caa0b50ec50bd059916b12a1) | fix(field): exempt agronomists from subscription requirement | — | 2026-11-27 |
| SmartPalm.FieldService | `develop` | [9873e69](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/9873e695110de7d66e8f10613863d5e4da437363) | fix(field): unwrap integration event envelopes in consumer | — | 2026-11-27 |
| SmartPalm.FieldService | `develop` | [0d2a19d](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/0d2a19d154c4c49dca8461e3afddc37df6a6ac81) | Merge branch 'prepare-deployment' into develop | — | 2026-11-25 |
| SmartPalm.FieldService | `develop` | [96ac587](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/96ac587008309f0b15a4b61b87e87a06b936985d) | chore(deploy): prepare configuration and docker assets for coolify deployment | — | 2026-11-22 |

##### SmartPalm.IdentityService

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.IdentityService | `develop` | [3e7fe66](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IdentityService/commit/3e7fe663b9c9fbb2e63cc7e4d24663895512a48a) | Merge branch 'prepare-deployment' into develop | — | 2026-11-25 |
| SmartPalm.IdentityService | `develop` | [e46c10f](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IdentityService/commit/e46c10f53f913fd3f71200006ed48504f6a1497b) | chore(deploy): prepare configuration and docker assets for coolify deployment | — | 2026-11-22 |

##### SmartPalm.IngestionService

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.IngestionService | `develop` | [7da8bb6](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b) | Merge remote-tracking branch 'SmartPalm.IngestionService/develop' into develop | — | 2026-11-28 |
| SmartPalm.IngestionService | `develop` | [9d7862b](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/9d7862b3d29efb16d9fda97713da78bf218dd620) | fix(ingestion): identify gateway generation in events | — | 2026-11-27 |
| SmartPalm.IngestionService | `develop` | [76f7969](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/76f79699cdb993aef982627cd1dbc2d777c012fb) | fix(ingestion): scope telemetry reads by affiliation | — | 2026-11-27 |
| SmartPalm.IngestionService | `develop` | [3257bbb](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/3257bbb0e7ede33036c01dfdefda873d8f69d341) | feat(ingestion): allow affiliated agronomists to manage device thresholds | — | 2026-11-27 |
| SmartPalm.IngestionService | `develop` | [762683a](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/762683ad917cdc1bc44bab3e31f312cee27941c3) | fix(ingestion): align sector integration event contracts with crop service | — | 2026-11-27 |
| SmartPalm.IngestionService | `develop` | [ead0b33](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/ead0b3342665624018c0135b9db52906d274f3bc) | Merge branch 'prepare-deployment' into develop | — | 2026-11-25 |
| SmartPalm.IngestionService | `develop` | [6e43d3b](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/6e43d3bcd522af1206f7a6015717b5199253f05d) | fix(docker): install curl for coolify healthcheck | — | 2026-11-22 |
| SmartPalm.IngestionService | `develop` | [fc664d6](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/fc664d68a61a9ffe2a469f889dd80597231497fb) | chore(deploy): prepare configuration and docker assets for coolify deployment | — | 2026-11-22 |

#### 7.2.2.4. Testing Suite Evidence for Sprint Review

**Repositorio de proyectos de pruebas del Gateway:** https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/tree/a732540845e60771e46397a1b861984f3d89938d/tests

El código incluye pruebas automatizadas de dominio, controladores, autorización, contratos e integración. Cada enlace remite al archivo de pruebas en el SHA de la rama examinada.

| Producto y archivo | Rama | Clase o componente | Comportamiento comprobado en el código de prueba | Relación |
| --- | --- | --- | --- | --- |
| SmartPalm.IdentityService / [IdentityApiContainerTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IdentityService/blob/3e7fe663b9c9fbb2e63cc7e4d24663895512a48a/SmartPalm.IdentityService.API.Tests/Integration/IdentityApiContainerTests.cs) | develop | Identity API y outbox | Creación y persistencia de usuario y mensaje de outbox. | TS007, registro de usuario |
| SmartPalm.CropService / [CropApiContainerTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.CropService/blob/c0c8315e123390f727048f0a42a8b29155e3c2e7/SmartPalm.CropService.API.Tests/Integration/CropApiContainerTests.cs) | develop | Crop API y proyección de conciliación | Persistencia de plantación y outbox. La consulta de conciliación incluye sectores y afiliaciones activas. | US028 y bases de afiliación |
| SmartPalm.DeviceService / [ConnectivityIngestionTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/blob/ee4dd8819e048c54d91090e93489c827a4c00a66/SmartPalm.DeviceService.API.Tests/ConnectivityIngestionTests.cs) | develop | EdgeGateway y EdgeGatewaysController | Registro y heartbeat sin ingestión. La ruta no admite acceso anónimo. | US035 / TS004, alcance gateway |
| SmartPalm.DeviceService / [EdgeGatewaysReadTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/blob/ee4dd8819e048c54d91090e93489c827a4c00a66/SmartPalm.DeviceService.API.Tests/EdgeGatewaysReadTests.cs) | develop | EdgeGatewaysController y cliente de afiliación | Propietario, agrónomo afiliado, filtrado por dispositivo y denegación tras desvinculación o indisponibilidad. | US036 / TS004 |
| SmartPalm.DeviceService / [DeviceApiContainerTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/blob/ee4dd8819e048c54d91090e93489c827a4c00a66/SmartPalm.DeviceService.API.Tests/Integration/DeviceApiContainerTests.cs) | develop | Device API, PostgreSQL y RabbitMQ | Registro de gateway y sensor, propietarios incompatibles, registro duplicado y outbox. | US033 / TS004 |
| SmartPalm.IngestionService / [TelemetryAuthorizationTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/SmartPalm.IngestionService.API.Tests/Application/TelemetryAuthorizationTests.cs) | develop | IngestionQueryService y controladores | Acceso por rol, plan activo del productor y rechazo de agrónomos sin afiliación. | TS004 y acceso a lecturas |
| SmartPalm.IngestionService / [CropEventContractTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/SmartPalm.IngestionService.API.Tests/Domain/CropEventContractTests.cs) | develop | Eventos de asignación y retiro de sector | Deserialización de campos de Crop y de su marca temporal. | Contrato entre servicios |
| SmartPalm.IngestionService / [IngestionApiContainerTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/SmartPalm.IngestionService.API.Tests/Integration/IngestionApiContainerTests.cs) | develop | Ingestion API y proyecciones | Acceso de agrónomos afiliados a umbrales y conservación de límites por rol. | US021 / TS004, ámbito por dispositivo |
| SmartPalm.AlertService / [AlertApiContainerTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/blob/f472650d35597d87ee9f8b008870a7308330cc44/SmartPalm.AlertService.API.Tests/Integration/AlertApiContainerTests.cs) | develop | Alert API y consumidor de eventos | Proyección de eventos Crop con envoltorio y manejo de umbral repetido para producir una alerta. | Soporte de US011 / US025 |
| SmartPalm.AgronomyService / [DiagnosisSummaryTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API.Tests/Domain/DiagnosisSummaryTests.cs) | develop | DiagnosisSummary | Normalización, unidades, ventana temporal, pH y rechazo de valores fuera del rango permitido. | Entrada del diagnóstico |
| SmartPalm.AgronomyService / [AgronomyAuthorizationControllerTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API.Tests/Domain/AgronomyAuthorizationControllerTests.cs) | develop | RecommendationsController y ReportsController | Rechazo de autor suplantado y validación de acceso antes del comando. | US016 / TS004, acceso backend |
| SmartPalm.AgronomyService / [AgronomyApiContainerTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API.Tests/Integration/AgronomyApiContainerTests.cs) | develop | Diagnóstico, recomendaciones y explicación | Incluye aprobación/publicación tras eventos de proyección y explicación para el propietario sin escrituras. | US016 / US027, soporte backend |
| SmartPalm.FieldService / [FieldAuthorizationServiceTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API.Tests/Domain/FieldAuthorizationServiceTests.cs) | develop | FieldAuthorizationService | Política de afiliación y suscripción en la autorización de visitas. | TS004 |
| SmartPalm.FieldService / [ReportDraftTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API.Tests/Domain/ReportDraftTests.cs) | develop | ReportDraftController | Rechazo de roles ajenos antes del acceso a los datos. | TS004, borrador de visita |
| SmartPalm.FieldService / [FieldApiContainerTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API.Tests/Integration/FieldApiContainerTests.cs) | develop | Field API y borradores | Visita autorizada, rechazo de otros roles y generación sin escrituras. | US017, soporte parcial |
| SmartPalm.FieldService / [IngestionSoilMoistureReaderTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API.Tests/Domain/IngestionSoilMoistureReaderTests.cs) | develop | IngestionSoilMoistureReader | Ámbito, período, instrumento, error y lectura del umbral con la misma identidad del solicitante. | Integración Field–Ingestion |
| SmartPalm.ApiGateway / [ConnectivityAuthorizationTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/blob/a732540845e60771e46397a1b861984f3d89938d/tests/SmartPalm.ApiGateway.Tests/ConnectivityAuthorizationTests.cs) | develop | Rutas del Gateway | Exigencia de autenticación para conectividad. | TS004 / US035, alcance gateway |
| SmartPalm.ApiGateway / [OpenApiDocumentAggregatorTests.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/blob/a732540845e60771e46397a1b861984f3d89938d/tests/SmartPalm.ApiGateway.Tests/OpenApiDocumentAggregatorTests.cs) | develop | Agregador OpenAPI | Agregación de siete documentos y detección de colisiones de rutas, schemas e identificadores. | Contrato Gateway |
| SmartPalm-WebApp / [admin-api.service.spec.ts](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-WebApp/blob/8c0df0eb387ae606d82bb6682376b0ffec893de5/src/app/platform-admin/infrastructure/admin-api.service.spec.ts) | develop | AdminApiService | Consulta la suscripción del usuario objetivo y contempla registro de dispositivos y seguimiento de borrado administrativo. | Administración web |
| SmartPalm-MobileApp / [widget_test.dart](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-MobileApp/blob/d7f207c07c74bd039c763e973a457cba4dea1a05/test/widget_test.dart) | develop | Widget de contador Flutter | Caso de incremento del contador incluido en la plantilla. | Prueba de plantilla, sin escenario SmartPalm |
| edge-api / [test_ownership.py](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/edge-api/blob/c0f89c5213fb5d9d27b1ae75919b9467a7be62ce/tests/test_ownership.py) | main | Persistencia y exportación local | Migración aditiva, asignación de propietario y exportación acotada a su identidad. | TS004 / TS013, tramo Edge |
| edge-api / [test_timezone.py](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/edge-api/blob/c0f89c5213fb5d9d27b1ae75919b9467a7be62ce/tests/test_timezone.py) | main | Normalización temporal Edge | Conversión a UTC y uso del instante de recepción para una marca temporal inválida. | TS013, tratamiento de lecturas |

Las suites de integración revisadas usan infraestructura de prueba. Por ejemplo, Device inicializa PostgreSQL y RabbitMQ con Testcontainers. Los nombres y aserciones de la tabla describen los casos implementados. [Pruebas de Device](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/tree/ee4dd8819e048c54d91090e93489c827a4c00a66/SmartPalm.DeviceService.API.Tests/Integration).

##### Commits relacionados con pruebas

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm-WebApp | `develop` | [c2f1f5f](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-WebApp/commit/c2f1f5f0bf44e942ad7cadf5e3296f27f1944065) | build(webapp): inject production apiUrl from API_URL env var and fix admin subscription lookup | — | 2026-11-27 |

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.AgronomyService | `develop` | [2e63aa9](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/2e63aa9ce42bbbfc709ca3cbbb55ec56e4322744) | feat(agronomy): explain published recommendations to growers | — | 2026-11-28 |
| SmartPalm.AgronomyService | `develop` | [b4d3b0a](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/b4d3b0ace5eeb115f6f21fd936be6e566b4e6d19) | fix(agronomy): enforce caller and plantation access | — | 2026-11-27 |
| SmartPalm.AgronomyService | `develop` | [a847712](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/a8477120dd3acf7ab8f5211446e3a979abcd8417) | fix(agronomy): normalize diagnosis sensor readings | — | 2026-11-27 |
| SmartPalm.AgronomyService | `develop` | [dd95bfd](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/dd95bfd734dd2e3a22872f4013916d1cd39cb507) | chore(deploy): prepare configuration and docker assets for coolify deployment | — | 2026-11-22 |

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.AlertService | `develop` | [6b35326](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/commit/6b3532613fe2a296e487d7a245f4f317abe53b6e) | fix(alert): tolerate sectors without assigned iot device mac | — | 2026-11-27 |
| SmartPalm.AlertService | `develop` | [fb12b5d](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/commit/fb12b5d41d2044b4d7cf6f5ead0a6d1a84fae1ba) | fix(alert): unwrap crop integration event envelopes in consumer | — | 2026-11-27 |

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.ApiGateway | `develop` | [76c7e92](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/76c7e9234604e8b85a8b5fafd15fd164f57334ee) | feat(gateway): route visit report drafts with an isolated timeout | — | 2026-11-28 |
| SmartPalm.ApiGateway | `develop` | [36d80cd](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/36d80cd1b60f751fc411500ef4ec1f8ad1646330) | fix(gateway): require authentication for connectivity | — | 2026-11-27 |
| SmartPalm.ApiGateway | `develop` | [5342643](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/5342643ba7089644bed16b96e25670810d61bf51) | fix(gateway): allow more time for agronomy diagnosis | — | 2026-11-27 |
| SmartPalm.ApiGateway | `develop` | [4344f06](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/4344f063a6c243d9a4fc603293ed10ef8e91407f) | fix(gateway): fallback to JWT_KEY when Jwt:Key is empty in appsettings | — | 2026-11-22 |
| SmartPalm.ApiGateway | `develop` | [35b09c6](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/35b09c6d44cabecfb98fe6dd45be391188e34308) | chore(deploy): prepare configuration and docker assets for coolify deployment | — | 2026-11-22 |

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.DeviceService | `develop` | [42be1aa](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/commit/42be1aad214cb1b7113bc7913365ed3eb1627f8e) | fix(device): derive connectivity from ingestion events | — | 2026-11-27 |
| SmartPalm.DeviceService | `develop` | [72c07ce](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/commit/72c07ce60f2c997c3051ab0ae24ab42c587dcdf5) | fix(device): restrict gateway inventory by affiliation | — | 2026-11-27 |

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.FieldService | `develop` | [e9d1d16](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/e9d1d1605022fa8c3df45b260cc2d626ff397a8b) | feat(field): clarify soil moisture explanations in visit drafts | — | 2026-11-28 |
| SmartPalm.FieldService | `develop` | [e3ebed3](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/e3ebed3e52c15bf373fc516536f03afeae9d963a) | feat(field): distinguish configured moisture level from direction | — | 2026-11-28 |
| SmartPalm.FieldService | `develop` | [6d89416](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/6d894161c942a5fa28d80a56f2c913d38fcf8212) | feat(field): read authorized current soil moisture thresholds | — | 2026-11-28 |
| SmartPalm.FieldService | `develop` | [0af73bf](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/0af73bfba2643604795267eb53e9e4aae5fc5ec9) | feat(field): corroborate irrigation notes with measured soil moisture | — | 2026-11-28 |
| SmartPalm.FieldService | `develop` | [ad44243](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/ad442438aa8314416deb4cfc6969bd57d2c41c51) | feat(field): read caller-scoped soil moisture from ingestion | — | 2026-11-28 |
| SmartPalm.FieldService | `develop` | [f8144ef](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/f8144efc0c3607686e5d1f8796f0ea1d7d8a7ebd) | feat(field): generate read-only AI drafts for completed visits | — | 2026-11-28 |
| SmartPalm.FieldService | `develop` | [3a1990c](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/3a1990c06688cd901c07c27a1b3eb29b0444b68c) | fix(field): enforce actor and plantation access | — | 2026-11-27 |
| SmartPalm.FieldService | `develop` | [1eb45d2](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/1eb45d2e51f0a0fa57dba822e1b41a5084239343) | fix(field): enforce jwt subject on intervention endpoints | — | 2026-11-27 |
| SmartPalm.FieldService | `develop` | [a3c6ef6](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/a3c6ef61666893c3caa0b50ec50bd059916b12a1) | fix(field): exempt agronomists from subscription requirement | — | 2026-11-27 |
| SmartPalm.FieldService | `develop` | [9873e69](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/9873e695110de7d66e8f10613863d5e4da437363) | fix(field): unwrap integration event envelopes in consumer | — | 2026-11-27 |

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| SmartPalm.IngestionService | `develop` | [9d7862b](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/9d7862b3d29efb16d9fda97713da78bf218dd620) | fix(ingestion): identify gateway generation in events | — | 2026-11-27 |
| SmartPalm.IngestionService | `develop` | [76f7969](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/76f79699cdb993aef982627cd1dbc2d777c012fb) | fix(ingestion): scope telemetry reads by affiliation | — | 2026-11-27 |
| SmartPalm.IngestionService | `develop` | [3257bbb](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/3257bbb0e7ede33036c01dfdefda873d8f69d341) | feat(ingestion): allow affiliated agronomists to manage device thresholds | — | 2026-11-27 |
| SmartPalm.IngestionService | `develop` | [762683a](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/762683ad917cdc1bc44bab3e31f312cee27941c3) | fix(ingestion): align sector integration event contracts with crop service | — | 2026-11-27 |

##### Resultados de ejecución local

El 29/11/2026 se ejecutó `dotnet test` con .NET SDK 10.0.404 sobre copias de los ocho repositorios indicados. Los servicios con pruebas de integración utilizaron contenedores locales de PostgreSQL y RabbitMQ. La tabla se obtuvo de los resultados TRX de la ejecución local.

| Producto | Revisión probada | Aprobadas | Fallidas | Omitidas |
| --- | --- | --- | --- | --- |
| AgronomyService | [`9b77c7e0`](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/commit/9b77c7e0b3cab84e763326d2697132c0f0fe828a) | 40 | 0 | 0 |
| AlertService | [`f472650d`](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/commit/f472650d35597d87ee9f8b008870a7308330cc44) | 12 | 0 | 0 |
| ApiGateway | [`4fc2b77f`](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/4fc2b77f760017562ce07b489f377331527abfc5) | 47 | 0 | 0 |
| CropService | [`c0c8315e`](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.CropService/commit/c0c8315e123390f727048f0a42a8b29155e3c2e7) | 9 | 0 | 0 |
| DeviceService | [`ee4dd881`](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/commit/ee4dd8819e048c54d91090e93489c827a4c00a66) | 40 | 0 | 0 |
| FieldService | [`e9d1d160`](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/commit/e9d1d1605022fa8c3df45b260cc2d626ff397a8b) | 61 | 0 | 0 |
| IdentityService | [`3e7fe663`](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IdentityService/commit/3e7fe663b9c9fbb2e63cc7e4d24663895512a48a) | 16 | 0 | 0 |
| IngestionService | [`7da8bb6d`](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/commit/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b) | 29 | 0 | 0 |
| **Total** |  | **254** | **0** | **0** |

La ejecución incluyó pruebas de autenticación y acceso a recursos en entorno local. Los registros de prueba se generaron en bases aisladas.

Los resultados corresponden a las suites xUnit de los servicios y del API Gateway.

**Criterios de aceptación en Gherkin.** Las historias TS002, TS003, TS004 y TS006 documentan sus escenarios con Dado, Cuando y Entonces. Cubren la consulta de alertas y actualización de umbrales, el registro de observaciones y recomendaciones, el acceso autorizado y denegado, y las operaciones sobre dispositivos con validación de identificadores. [3.2. User Stories](../../30-chapter-3-requirements-specification/32-user-stories/32-1-user-stories.md).

#### 7.2.2.5. Execution Evidence for Sprint Review

El 29/11/2026 se comprobó el acceso público a Swagger y al catálogo de planes, así como el ingreso a la aplicación web con los roles de administrador, agricultor y agrónomo.

| Evidencia | Superficie | Observación registrada |
| --- | --- | --- |
| PUB-01 | https://api.smartpalm.tech/swagger/index.html | Se visualizó la interfaz pública del contrato. |
| PUB-02 | https://api.smartpalm.tech/api/v1/subscriptions/plans | La petición GET anónima ejecutada desde Swagger devolvió HTTP 200 y los planes Seed, Harvest y Custom. |
| PUB-03 | https://smartpalm-webapp.onrender.com/ | El navegador mostró la pantalla de inicio de sesión en `/auth/login`. |

##### Web Application Execution Evidence

![Pantalla pública de inicio de sesión de SmartPalm WebApp](../../assets/chapter7/sprint-2/execution/web-login.jpg)

La figura muestra el formulario de entrada. [7.2.2.6](#7226-services-documentation-evidence-for-sprint-review) conserva la respuesta HTTP y las capturas del Gateway. Las pantallas y rutas identificadas por lectura de código se describen en [7.2.2.3](#7223-development-evidence-for-sprint-review) con su revisión.

**Administrador.** 


Vista del dashboard principal de administración con botones de acción rápida de las funcionalidades que ofrece.

![admin-dashboard](../../assets/chapter7/sprint-2/execution/admin-dashboard.png)

<br>

Vista de sección de administración de usuarios, con la lista de usuarios registrados y la opción de crear un nuevo usuario.

![admin-users](../../assets/chapter7/sprint-2/execution/admin-users.png)

<br>

Vista de sección de administración de plantaciones, con la lista de plantaciones registradas y la opción de crear una nueva.

![admin-plantaciones](../../assets/chapter7/sprint-2/execution/admin-plantaciones.png)

<br>

Vista de sección de administración de suscripciones registradas y la opción de crear una nueva suscripción para un usuario.

![admin-suscripciones](../../assets/chapter7/sprint-2/execution/admin-suscripciones.png)

<br>

Vista de sección de administración de planes registrados y la opción de gestionarlos. Además permite activar una suscripción para un usuario.

![admin-planes-factura](../../assets/chapter7/sprint-2/execution/admin-planes-factura.png)

<br>

Vista de sección de dispositivos registrados y asignados a los usuarios de la plataforma junto con información detallada.

![admin-dispositivos](../../assets/chapter7/sprint-2/execution/admin-dispositivos.png)

<br>

Vista de las alertas generadas por los dispositivos de los usuarios de la plataforma.

![admin-alertas](../../assets/chapter7/sprint-2/execution/admin-alertas.png)

<br>

Vista de operaciones en campo donde permite administrar las visitas, inspecciones, intervenciones, reportes técnicos y recomendaciones de los usuarios de la plataforma.

![admin-opera-campo](../../assets/chapter7/sprint-2/execution/admin-opera-campo.png)

<br>

**Agricultor.** Tras iniciar sesión, se abrió Monitoreo desde el panel de control. Se visualizaron los indicadores de gateways, salud del sector y lecturas fuera de rango.

![Monitoreo técnico en la sesión de agricultor](../../assets/chapter7/sprint-2/execution/web-agricultor-monitoreo.jpg)

**Agrónomo.** 

Vista principal del dashboard de agrónomo con indicadores de plantaciones, alertas, visitas programadas y resumenes.

![agronomo-dashboard](../../assets/chapter7/sprint-2/execution/agronomo-dashboard.png)

<br>

Vista de cartera de plantaciones que tiene asignadas el agrónomo.

![agronomo-plantaciones](../../assets/chapter7/sprint-2/execution/agronomo-plantaciones.png)

<br>

Vista sección monitoreo de las mediciones de los sensores de las plantaciones que tiene asignadas.

![agronomo-monitoreo](../../assets/chapter7/sprint-2/execution/agronomo-monitoreo.png)

<br>

Vista alertas de las capturas de datos de los sensores de las plantaciones que tiene asignadas.

![agronomo-alertas](../../assets/chapter7/sprint-2/execution/agronomo-alertas.png)

<br>

Vista de operaciones en campo donde permite administrar las visitas e inspecciones a realizar.

![agronomo-visitas-inspecciones](../../assets/chapter7/sprint-2/execution/agronomo-visitas-inspecciones.png)

<br>

Vista de intervenciones en campo donde permite administrar las intervenciones técnicas a realizar.

![agronomo-intervenciones](../../assets/chapter7/sprint-2/execution/agronomo-intervenciones.png)

<br>

Vista recomendaciones de las visitas realizadas por el agrónomo a las plantaciones que tiene asignadas.

![agronomo-recomendaciones](../../assets/chapter7/sprint-2/execution/agronomo-recomendaciones.png)

<br>

Vista de los reportes técnicos generados por el agrónomo a las plantaciones que tiene asignadas.

![agronomo-reportes](../../assets/chapter7/sprint-2/execution/agronomo-reportes.png)

<br>

Vista de la integración de la IA Agentica como asistente del agrónomo para generar diagnosticos y recomendaciones a partir de las lecturas de los sensores de las plantaciones que tiene asignadas.

![agronomo-asistente01](../../assets/chapter7/sprint-2/execution/agronomo-asistente01.png) 

<br>

Generación de un diagnóstico a partir de las lecturas de los sensores de las plantaciones que tiene asignadas.

![agronomo-asistente02](../../assets/chapter7/sprint-2/execution/agronomo-asistente02.png) 

<br>

Diagnóstico generado por la IA Agentica a partir de las lecturas de los sensores de las plantaciones que tiene asignadas.

![agronomo-asistente03](../../assets/chapter7/sprint-2/execution/agronomo-asistente03.png) 

<br>

Generación de borrador técnico a partir del diagnóstico generado por la IA Agentica a partir de las lecturas de los sensores de las plantaciones que tiene asignadas.

![agronomo-asistente04](../../assets/chapter7/sprint-2/execution/agronomo-asistente04.png)

<br>


##### Mobile Application Execution Evidence

La pantalla de Reportería de SmartPalm móvil muestra cuatro opciones para generar informes: general, semanal, mensual y por bloque específico.

![Opciones de generación de reportes en SmartPalm móvil](../../assets/chapter7/sprint-2/execution/movil-reporteria-tf1.png)

En la segunda captura, Reportes recientes muestra un reporte mensual en formato HTML listo para descargar.

![Reporte mensual en la lista de reportes recientes de SmartPalm móvil](../../assets/chapter7/sprint-2/execution/movil-reporte-mensual-tf1.png)

##### Web Services Execution Evidence

El Gateway respondió HTTP 200 a una consulta anónima del catálogo de planes. La respuesta y la figura de Swagger se incluyen en [Services Documentation](#7226-services-documentation-evidence-for-sprint-review).

##### Embedded Application and IoT Execution Evidence

El registro de ejecución del 27/11 muestra solicitudes POST de telemetría con HTTP 201 en Edge API y mensajes de reenvío hacia la nube. Los monitores serie de la captura original muestran actividad de Edge Node y del dispositivo IoT. La figura presenta un recorte del registro de Edge API con los identificadores ocultos. La evidencia corresponde a ese tramo y a ese momento.

![Registro de recepción de telemetría en Edge API y reenvío a la nube](../../assets/chapter7/sprint-2/execution/iot-edge-tf1.png)

#### 7.2.2.6. Services Documentation Evidence for Sprint Review

**Repositorio de API Gateway:** https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway

Swagger del API Gateway

https://api.smartpalm.tech/swagger/v1/swagger.json

El Swagger público del Gateway reúne 80 rutas y 101 operaciones. El commit [b72e292](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/commit/b72e292becc145cd0bf42ce4b983003d9162cef2) deduplica los esquemas idénticos en la revisión del Gateway probada localmente. La consulta pública del contrato y de `GET /health/live` devolvió HTTP 200.

![Swagger público del API Gateway](../../assets/chapter7/sprint-2/services-documentation/swagger-overview.jpg)

| Module | Resource | Main Actions | Sprint Relevance |
| --- | --- | --- | --- |
| Identity | `GET /api/v1/subscriptions/plans` | Lista el catálogo público de planes. | Respuesta HTTP 200 observada. |
| Crop | `GET /api/v1/plantations/{plantationId}/sectors` | Consulta los sectores de una plantación. | Estructura de monitoreo. |
| Device | `GET /api/v1/edge-gateways/{gatewayMac}/connectivity` | Consulta la conectividad del gateway. | Estado basado en ingestión reciente en el código examinado. |
| Ingestion | `GET /api/v1/sectors/{sectorId}/sensor-readings` | Consulta lecturas por sector. | Acceso a telemetría en el ámbito autorizado. |
| Alert | `GET /api/v1/alerts` | Consulta alertas del usuario. | Contrato consumido por el adaptador móvil. |
| Agronomy | `POST /api/v1/sectors/{sectorId}/recommendations/diagnosis` | Devuelve diagnóstico a partir de lecturas. | El registro persistente de recomendaciones usa otro controlador. |
| Field | `GET /api/v1/field/visits` | Consulta visitas de campo. | El borrador de visita está implementado en Field. |

**Operaciones del contrato contrastadas con el código.** Los estados de la columna OpenAPI proceden de la definición publicada. La columna de código cita el controlador o la configuración del Gateway en la revisión seleccionada.

| Verbo | Ruta | Parámetros y cuerpo | OpenAPI publicado | Comportamiento en código o respuesta observada | Fuente |
| --- | --- | --- | --- | --- | --- |
| GET | /api/v1/subscriptions/plans | Sin parámetros ni cuerpo. | 200 sin esquema de cuerpo. | 200 con lista de planes. | [SubscriptionsController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IdentityService/blob/3e7fe663b9c9fbb2e63cc7e4d24663895512a48a/SmartPalm.IdentityService.API/Interfaces/REST/Controllers/SubscriptionsController.cs) |
| GET | /api/v1/edge-gateways/{gatewayMac}/connectivity | gatewayMac en ruta. | 200 ConnectivityStatusResponse. | El Gateway exige autenticación en la configuración examinada; el servicio construye la respuesta de conectividad. | [EdgeGatewaysController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/blob/ee4dd8819e048c54d91090e93489c827a4c00a66/SmartPalm.DeviceService.API/Interfaces/REST/Controllers/EdgeGatewaysController.cs) · [appsettings.json](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/blob/a732540845e60771e46397a1b861984f3d89938d/src/SmartPalm.ApiGateway/appsettings.json) |
| GET | /api/v1/sectors/{sectorId}/sensor-readings | sectorId en ruta. from, to opcionales. | 200, arreglo SensorReadingResponse. | La consulta aplica el ámbito del actor autenticado. | [SectorDataController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/SmartPalm.IngestionService.API/Interfaces/REST/Controllers/SectorDataController.cs) |
| GET / PATCH | /api/v1/devices/{deviceMac}/thresholds | deviceMac en ruta. PATCH recibe UpdateAgronomicThresholdResource. | GET: 200, arreglo ThresholdResponse. PATCH: 200 sin esquema de cuerpo. | El controlador distingue administrador y agrónomo; PATCH finaliza con Ok. | [AgronomicThresholdController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/SmartPalm.IngestionService.API/Interfaces/REST/Controllers/AgronomicThresholdController.cs) |
| POST | /api/v1/sectors/{sectorId}/recommendations/diagnosis | sectorId en ruta. DiagnosisRequest con from, to y readings. | 200 sin esquema de cuerpo. | El controlador devuelve el diagnóstico con el resumen y contempla 502 ante fallo del proveedor. | [DiagnosisController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API/Interfaces/REST/Controllers/DiagnosisController.cs) |
| POST | /api/v1/sectors/{sectorId}/recommendations | sectorId en ruta. CreateRecommendationResource. | 200 sin esquema de cuerpo. | El controlador usa Created, HTTP 201, con la URI de la recomendación. Es una diferencia entre código y contrato preservado. | [RecommendationsController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API/Interfaces/REST/Controllers/RecommendationsController.cs) |

**Operaciones implementadas en el código fuente.** Los estados y tipos proceden de las declaraciones de los controladores.

| Verbo | Ruta | Parámetros y condición | Respuestas declaradas en el controlador | Fuente |
| --- | --- | --- | --- | --- |
| POST | /api/v1/recommendations/{recommendationId}/explanation | recommendationId entero en ruta, sin cuerpo. Productor propietario y recomendación publicada. | 200 RecommendationExplanationResult; 400, 401, 403, 404 y 502 declarados. | [RecommendationExplanationsController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API/Interfaces/REST/Controllers/RecommendationExplanationsController.cs) · [RecommendationExplanationService.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/SmartPalm.AgronomyService.API/Application/Internal/QueryServices/RecommendationExplanationService.cs) |
| POST | /api/v1/field/visits/{visitId}/report-draft | visitId entero en ruta, sin parámetro de cuerpo en la acción. Agrónomo asignado y afiliado, visita completada con observaciones utilizables. | 200 ReportDraftResult; 401, 403, 404, 409, 422, 502 y 504 declarados. | [ReportDraftController.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API/Interfaces/REST/Controllers/ReportDraftController.cs) · [ReportDraftService.cs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/SmartPalm.FieldService.API/Application/Internal/QueryServices/ReportDraftService.cs) · [appsettings.json](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/blob/a732540845e60771e46397a1b861984f3d89938d/src/SmartPalm.ApiGateway/appsettings.json) |

La consulta pública `GET /api/v1/subscriptions/plans` devolvió **HTTP 200** y estos tres planes. La columna de precio reproduce el valor numérico de la respuesta, que no incluye moneda.

| Plan | Precio | Ciclo | Máx. hectáreas | Máx. sensores | Máx. historial de plantaciones |
| --- | --- | --- | --- | --- | --- |
| Seed | 149 | Mensual | 50 | 20 | 3 |
| Harvest | 349 | Mensual | null | null | null |
| Custom | 0 | Mensual | null | null | null |

![Respuesta HTTP 200 del catálogo de planes](../../assets/chapter7/sprint-2/services-documentation/subscription-plans-200.jpg)

#### 7.2.2.7. Software Deployment Evidence for Sprint Review

**Configuración de despliegue.** El backend se organizó en dos instancias de Vultr administradas con Coolify. Una aloja los servicios y el API Gateway. La otra aloja PostgreSQL y RabbitMQ.

**Superficies observadas.** El 29/11/2026 se constató acceso a Swagger y una respuesta HTTP 200 del catálogo del Gateway. En la WebApp de Render se comprobó el inicio de sesión y la navegación con los roles de administrador, agricultor y agrónomo. Las capturas y el cuerpo se conservan en [7.2.2.5](#7225-execution-evidence-for-sprint-review) y [7.2.2.6](#7226-services-documentation-evidence-for-sprint-review). Estas comprobaciones describen la disponibilidad pública en la fecha de consulta.

| Artifact | Deployment Status | URL / Environment |
| --- | --- | --- |
| API Gateway | Running en la captura de Coolify. Swagger público y catálogo consultados. | https://api.smartpalm.tech/swagger/index.html · SmartPalm / production |
| Agronomy, Alert, Crop, Device, Field, Identity e Ingestion | Running en el inventario de producción. El historial visible registra despliegues exitosos de Field, Agronomy y Alert. | SmartPalm / production en Coolify |
| PostgreSQL y RabbitMQ | Running en el inventario de producción. | Instancia de datos y mensajería administrada con Coolify. |
| Web Application | Se comprobó el acceso autenticado como administrador, agricultor y agrónomo. | https://smartpalm-webapp.onrender.com/auth/login |
| Edge API, Edge Node e IoT | Recepción y reenvío de telemetría observados. | [Registro de ejecución](#7225-execution-evidence-for-sprint-review) |
| Landing Page y Mobile Application | Código versionado en GitHub. | [Revisiones de producto](#7223-development-evidence-for-sprint-review) |

El inventario de producción de Coolify muestra diez recursos en estado Running. Incluye el API Gateway, los siete microservicios, PostgreSQL y RabbitMQ.

Primera instancia en Vultr para los microservicios, api gateway y Coolify. Segunda instancia en Vultr para PostgreSQL y RabbitMQ.

![instancias-vultr](../../assets/chapter7/sprint-2/deployment/instancias-vultr.png)

<br>

Panel de Coolify con los servicios desplegados y el estado Running. La captura muestra la instancia de Vultr que aloja los microservicios y el API Gateway.

![panel-coolify](../../assets/chapter7/sprint-2/deployment/panel-coolify.png)

<br>

Todos los servicios desplegados en Coolify muestran estado Running. La captura muestra la instancia de Vultr que aloja PostgreSQL y RabbitMQ.

![servicios-configurados](../../assets/chapter7/sprint-2/deployment/servicios.png)

<br>

Historial de despliegues recientes de SmartPalm en Coolify.

![Historial de despliegues recientes de SmartPalm en Coolify](../../assets/chapter7/sprint-2/deployment/coolify-despliegues-tf1.png)

<br>

En el panel de despliegue, Coolify muestra despliegues con estado Success para Gateway, Field, Agronomy y Alert. La captura de la aplicación Gateway muestra el estado Running, el dominio HTTPS y el puerto 8080. El Api Gateway se configuró con la URL pública `https://api.smartpalm.tech` con dominio propio y el certificado TLS de Let's Encrypt.

![Estado y acceso del API Gateway en Coolify](../../assets/chapter7/sprint-2/deployment/coolify-gateway-acceso-tf1.png)

![backend-desplegado](../../assets/chapter7/sprint-2/deployment/backend.png)

<br>

**Activos versionados.** Los repositorios de backend y Gateway contienen Dockerfile y configuración Compose en las revisiones indicadas. WebApp contiene el script de configuración de la URL del API para el build de producción. Los enlaces identifican los archivos declarativos.

| Producto | Rama y SHA | Configuración versionada |
| --- | --- | --- |
| SmartPalm.IdentityService | develop / [3e7fe663b9c9](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IdentityService/tree/3e7fe663b9c9fbb2e63cc7e4d24663895512a48a) | [Dockerfile](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IdentityService/blob/3e7fe663b9c9fbb2e63cc7e4d24663895512a48a/Dockerfile) · [compose.production.yaml](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IdentityService/blob/3e7fe663b9c9fbb2e63cc7e4d24663895512a48a/compose.production.yaml) |
| SmartPalm.CropService | develop / [c0c8315e1233](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.CropService/tree/c0c8315e123390f727048f0a42a8b29155e3c2e7) | [Dockerfile](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.CropService/blob/c0c8315e123390f727048f0a42a8b29155e3c2e7/Dockerfile) · [compose.coolify.yaml](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.CropService/blob/c0c8315e123390f727048f0a42a8b29155e3c2e7/compose.coolify.yaml) |
| SmartPalm.DeviceService | develop / [ee4dd8819e04](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/tree/ee4dd8819e048c54d91090e93489c827a4c00a66) | [Dockerfile](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/blob/ee4dd8819e048c54d91090e93489c827a4c00a66/Dockerfile) · [compose.coolify.yaml](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.DeviceService/blob/ee4dd8819e048c54d91090e93489c827a4c00a66/compose.coolify.yaml) |
| SmartPalm.IngestionService | develop / [7da8bb6da6aa](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/tree/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b) | [Dockerfile](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/Dockerfile) · [compose.deploy.yaml](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.IngestionService/blob/7da8bb6da6aa0ce7ff3c2a51756730fecc99ac9b/compose.deploy.yaml) |
| SmartPalm.AlertService | develop / [f472650d3559](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/tree/f472650d35597d87ee9f8b008870a7308330cc44) | [Dockerfile](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/blob/f472650d35597d87ee9f8b008870a7308330cc44/Dockerfile) · [compose.production.yaml](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AlertService/blob/f472650d35597d87ee9f8b008870a7308330cc44/compose.production.yaml) |
| SmartPalm.AgronomyService | develop / [9b77c7e0b3ca](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/tree/9b77c7e0b3cab84e763326d2697132c0f0fe828a) | [Dockerfile](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/Dockerfile) · [compose.coolify.yaml](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.AgronomyService/blob/9b77c7e0b3cab84e763326d2697132c0f0fe828a/compose.coolify.yaml) |
| SmartPalm.FieldService | develop / [e9d1d1605022](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/tree/e9d1d1605022fa8c3df45b260cc2d626ff397a8b) | [Dockerfile](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/Dockerfile) · [compose.production.yaml](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.FieldService/blob/e9d1d1605022fa8c3df45b260cc2d626ff397a8b/compose.production.yaml) |
| SmartPalm.ApiGateway | develop / [a732540845e6](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/tree/a732540845e60771e46397a1b861984f3d89938d) | [Dockerfile](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/blob/a732540845e60771e46397a1b861984f3d89938d/Dockerfile) · [compose.production.yaml](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm.ApiGateway/blob/a732540845e60771e46397a1b861984f3d89938d/compose.production.yaml) |
| SmartPalm-WebApp | develop / [8c0df0eb387a](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-WebApp/tree/8c0df0eb387ae606d82bb6682376b0ffec893de5) | [write-env.mjs](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-WebApp/blob/8c0df0eb387ae606d82bb6682376b0ffec893de5/scripts/write-env.mjs) · [package.json](https://github.com/1ASI0728-Equipo2-Arquitectura-Software/SmartPalm-WebApp/blob/8c0df0eb387ae606d82bb6682376b0ffec893de5/package.json) |

#### 7.2.2.8. Team Collaboration Insights during Sprint

**Distribución por frentes.** Camila Conde y Kenyi Ramirez estuvieron a cargo de la revisión de frontend. Mauricio Muñoz coordinó el informe y Jeremy Paucar estuvo a cargo de la revisión de IA.

**Actividad en GitHub.** Los repositorios de producto registraron 52 commits posteriores a TB2, incluidos 14 merges. Las tablas de [desarrollo](#7223-development-evidence-for-sprint-review) muestran los commits por repositorio.

| Autor Git | Total | Sin merge | Merges | Repositorios con actividad |
| --- | --- | --- | --- | --- |
| VRojas1603 | 28 | 14 | 14 | SmartPalm-WebApp, SmartPalm.AgronomyService, SmartPalm.AlertService, SmartPalm.ApiGateway, SmartPalm.CropService, SmartPalm.DeviceService, SmartPalm.FieldService, SmartPalm.IdentityService, SmartPalm.IngestionService |
| asmip_10 | 24 | 24 | 0 | SmartPalm.AgronomyService, SmartPalm.AlertService, SmartPalm.ApiGateway, SmartPalm.DeviceService, SmartPalm.FieldService, SmartPalm.IngestionService |

![Fragmento del historial público de SmartPalm FieldService](../../assets/chapter7/sprint-2/collaboration/github-field-commits.jpg)

La figura muestra parte de la actividad de FieldService. Mauricio coordinó y actualizó la documentación de TF1.

<br>

La siguiente imagen muestra la actividad de la web app.

![Evidencia-web-app](../../assets/chapter7/sprint-2/collaboration/web-app.png)

<br>

| Team Member | GitHub Username | Sprint 2 Contribution |
| --- | --- | --- |
| Rojas Reategui, Victor Manuel | VRojas1603 | El historial registra 28 commits en productos, incluidos cambios de configuración e integración. |
| Conde Isla, Camila Alessandra | camilac07 | Encargada de la revisión de frontend junto con Kenyi Ramirez. |
| Muñoz Vilcapoma, Mauricio Rigoberto | MauricioMVilcapoma | Encargado de la coordinación y actualización del informe TF1. |
| Ramirez Cabrera, Kenyi Efrain | Kenyi15upc | Encargado de la revisión de frontend junto con Camila Conde. |
| Paucar Meneses, Jeremy Alión | asmip_10 | Encargado de la revisión de IA. El historial registra 24 commits de producto, incluidos cambios en recomendaciones y visitas. |

##### Evidencias de cierre de TF1

| Evidencia | Estado documentado |
| --- | --- |
| Aceptación de historias | El equipo confirmó el registro y la aceptación de TS002, TS003, TS004 y TS006 para el alcance del Sprint 2. |
| Pruebas automatizadas | La ejecución local de xUnit registró 254 pruebas aprobadas, 0 fallidas y 0 omitidas. |
| Ejecución y despliegue | Se comprobó Swagger, se documentaron los recorridos autenticados de administrador, agricultor y agrónomo y se incluyó la pantalla móvil de Reportería. |
| Validación con usuarios | La entrevista de validación con el especialista incluye el enlace al video y un fotograma del registro. [7.3.2. Registro de Entrevistas](../73-validation-interviews/73-2-registro-de-entrevistas.md). |