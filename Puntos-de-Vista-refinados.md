## Punto de vista de contexto - Tipo C&C
<img width="1114" height="673" alt="image" src="https://github.com/user-attachments/assets/d4c995d0-0f8d-467d-963a-61a3d561e88d" />

# Patrones Clave  
- **Capa de Anticorrupción (ACL):** usada en los servicios que interactúan con fuentes externas. Su función es transformar y adaptar la información al lenguaje ubicuo definido en la arquitectura, evitando que la lógica del dominio se vea contaminada.  
- **Sidecar:** aplicado en los servicios core del negocio. Permite extender sus capacidades sin aumentar la complejidad interna, desacoplando responsabilidades adicionales que antes estaban en el monolito.  
- **Backend for Frontend (BFF):** se implementan varios BFF para personalizar la comunicación entre microservicios y diferentes tipos de clientes (web, móvil, integraciones externas), optimizando la experiencia de usuario y evitando sobrecargar los servicios core.  

# Event Brokers  
Se incluyen dos event brokers que orquestan la comunicación entre áreas de negocio con un modelo orientado a eventos. Esto evita concentrar toda la lógica en un único punto, reduciendo el riesgo de caer en un “monolito distribuido”.  

# Puntos de Sensibilidad  
- **Capa de Anticorrupción:** crítica para mantener la coherencia del modelo de dominio y asegurar que todas las interacciones externas se alineen al enfoque de DDD.  
- **Event Brokers:** vitales para garantizar la escalabilidad y resiliencia, ya que son el canal central de comunicación entre microservicios y áreas de negocio.  

# Trade-offs  
- **Capa de Anticorrupción:** aporta coherencia y aislamiento, pero aumenta el número de servicios que mantener.  
- **Sidecar:** facilita modularidad, aunque puede generar más componentes desplegables y costos de operación.  
- **BFF:** mejora la experiencia de usuario y desacopla frontends, pero introduce duplicación de lógica y mayor esfuerzo de coordinación.  
- **Event Brokers:** permiten escalabilidad y comunicación asíncrona, aunque agregan complejidad en monitoreo y riesgo de latencia.  

---
## Punto de vista de  - Tipo C&C
<img width="962" height="1162" alt="Diagrama sin título-Página-3 drawio" src="https://github.com/user-attachments/assets/f672e403-ef4e-49d5-a927-d86d405f98b2" />

# Patrones Clave
La arquitectura separa la capa de aplicaciones (**App B2B, Consolas, Marketplace y SaaS móvil**) de los dominios de negocio mediante varios **BFF (Backend for Frontend)**. Esto permite aislar la lógica de presentación de cada canal, reducir el acoplamiento y facilitar la evolución independiente. 
 
Todo el tráfico pasa por un **API Gateway**, que centraliza la autenticación, el enrutamiento y el control de carga. Este distribuye las solicitudes hacia tres dominios principales. 
 
- **Operación de Partners/Programas:** campañas, loyalty y adaptadores para redes sociales.  
- **Tracking, Atribución y Pagos:** motores de atribución, antifraude, cálculo de comisiones y orquestación de procesos financieros.  
- **Presentación y Consolidados:** paneles de métricas, reportes y notificaciones para consolidar información de valor.  
 
Las integraciones con e-commerce, ERP/CRM, redes sociales y pasarelas de pago se canalizan mediante un **BFF externo** y adaptadores. Esto permite sustituir servicios sin afectar la lógica central. Además, se usan **ACLs** por dominio para seguridad y **Sidecars** para lógica transversal.  

# Puntos de Sensibilidad  
- **API Gateway:** al ser único, constituye un riesgo crítico de disponibilidad.  
- **BFF Externo:** debe ser flexible frente a cambios de proveedores o políticas.  

# Trade-offs  
- **Híbrido:** combina centralización de control con múltiples BFFs, lo que mejora gobernanza y personalización, pero también introduce riesgos de coordinación y posibles puntos de falla.  
- **Múltiples BFFs:** aumentan personalización y escalabilidad, pero incrementan complejidad, latencia y costos de operación.  

