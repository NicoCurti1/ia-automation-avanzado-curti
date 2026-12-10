# ROS Position AI | Checkpoint 1

Agente de demostración en n8n para atender consultas de aviación general y vuelos privados. Puede informar características de un catálogo ficticio y pedir los datos faltantes de una solicitud preliminar. No asigna posiciones ni confirma reservas.

## Arquitectura

`Chat Trigger → AI Agent → Gmail → Edit Fields`

El agente usa `openai/gpt-oss-120b` de Groq y tiene un único Tool lateral: `consultar_posicion`. Gmail envía el reporte de supervisión y Edit Fields devuelve al chat solo la respuesta del agente.

## Catálogo y guardrails

El Tool usa **Get Row(s)** de Google Sheets en modo de solo lectura. Normaliza el identificador al formato `PSN08` y filtra sobre `Posicion_ID`; el agente define el valor con `$fromAI`. El catálogo incluye seis registros ficticios de PSN05 a PSN10. Una posición habilitada no implica disponibilidad horaria ni compatibilidad con una aeronave concreta.

El System Message define cuándo consultar el catálogo, qué datos pedir y cuándo orientar hacia Operaciones. El agente tiene un límite de **5 iteraciones**. No presenta datos de demostración como oficiales ni inventa contactos, tarifas o asignaciones.

## Observabilidad y pruebas

El reporte de Gmail incluye el ID de ejecución, la fecha y hora de Córdoba, la consulta y la respuesta. También indica si se invocó el Tool, con qué identificador y qué campos devolvió. No envía razonamiento, mensajes privados del modelo ni trazas completas.

Se hicieron siete pruebas de regresión en el chat del editor: funciones del agente, PSN08, PSN07 inhabilitada, PSN99 sin registro, solicitud incompleta de Cessna 150, disponibilidad horaria y tarifa de combustible. Se verificó la recepción de los siete reportes correspondientes. En una última consulta manual de PSN99 se comprobó que el correo informa «Sin registros (0 filas)». La copia saneada se importó como borrador, sin ejecutarla ni publicarla.

## Importación y configuración

1. Desde el editor de n8n, elegí **Import JSON** y cargá `checkpoint1_nicolas_curti.json`. Mantené el workflow sin publicar.
2. Importá `data/posiciones_demo.csv` en Google Sheets, en una pestaña llamada `Posiciones`. Conservá los encabezados; `Posicion_ID` es texto.
3. Configurá tus propias credenciales de Groq, Google Sheets y Gmail. En `consultar_posicion`, seleccioná el documento y la pestaña `Posiciones` y verificá que se conserve el filtro por `Posicion_ID`. En Groq, seleccioná `openai/gpt-oss-120b`.
4. Reemplazá el destinatario de ejemplo de Gmail por una dirección autorizada. Verificá ese destino antes de ejecutar pruebas: una ejecución exitosa envía un correo. Usá únicamente el chat de prueba del editor.

## Límites

No consulta ocupación, disponibilidad por fecha y hora ni operaciones futuras; tampoco registra pedidos ni confirma reservas. No tiene memoria persistente ni envía solicitudes a Operaciones. Los datos del CSV son de demostración y no representan condiciones operativas reales.
