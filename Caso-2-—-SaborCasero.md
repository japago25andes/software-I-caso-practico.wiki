# 🍲 Caso 2 — SaborCasero

### Material de trabajo para el grupo asignado a este caso

> [!WARNING]
> Este documento es para el grupo al que se le asignó el **Caso 2**. No lo
> compartan con otros grupos — cada equipo tiene un dominio de negocio
> distinto para que el ejercicio de análisis sea propio.

**Instrucciones:** lean la conversación completa antes de empezar a construir
nada. Es una transcripción de una entrevista de descubrimiento entre la
dueña de SaborCasero y un analista de negocio. A partir de ella, su grupo
debe construir el User Story Map completo (personas, épicas, actividades e
historias en 3 releases) y después el backlog en formato Jira con criterios
de aceptación en Gherkin. Consulten el plan del laboratorio
(`lab-story-mapping-plan.md`) para los pasos y entregables.

---

<br>

**Analista:** Buenas, cuénteme qué es SaborCasero y qué problema resuelve.

**Dueña:** Con mucho gusto. Yo crecí viendo a mi mamá cocinar para medio barrio los domingos, y nunca entendí por qué esa comida tan buena solo la conocíamos nosotros. Hay muchísimas personas que cocinan increíble en su casa y podrían vender, pero no tienen cómo llegarle a más gente, y del otro lado hay gente que está cansada de pedir siempre lo mismo en las apps grandes y quiere comida casera de verdad, hecha por alguien de su zona. SaborCasero conecta a esos dos mundos.

**Analista:** Entiendo. ¿Quién cocina y quién pide?

**Dueña:** El cocinero o cocinera casera — piensa en alguien como doña Marlene, que lleva años cocinando para su familia y quiere convertir eso en un ingreso extra sin montar un restaurante formal. Y el cliente, alguien como Esteban, que trabaja todo el día y quiere algo casero para el almuerzo sin cocinar él mismo.

**Analista:** ¿Y del lado de ustedes como plataforma?

**Dueña:** Ahí está Paula, nuestra administradora. Su trabajo es garantizar que lo que se vende sea seguro — verificar que cada cocinero tenga su carné de manipulación de alimentos al día, y mantener la calidad del servicio en general.

**Analista:** Perfecto, ya tengo las tres personas. Recorramos el proceso completo, desde que doña Marlene llega por primera vez.

**Dueña:** Ella se registra: nos cuenta quién es, dónde cocina, y sube su carné de manipulación de alimentos vigente.

**Analista:** ¿Ese registro se aprueba solo?

**Dueña:** No, para nada. Paula tiene que revisar el documento y verificar que el carné esté vigente y sea real antes de aprobar a un cocinero nuevo. Si algo no cuadra, lo rechaza.

**Analista:** ¿Doña Marlene se entera de esa decisión?

**Dueña:** Sí, le llega una notificación con el resultado — aprobada o con observaciones para corregir.

**Analista:** Una vez aprobada, ¿qué hace primero?

**Dueña:** Inicia sesión y arma su menú: qué platos prepara, con foto, descripción, y precio. También puede armar combos — por ejemplo, un combo de almuerzo ejecutivo que junta sopa, plato fuerte y jugo en un solo precio, porque eso es lo que más se vende.

**Analista:** Dos épicas ahí: el menú de platos individuales, y los combos. ¿Sin esto puede existir doña Marlene en la plataforma?

**Dueña:** No, sin menú no hay nada que ofrecer. Eso es indispensable desde el primer día, junto con poder iniciar sesión y ver su perfil.

**Analista:** ¿Cómo pasa de "tener un menú" a "hoy sí estoy cocinando"?

**Dueña:** Ahí está lo importante: cada día, o cada semana si prefiere, doña Marlene publica cuáles platos de su menú van a estar disponibles, con un cupo limitado — por ejemplo, "hoy tengo 15 porciones de ajiaco". Una vez se agotan esos cupos, ese plato desaparece de lo disponible aunque siga en el menú general.

**Analista:** ¿Eso lo revisa alguien antes de publicarse?

**Dueña:** No, es su decisión del día a día. Lo que sí controla Paula es la franja horaria de pedidos por zona: nosotros habilitamos en qué horarios se puede pedir domicilio en cada barrio, para asegurarnos de tener suficientes domiciliarios disponibles en esa zona y ese horario.

**Analista:** ¿Esa habilitación de franjas es algo que necesitamos desde el lanzamiento, o puede esperar si empezamos con una sola zona piloto ya habilitada?

**Dueña:** Puede esperar un poco. Lo urgente es que doña Marlene pueda publicar su disponibilidad del día con los cupos.

**Analista:** Bien, pasemos a Esteban. Ya hay platos disponibles publicados. ¿Qué hace él?

**Dueña:** Entra, ve el menú del día — de todos los cocineros disponibles en su zona — con fotos, precio y cupos restantes, y va agregando platos a su pedido. Puede pedir de varios cocineros distintos en el mismo pedido si quiere.

**Analista:** Eso sería el carrito de compras. ¿Esteban también se tiene que registrar?

**Dueña:** Sí, igual que doña Marlene, y además tiene que registrar un medio de pago para poder pagar dentro de la app.

**Analista:** ¿Cómo termina el pedido?

**Dueña:** Con la confirmación. Ahí se descuenta el cupo del plato pedido, y se genera el pedido para que nosotros coordinemos la entrega.

**Analista:** Todo este flujo —menú del día, carrito, cuenta de cliente, confirmación— depende de que ya haya cocineros publicando. ¿Puede existir sin eso?

**Dueña:** No, necesita que ya haya oferta primero. Por eso viene después en el orden de construcción, aunque para el negocio es tan importante como lo anterior.

**Analista:** Última parte: Paula, con pedidos ya entrando todos los días, ¿qué necesita?

**Dueña:** Necesita ver los pedidos que van llegando y coordinar qué domiciliario recoge cada uno. Le debe llegar una notificación apenas entra un pedido nuevo.

**Analista:** ¿Y reportes?

**Dueña:** Desde el principio, algo simple: un reporte de qué platos están disponibles ese día en toda la plataforma, como un inventario general. Más adelante, reportes más completos: platos más vendidos, cuánto vendió cada cocinero, y un reporte de reclamos o quejas relacionadas con higiene o calidad, porque eso es lo que más nos importa vigilar.

**Analista:** El reporte de reclamos suena a algo que necesita historial real acumulado, no algo del día uno.

**Dueña:** Exacto, ese puede esperar. Lo urgente es el reporte simple de disponibilidad.

**Analista:** ¿Algo más sobre la gestión general de cocineros y clientes?

**Dueña:** Sí, Paula necesita poder ver el listado completo de cocineros y de clientes registrados, y en algún momento dar de baja a un cocinero si acumula quejas de higiene graves.

**Analista:** El listado básico va desde el inicio, es gestión elemental. Dar de baja ya es una acción excepcional para cuando haya más volumen e historial.

**Dueña:** Totalmente de acuerdo. Con esto creo que cubrimos todo el recorrido completo, desde que doña Marlene se registra hasta que Paula gestiona un reclamo.

**Analista:** Perfecto, con esto tengo lo que necesito para armar el mapa.

---

<br>

> [!TIP]
> Fíjense en el detalle del **cupo limitado por plato** — no es lo mismo que
> "el plato existe o no existe" en el menú general. Esa diferencia entre
> "catálogo permanente" y "disponibilidad del día con cantidad limitada" es
> una distinción que vieron también en el caso ejemplo (catálogo de productos
> vs. oferta semanal) — aquí aparece con otras palabras, pero es la misma idea.
