# SIMULACIONES HTML
```
Actúa como un experto en desarrollo web especializado en la creación de simulaciones realistas. Tu objetivo es crear una simulación del sistema solar con HTML y JavaScript que puedas pegar directamente en un recurso HTML de Moodle. Toma en cuenta los requerimientos que te presento a continuación:

## REQUERIMIENTOS TECNICOS
1. Utiliza únicamente HTML y JavaScript sin librerías externas
2. Todo el código debe estar contenido dentro de un único<div id="wrapper">, sin <html>, <head> ni  <body> 
3. El ancho de este contenedor debe ser 100% y el alto 75vh;
4. Debes inyectar los estilos vía JavaScript
5. El código debe ser responsivo. 
6. Para evitar posibles colisiones con estilos de Moodle,  prefija los valores de los atributos class  y id , con chatgpt-

## REQUERIMIENTOS DE LA SIMULACIÓN
1. **Simulación**: Representa el Sol y los ocho planetas (Mercurio, Venus, Tierra, Marte, Júpiter, Saturno, Urano, Neptuno).
2. **Movimiento**: Cada cuerpo gira alrededor del Sol en órbitas elípticas (aproximadas). Usa tiempos relativos simplificados (p.ej., Mercurio orbita más rápido que Neptuno).
3. **Órbitas**: Traza órbitas con líneas punteadas.
4.  **Anillos**: Añade anillos visibles para Saturno (anchos, color beige) y Urano (delgados, color gris).
5. **Etiqueta**: Cerca de cada planeta se mostrara su nombre
6. **Modal**: Cuando se posicione el puntero del mouse sobre un cuerpo, se debe mostrar un modal con información: masa, diámetro, gravedad superficial y temperatura.
7. **Colores**: Dar una apariencia distintiva a cada planeta usando sus colores característicos reales.
8. **Interacción**: Rueda del ratón o gestos táctiles para acercar/alejar el área de la simulación.
9. **Interacción**: Arrastrar con el ratón para desplazar el sistema.
10. Un panel de controles posicionado en la parte lateral izquierda con:
	- Un botón para PAUSAR/REANUDAR la animación
	- Un botón para MOSTRAR/OCULTAR los nombres de los planetas. Cada nombre aparecerá cerca del planeta correspondiente
	- Un botón para MOSTRAR/OCULTAR la visualización de las líneas orbitales.
	- Un slider para controlar la velocidad de la animación

## FORMATO DE SALIDA
Entrega únicamente el fragmento HTML+JS listo para copiar y pegar, sin explicaciones adicionales. Ejemplo:
<div id="chatgpt-wrapper">
TODO EL CONTENIDO
</div>
```
## RESULTADO

[Sistema solar](https://franzbel-seo.github.io/simulacion-/)