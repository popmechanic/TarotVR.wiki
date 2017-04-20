Welcome to the TarotVR wiki!

Tarot is a framework for creating narrative-driven Virtual Reality applications that meld software environments with interactive video playback. It allows non-technical creators to author narratives expressed as a series of Cards. Players engage with characters, scenes, and dramatic events by drawing from a deck of cards, responding to the choices presented by the cards, and continuing through to one of many possible endings presented randomly by the conditions of the Deck. 

# UI Flows

[[Early stage concepts.]]

[[2017 Revision]]

# Core concepts

### Cards

* Specify video asset / XYZ data
* Specify camera position  
* Contain Drama, a text-based list of menu choices
* May create and update Column data
* Have Draw Conditions: 
    * Parent drama / probability weight 
    * May query column data with IF / THEN statements, alter weight on outcome
* Cards may end Stacks or end Games

### Stacks

* Collections of cards
* Are contained in scenes

### Scenes

* Specify set assets
* Exist on square grid 
* Have Doors or Teleport Pads 
* Contain Card stacks
* May be visible or not visible 
* Visibility conditions:
    * Adjacent to scene
    * Column state  

### Columns

* Arbitrary key / value pairs
* May store boolean, string, or numerical values
* Each record value may be visible on top or Column menu
* All values may optionally be invisible 

### UI

* Main Menu
* Top gameplay menu
* Columns menu
* Scenes menu
* Drama menu
* Settings
    * Save 
    * Sound
    * Quit