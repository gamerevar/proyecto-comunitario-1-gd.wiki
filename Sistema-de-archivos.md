# Estructura del Filesystem

```
/assets
   └ audio
     └ sound
     └ music
   └ graphics
/globals
/resources
/scenes
Main.tscn
Main.gd
```

Esta estructura básica puede ser subdividida según sea necesario, pero **no modificada**.

## Pautas de organización

Para mantener un orden a la hora de trabajar, hay que respetar las siguientes pautas:

- Poné cada archivo en su directorio correspondiente. Si tenés dudas, consultá con tu _lead_.
- La escena _Main.tscn_ y _Main.gd_ **no deben ser modificados** sin una buena razón. Consultá con tu _lead_ o abrí un **issue** si necesitás un cambio o agregar algo.
- Los _scripts_ de las escenas que crees deben **ir en el mismo directorio**. Podes crear un directorio nuevo, colocar la escena/script dentro y subir ambos _(por ejemplo Test.tscn y Test.gd deberían ir en `/scenes/Test/`)_.
- _globals_ esta **reservado** para los scripts que utilizan la función **Autoload** de Godot.
- _resources_ esta **reservado** para guardar los recursos generados por Godot _(.tres)_ y **compartidos** por diferentes escenas, como puede ser una _font_, un _tilemap_ un _style_, etc. Si el recurso pertenece a **una sola escena**, guardalo en un subdirectorio con el **nombre** de la escena.

