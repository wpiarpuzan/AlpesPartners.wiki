### 1) Resumen de escenarios de calidad

#### Escalabilidad (Escenario #2)
Durante el proceso de cierre mensual, el sistema debe procesar el cálculo de comisiones y la orquestación de pagos para miles de marcas y socios sin impactar la operatividad de la plataforma en línea. Los objetivos de rendimiento establecidos son: el 100% de las comisiones deben ser publicadas en un plazo inferior o igual a 4 horas, y el 99% de los pagos (`payouts`) deben ser orquestados en un plazo inferior o igual a 2 horas.

#### Modificabilidad (Escenario #4)
El sistema debe permitir la sustitución o actualización del Proveedor de Servicios de Pago (PSP), por ejemplo, migrando de la API v2 a la v3, sin requerir modificaciones en las entidades del dominio ni en los contratos de eventos relacionados con el "Cumplimiento de pagos". Los cambios deben estar confinados exclusivamente al adaptador correspondiente.

#### Disponibilidad (Escenario #8)
Ante un escenario de degradación del broker de mensajería donde una partición se vuelve inactiva, el sistema debe ser capaz de redirigir el tráfico hacia particiones operativas. Los mensajes afectados deben ser enviados a una cola de mensajes muertos (DLQ) para su posterior reintento, garantizando un tiempo de reprocesamiento inferior o igual a 15 minutos y un 0% de pérdida de datos.

---

### 2) Tácticas y Patrones Implementados
La arquitectura del sistema emplea un conjunto de tácticas y patrones de diseño para cumplir con los ASRs. A continuación, se detalla cada uno de ellos, indicando su propósito y su ubicación característica dentro de la estructura del código fuente:

**Broker de eventos (Apache Pulsar):** Se utiliza para la comunicación asíncrona entre módulos a través de tópicos de comandos y eventos.
Esta tecnología está declarada como base del stack, con perfiles de Docker Compose dedicados a instanciar el broker y su interfaz de gestión.
La capa de infraestructura evidencia la implementación del patrón **Publisher/Subscriber**, con consumidores y publicadores definidos por módulo en la ruta: `src/alpespartners/modulos/{mod}/infraestructura/{consumidores.py,publisher.py}`.

**CQRS (Command Query Responsibility Segregation):** Este patrón implementa la separación entre comandos (operaciones de escritura) y consultas (operaciones de lectura) mediante `handlers` específicos.
**CQRS** es un patrón clave en la arquitectura, y la estructura de la aplicación lo refleja explícitamente en los directorios: `aplicacion/comandos/` y `aplicacion/queries/`.

**Unit of Work y Eventos de Dominio:** Su aplicación conjunta garantiza la consistencia transaccional y la emisión de eventos de dominio una vez que la transacción se confirma (`commit`).
Ambos conceptos están declarados en el `seedwork` del proyecto.

**Outbox/CDC (Change Data Capture):** Se emplea para la integración de datos, propagando cambios desde el registro (`ledger`) de comisiones hacia los tópicos de liquidaciones y pagos. Este mecanismo es fundamental para el procesamiento por lotes mensual.

**Sagas de orquestación:** El sistema implementa un orquestador para coordinar procesos de negocio complejos como los pagos.

**Arquitectura Hexagonal (Puertos y Adaptadores):** Este estilo arquitectónico se aplica explícitamente en el BFF y, por inferencia estructural, en los módulos del sistema.

**BFF (Backend-for-Frontend):** Consiste en una capa de servicio dedicada a exponer endpoints agregados y compuestos, diseñados para satisfacer las necesidades específicas de la interfaz de usuario.

**Observabilidad y Perfiles de Docker Compose:** El proyecto facilita la operación y el monitoreo mediante perfiles de Docker Compose para el despliegue de servicios y la recolección de registros (`logs`).

---

### 3) Relación Código ↔ Escenarios

#### 3.1 Escalabilidad (Escenario #2)
**CQRS:** Mitiga la contención entre operaciones de lectura y escritura durante el procesamiento por lotes mensual. Este patrón permite la creación de vistas materializadas para consultas y la ejecución de `workers` para el cómputo de comisiones sin bloquear las consultas de la operación en línea. La estructura del código refleja esta separación en `aplicacion/comandos` (cálculo/orquestación) frente a `aplicacion/queries` (dashboards/consultas).

**Outbox/CDC:** A partir del registro de comisiones, publica eventos de liquidación y pago (`settlements/payout events`) al bróker, lo que desacopla el cálculo del `fan-out` hacia sistemas de integración (facturación, conciliaciones, pagos). Este enfoque soporta las ventanas de tiempo requeridas (≤4 h) con resiliencia a fallos puntuales.

**Sagas:** El orquestador de pagos coordina las etapas del proceso (reserva, débito, confirmación, compensación) y gestiona los reintentos y las operaciones de compensación. Esto contribuye a asegurar que el 99% de los pagos se completen en un plazo de 2 horas o menos, sin afectar la operación en línea. La evidencia operativa de este flujo se encuentra en la colección de Postman.

**Bróker (Pulsar):** Actúa como un búfer para absorber picos de carga y balancear el trabajo entre consumidores, permitiendo el escalado horizontal de los `workers` por partición o tópico.

**BFF:** Protege las interfaces de usuario de picos de carga (efecto `thundering herd`) mediante la agregación de datos de múltiples servicios de backend, utilizando cachés y paginación para reducir la presión directa sobre los servicios de cómputo.

