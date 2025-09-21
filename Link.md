### 1) Resumen de escenarios de calidad

#### Escalabilidad (Escenario #2)
Durante el proceso de cierre mensual, el sistema debe procesar el cálculo de comisiones y la orquestación de pagos para miles de marcas y socios sin impactar la operatividad de la plataforma en línea. Los objetivos de rendimiento establecidos son: el 100% de las comisiones deben ser publicadas en un plazo inferior o igual a 4 horas, y el 99% de los pagos (`payouts`) deben ser orquestados en un plazo inferior o igual a 2 horas. (Consulte el tablero adjunto para más detalles).

#### Modificabilidad (Escenario #4)
El sistema debe permitir la sustitución o actualización del Proveedor de Servicios de Pago (PSP), por ejemplo, migrando de la API v2 a la v3, sin requerir modificaciones en las entidades del dominio ni en los contratos de eventos relacionados con el "Cumplimiento de pagos". Los cambios deben estar confinados exclusivamente al adaptador correspondiente. (Consulte el tablero adjunto para más detalles).

#### Disponibilidad (Escenario #8)
Ante un escenario de degradación del broker de mensajería donde una partición se vuelve inactiva, el sistema debe ser capaz de redirigir el tráfico hacia particiones operativas. Los mensajes afectados deben ser enviados a una cola de mensajes muertos (DLQ) para su posterior reintento, garantizando un tiempo de reprocesamiento inferior o igual a 15 minutos y un 0% de pérdida de datos. (Consulte el tablero y el diagrama adjuntos para más detalles).

