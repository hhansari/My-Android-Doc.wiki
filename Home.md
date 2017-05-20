### My Android Documents


#### Alert Dialog #1     
    AlertDialog.Builder alert = new AlertDialog.Builder( Context );
    alert.setMessage( "hello" );
    alert.setPositiveButton();
    alert.setNegativeButton();
    alert.setNeutralButton();
    alert.show();


#### Custom Dialog    
    Dialog dialog = new Dialog( Context );
    dialog.setContentView( R.layout.<layout>);    
if you have Button in your <layout>.      

    Button button = (Button) <layout>.findViewById(R.id.<id>);
    button.setOnClickListener( new .....);
    dialog.show();
