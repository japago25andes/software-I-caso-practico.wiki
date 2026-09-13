# 🧪 Laboratorio: De la conversación al backlog

### User Story Mapping en equipo — Ingeniería de Software I

> [!NOTE]
> **Tipo de actividad:** Laboratorio (grupal, en clase).
> **Ubicación sugerida en el curso:** Taller 4 — modelo de dominio, actividades e historias de usuario (semanas 11-12).
> **Nota y peso:** a definir por el docente en el momento de aplicarlo.
> **Modalidad:** grupos aleatorios de máximo 4 estudiantes, conformados en clase.

<br>

## 🧭 Contenido

- [🎯 Objetivos de aprendizaje](#-objetivos-de-aprendizaje)
- [📎 Relación con el caso ejemplo](#-relación-con-el-caso-ejemplo)
- [📚 Saberes previos](#-saberes-previos)
- [👥 Mecánica de grupos y reparto de casos](#-mecánica-de-grupos-y-reparto-de-casos)
- [🗂️ Los 7 casos](#️-los-7-casos)
- [🪜 Pasos de la actividad](#-pasos-de-la-actividad)
- [📦 Entregables](#-entregables)
- [✅ Guía de evaluación](#-guía-de-evaluación)
- [⚠️ Errores comunes a vigilar](#️-errores-comunes-a-vigilar)
- [⏱️ Tiempo estimado](#️-tiempo-estimado)
- [🛠️ Recursos de apoyo](#️-recursos-de-apoyo)

<br>

---

## 🎯 Objetivos de aprendizaje

Al terminar el laboratorio, cada estudiante debería ser capaz de:

1. **Extraer personas, épicas, actividades e historias de usuario a partir de lenguaje natural de negocio** — no de una lista de requisitos ya organizada, sino de una conversación real con sus vueltas, sus ambigüedades y sus pistas implícitas.
2. **Priorizar con criterio de negocio, no de facilidad técnica** — decidir qué historia va en qué release respondiendo *"¿puede existir el negocio sin esto?"*, tal como se modeló en el caso ejemplo.
3. **Construir un User Story Map completo en una herramienta real** (draw.io) con personas, backbone de épicas, actividades e historias organizadas en releases.
4. **Refinar historias de usuario a nivel de backlog** (formato tipo Jira), redactando **criterios de aceptación en Gherkin** (Dado / Cuando / Entonces) que sean verificables, no una simple repetición del título de la historia.
5. **Trabajar en equipo un mismo artefacto**, defendiendo y negociando decisiones de alcance — la parte más parecida a lo que van a vivir en un proyecto real.

<br>

## 📎 Relación con el caso ejemplo

Este laboratorio se apoya en el caso ya resuelto en clase, **Mercados Orgánicos**, del cual existen tres piezas de referencia:

| Pieza | Qué es | Para qué la usan aquí |
|---|---|---|
| 🗨️ `conversacion-descubrimiento.md` | La conversación de descubrimiento, con cajas **"Del diálogo al mapa"** que explican el razonamiento | Es el *ejemplo resuelto* — la técnica que van a replicar |
| 📋 `mapa-historias-usuario.md` | El backlog completo transcrito en texto | Referencia de nivel de detalle esperado |
| 🖥️ `mapa-historias-usuario.html` | El mapa interactivo (backbone + releases + foco por stakeholder) | Referencia visual de cómo se ve un mapa terminado |

> [!IMPORTANT]
> **Diferencia clave y deliberada:** las 7 conversaciones de este laboratorio **no** traen fases tituladas ni cajas de respuesta como el ejemplo. Son diálogos naturales — igual que una entrevista real no llega organizada en épicas. Identificar esa estructura escondida en el lenguaje del dueño **es precisamente lo que se evalúa**. El ejemplo les enseña *cómo* buscar esas pistas; el laboratorio les pide encontrarlas solos.

<br>

## 📚 Saberes previos

Antes de este laboratorio el estudiante ya debe conocer:

- Qué es una historia de usuario y el formato *Como / Quiero / Para*.
- La diferencia entre épica, actividad e historia de usuario (visto con el caso ejemplo).
- Criterios INVEST para una buena historia de usuario.
- Sintaxis básica de Gherkin (`Dado` / `Cuando` / `Entonces`) — si no se ha visto formalmente, dedicar 10 minutos al inicio del laboratorio a un ejemplo rápido (ver [Recursos de apoyo](#️-recursos-de-apoyo)).
- Manejo básico de draw.io (formas, conectores, colores) — no requiere experiencia previa, la interfaz es intuitiva.

<br>

## 👥 Mecánica de grupos y reparto de casos

1. En clase, se conforman grupos aleatorios de **máximo 4 estudiantes**.
2. Se reparte **1 caso por grupo** de los 7 disponibles, también al azar (por ejemplo, sacando papelitos o con un generador de números aleatorios).
3. Si hay más de 7 grupos, el docente decide si repite casos entre dos grupos (recomendado: si dos grupos comparten caso, que no se sienten juntos, para que el ejercicio de análisis siga siendo individual por grupo) o si ajusta el tamaño de los grupos.
4. Si hay menos de 7 grupos, simplemente sobran casos — pueden quedar como banco de ejercicios extra o para una segunda cohorte.

Los 7 casos están diseñados con la **misma forma** que el caso ejemplo (3 personas con el mismo patrón de roles, proceso de negocio en 4 momentos, ~18-20 épicas repartidas en 3 releases), así que ningún grupo tiene una ventaja o desventaja objetiva por el caso que le tocó — lo que cambia es el dominio de negocio, no la dificultad.

<br>

## 🗂️ Los 7 casos

| # | Caso | 🌱 Quien ofrece | 🧺 Quien consume | ⚖️ Quien administra |
|:---:|---|---|---|---|
| 1 | 🔧 **PrestaVecino** — alquiler de herramientas entre vecinos | Propietario de herramientas | Vecino que alquila | Administrador de la plataforma |
| 2 | 🍲 **SaborCasero** — domicilios de comida casera | Cocinero(a) casero(a) | Cliente que pide domicilio | Administrador de la plataforma |
| 3 | 📚 **TutorU** — tutorías académicas entre estudiantes | Estudiante tutor | Estudiante que necesita tutoría | Coordinador académico |
| 4 | 🎨 **ArteLocal** — marketplace de artesanías locales | Artesano | Comprador | Administrador de la feria virtual |
| 5 | 🏛️ **EspacioYa** — alquiler de espacios para eventos | Anfitrión del espacio | Organizador del evento | Administrador de la plataforma |
| 6 | 🚗 **CampusRuta** — transporte compartido universitario | Conductor estudiante | Pasajero estudiante | Administrador de bienestar universitario |
| 7 | 📖 **LibroCampus** — compra/venta de libros de texto usados | Estudiante vendedor | Estudiante comprador | Administrador de la plataforma |

Cada caso vive en su propio archivo (`lab-caso-1-herramientas.md` … `lab-caso-7-libros.md`) para que se pueda repartir uno solo por grupo sin que vean los demás casos.

<br>

## 🪜 Pasos de la actividad

> [!TIP]
> Estos pasos replican, en orden, el mismo camino que siguió la analista en el
> caso ejemplo: primero entender el negocio y a las personas, luego el
> backbone, luego las historias, y solo al final los criterios de aceptación.
> Saltarse pasos (ir directo a escribir historias sin identificar épicas)
> suele producir mapas desordenados.

1. **Lectura individual (10 min).** Cada integrante lee la conversación asignada por su cuenta y subraya: nombres de personas, verbos de negocio que se repiten, y frases que suenen a "esto es indispensable" o "esto puede esperar".
2. **Puesta en común — identificar personas y backbone (20-25 min).** En grupo, listan las 3 personas con su descripción, y arman el backbone de épicas agrupándolas en los momentos del proceso que vean (no hace falta usar 4 grupos exactos como el ejemplo — usen los que tenga sentido para su caso).
3. **Montar el mapa en draw.io (30-35 min).** Personas arriba, backbone de épicas, actividades debajo de cada épica, y luego las historias de usuario ubicadas en 3 bandas de release horizontales — igual que el mapa interactivo de referencia. Cada tarjeta debe indicar a qué actor pertenece.
4. **Pasar el backlog a formato Jira (25-30 min).** En una hoja de cálculo o tablero Jira real, una fila por historia con las columnas de la sección [Entregables](#-entregables), incluyendo el criterio de aceptación en Gherkin.
5. **Cierre — 1 decisión que discutieron (5 min por grupo, opcional en plenaria).** Cada grupo cuenta brevemente una historia que discutieron mucho para decidir en qué release iba, y por qué.

<br>

## 📦 Entregables

Cada grupo entrega **dos artefactos**, con los nombres de los integrantes:

### 1. Mapa en draw.io
- Las 3 personas con su descripción.
- Backbone de épicas (agrupadas visualmente por momento del proceso).
- Actividades debajo de cada épica.
- Historias de usuario ubicadas en 3 bandas de release.
- Cada tarjeta identifica el actor dueño (🌱/🧺/⚖️).

### 2. Backlog tipo Jira
Tabla (Excel, Sheets, o Jira real) con estas columnas:

| ID | Épica | Historia (Como / Quiero / Para) | Criterios de aceptación (Gherkin) | Release | Prioridad |
|---|---|---|---|---|---|
| HU-01 | … | Como \<actor\>, quiero \<acción\>, para \<beneficio\> | **Dado** … **Cuando** … **Entonces** … | R1/R2/R3 | Alta/Media/Baja |

> [!TIP]
> Un buen criterio de aceptación en Gherkin describe un **caso concreto y
> verificable**, no repite el título de la historia. Ejemplo débil: *"Dado que
> quiero editar el producto, cuando lo edito, entonces queda editado"* (no
> dice nada nuevo). Ejemplo fuerte: *"Dado un producto ya publicado, cuando el
> productor cambia el precio y guarda, entonces el nuevo precio se refleja
> inmediatamente en el catálogo que ve el consumidor."*

<br>

## ✅ Guía de evaluación

> [!NOTE]
> Estos son **niveles de logro por criterio**, no una nota. El docente asigna
> el peso y la escala numérica que prefiera al aplicar la actividad en clase.

| Criterio | 🟢 Logrado | 🟡 Parcial | 🔴 No logrado |
|---|---|---|---|
| **Personas** | Las 3 personas están identificadas con descripción propia, coherente con la conversación | Identifica las personas pero con descripción genérica o incompleta | Faltan personas o están mezcladas con actividades |
| **Épicas y actividades** | Agrupación clara y con nombres que reflejan capacidades de negocio, no pantallas | Agrupación presente pero con solapes o épicas mal nombradas | No hay separación clara entre épica y actividad |
| **Historias de usuario** | Formato correcto, cada una es independiente y verificable (criterios INVEST) | Formato correcto pero algunas historias son demasiado grandes o vagas | Historias mezcladas con actividades o sin formato Como/Quiero/Para |
| **Priorización en releases** | Cada historia en su release con una justificación de negocio defendible | La mayoría bien ubicada, pero con 2-3 decisiones sin criterio claro | Todo (o casi todo) quedó en un solo release |
| **Criterios de aceptación (Gherkin)** | Casos concretos y verificables, cubren al menos un caso alterno o de error por historia relevante | Gherkin presente pero solo repite el título de la historia | Sin criterios de aceptación, o sin formato Gherkin |
| **Mapa en draw.io** | Completo, legible, con actor identificado por tarjeta | Completo pero desordenado o difícil de leer | Incompleto o sin estructura de releases |
| **Trabajo en equipo** | Evidencia de discusión real (ej. en el cierre) y reparto equilibrado | Participación desigual mencionada por el propio grupo | Trabajo hecho por una sola persona |

<br>

## ⚠️ Errores comunes a vigilar

- **Confundir actividad con historia de usuario.** "Gestionar pedidos" es una actividad; "Listar pedidos por fecha" es la historia.
- **Historias sin criterio de aceptación verificable**, o criterios que solo repiten el título.
- **Todo en Release 1** porque "es más fácil no decidir" — recuérdeles la pregunta guía: *¿puede existir el negocio sin esto?*
- **Copiar la estructura del caso ejemplo sin adaptarla** al dominio propio (por ejemplo, dejar "canasta" en vez de traducirlo al equivalente de su caso).
- **Historias demasiado grandes** ("Gestionar todo el catálogo") que en realidad esconden 4 o 5 historias distintas.
- **Olvidar el actor dueño de cada tarjeta** en el mapa de draw.io — sin eso, no se puede aplicar después ningún filtro ni saber quién usa qué.

<br>

## ⏱️ Tiempo estimado

**90-120 minutos** en una sola sesión de laboratorio, o repartido en dos sesiones cortas (lectura + backbone en la primera, historias + Jira en la segunda). Ajustable según el tiempo disponible en el parcelador.

<br>

## 🛠️ Recursos de apoyo

- Caso ejemplo resuelto: `conversacion-descubrimiento.md`, `mapa-historias-usuario.md`, `mapa-historias-usuario.html`.
- Plantilla mínima de Gherkin para proyectar en clase:
  ```gherkin
  Escenario: <nombre corto del caso>
    Dado <una condición inicial concreta>
    Cuando <la acción que realiza el actor>
    Entonces <el resultado verificable esperado>
  ```
- draw.io (gratuito, sin instalación: [app.diagrams.net](https://app.diagrams.net)) — plantilla en blanco, usar la misma paleta del mapa interactivo de referencia (🟩 épica, 🟪 actividad, 🟨 historia) si quieren mantener consistencia visual con el ejemplo.
- Los 7 casos: `lab-caso-1-herramientas.md` a `lab-caso-7-libros.md`.
