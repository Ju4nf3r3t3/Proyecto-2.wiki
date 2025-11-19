
## Descripción General del Proyecto
El chatbot de **Global MVM** es una solución conversacional integrada en **Microsoft Teams** y desarrollada con **Microsoft Copilot Studio**, cuyo propósito es **automatizar la precalificación comercial de clientes**.  
El sistema recopila información del usuario mediante preguntas guiadas, consulta proyectos previos de la empresa y genera una propuesta personalizada, reduciendo tiempos y mejorando la eficiencia del proceso comercial.

---


## Pruebas de Usabilidad

### Objetivo
Evaluar la **facilidad de uso**, **claridad en las respuestas** y **fluidez conversacional** del chatbot dentro del entorno de **Microsoft Teams**, con usuarios que simulan clientes reales de Global MVM.

### Metodología
Dado que **Teams no permite pruebas automatizadas**, se realizaron **pruebas manuales de usabilidad** siguiendo el protocolo diseñado en el Sprint 2.  
Cada participante interactuó con el chatbot completando las tareas definidas en el flujo conversacional de precalificación.

#### Tareas evaluadas
1. Iniciar conversación con el chatbot dentro de Teams.  
2. Responder preguntas de perfilamiento (nombre, empresa, sector).  
3. Explorar recomendaciones de proyectos similares.  
4. Generar y visualizar una propuesta comercial.  
5. Finalizar la conversación y enviar retroalimentación.

###  Participantes
| Rol | Perfil | Cantidad |
|------|---------|-----------|
| Usuario interno | Asesor comercial de Global MVM | 3 |
| Usuario externo | Cliente potencial simulado | 2 |

Total de participantes: **5**

###  Datos recopilados
- **Tiempo promedio por flujo**: 2 min 35 s  
- **Errores detectados**: 1 ( de comprensión de instrucciones)  
- **Nivel de satisfacción (escala 1–5)**: promedio **4.6**  
- **Comentarios recurrentes**:  
  - “El chatbot responde rápido y es claro.”  
  - “Sería útil tener una opción para guardar la propuesta como PDF.”  
  - “Excelente integración con Teams.”

### Resultados y conclusiones
- Los usuarios lograron completar todas las tareas sin asistencia externa.  
- No se encontraron errores críticos en la navegación o comprensión.  
- Se identificaron pequeñas oportunidades de mejora:
  - Ajustar el texto inicial del bot para ser más directo.
  - Agregar mensajes de confirmación al finalizar cada sección del flujo.
- **Conclusión:** El chatbot cumple con los criterios de usabilidad definidos. Las mejoras propuestas se documentarán como historias de usuario para un posible Sprint 4.

---

##  Manual de Usuario
### 1. Introducción

GlobalBot v2 es un chatbot inteligente diseñado para integrarse directamente en Microsoft Teams, ayudando a automatizar la precalificación comercial de clientes para Global MVM.
El bot guía al usuario a través de una conversación estructurada para recopilar información básica del cliente, identificar sus necesidades y generar automáticamente una propuesta preliminar con apoyo de IA (Microsoft Copilot).

### 2. Tipos de Usuarios

| Rol                  | Descripción  | Nivel de Acceso |
| :------------------: | :----------: | :---------: |
| Asesor comercial     | Usa el bot para atender prospectos, registrar datos y generar propuestas.   | Interacción completa con GlobalBot. |
| Director de ventas   | Supervisa el estado de las propuestas generadas por el equipo.              | Acceso a reportes y validación.     |
| Técnico de TI        | Administra la configuración del bot dentro de Teams y resuelve incidencias. | Acceso al panel de administración en Microsoft 365. |

### 3. Acceso a GlobalBot

1. Abre Microsoft Teams en tu equipo o navegador.

2. En el panel lateral izquierdo, selecciona “Aplicaciones”.

3. Busca “GlobalBot v2” en el catálogo interno o canal asignado por tu organización.

4. Haz clic en “Agregar” o “Abrir chat”.

### 4. Uso paso a paso
#### Paso 1: Iniciar la conversación
Al abrir el chat, el bot te dará la bienvenida con un mensaje:
> “¡Hola! Soy GlobalBot. ¿Puedo ayudarte con una cotización o precalificación?”
>
Responde con “Sí” o selecciona la opción sugerida “Iniciar precalificación”.
#### Paso 2: Captura de datos básicos
El bot pedirá información del cliente potencial:

