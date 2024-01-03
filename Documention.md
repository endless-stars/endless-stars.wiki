Since multiple different people will be working on this project, it is crucial that the code is thoroughly documented. That's what this page is for. Every sprite, variable, list, and important function should be documented here.

# Scenes

The different scenes of the game.

## Start

What you see when you click the green flag.

![Start_scene](https://github.com/endless-stars/endless-stars/assets/141518185/2290c336-ecc1-4956-bd30-81fff17a16d1)

## Map

What you see when you click the "Map" button from the Start scene.

![Map_scene](https://github.com/endless-stars/endless-stars/assets/141518185/b8e64e27-0a32-49e3-bd2f-3adebf34a827)

## Grid

What you see when you click on a point in the Map scene.

![Grid_scene](https://github.com/endless-stars/endless-stars/assets/141518185/39e41f34-214f-4df5-8483-a41d995f7890)

# Sprites

## SceneManager

The SceneManager is in charge of switching scenes. When the "Map" button is clicked on the start scene, it (the button) broadcasts "scene_map". The WidgetManager sprite (described below) receives that broadcast and creates the needed clones for the map scene. The SceneManager actually only broadcasts one message, "scene_start", when the green flag is clicked, but it will still set `map` to the correct scene when it receives a scene broadcast from things like buttons. This variable is useful because when clones are created, they set their `local_scene` to whatever the current scene is at creation time. Then, they continuously check if `local_scene` is equal to `scene`; if not, they delete themselves. 

![SceneManager](https://github.com/endless-stars/endless-stars/assets/141518185/c096298c-1949-416d-bd6d-66a1cb71e9a6)

## WidgetManager

The WidgetManager sprite creates clones of things like buttons and text. It receives messages such as scene_map, and then creates the clones needed for that scene. Every scene has a list, in the case of the map scene "map_scene_widgets", that tell what clones to create for that scene, and where to put them on the stage.

![WidgetManager](https://github.com/endless-stars/endless-stars/assets/141518185/2d516056-8c5c-49c6-ba38-0acde31891f6)

# Lists

## {name}_scene_widgets

There are multiple lists with names like "map_scene_widgets" and "start_scene_widgets". These lists tell WidgetManager what it needs to create for a certain scene. Below, I show the format for a button, but the format for other types of widgets is similar:
1. Type of Widget (Button, Text, etc.)
2. Costume (the costume the sprite should use)
3. Text (the text the button should have)
4. Command (the message the button should broadcast when it's clicked)
5. X (the x-position of the button)
6. Y (the y-position of the button)
7. Text Size (the size the button's text should be)

![start_scene_widgets](https://github.com/endless-stars/endless-stars/assets/141518185/d1f23feb-2e55-486d-9b91-ab5d736cd7ea)

