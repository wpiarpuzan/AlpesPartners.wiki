## Punto de vista de contexto - Tipo C&C
<img width="1114" height="673" alt="image" src="https://github.com/user-attachments/assets/d4c995d0-0f8d-467d-963a-61a3d561e88d" />
# Arquitectura de Alpes Partners  

## Patrones Clave  
- **Capa de Anticorrupción (ACL):** usada en los servicios que interactúan con fuentes externas. Su función es transformar y adaptar la información al lenguaje ubicuo definido en la arquitectura, evitando que la lógica del dominio se vea contaminada.  
- **Sidecar:** aplicado en los servicios core del negocio. Permite extender sus capacidades sin aumentar la complejidad interna, desacoplando responsabilidades adicionales que antes estaban en el monolito.  
- **Backend for Frontend (BFF):** se implementan varios BFF para personalizar la comunicación entre microservicios y diferentes tipos de clientes (web, móvil, integraciones externas), optimizando la experiencia de usuario y evitando sobrecargar los servicios core.  

## Event Brokers  
Se incluyen dos event brokers que orquestan la comunicación entre áreas de negocio con un modelo orientado a eventos. Esto evita concentrar toda la lógica en un único punto, reduciendo el riesgo de caer en un “monolito distribuido”.  

## Puntos de Sensibilidad  
- **Capa de Anticorrupción:** crítica para mantener la coherencia del modelo de dominio y asegurar que todas las interacciones externas se alineen al enfoque de DDD.  
- **Event Brokers:** vitales para garantizar la escalabilidad y resiliencia, ya que son el canal central de comunicación entre microservicios y áreas de negocio.  

## Trade-offs  
- **Capa de Anticorrupción:** aporta coherencia y aislamiento, pero aumenta el número de servicios que mantener.  
- **Sidecar:** facilita modularidad, aunque puede generar más componentes desplegables y costos de operación.  
- **BFF:** mejora la experiencia de usuario y desacopla frontends, pero introduce duplicación de lógica y mayor esfuerzo de coordinación.  
- **Event Brokers:** permiten escalabilidad y comunicación asíncrona, aunque agregan complejidad en monitoreo y riesgo de latencia.  



