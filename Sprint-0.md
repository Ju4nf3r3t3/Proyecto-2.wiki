## Determinación de Necesidades
### Requisitos Funcionales

Para identificar los requisitos funcionales del sistema, realizamos un proceso de elicitación empleando diversas técnicas, con el objetivo de entender a profundidad el reto planteado por Global MVM:

Análisis documental: Se revisó en detalle la presentación entregada por el cliente, en donde se describe el reto tecnológico, los componentes funcionales y los entregables esperados.

Revisión de casos similares: Se analizaron soluciones existentes en el mercado para obtener referencias técnicas y de experiencia de usuario.

Lluvia de ideas: El equipo sostuvo sesiones internas para mapear funcionalidades potenciales del MVP y discutir su viabilidad.

Taller de interpretación del reto: Ejercicio interno para descomponer el reto en tareas pequeñas, funcionales y técnicas.

Lectura cruzada en equipo: Cada integrante revisó la presentación del reto para asegurar una comprensión compartida.

### Exploración de antecedentes

Se identificaron tres soluciones similares que ofrecen funcionalidades relacionadas con el reto planteado por Global MVM, aunque ninguna cumple con todos los requerimientos del proyecto.

ChatGPT: Permite subir archivos y hacer preguntas sobre ellos mediante IA conversacional.

