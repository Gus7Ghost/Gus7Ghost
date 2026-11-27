# Gustavo Bryan López Cosme

Estudiante de 9.º ciclo de Ingeniería de Sistemas en la Universidad Nacional de Ingeniería (FIIS UNI, Lima), con egreso proyectado para diciembre de 2026.

Participo en el Laboratorio de Inteligencia Artificial y Robótica (LabIAR - UNI), donde colaboro en pruebas de seguimiento visual para drones con YOLOv8 y protocolo MAVLink sobre ArduPilot SITL, además de apoyar con mentoría técnica a estudiantes en Python y visión computacional. También practico artes marciales de competencia (Subcampeón Nacional de Lucha China Shuai Jiao en 2025 y Subcampeón Nacional Universitario de Kung Fu Wushu en 2023).

## Qué vengo construyendo

Mi trabajo se divide entre desarrollo backend, análisis de datos/BI y visión por computadora. Publico el código con pruebas automatizadas para verificar que todo compile y corra sin datos inventados.

### Backend y sistemas

* [csharp-iot-monitoring-api](https://github.com/Gus7Ghost/csharp-iot-monitoring-api): API REST en C# 12 y .NET 8 LTS con arquitectura limpia (Domain, Application, Infrastructure, WebApi) para ingesta de sensores IoT y detección de umbrales críticos. Incluye 10 pruebas unitarias en xUnit con Moq y FluentAssertions.
* [java-core-banking-api](https://github.com/Gus7Ghost/java-core-banking-api): microservicio bancario en Java 21 LTS y Spring Boot 3.3 con arquitectura hexagonal, transferencias ACID en H2, errores RFC 7807 y Swagger UI. Incluye 12 pruebas unitarias y de integración con JUnit 5 y Mockito.
* [python-telemetry-streaming](https://github.com/Gus7Ghost/python-telemetry-streaming): pipeline asíncrono en Python 3.12 (AsyncIO y Pydantic v2) con cola acotada, Dead-Letter Queue, detección de anomalías por Rolling Z-Score y persistencia en JSONL y SQLite. Procesó más de 6,200 eventos/s en benchmark local y pasa 8 pruebas con Pytest.
* [php-enterprise-servicedesk-mvc](https://github.com/Gus7Ghost/php-enterprise-servicedesk-mvc): mesa de ayuda de tickets en PHP 8.3 sin frameworks, patrón MVC, SQLite con PDO preparado, RBAC (Admin, Agente, Cliente), protección CSRF/XSS y 20 pruebas nativas.

### Inteligencia artificial, drones y visión computacional

* [quillinchu-ai](https://github.com/Gus7Ghost/quillinchu-ai): plataforma modular en Python AsyncIO desarrollada en LabIAR UNI para guiado visual autónomo de drones a 30 Hz con YOLOv8, Deep SORT y MAVSDK/MAVLink.
* [drone-tracking-mavlink](https://github.com/Gus7Ghost/drone-tracking-mavlink): prototipo de seguimiento visual con YOLOv8, control PID multieje y envío de comandos `SET_POSITION_TARGET_LOCAL_NED` por MAVLink v2.0 a ArduPilot SITL.
* [face-antispoofing-ia](https://github.com/Gus7Ghost/face-antispoofing-ia): detector en tiempo real de suplantación facial (fotos impresas o pantallas) combinando MediaPipe FaceMesh (EAR para parpadeo) y filtro Laplaciano en OpenCV, con 96.2% de F1-Score por encima de 30 FPS en CPU.
* [churn-prediction-ml](https://github.com/Gus7Ghost/churn-prediction-ml): modelos de clasificación en Scikit-Learn para predicción de fuga de clientes con validación cruzada estratificada, calibración de umbral sobre curva Precision-Recall (96.5% de recall en test) y explicabilidad con valores SHAP.

### Datos, BI y automatización

* [etl-bi-analytics-sql](https://github.com/Gus7Ghost/etl-bi-analytics-sql): pipeline ETL en Python hacia esquema estrella en SQLite/PostgreSQL con consultas SQL analíticas (Window Functions, crecimiento mensual y segmentación RFM con `NTILE(4)`) y medidas DAX.
* [powerbi-supplychain-dashboard](https://github.com/Gus7Ghost/powerbi-supplychain-dashboard): modelo dimensional Kimball en Power BI (2,000 registros en `Fact_Operaciones` y 4 dimensiones) con biblioteca de medidas DAX para OTIF, lead time, margen bruto y comparativas interanuales.
* [eda-customer-analytics](https://github.com/Gus7Ghost/eda-customer-analytics): análisis exploratorio en Python sobre 2,500 registros de clientes con contrastes estadísticos (Mann-Whitney U, Welch t-test, Chi-cuadrado con `p < 0.001`), cohortes de retención y pruebas en Pytest.
* [excel-financial-montecarlo](https://github.com/Gus7Ghost/excel-financial-montecarlo): libro financiero DCF a 5 años en Excel con sensibilidad WACC vs precio, consulta en Power Query (Lenguaje M), simulación Monte Carlo de 5,000 iteraciones generada con `openpyxl` y 4 pruebas de fórmulas en Pytest.
* [powerapps-inspection-workflow](https://github.com/Gus7Ghost/powerapps-inspection-workflow): diseño en Power Apps (Canvas, PowerFx), Microsoft Dataverse y Power Automate para inspecciones en campo con GPS y firma digital, acompañado de un simulador HTML5 y 4 pruebas en Pytest.

## Tecnologías que uso

* **Backend y lenguajes:** C# (.NET 8), Java 21 (Spring Boot 3), Python 3.12 (AsyncIO, Pydantic v2), PHP 8.3, SQL.
* **Datos y BI:** PostgreSQL, SQLite, Power BI (DAX, Power Query M), Excel avanzado, Pandas, NumPy, SciPy.
* **IA y visión por computadora:** YOLOv8, OpenCV, MediaPipe, Scikit-Learn, SHAP, PyTorch.
* **Automatización y entornos:** Power Apps, Power Automate, Dataverse, Linux, MAVLink / ArduPilot SITL, Git, Docker básico.

## Contacto

Busco prácticas preprofesionales en Lima (presencial, híbrido o remoto, 30 horas semanales).

* Correo: [glopezc@uni.pe](mailto:glopezc@uni.pe)
* GitHub: [github.com/Gus7Ghost](https://github.com/Gus7Ghost)
