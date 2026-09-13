# 🚗 Caso 6 — CampusRuta

### Material de trabajo para el grupo asignado a este caso

> [!WARNING]
> Este documento es para el grupo al que se le asignó el **Caso 6**. No lo
> compartan con otros grupos — cada equipo tiene un dominio de negocio
> distinto para que el ejercicio de análisis sea propio.

**Instrucciones:** lean la conversación completa antes de empezar a construir
nada. Es una transcripción de una entrevista de descubrimiento entre la
dueña de CampusRuta y un analista de negocio. A partir de ella, su grupo debe
construir el User Story Map completo (personas, épicas, actividades e
historias en 3 releases) y después el backlog en formato Jira con criterios
de aceptación en Gherkin. Consulten el plan del laboratorio
(`lab-story-mapping-plan.md`) para los pasos y entregables.

---

<br>

**Analista:** Buenas, cuénteme qué es CampusRuta y qué problema resuelve.

**Dueña:** Con gusto. Todos los días llegan a la universidad cientos de carros con una sola persona adentro, muchos siguiendo casi la misma ruta desde barrios cercanos. Eso significa parqueaderos saturados, tráfico innecesario, y estudiantes que gastan en gasolina solos cuando podrían compartir el viaje con un compañero que vive a dos cuadras. CampusRuta conecta a estudiantes que manejan hacia el campus con estudiantes que necesitan un cupo, verificando que el conductor tenga todo en regla antes de ofrecer viajes.

**Analista:** Entiendo. ¿Quién maneja y quién necesita el cupo?

**Dueña:** El conductor estudiante — piensa en alguien como Felipe, que vive lejos y maneja todos los días hacia el campus, casi siempre con el carro medio vacío. Y el pasajero, alguien como Laura, que vive cerca de la ruta de Felipe pero no tiene carro y hoy depende de un transporte público que le toma el doble de tiempo.

**Analista:** ¿Y del lado de la universidad, quién administra esto?

**Dueña:** Bienestar universitario. Hoy ese rol lo tiene el coordinador Óscar. Su trabajo es verificar que cada conductor tenga licencia y SOAT vigentes antes de dejarlo ofrecer viajes — la seguridad de los estudiantes pasajeros es lo primero.

**Analista:** Perfecto, ya tengo las tres personas. Recorramos el proceso completo, desde que Felipe entra por primera vez.

**Dueña:** Felipe se registra: nos da los datos de su vehículo, y sube su licencia y el SOAT vigente.

**Analista:** ¿Ese registro se aprueba automáticamente?

**Dueña:** No, para nada. El coordinador Óscar tiene que revisar esos documentos y confirmar que estén vigentes antes de aprobar a Felipe como conductor. Si algo está vencido, lo rechaza.

**Analista:** ¿Felipe se entera de esa decisión?

**Dueña:** Sí, le llega una notificación con el resultado, aprobado o con lo que debe corregir.

**Analista:** Una vez aprobado, ¿qué hace primero?

**Dueña:** Inicia sesión y registra sus rutas habituales: desde dónde sale, hacia dónde va, y los puntos de encuentro intermedios. También puede armar rutas combinadas — por ejemplo, la ruta completa de ida y vuelta de toda la semana como un solo paquete, para el pasajero que quiere asegurar el cupo todos los días.

**Analista:** Dos épicas entonces: el catálogo de rutas, y las rutas combinadas semanales. ¿Sin esto puede existir Felipe en la plataforma?

**Dueña:** No, sin rutas registradas no hay nada que ofrecer. Eso es indispensable desde el día uno, junto con poder iniciar sesión y ver su perfil.

**Analista:** ¿Cómo pasa de "tener la ruta registrada" a "hoy sí tengo cupos"?

**Dueña:** Ahí está lo importante: Felipe publica sus cupos disponibles para cada día de la semana con la franja horaria exacta — por ejemplo, "martes y jueves salgo a las 6:15am, tengo 2 cupos". Sin esa publicación, nadie sabe si realmente hay espacio ese día.

**Analista:** ¿Eso lo revisa alguien antes de publicarse?

**Dueña:** No, es su decisión. Lo que sí controla el coordinador Óscar es habilitar el periodo académico: al inicio de cada semestre él habilita oficialmente el servicio de viajes compartidos, porque en época de vacaciones o receso no tiene sentido tenerlo activo.

**Analista:** ¿Esa habilitación del periodo es algo que necesitamos desde el lanzamiento?

**Dueña:** Puede esperar un poco. Lo urgente es que Felipe pueda publicar sus cupos disponibles de la semana.

**Analista:** Bien, pasemos a Laura. Ya hay cupos disponibles publicados. ¿Qué hace ella?

**Dueña:** Entra, busca rutas disponibles cerca de su punto de encuentro y su horario, y va agregando los viajes que necesita a un carrito — por ejemplo, reservando el cupo de lunes a viernes de una sola vez si Felipe ofrece esa semana completa.

**Analista:** ¿Laura también se tiene que registrar?

**Dueña:** Sí, igual que Felipe, y además tiene que registrar un medio de pago, porque el pasajero paga una tarifa simbólica por trayecto que ayuda a cubrir la gasolina del conductor.

**Analista:** ¿Cómo termina la reserva?

**Dueña:** Con la confirmación. Ahí ese cupo queda bloqueado para ella, y se genera la reserva para que el coordinador Óscar tenga visibilidad de cuántos estudiantes están usando el servicio.

**Analista:** Todo este flujo — búsqueda por horario y punto de encuentro, carrito, cuenta de pasajero, confirmación — depende de que ya haya conductores publicando cupos. ¿Puede existir sin eso?

**Dueña:** No, necesita que ya haya oferta primero. Por eso viene después en el orden de construcción, aunque es tan importante como lo anterior.

**Analista:** Última parte: el coordinador Óscar, con reservas ya entrando, ¿qué necesita?

**Dueña:** Necesita ver las reservas y monitorear qué tan ocupadas van las rutas. Le debe llegar una notificación cada vez que se confirma una reserva nueva.

**Analista:** ¿Y reportes?

**Dueña:** Desde el principio, algo simple: un reporte de qué rutas tienen cupos disponibles en este momento, como inventario general. Más adelante, reportes más completos: rutas más usadas, conductores mejor calificados por los pasajeros, y un reporte de incidentes reportados, porque la seguridad es la prioridad número uno de bienestar universitario.

**Analista:** El reporte de rutas más usadas suena a algo que necesita historial acumulado, no algo del día uno.

**Dueña:** Correcto, ese puede esperar. Lo urgente es el reporte simple de disponibilidad.

**Analista:** ¿Algo más sobre la gestión general de conductores y pasajeros?

**Dueña:** Sí, el coordinador Óscar necesita poder ver el listado completo de conductores y de pasajeros registrados, y en algún momento dar de baja a un conductor si su licencia vence y no la renueva o si acumula incidentes de seguridad.

**Analista:** El listado básico va desde el inicio, es gestión elemental. Dar de baja ya es una acción excepcional para cuando haya más historial.

**Dueña:** De acuerdo. Con esto creo que cubrimos todo el recorrido, desde que Felipe se registra hasta que el coordinador Óscar monitorea la ocupación de las rutas.

**Analista:** Perfecto, con esto tengo lo que necesito para armar el mapa completo.

---

<br>

> [!TIP]
> La verificación de licencia y SOAT se parece a la verificación de
> identidad del Caso 1, pero no es igual: aquí hay dos documentos distintos
> que vencen en fechas distintas. Piensen si eso merece un solo criterio de
> aceptación o dos separados cuando redacten el Gherkin de esa historia.
