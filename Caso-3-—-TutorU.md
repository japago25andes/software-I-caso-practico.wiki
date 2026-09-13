# 📚 Caso 3 — TutorU

### Material de trabajo para el grupo asignado a este caso

> [!WARNING]
> Este documento es para el grupo al que se le asignó el **Caso 3**. No lo
> compartan con otros grupos — cada equipo tiene un dominio de negocio
> distinto para que el ejercicio de análisis sea propio.

**Instrucciones:** lean la conversación completa antes de empezar a construir
nada. Es una transcripción de una entrevista de descubrimiento entre el
dueño de TutorU y una analista de negocio. A partir de ella, su grupo debe
construir el User Story Map completo (personas, épicas, actividades e
historias en 3 releases) y después el backlog en formato Jira con criterios
de aceptación en Gherkin. Consulten el plan del laboratorio
(`lab-story-mapping-plan.md`) para los pasos y entregables.

---

<br>

**Analista:** Buenas, cuénteme qué es TutorU y qué problema resuelve.

**Dueño:** Claro. En cualquier semestre hay estudiantes que ya vieron y entendieron bien una materia, y estudiantes que están enredados con esa misma materia en ese mismo momento. Hoy esa ayuda se da de boca en boca, por grupos de WhatsApp, sin ninguna organización ni garantía de que el tutor realmente sepa del tema. TutorU pone orden en eso: conecta estudiantes que dominan una materia con estudiantes que necesitan reforzarla, con la universidad verificando que el tutor sí tenga las bases.

**Analista:** Entiendo. ¿Quién da la tutoría y quién la recibe?

**Dueño:** El tutor — piensa en alguien como Daniel, que sacó una nota excelente en Cálculo el semestre pasado y quiere ayudar a otros además de ganarse un dinero extra. Y el estudiante que necesita ayuda, alguien como Valentina, que está viendo esa misma materia ahora y siente que en clase no le queda claro.

**Analista:** ¿Y del lado de la universidad, quién administra esto?

**Dueño:** El coordinador académico de la plataforma — hoy ese rol lo tiene el profesor Andrés. Su trabajo es verificar que cada tutor realmente haya cursado y aprobado bien la materia que ofrece, para que la tutoría tenga calidad de verdad.

**Analista:** Perfecto, ya tengo las tres personas. Recorramos el proceso completo, desde que Daniel entra por primera vez.

**Dueño:** Daniel se registra: nos dice qué materias domina, y adjunta su certificado de notas como respaldo.

**Analista:** ¿Eso se aprueba automáticamente?

**Dueño:** No. El profesor Andrés tiene que revisar el certificado y confirmar que Daniel realmente cursó y aprobó bien esa materia antes de aprobarlo como tutor. Si algo no cuadra, lo rechaza.

**Analista:** ¿Daniel se entera de esa decisión?

**Dueño:** Sí, le llega una notificación con el resultado, aprobado o con observaciones.

**Analista:** Una vez aprobado, ¿qué hace primero?

**Dueño:** Inicia sesión y arma su catálogo de materias que ofrece, con una descripción de su enfoque y una tarifa por sesión. También puede armar paquetes de varias sesiones — por ejemplo, un paquete de 4 sesiones de Cálculo con un pequeño descuento frente a pagarlas por separado.

**Analista:** Dos épicas entonces: el catálogo de materias, y los paquetes de sesiones. ¿Sin esto puede existir Daniel en la plataforma?

**Dueño:** No, sin catálogo no hay nada que ofrecer. Eso es indispensable desde el día uno, junto con poder iniciar sesión y ver su perfil.

**Analista:** ¿Cómo pasa de "ofrecer Cálculo" a "esta semana sí tengo horarios disponibles"?

**Dueño:** Ahí está lo importante: cada semana Daniel publica sus franjas horarias disponibles — por ejemplo, martes de 3 a 5pm y jueves de 4 a 6pm. Sin esa publicación semanal, nadie sabe cuándo realmente puede agendar con él.

**Analista:** ¿Eso lo revisa alguien antes de publicarse?

**Dueño:** No, es su decisión del día a día. Lo que sí controla el profesor Andrés es la apertura del periodo de agendamiento: al inicio de cada semana académica, él habilita que se puedan agendar tutorías, para no mezclar semanas de parciales con semanas normales, por ejemplo.

**Analista:** ¿Esa apertura del periodo es algo que necesitamos desde el lanzamiento?

**Dueño:** Puede esperar un poco. Lo urgente es que Daniel pueda publicar sus horarios disponibles.

**Analista:** Bien, pasemos a Valentina. Ya hay horarios disponibles publicados. ¿Qué hace ella?

**Dueño:** Entra, busca tutorías por materia — puede ver varios tutores que ofrecen Cálculo, con sus horarios disponibles y su tarifa — y va agregando las sesiones que le sirven a una especie de carrito de agendamiento. Puede reservar varias sesiones con distintos tutores en el mismo momento.

**Analista:** ¿Valentina también se tiene que registrar?

**Dueño:** Sí, igual que Daniel, y además tiene que registrar un medio de pago para poder pagar las sesiones dentro de la plataforma.

**Analista:** ¿Cómo termina la reserva?

**Dueño:** Con la confirmación. Ahí ese horario queda bloqueado para ambos, y se genera la reserva para que el profesor Andrés tenga visibilidad de la agenda general.

**Analista:** Todo este flujo — buscar por materia, carrito de agendamiento, cuenta de estudiante, confirmación — depende de que ya haya tutores publicando horarios. ¿Puede existir sin eso?

**Dueño:** No, necesita que ya haya oferta primero. Por eso viene después en el orden de construcción, aunque es tan importante como lo anterior.

**Analista:** Última parte: el profesor Andrés, con sesiones ya agendándose todos los días, ¿qué necesita?

**Dueño:** Necesita ver las sesiones agendadas y poder resolver conflictos de horario si dos tutorías chocan por error. Le debe llegar una notificación cada vez que se agenda una sesión nueva.

**Analista:** ¿Y reportes?

**Dueño:** Desde el principio, algo simple: un reporte de qué materias tienen tutores disponibles en este momento, como un inventario de oferta académica. Más adelante, reportes más completos: qué materias son las más solicitadas, qué tutores tienen mejor calificación, y un reporte de cancelaciones, porque eso nos dice si algo no está funcionando bien en la experiencia.

**Analista:** El reporte de materias más solicitadas suena a algo que necesita historial acumulado, no algo del día uno.

**Dueño:** Correcto, ese puede esperar. Lo urgente es el reporte simple de disponibilidad por materia.

**Analista:** ¿Algo más sobre la gestión general de tutores y estudiantes?

**Dueño:** Sí, el profesor Andrés necesita poder ver el listado completo de tutores y de estudiantes registrados, y en algún momento dar de baja a un tutor si acumula muchas cancelaciones o malas calificaciones.

**Analista:** El listado básico va desde el inicio, es gestión elemental. Dar de baja ya es una acción excepcional para cuando haya más historial.

**Dueño:** De acuerdo. Con esto creo que cubrimos todo el recorrido, desde que Daniel se registra hasta que el profesor Andrés gestiona la agenda general.

**Analista:** Perfecto, con esto tengo lo que necesito para armar el mapa completo.

---

<br>

> [!TIP]
> El "paquete de sesiones" con descuento es el equivalente de las canastas del
> caso ejemplo — una agrupación de varias unidades del catálogo en un solo
> producto. Revisen si en su mapa quedó como una épica separada o mezclada
> dentro del catálogo de materias; en el caso ejemplo quedaron separadas.
