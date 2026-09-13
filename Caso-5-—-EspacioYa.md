# 🏛️ Caso 5 — EspacioYa

### Material de trabajo para el grupo asignado a este caso

> [!WARNING]
> Este documento es para el grupo al que se le asignó el **Caso 5**. No lo
> compartan con otros grupos — cada equipo tiene un dominio de negocio
> distinto para que el ejercicio de análisis sea propio.

**Instrucciones:** lean la conversación completa antes de empezar a construir
nada. Es una transcripción de una entrevista de descubrimiento entre el
dueño de EspacioYa y una analista de negocio. A partir de ella, su grupo debe
construir el User Story Map completo (personas, épicas, actividades e
historias en 3 releases) y después el backlog en formato Jira con criterios
de aceptación en Gherkin. Consulten el plan del laboratorio
(`lab-story-mapping-plan.md`) para los pasos y entregables.

---

<br>

**Analista:** Buenas, cuénteme qué es EspacioYa y qué problema resuelve.

**Dueño:** Claro. Organizar un evento — un cumpleaños, un grado, una reunión de empresa — casi siempre choca con lo mismo: encontrar un espacio disponible, en la fecha correcta, con la capacidad correcta, y con la seguridad de que el lugar realmente cumple lo que promete en las fotos. Hoy eso se resuelve a punta de referidos y grupos de Facebook, sin ninguna garantía. EspacioYa conecta a dueños de espacios — salones, fincas, terrazas — con organizadores de eventos, verificando que cada espacio cumpla condiciones mínimas de seguridad antes de publicarse.

**Analista:** Entiendo. ¿Quién ofrece el espacio y quién lo organiza?

**Dueño:** El anfitrión — piensa en alguien como don Jairo, que tiene una finca a las afueras de la ciudad que renta para eventos los fines de semana. Y el organizador del evento, alguien como Natalia, que está organizando el grado de su hija y necesita un espacio para 80 personas en una fecha específica.

**Analista:** ¿Y del lado de ustedes como plataforma?

**Dueño:** Andrea administra la plataforma. Su trabajo es verificar que cada espacio tenga la documentación legal y de seguridad en regla — certificado de bomberos, plan de evacuación, ese tipo de cosas — antes de dejarlo publicar.

**Analista:** Perfecto, ya tengo las tres personas. Recorramos el proceso completo, desde que don Jairo entra por primera vez.

**Dueño:** Don Jairo se registra: nos cuenta quién es, dónde está su espacio, y sube la documentación del inmueble — certificado de seguridad y plan de evacuación.

**Analista:** ¿Ese registro se aprueba automáticamente?

**Dueño:** No, jamás. Andrea tiene que revisar esos documentos y confirmar que todo esté vigente y en regla antes de aprobar el espacio. Si falta algo, lo rechaza con observaciones.

**Analista:** ¿Don Jairo se entera de esa decisión?

**Dueño:** Sí, le llega una notificación con el resultado, aprobado o con lo que le falta corregir.

**Analista:** Una vez aprobado, ¿qué hace primero?

**Dueño:** Inicia sesión y registra sus espacios: nombre, fotos, capacidad máxima, y un precio base por día. También puede armar paquetes — por ejemplo, un paquete que junta el espacio con mobiliario y equipo de sonido incluido, en vez de cobrarlo todo por separado.

**Analista:** Dos épicas entonces: el catálogo de espacios, y los paquetes. ¿Sin esto puede existir don Jairo en la plataforma?

**Dueño:** No, sin espacios registrados no hay nada que ofrecer. Eso es indispensable desde el día uno, junto con poder iniciar sesión y ver su perfil.

**Analista:** ¿Cómo pasa de "tener el espacio registrado" a "esta fecha sí está disponible"?

**Dueño:** Ahí está lo importante: don Jairo publica su disponibilidad de fechas y horarios — por ejemplo, "el segundo sábado del mes está libre, pero el primero ya está apartado". Sin esa publicación de fechas específicas, nadie sabe realmente cuándo puede reservar.