![ChatGPT](https://github.com/Ju4nf3r3t3/Proyecto-2/blob/main/imagenes/Captura%20de%20pantalla%202025-08-06%20111439.png)

[ChatGPT](https://chatgpt.com)

Typebot: Plataforma de diseño de flujos conversacionales con integración a datos externos como Notion, Google Sheets o APIs. Permite formular preguntas y captar información del usuario, pero no tiene capacidades semánticas profundas ni genera propuestas personalizadas a partir de documentos.

![Typebot](https://github.com/Ju4nf3r3t3/Proyecto-2/blob/main/imagenes/Captura%20de%20pantalla%202025-08-06%20105549.png)

[Typebot](https://app.typebot.io/onboarding?callbackUrl=https%3A%2F%2Fapp.typebot.io%2Ftypebots%3F)

IBM Watson Assistant: Herramienta robusta para crear asistentes virtuales con procesamiento de lenguaje natural, integración avanzada y despliegue en múltiples canales. Sin embargo, su complejidad, costo y curva de aprendizaje la hacen poco adecuada para un MVP ágil como el que se busca en este reto.

![IBM Watson Assistant](https://github.com/Ju4nf3r3t3/Proyecto-2/blob/main/imagenes/Captura%20de%20pantalla%202025-08-06%20110236.png)

[IBM Watson Assistant](https://www.ibm.com/products/watsonx-assistant)

## Diseño de la Arquitectura
### Alcance
El MVP incluirá las siguientes funcionalidades:

1. Un chatbot web embebido accesible mediante un link, sin necesidad de login o instalación.

2. Interfaz conversacional con preguntas para identificar:

   - Sector/industria

   - Problema a resolver

   - Tipo de solución esperada

3. Generación automática de un prompt estructurado a partir de las respuestas.

4. Envío del prompt y documentos PDF históricos a la API de DeepSeek para generación de propuestas.

5. Presentación al usuario final de una propuesta personalizada que incluya:

   - Caso similar encontrado

   - Descripción del reto

   - Solución aplicada

   - Resultados

   - Cotización aproximada

6. Acceso de equipo comercial a estas propuestas vía interfaz web.

### Dimensiones del sistema y Requisitos No funcionales
#### Dimensiones:

| **Dimensión**                          | **Valor Estimado**  | **Justificación** |
|---------------------|------------------------------|--------------------------|
| Usuarios concurrentes                  |         5-10        | Uso inicial limitado por equipo comercial y pocos clientes simultáneos.|
| Usuarios únicos por día                |          50         | En etapa MVP, tráfico bajo.           |
| Solicitudes al backend por segundo     |       <= 2 rps      | Cada conversación genera pocas solicitudes (1-2 consultas principales por usuario).    |
| Tamaño de PDF promedio                 |        2-5 MB       | Proyectos previos en formato PDF con detalles técnicos.         |
| Tiempo de respuesta aceptable          |    <= 5 segundos    | La generación de propuestas vía DeepSeek puede demorar, pero se espera mantenerlo en tiempo aceptable para no romper la experiencia conversacional.|

#### Requisitos No Funcionales:

Seguridad: No se almacena información sensible del usuario. HTTPS obligatorio. API Key segura para DeepSeek.

Escalabilidad: Infraestructura desplegable fácilmente en cloud (ej. Railway, Render o AWS Lambda). Contenedores sugeridos para escalar backend.

Usabilidad: Interfaz limpia y simple, el usuario no debe sentirse que está "llenando un formulario". Conversación amigable y fluida.

Accesibilidad: Compatible con lectores de pantalla. Buen contraste y navegación mediante teclado.

Mantenibilidad: Código modular en Python, backend desacoplado del frontend (microfrontend o embebido).

Disponibilidad: 99.5% de disponibilidad. No es misión crítica, pero debe estar en línea durante horas laborales.

### Modelado del Dominio
#### Entidades:
Cliente: Usuario anónimo que interactúa con el chatbot para plantear su necesidad.

Conversación: Registro temporal de la interacción del cliente con el chatbot. Contiene las respuestas clave.

Prompt: Texto estructurado generado automáticamente a partir de las respuestas del cliente.

Propuesta: Resultado generado por DeepSeek en respuesta al prompt. Incluye caso similar, solución, resultados y cotización.

DocumentoHistorico: PDF previamente cargado por Global MVM que sirve como base para la generación de propuestas.

#### Diagrama de Clases:

![Diagrama Clases P2](https://github.com/user-attachments/assets/7594d20b-4253-4f6a-9229-7e2f91deac33)

### Descripción de los componentes del sistema
| **Componente**                          | **Descripción**  | **Tecnología (aún no definida)** |
|---------------------|------------------------------|--------------------------|
| Frontend Web                                       | Página que integra el chatbot y muestra la propuesta generada al usuario. | Typebot (embebido en HTML), o alternativa ligera como Streamlit si se requiere más control. |
| Agente Conversacional                              | Define y administra el flujo de conversación con el usuario. Convierte respuestas en un prompt estructurado.| Typebot logic o flujo programado en Python usando LangChain           |
| Backend API                                        | Recibe los datos de la conversación, arma el prompt, llama a DeepSeek, guarda y devuelve la propuesta. | FastAPI (Python) |
| Módulo de integración con DeepSeek                 | Cliente API que envía el prompt y documentos para obtener la propuesta generada.| Wrapper en Python, vía HTTP usando httpx o requests.         |
| Gestor de Documentos                               | Interfaz para que Global MVM cargue y mantenga PDFs históricos de proyectos. | Web admin o carpeta organizada en S3 / Cloud Storage. Para MVP, puede ser estática. |
| Base de Datos                                      | Almacena las conversaciones, prompts y propuestas generadas. | PostgreSQL (recomendada por su estructura relacional y compatibilidad con Python/ORMs) |
| Servicio de Almacenamiento de Documentos           | Guarda los PDFs usados para alimentar el modelo de DeepSeek. | Amazon S3, Google Cloud Storage, o incluso disco local si es MVP local. |

### Diagrama de Componentes
![Diagrama Componentes P2](https://github.com/user-attachments/assets/701bfd55-b635-4fd9-8358-4e48e9630ccb)


## Diseño de Interfaces
[Mockup](https://www.figma.com/proto/Ov1EJxCwfrBkLRpMvlsh0l/Sin-t%C3%ADtulo?page-id=0%3A1&node-id=9-58&p=f&viewport=-1727%2C512%2C0.95&t=a9p8EBS2AAgYno7r-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=9%3A58)
