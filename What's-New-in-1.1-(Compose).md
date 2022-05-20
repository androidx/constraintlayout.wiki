ConstraintLayout-compose 1.1 focuses on bringing more MotionLayout features in Compose.

Constraints can be created either via a Kotlin DSL (in modifiers or as a separate ConstraintSet), or via a JSON ConstraintSet.

Various examples can be found in [this project](https://github.com/androidx/constraintlayout/tree/main/projects/ComposeConstraintLayout).

- [[Introduction to ConstraintLayout in Compose]]
- See the syntax for ConstraintLayout DSL [here](Compose-ConstraintLayout-DSL-Syntax)
- See the syntax for ConstraintLayout JSON [here](https://github.com/androidx/constraintlayout/wiki/JSON)
- See the syntax for MotionLayout JSON [here](https://github.com/androidx/constraintlayout/wiki/Compose-MotionLayout-JSON-Syntax)
- MotionLayout is **Experimental**

# New in Compose 1.1.0-alpha01
## MotionLayout
- Limited support for `onSwipe`, drive the animation with swipes/dragging
- Added `rememberMotionLayoutState`. When passed to a MotionLayout Composable, it may be used to animate the internal progress value and observe changes to it (within a Composable scope) made by `onSwipe`
- Support for stagger, easing and quantized movements
- Updated internals to better handle recomposition
- Fixed MotionLayout laying out different when using a debugging flag
- Minor performance improvements

## Known Issues
- When using `onSwipe` all drag events are consumed (i.e: `onSwipe` won’t work well with LazyList)
- MotionLayout #526: Possible crashes when using compose 1.1.X
