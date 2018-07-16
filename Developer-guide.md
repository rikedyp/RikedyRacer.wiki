# RikedyRacer
## This is mostly to help keep game development ideas clear
### Contribution advice
* Check the Design.md file
* I'm quite new to github, so fork and pull request?
* Check the Version 1 project kanban for things to do
* Random future ideas have a section in Design.md
* Make sure new assets are referenced in LICENSE file and that licensing information is clear (a url usually suffices for open source assets)
* Document game features and gameplay changes as you go

### Creating race tracks (stages)
Tracks are Godot scenes in the stages folder  
See track1.tscn for an example.
Consists of:
* Node2D with name trackname
  * TileMaps using tilesets inside assets/tilesets
  * Node2D with name spawn_points containing Position2D nodes 0 - 5 where vehicles spawn at game start
  * Node2D with name players which is the parent of player nodes 
  * StaticBody2D with name barrier 
    *CollisionShape2D with name hit_box(_n_)
  * Area2D with name grass
    *CollisionShape2D with name hit_box(_n_)
  * CanvasLayer instance of "res://assets/ui/HUD.tscn"
  * Node2D with name checkpoints 
    * Area2D with name 0-N
      * CollisionPolygon2D
* trackname.gd script in the gd folder (don't forget to add in the node inspector)  
  See track1.gd for an example.

The barrier and grass nodes are on their respective collision layers and have players for their mask layers  
Checkpoint 0 marks the start / end line, the code should work for 1 checkpoint only, but also for as many as you wish.   
Tip: Make a ladder with barrier collision shapes and checkpoints as rungs (in order) to make players can only traverse in the correct direction.


### Creating vehicle types
See assets/basic_sedan.tscn for an example
* KinematicBody2D with name vehicle_name and script vechicle_name.gd, file name vehicle_name.gd
  * CollsiionShape2D with name hit_box
  * Camera2D with name camera
  * Label with name label
  * AnimatedSprite with name animated_sprite