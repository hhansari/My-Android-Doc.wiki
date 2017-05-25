### Create animation file.     
create a folder that its name being "anim" . after that create animation xml file.      

#### in java class file      

    Animation animation = AnimationUtils.loadAnimation(Context, R.anim.animation);
    <Object>.startAnimation(animation); 
        
----

##### Opacity    

    <alpha
    android:fromAlpha="0"
    android:toAlpha="1"
    android:duration="1000" />

##### Rtate
     
    <rotate
    android:fromDegrees="0"
    android:toDegrees="360"
    android:duration="1000"
    android:pivotY="50%"
    android:pivotX="50%"/>     

##### Scale    
    <scale
    android:duration="1000"
    android:fromXScale="0"
    android:toXScale="100%"
    android:fromYScale="0"
    android:toYScale="100%"
    android:pivotX="0.5"
    pivotY="0android:.5" />

##### Scale    

    <translate
    android:duration="1000"
    android:fromYDelta="-100%"
    android:toYDelta="0"/>
         