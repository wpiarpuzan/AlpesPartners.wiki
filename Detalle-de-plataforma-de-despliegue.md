# Sustentación del despliegue de microservicios híbridos

## Arquitectura
El proyecto se desarrolló con una arquitectura de **microservicios híbridos**, dividida en cuatro servicios principales:

- **BFF (Backend for Frontend):** conecta el frontend con la lógica de negocio.  
- **Pagos:** gestiona las transacciones.  
- **Clientes:** administra la información de los usuarios.  
- **Campañas:** gestiona promociones y estrategias de marketing.  

---

## Bases de datos
Se definieron únicamente **dos bases de datos** para optimizar recursos:

- **Clientes:** aislada para garantizar seguridad de la información sensible de los usuarios.  
- **Pagos + Campañas:** compartida, ya que estas operaciones son más operativas y pueden coexistir en el mismo entorno.  

---

## Elección de Amazon Lightsail
La plataforma de despliegue seleccionada fue **Amazon Lightsail**, principalmente por:

- **Costo accesible:** más económico y predecible que EC2 u otros servicios de AWS.  
- **Simplicidad:** interfaz sencilla para configuración y administración.  
- **Recursos adecuados:** 2 vCPU, 2 GB de RAM y 60 GB SSD para pruebas académicas.  

---

## Despliegue en una sola máquina
Aunque en producción lo ideal sería separar los servicios, en este caso se desplegaron todos en una misma máquina por:

- **Optimización de costos.**  
- **Gestión simplificada.**  
- **Enfoque académico, no productivo.**  

La máquina fue configurada con entorno base, exposición de puertos, seguridad básica y optimización de recursos para soportar la ejecución concurrente de los microservicios.

---

## Conclusión
La decisión de usar **Amazon Lightsail** y una sola máquina permitió:

- Validar el funcionamiento de los microservicios híbridos.  
- Comprobar la interacción entre los servicios y las bases de datos.  
- Demostrar la viabilidad técnica con un despliegue económico y sencillo.  

Aunque no es un esquema pensado para ambientes productivos, fue suficiente para cumplir con los **objetivos académicos** del proyecto.

<img width="347" height="151" alt="image" src="https://github.com/user-attachments/assets/f993a60c-39a8-4a25-953e-3dcfbc02e03f" />
