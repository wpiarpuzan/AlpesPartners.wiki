# Estrategia de Almacenamiento de Datos  

## Alternativas Evaluadas  

| Estrategia        | Descripción                                                                 | Pros                                               | Contras                                           |
|-------------------|-----------------------------------------------------------------------------|---------------------------------------------------|---------------------------------------------------|
| **Descentralizada** | Cada microservicio con su propia base de datos.                           | Independencia total, evita acoplamientos.         | Mayor complejidad de sincronización.              |
| **Híbrida**        | Algunos microservicios con BD propia, otros compartiendo base de datos.    | Equilibra autonomía y simplicidad operativa.      | Riesgo de acoplamiento parcial.                   |
| **Centralizada**   | Una única base de datos para todos los microservicios.                     | Menor complejidad inicial.                        | Punto único de fallo, poca flexibilidad.          |

---

## Estrategia Seleccionada: **Híbrida**  

- **Microservicio de Clientes**  
  - Mantiene base de datos independiente.  
  - Dominio autónomo, sin dependencias críticas.  

- **Microservicios de Pagos y Campañas**  
  - Comparten base de datos.  
  - Justificación:  
    - Participan en un patrón Saga.  
    - Requieren coordinación transaccional y consistencia.  
    - La BD compartida simplifica la orquestación y reduce la complejidad de compensaciones.  

---

## Justificación Arquitectónica  

- **Autonomía**: Bases separadas para servicios independientes.  
- **Simplicidad operativa**: Evita sobrecarga en coordinación entre pagos y campañas.  
- **Consistencia**: BD compartida para dominios con transacciones distribuidas críticas.  
- **Evolución futura**: Posibilidad de migrar hacia mayor descentralización.  

---

## Conclusión  

El modelo híbrido ofrece un balance adecuado entre independencia y coordinación.  
- Los servicios autónomos evolucionan sin restricciones.  
- Los servicios interdependientes mantienen sincronización confiable gracias al almacenamiento compartido.  


<img width="1682" height="630" alt="image" src="https://github.com/user-attachments/assets/afdb7280-c2f0-4d39-93ce-eadcb5ff54ec" />
