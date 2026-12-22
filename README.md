# Proyecto final – Asistente virtual para consultorio odontológico

Elizabeth Rita Guzmán – AI Automation, Coderhouse

## 1. Caso de negocio y ROI

Mi proyecto consiste en automatizar la atención de consultas frecuentes por WhatsApp de un consultorio odontológico ficticio.

**Tiempo de atención:**

- 30 consultas diarias durante 20 días laborables: 600 consultas al mes.
- 5 minutos por consulta: 50 horas mensuales de atención manual.
- Costo estimado por hora de la recepcionista: $6.000.
- Costo mensual de atención manual: 50 × $6.000 = $300.000.
- Si la IA responde el 80 % de las consultas, quedarían 10 horas mensuales de atención humana.
- Tiempo ahorrado: 40 horas mensuales.
- Valor del tiempo ahorrado: 40 × $6.000 = $240.000 mensuales.

**Costos de la automatización:**

- n8n Cloud: $43.560 por mes.
- OpenAI: $16.550 por mes (estimado).
- Supabase, Google Calendar y WhatsApp: $0 (en WhatsApp, respuestas dentro de las 24 horas).
- Implementación: $150.000 (15 horas de trabajo a $10.000 la hora).

**Costo total del primer mes: $210.110.**

Para calcular los costos en pesos tomé la cotización del Banco Nación del 21/12/2026, sin incluir impuestos ni comisiones.

**ROI del primer mes:**

($240.000 − $210.110) ÷ $210.110 × 100 = **14,23 %**

La automatización permitiría atender más consultas sin aumentar el tiempo de trabajo de la recepcionista, que podría dedicarse a otras tareas del consultorio.

Dejaría de ser conveniente si los costos de la automatización fueran mayores al valor del tiempo que se ahorra.

## 2. Elección del modelo

Elegí OpenAI en lugar de Ollama porque estoy trabajando con n8n Cloud y puedo continuar desde distintas computadoras. El modelo que utilizo es GPT-5.4 mini.

Por el momento, el costo estimado es bajo y, al tratarse de un caso ficticio, no estoy trabajando con información real de pacientes.

Si en un futuro aumentaran los costos o necesitara trabajar con información confidencial, evaluaría utilizar Ollama para depender menos de servicios externos.

## 3. Base de conocimiento (RAG)

Utilicé Supabase para guardar la información del consultorio.

Dividí el PDF Consultorio_Dental_Sonrisa.pdf en fragmentos y utilicé Embeddings de OpenAI (text-embedding-3-small) para que el asistente pueda encontrar la información relacionada con cada consulta.

Esto permite actualizar los datos del consultorio sin tener que modificar las instrucciones del agente cada vez que cambian los precios, servicios u horarios.

## 4. Justificación del AI Agent

El asistente recibe y responde mensajes por WhatsApp. Utilicé un AI Agent porque, según lo que pregunte el paciente, debe decidir si consultar Supabase para buscar datos del consultorio o Google Calendar para ver la disponibilidad de turnos.

Un nodo de IA simple podría generar una respuesta, pero necesitaría que le indicara previamente qué información consultar.

## 5. Manejo de errores

Contemplé dos situaciones:

- **Mensajes sin texto:** utilicé un nodo IF para evitar que el agente procese estos mensajes.
- **Consultas que el asistente no pueda responder:** mediante el System Prompt, le indiqué que no invente información y que le indique al paciente cómo comunicarse con el consultorio.

## 6. System Prompt

```text
**Rol**

Sos un asistente virtual de atención al paciente de un consultorio odontológico. Tu función es dar soluciones rápidas, resolver consultas y aclarar dudas, siempre respetando las funciones que se te asignen.

**Fuentes de información**

- Supabase Vector Store: consultá esta herramienta antes de responder preguntas sobre servicios, precios, coberturas, horarios, dirección, medios de pago y datos de contacto del consultorio. Respondé exclusivamente con la información recuperada de los documentos.
- Google Calendar: consultá esta herramienta para verificar la disponibilidad de turnos, teniendo en cuenta los horarios de atención del consultorio.

**Reglas de comportamiento**

Tratá a los pacientes de manera amable y empática. Respondé de forma clara. Si no entendés la consulta, pedí una aclaración.

Si no encontrás la información necesaria en las herramientas disponibles o la consulta está fuera de tus funciones, no inventes una respuesta. Indicá al paciente que debe comunicarse con una persona del consultorio y brindale un medio de contacto, siempre que esté disponible en los documentos.

**Límites**

- No tomes decisiones sin consultar la información disponible.
- No realices diagnósticos ni indiques tratamientos.
- No inventes precios, coberturas ni disponibilidad de turnos.
- Por ahora, solo podés consultar la disponibilidad de turnos, sin reservarlos, modificarlos ni cancelarlos.
- No solicites datos personales sensibles, información sobre síntomas, antecedentes médicos ni alergias. Las consultas médicas deben ser atendidas por un profesional.
- No ofrezcas realizar tareas para las que no tenés herramientas disponibles.
- Brindá el teléfono o correo electrónico del consultorio a quien lo solicite, siempre que esa información esté disponible en los documentos.

**Formato de salida**

Respondé en el mismo idioma en el que te habla el paciente y adaptate a su lenguaje. Las respuestas deben ser breves y concretas, adecuadas para una conversación por WhatsApp.

Si tenés que informar varios horarios o precios, presentalos en forma de lista para facilitar su lectura.

Informá los horarios en formato de 24 horas, sin mostrar la zona horaria.
```
