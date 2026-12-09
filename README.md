# Buscador de pasantías automatizado (n8n + IA)

Workflow de [n8n](https://n8n.io) que automatiza mi búsqueda de pasantías. Todos los días lee las alertas de empleo que me llegan por mail, usa un modelo de IA para extraer y puntuar cada oferta según mi perfil, las guarda en una planilla y me manda un resumen solo con las que valen la pena.

![Workflow en n8n](docs/workflow.png)

## El problema

Las alertas de LinkedIn, Bumeran y Computrabajo traen decenas de ofertas por día, y la mayoría no sirven: piden años de experiencia, son full-time presencial o no tienen nada que ver con sistemas. Revisarlas a mano lleva tiempo y es fácil que se pase una buena.

## Cómo funciona

```mermaid
flowchart LR
    A[Todos los días 12:00] --> B[Gmail: leer alertas<br/>con etiqueta 'Ofertas']
    B --> C[IA Gemini: extraer ofertas<br/>y puntuarlas del 1 al 10]
    C --> D[Code: convertir la respuesta<br/>en una fila por oferta]
    D --> E[Google Sheets: guardar<br/>sin duplicados]
    E --> F{Puntaje ≥ 7}
    F -- sí --> G[Code: armar resumen HTML]
    G --> H[Gmail: enviarme el resumen]
```

1. **Disparador diario.** Corre todos los días a las 12:00 (hora de Argentina).
2. **Lectura de alertas.** Un filtro de Gmail etiqueta como `Ofertas` las alertas de los portales de empleo. El workflow lee solo las de las últimas 24 horas.
3. **Extracción y puntuación con IA.** Por cada mail, un LLM (Google Gemini) separa todas las ofertas y las puntúa del 1 al 10 contra mi perfil: suman las pasantías, los puestos part-time o remotos, la automatización y el desarrollo con Node.js; restan los puestos semi-senior, el full-time presencial rígido y los roles comerciales. También indica qué versión de mi CV conviene mandar. Se hace **un solo pedido por mail**, no uno por oferta, para respetar los límites del plan gratuito de la API.
4. **Normalización.** Un nodo Code convierte la respuesta JSON del modelo en una fila por oferta y registra los errores si la respuesta no se puede leer.
5. **Registro.** Todas las ofertas se guardan en Google Sheets usando el link como clave, así una oferta repetida no se duplica. La columna `estado` la completo a mano (postulado, entrevista, descartada).
6. **Resumen.** Solo las ofertas con puntaje 7 o más pasan el filtro y llegan en un mail ordenado de mejor a peor. Si ninguna llega a 7, no se envía nada.

![Mail de resumen](docs/resumen-mail.png)

## Stack

- **n8n** (self-hosted) como orquestador
- **Gmail API** para leer alertas y enviar el resumen
- **Google Gemini** (LLM) para extraer y clasificar texto no estructurado
- **Google Sheets API** como base de datos liviana
- **JavaScript** en nodos Code para transformar datos y armar el HTML

## Cómo usarlo

1. Instalá n8n (`npx n8n`) y abrí `http://localhost:5678`.
2. Importá `workflow/buscador-de-pasantias.json` (menú **⋯ → Import from file**).
3. Creá las credenciales de **Gmail OAuth2**, **Google Sheets OAuth2** y **Google Gemini** y asignalas a los nodos.
4. En Gmail, creá la etiqueta `Ofertas` y un filtro que la aplique a los mails de alertas de empleo. Elegila en el nodo *Leer alertas de empleo*.
5. Creá una planilla con los encabezados `fecha | titulo | empresa | ubicacion | link | puntaje | motivo | cv | estado` y elegila en el nodo *Guardar en planilla*.
6. Cambiá el destinatario en *Enviar resumen por mail* y adaptá el perfil del prompt en *IA: extraer y puntuar ofertas*.
7. Activá el workflow.

## Próximos pasos

- Pasarlo a un servidor para que no dependa de tener la compu prendida.
- Mail diario aunque no haya ofertas buenas, para confirmar que el workflow corrió.
- Métricas semanales a partir de la planilla: ofertas procesadas, postulaciones y respuestas.

---

Hecho por [Ignacio Furfaro](https://ignaciofurfarocv.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ignaciomariafurfaro/)
