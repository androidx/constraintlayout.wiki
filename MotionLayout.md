# New features in 2.1

## Include files

Tag: **Include**  
Attributes: **ConstraintSet**  

Allows including a ConstraintSet from a different file. 
A constraint set file starts with the <ConstraintSet> tag.

e.g.  
```xml
<Include motion:constraintSet="@xml/file" /> 
 // load the ConstraintSet file res/xml/file.xml
```

## In Transition  
Tag: Transition  
Attributes: startConstraintSet, endConstraintSet  

motion:**startConstraintSet** & motion:**endConstraintSet**  now support @xmll/

E.g.

```xml
<Transition motion:endConstraintSet=@xml/file />
```
Load the ConstraintSet file res/xml/file.xml
The ConstraintSet found in that file will be used as the endConstraintSet
(Note from api point of view the id will be the id of the ConstraintSet in that file.) 


## ConstraintOverride
Tag: **ConstraintOverride**  
Attributes: same as Constraint except "layout_constraint*_to*Of" attributes  

Takes the same argument as Constraint except the ones that provide anchors ( layout_constraintBottom_toBottomOf, layout_constraintEnd_toEndOf etc.) 
The Constraints are set to all the parent constraints but changed but adding these.
It is useful when you are simply changing a margin etc in the parameters. 
If you are changing where a view is anchored you need to use the <Constraint> 
 
E.g.  
```xml
         <ConstraintOverride
            android:id="@+id/button"
            motion:layout_constraintHorizontal_bias="0" />
```
## Rotational OnSwipe
Tag: OnSwipe  
Attributes: dragDirection , **rotationCenterId**  


Attribute motion:dragDirection now also takes dragClockwise, dragAnticlockwise 
New attribute rotationCenterId combines with drag*Clockwise to allow rotation

Tag OnSwipe attribute motion:dragDirection add  dragClockwise and dragAnticlockwise
E.g. <OnSwipe motion:DragDirection=”dragClockwise” />
This allows the support for rotation gestures. 
The center of rotation can be defined in one of two ways:
1.  Attribute motion:rotationCenterId= defines the center of rotation. (The center of the view pointed by that id) 
1.  The motion:anchorID is a View that is layout_constraintCircle in which case that view is the center of rotation.

```xml
       <OnSwipe motion:dragDirection="dragClockwise"
            motion:touchAnchorId="@id/earth"
            motion:rotationCenterId="@id/sun"/>
```

## ImageFilterView/Button image matrix features 
Tags/class: ImageFilterView, ImageFilterButton  
Attributes:  **imagePanX**, **imagePanY**, **imageZoom**, **imageRotate **  

* imagePanX = 0 is centered -1 is left, +1 is to the right
* imagePanY = 0 is centered -1 is top, +1 is to the bottom
* imageZoom = 1 is scaled to just fit the viewport (all of image visible)
* imageRotate = 0 is normal rotation is clockwise


## CustomWave shape in keyCycle
Tag: keyCycle  
Attributes: waveShape  

In addition to sin,cos,bounce etc. motion:waveShape can now take a series of float which describe are points along the wave shape
E.g  
```xml
<KeyCycle motion:waveShape=”spline(0.0, 1.0, -1.0, 0)” />
```
## Quantized motion
Tag: Constraint, ConstraintOverride, Motion  
Attributes: waveShape  

Support views moving in discretes steps
Tags in Constraint, ConstraintOverride, Motion
* quantizeMotionSteps=n  - break the motion into n steps
* quantizeMotionPhase
* quantizeMotionInterpolator

## Dynamic pivot point setting
Tag: Constraint, ConstraintOverrid, Motion
Attributes: transformPivotTarget  

transformPivotTarget sets the view pivot point to be the center of the view pointed to by the id.

## KeyCycle/KeyTimeCycle support motion:**wavePhase**
Tag: KeyCycle, KeyTimeCycle  
Attributes: **wavePhase**  

Phase adjust the phase of the cycle

## Transition motionInterpolator enhancements
Tag: Transition, Motion, Constraint, ConstraintOverrid  
Attributes: **motionInterpolator**  

Transition motionInterpolator now supports spline(v1, v2, v3,...) and Schlick(x,y)

## CustomAttributes support motion:**methodName** 

As an alternative to motion:attributeName you can now use motion:methodName

attributeName="foo" looks for a method named setFoo() where as methodName="foo" would look for foo()
This allow you to directly call method.
Also to increase clarity you can use the tag `CustomMethod` it is synonymous with CustomAttributes 

## CustomAttributes support motion:**customReference**

this can be use to set images etc.

```xml
     <CustomAttribute motion:attributeName="imageResource"
        motion:customReference="@drawable/ic_battery"/>
```

## KeyTrigger now support custom attributes.

This allow you to call a range of methods to produce a wide range of effects.

Normally onNegativeCross="foo" will call the method foo(); 
Now onNegativeCross="." indicates call the CustomMethods defined within the KeyTrigger tag.  
(This applies to onNegativeCross, onPositiveCross, onCross)

In the below example the method view.performHapticFeedback(3) is called 

```xml
 <KeyTrigger 
  motion:framePosition="30"
  motion:motionTarget="@+id/view"  
  motion:onNegativeCross="." >
     <CustomMethod 
       motion:methodName="performHapticFeedback"   
       motion:customIntegerValue="3" />
 </KeyTrigger>

```