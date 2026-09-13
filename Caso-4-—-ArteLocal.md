# 🎨 Caso 4 — ArteLocal

### Material de trabajo para el grupo asignado a este caso

> [!WARNING]
> Este documento es para el grupo al que se le asignó el **Caso 4**. No lo
> compartan con otros grupos — cada equipo tiene un dominio de negocio
> distinto para que el ejercicio de análisis sea propio.

**Instrucciones:** lean la conversación completa antes de empezar a construir
nada. Es una transcripción de una entrevista de descubrimiento entre la
dueña de ArteLocal y un analista de negocio. A partir de ella, su grupo debe
construir el User Story Map completo (personas, épicas, actividades e
historias en 3 releases) y después el backlog en formato Jira con criterios
de aceptación en Gherkin. Consulten el plan del laboratorio
(`lab-story-mapping-plan.md`) para los pasos y entregables.

---

<br>

**Analista:** Buenas, cuénteme qué es ArteLocal y qué problema resuelve.

**Dueña:** Con gusto. Hay artesanos increíbles en pueblos y barrios de toda la región que hacen piezas únicas — cerámica, tejidos, joyería en semillas — y que solo pueden vender en la feria local una vez al mes, si les va bien. Mientras tanto, hay plataformas grandes llenas de manualidades hechas en serie que se hacen pasar por artesanales. ArteLocal quiere ser el espacio donde solo se vende artesanía real, verificada, y donde el artesano recibe el precio justo sin intermediarios que se queden con la mitad.

**Analista:** Entiendo. ¿Quién hace las piezas y quién las compra?

**Dueña:** El artesano — piensa en alguien como Rosalba, que hace cerámica en su taller desde hace quince años y quiere llegar a compradores fuera de su pueblo. Y el comprador, alguien como Tomás, que busca activamente piezas únicas y auténticas, y está dispuesto a pagar un poco más por saber que es artesanía real.

**Analista:** ¿Y del lado de ustedes como plataforma?

**Dueña:** Diego administra la feria virtual. Su trabajo es verificar que cada artesano realmente trabaje con técnica artesanal, no reventa de fábrica, y curar la calidad general de lo que se publica.

**Analista:** Perfecto, ya tengo las tres personas. Recorramos el proceso completo, desde que Rosalba entra por primera vez.

**Dueña:** Rosalba se registra: nos cuenta quién es, qué técnica trabaja, y sube evidencia de su taller — fotos del proceso, no solo del producto terminado.

**Analista:** ¿Ese registro se aprueba automáticamente?

**Dueña:** No, para nada. Diego tiene que revisar esa evidencia y confirmar que realmente es trabajo artesanal antes de aprobarla. Si algo no cuadra, la rechaza.

**Analista:** ¿Rosalba se entera de esa decisión?

**Dueña:** Sí, le llega una notificación con el resultado, aprobada o con observaciones sobre qué le falta demostrar.

**Analista:** Una vez aprobada, ¿qué hace primero?

**Dueña:** Inicia sesión y arma su catálogo de piezas: foto, descripción, técnica usada, y precio. También puede armar colecciones — por ejemplo, una colección navideña que agrupa varias piezas con una temática común, para que se vean juntas en la tienda.

**Analista:** Dos épicas entonces: el catálogo de piezas individuales, y las colecciones. ¿Sin esto puede existir Rosalba en la plataforma?

**Dueña:** No, sin catálogo no hay nada que vender. Eso es indispensable desde el día uno, junto con poder iniciar sesión y ver su perfil.

**Analista:** ¿Cómo pasa de "tener piezas en el catálogo" a "esta semana sí tengo unidades disponibles"?

**Dueña:** Ahí está lo importante: como cada pieza suele ser única o de tiraje muy limitado, Rosalba publica su producción disponible con la cantidad exacta de unidades — por ejemplo, "de este jarrón solo tengo 3 unidades esta temporada". Una vez se agotan, esa pieza deja de estar disponible aunque siga en el catálogo general.

**Analista:** ¿Eso lo revisa alguien antes de publicarse?

**Dueña:** No, es su decisión. Lo que sí controla Diego es la apertura de la feria virtual: cada mes o temporada, él habilita oficialmente el periodo de venta, para poder coordinar bien la logística de envío de piezas frágiles con los artesanos que van a participar.

**Analista:** ¿Esa apertura de temporada es algo que necesitamos desde el lanzamiento?

**Dueña:** Puede esperar un poco. Lo urgente es que Rosalba pueda publicar su producción disponible.

**Analista:** Bien, pasemos a Tomás. Ya hay piezas disponibles publicadas. ¿Qué hace él?

**Dueña:** Entra, ve el catálogo de piezas disponibles — con foto, técnica, artesano y unidades restantes — y va agregando piezas que le interesan a un carrito de compras.

**Analista:** ¿Tomás también se tiene que registrar?

**Dueña:** Sí, igual que Rosalba, y además tiene que registrar un medio de pago para poder pagar dentro de la plataforma.

**Analista:** ¿Cómo termina la compra?

**Dueña:** Con la confirmación. Ahí se descuenta la unidad disponible de esa pieza, y se genera el pedido para que nosotros coordinemos el envío, que suele necesitar empaque especial por ser piezas frágiles.

**Analista:** Todo este flujo — catálogo disponible, carrito, cuenta de comprador, confirmación — depende de que ya haya artesanos publicando producción. ¿Puede existir sin eso?

**Dueña:** No, necesita que ya haya oferta primero. Por eso viene después en el orden de construcción, aunque es tan importante como lo anterior.

**Analista:** Última parte: Diego, con pedidos ya entrando, ¿qué necesita?

**Dueña:** Necesita ver los pedidos y coordinar el envío con empaque adecuado para cada pieza. Le debe llegar una notificación apenas entra un pedido nuevo.

**Analista:** ¿Y reportes?

**Dueña:** Desde el principio, algo simple: un reporte de qué piezas hay disponibles en este momento en toda la plataforma, como inventario general. Más adelante, reportes más completos: piezas más vendidas, cuánto vendió cada artesano, y un reporte de piezas dadas de baja o devueltas por daños en el envío.

**Analista:** El reporte de piezas más vendidas suena a algo que necesita historial acumulado, no algo del día uno.

**Dueña:** Correcto, ese puede esperar. Lo urgente es el reporte simple de disponibilidad.

**Analista:** ¿Algo más sobre la gestión general de artesanos y compradores?

**Dueña:** Sí, Diego necesita poder ver el listado completo de artesanos y de compradores registrados, y en algún momento dar de baja a un artesano si se comprueba que no es trabajo artesanal genuino.

**Analista:** El listado básico va desde el inicio, es gestión elemental. Dar de baja ya es una acción excepcional para cuando haya más historial.

**Dueña:** De acuerdo. Con esto creo que cubrimos todo el recorrido, desde que Rosalba se registra hasta que Diego coordina un envío con empaque especial.

**Analista:** Perfecto, con esto tengo lo que necesito para armar el mapa completo.

---

<br>

> [!TIP]
> Noten la diferencia entre **catálogo** (lo que Rosalba puede llegar a
> vender alguna vez) y **producción disponible** (lo que realmente tiene en
> existencia ahora mismo, con unidades contadas). Esa distinción es la misma
> que vieron entre "administrar productos" y "ofertar productos" en el caso
> ejemplo — aquí se nota todavía más porque cada pieza es única.
