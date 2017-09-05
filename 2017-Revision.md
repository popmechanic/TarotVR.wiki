Turns out, there's a problem with our current approach! In reading about the history of "hyper-narrative" development, I came across the theory of 3 kinds of branching paths.

THIS is a good example of what a studio like Telltale does with their narratives. It sort of _feels_ interactive, but in reality you can't change the narrative arc that much.

![](http://imgur.com/PhA03Ym.jpg)

THIS is a better representation of our model to date, and there are many great things about it. The player gets a chance to have a deep impact on the outcome of the story.

![](http://imgur.com/EIa5JsX.jpg)

But there's a gnarly problem if we keep going down this path. Quoting from the same text that I pulled these images from:

>A narration whose plot develops following progressive bifurcations is conceived in such a way that the reader, at the end of each narrative segment, is invited to make a choice determining a future possible evolution of the story. Even in the simplest case, however, of a story made of a limited number N of narrative segments, each foreseeing only two possible forkings, it is easy to verify that the whole story-tree will have to include a total of (2N–1) segments. If for instance, we have a short story made of 10 episodes or segments, each no longer than 150 words (about half a printed page), the “story” as a whole (meant as ramification of all the episodes) will comprise (210–1) episodes, that is to say 1023 episodes, amounting to about **510 printed pages**. This gives us the indication of the quantity of work a writer has to face when writing a hypernarrative of this kind. If the technique the writer needs to construct his/her narrative work is relatively simple, certainly we cannot say the same for the writing of the whole aggregate of episodes constituting the narrative tree. 

Emphasis mine. I am not about to write War and Peace every time I want to ship a Tarot project! So! What's a better narrative structure?

Voila.

![](http://imgur.com/DkvbICs.jpg)

Looks cool, but how does this work in practice? We need a system to make it easier to create procedural narratives that have more of the shape of a "web-like" hyper narrative than a true forking one. Ideally it will give the player an increased feeling of agency without requiring the creator to write a huge novel dealing with every outcome.

Here's my proposal for how this should work in Tarot. We need short little trees stuffed inside of a big random database of scenes. 

![](http://imgur.com/TL3XUIo.jpg)

Cards on the left, the whole deck on the right. In this model, scenes are still pretty much the same thing: a fixed camera, and a series of cards (nodes) that each specify a video clip. Conditions are still very useful, as is the ability to store objects.

But when the scene ends, the final card should do one of 3 things:

1) End the game
2) Redirect to a **specific** next scene
3) Draw from the Thread Deck

Each Thread Deck thus has (both optional):

1) A frequency value (defaults to 1) that suggests how likely the card is to draw.
2) A list of conditions that are essentially ONLY IF statements. If the condition isn't present, send the deck back to the bottom of the draw pile.

Thread decks contain Event Cards.

Threads have ONLY IF and IF statements that check condition values. IF operators can output modified frequency values. 

Event cards specify scene files (environments) and video clips (actors).

Event cards are either cutscenes, or terminate in an input action, and a draw.

Events and threads may set starting Conditions and Resulting Conditions after input. 

Conditions use string keys and have boolean, numeric, or string values. 

Once an Event is drawn and played through, it's discarded. And that's it! By doing away with the notion of the scene grid and location, as well as way points and object interactions, we solve a huge number of problems (including forcing a first person perspective, which may not be the creator's intent). Hopefully this makes it easier to ship as well.

As for the interface to all of this, if we continue with the node editor in Unity's scene view, we're in good shape. It would be awesome to see the Scene Deck as a list of card titles and maybe a UID. If we can reference the scene cards while editing a card, it'll make it easier to have scenes point to one another. Could we just use the inspector? That would be rad.
