## 1. Logo del Equipo:
![image](https://github.com/JuanesPavas19/OmniLegents/assets/110475871/45fc9125-d07c-4edb-9ba7-22cc0b97e64f)

## 2. Modelo Verbal definitivo:
Omnilegents surge como una solución innovadora para ayudarte a mejorar o iniciar tu hábito de lectura de una manera más personalizada y efectiva. Nuestra plataforma web no solo te ofrece una amplia selección de libros, sino que también te brinda herramientas exclusivas para hacer de tu experiencia de lectura algo único y enriquecedor.

El proyecto consiste en desarrollar una aplicación de venta de libros que ofrezca diversas funcionalidades para mejorar la experiencia de los usuarios. El alcance del proyecto incluye la implementación de las siguientes características:
- Venta de libros: La plataforma permitirá a los usuarios navegar por una amplia selección de libros disponibles para la compra. Los usuarios podrán buscar libros por título, autor, género, entre otros criterios, y realizar compras de forma segura.
- Visualización de ofertas: La aplicación mostrará las mejores ofertas disponibles en libros, lo que permitirá a los usuarios aprovechar descuentos y promociones especiales.
- Dificultad de lectura: Se proporcionará información sobre la dificultad de lectura de los libros, lo que ayudará a los usuarios a elegir libros adecuados a su nivel de lectura.
- Reviews de libros: Los usuarios podrán registrar y consultar opiniones y reseñas de libros realizadas por otros usuarios. Esto les permitirá tomar decisiones informadas al momento de seleccionar qué libros comprar.
- Notas personales: Los usuarios podrán crear y gestionar notas personales relacionadas con los libros que han leído o planean leer. Estas notas les servirán para recordar aspectos importantes de la lectura, como citas destacadas, ideas principales, entre otros.
- Función de carrito de compra: Se implementará un carrito de compra que permita a los usuarios agregar y gestionar los libros seleccionados para la compra. Los usuarios podrán revisar su carrito, modificar la cantidad de libros y proceder al pago de forma conveniente.
- Recordatorios: La idea es que aunque no lleguemos a implementar un sistema robusto de logros o retos, por lo menos si incluyamos una opción de recordatorios simples para llevar al día lecturas propuestas.

Los actores involucrados en el proyecto son:
- Clientes: Personas interesadas en la lectura que utilizarán la aplicación para comprar libros, consultar ofertas, leer reseñas y gestionar sus notas personales.
- Administradores: Encargados de gestionar el contenido de la plataforma, incluyendo la actualización de catálogos de libros, la gestión de ofertas y promociones, y la moderación de reseñas de libros.

El beneficio de esta propuesta radica en proporcionar a los usuarios una plataforma integral donde puedan encontrar, comprar y gestionar sus lecturas de manera eficiente y personalizada. Además, la inclusión de funciones como la visualización de ofertas, la consulta de reseñas y la creación de notas personales añadirá valor a la experiencia del usuario y fomentará la participación activa de la comunidad lectora.

## 3. Diagrama de Clases
![image](https://github.com/JuanesPavas19/OmniLegents/assets/110475871/9e6b7b1b-bbc1-4a74-b022-6eaae779339f)

## 4. Diagrama de Arquitectura MVT:
![image](https://github.com/JuanesPavas19/OmniLegents/assets/110475871/22cca75f-5b8a-4ee8-9041-59d49c2c51b5)

#### Clases Repartidas para la entrega 1:
- Juan Pavas: Libro y Usuario.
- Andres Rua: Nota y Carrito.
- Jose Valencia: Review y Recordatorio.

### Guia de Estilo de Programación:
#### Python: 
- Utilizar el estilo de codificación [PEP 8](https://www.python.org/dev/peps/pep-0008/) para escribir código Python.
- Usar nombres descriptivos para variables, funciones, clases y métodos.
- Limita la longitud de las líneas de código a 79 caracteres.

#### HTML:
- Utilizar HTML semántico para mejorar la accesibilidad y la indexación del contenido por parte de los motores de búsqueda.
- Usar sangrías y espacios en blanco de manera consistente para mejorar la legibilidad del código HTML.
- Usar clases y IDs significativos y descriptivos en los elementos HTML para facilitar el mantenimiento y el desarrollo posterior.

#### CSS:
- Utilizar una metodología de organización de estilos CSS como BEM (Block, Element, Modifier) o SMACSS (Scalable and Modular Architecture for CSS) para mantener un código CSS limpio y modular.
- Minimizar el uso de estilos en línea y utiliza hojas de estilo externas siempre que sea posible para mejorar el mantenimiento y la reutilización del código.

### Reglas de Programación:
#### Controladores (Views)
- Cada vista debe ser responsable de una sola tarea y seguir el principio de responsabilidad única.
- Usar vistas basadas en clases (CBV) siempre que sea posible para fomentar la reutilización del código y mantener una estructura organizada.

#### Modelos
- Mantener los modelos simples y coherentes siguiendo el principio de diseño de base de datos relacional.
- Utilizar nombres de modelos en singular para mayor claridad y coherencia.

#### Vistas
- Todas las vistas deben devolver una respuesta HTTP válida, ya sea una página HTML, JSON u otro formato según sea necesario.
- Evitar la lógica de negocio compleja en las vistas y traslada la mayor parte de la lógica a los modelos o a funciones auxiliares.

#### Rutas (URLs)
- Cada URL debe estar asociada a una vista específica.
- Utilizar nombres de URL descriptivos y significativos para facilitar el mantenimiento y la comprensión del enrutamiento en tu aplicación.

#### Plantillas (Templates)
- Extiende del template base (base.html) en todas las plantillas para mantener una apariencia coherente en toda la aplicación.
- Utiliza la herencia de plantillas y los bloques de contenido para reutilizar el código HTML común en diferentes páginas.

#### Variables y Métodos
- Utilizar nombres descriptivos para las variables, como "tipo_usuario", para mejorar la comprensión del código y su mantenimiento.
- Utilizar nombres de métodos significativos y en mayúsculas con todas las letras iniciales, como "LibroListView", para seguir las convenciones de Python y mejorar la legibilidad del código.

## Funcionalidades Interesantes:
- Sistema de Lectura Amigable: La idea es que cuando veamos la página de un libro me muestre de cierto color acorde al número de páginas, ya que la idea es que el lector vaya poco a poco mejorando sus hábitos de lectura, si tiene menos de 300 páginas es verde, mayor a 600 es rojo y entre 300 y 600 naranja. (Se desarrolla en pages/libros/ show.html y a futuro en index.html line:23).

- Visualización de Precios y Ofertas: La idea es que cuando se listan los libros haya un indicador de precios en oferta y se muestren por colores los precios. Por ahora solo cambiaremos el color del precio a rojo cuando supera los 100000, las ofertas serán visibles desde el index en el futuro. (Show.html y a futuro en  index.html line:15).

- Carrito: A pesar de que todavía no se puede comprar en nuestra página, y que preferimos trabajar por etapas algunas clases, decidimos implementar la función de carrito para que el usuario pueda separar sus libros de interés (cart/index.html y views.py line:299).

- Ordenamiento por precio: Pensamos que otra forma de fomentar la lectura sea la de volverla más accesible, por lo que es ideal que lo libros más baratos se muestren primero. (Views.py line:55).

## Pantallazos: 
Libros debidamente ordenados (Vista Admin):
![image](https://github.com/JuanesPavas19/OmniLegents/assets/110475871/c1a7b0bc-86d3-496c-9e6b-299c107e8bfd)
Libros debidamente ordenados (Vista Cliente):
![image](https://github.com/JuanesPavas19/OmniLegents/assets/110475871/e5c46b1e-6bfc-4f5d-90a5-bf315ed4ff21)

- Función de Carrito:
![image](https://github.com/JuanesPavas19/OmniLegents/assets/110475871/57270f92-d59d-4e54-902e-4b5165e9a67e)

- registro e Inicio de Sesión:
![image](https://github.com/JuanesPavas19/OmniLegents/assets/110475871/7d5053af-ef26-4e81-a440-9a18b2aa1111)
Vista usuario con sesión Iniciada:
![image](https://github.com/JuanesPavas19/OmniLegents/assets/110475871/b3e1865e-8925-43f1-ab25-34538164aa06)

Vistas Comparadas de Inicio y Registro:
![image](https://github.com/JuanesPavas19/OmniLegents/assets/110475871/101d80ba-0358-4479-a7b9-f69f4251c05b)