La documentación en el archivo `README` del branch del proyecto confirma que la implementación actual prueba específicamente estos tres escenarios: escalabilidad (#2), disponibilidad (#8) y modificabilidad (#4).

---

### 2) Tácticas y patrones en el código (con referencias)

A continuación, se describen las tácticas y patrones de diseño identificados en la documentación y el código fuente del repositorio, junto con su ubicación característica en la estructura de directorios:

* **Broker de eventos (Apache Pulsar)** – Utilizado para la comunicación asíncrona entre módulos a través de tópicos de comandos y eventos.
    * Declarado como tecnología base del stack. Existen perfiles de Docker Compose dedicados a instanciar el broker y un gestor de Pulsar.
    * La estructura de la capa de infraestructura muestra consumidores y publicadores por módulo, siguiendo el patrón Publisher/Subscriber: `src/alpespartners/modulos/{mod}/infraestructura/{consumidores.py,publisher.py}`.

* **CQRS (Command Query Responsibility Segregation)** – Implementa la separación entre comandos (escritura) y consultas (lectura) mediante `handlers` específicos, utilizando decoradores y el despachador simple (`@singledispatch`).
    * Listado como un patrón clave en la arquitectura. La estructura de la aplicación refleja esta separación de manera explícita en los directorios: `aplicacion/comandos/` y `aplicacion/queries/`.

* **Unit of Work + Eventos de Dominio** – Garantiza la consistencia transaccional y la emisión de eventos de dominio una vez que la transacción se confirma (`commit`).
    * Declarado en el `README` como un pilar del `kernel` compartido (`seedwork`).

* **Outbox/CDC (Change Data Capture)** – Empleado para la integración desde el registro (`ledger`) de comisiones hacia los tópicos de liquidaciones (`settlements`) y pagos (`payouts`). Este mecanismo es fundamental para el procesamiento por lotes mensual.
    * Mencionado como mecanismo clave en la descripción de los escenarios probados y en el flujo de pagos (documentado en colecciones de Postman y scripts de saga).

* **Sagas de orquestación** – Implementa un orquestador de pagos. La evidencia se encuentra en la colección de Postman `postman_collection_alpespartners_saga.json` y el script `run_pagos_saga_publisher.sh` para ejecutar el flujo completo.

* **Arquitectura Hexagonal / Puertos y Adaptadores** – Aplicada explícitamente en el BFF y, por inferencia estructural, en los módulos del sistema, donde las interfaces de repositorio se definen en el dominio (`dominio/…/repositorios.py`).
    * El `README` del BFF indica el uso de "arquitectura hexagonal". La estructura modular distingue entre puertos (interfaces) y adaptadores (infraestructura).

* **BFF (Backend-for-Frontend)** – Una capa de servicio dedicada a exponer endpoints agregados y compuestos, diseñados específicamente para las necesidades de la interfaz de usuario.
    * Documentado con sus endpoints correspondientes y el despliegue del servicio `bff-web`.

* **Observabilidad básica + Docker Compose por perfiles** – El proyecto utiliza perfiles para el despliegue de los servicios `alpespartner`, Pulsar y la base de datos, además de proporcionar una guía de operación y recolección de registros (`logs`).
    * Los comandos de arranque y las guías de resolución de problemas se encuentran en el `README`.

* **Nota:** El `README` especifica que, para la fase de pruebas, la estrategia de persistencia se basa en una base de datos centralizada con operaciones CRUD. Se optó por no utilizar un enfoque completo de `event-sourcing` para simplificar la medición y validación del experimento.

---

### 3) Relación código ↔ escenarios

#### 3.1 Escalabilidad (Escenario #2)

* **CQRS**: Mitiga la contención entre operaciones de lectura y escritura durante el procesamiento por lotes mensual. Permite la creación de vistas materializadas para consultas y la ejecución de `workers` de cómputo de comisiones sin bloquear las consultas de la operación en línea. La estructura refleja esto en `aplicacion/comandos` (cálculo/orquestación) frente a `aplicacion/queries` (dashboards/consultas).
* **Outbox/CDC**: A partir del registro de comisiones, publica eventos de liquidación y pago (`settlements/payout events`) al broker, desacoplando el cálculo del `fan-out` hacia sistemas de integración (facturación, conciliaciones, pagos). Este enfoque soporta las ventanas de tiempo requeridas (≤4 h) con resiliencia a fallos puntuales.
* **Sagas**: El orquestador de pagos coordina las etapas del proceso (reserva, débito, confirmación, compensación) y gestiona reintentos y operaciones de compensación. Esto contribuye a asegurar que el 99% de los pagos se completen en ≤2 h sin afectar la operación en línea. La evidencia operativa se encuentra en la colección de Postman.
* **Broker (Pulsar)**: Actúa como un búfer para absorber picos de carga y balancear la carga entre consumidores, permitiendo el escalado horizontal de los `workers` por partición o tópico.
* **BFF**: Protege las interfaces de usuario de picos de carga (efecto `thundering herd`) mediante la agregación de datos de múltiples servicios de backend, utilizando cachés y paginación para reducir la presión directa sobre los servicios de cómputo.

**Cómo ayuda a cumplir el escenario:**
El flujo de procesamiento por lotes se encuentra desacoplado (CDC → eventos), es susceptible de ser paralelizado (CQRS/workers) y está coordinado (sagas). Esta arquitectura permite cumplir las metas de tiempo para la publicación y orquestación de pagos, manteniendo la operación transaccional en línea aislada del proceso por lotes.

#### 3.2 Modificabilidad (Escenario #4)

* **Arquitectura Hexagonal / Puertos y Adaptadores**: La modificación del PSP se aísla en el adaptador correspondiente (en la capa de infraestructura) y en un mecanismo de enrutamiento (`router` o `feature-flag`) que conmuta entre v2 y v3. Esto permite mantener inalterados tanto los puertos (interfaces) como el dominio de la aplicación. La estructura de los módulos, con `dominio/repositorios.py` (puertos) e `infraestructura/*` (adaptadores), soporta este aislamiento.
* **Outbox/CDC**: Los contratos de eventos y el método de publicación permanecen constantes aunque el PSP cambie. Este enfoque reduce el radio de impacto (`blast radius`) de los cambios al mantener una interfaz de integración estable.
* **Unit of Work + Eventos de Dominio**: Previene la filtración de la lógica de integración hacia las capas de dominio; los cambios relacionados con el PSP se gestionan después de la confirmación de la transacción, a través de `hooks` post-commit o eventos.

**Cómo ayuda a cumplir el escenario:**
La sustitución del proveedor de servicios de pago se confina a un único microservicio o adaptador y al enrutamiento del tráfico, sin afectar a las entidades, agregados o contratos de eventos del dominio. Esto se alinea directamente con los requerimientos del escenario: 0% de componentes de dominio modificados y un único microservicio alterado.

#### 3.3 Disponibilidad (Escenario #8)

* **Broker particionado + réplicas (Pulsar)**: En caso de fallo del líder de una partición, los productores y consumidores pueden ser redirigidos a particiones operativas de acuerdo con la política configurada, minimizando así el impacto.
* **Consumidores idempotentes + DLQ + reintentos/backoff**: Los mensajes que generan errores son aislados en una cola de mensajes muertos (DLQ) y se reintentan posteriormente. La implementación de consumidores idempotentes previene el procesamiento duplicado de mensajes tras una conmutación por error (`failover`). Esta táctica es consistente con el objetivo de "0% pérdida de datos + reprocesamiento ≤15 min".
* **Sagas (compensaciones)**: Ante fallos en pasos intermedios del proceso, las operaciones pueden ser compensadas para revertir los cambios, manteniendo así la consistencia observable del sistema.
* **Perfiles de Compose y observabilidad**: Permiten el rápido despliegue y reinicio (`bring-up/tear-down`) del broker y los servicios asociados, además de facilitar la recolección de registros para el análisis de causa raíz y la ejecución de reintentos controlados.

**Cómo ayuda a cumplir el escenario:**
El diseño, basado en un modelo orientado a eventos que incorpora DLQ, reintentos e idempotencia, es congruente con el objetivo de 0% de pérdida de datos y un tiempo de reprocesamiento inferior a 15 minutos. Esto aborda directamente el requerimiento del escenario: gestionar la caída de una partición, desviar el tráfico a particiones sanas y realizar reintentos controlados.

---

### 4) Interacción y sinergias (cómo se refuerzan o chocan)

* **CQRS ↔ Outbox/CDC ↔ Pulsar (Sinergia)**: CQRS centraliza las operaciones de escritura en los comandos; el patrón Outbox/CDC convierte los cambios del registro en eventos; y Pulsar desacopla y permite un `fan-out` concurrente para múltiples consumidores (campañas, facturación, pagos). Esta secuencia constituye una cadena de procesamiento ideal para lograr escalabilidad y tolerancia a picos de carga.
* **Sagas ↔ DLQ/retry/idempotencia (Sinergia)**: La correcta ejecución de las sagas depende de mecanismos de reintento e idempotencia para garantizar que las operaciones de compensación no resulten en acciones duplicadas (como dobles cobros). Esto refuerza tanto la disponibilidad como la consistencia observable.
* **Arquitectura Hexagonal ↔ Outbox/CDC (Sinergia)**: Al aislar el PSP en un adaptador, el patrón CDC asegura que los contratos de eventos de integración permanezcan estables. Esta interacción reduce el radio de impacto (`blast radius`) de las modificaciones, potenciando la modificabilidad del sistema.
* **BFF ↔ CQRS (Sinergia)**: El BFF agrega datos para las operaciones de lectura (consultas) sin interactuar con los comandos críticos. Esto contribuye a no sobrecargar los servicios de cómputo durante ventanas de alta demanda.

#### Posible tensión:

* **CRUD centralizado (en pruebas) vs. escalabilidad extrema / multi-región**: Aunque esta aproximación simplifica la fase experimental, presenta el riesgo de convertirse en un cuello de botella si no se evoluciona hacia una arquitectura con particionamiento de datos o modelos de lectura dedicados. El `README` reconoce que esta decisión fue tomada deliberadamente para simplificar la validación.
* **Latencia y complejidad de las Sagas**: Las sagas introducen una mayor latencia operativa debido al aumento de pasos (`hops`) en la comunicación, además de incrementar la complejidad de la orquestación y la observabilidad. Dicha complejidad debe ser evaluada en función de los Acuerdos de Nivel de Servicio (SLA) y los Objetivos de Nivel de Servicio (SLO) definidos.