- Nombre completo
- Empresa
- Correo electrónico
- Teléfono (opcional)

#### Paso 3: Identificación de la necesidad
GlobalBot mostrará una lista de productos o servicios disponibles (ej. seguros empresariales, consultoría, automatización).
Selecciona el tipo de servicio o escribe el nombre directamente.

#### Paso 4: Rango de presupuesto
El bot solicitará que ingreses un valor o rango estimado de presupuesto.
Puedes escribirlo en formato libre, por ejemplo:
> “Entre 5 y 10 millones de pesos”
>

#### Paso 5: Generación automática de propuesta
El bot procesará la información y llamará a la API de Copilot para generar una propuesta inicial.
Durante este proceso verás un mensaje como:
> “Un momento por favor, estoy generando tu propuesta…”
>
Tras unos segundos, recibirás un resumen con:
- Caso similar encontrado
- Solución aplicada
- Resultados obtenidos
- Cotización aproximada

#### Paso 6: Confirmación y retroalimentación
Finalmente, el bot te pedirá una calificación de la experiencia con opciones como:

⭐ Muy satisfactoria | 🙂 Satisfactoria | 😐 Regular | 😕 Insatisfactoria

También puedes dejar un comentario libre para el equipo de Global MVM.

### 5. Ejemplo de flujo completo
```
Bot: ¡Hola! Soy GlobalBot, ¿puedo ayudarte con una cotización o precalificación?
Usuario: Sí, necesito una cotización.
Bot: Perfecto, ¿cuál es tu nombre completo?
Usuario: Ana Torres
Bot: Gracias Ana, ¿de qué empresa nos contactas?
Usuario: Seguros VidaPlus
Bot: ¿Podrías dejarme un correo de contacto?
Usuario: ana.torres@vidaplus.com
Bot: ¿Qué tipo de servicio buscas?
Usuario: Seguro empresarial
Bot: ¿Qué rango de presupuesto manejas?
Usuario: 8 a 10 millones
Bot: Un momento… generando tu propuesta 🔄
(Breve pausa)
Bot: Aquí tienes tu propuesta basada en casos anteriores. 
[Resumen de caso + cotización]
Bot: ¿Te resultó útil esta experiencia?

```

### 6. Recomendaciones de uso
- Utiliza Teams actualizado para evitar errores de compatibilidad.
- Mantén conexión estable a Internet.
- Evita escribir abreviaturas o caracteres especiales en los datos de contacto.
- Si el bot no responde, contacta al Técnico TI o revisa permisos del canal.

### 7. Solución de problemas comunes
| Problema                  | Posible Causa  | Solución |
| :------------------: | :----------: | :---------: |
| El bot no aparece en Teams     | No se ha instalado en tu tenant | Pide al Técnico TI que lo publique o lo asigne a tu canal. |
| El bot no genera propuesta   | Falla temporal en la API de Copilot | Espera unos segundos o vuelve a intentarlo.     |
| No se entiende el flujo        | Configuración desactualizada | Notificar al área técnica. |
| Error en datos de cliente        | Campos incompletos o formato incorrecto | Revisar y repetir conversación. |

### 8. Contacto de soporte
- Correo soporte técnico: soporte@globalmvm.com
- Canal interno de Teams: #soporte-globalbot
- Horario de atención: Lunes a viernes, 8:00 a.m. – 5:00 p.m.
---

##  Despliegue
  

---

##  Plan de Negocios



## 1. Público Objetivo

### Dirigido a
- Empresas medianas y grandes.
- Equipos comerciales B2B.
- Organizaciones que usan Microsoft 365 y Teams.

### Perfil del cliente
- Gerentes comerciales.
- Líderes de ventas.
- Departamentos de TI.



## 2. Propuesta de Valor

### Mensaje central
"Tu primer filtro comercial integrado directamente en Teams."

### Beneficios
- Atención inmediata a prospectos.
- Precalificación automática mediante IA.
- Reducción de tiempos en elaboración de propuestas.
- Operación sin abandonar Microsoft Teams.



## 3. Estrategia de Marketing

### Objetivo
Posicionar el producto y captar los primeros clientes piloto.

