## Overall Preset Structure

When possible, triggers are to be grouped together

Keep named triggers in the All Apps section when possible

## Buttons

Every Button should have at least one function, optionally two. 

A Tap should call the more immediate action like play/pause, whereas Holding should do a secondary action related to the tap action such as opening/closing a group of more buttons (which relate to the tap action), opening a menu on the main display or reversing the tap action.

When a hold action is used, ensure to trigger the "Hold Haptic" Named Trigger.
Wherever possible, add a corner dot to the button to indicate a hold action.

An example is the "Add" button in onenote; a tap adds a new page, and a hold opens up a new group which allows the user to add various other folders, pages and groups.

## Touch Bar Positioning

* The Escape button should always be visible and remain at its position as the first button from the left.
* The QuickStrip should always be visible at its rightmost position.
* Notification badges should always appear immediately before the QuickStrip.
Together, these triggers make up AQT's main UI. The "App Space" can be seen between these buttons.

In the App Space:
* The most frequently used buttons should reside on the left of the "App Space"
* Other options may stay in the "Scrollable Center", with most to least used buttons placed left to right respectively.
* Consider "Stuck to left" for particularly important buttons that should always be accessible and shouldn't move out of the way.
* Buttons "Stuck to right" should, in most cases, control the general app and not its immediate content. e.g. Volume control in iTunes.


For Extension-style Layouts:
Extension style layouts focus on the App's native Touch Bar.
Because the BTT button is on the right, these layouts should be entirely aligned to the right.

- The same rules apply as above, but no buttons should be aligned to the left.
- Include a circled X button as the first button, which Toggles BTT Touchbar
- Include the AQT ">" button that toggles the BTT TouchBar, attatched to the Quick Strip

... more to come


## Named Triggers

I mostly use named triggers like globally available functions, so whenever it makes sense, I put them in the All Apps section, so they're all in one place. Exceptions are triggers that can only be used within one app, then they are created in the other section of that app. Since they are functions, the naming convention is lowercase, but spaces are allowed to discern which app or group is targeted and which command is to be executed. With simple and natural language, the trigger names are easier to remember and can therefore be used more quickly, for instance in the 'named trigger console' (fn + space) Examples:

* play media
* open spotify
* open quicklaunch


## Naming and Commenting

When possible use descriptive names or describe in the notes what the trigger will do. On buttons with hold actions, use the notes to describe what long holding will do.