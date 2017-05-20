### My Android Documents


#### Alert Dialog
#1     

    AlertDialog.Builder builder = new AlertDialog.Builder( Context );
    builder.setMessage( "hello" );
    builder.setPositiveButton();
    builder.setNegativeButton();
    builder.setNeutralButton();
    builder.show();

#2 (Recommended)     

    AlertDialog.Builder builder = new AlertDialog.Builder( Context );
    builder.setView(R.layout.<layout>);
    AlertDialog dialog = builder.create(); //you need AlertDialog for access to layouts id 
    dialog.show();

if you have a TextView in dialog.    

    TextView textView = (TextView) dialog.findViewById(R.id.footerTextView);
    textView.setOnClickListener(new ... );


#### Custom Dialog    
    Dialog dialog = new Dialog( Context );
    dialog.setContentView( R.layout.<layout>);    
if you have Button in your <layout>.      

    Button button = (Button) <layout>.findViewById(R.id.<id>);
    button.setOnClickListener( new .....);
    dialog.show();
