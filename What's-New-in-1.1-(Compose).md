ConstraintLayout-compose 1.1 focuses on bringing more MotionLayout features in Compose.

Constraints can be created either via a Kotlin DSL (in modifiers or as a separate ConstraintSet), or via a JSON ConstraintSet.

Various examples can be found in [this project](https://github.com/androidx/constraintlayout/tree/main/projects/ComposeConstraintLayout).

- See the syntax for [OnSwipe](Compose-MotionLayout-JSON-Syntax#onswipe)
- [MotionLayout DSL Syntax](Compose-MotionLayout-DSL-Syntax)

# New in Compose 1.1.0-alpha04
## ConstraintLayout
- Allow referencing helpers when creating barriers
## MotionLayout
- Added a DSL for MotionScene.
  - See [MotionLayout DSL Syntax](Compose-MotionLayout-DSL-Syntax)
  - See [MotionSceneScope.kt](https://github.com/androidx/constraintlayout/blob/07ccee1df8e2872a0821c21ded83fabd0ff1e991/constraintlayout/compose/src/main/java/androidx/constraintlayout/compose/MotionSceneScope.kt#L114)
- Added a DSL for Transition. 
  - See [TransitionScope.kt](https://github.com/androidx/constraintlayout/blob/07ccee1df8e2872a0821c21ded83fabd0ff1e991/constraintlayout/compose/src/main/java/androidx/constraintlayout/compose/TransitionScope.kt#L86)
- Support to force remeasure on every frame with MotionLayoutFlag.FullMeasure
## MotionCarousel
- Carousel API for Compose using MotionLayout
  - See [MotionCarousel.kt](https://github.com/androidx/constraintlayout/blob/07ccee1df8e2872a0821c21ded83fabd0ff1e991/constraintlayout/compose/src/main/java/androidx/constraintlayout/compose/MotionCarousel.kt#L155)
## Flow Helper
- Added API for ConstraintSet DSL
  - See [createFlow](https://github.com/androidx/constraintlayout/blob/7679dba9e24aab0f162ea74bfd151f8798083512/constraintlayout/compose/src/main/java/androidx/constraintlayout/compose/ConstraintLayoutBaseScope.kt#L418)
- Added API for ConstraintSet JSON
  - See [FlowDemo.kt](https://github.com/androidx/constraintlayout/blob/07ccee1df8e2872a0821c21ded83fabd0ff1e991/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDemo.kt)
## Known Issues
- Content may not remeasure properly if it doesn’t recompose together with the ConstraintLayout/MotionLayout parent.

# New in Compose 1.1.0-alpha02
## MotionLayout
- Refactor out MotionLayout.kt classes [616](https://github.com/androidx/constraintlayout/pull/616)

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
