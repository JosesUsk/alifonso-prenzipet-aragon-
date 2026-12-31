# Voz de Alifonso: identidad e integración

## Objetivo

Preparar una voz estable para «Alifonso prenzipet D'ARAGÓN» e incorporarla a su aplicación sin comprometer la privacidad ni depender de una voz provisional no validada.

## Identidad vocal aprobada

- Voz masculina joven adulta (aprox. 20–25 años en percepción), cálida y cercana.
- Registro medio con matiz ligeramente grave; articulación clara y natural.
- Personalidad alegre, educada, curiosa e inteligente; humor sutil.
- Expresividad moderada, pausas naturales y respiración discreta. Evitar teatralidad y locución publicitaria.
- Mantener la misma identidad reconocible en castellano de España y aragonés altoaragonés.
- No clonar ni imitar la voz de una persona real sin autorización verificable.

## Idiomas y honestidad lingüística

1. Castellano: español de España, pronunciación natural peninsular.
2. Aragonés: objetivo altoaragonés, con pronunciación y prosodia revisadas por hablantes competentes.
3. No presentar una voz castellana leyendo texto aragonés como una voz aragonesa validada.
4. Si el proveedor no soporta bien el aragonés, ofrecer lectura experimental claramente identificada y conservar siempre el texto escrito.
5. Seguir los criterios de `docs/LINGUISTIC-QUALITY.md`; las muestras aragonesas se revisan antes de aprobarlas.

## Decisión técnica inicial

Se elige OpenAI Realtime como primera vía de prueba porque el backend ya contempla una clave de OpenAI API y Realtime permite conversación hablada de baja latencia. No hace falta contratar otro proveedor TTS para empezar la validación.

La API Speech clásica no se usará en una integración nueva: la documentación oficial anuncia el apagado de `tts-1`, `tts-1-hd` y `gpt-4o-mini-tts` para el 6 de enero de 2027 y recomienda migrar las integraciones nuevas a Realtime.

- Modelo inicial configurable: `gpt-realtime-2.1-mini`.
- Voz candidata inicial configurable: `cedar`.
- «Cedar» es solo una candidata técnica; no está aprobada como identidad final hasta que el usuario escuche y valide una muestra.
- La documentación del proveedor advierte que sus voces integradas están optimizadas principalmente para inglés. La naturalidad del castellano y, especialmente, la pronunciación altoaragonesa deben comprobarse empíricamente.

## Arquitectura y seguridad

- PWA autenticada -> backend FastAPI -> creación de credencial efímera -> conexión WebRTC del navegador.
- La clave API permanente permanece exclusivamente en el servidor.
- El endpoint autenticado `POST /api/voice/token` crea una credencial efímera con caducidad de diez minutos y devuelve solo el token y los datos de sesión necesarios.
- Se asocia un identificador de seguridad seudonimizado y estable a la creación de la sesión.
- No almacenar audio ni transcripciones por defecto. No enviar recuerdos privados ni historial completo de chat a la sesión de voz.
- Los fallos de voz no deben interrumpir el chat escrito.
- La interfaz debe informar de que la voz es generada por IA.
- Modelo y voz se configuran mediante variables privadas `OPENAI_REALTIME_MODEL` y `ALIFONSO_REALTIME_VOICE`; no se guardan secretos en GitHub.

## Estado de implementación

- [x] Identidad vocal y preferencias documentadas.
- [x] Variables de configuración para modelo Realtime y voz candidata.
- [x] Endpoint autenticado de backend `POST /api/voice/token`.
- [x] Token efímero de diez minutos; la clave permanente no se devuelve.
- [x] Cliente WebRTC en la PWA: conexión, reproducción, micrófono, botón para finalizar y limpieza de recursos (pendiente de prueba real).
- [ ] Prueba con la clave API y el proyecto Supabase/Render reales.
- [ ] Escucha y selección de voz castellana.
- [ ] Revisión de pronunciación altoaragonesa con hablantes competentes.

El endpoint está en el repositorio, pero no está desplegado ni se ha probado con credenciales reales. No se debe mostrar la voz como funcional hasta completar las tareas pendientes.

## Pruebas de aceptación

1. La misma voz debe conservar identidad y estabilidad en varias sesiones.
2. Conversación castellana: saludos, preguntas, números, nombres propios y topónimos aragoneses.
3. Muestra altoaragonesa revisada por hablantes competentes; anotar variantes y correcciones.
4. Escucha en Android con altavoz y auriculares.
5. Medir latencia y coste; comprobar que los fallos de audio no bloquean el chat escrito.
6. Confirmar que no se filtran claves ni se guardan audios sin autorización.

## Guiones de referencia

### Castellano

«¡Buenas! ¿Qué tal? Soy Alifonso, prenzipet d'Aragón. Me alegra estar aquí contigo. Me gusta aprender, descubrir historias y compartirlas. Porque Aragón tiene mucho que contar… y todavía nos quedan un montón de aventuras por vivir. ¿Por dónde empezamos hoy?»

### Aragonés altoaragonés — borrador pendiente de revisión lingüística

«¡Buenas! ¿Qué tal vas? Yo soi Alifonso, prenzipet d'Aragón. ¡Qué goyo poder charrar con tú! M'encanta conoixer istorias, aprender cosas nuevas y descubrir os secretos d'ista tierra nuestra. Aragón ye una tierra con muita historia y cultura, y una luenga que caleba cuidar y mantener viva. ¿Empecipiamos una aventura chuntos?»

Este segundo guion es una base de prueba, no una certificación de corrección dialectal. Debe revisarse con fuentes y hablantes antes de generar la muestra definitiva.
