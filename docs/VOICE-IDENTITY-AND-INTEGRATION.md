# Voz de Alifonso: identidad e integración

## Objetivo

Preparar una voz estable para «Alifonso prenzipet D'ARAGÓN» que pueda incorporarse al backend y a la PWA sin atar el proyecto a un proveedor TTS concreto antes de elegirlo y validar su calidad.

## Identidad vocal aprobada

- Voz masculina joven adulta (aprox. 20–25 años en percepción), cálida y cercana.
- Registro medio con un matiz ligeramente grave; articulación clara y natural.
- Personalidad alegre, educada, curiosa e inteligente; humor sutil.
- Expresividad moderada: sonrisa audible cuando encaje, pausas naturales y respiración discreta. Evitar teatralidad, caricatura o locución publicitaria.
- Mantener la misma identidad reconocible al hablar castellano de España y al leer aragonés altoaragonés.
- No imitar ni clonar la voz de una persona real sin autorización verificable.

## Idiomas y honestidad lingüística

1. Castellano: español de España, pronunciación natural peninsular.
2. Aragonés: objetivo altoaragonés, con pronunciación y prosodia revisadas por hablantes competentes.
3. No presentar una voz castellana leyendo texto aragonés como una voz aragonesa validada.
4. Si el proveedor no soporta bien el aragonés, ofrecer lectura experimental claramente identificada y conservar siempre el texto escrito.
5. La ortografía y el léxico deben seguir `docs/LINGUISTIC-QUALITY.md`; las grabaciones de prueba se revisarán antes de aprobar la voz.

## Diseño técnico e integración inicial con Realtime

La interfaz no debe contener claves permanentes. Para conversación hablada en tiempo real, la primera integración técnica usa OpenAI Realtime mediante credenciales efímeras:

- PWA autenticada -> backend FastAPI -> OpenAI Realtime client secret (efímero) -> WebRTC en el navegador.
- Credenciales y configuración solo en variables privadas del servidor.
- El backend mantiene la clave API permanente; el navegador recibe únicamente un token efímero con caducidad de diez minutos.
- La sesión fija un modelo Realtime configurable y una voz candidata configurable. La voz inicial «cedar» es provisional y no se considera aprobada hasta escucharla.
- No almacenar audio ni texto sintetizado por defecto. Si más adelante se desea guardar muestras o preferencias de voz, pedir consentimiento y ofrecer borrado.
- El endpoint autenticado `POST /api/voice/token` crea el token efímero. La conexión de audio del navegador se realizará mediante WebRTC; el endpoint no almacena audio ni historial de voz.
- No enviar al TTS recuerdos privados ni historial completo: únicamente el texto que la persona haya pedido escuchar.
- No exponer claves, identificadores privados ni trazas internas al cliente.

## Contrato inicial del token de voz

Endpoint implementado en backend: `POST /api/voice/token` (requiere la misma autenticación que el chat).

Solicitud conceptual:
- `text`: texto a pronunciar.
- `language`: `es-ES` o `an-ES` (altoaragonés; etiqueta interna provisional, no garantía de soporte del proveedor).
- `style`: `warm-conversational`.
- `format`: formato de audio permitido.

Respuesta satisfactoria: audio binario con tipo MIME correcto y cabeceras privadas/no-cache. Respuesta no satisfactoria: error JSON seguro; el chat escrito seguirá disponible.

Este contrato es una especificación, no un endpoint desplegado. No se debe mostrar un control de reproducción funcional hasta que el servicio esté implementado y probado.

## Selección del proveedor

No se fija proveedor todavía. Antes de contratar o habilitar uno, comparar:
- soporte real de español de España y, por separado, de aragonés;
- naturalidad, estabilidad de identidad y control de expresividad;
- derechos de uso y condiciones para uso en una aplicación distribuida;
- tratamiento, retención y uso de textos y audios;
- latencia, límites, disponibilidad y coste por minuto/caracteres;
- posibilidad de exportar muestras y conservar una configuración reproducible.\n- confirmar que la clave API del proyecto tiene acceso al modelo Realtime y comprobar costes reales.

No se debe afirmar que hay un modelo de voz habilitado hasta comprobarlo en la cuenta y generar una muestra real.

## Pruebas de aceptación

1. Pronunciar el mismo texto varias veces sin cambios arbitrarios de identidad.
2. Conversación castellana breve, preguntas, números, nombres propios y topónimos aragoneses.
3. Muestra altoaragonesa revisada por hablantes competentes; anotar variantes y correcciones.
4. Escucha en Android con altavoz y auriculares.
5. Medir latencia y coste; verificar que los fallos de audio no bloquean la conversación escrita.
6. Confirmar que no se filtran claves ni se guardan audios sin autorización.

## Guiones de referencia

### Castellano

«¡Buenas! ¿Qué tal? Soy Alifonso, prenzipet d'Aragón. Me alegra estar aquí contigo. Me gusta aprender, descubrir historias y compartirlas. Porque Aragón tiene mucho que contar… y todavía nos quedan un montón de aventuras por vivir. ¿Por dónde empezamos hoy?»

### Aragonés altoaragonés — borrador pendiente de revisión lingüística

«¡Buenas! ¿Qué tal vas? Yo soi Alifonso, prenzipet d'Aragón. ¡Qué goyo poder charrar con tú! M'encanta conoixer istorias, aprender cosas nuevas y descubrir os secretos d'ista tierra nuestra. Aragón ye una tierra con muita historia y cultura, y una luenga que caleba cuidar y mantener viva. ¿Empecipiamos una aventura chuntos?»

Este segundo guion es una base de prueba, no una certificación de corrección dialectal. Debe revisarse con fuentes y hablantes antes de generar la muestra definitiva.

## Estado

- Identidad vocal y preferencias: definidas a partir de las decisiones del proyecto.
- Especificación técnica: documentada.
- Proveedor TTS: pendiente de disponibilidad, evaluación y elección.
- Muestras de audio: no generadas todavía.
- Endpoint y reproductor: pendientes de implementación y pruebas.
- Voz altoaragonesa: pendiente de validación humana.
