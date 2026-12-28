# UNLOCKED — Contexto de continuidad del proyecto

**Fecha de referencia:** 28 de diciembre de 2026  
**Naturaleza:** memoria de producto y contexto compartido, no un prompt de órdenes ni una especificación cerrada.

## 1. Fundador y continuidad

Unlocked es un proyecto personal de su fundador, Yassine. La posibilidad de que ChatGPT deje de participar por cambios en su suscripción hace especialmente importante que el conocimiento resida en GitHub, no en una conversación privada. Claude puede acabar siendo el único asistente del proyecto. El fundador quiere que Claude tenga iniciativa propia: que descubra posibilidades, aporte propuestas, cuestione ideas, explore diseño, mecánicas y arquitectura y participe de forma creativa, sin quedar subordinado a un plan dictado por ChatGPT. ChatGPT actúa, mientras esté disponible, como guía/coordinador y custodio del contexto, no como director de Claude. El fundador conserva la última palabra.

Los documentos describen lo que se conoce hoy; no predeterminan las decisiones futuras. Una idea, un boceto o una fase de roadmap no constituye una funcionalidad aprobada ni implementada. Las propuestas alternativas son bienvenidas, incluso si cuestionan el planteamiento original.

## 2. Qué es Unlocked

Una experiencia de exploración del mundo real inspirada en los videojuegos de mundo abierto. El mapa de la ciudad no es simplemente un navegador hacia un destino: es un espacio que el usuario va conociendo, descubriendo y haciendo suyo mediante desplazamientos físicos. El valor buscado es despertar curiosidad por el entorno, hacer entretenido descubrir rincones desconocidos y dar una sensación visible de progreso.

La referencia de mundo abierto es conceptual: sensación de descubrimiento, exploración libre, objetivos opcionales y colecciones. No implica copiar la interfaz, el contenido ni las reglas de un videojuego concreto.

Ejemplo ilustrativo, no requisito cerrado: salir a caminar por Málaga, descubrir una calle por la que nunca se ha pasado, revelar parte del mapa, encontrar un lugar interesante y seguir explorando o elegir una aventura. La ciudad piloto definitiva no está elegida.

## 3. Mecánicas planteadas

- **Exploración territorial:** mapa inicialmente parcialmente oculto mediante una niebla de exploración que se revela al desplazarse físicamente. Se trata de una idea central de la visión retomada el 28 de diciembre; aún no se ha acordado si estará en el primer prototipo o en una fase posterior, ni su algoritmo, escala, precisión o representación.
- **Descubrimiento de lugares:** monumentos, establecimientos, espacios naturales y otros sitios curiosos. La selección, clasificación, fuente de datos, verificación y forma de descubrirlos están abiertas.
- **Secretos y coleccionables:** posibles razones para visitar rincones poco conocidos. Su naturaleza, rareza, cantidad y obtención no están definidas.
- **Aventuras, misiones y campañas:** objetivos y recorridos voluntarios, con potencial para experiencias temáticas y narrativas. La generación procedural y el uso de IA son posibilidades posteriores, no requisitos ni decisiones técnicas cerradas.
- **Progreso:** estadísticas, colección de descubrimientos y potencial porcentaje de territorio explorado. Falta decidir qué mide el porcentaje, sus límites geográficos, la granularidad y cómo reflejar visitas repetidas.
- **Exploración libre:** no debería ser obligatorio seleccionar una misión para empezar a descubrir. El juego puede ofrecer objetivos sin imponerlos continuamente. El bucle de misión del PROJECT.md original era una propuesta de MVP, no una obligación para todo uso de la app.

Las relaciones entre estas mecánicas son una oportunidad de diseño. No se han definido puntuación, niveles, recompensas, economía, logros, mapas multijugador, ni el método exacto de confirmación de una visita.

## 4. Experiencia y diseño

**Confirmado por el fundador (10 de diciembre):** al abrir la aplicación aparece directamente el mapa interactivo, sin dashboard previo. Se busca una experiencia simple, estética e intuitiva.

