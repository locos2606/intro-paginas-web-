Fundamentos de la Web: HTML y CSS
1. ¿Qué es HTML y cuál es su función en la web?
HTML (HyperText Markup Language o Lenguaje de Marcado de Hipertexto) es el esqueleto de prácticamente todas las páginas web. Su función principal no es definir cómo se ve una página, sino estructurar su contenido. Piensa en él como los cimientos y las paredes de una casa: le da un orden y un significado semántico a todo. Usando HTML, le dices al navegador qué es un título, qué es un párrafo, dónde va una imagen o un enlace.

2. ¿Qué es una etiqueta HTML y menciona las etiquetas más comunes?
Una etiqueta HTML es la unidad fundamental de HTML. Se usan para "marcar" o definir diferentes tipos de contenido. La mayoría de las etiquetas vienen en pares: una de apertura (<p>) y una de cierre (</p>).

Etiquetas más comunes:

<html>: La etiqueta raíz que envuelve todo el documento.

<head>: Contiene metadatos de la página (título, enlaces a CSS, etc.).

<title>: Define el título que aparece en la pestaña del navegador.

<body>: Contiene todo el contenido visible de la página.

<h1> a <h6>: Encabezados, del más importante (h1) al menos importante (h6).

<p>: Define un párrafo.

<a>: Crea un hipervínculo (enlace). Se usa con el atributo href.

<img>: Inserta una imagen. Se usa con los atributos src y alt.

<div>: Un contenedor genérico para agrupar otros elementos. Es clave para el diseño con CSS.

<span>: Un contenedor en línea para aplicar estilos a una pequeña porción de texto.

<ul> (unordered list) y <ol> (ordered list): Para crear listas con viñetas o números, respectivamente.

<li> (list item): Cada elemento dentro de una lista <ul> o <ol>.

3. ¿Qué es un atributo de una etiqueta HTML y menciona los más comunes?
Un atributo proporciona información adicional sobre una etiqueta HTML y siempre se especifica en la etiqueta de apertura. Modifican o configuran el comportamiento o la apariencia del elemento.

Atributos más comunes:

href (Hypertext Reference): Usado en la etiqueta <a>, especifica la URL de destino del enlace.

Ejemplo: <a href="https://www.google.com">Ir a Google</a>

src (Source): Usado en la etiqueta <img>, especifica la ruta de la imagen.

Ejemplo: <img src="imagenes/logo.png" alt="Logo de la empresa">

alt (Alternative text): Usado en <img>, provee un texto alternativo si la imagen no se puede cargar. Es crucial para la accesibilidad.

class: Asigna uno o más nombres de clase a un elemento para poder seleccionarlo con CSS o JavaScript.

Ejemplo: <p class="texto-importante error">Este es un aviso.</p>

id: Asigna un identificador único a un elemento en toda la página.

Ejemplo: <div id="menu-principal">...</div>

style: Permite aplicar estilos CSS directamente en la etiqueta (aunque no es la práctica recomendada).

4. ¿Qué es CSS y cómo se utiliza para el diseño web?
CSS (Cascading Style Sheets u Hojas de Estilo en Cascada) es el lenguaje que se utiliza para describir la presentación y el diseño de un documento HTML. Mientras que HTML es la estructura (la casa), CSS es la decoración (el color de las paredes, los muebles, la disposición de las habitaciones).

Se utiliza para controlar colores, fuentes, espaciados, tamaños, posiciones y hasta animaciones. Su poder radica en que separa el contenido (HTML) de la presentación (CSS), lo que hace el código mucho más organizado y fácil de mantener.

5. ¿Qué es una propiedad en CSS y menciona las propiedades más comunes?
Una propiedad CSS es el identificador que define qué aspecto del elemento se va a modificar. Cada propiedad tiene un valor asociado.

Propiedades más comunes:

color: Define el color del texto.

background-color: Define el color de fondo de un elemento.

font-size: Establece el tamaño de la fuente.

font-family: Especifica la familia tipográfica (ej. "Arial", "Verdana").

width y height: Definen el ancho y el alto de un elemento.

margin: Controla el espacio exterior de un elemento (entre él y otros elementos).

padding: Controla el espacio interior de un elemento (entre su contenido y su borde).

border: Define el borde de un elemento (grosor, estilo y color).

display: Especifica cómo se muestra un elemento (ej. block, inline, flex, grid).

position: Controla el método de posicionamiento de un elemento (static, relative, absolute, fixed).

