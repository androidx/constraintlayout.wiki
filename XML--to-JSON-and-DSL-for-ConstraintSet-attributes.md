XML for ConstraintSet has many attributes because of the way XML works.
Many of them have been combined for example
android:layout_width, layout_constraintWidth, layout_constrainedWidth, layout_constraintWidth_min, layout_constraintWidth_max, layout_constraintWidth_percent, and layout_constraintDimensionRatio 
are all combined in width: 
 
```
{
  width: 23,
  width: 'spread',
  width: { value: 'wrap', max: 300 }
}
```               

|         XML                          |        JSON            |          DSL             |    Example               |
|------------------------------------- |------------------------|--------------------------|--------------------------|
|android:orientation                   |       1*               |                          |
|android:id                            |       2*               |     createRefFor(...)    |
|android:visibility                    |     visibility         |     visibility =         |  [Visibility.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/dsl-verification/src/main/java/com/example/dsl_verification/constraint/Visibility.kt) (DSL) |
|visibilityMode                        |       N/A              |                          |
|android:alpha                         |       alpha            |     alpha =              |  [Visibility.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/dsl-verification/src/main/java/com/example/dsl_verification/constraint/Visibility.kt) (DSL) |
|android:elevation                     |      translationZ      |                          |
|android:rotation                      |      rotationZ         |     rotationZ =          |  [Transforms.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/constraint/dsl/Transforms.kt#L57) (DSL) |
|android:rotationX                     |      rotationY         |     rotationY =          |
|android:rotationY                     |      rotationX         |     rotationX =          |  [Transforms.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/constraint/dsl/Transforms.kt#L56) (DSL) |
|android:scaleX                        |       scaleX           |     scaleX =             |  [CollapsibleToolbar.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/macrobenchmark-app/src/main/java/com/example/macrobenchmark/CollapsibleToolbar.kt#L120) (DSL) |
|android:scaleY                        |       scaleY           |     scaleY =             |  [CollapsibleToolbar.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/macrobenchmark-app/src/main/java/com/example/macrobenchmark/CollapsibleToolbar.kt#L121) (DSL) |
|pivotAnchor                           |        TBD             |                          |
|android:transformPivotX               |       pivotX           |     pivotX =             |  [Transforms.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/constraint/dsl/Transforms.kt#L82) (DSL) |
|android:transformPivotY               |       pivotY           |     pivotY =             |
|transformPivotTarget                  |        TBD             |                          |
|android:translationX                  |     translationX       |     translationX =       |  [Transforms.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/constraint/dsl/Transforms.kt#L67) (DSL) |
|android:translationY                  |     translationY       |     translationY =       |  [Transforms.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/constraint/dsl/Transforms.kt#L68) (DSL) |
|android:translationZ                  |     translationZ       |     translationZ =       |  [Transforms.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/constraint/dsl/Transforms.kt#L69) (DSL) |
|android:layout_width                  |       width            |    height =              |
|android:layout_height                 |      height            |    height =              |
|layout_constraintWidth                |      width             |    width =               |
|layout_constraintHeight               |      height            |    height =              |
|android:layout_marginStart            |      start             |   start.linkTo()         |
|android:layout_marginBottom           |      bottom            |   bottom.linkTo()        |
|android:layout_marginTop              |      top               |   top.linkTo()           |
|android:layout_marginEnd              |      end               |   end.linkTo()           |
|android:layout_marginLeft             |      left              |   left.linkTo()          |
|android:layout_marginRight            |      right             |   right.linkTo()         |
|layout_constraintCircle               |      circular          |   circular()             |   [test4.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/test4.kt) (DSL) |
|layout_constraintCircleRadius         |      circular          |   circular()             |   [test4.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/test4.kt) (DSL) |
|layout_constraintCircleAngle          |      circular          |   circular()             |   [test4.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/test4.kt) (DSL) |
|layout_constraintGuide_begin          | h/vGuideline           | createGuidelineFromStart() <br/> createGuidelineFromTop() <br/> createGuidelineFromAbsoluteLeft() |   [test.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/test.kt#L59) (DSL) |
|layout_constraintGuide_end            | h/vGuideline           | createGuidelineFromEnd() <br/> createGuidelineFromBottom() <br/> createGuidelineFromAbsoluteRight() |    [test.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/test.kt#L60) (DSL) |
|layout_constraintRight_toLeftOf       |       right            | right.linkTo()           |
|layout_constraintGuide_percent        | h/vGuideline           | createGuidelineFromStart() <br/> createGuidelineFromTop() <br/> createGuidelineFromAbsoluteLeft() <br/> createGuidelineFromEnd() <br/> createGuidelineFromBottom() <br/> createGuidelineFromAbsoluteRight() |   [Guidelines.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/dsl-verification/src/main/java/com/example/dsl_verification/constraint/Guidelines.kt#L45) (DSL) |
|layout_constraintLeft_toLeftOf        |      left              |  left.linkTo()           |
|layout_constraintLeft_toRightOf       |      left              |  left.linkTo()           |
|layout_constraintRight_toRightOf      |      left              |  right.linkTo()          |
|layout_constraintTop_toTopOf          |      top               |   top.linkTo()           |
|layout_constraintTop_toBottomOf       |      top               |   top.linkTo()           |
|layout_constraintBottom_toTopOf       |      bottom            |   bottom.linkTo()        |
|layout_constraintBottom_toBottomOf    |      bottom            |   bottom.linkTo()        |
|layout_constraintBaseline_toBaselineOf|     baseline           |   baseline.linkTo()      |
|layout_constraintBaseline_toTopOf     |    baseline            |   baseline.linkTo()      |
|layout_constraintBaseline_toBottomOf  |    baseline            |   baseline.linkTo()      |
|layout_constraintStart_toEndOf        |     start              |   start.linkTo()         |
|layout_constraintStart_toStartOf      |     start              |   start.linkTo()         |
|layout_constraintEnd_toStartOf        |      end               |   end.linkTo()           |
|layout_constraintEnd_toEndOf          |      end               |   end.linkTo()           |
|layout_goneMarginLeft                 |     left               |   left.linkTo()*         |
|layout_goneMarginTop                  |      top               |    top.linkTo()*         |
|layout_goneMarginRight                |      right             |    right.linkTo()*       |
|layout_goneMarginBottom               |      bottom            |    bottom.linkTo()*      |
|layout_goneMarginStart                |     start              |    start.linkTo()*       |
|layout_goneMarginEnd                  |     end                |    end.linkTo()*         |
|layout_goneMarginBaseline             |    baseline            |    baseline.linkTo()*    |
|layout_marginBaseline                 |     baseline           |    baseline.linkTo()*    |
|layout_constrainedWidth               |     width              |    width =               |
|layout_constrainedHeight              |      height            |    height =              |
|layout_constraintHorizontal_bias      |      hBias             |    linkTo()              |
|layout_constraintVertical_bias        |      vBias             |    linkTo()              |
|layout_constraintWidth_default        |      width             |    width =               |
|layout_constraintHeight_default       |      height            |    height =              |
|layout_constraintWidth_min            |      width             |    width =               |
|layout_constraintWidth_max            |      width             |    width =               |
|layout_constraintWidth_percent        |      width             |    width =               |
|layout_constraintHeight_min           |      height            |    height =              |
|layout_constraintHeight_max           |      height            |    height =              |
|layout_constraintHeight_percent       |      height            |    height =              |
|layout_constraintDimensionRatio       |   height/width         | width = Dimension.value(100.dp) <br/> height = Dimension.ratio("x:y") |  [Ratio.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/constraint/dsl/Ratio.kt#L39) (DSL)
|layout_constraintHorizontal_weight    |      ???               |    horizontalChainWeight =  |  [Chains.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/dsl-verification/src/main/java/com/example/dsl_verification/constraint/Chains.kt#L53) (DSL) |
|layout_constraintVertical_weight      |      ???               |    verticalChainWeight =    |  [Chains.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/dsl-verification/src/main/java/com/example/dsl_verification/constraint/Chains.kt#L79) (DSL) |
|layout_constraintHorizontal_chainStyle|      hChain            | createHorizontalChain()  |   [Chains.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/dsl-verification/src/main/java/com/example/dsl_verification/constraint/Chains.kt#L47) (DSL) |
|layout_constraintVertical_chainStyle  |      vChain            |  createVerticalChain()   |   [Chains.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/dsl-verification/src/main/java/com/example/dsl_verification/constraint/Chains.kt#L73) (DSL) |
|layout_wrapBehaviorInParent           |     ???                |                          |
|barrierDirection                      |    v/hBarrier*         |   createStartBarrier() <br/> createAbsoluteLeftBarrier() <br/> createTopBarrier()  <br/> createEndBarrier() <br/> createAbsoluteRightBarrier() <br/> createBottomBarrier() |   [Barriers.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/dsl-verification/src/main/java/com/example/dsl_verification/constraint/Barriers.kt#L50) (DSL) |
|flow_wrapMode                         |     wrap               |   wrapMode =             | [FlowDslDemo.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDslDemo.kt#L126) (DSL) <br/> [FlowDemo2.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDemo2.kt#L44) (JSON) |
|orientation (Flow)                    |     type               |   flowVertically =       | [FlowDslDemo.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDslDemo.kt#L124) (DSL) <br/> [FlowDemo2.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDemo2.kt#L43) (JSON) |
|flow_horizontalStyle                  |     hStyle             |   horizontalStyle =      | [FlowDslDemo.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDslDemo.kt#L253) (DSL) <br/>  [FlowDemo2.k](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDemo2.kt#L133) (JSON) |
|flow_firstHorizontalStyle             |     hStyle             |    |
|flow_lastHorizontalStyle              |     hStyle             |    |
|flow_verticalStyle                    |     vStyle             |   verticalStyle =        | [FlowDslDemo.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDslDemo.kt#L252) (DSL) <br/> [FlowDemo2.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDemo2.kt#L132) (JSON) | 
|flow_firstVerticalStyle               |     vStyle             |    |
|flow_lastVerticalStyle                |     vStyle             |    |
|flow_horizontalBias                   |     hBias/hFlowBias    |   horizontalFlowBias =   | [FlowDslDemo.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDslDemo.kt#L128) (DSL) <br/> [FlowDemo2.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDemo2.kt#L75) (JSON)|
|flow_firstHorizontalBias              |     hBias              |    |
|flow_lastHorizontalBias               |     hBias              |    |
|flow_verticalBias                     |     vBias/vFlowBias    |   verticalFlowBias =     | [FlowDslDemo.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDslDemo.kt#L127) (DSL) <br/> [FlowDemo2.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDemo2.kt#L105) (JSON) |
|flow_firstVerticalBias                |     vBias              |    |
|flow_lastVerticalBias                 |     vBias              |    |
|flow_horizontalGap                    |     hGap               |   horizontalGap =        | [FlowDslDemo.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDslDemo.kt#L168) (DSL) <br/> [FlowDemo.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDemo.kt#L73) (JSON) |
|flow_verticalGap                      |     vGap               |   verticalGap =          | [FlowDslDemo.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDslDemo.kt#L167) (DSL) <br/> [FlowDemo.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDemo.kt#L164) (JSON) |
|flow_horizontalAlign                  |     hAlign             |   horizontalAlign =      |  [FlowDemo4.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDemo4.kt#L244) (JSON) |
|flow_verticalAlign                    |     vAlign             |   verticalAlign =        |  [FlowDemo4.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDemo4.kt#L288) (JSON) |
|flow_maxElementsWrap                  |     maxElement         |   maxElement =           | [FlowDslDemo.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDslDemo.kt#L129) (DSL) <br/> [FlowDemo4.kt](https://github.com/androidx/constraintlayout/blob/main/projects/ComposeConstraintLayout/app/src/main/java/com/example/constraintlayout/FlowDemo4.kt#L160) (JSON) |
|constraint_referenced_ids             |  (used in all helpers) |                          |
|constraint_referenced_tags            |                        |                          |
|android:maxHeight                     |  height: { max: 300 }  |                          |
|android:maxWidth                      |  width: { max: 300 }   |                          |
|android:minHeight                     |  height: { min: 300 }  |                          |
|android:minWidth                      |  width: { min: 300 }   |                          |
|barrierAllowsGoneWidgets              |    v/hBarrier*         |   createStartBarrier*    |
|chainUseRtl                           |   Not implemented      |  createHorizontalChain() |
|animateRelativeTo                     |   MotionLayout*        |                          |
|animateCircleAngleTo                  |   MotionLayout*        |                          |
|transitionEasing                      |   MotionLayout*        |                          |
|pathMotionArc                         |   MotionLayout*        |                          |
|polarRelativeTo                       |   MotionLayout*        |                          |
|transitionPathRotate                  |   MotionLayout*        |                          |
|drawPath                              |   MotionLayout*        |                          |
|motionProgress                        |   Not implemented      |                          |
|layout_constraintTag                  |   code only            |                          |
|motionStagger                         |   MotionLayout*        |                          |
|quantizeMotionSteps                   |   MotionLayout*        |                          |
|quantizeMotionPhase                   |   MotionLayout*        |                          |
|quantizeMotionInterpolator            |   MotionLayout*        |                          |

    1* - By convention helpers will be explicitly vertical or horizontal (vBarrier or hBarrier)
    2* - The id is usually the label 
    MotionLayout* - These features of MotionLayout are not implemented.
