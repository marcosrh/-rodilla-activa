# Rodilla Activa — versión inicial 0.1

Aplicación web progresiva (PWA) personal, en español, creada con HTML, CSS y JavaScript sin dependencias.

## Incluye
- Panel de inicio.
- Biblioteca inicial de ejercicios con explicaciones y precauciones.
- Secciones de rutinas y progresión específica para tenis.
- Diario con dolor, inflamación, rigidez, actividad, duración y observaciones.
- Historial y gráfico sencillo.
- Exportación de datos en JSON.
- Guardado local en el navegador.
- Manifest y service worker para instalación y uso offline básico.

## Importante
Es un prototipo de seguimiento y educación, no un programa de rehabilitación ni una prescripción clínica. En una lesión meniscal, la selección de ejercicios, rangos, carga y vuelta al tenis debe individualizarse con el profesional sanitario que conozca el caso. No se deben usar los gráficos o puntuaciones para decidir por sí solos la vuelta al deporte.

## Probar en ordenador
Necesita servirse por HTTP/HTTPS para que funcione el service worker. En una terminal, dentro de esta carpeta:

```bash
python3 -m http.server 8000
```

Abre `http://localhost:8000`.

## Publicar gratis
Puedes subir el contenido de esta carpeta a un repositorio GitHub y desplegarlo con GitHub Pages, o utilizar un servicio de hosting estático. Para que la PWA se pueda instalar en iPhone, la web publicada debe estar servida por HTTPS.

## Instalar en iPhone
1. Abre la dirección HTTPS en Safari.
2. Pulsa Compartir.
3. Selecciona «Añadir a pantalla de inicio».
4. Confirma el nombre Rodilla Activa.

## Datos y privacidad
Los registros se guardan en localStorage del navegador de ese dispositivo. No se envían a un servidor, no se sincronizan y pueden perderse al borrar los datos del navegador. Usa «Exportar mis datos» para guardar copias periódicas. No introduzcas información que no quieras conservar en ese dispositivo.
