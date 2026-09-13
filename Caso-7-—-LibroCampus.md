# 📖 Caso 7 — LibroCampus

### Material de trabajo para el grupo asignado a este caso

> [!WARNING]
> Este documento es para el grupo al que se le asignó el **Caso 7**. No lo
> compartan con otros grupos — cada equipo tiene un dominio de negocio
> distinto para que el ejercicio de análisis sea propio.

**Instrucciones:** lean la conversación completa antes de empezar a construir
nada. Es una transcripción de una entrevista de descubrimiento entre la
dueña de LibroCampus y un analista de negocio. A partir de ella, su grupo
debe construir el User Story Map completo (personas, épicas, actividades e
historias en 3 releases) y después el backlog en formato Jira con criterios
de aceptación en Gherkin. Consulten el plan del laboratorio
(`lab-story-mapping-plan.md`) para los pasos y entregables.

---

<br>

**Analista:** Buenas, cuénteme qué es LibroCampus y qué problema resuelve.

**Dueña:** Con gusto. Cada inicio de semestre es lo mismo: hay estudiantes de semestres avanzados con libros de texto que ya no van a volver a usar, acumulando polvo en un estante, y hay estudiantes nuevos que tienen que comprar esos mismos libros nuevos a precio completo porque no tienen forma fácil de encontrar a alguien que los venda usados. LibroCampus conecta a esos dos grupos dentro de la misma universidad, verificando que quien vende y quien compra sean realmente estudiantes activos.

**Analista:** Entiendo. ¿Quién vende los libros y quién los compra?

**Dueña:** La vendedora — piensa en alguien como Juliana, que está terminando la carrera y tiene una pila de libros de semestres anteriores que ya no necesita. Y el comprador, alguien como Nicolás, que acaba de empezar el semestre y necesita esos mismos libros sin gastar tanto como en una librería nueva.

**Analista:** ¿Y del lado de la universidad, quién administra esto?

**Dueña:** La coordinadora Sandra administra la plataforma. Su trabajo es verificar que cada persona que publica libros sea realmente un estudiante activo de la universidad, para evitar que terceros externos usen la plataforma para revender en volumen.

**Analista:** Perfecto, ya tengo las tres personas. Recorramos el proceso completo, desde que Juliana entra por primera vez.

**Dueña:** Juliana se registra: nos da su nombre y su número de matrícula, y sube una foto de su carné vigente.

**Analista:** ¿Ese registro se aprueba automáticamente?

**Dueña:** No. La coordinadora Sandra tiene que revisar el carné y confirmar que Juliana sea estudiante activa antes de aprobarla como vendedora. Si algo no cuadra, lo rechaza.

**Analista:** ¿Juliana se entera de esa decisión?

**Dueña:** Sí, le llega una notificación con el resultado, aprobada o con lo que debe corregir.

**Analista:** Una vez aprobada, ¿qué hace primero?

**Dueña:** Inicia sesión y publica su catálogo de libros usados: título, materia a la que pertenece, estado — nuevo, usado, o rayado — y precio. También puede armar paquetes de semestre — por ejemplo, todos los libros de un semestre específico de un programa, vendidos juntos con un mejor precio que comprarlos por separado.

**Analista:** Dos épicas entonces: el catálogo de libros individuales, y los paquetes de semestre. ¿Sin esto puede existir Juliana en la plataforma?

**Dueña:** No, sin catálogo no hay nada que vender. Eso es indispensable desde el día uno, junto con poder iniciar sesión y ver su perfil.

**Analista:** ¿Cómo pasa de "tener libros publicados en el catálogo" a "esta temporada sí los tengo disponibles"?

**Dueña:** Ahí está lo importante: al inicio de cada semestre, cuando empieza la temporada de matrículas, Juliana confirma cuáles de sus libros siguen disponibles con la cantidad exacta — porque puede que ya haya vendido alguno por fuera de la plataforma y no quiera que aparezca como disponible.

**Analista:** ¿Eso lo revisa alguien antes de publicarse?

**Dueña:** No, es su decisión. Lo que sí controla la coordinadora Sandra es abrir oficialmente la temporada de venta de textos al inicio de cada semestre, porque fuera de esas fechas la demanda es mucho menor y no tiene sentido tenerla activa todo el año de la misma forma.

**Analista:** ¿Esa apertura de temporada es algo que necesitamos desde el lanzamiento?

**Dueña:** Puede esperar un poco. Lo urgente es que Juliana pueda confirmar su disponibilidad de libros.

**Analista:** Bien, pasemos a Nicolás. Ya hay libros disponibles publicados. ¿Qué hace él?

**Dueña:** Entra, busca libros por materia o por programa académico, y va agregando los que necesita a un carrito de compras — normalmente varios libros de una vez, porque está armando todo el semestre.

**Analista:** ¿Nicolás también se tiene que registrar?

**Dueña:** Sí, igual que Juliana, y además tiene que registrar un medio de pago para poder pagar dentro de la plataforma.

**Analista:** ¿Cómo termina la compra?

**Dueña:** Con la confirmación. Ahí se descuenta la disponibilidad de esos libros, y se genera el pedido para que nosotros coordinemos la entrega, que normalmente es un punto de encuentro dentro del mismo campus.

**Analista:** Todo este flujo — búsqueda por materia, carrito, cuenta de comprador, confirmación — depende de que ya haya vendedores publicando disponibilidad. ¿Puede existir sin eso?

**Dueña:** No, necesita que ya haya oferta primero. Por eso viene después en el orden de construcción, aunque es tan importante como lo anterior.

**Analista:** Última parte: la coordinadora Sandra, con pedidos ya entrando, ¿qué necesita?

**Dueña:** Necesita ver los pedidos y coordinar el punto de entrega dentro del campus. Le debe llegar una notificación apenas entra un pedido nuevo.

**Analista:** ¿Y reportes?

**Dueña:** Desde el principio, algo simple: un reporte de qué libros están disponibles en este momento, como inventario general. Más adelante, reportes más completos: libros más vendidos, cuánto ha vendido cada vendedor, y un reporte de publicaciones reportadas por los compradores, por ejemplo si un libro llegó en peor estado del que se anunció.

**Analista:** El reporte de libros más vendidos suena a algo que necesita historial acumulado, no algo del día uno.

**Dueña:** Correcto, ese puede esperar. Lo urgente es el reporte simple de disponibilidad.

**Analista:** ¿Algo más sobre la gestión general de vendedores y compradores?

**Dueña:** Sí, la coordinadora Sandra necesita poder ver el listado completo de vendedores y de compradores registrados, y en algún momento dar de baja a un vendedor si acumula varios reportes de publicaciones engañosas.

**Analista:** El listado básico va desde el inicio, es gestión elemental. Dar de baja ya es una acción excepcional para cuando haya más historial.

**Dueña:** De acuerdo. Con esto creo que cubrimos todo el recorrido, desde que Juliana se registra hasta que la coordinadora Sandra gestiona un reporte de una publicación engañosa.

**Analista:** Perfecto, con esto tengo lo que necesito para armar el mapa completo.

---

<br>

> [!TIP]
> El estado del libro (**nuevo, usado o rayado**) es un dato que aparece una
> sola vez en la conversación, casi de pasada. Piensen si ese dato amerita
> su propio criterio de aceptación en la historia de publicar un libro — por
> ejemplo, qué pasa si un comprador reclama que el estado no correspondía a
> lo publicado.
