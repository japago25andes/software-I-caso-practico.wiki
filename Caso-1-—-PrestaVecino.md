# 🔧 Caso 1 — PrestaVecino

### Material de trabajo para el grupo asignado a este caso

> [!WARNING]
> Este documento es para el grupo al que se le asignó el **Caso 1**. No lo
> compartan con otros grupos — cada equipo tiene un dominio de negocio
> distinto para que el ejercicio de análisis sea propio.

**Instrucciones:** lean la conversación completa antes de empezar a construir
nada. Es una transcripción de una entrevista de descubrimiento entre el dueño
de PrestaVecino y una analista de negocio. A partir de ella, su grupo debe
construir el User Story Map completo (personas, épicas, actividades e
historias en 3 releases) y después el backlog en formato Jira con criterios
de aceptación en Gherkin. Consulten el plan del laboratorio
(`lab-story-mapping-plan.md`) para los pasos y entregables.

---

<br>

**Analista:** Buenas, gracias por el tiempo. Cuéntame en tus palabras qué es PrestaVecino y qué problema resuelve.

**Dueño:** Con gusto. La idea nació de algo muy simple: yo tengo un taladro que uso dos veces al año, y mi vecino tiene una escalera que también usa casi nunca. Comprar herramientas que se usan poquísimo es un gasto que casi nadie puede justificar, pero cuando las necesitas, las necesitas ya. PrestaVecino conecta a gente de un mismo barrio o conjunto para que se presten herramientas entre ellos, con una plataforma que da seguridad de por medio — porque prestarle algo a un desconocido da desconfianza si no hay nada que lo respalde.

**Analista:** Entiendo el problema. ¿Quién presta las herramientas y quién las pide prestadas?

**Dueño:** Tenemos al propietario, que es quien tiene las herramientas y las pone a disposición — piensa en alguien como don Gustavo, un señor de un conjunto residencial que tiene un taller completo en su garaje y casi no lo usa entre semana. Y está el vecino que necesita la herramienta, alguien como Sara, que vive tres torres más allá y de vez en cuando necesita un taladro, una escalera, una pulidora, cosas así.

**Analista:** ¿Y hay alguien de su lado, como empresa, que administre todo esto?

**Dueño:** Sí, nosotros. Tenemos un administrador de la plataforma — Mauricio es el que lidera ese equipo hoy — cuyo trabajo es que la gente confíe: verificar identidades, mediar si hay un daño o un retraso en la devolución, y mantener la plataforma funcionando bien.

**Analista:** Perfecto, ya tengo las tres personas. Recorramos el proceso completo, como si fuera la historia de don Gustavo entrando por primera vez. ¿Qué es lo primero que pasa?

**Dueño:** Don Gustavo se registra: nos da sus datos, su dirección, y — esto es importante — tiene que confirmar su identidad, porque no queremos gente prestando bajo un nombre falso.

**Analista:** ¿Ese registro se aprueba solo, o alguien lo revisa?

**Dueño:** No puede ser automático. Mauricio tiene que revisar cada solicitud y verificar que la identidad y la dirección sean reales antes de aprobar. Si algo no cuadra, la rechaza.

**Analista:** ¿Don Gustavo se entera de esa decisión?

**Dueño:** Claro, le llega una notificación diciéndole si quedó aprobado o si hay algo que corregir.

**Analista:** Una vez aprobado, ¿qué hace primero en la plataforma?

**Dueño:** Inicia sesión y empieza a subir su catálogo de herramientas: nombre, foto, estado, y una tarifa de alquiler por día. También puede armar "kits" — por ejemplo, un kit de jardinería que junta la podadora, los guantes y las tijeras en un solo paquete, porque casi siempre se piden juntos.

**Analista:** Dos cosas separadas entonces: el catálogo de herramientas individuales, y los kits. Sin esto, ¿don Gustavo puede existir de verdad en la plataforma?

**Dueño:** No, sin catálogo no hay nada que prestar. Eso es lo mínimo indispensable, junto con poder iniciar sesión y ver su perfil.

**Analista:** Entendido. Ahora, ¿cómo pasa de "tener herramientas registradas" a "esta semana sí las presto"?

**Dueño:** Ahí está el detalle importante: don Gustavo publica su disponibilidad semana a semana. No todas sus herramientas están libres todo el tiempo — él dice "esta semana tengo disponible el taladro y la escalera, esos dos días específicos". Y cada vez que publica, tiene que fijar el valor del depósito de garantía, porque si algo se daña, ese depósito cubre parte del costo.

