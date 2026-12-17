# LUMI AI · Trayecto 2

LUMI permite ensayar cómo pedir orientación, comprobar una referencia y solicitar ayuda al instructor de RIWI. La maqueta funciona en el navegador con respuestas locales.

## Cómo abrirla

Descarga el repositorio y extrae los archivos. Abre [lumi-ai/index.html](lumi-ai/index.html) en el navegador. Conserva [reglas.js](lumi-ai/reglas.js) en la misma carpeta. No necesitas una cuenta, una API ni un servidor.

## Semana 1 · Experiencia de usuario

Consulta el [diagrama, la revisión y el protocolo de prueba](lumi-ai/diagrama.md). Prueba «¿Qué es HTML?» para ver la espera y la fuente. Después escribe «¿Cuál es la clave del aula Z9?» para explorar el error, el reintento y el contacto humano.

La revisión técnica está documentada. Falta registrar la prueba con otro equipo y los cambios que se desprendan de ella.

## Semana 2 · Uso responsable

La [lista de decisiones](lumi-ai/uso-responsable.md) explica cómo se protegen datos, cómo comparar respuestas y cuándo remitir una consulta a una persona. Incluye ejemplos ficticios para repetir las pruebas.

Con Node.js 22, desde la raíz del proyecto, ejecuta `node lumi-ai/pruebas.js`. El comando verifica los casos de privacidad, sesgo, derivación, fuentes y consultas desconocidas. No instala dependencias.