---
## Punto de vista Funcional - Tipo C&C
<img width="1794" height="1993" alt="AlpesPartner Componentes" src="https://github.com/user-attachments/assets/83d60d02-9b7b-4a82-a63b-141fe219863c" />

# Patrones Clave  
- **Capa de Anticorrupción (ACL):** usada en los servicios que interactúan con fuentes externas. Su función es transformar y adaptar la información al lenguaje ubicuo definido en la arquitectura, evitando que la lógica del dominio se vea contaminada.  
- **ADP:** aplicado para que un puerto de comunicación, actúe como un traductor entre la lógica central del dominio y sistemas externos, como bases de datos o APIs, para adaptar la interacción y mantener el núcleo del dominio independiente.  
- **Backend for Frontend (BFF):** se implementan varios BFF para personalizar la comunicación entre microservicios y diferentes tipos de clientes (web, móvil, integraciones externas), optimizando la experiencia de usuario y evitando sobrecargar los servicios core.  
- **Change Data Capture (CDC):** se implementan varios CDC para detectar y notificar los cambios realizados en los datos (inserciones, actualizaciones, eliminaciones) de una base de datos de los eventos realizados por los servicios core.  

# Event Brokers  
Se incluyen cuatro event brokers que orquestan la comunicación entre áreas de negocio con un modelo orientado a eventos. Esto evita concentrar toda la lógica en un único punto, reduciendo el riesgo de caer en un “monolito distribuido”.  

# Puntos de Sensibilidad  
- **Capa de Anticorrupción:** crítica para mantener la coherencia del modelo de dominio y asegurar que todas las interacciones externas se alineen al enfoque de DDD.  
- **Event Brokers:** vitales para garantizar la escalabilidad y resiliencia, ya que son el canal central de comunicación entre microservicios y áreas de negocio.  

# Trade-offs  
- **Capa de Anticorrupción:** aporta coherencia y aislamiento, pero aumenta el número de servicios que mantener.   
- **BFF:** mejora la experiencia de usuario y desacopla frontends, pero introduce duplicación de lógica y mayor esfuerzo de coordinación.  
- **Event Brokers:** permiten escalabilidad y comunicación asíncrona, aunque agregan complejidad en monitoreo y riesgo de latencia.  

---
## Punto de vista Información - Tipo Diagrama de Entidades

<img width="2092" height="941" alt="AlpesPartner Entidades" src="https://github.com/user-attachments/assets/397f6215-7d4e-471d-8c44-154896bd2803" />

# Descripción del Diagrama de Entidades

El diagrama muestra los tres agregados principales del dominio y su composición interna:

## Cliente
- **Raíz**: `Cliente`  
- **Objetos de valor**: `id`, `nombre`, `fechaRegistro`, `fechaNacimiento`, `email`, `totalPagos`, `ultimoPago`.  
- Representa la identidad del usuario final y mantiene atributos inmutables y derivados.  

## Pago
- **Raíz**: `Pago`  
- **Entidad hija**: `Transaccion`  
- **Objetos de valor del Pago**: `id`, `partnerId`, `cycleId`, `montoTotal`, `medioPago`, `transaccionesId`, `estado`, `fechaCreacion`, `eventos`.  
- **Objetos de valor de Transaccion**: `id`, `partnerId`, `brandId`, `payoutId`, `comision`, `eventType`, `eventTimeStamp`.  
- El agregado asegura invariantes: secuencia válida de estados, consistencia de montos y registro correcto de transacciones.  

## Campaña
- **Raíz**: `Campaña`  
- **Entidades internas**: `CampañaCreada`, `CampañaAprobada`, `CampañaCancelada`.  
- **Objetos de valor**: `idCampaña`, `idCliente`, `itinerario`, `estado`, `fechaCreacion`.  
- **Reglas de ciclo de vida**:  
  - No puede estar aprobada si no fue creada.  
  - No puede cancelarse sin tener un motivo válido.  
  - Fechas de vigencia consistentes.  