**Analista:** ¿Eso lo revisa alguien antes de publicarse?

**Dueño:** No, es su decisión. Lo que sí controla Andrea es habilitar la temporada: al inicio de cada temporada alta, por ejemplo diciembre, ella habilita oficialmente las reservas de esa temporada, porque hay reglas especiales de anticipo y cancelación que aplican solo en esas fechas.

**Analista:** ¿Esa habilitación de temporada es algo que necesitamos desde el lanzamiento?

**Dueño:** Puede esperar un poco. Lo urgente es que don Jairo pueda publicar su disponibilidad de fechas normales.

**Analista:** Bien, pasemos a Natalia. Ya hay fechas disponibles publicadas. ¿Qué hace ella?

**Dueño:** Entra, busca espacios disponibles filtrando por fecha y capacidad mínima necesaria, y va agregando las opciones que le interesan a una especie de carrito — puede estar comparando varios espacios antes de decidirse, o incluso reservando más de uno si el evento lo requiere.

**Analista:** ¿Natalia también se tiene que registrar?

**Dueño:** Sí, igual que don Jairo, y además tiene que registrar un medio de pago, porque se cobra un anticipo para confirmar la reserva.

**Analista:** ¿Cómo termina la reserva?

**Dueño:** Con la confirmación. Ahí esa fecha queda bloqueada para ese espacio, y se genera la reserva para que Andrea tenga visibilidad y pueda coordinar el check-in del día del evento.

**Analista:** Todo este flujo — búsqueda por fecha y capacidad, carrito, cuenta de organizador, confirmación — depende de que ya haya anfitriones publicando disponibilidad. ¿Puede existir sin eso?

**Dueño:** No, necesita que ya haya oferta primero. Por eso viene después en el orden de construcción, aunque es tan importante como lo anterior.

**Analista:** Última parte: Andrea, con reservas ya entrando, ¿qué necesita?

**Dueño:** Necesita ver las reservas confirmadas y coordinar el check-in y check-out del día del evento con el anfitrión. Le debe llegar una notificación apenas se confirma una reserva nueva.

**Analista:** ¿Y reportes?

**Dueño:** Desde el principio, algo simple: un reporte de qué espacios están disponibles en este momento, como inventario general. Más adelante, reportes más completos: espacios más reservados, cuánto ha generado cada anfitrión, y un reporte de cancelaciones y anticipos retenidos, porque eso tiene implicaciones legales que hay que vigilar de cerca.

**Analista:** El reporte de espacios más reservados suena a algo que necesita historial acumulado, no algo del día uno.

**Dueño:** Correcto, ese puede esperar. Lo urgente es el reporte simple de disponibilidad.

**Analista:** ¿Algo más sobre la gestión general de anfitriones y organizadores?

**Dueño:** Sí, Andrea necesita poder ver el listado completo de anfitriones y de organizadores registrados, y en algún momento dar de baja a un anfitrión si su documentación de seguridad vence y no la renueva.

**Analista:** El listado básico va desde el inicio, es gestión elemental. Dar de baja ya es una acción excepcional para cuando haya más volumen.

**Dueño:** De acuerdo. Con esto creo que cubrimos todo el recorrido, desde que don Jairo se registra hasta que Andrea coordina el check-in de un evento.

**Analista:** Perfecto, con esto tengo lo que necesito para armar el mapa completo.

---

<br>

> [!TIP]
> El **anticipo** que paga Natalia para confirmar la reserva es un detalle
> parecido al depósito de garantía del Caso 1 — algo que aparece mencionado
> de pasada pero que probablemente merece su propio criterio de aceptación
> específico (¿qué pasa si se cancela? ¿se devuelve completo o parcial?).
> El diálogo no lo dice explícitamente — es una decisión que su grupo tiene
> que tomar y justificar.
