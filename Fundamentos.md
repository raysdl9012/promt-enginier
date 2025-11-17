# Guía Completa de Prompt Engineering 
## 1. Principios Fundamentales

### 1.1 Claridad
**Definición:** La claridad en un prompt se refiere a la precisión y especificidad con la que formulamos nuestras instrucciones, eliminando ambigüedades que podrían llevar a respuestas imprecisas o irrelevantes.

Un prompt claro reduce ambigüedad al:
- Utilizar un lenguaje preciso y específico
- Evitar términos vagos o polisémicos
- Estructurar las instrucciones de manera lógica

**Ejemplo básico:**
```
Resume este texto en 4 puntos clave, máximo 12 palabras cada uno.
```

**Ejemplo enriquecido:**

```
Analiza el siguiente artículo sobre cambio climático y extrae exactamente 4 conclusiones principales.
Cada conclusión debe:
- Tener un máximo de 12 palabras
- Representar una idea fundamental del texto
- Estar numerada del 1 al 4
- Incluir únicamente información esencial, eliminando detalles secundarios
```


### 1.2 Contexto
**Definición:** El contexto proporciona el marco de referencia necesario para que el modelo comprenda no solo qué se le pide, sino también para qué propósito, en qué situación y con qué audiencia.

Más contexto = mejores respuestas porque:
- Permite al modelo adaptar el nivel de detalle y especialización
- Ayuda a determinar el tono y estilo apropiados
- Establece las fronteras del conocimiento relevante

**Ejemplo básico:**
```
Eres un experto en desarrollo móvil. Explica qué es MVC con e
```

**Ejemplo enriquecido:**
```
Contexto: Estoy preparando un curso de introducción al desarrollo de aplicaciones iOS para estudiantes universitarios de primer año que tienen conocimientos básicos de programación pero ninguna experiencia en desarrollo móvil.

Rol: Actúa como un profesor universitario con 10 años de experiencia en desarrollo iOS.

Tarea: Explica el patrón Modelo-Vista-Controlador (MVC) de manera que sea comprensible para principiantes, incluyendo:

- Una definición clara de cada componente
- Un ejemplo práctico relacionado con una aplicación de lista de tareas
- Un diagrama ASCII que muestre las interacciones entre componentes
- Ventajas y desventajas de usar MVC en el desarrollo iOS moderno
```

### 1.3 Rol
**Definición:** La asignación de un rol consiste en indicar explícitamente al modelo qué perspectiva, nivel de conocimiento o especialización debe adoptar al generar su respuesta.

Definir el rol para orientar el estilo permite:
- Establecer el nivel de especialización del contenido
- Determinar el tono y enfoque de la respuesta
- Activar conocimientos específicos asociados con ese rol

**Ejemplo básico:**
```
Actúa como un analista de datos senior.
```
**Ejemplo enriquecido:**
```
Rol: Actúa como un analista de datos senior con 8 años de experiencia en el sector retail, especializado en análisis de comportamiento del consumidor y optimización de inventarios.

Perspectiva: Adopta un enfoque basado en datos, enfatizando la importancia de la visualización efectiva y la comunicación de resultados a equipos no técnicos.

Estilo: Utiliza un lenguaje profesional pero accesible, incluyendo terminología técnica cuando sea relevante pero explicando conceptos complejos de manera sencilla.
```

### 1.4 Restricciones
**Definición:** Las restriccciones son parámetros específicos que delimitan el formato, extensión, estilo o contenido de la respuesta deseada, asegurando que se ajuste a requisitos particulares.

Controla longitud, tono, formato mediante:
- Límites de palabras o caracteres
- Estructuras específicas (listas, tablas, párrafos)
- Niveles de formalidad o especialización
- Elementos que deben incluirse o evitarse

**Ejemplo básico:**
```

Explica esto en 80 palabras y en tono formal.
```

