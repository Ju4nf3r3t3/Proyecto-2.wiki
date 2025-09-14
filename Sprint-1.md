## 1. Resumen Ejecutivo

### Descripción del negocio:
#### Historia

Global MVM identificó que los procesos manuales de negociación no eran escalables. Con la adopción de Microsoft Teams como hub de colaboración, se decidió llevar el chatbot a este entorno, aprovechando Copilot como motor IA nativo.

#### Misión

Optimizar la interacción comercial inicial directamente en los canales de trabajo de los clientes, con IA integrada y accesible desde Teams.

#### Visión

Convertirnos en la solución líder de precalificación comercial integrada a entornos colaborativos empresariales como Microsoft Teams.

#### Propuesta de valor
- Respuesta inmediata a clientes.  
- Filtrado y clasificación de leads para equipos comerciales.  
- Personalización en la interacción mediante IA.

### Fundadores / Equipo de Gestión:
- Juan Castellanos – Arquitecto
- Luis Moreno – Programador  
- Juan Romero – Scrum Master  
- Vladlen Shatunov – Tester
- Carlos Diaz - Diseñador de Producto

### Productos / Servicios:
- Chatbot conversacional en Microsoft Teams: interactúa con clientes en su canal de trabajo.
- Precalificación de leads automatizada: preguntas clave para identificar necesidades.
- Generación de propuestas iniciales con Copilot: usando información histórica y la integración de Microsoft 365.
- Soporte al equipo comercial: acceso a las propuestas generadas desde Teams.

### Mercado Objetivo:
- Empresas medianas y grandes que usan Microsoft 365.
- Directores comerciales y de TI.
- Equipos de ventas B2B con alto volumen de leads.

### Competencia:
- Bots genéricos en Teams.
- Chatbots externos.
- Soluciones internas.

### Objetivos:

#### Corto plazo (3-6 meses):
- Desplegar el MVP en Microsoft Teams.
- Validar con clientes piloto.
- Obtener métricas de adopción y satisfacción.

#### Largo plazo (2-3 años):
- Ser la solución líder en Microsoft 365.
- Integración con CRMs.
- Escalar a otros entornos.


## 2. Descripción del Negocio:

### Historia y antecedentes:
Global MVM identificó que los procesos manuales de negociación no eran escalables. Con la adopción de Microsoft Teams como hub de colaboración, se decidió llevar el chatbot a este entorno, aprovechando Copilot como motor IA nativo.

### Misión:
Optimizar la interacción comercial inicial directamente en los canales de trabajo de los clientes, con IA integrada y accesible desde Teams.

### Visión:
Convertirnos en la solución líder de precalificación comercial integrada a entornos colaborativos empresariales como Microsoft Teams

### Valores:
innovación, transparencia, orientación al cliente, agilidad, calidad

## 3. Análisis del Mercado:


### Investigación de mercado:
Microsoft Teams ya supera los 320 millones de usuarios activos mensuales (2024). La adopción de Copilot en el ecosistema Microsoft abre una nueva ola de productividad e integración de IA.

### Segmentación:
Empresas que ya usan Microsoft 365 y Teams como plataforma principal de trabajo.
Equipos comerciales que buscan eficiencia sin cambiar de entorno de colaboración.

### Clientes objetivo:
Directores comerciales y de TI en empresas B2B.
Organizaciones medianas y grandes con fuerte presencia en Microsoft 365.

### Análisis de competencia:
#### Bots genéricos en Teams
- Fortaleza: disponibles en el ecosistema Microsoft.
- Debilidad: poca personalización, no orientados a ventas B2B.

#### Plataformas externas
- Fortaleza: soluciones probadas con integración CRM.
- Debilidad: requieren salir de Teams, generan fricción.

#### Soluciones internas
- Fortaleza: personalización total.
- Debilidad: alto costo y mantenimiento.

## 4. Producto o Servicio:

### Descripción:
Un chatbot basado en IA que:
- Atiende clientes en tiempo real.  
- Realiza preguntas clave para precalificar.  
- Conecta con bases de datos y APIs para validar información.

### Propuesta de valor:
Automatización de la primera interacción comercial, reduciendo tiempos y asegurando que los leads calificados lleguen al equipo de ventas.

### Ciclo de vida del producto:
1. MVP – Chatbot básico con flujos predefinidos.  
2. Versión Beta – Integración con APIs de CRM.  
3. Versión Escalable – Chatbot con aprendizaje automático y personalización avanzada.

## 5. Implementación:

### Cronograma (Sprint 1):
- Semana 6: Diseño de backlog y arquitectura.  
- Semana 7: Desarrollo del MVP V1 (flujos conversacionales básicos).  
- Semana 8: Pruebas funcionales y reporte de bugs.  
- Semana 9: Entrega del sprint.

