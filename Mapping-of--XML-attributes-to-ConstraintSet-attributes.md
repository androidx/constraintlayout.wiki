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

|         XML                          |        JSON            |          DSL             |
|------------------------------------- |------------------------|--------------------------|
|android:orientation                   |       1*               |                          |
|android:id                            |       2*               |                          |
|android:visibility                    |     visibility         |                          |
|visibilityMode                        |       N/A              |                          |
|android:alpha                         |       alpha            |                          |
|android:elevation                     |      translationZ      |                          |
|android:rotation                      |      rotationZ         |                          |
|android:rotationX                     |      rotationY         |                          |
|android:rotationY                     |      rotationX         |                          |
|android:scaleX                        |       scaleX           |                          |
|android:scaleY                        |       scaleY           |                          |
|pivotAnchor                           |        TBD             |                          |
|android:transformPivotX               |       pivotX           |                          |
|android:transformPivotY               |       pivotY           |                          |
|transformPivotTarget                  |        TBD             |                          |
|android:translationX                  |     translationX       |                          |
|android:translationY                  |     translationY       |                          |
|android:translationZ                  |     translationZ       |                          |
|android:layout_width                  |       width            |                          |
|android:layout_height                 |      height            |                          |
|layout_constraintWidth                |      width             |                          |
|layout_constraintHeight               |      height            |                          |
|android:layout_marginStart            |      start             |                          |
|android:layout_marginBottom           |      bottom            |                          |
|android:layout_marginTop              |      top               |                          |
|android:layout_marginEnd              |      end               |                          |
|android:layout_marginLeft             |      left              |                          |
|android:layout_marginRight            |      right             |                          |
|layout_constraintCircle               |      center            |                          |
|layout_constraintCircleRadius         |      center            |                          |
|layout_constraintCircleAngle          |      center            |                          |
|layout_constraintGuide_begin          | h/vGuideline           |                          |
|layout_constraintGuide_end            | h/vGuideline           |                          |
|layout_constraintRight_toLeftOf       |       right            |                          |
|layout_constraintGuide_percent        | h/vGuideline           |                          |
|layout_constraintLeft_toLeftOf        |      left              |                          |
|layout_constraintLeft_toRightOf       |      left              |                          |
|layout_constraintRight_toRightOf      |      left              |                          |
|layout_constraintTop_toTopOf          |      top               |                          |
|layout_constraintTop_toBottomOf       |      top               |                          |
|layout_constraintBottom_toTopOf       |      bottom            |                          |
|layout_constraintBottom_toBottomOf    |      bottom            |                          |
|layout_constraintBaseline_toBaselineOf|     baseline           |                          |
|layout_constraintBaseline_toTopOf     |    baseline            |                          |
|layout_constraintBaseline_toBottomOf  |    baseline            |                          |
|layout_constraintStart_toEndOf        |     start              |                          |
|layout_constraintStart_toStartOf      |    start               |                          |
|layout_constraintEnd_toStartOf        |      end               |                          |
|layout_constraintEnd_toEndOf          |      end               |                          |
|layout_goneMarginLeft                 |     left               |                          |
|layout_goneMarginTop                  |      top               |                          |
|layout_goneMarginRight                |      right             |                          |
|layout_goneMarginBottom               |      bottom            |                          |
|layout_goneMarginStart                |     start              |                          |
|layout_goneMarginEnd                  |     end                |                          |
|layout_goneMarginBaseline             |    baseline            |                          |
|layout_marginBaseline                 |     baseline           |                          |
|layout_constrainedWidth               |     width              |                          |
|layout_constrainedHeight              |      height            |                          |
|layout_constraintHorizontal_bias      |      hBias             |                          |
|layout_constraintVertical_bias        |      vBias             |                          |
|layout_constraintWidth_default        |      width             |                          |
|layout_constraintHeight_default       |      height            |                          |
|layout_constraintWidth_min            |      width             |                          |
|layout_constraintWidth_max            |      width             |                          |
|layout_constraintWidth_percent        |      width             |                          |
|layout_constraintHeight_min           |      height            |                          |
|layout_constraintHeight_max           |      height            |                          |
|layout_constraintHeight_percent       |      height            |                          |
|layout_constraintDimensionRatio       |   height/width         |                          |
|layout_constraintHorizontal_weight    |      ???               |                          |
|layout_constraintVertical_weight      |      ???               |                          |
|layout_constraintHorizontal_chainStyle|      hChain            |                          |
|layout_constraintVertical_chainStyle  |      vChain            |                          |
|layout_wrapBehaviorInParent           |     ???                |                          |
|barrierDirection                      |    v/hBarrier*         |                          |
|barrierMargin                         |    v/hBarrier*         |                          |
|constraint_referenced_ids             |  (used in all helpers) |                          |
|constraint_referenced_tags            |                        |                          |
|android:maxHeight                     |        ??????          |                          |
|android:maxWidth                      |        ??????          |                          |
|android:minHeight                     |        ??????          |                          |
|android:minWidth                      |        ??????          |                          |
|barrierAllowsGoneWidgets              |    v/hBarrier*         |                          |
|chainUseRtl                           |   Not implemented      |                          |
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

    1* - By convention helpers will be explicetly vertical or horizontal (vBarrier or hBarrier)
    2* - The id is usually the lable 
    MotionLayout* - These features of MotionLayout are not implemented.
Helpers flow,barrier are not implemented