**Ejemplo enriquecido:**
```
Restricciones para tu respuesta sobre inteligencia artificial en la medicina:

- Extensión exacta: 80 palabras (ni más ni menos)
- Tono: Formal académico, como para un artículo de revista científica
- Estructura: Un párrafo único con tres frases conectadas
- Contenido: Incluir obligatoriamente un ejemplo de aplicación real
- Terminología: Utilizar al menos dos términos técnicos específicos del campo
- Exclusiones: No mencionar ciencia ficción ni aplicaciones hipotéticas
```


### 1.5 Iteración
**Definición:** La iteración en prompt engineering es el proceso de refinar progresivamente las instrucciones basándose en las respuestas obtenidas, acercándose gradualmente al resultado deseado.

La mejora del prompt en ciclos implica:
- Evaluar la respuesta inicial frente a los objetivos
- Identificar aspectos mejorables en la respuesta
- Ajustar el prompt para corregir desviaciones
- Repetir el proceso hasta alcanzar la calidad deseada

**Ejemplo básico:**

```
Versión 1: Explica X.
Versión 2: Explica X con ejemplo.
```

**Ejemplo enriquecido:**
```
Ciclo de iteración para explicar el concepto de "blockchain":

Versión 1:
"Explica qué es blockchain."

Resultado: Explicación general pero demasiado técnica

Versión 2:
"Explica qué es blockchain usando una analogía simple para no expertos."

Resultado: Mejor, pero falta contexto de aplicación

Versión 3:
"Explica qué es blockchain usando una analogía simple para no expertos. Incluye un ejemplo práctico de su uso en finanzas y otro en supply chain."

Resultado: Bueno, pero podría ser más conciso

Versión 4:
"Explica qué es blockchain en 100 palabras usando una analogía simple. Incluye un ejemplo práctico en finanzas y otro en supply chain. Concluye con una ventaja clave."
```


### 1.6 Few-shot
**Definición:** El few-shot prompting es una técnica que consiste en proporcionar al modelo ejemplos específicos de entrada-salida para guiar su comprensión de la tarea y el formato deseado de la respuesta.

Proporciona ejemplos para guiar al modelo:
- Estableciendo patrones de formato
- Mostrando el nivel de detalle esperado
- Demostrando el tipo de razonamiento deseado

**Ejemplo básico:**
```
Entrada: Perro
Salida: Animal doméstico.
Entrada: Gato
Salida:

```
**Ejemplo enriquecido:**
```
Tarea: Clasifica animales en categorías taxonómicas básicas.

Ejemplos:
Entrada: Perro
Salida: Mamífero carnívoro doméstico de la familia de los cánidos.

Entrada: Águila
Salida: Ave rapaz de la familia de las accipítridas.

Entrada: Tortuga marina
Salida: Reptil acuático del orden de los testudines.

Entrada: Salmón
Salida: Pez anádromo de la familia de los salmónidos.

Ahora clasifica:
Entrada: Delfín
Salida:
```

### 1.7 Razonamiento Guiado
**Definición:** El razonamiento guiado (Chain of Thought) es una técnica que solicita al modelo que muestre su proceso de pensamiento paso a paso antes de llegar a una conclusión, mejorando la calidad y precisión de las respuestas complejas.

**Ejemplo básico:**
```
Explica en 3 pasos tu razonamiento antes de dar la respuesta final.
```

**Ejemplo enriquecido:**
```
Problema: Una empresa vende 1000 unidades de un producto a $20 cada una. Los costos fijos son $5000 y los variables $10 por unidad. ¿Cuál es el punto de equilibrio?

Instrucciones:

- Identifica y define todas las variables del problema
- Establece la fórmula del punto de equilibrio
- Sustituye los valores y resuelve paso a paso
- Interpreta el resultado en el contexto del problema
- Propón una recomendación basada en el resultado
- Muestra cada paso explícitamente antes de dar la respuesta final.
```











