# Guía Completa de Prompt Engineering 


## 3. Patrones de Prompting

### 3.1 Rol + Tarea + Requisitos
**Definición:** Este patrón estructural combina la asignación de un rol específico, la definición clara de la tarea a realizar y la especificación de requisitos o restricciones que deben cumplirse.

**Ejemplo básico:**
```
Actúa como [rol].
Tu tarea es [tarea].
Debes cumplir [restricciones]

```


**Ejemplo enriquecido:**
```
Rol: Actúa como un consultor de transformación digital con 15 años de experiencia ayudando empresas tradicionales a migrar sus operaciones al entorno digital.

Tarea: Analiza el siguiente caso de una empresa textil familiar que quiere digitalizar sus procesos y recomienda un plan de acción a 12 meses.

Requisitos:

- El plan debe incluir 4 fases claramente definidas
- Cada fase debe tener objetivos medibles y plazos específicos
- Considera un presupuesto máximo de $50,000 para el primer año
- Identifica los riesgos principales y estrategias de mitigación
- Propón 3 KPIs para evaluar el éxito de la transformación
- El tono debe ser profesional pero accesible para directivos no técnicos
- La extensión total no debe superar las 800 palabras
```


### 3.2 Chain of Thought Simplificado
**Definición:** Esta variación del razonamiento guiado simplifica el proceso de pensamiento en pasos discretos y claros, facilitando que el modelo muestre su razonamiento de manera estructurada.

**Ejemplo básico:**
```
Enumera en 3 pasos tu razonamiento.
```

**Ejemplo enriquecido:**
```
Problema: ¿Cuál es el ROI estimado de implementar un sistema CRM para una empresa de servicios B2B con 50 empleados y facturación anual de $2 millones?

Instrucciones de razonamiento:

Paso 1: Identifica los costos principales de implementación del CRM (software, formación, migración de datos)
Paso 2: Estima los beneficios potenciales (mejora en retención de clientes, aumento de ventas, eficiencia operativa)
Paso 3: Calcula el ROI comparando costos y beneficios a 3 años

Para cada paso, muestra tus cálculos y suposiciones claramente antes de llegar al resultado final.
```


### 3.3 Creador + Crítico
**Definición:** Este patrón divide la tarea en dos fases: una primera de generación creativa y una segunda de evaluación crítica, permitiendo al modelo actuar como ambos roles de manera secuencial.

**Ejemplo básico:**
```
Genera 5 ideas y luego evalúalas.
```


**Ejemplo enriquecido:**
```
Tarea: Desarrollar conceptos para una nueva aplicación móvil que ayude a personas mayores a mantenerse conectadas con sus familias.

Fase 1: Creador
Genera 5 conceptos distintos de aplicaciones, cada uno con:

- Un nombre sugerido
- Una descripción breve (máximo 50 palabras)
- 3 funcionalidades principales
- Un modelo de monetización básico

Fase 2: Crítico
Evalúa cada uno de los 5 conceptos según los siguientes criterios:

- Viabilidad técnica (escala 1-5)
- Potencial de mercado (escala 1-5)
- Diferenciación respecto a competidores (escala 1-5)
- Alineación con el público objetivo (escala 1-5)

Concluye identificando el concepto más prometedor y justificando tu elección.
```


### 3.4 Persona + Ejemplos + Objetivo
**Definición:** Este patrón combina la definición de una persona específica, la provisión de ejemplos que ilustran el estilo deseado y la clarificación del objetivo final que se busca alcanzar.

**Ejemplo básico:**
```
Imita mi estilo basado en estos ejemplos…
```

**Ejemplo enriquecido:**

```
Persona: Eres un especialista en comunicación científica que trabaja para una revista de divulgación. Tu estilo se caracteriza por ser accesible pero riguroso, utilizando analogías cotidianas para explicar conceptos complejos sin perder precisión.

Ejemplos de tu estilo:
"El ADN es como un libro de recetas gigante que contiene todas las instrucciones para construir y mantener un organismo. Cada gen es una receta específica que dice cómo hacer una proteína particular, de la misma manera que una receta de cocina dice cómo hacer un pastel."

"La fotosíntesis es como una tiny fábrica solar que las plantas utilizan para convertir la luz del sol en energía. Al igual que los paneles solares transforman la luz en electricidad, las plantas transforman la luz en azúcares que les sirven de alimento."

Objetivo: Explica el concepto de "inteligencia artificial" siguiendo este estilo, dirigiéndote a un público adulto sin conocimientos técnicos. Tu explicación debe:

- Tener entre 150-200 palabras
- Incluir al menos dos analogías diferentes
- Mencionar un ejemplo práctico de aplicación
- Evitar simplificaciones excesivas que comprometan la precisión
```


### 3.5 Planificador → Ejecutor
**Definición:** Este patrón establece una secuencia de dos fases donde primero se elabora un plan detallado y luego se procede a su ejecución, permitiendo la validación del plan antes de implementarlo.

**Ejemplo básico:**
```
1. Haz un plan.
2. Espera mi confirmación.
```


**Ejemplo enriquecido:**
```
Tarea: Crear contenido para un blog sobre nutrición deportiva dirigido a atletas amateurs.

Fase 1: Planificador
Elabora un plan de contenido para el próximo trimestre que incluya:

- 5 temas principales para artículos
- Un calendario de publicación (frecuencia: 1 artículo por semana)
- Formatos sugeridos para cada tema (artículo, infografía, video, etc.)
- Palabras clave objetivo para SEO
- Ideas para 3 series de posts relacionados

Presenta este plan en formato tabla con columnas: Semana, Título principal, Formato, Palabras clave, Notas de implementación.

Fase 2: Espera confirmación
No procedas a crear el contenido hasta recibir aprobación del plan. Una vez confirmado:

- Elabora completamente el primer artículo del plan
- Incluye un título atractivo, introducción, 3-4 secciones principales y conclusión
- Añade 3 sugerencias de imágenes o elementos visuales
- Propón 2 llamadas a la acción para el final del artículo
```


### 3.6 Conversión Estructural
**Definición:** Este patrón se enfoca en transformar la estructura de la información sin alterar necesariamente su contenido, cambiando el formato de presentación para adaptarlo a diferentes propósitos.

**Ejemplo básico:**
```
Convierte este texto en una tabla.
``

**Ejemplo enriquecido:**
```
Tarea: Transforma el siguiente artículo sobre beneficios del ejercicio físico en múltiples formatos estructurales.

Texto original:
"[Insertar aquí un artículo de 500 palabras sobre los beneficios del ejercicio físico, cubriendo aspectos como salud cardiovascular, mental, ósea, etc.]"

Conversiones requeridas:

Tabla comparativa:
- Columna 1: Tipo de beneficio (cardiovascular, mental, óseo, etc.)
- Columna 2: Efectos principales
- Columna 3: Tipos de ejercicio recomendados
- Columna 4: Frecuencia sugerida

Infografía en texto:

- Título principal
- 5 datos clave con iconos representativos (usar emojis o texto)
- 3 recomendaciones prácticas
- Fuente de información

Guía rápida en viñetas:
- Máximo 10 puntos
- Cada punto con máximo 15 palabras
- Enfocada en beneficios medibles a corto plazo

Preguntas y respuestas:
- 5 preguntas comunes sobre ejercicio y beneficios
- Respuestas concisas pero informativas (máximo 50 palabras cada una)
```
