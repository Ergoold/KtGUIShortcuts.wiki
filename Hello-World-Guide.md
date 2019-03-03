# The Hello World Guide
In this guide, I will walk you through creating a frame that displays the text `Hello, World!`.

## The Beginning
### Importing KtGUIShortcuts
Every file that uses KtGUIShortcuts must import the `guishortcuts` and `guishortcuts.constrainables` packages, which contain all the classes and methods required to create a project with KtGUIShortcuts.
```kotlin
import guishortcuts.*
import guishortcuts.consrainables.*
```
### The Main Function
The main function is the part of your kotlin file that will actually run, so it makes sense to put the contents of our code here.
```kotlin
fun main(args: Array<String>) {

}
```
We will write all of our future code in between these two curly braces.

### Create the Frame
The components in a KtGUIShortcuts application must be added to a frame in order to be displayed. We will add the following code to our file to create and initiate our main frame for the program:
```kotlin
val frame = create frame "Hello, World!"
window init frame
```
This piece of code creates and then initiates a frame named `frame`, with the title `Hello world`.

### Create the Label
A label is a type of component that only contains text. Creating a label is very similar to creating a frame.
```kotlin
val label = create label "Hello, World!"
```
As you can probably guess, this code creates a label with the name `label` and the text `Hello, World!`

### Add the Label to the Frame
If you run the program now, the label will not show up on the frame. This is because all components need to be `add`ed to a frame to be displayed.
```kotlin
```