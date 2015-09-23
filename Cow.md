##MOOooooooo (Cow-Driven Programming)
###Introduction
In earlier levels, children have to take into account red traffic lights that block the van, they can either use conditionals or loops to avoid running a red light. However, traffic lights have deterministic behaviour and are
placed at predefined places; they are therefore predictable. The aim of this new episode is to introduce the advanced programming concept of handling unexpected events into the game. Rapid Router is extended with support for fully non-deterministic obstacles in the form of cows that can randomly cross the road. Furthermore, we integrate an advanced event handling mechanism into the Blockly language. These extensions allow us to build new levels that teach children how unexpected events can be handled in a modular fashion, which is transferable to real programming concepts such as exception, interrupt, and event handling.

###Event-driven Programming
In procedural programming, the program is executed top-down from the first line of code in a completely predetermined path, despite any branch or loop. Events that are unpredictable and occurs in no predetermined order cannot be handled by normal procedural programming, hence we need event-driven programming. 

Events are usually user actions such as mouse click or state changes. An event-driven application is designed to deal with the events as they occur with an event-handling procedure. In the background, there will be a event-loop, provided by the event-driven environment, that waits for the event to occur and invoke the appropriate event-handling routine depending on the event type.  It is usually invisible to the programmer and the programmer does not have to specify when the program should check for the event. You can imagine the event-loop as a procedure that runs continuously until an event occur.

In Rapid Router, the event is cow crossing the road and a event procedure is an event block. When a cow crosses the road, the event handler for that cow will be triggered and the body code will be executed along side with the main program. Note that the event handler does not stop or pause the execution of the main program, otherwise it will become interrupt-driven programming. We chose to use sound_horn and puff_up is because they are actions that can show the concurrency between the main program and event procedures.

###GamePlay
[[images/clarice.png]] [[images/jersey.png]]

There are two types of cow that will appear at random location on the road, say hi to Clarice(white) and Jersey Clarice(brown). They are very naughty and all they do is cross the road at random times to block the van and prevent the driver from doing their job. 

[[images/clarice_crash.png]] [[images/jersey_crash.png]]

So what can you do when they are in your way? Scare them away! The van can now either sound the horn or puff up (enlarge itself for a short amount of time) to frighten the cows. However, each cow only has one weakness, so users will have to experiment which action to use for different cows.

####Blocks
[[images/event_blocks.png]]  [[images/event_example.png]]

New blocks are added in this episode to enable event handlers which takes care of unpredictable events such as cow crossing the road. The drop down menu on the block allow user to choose which event to react to, user can then drag an event action block into the slot to specify what the van should do if said event occurs. The event block can be placed anywhere on the workspace like a prodecure block, this is because the program written by the user do not need to actively check for those conditions to be true, this will be done implicitly, therefore it does not matter where the block is. The example block shown in the image above show that the van should sound the horn when it sees a white cow ahead. 

Event action blocks are purple and they are different from the blue action blocks. These blocks are not allowed to connect to any blocks other than the event blocks, where as normal action blocks are not allowed to connect to event block. First reason is to prevent users hard coding where to perform such actions and scare away the cows. Secondly, we would like to simulate concurrent execution between main program and event handler, so if we allow event handler to modify the van's movement then we will have a conflict as to which action to execute. 

####Animation
#####Sound horn
When van sounds the horn, there's no visual animation for it. But if you turn on your speaker or put on your headphone, you will be able to hear it as the van moves. 

#####Puff up
[[images/puff_up.gif]]

For puffing up, it takes two or more road segments to complete the animation. The van remains puff up if there's another event which triggers the same action.

####LevelEditor
In order to prevent users coding static solution and pass the cow levels, cows have to appear at random locations and on each path to the destination, there should be at least one cow. To specify all these, the level editor is now equipped with "cows" options under tab Scenary. 

In the editor, user will be able to specify a group of nodes which the cow could appear on, this is called the cow group. The type and number of cow appearing on each group can be specified in advanced mode.

*image to be inserted here*

Basic mode:
Users can drag and drop cow on the road, it will automatically snap to the closest road segment. This marks that node as a potential node that the cow will appear on. In the basic mode,  a cow will appear on a random potential node. 
*image to be inserted here*

Advanced mode:

###Implementation



###Future work

###Credits
This feature was originally implemented by Imperial College students Christian Priebe, Eric Seckler, Emanuele Vespa, Adrien Rapeaux. 