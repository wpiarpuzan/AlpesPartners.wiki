### Patrón Saga en AlpesPartners

El proyecto AlpesPartners incorpora un patrón **Saga de orquestación**, es decir, una saga que conoce la coreografía general, pero que cuenta con un orquestador explícito para el proceso de pagos. La evidencia de este enfoque se encuentra en varios elementos del repositorio:

* Una colección de Postman que detalla, paso a paso, el proceso de pago —reserva, débito, confirmación y compensación—, junto con los endpoints necesarios para avanzar o revertir la operación.
* El script `run_pagos_saga_publisher.sh`, que inicia el flujo y publica mensajes en los tópicos y servicios involucrados.

### Flujo de la Saga (escenarios de éxito y de error)
**Camino exitoso (resumen):**

1.  Se emite el comando `IniciarPago` hacia el Orquestador de Pagos.
2.  El orquestador solicita la reserva de fondos en el PSP (Adapter v2/v3).
3.  Una vez reservados, confirma el cobro.
4.  Publica los eventos `payment_settled` y `payout_ready` mediante el patrón Outbox/CDC hacia Pulsar.
5.  Los servicios de facturación, conciliaciones y ledger consumen estos eventos y actualizan su estado.

**Manejo de fallas:**

* Si la reserva o la captura fallan, el orquestador emite comandos de compensación —por ejemplo `CancelReservation` o `Refund`— y marca la saga como `aborted/compensated`.
* Los mensajes que no pueden procesarse se envían a una Dead Letter Queue (DLQ) con reintentos y backoff. Todos los handlers son idempotentes para evitar duplicar efectos.
* Este diseño responde a los escenarios de disponibilidad definidos en el repositorio, que contemplan reprocesos en un máximo de 15 minutos.

### Contratos y tópicos principales
* **Comandos (sincrónicos o asincrónicos):** `IniciarPago`, `ReservarFondos`, `CapturarPago`, `ConfirmarPago`, `CancelarReserva`, `Refund`.
* **Eventos (asincrónicos):** `payment_reserved`, `payment_captured`, `payment_failed`, `payment_refunded`, `payment_settled`, `payout_ready`.
* **Tópicos en Pulsar (ejemplos):** `pagos.commands`, `pagos.events`, `settlements.events`, `payouts.events`.
* Cada suscripción cuenta con DLQ para aislar mensajes problemáticos.

La utilización de Pulsar como bróker de eventos, junto con el material de pruebas (colección de Postman y script), refuerza el carácter `event-driven` de la saga.

### Responsabilidades de cada componente
* **Payment Orchestrator (Saga):** Coordina las etapas, mantiene el estado (`pending`, `confirming`, `compensating`, `finished`), decide las compensaciones necesarias y publica comandos y eventos.
* **Payment Adapter (PSP v2/v3):** Encapsula las llamadas al proveedor de pagos bajo el patrón de Puertos y Adaptadores (arquitectura hexagonal), de modo que cambiar de PSP no afecta el dominio ni los contratos de eventos.
* **Ledger / Outbox-CDC:** Persiste el estado y emite eventos confiables a Pulsar una vez confirmado el `commit`.
* **Servicios downstream (Facturación, Conciliaciones, ERP):** Consumen los eventos de `settlements` y `payouts` con idempotencia, reintentos y backoff, utilizando DLQ para manejar mensajes “venenosos”.

### Tácticas que habilitan la Saga
* **CQRS:** Separa comandos y consultas para evitar bloquear las lecturas cuando se procesan lotes de pagos.
* **Outbox/CDC:** Garantiza la entrega de eventos al bróker inmediatamente después del `commit` de la transacción.
* **Bróker Pulsar:** Desacopla la orquestación y permite el `fan-out` de eventos como `settlements` y `payouts`, absorbiendo picos de carga.
* **DLQ, backoff e idempotencia:** Permiten recuperar el flujo ante fallos y reintentos, asegurando cero pérdida de eventos y reprocesos en menos de 15 minutos.
* **Arquitectura Hexagonal (Puertos-Adaptadores):** Aísla la lógica de dominio del proveedor de pagos y facilita pruebas de `canary` o cambios de proveedor sin afectar el núcleo.

### Estrategia de pruebas en el repositorio
* El script `run_pagos_saga_publisher.sh` automatiza la ejecución del flujo completo.
* La colección `postman_collection_alpespartners_saga.json` permite validar tanto el camino feliz como los procesos de compensación.
* El archivo `README` describe los escenarios de calidad —en particular los #2, #4 y #8— que se apoyan en la implementación de esta saga.

<img width="1536" height="1024" alt="ChatGPT Image 20 sept 2025, 22_28_33" src="https://github.com/user-attachments/assets/d3f877eb-767f-4900-9f5f-273a851722d4" />

Este enfoque refleja un diseño de arquitectura robusto y orientado a eventos, que favorece la disponibilidad, la resiliencia y la capacidad de adaptación de los servicios de pago en AlpesPartners.