### Create animation file.      
create a folder that its name being "anim" . after that create animation xml file.      

#### Opacity
in xml file    

    <alpha android:fromAlpha="0" android:toAlpha="1" android:duration="1000" />

in java class file      

    Animation animation = AnimationUtils.loadAnimation(Context, R.anim.animation);
    <Object>.startAnimation(animation);