6. ¿Qué es un selector en CSS y cuáles tipos existen?
Un selector CSS es el patrón que se usa para "seleccionar" los elementos HTML a los que quieres aplicar un conjunto de estilos. Es la primera parte de una regla CSS.

Tipos principales de selectores:

Selector de Tipo/Etiqueta: Selecciona todas las etiquetas de un tipo.

Ejemplo: p { color: blue; } (aplica a todos los párrafos).

Selector de Clase: Selecciona todos los elementos que tienen un atributo class específico. Se usa un punto (.).

Ejemplo: .texto-importante { font-weight: bold; }

Selector de ID: Selecciona un único elemento que tiene un atributo id específico. Se usa una almohadilla (#).

Ejemplo: #menu-principal { background-color: #f2f2f2; }

Selector Universal: Selecciona todos los elementos. Se usa un asterisco (*).

Ejemplo: * { box-sizing: border-box; }

Selectores de Atributo: Seleccionan elementos basados en sus atributos.

Ejemplo: input[type="text"] { border: 1px solid gray; }

Interactividad y Lógica: JavaScript
7. ¿Qué es JavaScript y cómo añade la interactividad a las páginas web?
JavaScript (JS) es un lenguaje de programación que permite implementar funcionalidades complejas en las páginas web. Si HTML es el esqueleto y CSS la apariencia, JavaScript es el sistema nervioso: se encarga de la lógica y la interactividad.

Añade interactividad permitiendo:

Manipular el DOM (Document Object Model): Puede cambiar el contenido HTML y los estilos CSS de la página en tiempo real sin necesidad de recargarla.

Responder a eventos del usuario: Puede ejecutar código cuando el usuario hace clic en un botón, mueve el ratón, presiona una tecla, etc.

Comunicarse con servidores: Puede enviar y recibir datos de un servidor en segundo plano (técnica conocida como AJAX/Fetch) para actualizar partes de la página.

Realizar cálculos y validaciones: Validar formularios antes de enviarlos, hacer cálculos matemáticos, etc.

8. ¿Cuáles son los tipos de datos primitivos en JavaScript?
Los tipos de datos primitivos son los datos más básicos y fundamentales. En JavaScript son 7:

string: Una secuencia de caracteres (texto). Ej: "Hola, mundo".

number: Un valor numérico, tanto enteros como decimales. Ej: 25, 3.1416.

boolean: Un valor lógico que solo puede ser true o false.

null: Representa la ausencia intencional de cualquier valor de objeto.

undefined: Indica que una variable ha sido declarada pero aún no se le ha asignado un valor.

symbol: Un valor único e inmutable, útil para claves de propiedades de objetos.

bigint: Para representar números enteros de tamaño arbitrariamente grande.

9. ¿Cómo funcionan las estructuras de control de flujo en JavaScript?
Las estructuras de control de flujo permiten que tu código tome decisiones y ejecute acciones repetitivas, dirigiendo el orden en que se ejecutan las instrucciones.

if / else: Ejecuta un bloque de código si una condición es verdadera (if), y opcionalmente, otro bloque si es falsa (else).

JavaScript

let edad = 18;
if (edad >= 18) {
  console.log("Es mayor de edad.");
} else {
  console.log("Es menor de edad.");
}
switch: Permite evaluar una expresión y ejecutar un bloque de código (case) que coincida con el valor de la expresión. Es útil cuando tienes múltiples condiciones a evaluar sobre la misma variable.

JavaScript

let dia = "lunes";
switch (dia) {
  case "lunes":
    console.log("Inicio de semana.");
    break;
  case "viernes":
    console.log("¡Casi fin de semana!");
    break;
  default:
    console.log("Otro día.");
}
Bucles (for, while, do...while): Se usan para repetir un bloque de código varias veces.

for: Ideal cuando sabes cuántas veces quieres que se repita el bucle.

JavaScript

for (let i = 0; i < 5; i++) {
  console.log("Iteración número: " + i);
}
while: Repite el bloque mientras una condición sea verdadera. La condición se evalúa antes de cada iteración.

JavaScript

let contador = 0;
while (contador < 3) {
  console.log("Contador: " + contador);
  contador++;
}
Buenas Prácticas y Herramientas
10. ¿Por qué es importante usar nombres significativos para variables y métodos?
Es una de las prácticas más importantes en la programación por varias razones:

Legibilidad: El código se lee muchas más veces de las que se escribe. Un nombre como usuariosActivos es infinitamente más claro que u o lista.

Mantenibilidad: Facilita que tú (en el futuro) u otros programadores entiendan rápidamente qué hace el código, reduciendo el tiempo para corregir errores o añadir nuevas funcionalidades.

Reducción de errores: Nombres claros ayudan a prevenir errores lógicos. Si una variable se llama precioConImpuesto, es menos probable que la uses por error como si fuera el precio sin impuesto.

Autodocumentación: Un buen nombre reduce la necesidad de escribir comentarios para explicar qué hace una variable o una función. El código se explica por sí mismo.

11. ¿Qué es una variable de entorno y por qué son importantes?
Una variable de entorno es una variable cuyo valor se establece fuera del programa, en el sistema operativo o en el entorno de ejecución (como un servidor). El programa puede acceder a estos valores en tiempo de ejecución.

Son importantes porque permiten:

Separar configuración de código: Mantienes datos sensibles (como contraseñas de bases de datos, claves de API, tokens secretos) fuera de tu código fuente. Esto es crucial para la seguridad, especialmente si usas sistemas de control de versiones como Git.

Configurar diferentes entornos: Puedes tener diferentes valores para desarrollo, pruebas y producción. Por ejemplo, en desarrollo tu app podría conectarse a una base de datos local (localhost), mientras que en producción se conectaría a una base de datos en la nube. Cambias el valor de la variable de entorno sin tocar el código.

Portabilidad: Facilitan que tu aplicación se ejecute en diferentes máquinas sin necesidad de modificar el código para cada una.

12. ¿Qué son las herramientas de desarrollo de Chrome y cómo se accede a ellas?
Las Herramientas de Desarrollo de Chrome (Chrome DevTools) son un conjunto de herramientas de depuración y creación de sitios web integradas directamente en el navegador Google Chrome. Son indispensables para cualquier desarrollador web.

Formas de acceder a ellas:

Clic derecho: Haz clic derecho en cualquier parte de una página web y selecciona "Inspeccionar".

Atajo de teclado:

En Windows/Linux: Ctrl + Shift + I o F12.

En Mac: Cmd + Option + I.

Menú de Chrome: Ve al menú de Chrome (los tres puntos verticales) -> "Más herramientas" -> "Herramientas para desarrolladores".

13. ¿Qué se puede hacer en el panel "Elements" de las herramientas de desarrollo?
El panel "Elements" es tu ventana al HTML y CSS de la página que estás viendo. Permite:

Inspeccionar el DOM: Ver la estructura HTML de la página en tiempo real.

Modificar HTML: Puedes editar, añadir o eliminar etiquetas y atributos directamente y ver los cambios al instante en la página. Es perfecto para probar cambios rápidos sin tener que modificar tus archivos fuente.

Inspeccionar y editar CSS: En el subpanel "Styles", puedes ver todas las reglas CSS que se aplican a un elemento seleccionado. Puedes activar/desactivar propiedades, cambiar sus valores y añadir nuevas reglas para experimentar con el diseño.

14. ¿Cómo se utiliza el panel "Console" y para qué es útil?
El panel "Console" es una línea de comandos interactiva para JavaScript dentro del navegador. Es extremadamente útil para:

Ver mensajes de log: Los desarrolladores usan console.log() en su código JavaScript para imprimir valores de variables y mensajes, lo que ayuda a entender qué está pasando en la aplicación.

Depurar errores: La consola muestra los errores de JavaScript que ocurren en la página, indicando el archivo y la línea donde ocurrió el problema.

Ejecutar JavaScript: Puedes escribir y ejecutar cualquier código JavaScript directamente en la consola para interactuar con la página, probar funciones o inspeccionar variables globales.

15. ¿Qué información se puede obtener del panel "Network" y por qué es importante?
El panel "Network" (Red) te permite monitorear todas las solicitudes de red que realiza la página web. Es vital para optimizar el rendimiento y depurar problemas de comunicación.

Información que puedes obtener:

Lista de recursos: Muestra todos los archivos que se descargan (HTML, CSS, JS, imágenes, fuentes, etc.).

Estado de las solicitudes: Indica si una solicitud fue exitosa (ej. 200 OK), si hubo un error del cliente (ej. 404 Not Found) o un error del servidor (ej. 500 Internal Server Error).

Tiempos de carga: Muestra cuánto tardó en descargarse cada recurso. Esto es clave para identificar cuellos de botella y mejorar la velocidad de la página.

Tamaño de los recursos: Te permite ver qué archivos son los más pesados y si necesitan ser optimizados (por ejemplo, comprimir una imagen).

Detalles de la solicitud/respuesta: Puedes inspeccionar los encabezados (headers), los datos enviados (payload) y la respuesta recibida de las llamadas a APIs.