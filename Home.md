# Desarrollar un sitio web utilizando el framework Django que permita la gestión de los pedidos de la finca la marquesa

**Área:**  
PROYECTO PEDAGÓGICO INTEGRADO

**Autores:**  
- Fredy Alejandro Zapata Osorio  
- Juan Pablo Cardona Calderon  
- Hector Fabio Garcia Isaza

**Institución:**  
Politécnico Colombiano Jaime Isaza Cadavid  
Facultad de Ingeniería  
Técnico Profesional en Programación de Sistemas de Información  
Medellín – Colombia  
2024

---

## Contenido

1. [Descripción de la necesidad](#descripción-de-la-necesidad)
2. [Objetivo general](#objetivo-general)
3. [Objetivos específicos](#objetivos-específicos)
4. [Alcance](#alcance)
5. [Pregunta de investigación](#pregunta-de-investigación)
6. [Marco teórico](#marco-teórico)
7. [Requerimientos](#requerimientos)
8. [Proyectos similares](#proyectos-similares)
9. [Árbol de problemas](#árbol-de-problemas)
10. [Cronograma](#cronograma)
11. [Prototipo](#prototipo)
12. [Validación primer cuadrante](#validación-primer-cuadrante)
13. [Conclusiones Validación primer cuadrante](#conclusiones-validación-primer-cuadrante)
14. [Validación segundo cuadrante](#validación-segundo-cuadrante)
15. [Conclusiones Validación primer cuadrante (2)](#conclusiones-validación-primer-cuadrante-2)
16. [Bibliografía](#bibliografía)

---

## Descripción de la necesidad

La Finca **La Marquesa** de Santo Domingo, situada en el municipio de Santo Domingo, Antioquia, es reconocida por su producción agrícola, que incluye huevos, frutas y verduras frescas, así como semillas y fertilizantes.

La página facilitará el proceso de pedidos, brindando a nuestros clientes una experiencia de compra fácil y conveniente.

---

## Objetivo general

Desarrollar un sitio web utilizando el framework **Django** que permita la gestión de los pedidos de la finca La Marquesa.

---

## Objetivos específicos

- Realizar un análisis exhaustivo de las necesidades y desafíos específicos que enfrenta La Finca La Marquesa en su proceso de producción agrícola, identificando áreas de mejora en la gestión de pedidos, logística y atención al cliente, para evaluar las preferencias y expectativas de los clientes actuales y potenciales.
- Diseñar una plataforma de pedidos en línea que sea intuitiva y fácil de usar para los clientes, con una interfaz amigable que permita a los usuarios navegar sin dificultades y realizar pedidos de manera eficiente.
- Desarrollar la aplicación web según los requisitos establecidos en las etapas de análisis y diseño, garantizando que la aplicación sea escalable y pueda manejar un crecimiento futuro en la base de clientes.
- Implementar la plataforma de pedidos en línea de manera gradual, asegurando una transición sin problemas para los clientes existentes, realizando pruebas exhaustivas con usuarios reales para validar la funcionalidad y la seguridad de la aplicación, y permitiendo recopilar comentarios y retroalimentación de los usuarios para realizar mejoras continuas y mantener la estabilidad del sistema.

---

## Alcance

Los usuarios de la aplicación solo podrán **ver** y **agregar productos al carrito**, mientras que los **administradores** podrán:

- Crear productos.
- Agregar existencias al inventario.
- Cambiar de estado los pedidos.
- Crear nuevos usuarios.

> **Nota:** Esta aplicación no contará con una pasarela de pago.

### Administrador

- **Registro e inicio de sesión:** El usuario podrá iniciar sesión para autenticarse como administrador.
- **Productos:** Podrá crear productos.
- **Inventario:** Se visualizarán todos los productos disponibles y sus cantidades.
- **Pedidos:** Se mostrarán todos los pedidos generados por todos los usuarios.  
  Los administradores se encargan de entregar los pedidos en la finca y cambiar el estado de *Pendiente* a *Recibido*.

### Usuario

- **Registro e inicio de sesión:** Los usuarios podrán registrarse para realizar sus pedidos.
- **Productos:** Los usuarios podrán seleccionar los productos que desean agregar al pedido.
- **Pedidos:** Se visualizarán los pedidos realizados de cada usuario.

---

## Pregunta de investigación

**¿Cuál es la mejor forma para facilitar el proceso de pedidos de la finca La Marquesa?**

---

## Marco teórico

La agricultura desempeña un papel fundamental en la economía global al proporcionar alimentos y materias primas para diversas industrias. La creación de una plataforma de comercio electrónico para vender productos agrícolas aprovecha la tendencia de las compras en línea y ofrece la oportunidad de mejorar la accesibilidad y la eficiencia en la distribución de productos frescos.

La producción agrícola abarca una amplia variedad de cultivos, productos animales y productos relacionados, que se cultivan y cosechan en diferentes regiones. En este proyecto se centra en la finca **La Marquesa**, reconocida por su producción de huevos, frutas, verduras frescas, semillas y fertilizantes.

La demanda de productos agrícolas está influenciada por factores como la población, los hábitos alimenticios y las preferencias de los consumidores. El mercado es diverso, abarcando desde consumidores individuales hasta empresas y restaurantes.

Según un artículo de *Agronet*:  
> “El uso de plataformas de comercio electrónico disminuye los costos de transacción y los tiempos de almacenamiento; además, incrementa el crecimiento de estas organizaciones, cierra brechas geográficas y reduce la necesidad de intermediarios.”

Esto indica que el comercio en plataformas electrónicas ha tenido un crecimiento importante en los últimos años, ofreciendo a los consumidores una forma fácil de realizar compras desde cualquier lugar y en cualquier momento.

De igual forma, un artículo de la Universidad Cooperativa de Colombia menciona:  
> “El mercado campesino incrementa los ingresos de los productores, demostrando la importancia de la economía campesina para el abastecimiento de la ciudad. Propone a los gobiernos una estrategia de desarrollo basada en vínculos comerciales más justos entre el sector rural y urbano, ayudando a disminuir la pobreza en el campo y ofreciendo garantías para que los campesinos puedan vivir, cultivar y vender con seguridad sus productos, además de ser una oportunidad para aliviar el alto índice de desnutrición.”

Para el desarrollo de la plataforma se deben considerar aspectos como:

- Una interfaz de usuario intuitiva que facilite la navegación y la realización de pedidos.
- La integración de un sistema de gestión de inventario.
- La seguridad de los datos de los clientes.

Por último, la plataforma debe cumplir con las regulaciones y estándares locales y nacionales relacionados con la venta en línea de productos agrícolas, incluyendo regulaciones de seguridad alimentaria, leyes de protección al consumidor y políticas de privacidad, garantizando una solución web eficiente para la venta de productos agrícolas.

---

## Requerimientos

### Funcionales

#### RQF01
- **Tipo:** Funcional  
- **Área:** Gestión de Usuarios  
- **Descripción:** La aplicación debe permitir a los clientes crear y editar sus perfiles de usuario.  
- **Autor:** Cliente

#### RQF02
- **Tipo:** Funcional  
- **Área:** Gestión de Usuarios  
- **Descripción:** Los usuarios deben poder ingresar información personal, como nombre, dirección y preferencias de entrega.  
- **Autor:** Cliente

#### RQF03
- **Tipo:** Funcional  
- **Área:** Gestión de Usuarios  
- **Descripción:** Los clientes podrán actualizar su información cuando sea necesario.  
- **Autor:** Cliente

#### RQF04
- **Tipo:** Funcional  
- **Área:** Proceso de Pedidos  
- **Descripción:** Los clientes deben poder seleccionar los productos que desean comprar (huevos, frutas, verduras, semillas, fertilizantes, etc.).  
- **Autor:** Cliente

#### RQF08
- **Tipo:** Funcional  
- **Área:** Proceso de Pedidos  
- **Descripción:** Debe haber una opción para especificar la cantidad deseada de cada producto.  
- **Autor:** Cliente

#### RQF06
- **Tipo:** Funcional  
- **Área:** Administración de Inventarios  
- **Descripción:** La aplicación debe mantener un registro actualizado de los niveles de inventario para cada tipo de producto.  
- **Autor:** Cliente

### No funcionales

#### RQNF01
- **Tipo:** No Funcional  
- **Área:** Facilidad de Uso  
- **Descripción:** La página web debe ser intuitiva y fácil de navegar para los clientes.  
- **Autor:** Cliente

#### RQNF02
- **Tipo:** No Funcional  
- **Área:** Facilidad de Uso  
- **Descripción:** La interfaz debe ser clara y amigable, con instrucciones sencillas para realizar pedidos.  
- **Autor:** Cliente

#### RQNF03
- **Tipo:** No Funcional  
- **Área:** Plataforma Web  
- **Descripción:** La aplicación debe desarrollarse como una página web accesible desde cualquier navegador.  
- **Autor:** Cliente

#### RQNF04
- **Tipo:** No Funcional  
- **Área:** Almacenamiento de Datos  
- **Descripción:** Los datos de los clientes, pedidos y productos deben almacenarse de manera segura en una base de datos.  
- **Autor:** Cliente

#### RQNF05
- **Tipo:** No Funcional  
- **Área:** Almacenamiento de Datos  
- **Descripción:** Se debe garantizar la confidencialidad y la integridad de la información.  
- **Autor:** Cliente

---

## Proyectos similares

*(Sección reservada para información sobre proyectos similares.)*

---

## Árbol de problemas

*(Sección reservada para el árbol de problemas.)*

---

## Cronograma

*(Sección reservada para el cronograma.)*

---

## Prototipo

- **Página principal**
- **Inicio de sesión**
- **Registro**
- **Quiénes somos**

---

## Validación primer cuadrante

### Validación de usuario #1

- **Nombre y apellido:** Catalina Zapata  
- **Edad:** 21  
- **Vive en:** Medellín  

**Pregunta y Respuesta:**  
1. **¿Por qué es importante el proyecto?**  
   R: _Porque es una propuesta innovadora para ayudar a los campesinos a entrar y explorar nuevas tecnologías._  
2. **¿Por qué es útil la idea del proyecto?**  
   R: _Porque ayudaría a agilizar todo el sistema de pedidos._  

**Firma:** Catalina Zapata

---

### Validación de usuario #2

- **Nombre y apellido:** Angela Maria Suarez  
- **Edad:** 25 años  
- **Vive en:** Medellín  

**Pregunta y Respuesta:**  
1. **¿Por qué es importante el proyecto?**  
   R: _Porque aumentaría la rapidez con la que se entregan y generan los pedidos._  
2. **¿Por qué es útil la idea del proyecto?**  
   R: _Porque así ahorraríamos tiempo a la hora de realizar pedidos._  

**Firma:** Angela Suarez

---

### Validación de usuario #3

- **Nombre y apellido:** Cesar Rafael Gómez Cruz  
- **Edad:** 20 años  
- **Vive en:** Medellín  

**Pregunta y Respuesta:**  
1. **¿Por qué es importante el proyecto?**  
   R: _Es importante ya que normalmente estos procesos se hacen manualmente y un sitio web que haga todo esto suena muy ingenioso._  
2. **¿Por qué es útil la idea del proyecto?**  
   R: _Porque es una propuesta innovadora para ayudar a las personas del campo._  

**Firma:** César Gómez

---

### Validación de usuario #4

- **Nombre y apellido:** Juan Caicedo Rojas  
- **Edad:** 24 años  
- **Vive en:** Medellín  

**Pregunta y Respuesta:**  
1. **¿Por qué es importante el proyecto?**  
   R: _Porque facilitará las diversas tareas que se realizan en torno a los pedidos de la finca._  
2. **¿Por qué es útil la idea del proyecto?**  
   R: _Claro que sí, sería útil porque así no existirían los descuidos que muchas veces perjudican a los clientes de la finca._  

**Firma:** Juan Caicedo

---

## Conclusiones Validación primer cuadrante

Según las respuestas a las preguntas:

- **¿Por qué es importante el proyecto?**
- **¿Por qué es útil la idea del proyecto?**

Se concluye que los encuestados coinciden en que el proyecto es crucial, ya que aborda una necesidad real en el mercado rural.

---

## Validación segundo cuadrante

### Validación de usuario #1

- **Nombre y apellido:** Catalina Zapata  
- **Edad:** 21  
- **Vive en:** Medellín  

**Pregunta y Respuesta:**  
1. **¿Qué opina usted sobre el prototipo diseñado?**  
   R: _Estoy impresionada con el prototipo. Es evidente que se ha prestado atención a los detalles._  
2. **¿Qué mejoraría del prototipo?**  
   R: _Si tuviera que sugerir alguna mejora, tal vez me gustaría que se mostraran los productos y cómo se vería el catálogo._  

**Firma:** Catalina Zapata

---

### Validación de usuario #2

- **Nombre y apellido:** Angela Maria Suarez  
- **Edad:** 25 años  
- **Vive en:** Medellín  

**Pregunta y Respuesta:**  
1. **¿Qué opina usted sobre el prototipo diseñado?**  
   R: _Me gusta especialmente la sección de "Quiénes Somos", ya que resalta la labor de la finca y sus cualidades._  
2. **¿Qué mejoraría del prototipo?**  
   R: _Creo que el prototipo es excelente en su mayoría, pero consideraría agregar una sección de testimonios o reseñas de clientes para aumentar la credibilidad del sitio web._  

**Firma:** Angela Suarez

---

### Validación de usuario #3

- **Nombre y apellido:** Cesar Rafael Gómez Cruz  
- **Edad:** 20 años  
- **Vive en:** Medellín  

**Pregunta y Respuesta:**  
1. **¿Qué opina usted sobre el prototipo diseñado?**  
   R: _Me encanta el diseño del prototipo. Es limpio y fácil de navegar._  
2. **¿Qué mejoraría del prototipo?**  
   R: _El prototipo es genial en general, pero se podría agregar un mapa interactivo que muestre la ubicación exacta de la finca y brinde información sobre cómo llegar para quienes deseen visitarla._  

**Firma:** César Gómez

---

### Validación de usuario #4

- **Nombre y apellido:** Juan Caicedo Rojas  
- **Edad:** 24 años  
- **Vive en:** Medellín  

**Pregunta y Respuesta:**  
1. **¿Qué opina usted sobre el prototipo diseñado?**  
   R: _El prototipo me parece excelente. La combinación de colores y la disposición de los elementos lo hacen muy atractivo visualmente._  
2. **¿Qué mejoraría del prototipo?**  
   R: _Aunque el prototipo es muy bueno, creo que podría beneficiarse de una mayor integración con redes sociales, permitiendo compartir fácilmente los productos en plataformas como Instagram y Facebook._  

**Firma:** Juan Caicedo

---

## Conclusiones Validación primer cuadrante (2)

Según las respuestas sobre:

- **¿Qué opina usted sobre el prototipo diseñado?**
- **¿Qué mejoraría del prototipo?**

Se concluye que es importante considerar las recomendaciones de los encuestados. Estas señalan la ausencia de funcionalidades que se consideran relevantes para el proyecto, siempre que no excedan los límites del alcance previamente establecido.

---

## Bibliografía

- **AGRONET.** (24 de 08 de 2022). *Comercio electrónico optimiza mercado de frutas y verduras en Bogotá.*  
  Obtenido de [Agronet.gov.com](https://www.agronet.gov.co/Noticias/Paginas/Comercio-electr%C3%B3nico-optimiza-mercado-de-frutas-y-verduras-en-Bogot%C3%A1.aspx)

- **Martin Bojaca, J., & Delgado Benavides, G. I.** (2021). *Tienda virtual para los agricultores de Mercaorinoquia.*  
  Obtenido de [Universidad Cooperativa de Colombia](https://repository.ucc.edu.co/server/api/core/bitstreams/21e13ae9-b28a-419c-99e5-8c3f96df8e49/content)

- **La Casa del Granjero.** (2024). *Tienda de productos para mascotas.*  
  [lacasadelgranjero.com](https://www.lacasadelgranjero.com)

- **Finca el Ocaso.** (2024). *Tienda de café.*  
  [fincaelocasosalento.com/w](https://www.fincaelocasosalento.com/w)

- **Compra Agro.** (2024). *Tienda para agricultores colombianos.*  
  [comproagro.com](https://comproagro.com/)