### Hitos clave:
- Backlog inicial creado.   
- Pruebas ejecutadas e informes de errores.  
- Primera versión del plan de negocios subida a la wiki.

### Recursos necesarios:
#### Recursos Humanos
- Equipo actual: arquitecto, programador, Scrum Master, tester, diseñador.
- Refuerzos:
   - Especialista en Microsoft Graph API y Copilot Studio.
   - Comercial para gestión de pilotos con clientes.

#### Recursos Técnicos
- Licencias Microsoft 365 Business.
- Acceso a Copilot Studio y herramientas de desarrollo en Teams.
- Servidor en la nube.
- Base de datos SQL para registros.

#### Recursos Financieros
- Licencias y suscripciones Microsoft.
- Infraestructura en la nube.
- Marketing y adquisición de clientes.

## 6. Casos de Prueba:

### CU1 – Mensaje de bienvenida del chatbot
**Relacionado con:** HU3  
**Actores:** Usuario (cliente), Chatbot  
**Precondiciones:** El usuario abre el chatbot desde Teams o enlace.  
**Flujo principal:**  
1. El usuario inicia la interacción.  
2. El chatbot despliega un mensaje de bienvenida.  
3. Se presenta una breve explicación del propósito y las opciones disponibles.   


### CU2 – Consentimiento informado de uso de datos
**Relacionado con:** HU4  
**Actores:** Usuario, Chatbot  
**Precondiciones:** El chatbot ha saludado y va a empezar la precalificación.  
**Flujo principal:**  
1. El chatbot solicita al usuario aceptar el consentimiento de uso de datos.  
2. El usuario acepta o rechaza.  
3. Si acepta, el flujo continúa.  
**Postcondición:** El sistema guarda la aceptación en la BD.  
**Excepciones:** Si el usuario rechaza → finalizar la conversación con mensaje de cierre.  


### CU3 – Descripción del problema
**Relacionado con:** HU6  
**Actores:** Usuario, Chatbot  
**Precondiciones:** El usuario aceptó el consentimiento.  
**Flujo principal:**  
1. El chatbot pide describir brevemente el problema o necesidad.  
2. El usuario escribe una descripción libre.  
3. El sistema guarda la información.  
**Postcondición:** El lead contiene campo de descripción para posterior análisis.  


### CU4 – Generación y consulta a la API de Copilot
**Relacionado con:** HU9, HU10  
**Actores:** Chatbot, API Copilot

**Flujo principal:**  
1. El chatbot construye un prompt a partir de las respuestas del usuario.  
2. Se envía la consulta a la API de Copilot.  
3. Copilot devuelve una propuesta inicial de solución.  
**Postcondición:** El resultado queda disponible para mostrar al usuario o comercial.  
**Excepciones:** Fallo de conexión → mostrar mensaje de error y opción de reintentar.  


### CU5 – Generación y presentación de propuesta
**Relacionado con:** HU12, HU13, HU14  
**Actores:** Chatbot, Usuario, Equipo comercial  
**Flujo principal:**  
1. El bot genera una cotización estimada.  
2. Muestra la propuesta al usuario en el chat.  
3. El usuario puede descargarla en PDF.  
**Postcondición:** El documento queda en poder del cliente y registrado.  
**Excepciones:** Error en generación → mostrar fallback de “nuestro equipo lo contactará”.  

## 7. Calidad del Software:

### Estándares de nombramiento:


### Análisis estático de código:


### Estrategia de ramas:

## 8. Evidencias del Sprint 1:
![WhatsApp Image 2025-09-13 at 11 47 22 PM](https://github.com/user-attachments/assets/226d1ce4-7f1a-4c07-b289-06dbb157ee06)
![WhatsApp Image 2025-09-13 at 11 47 22 PM (1)](https://github.com/user-attachments/assets/55854647-f79e-43ba-bd0d-6d7b5a3e70ea)
![WhatsApp Image 2025-09-13 at 11 47 22 PM (2)](https://github.com/user-attachments/assets/981d6158-8b1e-4dbc-8be5-b45c94cfbea6)
![WhatsApp Image 2025-09-13 at 11 47 22 PM (3)](https://github.com/user-attachments/assets/2668a10c-7314-438a-b043-f7d2e4276a68)
![WhatsApp Image 2025-09-13 at 11 47 22 PM (4)](https://github.com/user-attachments/assets/f7788816-1b28-48a8-8289-3d09bfc11382)
![WhatsApp Image 2025-09-13 at 11 47 23 PM](https://github.com/user-attachments/assets/d0f2a94c-b193-4ee8-85b9-08c3f410ac55)
![WhatsApp Image 2025-09-13 at 11 49 11 PM](https://github.com/user-attachments/assets/94f94908-00d9-4ec1-9cc2-12ca8f775dfc)

