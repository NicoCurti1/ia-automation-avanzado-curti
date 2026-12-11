# ROS Position AI · Checkpoint 2

Proyecto ficticio de IA Automation Avanzado. El asistente consulta un catálogo de demostración y orienta sobre los datos necesarios para una solicitud preliminar. No está conectado a ningún aeropuerto ni a sistemas operativos reales.

## Arquitectura

| Workflow | Responsabilidad |
|---|---|
| Manager | Recibe un mensaje por chat privado, aplica un filtro de alcance y clasifica con Text Classifier. Envía una consulta a un solo Worker con espera habilitada. GENERAL y Other no llaman a ningún Worker. Valida el contrato devuelto, consolida la traza y devuelve solo `output` al chat. |
| Worker Posiciones | Agente con Groq y herramienta nativa de Google Sheets `consultar_posicion`, de solo lectura. Normaliza el identificador, valida el registro y distingue cero filas de un fallo técnico. Pide aclaración si hay varias posiciones o si el identificador no es válido. |
| Worker Solicitudes | Basic LLM Chain que identifica datos aportados y faltantes. No usa Sheets, herramientas de escritura ni memoria persistente. |

El modelo de los tres workflows es `openai/gpt-oss-120b` en Groq. Los Workers reciben solo `chatInput` (texto, un elemento por llamada) y devuelven `status` (`success` o `error`), `worker` (`POSICIONES` o `SOLICITUDES`), `output` (texto) y `observability` (`tool`, `parameter`, `result`: texto o nulo). Si falla la llamada, el Manager registra por separado el Worker intentado y deja el ejecutado como no confirmado. Si el Worker sí devuelve un error controlado, el Manager conserva el Worker identificado y responde con una contingencia.

## Importación y configuración en n8n

1. En un proyecto de pruebas, importá los dos Workers y el Manager por separado desde el editor (**Import from File**). Guardalos como borradores, sin publicar ni habilitar el chat público. Las copias no incluyen credenciales ni vinculaciones de instancia.
2. Seleccioná una credencial de Groq propia en cada nodo **Groq Chat Model**. En el Worker Posiciones, configurá Google Sheets OAuth2 en **consultar_posicion**. Cargá el [CSV sintético del Checkpoint 1](../checkpoint1/data/posiciones_demo.csv) en una pestaña propia llamada `Posiciones` y seleccioná ese documento y pestaña. Verificá que el filtro siga usando `Posicion_ID` y que la operación sea de lectura.
3. En el Manager, abrí **Llamar a POSICIONES** y **Llamar a SOLICITUDES**. Seleccioná los Workers recién importados en **Workflow**. Si se actualiza el esquema al elegirlos, restablecé el campo `chatInput` en modo expresión con `={{ $json.chatInput }}`. Confirmá que **Wait For Sub-Workflow Completion** esté activado en ambos.
4. En **Settings** de cada Worker, revisá **This workflow can be called by**: mantené la lista específica y agregá solo el Manager importado, con su nuevo ID. No habilites llamadas desde cualquier workflow.
5. Dejá la condición fija falsa de **Envío autorizado (OFF)**. El nodo Gmail no tiene destinatario ni credenciales en estas copias. No es necesario configurarlo para usar el proyecto.

## Alcance, observabilidad y pruebas

- No consulta ocupación ni disponibilidad por fecha u hora. No registra operaciones, no asigna posiciones ni confirma reservas; usa exclusivamente un catálogo ficticio y no deduce disponibilidad a partir del estado del catálogo.
- La traza interna del Manager diferencia éxito, consulta sin registros y contingencia. No devuelve la traza ni pasos internos al chat. Gmail queda bloqueado por defecto y no se probó el envío en esta fase.
- En los borradores privados se verificaron 11 casos: consulta general, PSN08, PSN07 inhabilitada, PSN99 sin registros, solicitud incompleta, solicitud completa, disponibilidad horaria, combustible, manipulación de instrucciones, error interno del Worker y error de delegación. El caso 06 requirió aclarar la categoría de vuelo; con una categoría explícita llegó al resultado correcto sin registrar ninguna operación.
- Se registraron 12 ejecuciones del Manager y 7 de sus Workers, sin correos. Los dos diagnósticos temporales se retiraron después de probar. El timeout está configurado (180 s Manager, 60 s cada Worker), pero no se reprodujo un timeout real.
- No hay memoria persistente. Cada ejecución procesa un único mensaje. Los resultados corresponden a los borradores privados configurados, no a una nueva ejecución de estas copias saneadas.
