# KnowRob 2.0 Query Documentation
This file contains the queries which are currently used and have been tested within the scope of the Suturo Project and the GPSR RoboCup demo of the Suturo-Team of the IAI. This document is under constant development. Please let us know if anything stops working/breaks, or if you need queries which are currently not supported. 

For every query there are 4 points:
- What the query should do
- query (as written in the pyCRAM KnowRob interface)
- Variables
- Result
- Usage Examples

Queries which are a combination of multiple ones, are prefixed with and (M) in the title and the title corresponds to the python function name. 

***
## has_type
returns the instance of a class (if available) given the iri from the ontology.
```prolog
?- has_type(Instance, '{type_iri}').
```
Variables:
```python
type_iri = 'http://www.ease-crc.org/ont/SUTURO.owl#LivingRoom'
```
Result:
```prolog
Instance = 'http://www.ease-crc.org/ont/SUTURO.owl#LivingRoom_ABCDEF'
```
***

## entry_pose / exit_pose
returns the entry/exit_pose of a room. This pose is usually defined right beyond a door.
```prolog
entry_pose('{room_iri}', PoseStamped).
exit_pose('{room_iri}', PoseStamped).
```
Variables:
```python
room_iri = 'http://www.ease-crc.org/ont/SOMA.owl#Kitchen'
```
Result:
```prolog
```
Returns the entry/exit room pose.
***

### (M) get_nav_poses_for_furniture_item
Returns navigation poses in front of furniture items which the robot can generally use to approach that item and look at it, in order to perceive objects on it.
```prolog
has_type(Room, '{room_iri}'),
(what_object_transitive({furniture_name}, Obj);
has_robocup_name(Obj, {furniture_name})),
has_type(Obj, {furniture_iri}),
Inst = Obj,
is_inside_of(Inst, Room),
furniture_rel_pose(Inst, 'perceive', Pose).
```
Variables:
```python
(optional) room_iri = 'http://www.ease-crc.org/ont/SOMA.owl#Kitchen' # if not given, _Arena_ is used as a default
(optional) furniture_iri = 'http://www.ease-crc.org/ont/SOMA.owl#CouchTable' # if not given, #DesignedFurniture is used as a default
furniture_name = 'couch_table' # corresponds to the name given to the object by the _robocup_name_ property
```
Result:
A perceive-pose in front of the furniture item
```prolog
```
***

### (M) check_existence_of_instance
checks if an instance of the given object exists in the world given the nlp name
```prolog
(what_object_transitive('{nlp_name}', Obj), 
instance_of(Inst, Obj));
(has_robocup_name(Obj, '{nlp_name}')).
```
Variables:
Result:

***
### (M) check_existence_of_class
returns the class of a given object. Object given uses the NLP Name.
```prolog
what_object_transitive('{nlp_name}', Class).
```
Variables:
Result:

***
### (M) get_predefined_source_item_location_name
get the predefined source location of an item
```prolog
what_object_transitive('{item_name}', Obj),
predefined_origin_location(Obj, Furniture),
furniture_rel_pose(Furniture, 'perceive', Pose).
```
Variables:
Result:
***
### (M) get_predefined_source_item_location_iri
get the predefined source location of an item given the class iri
```prolog
what_object_transitive(Name, {item_iri}),
predefined_origin_location({item_iri}, Furniture),
furniture_rel_pose(Furniture, 'perceive', Pose).
```
Variables:
Result:
***
### (M) get_predefined_destination_item_location
returns the destination location of an item given the item_iri
```prolog
predefined_destination_location({items_iri}, Furniture),
furniture_rel_pose(Furniture, 'perceive', Pose).
```
Variables:
Result: 
***