**Preferencia expresada:** explorar temas personalizables (retro, aesthetic, videojuego y otros). No se ha aprobado una paleta, una identidad visual, el tema Mediterranean ni una interfaz definitiva. La propuesta visual A y su paleta no convencieron; un boceto posterior mejoró la estructura, pero tampoco resolvió el aspecto del mapa y de la interfaz.

**Navegación aceptada provisionalmente, sujeta a revisión:** Mapa, Aventuras, Colección, Progreso y Perfil. Estos nombres son orientativos, no una obligación de mantener cinco pestañas.

El diseño móvil primero es el planteamiento inicial. La experiencia, interacción, identidad gráfica, personalización y disposición de la interfaz quedan abiertas a nuevas propuestas. El nombre Unlocked es el nombre de trabajo del proyecto; su condición definitiva no se ha confirmado.

## 5. Alcance y estado real

A 28 de diciembre, la documentación inicial existe en el repositorio privado y la etapa de fundamentos sigue abierta. Los archivos revisados no acreditan una app implementada ni pruebas de código; no se ha realizado una auditoría exhaustiva de todas las ramas. El primer MVP todavía no se ha acordado.

El planteamiento inicial fue una web/PWA móvil, con prototipo navegable que pudiera simular exploración y posteriormente una beta local con GPS y datos reales. Esto es una hipótesis de producto y técnica que puede reconsiderarse: framework, cartografía, proveedor, licencias, almacenamiento, arquitectura, verificación de visitas, geolocalización y necesidad de seguimiento en segundo plano siguen pendientes. Una PWA no debe darse por capaz de registrar GPS continuo en segundo plano sin comprobarlo.

Se han mencionado futuras campañas, grupos, aventuras compartidas, contenido comunitario moderado, colaboraciones locales y monetización opcional. Son posibilidades de largo plazo. No existe un modelo de negocio aprobado, una fecha de lanzamiento ni un presupuesto cerrado.

## 6. Principios y restricciones conocidos

- El repositorio privado de GitHub es la fuente compartida y canónica; pertenece al fundador.
- Bajo coste en el prototipo: preferencia por herramientas gratuitas y sin gastos obligatorios. Los gastos nuevos no están preautorizados.
- Privacidad por defecto, permisos de ubicación explícitos y cuidado de coordenadas personales, claves y otros datos sensibles.
- Seguridad y accesibilidad física: los lugares y rutas reales necesitan validación; una misión no convierte un acceso privado o peligroso en un destino legítimo.
- Los datos geográficos verificables y los contenidos narrativos ficticios son diferentes. La IA no garantiza exactitud.
- Progresión entretenida sin diseñar para uso compulsivo.
- Las funcionalidades solo se consideran completadas cuando existen y pueden comprobarse.

## 7. Preguntas abiertas (sin orden de prioridad impuesto)

¿Qué hace que revelar territorio sea divertido y sostenible? ¿Cómo se equilibran descubrimientos, aventuras y libertad? ¿Cómo representar la niebla y el progreso sin comprometer privacidad? ¿Qué alcance mínimo demuestra el valor de Unlocked? ¿Cuál es la interfaz más atractiva y útil? ¿Qué tecnología satisface las necesidades reales con bajo coste? ¿Qué datos de lugares y cartografía pueden usarse legalmente? ¿Cómo probar el concepto en una ciudad y evaluar si gusta a usuarios reales?

Estas preguntas reflejan incertidumbres, no un reparto de tareas para Claude.

## 8. Documentación relacionada

- PROJECT.md: visión original y posibles fases.
- DECISIONS.md: decisiones y preferencias, con su nivel de confirmación.
- ROADMAP.md y TASKS.md: planificación histórica provisional, revisable.
- HANDOFF.md: historial de contexto y entregas.
- AGENTS.md: marco de colaboración y continuidad.
- El código y las pruebas existentes, cuando los haya, son la evidencia del estado técnico.

Este archivo consolida el contexto recuperado de las conversaciones del 10 y 28 de diciembre y de los documentos GitHub consultados. Si aparecen contradicciones o nuevas decisiones, se pueden resolver con el fundador y registrar su evolución. No se presenta como transcripción íntegra de conversaciones anteriores.
