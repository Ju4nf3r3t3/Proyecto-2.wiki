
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
.

---

##  Desarrollo del Producto Final 


---

## 📎 Anexos


---

 