**Cómo ayuda a cumplir el escenario:**
El flujo de procesamiento por lotes se encuentra desacoplado (CDC → eventos), es susceptible de ser paralelizado (CQRS/workers) y está coordinado mediante sagas. Dicha arquitectura permite cumplir las metas de tiempo para la publicación y orquestación de pagos, manteniendo la operación transaccional en línea aislada del proceso por lotes.

#### 3.2 Modificabilidad (Escenario #4)
**Arquitectura Hexagonal / Puertos y Adaptadores:** La modificación del PSP se aísla en el adaptador correspondiente (en la capa de infraestructura) y en un mecanismo de enrutamiento (`router` o `feature-flag`) que conmuta entre v2 y v3. Esto permite mantener inalterados tanto los puertos (interfaces) como el dominio de la aplicación. La estructura modular, con `dominio/repositorios.py` (puertos) e `infraestructura/*` (adaptadores), soporta este aislamiento.

**Outbox/CDC:** Los contratos de eventos y el método de publicación permanecen constantes aunque el PSP sea modificado. Este enfoque reduce el radio de impacto (`blast radius`) de los cambios al mantener una interfaz de integración estable.

**Unit of Work + Eventos de Dominio:** Previene la filtración de la lógica de integración hacia las capas de dominio; los cambios relacionados con el PSP se gestionan después de la confirmación de la transacción, a través de `hooks` post-commit o eventos.

**Cómo ayuda a cumplir el escenario:**
La sustitución del proveedor de servicios de pago se confina a un único microservicio o adaptador y al enrutamiento del tráfico, sin afectar a las entidades, agregados o contratos de eventos del dominio. Esto se alinea directamente con los requerimientos del escenario: 0% de componentes de dominio modificados y un único microservicio alterado.

#### 3.3 Disponibilidad (Escenario #8)
**Bróker particionado + réplicas (Pulsar):** En caso de fallo del líder de una partición, los productores y consumidores pueden ser redirigidos a particiones operativas de acuerdo con la política configurada, minimizando así el impacto.

**Consumidores idempotentes + DLQ + reintentos/backoff:** Los mensajes que generan errores son aislados en una cola de mensajes muertos (DLQ) y se reintentan posteriormente. La implementación de consumidores idempotentes previene el procesamiento duplicado de mensajes tras una conmutación por error (`failover`). Esta táctica es consistente con el objetivo de "0% pérdida de datos + reprocesamiento ≤15 min".

**Sagas (compensaciones):** Ante fallos en pasos intermedios del proceso, las operaciones pueden ser compensadas para revertir los cambios, manteniendo de esta forma la consistencia observable del sistema.

**Perfiles de Compose y observabilidad:** Permiten el rápido despliegue y reinicio (`bring-up/tear-down`) del bróker y los servicios asociados, además de facilitar la recolección de registros para el análisis de causa raíz y la ejecución de reintentos controlados.

**Cómo ayuda a cumplir el escenario:**
El diseño, basado en un modelo orientado a eventos que incorpora DLQ, reintentos e idempotencia, es congruente con el objetivo de 0% de pérdida de datos y un tiempo de reprocesamiento inferior a 15 minutos. Esto aborda directamente el requerimiento del escenario: gestionar la caída de una partición, desviar el tráfico a particiones sanas y realizar reintentos controlados.

---

### 4) Interacción y sinergias

* **CQRS ↔ Outbox/CDC ↔ Pulsar (Sinergia)**: CQRS centraliza las operaciones de escritura en los comandos; el patrón Outbox/CDC convierte los cambios del registro en eventos; y Pulsar desacopla y permite un `fan-out` concurrente para múltiples consumidores (campañas, facturación, pagos). Esta secuencia constituye una cadena de procesamiento ideal para lograr escalabilidad y tolerancia a picos de carga.
* **Sagas ↔ DLQ/retry/idempotencia (Sinergia)**: La correcta ejecución de las sagas depende de mecanismos de reintento e idempotencia para garantizar que las operaciones de compensación no resulten en acciones duplicadas (como dobles cobros). Esto refuerza tanto la disponibilidad como la consistencia observable.
* **Arquitectura Hexagonal ↔ Outbox/CDC (Sinergia)**: Al aislar el PSP en un adaptador, el patrón CDC asegura que los contratos de eventos de integración permanezcan estables. Esta interacción reduce el radio de impacto (`blast radius`) de las modificaciones, potenciando la modificabilidad del sistema.
* **BFF ↔ CQRS (Sinergia)**: El BFF agrega datos para las operaciones de lectura (consultas) sin interactuar con los comandos críticos. Esto contribuye a no sobrecargar los servicios de cómputo durante ventanas de alta demanda.

#### Posible tensión:

* **CRUD centralizado (en pruebas) vs. escalabilidad extrema / multi-región**: Aunque esta aproximación simplifica la fase experimental, presenta el riesgo de convertirse en un cuello de botella si no se evoluciona hacia una arquitectura con particionamiento de datos o modelos de lectura dedicados.
* **Latencia y complejidad de las Sagas**: Las sagas introducen una mayor latencia operativa debido al aumento de pasos (`hops`) en la comunicación, además de incrementar la complejidad de la orquestación y la observabilidad. Dicha complejidad debe ser evaluada en función de los Acuerdos de Nivel de Servicio (SLA) y los Objetivos de Nivel de Servicio (SLO) definidos.