ConstraintLayout-compose 1.0 provides an implementation of ConstraintLayout & MotionLayout in Compose.

Constraints can be created either via a Kotlin DSL (in modifiers or as a separate ConstraintSet), or via a JSON ConstraintSet.

Various examples can be found in [this project](https://github.com/androidx/constraintlayout/tree/main/projects/ComposeConstraintLayout)

- [[Introduction to ConstraintLayout in Compose]]
- See the syntax for ConstraintLayout DSL [here](Compose-ConstraintLayout-DSL-Syntax)
- See the syntax for ConstraintLayout JSON [here](https://github.com/androidx/constraintlayout/wiki/JSON)
- See the syntax for MotionLayout JSON [here](https://github.com/androidx/constraintlayout/wiki/Compose-MotionLayout-JSON-Syntax)
- MotionLayout is **Experimental**

# New in Compose 1.0.1
## ConstraintLayout
- Fixed [#572](https://github.com/androidx/constraintlayout/issues/572): Vertical margin and gone margin of chains not applied
- Fixed Json ConstraintSets being parsed every time for each measure call
- androidx.constraintlayout.compose.layoutId `tag` parameter is now null by default, so it’s interchangeable with androidx.compose.ui.layout.layoutId

## MotionLayout
- Fixed: Not reflecting child size changes caused by recomposition
- Gone<->Visible components are now animated as expected
- Disabled an internal debugging flag that affected runtime performance

MotionLayout API is experimental and requires opt-in. See the Kotlin [documentation](https://kotlinlang.org/docs/opt-in-requirements.html) to learn how to opt-in.
## Known Issues
- MotionLayout [#526](https://github.com/androidx/constraintlayout/issues/526): Possible crash when using compose 1.1.X

# New in Compose 1.0.0
First stable release of the Compose version of the library.

MotionLayout API is now experimental and requires opt-in. See the Kotlin [documentation](https://kotlinlang.org/docs/opt-in-requirements.html) to learn how to opt-in.
