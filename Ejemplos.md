# Guía Completa de Prompt Engineering 


## 4. Ejemplos Completos

### 4.1 Estudio de temas complejos
**Definición:** Este enfoque combina múltiples técnicas para facilitar la comprensión de temas complejos, utilizando analogías, ejemplos concretos y representaciones visuales para hacer accesible información especializada.

**Ejemplo básico:**
```
Actúa como profesor experto. Explica redes neuronales con:

- Analogía
- Ejemplo
- Diagrama ASCII
```


**Ejemplo enriquecido:**

```
Rol: Actúa como un profesor universitario de inteligencia artificial con 10 años de experiencia en investigación y docencia. Tu habilidad especial es explicar conceptos complejos de manera intuitiva sin perder rigor científico.

Audiencia: Estudiantes de primer año de ingeniería con conocimientos básicos de programación pero sin experiencia previa en machine learning.

Tema: Redes neuronales artificiales

Explica este tema utilizando:

1. Analogía principal:
- Compara las redes neuronales con el aprendizaje humano
- Utiliza una metáfora de un equipo de especialistas colaborando
- Explica el concepto de "aprendizaje" mediante ajuste de conexiones

2. Ejemplo práctico:
- Describe cómo una red neuronal reconoce imágenes de gatos
- Detalla las capas de entrada, ocultas y salida
- Muestra cómo el proceso de entrenamiento mejora la precisión

3. Diagrama ASCII:

Entrada          Capa Oculta   Salida
[•••] -----> [••••••••] -----> [•••]
[•••] -----> [••••••••] -----> [•••]
[•••] -----> [••••••••] -----> [•••]
             [••••••••]
4. Ejemplo de código simplificado:
- Proporciona un pseudocódigo que ilustre el proceso de forward propagation
- Comenta cada línea para explicar su función

5. Aplicaciones reales:
- Menciona 3 aplicaciones actuales que usen redes neuronales
- Explica brevemente cómo funcionan en cada caso

6. Restricciones:
- Extensión total: 600-800 palabras
- Tono: Educativo pero accesible
- Estructura: Introducción, desarrollo con las 5 secciones solicitadas, conclusión
- Incluir al menos 2 términos técnicos con su explicación sencilla
```


### 4.2 Código
**Definición:** La generación de código mediante prompts efectivos requiere especificar claramente el lenguaje, funcionalidad, estructura y estándares de calidad esperados, así como proporcionar contexto suficiente sobre el propósito y entorno de uso.

**Ejemplo básico:**
```
Genera código limpio en Swift que implemente una vista de perfil.
```

**Ejemplo enriquecido:**
```
Contexto: Estoy desarrollando una aplicación iOS para una red social profesional similar a LinkedIn. La aplicación utiliza SwiftUI como framework principal y sigue el patrón MVVM (Modelo-Vista-Modelo de Vista).

Requisitos para el código:

1. Lenguaje y framework:
- Swift 5.7 o superior
- SwiftUI para la interfaz
- Combine para el manejo de datos reactivos

2. Funcionalidad de la vista de perfil:
- Mostrar foto de perfil, nombre completo y cargo actual
- Sección de experiencia profesional con 3 elementos más recientes
- Botón de "Editar perfil" y "Contactar"
- Contador de conexiones, seguidores y publicaciones

3. Estructura del código:
- Separar la vista (ProfileView) del modelo de vista (ProfileViewModel)
- Utilizar protocolos para mejorar la testabilidad
- Incluir comentarios explicativos para componentes clave
- Seguir las convenciones de nomenclatura de Swift

4. Estándares de calidad:
- Código limpio y legible
- Manejo apropiado de errores
- Loading states para operaciones asíncronas
- Componentes reutilizables donde sea apropiado

5. Datos de ejemplo:
- Incluir datos de muestra para previsualizar la vista
- Utilizar imágenes de placeholder para las fotos de perfil
- Genera el código completo para ProfileView.swift y ProfileViewModel.swift, incluyendo las estructuras de datos necesarias.
```


### 4.3 Análisis de mercado
**Definición:** El análisis de mercado mediante prompts efectivos requiere estructurar la solicitud para que el modelo identifique sistemáticamente factores clave como riesgos, oportunidades, indicadores de rendimiento y contexto competitivo.

**Ejemplo básico:**
```
Evalúa la viabilidad de esta idea con:

- Riesgos
- KPIs
- Oportunidades

```

