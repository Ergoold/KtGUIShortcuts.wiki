Frames are the most basic parts of any application using KtGUIShortcuts. They are the top-level containers of every component in your program.

# Creating a Frame
```kotlin
val myFrame = create frame "title"
```
Just like everything else in KtGUIShortcuts, frames are created using the `create` command. This command will create a new frame, which then must be assigned to a variable - in this case, `val myFrame`. The name of this variable will be used to refer to this frame from now on, and you can create as many frames as you want in a single program.

# Initiating a Frame
```kotlin
window init myFrame
```
This initiates a lot of the properties of the frame with values that are required for many things in KtGUIShortcuts.

# Adding Components to a Frame
```kotlin
add myComponent to myFrame
```
This code will add the component named `myComponent` to the frame named `myFrame`. To learn how to create components, look at the next pages of the wiki.