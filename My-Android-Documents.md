## Dialog
 My-Android-Doc/Screenshot at 2017-05-22 18:13:37.jpg 

### Alert Dialog
#1     

    AlertDialog.Builder builder = new AlertDialog.Builder( Context );
    builder.setMessage( "hello" );
    builder.setPositiveButton();
    builder.setNegativeButton();
    builder.setNeutralButton();
    builder.show();

#2 (Recommended)     

![Alert Dialog](https://raw.githubusercontent.com/hhansari/My-Android-Doc/master/Screenshot%20at%202017-05-22%2018%3A13%3A37.jpg)


    AlertDialog.Builder builder = new AlertDialog.Builder( Context );
    builder.setView(R.layout.<layout>);
    AlertDialog dialog = builder.create(); //you need AlertDialog for access to layouts id 
    dialog.show();

if you have a TextView in dialog.    

    TextView textView = (TextView) dialog.findViewById(R.id.footerTextView);
    textView.setOnClickListener(new ... );


### Custom Dialog    

![Custom](https://raw.githubusercontent.com/hhansari/My-Android-Doc/master/Screenshot%20at%202017-05-22%2018%3A24%3A06.jpg)    

    Dialog dialog = new Dialog( Context );
    dialog.setContentView( R.layout.<layout>);    
if you have Button in your <layout>.      

    Button button = (Button) <layout>.findViewById(R.id.<id>);
    button.setOnClickListener( new .....);
    dialog.show();

### Time Picker Dialog     

![Time Picker Dialog](https://raw.githubusercontent.com/hhansari/My-Android-Doc/master/Screenshot%20at%202017-05-24%2001%3A46%3A23.jpg)     

    TimePickerDialog dialog = new TimePickerDialog(MainActivity.this, new TimePickerDialog.OnTimeSetListener()... , 10, 22, true);
    //this method give you :  (int hourOfDay, int minute)
    dialog.show();      


### Date Picker Dialog     
![Date Picker Dialog](https://raw.githubusercontent.com/hhansari/My-Android-Doc/master/Screenshot%20at%202017-05-24%2002%3A09%3A49.jpg)      

    DatePickerDialog dialog = new DatePickerDialog(MainActivity.this, new DatePickerDialog.OnDateSetListener()... , int year, int month, int dayOfMonth) {
    //this method give you :  (int year, int month, int dayOfMonth)
    }
    }, 2017, 5, 22);
    dialog.show();