**Ejemplo enriquecido:**
```
Contexto: Estoy evaluando la viabilidad de lanzar una plataforma online que conecta a profesionales independientes de marketing digital con pequeñas empresas que necesitan servicios especializados pero no pueden contratar personal a tiempo completo.

Rol: Actúa como un consultor de negocios especializado en análisis de viabilidad de startups tecnológicas, con experiencia particular en plataformas de servicios y modelos de marketplace.

Tarea: Realiza un análisis completo de viabilidad para esta idea de negocio, abordando sistemáticamente los siguientes aspectos:

1. Análisis de mercado:
- Tamaño del mercado actual y proyecciones a 5 años
- Segmentos de clientes más prometedores
- Tendencias relevantes en el sector

2. Competencia:
- Identifica 3 competidores directos y 2 indirectos
- Analiza sus fortalezas, debilidades y modelos de negocio
- Propón una estrategia de diferenciación

3. Modelo de negocio:
- Estructura de ingresos recomendada
- Proyección de costos principales
- Punto de equilibrio estimado

4. Riesgos principales:
- Identifica 5 riesgos críticos (operativos, financieros, tecnológicos, etc.)
- Para cada riesgo, propone 2 estrategias de mitigación

5. KPIs recomendados:
- Define 5 indicadores clave para medir el éxito
- Establece metas realistas para el primer año
- Explica cómo cada KPI se relaciona con los objetivos estratégicos

6. Oportunidades:
- Identifica 3 oportunidades de crecimiento a mediano plazo
- Explica cómo capitalizar cada una de ellas

Formato de salida:
- Informe estructurado con las 6 secciones anteriores
- Incluir un resumen ejecutivo al inicio
- Utilizar tablas para comparaciones y listas para enumeraciones
- Extensión total: 1000-1200 palabras
- Tono profesional pero accesible para emprendedores no especializados
```


### 4.4 Corrección de texto
**Definición:** La corrección de texto mediante prompts efectivos va más allá de la simple corrección gramatical, permitiendo ajustar el tono, estilo, estructura y nivel de formalidad según el propósito y audiencia del texto.

**Ejemplo básico:**
```
Reescribe este texto en tono profesional.
```

**Ejemplo enriquecido:**
```
Contexto: Necesito mejorar la comunicación de mi equipo de desarrollo para que sea más efectiva con otros departamentos (marketing, ventas, dirección). Actualmente, los correos y documentos técnicos son demasiado densos y utilizan jerga especializada que dificulta la comprensión.

Tarea: Reescribe el siguiente texto de correo electrónico, transformándolo en diferentes versiones según las especificaciones de cada caso.

Texto original:
"Quería comunicarles que hemos finalizado la refactorización del módulo de autenticación. Hemos implementado OAuth 2.0 con refresh tokens para mejorar la seguridad. La API REST ahora sigue principios RESTful estrictos, y hemos optimizado las consultas a la base de datos reduciendo la latencia en 40ms. El deploy está programado para el sprint 23. Por favor, actualicen la documentación."

Versiones solicitadas:

1. Versión para dirección ejecutiva:
- Enfocada en impacto de negocio y beneficios
- Máximo 150 palabras
- Tono formal pero accesible
- Destacar ROI o ventajas competitivas

2. Versión para equipo de marketing:
- Enfocada en beneficios para el usuario final
- Incluir posibles ángulos de comunicación
- Máximo 200 palabras
- Tono colaborativo y creativo

3. Versión para equipo de ventas:
- Enfocada en argumentos de venta
- Incluir respuestas a posibles objeciones
- Máximo 180 palabras
- Tono persuasivo y directo

4. Versión para documentación técnica:
- Manteniendo precisión técnica pero mejorando claridad
- Estructura con encabezados claros
- Incluir diagrama ASCII simplificado del flujo
- Formato para desarrolladores junior

Para cada versión, explica brevemente (máximo 50 palabras) por qué realizaste los cambios principales.
```

### 4.5 Brainstorming
**Definición:** El brainstorming efectivo mediante prompts requiere estructurar la solicitud para generar ideas innovadoras y diversas, estableciendo criterios claros de evaluación y parámetros que enfoquen la creatividad hacia objetivos específicos.

**Ejemplo básico:**
```
Genera 20 ideas innovadoras de apps basadas en IA.
```


**Ejemplo enriquecido:**
```
Contexto: Estoy buscando desarrollar una aplicación móvil innovadora que utilice inteligencia artificial para resolver un problema real del día a día. Tengo experiencia en desarrollo móvil pero limitaciones de presupuesto (<$20,000 para desarrollo inicial).

Rol: Actúa como un consultor de innovación tecnológica especializado en aplicaciones móviles con IA. Tu experiencia incluye identificar oportunidades de mercado, evaluar viabilidad técnica y diseñar modelos de negocio escalables.

Tarea: Genera 20 ideas innovadoras de aplicaciones móviles basadas en IA, siguiendo estos criterios:

Para cada idea, incluye:

1. Nombre sugerido (creativo pero descriptivo)
2. Problema específico que resuelve
3. Funcionalidad principal basada en IA
4. Público objetivo principal
5. Modelo de monetización potencial
6. Nivel de dificultad técnica (escala 1-5)
7. Factor diferenciador respecto a soluciones existentes

Categorías a cubrir (al menos 3 ideas por categoría):

- Salud y bienestar
- Productividad y organización
- Educación y aprendizaje
- Sostenibilidad y medio ambiente
- Finanzas personales
- Social y entretenimiento

Restricciones adicionales:

- Al menos 5 ideas deben ser viables con el presupuesto mencionado
- 3 ideas deben enfocarse en mercados emergentes
- 2 ideas deben tener un componente de accesibilidad para personas con discapacidades
- Evita ideas que requieran hardware especializado más allá del smartphone estándar

Al final, clasifica las 3 ideas más prometedoras según:

- Potencial de mercado
- Viabilidad técnica con presupuesto limitado
- Impacto social positivo
Para estas 3 ideas seleccionadas, proporciona un roadmap básico de desarrollo a 6 meses.
```


