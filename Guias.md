# Seleccionando en qué contribuir

Tratá de seleccionar las tareas en las que te sientas cómodo y/o seguro. Si lo que se pide es algo en lo que nunca trabajaste, pero igual querés intentarlo, recordá que tenés a disposición el [Discord](https://discord.gg/KrtbfaQ) de la comunidad para sacarte todas las dudas que vayan surgiendo, así como también el [foro](https://github.com/gamerevar/proyecto-comunitario-1-gd/discussions) en el repositorio,

Antes de comenzar a realizar una tarea, es buena costumbre **discutirla primero** con tu _lead_ o el resto del equipo para ver cúal es la mejor manera de llevarla a cabo e integrarla al proyecto. Tampoco olvides **mantener a tu equipo actualizado** con lo que estás haciendo para evitar contratiempos. 

Consultá el **Game Design Document** en el _deck_ de _Codecks_ de tu proyecto ya que este tiene toda la información actualizada acerca de las mecánicas del juego y cómo deben ser implementadas.

# Qué podes y qúe no

- No actualices la versión del engine.
- No agregues/actualices plugins o packages que el proyecto pudiera estar usando.
- No borres nada que no esté estrictamente relacionado con lo que vos estas trabajando.
- No agregues escenas, assets o scripts que no sean exclusivamente de la tarea que estés llevando a cabo, como ser tests o prototipos.
- No agregues contenido que pueda resultar ofensivo.
- No utilices ningún tipo de asset o código que no sea 100% creación tuya o que no tenga explícitamente una licencia abierta.

En caso de dudas, consultá en el [Discord](https://discord.gg/KrtbfaQ) de la comunidad primero. Cualquier violación a lo antepuesto nos reserva el derecho de expulsarte del proyecto.

# Aprobaciones

Los _lead_ de cada área podrán aprobar o desaprobar las contribuciones ya sea por cuestiones técnicas o por mantener una coherencia con el resto del proyecto y en tales casos se explicará la razón de tal decisión. Más allá de esto, los _project managers_ tienen la **decisión final de todo** lo que se va a subir al repo y pueden incluso rechazar lo que se aprobó previamente en otra instancia.

# Miscelaneos

- Los archivos **individuales** deben ser menores a **100MB** por ser un límite GIT.
- Recordá hacer un pull frecuente del _master_ para tener siempre tu repositorio local actualizado. 
- Recordá que **no está permitido** hacer un _pull request_ directo a el master branch.
- Siempre trabajá sobre tu propia branch y a esta asignale un nombre (puede ser la _$card_id_ de Codecks) que esté relacionado con la tarea que estés haciendo.

## Discusiones

_GitHub_ provee una herramienta muy similar al formato de un _foro_ llamado **Discussions* donde podés crear temas por categorias y hasta relacinarlos a un _issue_. Se accede desde la barra de navegación superior:

![](https://i.ibb.co/vHWmDr4/firefox-8wq-WKk5-Lwe.png)

Podés abrir una discusión acerca de lo que quieras. Hay diferentes categorías y formatos. Considerá esta sección como un lugar para expandir sobre aquello que quieras preguntar, sugerir o comunicar.

## Issues

Los _issues_ se acceden también desde la barra de navegación superior:

![](https://i.ibb.co/MBmnzry/firefox-shf2-SQ7-QJa.png)

Utilizá esta herramienta para reportar bugs, para solicitar nuevos features o para mantener un registro de aquello que necesita ser implementando o cambiado en el proyecto. 

Cuando crees un nuevo _issue_ se te van a presentar plantilla preestalecidas, asegurate de elegir la correcta.

Utilizá las [**discusiones**](https://github.com/gamerevar/proyecto-comunitario-1-gd/discussions) si necesitás explayarte con más detalle acerca de in issue. Estos deben ser concisos para mantener una buena organización del proyecto.

### Bugs

Cuando repotes un bug, utilizá la herramienta de **issues*. Mantené la descripción breve y sólo poné lo que pudiste **comprobar y ver**. Evitá dejar **suposiciones u opiniones** si no estás seguro de la causa real. 

Es importante también que le asignes el _tag_ correcto, dependiendo la criticidad:

1. **crítico**: el bug es urgente y necesita ser solucionado **cuanto antes**.
2. **importante**: el bug necesita ser solucionado, pero no necesariamente ya mismo.
3. **menor**: el bug es sólo una pequeña mejora o algo simple que no tiene la potencialidad de romper nada. También utilizá este tag si no podes reconstruir el bug **consistentemente**.

### Wiki

La wiki la mantenemos entre todos. Es de suma importancia que contribuyamos a detallar los aspectos técnicos del juego, como ser los sistemas, las jerarquías, los objetos, métodos, formas de trabajo, etc. Todos tenemos permiso de escritura sobre la misma, pero como buena costumbre, antes de agregar/modificar algo, primero abrí un **issue** con las modificaciones y asignale el tag correspondiente.
