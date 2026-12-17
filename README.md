# Black Hopes

**RPG de supervivencia por turnos en cuadrícula**, desarrollado en **Godot (GDScript)** con **SQLite** como núcleo de persistencia.

Proyecto de título · Técnico Universitario en Informática · Universidad Técnica Federico Santa María
Desarrollado por Sergio Aguirre Pardo y Benjamín Nudelman Ruiz · **Versión Alpha final, presentada en diciembre de 2026**

[![Cinemática inicial de Black Hopes](docs/video/cinematica.gif)](docs/video/black-hopes-cinematica.mp4)

*Cinemática inicial de la Alpha: el vigía avisa al caballero que el Elder lo llama. Haz clic en la imagen para ver el video en alta calidad y con sonido.*

> El código fuente está en un repositorio privado. Aquí se muestra el diseño, la arquitectura, las prácticas de desarrollo y el estado de la versión presentada.

![En la villa de la Orden](docs/img/aldea.png)

---

## El juego

Ucronía ambientada en 1492: la peste negra nunca retrocedió y acabó con los reinos de Europa, Asia y África. En las ruinas del antiguo Reino de Castilla, el jugador es un caballero de la Orden de los Caballeros de Cristo y recibe una misión: cruzar los Pirineos y llegar a la última orden médica de Europa, en los Alpes suizos, para entregar una posible cura llegada desde las Indias.

- **Movimiento y combate por turnos** sobre una grilla de casillas, donde cada estadística de los ítems influye en el resultado.
- **Supervivencia**: vida, infección, hambre y sed, con estados que penalizan al jugador.
- **Inventario con peso**: apilar, equipar, consumir, soltar objetos en el mapa y saquear cofres y cadáveres.
- **Mundo persistente**: cada objeto, NPC y animal recuerda dónde quedó, aunque el jugador salga de la zona o cierre el juego.

---

## Lo que trae la Alpha

| Área | Qué se implementó |
|---|---|
| Mundo | Zona 1 como mapa continuo de 128 × 96 casillas: castillo de la Orden, villa, muralla y más de 25 estructuras. Interiores como escenas propias (dormitorio, sala capitular) con transición al cruzar la puerta |
| Combate | Por turnos al estilo Stoneshard: probabilidad de acierto según precisión y esquiva (entre 5 % y 95 %), críticos con daño ×1,5, perforación contra armadura y desgaste del equipo. Armas cuerpo a cuerpo y a distancia (arco con flechas, alcance 7) |
| IA y NPCs | Enemigos que detectan y persiguen al jugador, NPCs caminantes y fijos, el Elder con diálogo, la guardia de la villa y animales de granja que persisten entre partidas |
| Inventarios | Mochila, cofres y cadáveres con la misma lógica: apilar, equipar, transferir conservando el desgaste y "tomar todo" hasta el límite de peso |
| Personaje | Equipo visible por capas (casco, torso, capa, guantes, grebas, botas) y expresiones de daño y enfermedad |
| Interfaz | HUD con barras de estado, arma equipada, registro de eventos y accesos rápidos; menú de clic derecho; perfiles de guardado; pausa; opciones; música y efectos de sonido |
| Narrativa | Cinemática inicial: el vigía avisa que el Elder llama al jugador |

---

## Desarrollo seguro

Black Hopes se diseñó con las mismas prácticas que protegen a un sistema que maneja datos reales. Un juego también recibe entradas del usuario, escribe en disco y puede cerrarse en el peor momento.

**Consultas parametrizadas.** Todo valor que viene del jugador (como el nombre de un perfil) viaja a la base de datos como parámetro (`query_with_bindings`) y nunca se concatena dentro de la consulta. Así se elimina de raíz la inyección SQL.

**Guardado atómico.** Cada guardado se ejecuta como un lote dentro de una transacción (`BEGIN … COMMIT`). Si una sola sentencia falla, se revierte todo con `ROLLBACK`: la partida queda como estaba o completamente actualizada, nunca a medias.

**Integridad garantizada por la base de datos.** Más de 60 claves foráneas activas (`PRAGMA foreign_keys = ON`) y más de 120 restricciones `CHECK` sobre rangos de vida, turnos, coordenadas y durabilidad. Aunque el código tuviera un error, la base de datos rechaza cualquier estado imposible.

**Resiliencia ante fallos.** Registro anticipado de escritura (`journal_mode = WAL`) para tolerar cierres inesperados, y escritura a disco en un hilo de trabajo con cola de tareas, para que el juego no se congele al guardar.

**Validación de entradas.** Los nombres de perfil se normalizan y se verifica que no existan duplicados antes de crear una partida. Los errores se informan al jugador con un mensaje claro, sin fallar en silencio.

**Pruebas negativas.** Suites de pruebas en SQL que intentan romper el esquema a propósito (guardar una espada como consumible, valores fuera de rango, cambiar el tipo de un ítem que ya tiene subtipo) y verifican que la base de datos lo rechace. Otras suites comprueban que el consumo de objetos descuente exactamente lo que debe.

**Control de cambios.** Desarrollo en ramas por funcionalidad, integradas mediante pull requests (29 PR y más de 200 commits). El esquema tiene versión (`PRAGMA user_version`) y los recursos gráficos aprobados se protegen con una verificación por hash que impide sobrescribirlos por error.