**Analista:** ¿Eso lo revisa alguien, o se publica directo?

**Dueño:** Se publica directo, es su decisión como propietario. Lo que sí controla Mauricio es la zona: cada barrio o conjunto tiene que estar habilitado por nosotros antes de que empiece a funcionar el préstamo ahí, para asegurarnos de tener suficiente gente verificada en esa zona antes de abrirla al público.

**Analista:** Entonces esa habilitación de zona es algo que Mauricio hace, no algo que necesitamos desde el primer día si ya hay una zona piloto abierta, ¿cierto?

**Dueño:** Exacto, eso puede esperar un poco. Lo urgente es que don Gustavo pueda publicar disponibilidad y fijar el depósito.

**Analista:** Bien, pasemos a Sara. Ya hay herramientas disponibles publicadas. ¿Qué hace ella?

**Dueño:** Entra, busca por tipo de herramienta o por zona, y ve qué está disponible esta semana, con su tarifa y su depósito. Puede ir agregando varias herramientas a una lista si necesita más de una — por ejemplo la escalera y el taladro para el mismo proyecto de fin de semana.

**Analista:** Esa lista sería el equivalente a un carrito. ¿Ella también se tiene que registrar?

**Dueño:** Sí, igual que don Gustavo, y además tiene que registrar un medio de pago, porque ahí se cobra tanto la tarifa de alquiler como el depósito de garantía.

**Analista:** ¿Y cómo termina el proceso?

**Dueño:** Con la confirmación de la solicitud de préstamo. Ahí se descuenta la disponibilidad de esas herramientas para esas fechas, y se genera la solicitud para que nosotros la procesemos.

**Analista:** Todo esto — catálogo disponible, lista de préstamo, cuenta de vecino, confirmación — es la columna vertebral de la parte del consumidor, pero depende de que ya haya propietarios con herramientas publicadas. ¿Puede vivir sin lo anterior?

**Dueño:** No, necesita que ya haya oferta. Por eso viene después en el tiempo, aunque no menos importante.

**Analista:** Entiendo. Última parte: Mauricio, después de que ya hay préstamos activos, ¿qué necesita hacer día a día?

**Dueño:** Necesita ver las solicitudes de préstamo entrantes y coordinar la logística — confirmar que la entrega y la devolución quedaron bien. Le tiene que llegar una notificación cada vez que entra una solicitud nueva.

**Analista:** ¿Y reportes?

**Dueño:** Sí, desde el principio necesitamos algo simple: un reporte de inventario, para saber cuántas herramientas hay disponibles en total en la plataforma. Más adelante, reportes más elaborados: herramientas más prestadas, cuántos préstamos tuvo cada propietario, y sobre todo un reporte de incidentes — daños o devoluciones tardías reportadas — porque eso es clave para decidir si sacamos a alguien de la plataforma.

**Analista:** Ese reporte de incidentes suena más para cuando ya haya historial real, no para el lanzamiento.

**Dueño:** Correcto, ese puede esperar. Lo urgente es saber cuánto inventario tenemos disponible.

**Analista:** ¿Algo más que deba saber sobre la gestión de propietarios y vecinos en general?

**Dueño:** Sí — Mauricio también necesita poder ver el listado completo de propietarios y de vecinos registrados, y en algún momento dar de baja a alguien si acumula muchos incidentes o si deja de ser confiable.

**Analista:** El listado básico lo puedo poner desde el inicio, es gestión elemental. Dar de baja a alguien ya es una acción excepcional que puede esperar a que haya más volumen.

**Dueño:** Tiene sentido. Creo que con esto ya cubrimos todo el ciclo: desde que don Gustavo se registra, hasta que Mauricio cierra un préstamo con incidentes si los hubo.

**Analista:** Perfecto, con esto tengo suficiente para armar el mapa completo.

---

<br>

> [!TIP]
> Cuando terminen su mapa, revisen: ¿identificaron el depósito de garantía
> como algo que necesita su propio criterio de aceptación? Es un detalle que
> el dueño mencionó dos veces sin que se lo preguntaran directamente — ese
> tipo de repetición suele ser una pista de que algo es más importante de lo
> que parece a primera vista.
