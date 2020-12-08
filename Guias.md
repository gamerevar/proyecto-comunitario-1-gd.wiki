# Seleccionando en qué contribuir

Dependiendo de tu skill, podés tomar las tareas que te sientas cómodo. Cada una va a tener asociada una _prioridad_ que reflejará el nivel de dificultad del trabajo requerido:

![](https://i.ibb.co/9bbd8MK/firefox-o-Hw0-S9-IWx-W.png)

A veces es bueno elegir un trabajo por encima de tu nivel, como desafío. Siempre que tengas alguna duda recordá que tenés a disposicion tu _lead_ o el [Discord](https://discord.gg/KrtbfaQ) de la comunidad para ayudarte.

Antes de comenzar a realizar una tarea, es buena costumbre **discutirla primero** con tu _lead_ o el resto del equipo para ver cúal es la mejor manera de llevarla a cabo e integrarla al proyecto. Tampoco olvides **mantener a tu equipo actualizado** con lo que estás haciendo para evitar contratiempos.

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

## Contribuyendo con sugerencias, bugs, ideas, features, etc.

Para cualquier tipo de sugerencia o bug, el canal apropiado para llevarlo a cabo es el **issues**, el cual está ubicado en la parte superior del repositorio:

![](https://i.ibb.co/MBmnzry/firefox-shf2-SQ7-QJa.png)

Desde allí vas a encontrar diferentes templates para cada acción. Por favor, antes de sugerir o reportar cualquier cosa, **verificá** que el issue no exista en los apartados _open_ o _closed_.

A continuación se detallan las más importantes.

### Ideas:

Las ideas representan gamplay nuevo o cambios en el mismo. Aquello que sólo está apuntado al jugador.

Cuando sugieras una idea da una descripción lo más clara y concisa posible. Una vez que esté publicada cualquier usuario podrá votar por ella utilizando las reacciones. Las únicas válidas a tener en cuenta serán 👍🏻 y 👎🏻.

### Features

Los features representan adiciones y/o cambios a la forma de trabajar del juego. Están apuntados al aspecto técnico. 
Puede ser una nueva escena/clase, un cambio en la paleta del juego, una reorganización del filesystem, etc.

### Bugs

Cuando crees un _issue_, asegurate de dar un **detalle preciso** y asignarle la prioridad **correcta**.

Hay 3 niveles de criticidad para los bugs:

1. **crítico**: el bug es urgente y necesita ser solucionado **cuanto antes**.
2. **importante**: el bug necesita ser solucionado, pero no necesariamente ya mismo.
3. **menor**: el bug es sólo una pequeña mejora o algo simple que no tiene la potencialidad de romper nada.

Algunos tips:

- Cuando describas un bug, **escribí los pasos necesarios** para reproducir el bug.
- Si no podés **reproducir el bug** consistentemente, asignale la prioridad **menor**.
- No incluyas en la descripción del bug opiniones o qué creés que puede ser el error. Esto puede dar una pista incorrecta a quien esté intentando solucionar el problema. Sólo incluí lo que podés **ver y verificar**.

### Wiki

La wiki la mantenemos entre todos. Es de suma importancia que contribuyamos a detallar los aspectos técnicos del juego, como ser los sistemas, las jerarquías, los objetos, métodos, formas de trabajo, etc.