---

## Arquitectura

```mermaid
flowchart LR
    subgraph Godot["Godot · GDScript"]
        UI["UI y HUD<br/>menús, inventario, perfiles, opciones"]
        MEC["Mecánicas<br/>turnos, combate, IA, inventarios"]
        WORLD["Mundo<br/>mapas, estructuras, población"]
        GS["GameState<br/>estado de la partida en memoria"]
        DB["DatabaseManager<br/>cola de tareas en hilo propio"]
    end
    SQL[("SQLite<br/>archivo .db local")]
    UI --> MEC
    MEC --> GS
    WORLD --> GS
    GS --> DB
    DB -->|"transacciones<br/>parametrizadas"| SQL
```

- **DatabaseManager**: instancia única que inicializa y valida el esquema, activa las claves foráneas y ejecuta las consultas en un hilo de trabajo, con transacciones y reversión automática ante errores.
- **GameState**: estado de la partida en memoria (inventarios, contenedores, efectos activos), sincronizado con la base de datos en cada guardado.
- **TurnManager y Combate**: el reloj de turnos coordina al jugador, los enemigos y los NPCs; el combate resuelve acierto, crítico, daño y desgaste.
- **Población**: los enemigos, contenedores y animales de cada mapa se leen desde la base de datos, no desde la escena, para que el mundo sea persistente.
- **Jerarquía de ítems**: una clase base `Item` con subclases (`Weapon`, `Armor`, `Ammo`, `Consumable`) que reflejan la jerarquía de la base de datos.

---

## Modelo de datos

Esquema versión 6 con 48 tablas. Separa los **catálogos** (datos fijos del juego) del **estado transaccional** (lo que cambia en cada partida).

| Subsistema | Qué guarda |
|---|---|
| Dominios de referencia | Tipos de ítem, ranuras de equipo, tipos de daño, clases de armadura (espejo de los enums de GDScript) |
| Partida y jugador | Perfiles de guardado, estadísticas del personaje, ubicación en mapa y casilla |
| Objetos y posesiones | Catálogo de ítems con especialización ISA (armas, armaduras, munición, consumibles), inventario, ítems en el suelo |
| Contenedores | Cofres, cadáveres y sus inventarios, con el mismo formato que el del jugador |
| Entidades y población | Plantillas de NPC, instancias en el mundo, enemigos y animales por mapa |
| Entorno y narrativa | Mapas, misiones y progreso |

```mermaid
erDiagram
    Perfiles_Guardado ||--|| Jugador_Stats : tiene
    Jugador_Stats ||--|| Jugador_Ubicacion : "está en"
    Jugador_Stats ||--o{ Inventario_Jugador : posee
    Catalogo_Items ||--o{ Inventario_Jugador : referencia
    Catalogo_Items ||--o| Items_Arma : "es un"
    Catalogo_Items ||--o| Items_Armadura : "es un"
    Catalogo_Items ||--o| Items_Consumible : "es un"
    Items_Consumible ||--o{ Efectos_Consumible : aplica
    Contenedores ||--o{ Inventario_Contenedor : guarda
    Catalogo_Items ||--o{ Inventario_Contenedor : referencia
    Catalogo_Mapas ||--o{ Jugador_Ubicacion : contiene
    Catalogo_NPCs ||--o{ Instancias_NPCs : instancia
    Jugador_Stats ||--o{ Progreso_Misiones : avanza
    Catalogo_Misiones ||--o{ Progreso_Misiones : define
```

**Integridad**
- Especialización de ítems disjunta, impuesta con una clave foránea compuesta `(id_item, tipo)`.
- Los dominios cerrados son tablas, no listas fijas: agregar un tipo nuevo es un `INSERT`, no un `ALTER TABLE`.

---

## Capturas

| | |
|---|---|
| ![Combate](docs/img/combate.png) | ![Villa junto al río](docs/img/villa-rio.png) |
| Combate por turnos: daño, fallos y vida del enemigo | La villa junto al río, con el costo en turnos de cada paso |
| ![Inventario](docs/img/inventario.png) | ![Menú de pausa](docs/img/menu-pausa.png) |
| Inventario por categorías, con peso y detalle de cada ítem | Menú de pausa con guardado y opciones |
| ![Menú principal](docs/img/menu-principal.png) | ![Perfiles de guardado](docs/img/perfiles-guardado.png) |
| Menú principal | Perfiles de guardado: crear, cargar y eliminar |

### Flujo de menús

![Diagrama de menús](docs/img/diagrama-menus.png)

---

## Próximos pasos

- Sistema de Santidad: un medidor moral que cambia precios, diálogos y misiones disponibles
- Comercio con mercaderes y registro de misiones
- Nuevas zonas en el camino hacia los Pirineos
- Crafting, habilidades y perks

---

## Tecnologías

Godot Engine · GDScript · SQLite · DB Browser for SQLite / DBeaver · Blender y Python (pipeline de arte) · Git y GitHub

---

¿Te interesa ver más? Puedo mostrar el código en una entrevista.
Contacto: sergioaguirre.sec@gmail.com
