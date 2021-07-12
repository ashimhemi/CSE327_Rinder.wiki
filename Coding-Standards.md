Coding Standards: Android Studio (Java)
Project Structure:
Rinder follow the Android Gradle project structure that is defined on the Android Gradle plugin user guide. And JAVA for backend development.

1.Naming Conventions:
a. Class files:
Class names are written in “UpperCamelCase”.
For classes that extend an Android component, the name of the class should end with the name of the component; for example: SignInActivity, SignUpFragment, ImageUploaderService, ChangePasswordDialog etc.
b. Layout files:
Layout files should match the name of the Android components that they are intended for but moving the top level component name to the beginning. For example, if we are creating a layout for the LogInActivity, the name of the layout file should be activity_log_in.xml.
c. Resources files:
Resources file names are written in lowercase_underscore.
Layout files should match the name of the Android components that they are intended for but moving the top level component name to the beginning. For example, if we are creating a layout for the LogInActivity, the name of the layout file should be activity_log_in.xml.
d. Drawable files:
Naming conventions for drawables:
 		
		
		
		

<table style="width:100%">
  <tr>
    <th>Asset Type</th>
    <th>Prefix</th> 
    <th>Example</th>
  </tr>
  <tr>
    <td>Button</td>
    <td>btn_</td>
    <td>btn_send_pressed.9.png</td>
  </tr>
  <tr>
    <td>Icon</td>
    <td>Ic_</td>
    <td>ic_star.png</td>
  </tr>
<tr>
    <td>Dialog</td>
    <td>dialog_</td>
    <td>dialog_top.9.png</td>
  </tr>
 
</table>


f. Values files:
Resource files in the values folder should be plural, e.g. strings.xml, styles.xml, colors.xml, dimens.xml, attrs.xml.

2.Code guidelines:
a. Java style rules:
1.Fields definition and naming:
Fields should be defined at the top of the file and they should follow the naming rules listed below.

•	Private, non-static field names start with m.
•	Private, static field names start with s.
•	Other fields start with a lower case letter.
•	Static final fields (constants) are ALL_CAPS_WITH_UNDERSCORES.
Example:

public class MyClass {
    public static final int SOME_CONSTANT = 42;
    public int publicField;
    private static MyClass sSingleton;
    int mPackagePrivate;
    private int mPrivate;
    protected int mProtected;
}


2.Use spaces for indentation:
Use 4 space indents for blocks:
if (x == 1) {
    x++;
}

Use 8 space indents for line wraps:

Instrument i =
        someLongExpression(that, wouldNotFit, on, one, line);

3.Use standard brace style:
Braces go on the same line as the code before them.

class MyClass {
    int func() {
        if (something) {
            // ...
        } else if (somethingElse) {
            // ...
        } else {
            // ...
        }
    }
}
Braces around the statements are required unless the condition and the body fit on one line.

If the condition and the body fit on one line and that line is shorter than the max line length, then braces are not required, e.g.

if (condition) body();
This is bad:

if (condition)
    body();  // bad!
4.Class member ordering:
There is no single correct solution for this but using a logical and consistent order will improve code learnability and readability. It is recommendable to use the following order:

Constants
Fields
Constructors
Override methods and callbacks (public or private)
Public methods
Private methods
Inner classes or interfaces
Example:

public class MainActivity extends Activity {

    private static final String TAG = MainActivity.class.getSimpleName();

    private String mTitle;
    private TextView mTextViewTitle;

    @Override
    public void onCreate() {
        ...
    }

    public void setTitle(String title) {
    	mTitle = title;
    }

    private void setUpView() {
        ...
    }

    static class AnInnerClass {

    }

}
If your class is extending an Android component such as an Activity or a Fragment, it is a good practice to order the override methods so that they match the component's lifecycle. For example, if you have an Activity that implements onCreate(), onDestroy(), onPause() and onResume(), then the correct order is:

public class MainActivity extends Activity {

	//Order matches Activity lifecycle
    @Override
    public void onCreate() {}

    @Override
    public void onResume() {}

    @Override
    public void onPause() {}

    @Override
    public void onDestroy() {}

}
5.RxJava chains styling:
Rx chains of operators require line-wrapping. Every operator must go in a new line and the line should be broken before the .

public Observable<Location> syncLocations() {
    return mDatabaseHelper.getAllLocations()
            .concatMap(new Func1<Location, Observable<? extends Location>>() {
                @Override
                 public Observable<? extends Location> call(Location location) {
                     return mRetrofitService.getLocation(location.id);
                 }
            })
            .retry(new Func2<Integer, Throwable, Boolean>() {
                 @Override
                 public Boolean call(Integer numRetries, Throwable throwable) {
                     return throwable instanceof RetrofitError;
                 }
            });
}

b. XML style rules:
When an XML element doesn't have any contents, you must use self closing tags.

This is good:

<TextView
	android:id="@+id/text_view_profile"
	android:layout_width="wrap_content"
	android:layout_height="wrap_content" />
This is bad :

<!-- Don\'t do this! -->
<TextView
    android:id="@+id/text_view_profile"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content" >
</TextView>
