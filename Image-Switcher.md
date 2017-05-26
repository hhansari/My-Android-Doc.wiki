An image switcher allows you to add some transitions on the images through the way they appear on screen. In order to use image Switcher, you need to define its XML component first. Its syntax is given below:    

    <ImageSwitcher
        android:id="@+id/imageSwitcher1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerHorizontal="true"
        android:layout_centerVertical="true" >
    </ImageSwitcher>     

Now we create an intance of ImageSwithcer in java file and get a reference of this XML component. Its syntax is given below      

    private ImageSwitcher imageSwitcher;
    imageSwitcher = (ImageSwitcher)findViewById(R.id.imageSwitcher1);     


The next thing we need to do implement the ViewFactory interface and implement unimplemented method that returns an imageView. Its syntax is below −     
 
    imageSwitcher.setImageResource(R.drawable.ic_launcher);
    imageSwitcher.setFactory(new ViewFactory() {
        public View makeView() {
            ImageView myView = new ImageView(getApplicationContext());
            return myView;
            }
    }       


The last thing you need to do is to add Animation to the ImageSwitcher. You need to define an object of Animation class through AnimationUtilities class by calling a static method loadAnimation. Its syntax is given below −    

    Animation in = AnimationUtils.loadAnimation(this,android.R.anim.slide_in_left);
    imageSwitcher.setInAnimation(in);
    imageSwitcher.setOutAnimation(out);  

