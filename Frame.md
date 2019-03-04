Frames are the most basic parts of any application using KtGUIShortcuts. They are the top-level containers of every component in your program.

## Creating a Frame
```kotlin
val myFrame = create frame "title"
```
Just like everything else in KtGUIShortcuts, frames are created using the `create` command. This command will create a new frame, which then must be assigned to a variable - in this case, `val myFrame`. The name of this variable will be used to refer to this frame from now on, and you can create as many frames as you want in a single program.

## Initiating a Frame
```kotlin
window init myFrame
```
This initiates a lot of the properties of the frame with values that are required for many things in KtGUIShortcuts.

## Adding Components to a Frame
```kotlin
add myComponent to myFrame
```
This code will add the component named `myComponent` to the frame named `myFrame`. To learn how to create components, look at the next pages of the wiki.

## Frame Size
The topic of frame sizing can be approached in 3 ways. These are: 
 - Letting the frame resize itself to fit all components (Packing)
 - Making the frame full screen
 - giving the frame a set size in pixels

### Packing
Packing a frame means making the frame the exact size required to fit every component inside it. Packing a frame is done using the `window pack` command:
```kotlin
window pack myFrame
```
*Note!* Adding components to a packed frame will __not__ change the frame's size to accommodate!

### Full Screen
Making a frame full screen will make it expand to fill all space on the screen. If your components aren't set to stretch fully over the screen, they will be centered. Use the `full screen` command to set your frame to full screen.
```kotlin
full screen myFrame
```

### Set Size Manually
You can also set your frame's size manually, to a certain number of pixels in each axis. This is not recommended, as it often leads to programs not functioning well on screens with too low or too high resolution. Use the `set size` command to set your frame's size.
```kotlin
myFrame set size (320, 180)
```
As you may notice, when setting manual size the frame's name appears __before__ the command, unlike the other methods described here.

## Other frame operations
### Visibility
Each frame you initiate using `window init` will be automatically made visible to the users of your program. However, if you want to change the frame's visibility, you must use one of the following commands:
```kotlin
make visible myFrame   // makes the frame visible
make invisible myFrame //   "    "    "   invisible
```