### Estrategias
- Campañas B2B en LinkedIn.
- Envíos segmentados de correo.
- Webinars y demostraciones.
- Pruebas piloto gratuitas.
- Alianzas con partners de Microsoft.
- Publicaciones de contenido sobre IA aplicada a ventas.



## 4. Estrategia de Ventas

### Modelo de negocio
Software como Servicio (SaaS).

### Planes de suscripción

| Plan | Precio mensual | Descripción |
|------|----------------|-------------|
| Básico | 250.000 COP | Flujos estándar, integración en Teams, generación básica de propuestas |
| Empresarial | 600.000 COP | Personalización avanzada, reportes, soporte prioritario, integraciones adicionales |

### Proceso comercial
1. Captación por campañas o referidos.
2. Demostración personalizada.
3. Prueba piloto gratuita (1 mes).
4. Conversión al plan de pago.



## 5. Presupuesto Pre-Operación

Costos proyectados para la fase de desarrollo y validación del MVP.

| Rubro | Total (COP) |
|-------|-------------|
| Personal simbólico | 4.000.000 |
| Equipos y hosting | 3.500.000 |
| Software y APIs | 1.000.000 |
| Materiales y diseño | 500.000 |
| Servicios técnicos | 1.000.000 |
| Validaciones y pruebas | 500.000 |
| Total general | 10.500.000 |

Notas:  
- Las licencias Microsoft no se incluyen porque la organización las provee.  
- El personal se considera simbólico por tratarse de un proyecto académico.



## 6. Costos de Operación

### Costos fijos mensuales
- Hosting y mantenimiento: 150.000  
- Dominio web: 50.000  
- Soporte técnico: 200.000  
- Marketing digital: 250.000  

Total fijo mensual: 650.000 COP

### Costos variables por cliente
- Personalización y soporte: 80.000  
- Consumo de API de IA: 70.000  
- Documentación y entrega: 30.000  

Total variable por cliente: 180.000 COP



## 7. Proyección Financiera (Año 1)

| Mes | Clientes estimados | Ingresos (COP) | Egresos (COP) | Balance (COP) |
|-----|--------------------|----------------|----------------|----------------|
| 1 | 1 (piloto) | 0 | 650.000 | -650.000 |
| 2 | 2 | 500.000 | 1.010.000 | -510.000 |
| 3 | 3 | 750.000 | 1.190.000 | -440.000 |
| 4 | 4 | 1.000.000 | 1.370.000 | -370.000 |
| 5 | 5 | 1.250.000 | 1.550.000 | -300.000 |
| 6 | 6 | 1.500.000 | 1.730.000 | -230.000 |
| 7 | 8 | 2.000.000 | 2.090.000 | -90.000 |
| 8 | 10 | 2.500.000 | 2.450.000 | 50.000 |
| 9 | 12 | 3.000.000 | 2.810.000 | 190.000 |
| 10 | 15 | 3.750.000 | 3.170.000 | 580.000 |
| 11 | 18 | 4.500.000 | 3.530.000 | 970.000 |
| 12 | 20 | 5.000.000 | 3.890.000 | 1.110.000 |

Punto de equilibrio: mes 8  
Resultado estimado del primer año: 260.000 COP



## 8. Necesidades de Financiamiento

### Monto total requerido
3.000.000 COP

### Distribución
- Integración con API de IA: 1.000.000  
- Hosting y despliegue inicial: 500.000  
- Marketing inicial: 800.000  
- Validaciones y pruebas piloto: 700.000  



## 9. Conclusión

- El proyecto es viable y sostenible.  
- El punto de equilibrio se alcanza en el mes 8 con 10 clientes activos.  
- El modelo SaaS permite escalar con bajos costos fijos.  
- La integración con Teams facilita la adopción por parte de los equipos comerciales.


### Diferencias entre Plan Básico y Plan Empresarial

| Característica | Plan Básico | Plan Empresarial |
|----------------|-------------|------------------|
| Integración con Teams | Sí | Sí |
| Flujos conversacionales | Predefinidos | Personalizables |
| Propuestas generadas | Plantilla estándar | Personalización avanzada |
| Soporte | Correo (48-72h) | Prioritario |
| Reportes | No | Sí |
| Integraciones con CRM | No | Sí (bajo solicitud) |



---

##  Desarrollo del Producto Final 


---

## 📎 Anexos


---

 
