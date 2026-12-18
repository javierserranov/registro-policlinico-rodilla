# Registro policlínico de rodilla

Formulario web para registrar atenciones del policlínico de traumatología de rodilla y generar el texto para copiar y pegar en la ficha clínica.

- **Primera consulta**: antecedentes, anamnesis, examen físico, imágenes, diagnóstico y plan, con plantillas tipo (rotura LCA, rotura meniscal, disfunción PF, condropatía PF, gonartrosis, esguince LCM, edema óseo por sobrecarga).
- **Control**: evolución, kinesiología, examen, diagnóstico y plan.
- **Indicaciones**: orden de kinesiología (con o sin descarga).

Todo funciona en el navegador: no envía ni guarda datos de pacientes.

Uso: abrir `index.html` o la página publicada en GitHub Pages.

## Imágenes para pacientes

La pestaña **Imágenes** muestra láminas para explicar en consulta (anatomía, eje, banda iliotibial, artrosis, prótesis). Se abren en pantalla completa y se pasan con las flechas. Para agregar una, sube el archivo a `img/` y añade una línea a la lista `GAL` en `index.html`.
