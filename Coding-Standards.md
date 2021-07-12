# Coding Standards: Android Studio (Java)

## Project Structure:
Rinder follow the Android Gradle project structure that is defined on the Android Gradle plugin user guide. And JAVA for backend development.
## 1.Naming Conventions:
## a. Class files:
Class names are written in “UpperCamelCase”.
For classes that extend an Android component, the name of the class should end with the name of the component; for example: SignInActivity, SignUpFragment, ImageUploaderService, ChangePasswordDialog etc.
## b. Layout files:
Layout files should match the name of the Android components that they are intended for but moving the top level component name to the beginning. For example, if we are creating a layout for the LogInActivity, the name of the layout file should be activity_log_in.xml.
## c. Resources files:
Resources file names are written in lowercase_underscore.
Layout files should match the name of the Android components that they are intended for but moving the top level component name to the beginning. For example, if we are creating a layout for the LogInActivity, the name of the layout file should be activity_log_in.xml.
## d. Drawable files:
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


## f. Values files:
Resource files in the values folder should be plural, e.g. strings.xml, styles.xml, colors.xml, dimens.xml, attrs.xml.

## 2.Code guidelines:
## 1.Fields definition and naming:
Fields should be defined at the top of the file and they should follow the naming rules listed below.
* Private, non-static field names start with m.
* Private, static field names start with s.
* Other fields start with a lower case letter.
* Static final fields (constants) are ALL_CAPS_WITH_UNDERSCORES.

Example:
**public class MyClass {**<br>
    **public static final int SOME_CONSTANT = 42;**<br>
    **public int publicField;**<br>
    **private static MyClass sSingleton;**<br>
    **int mPackagePrivate;**<br>
    **private int mPrivate;**<br>
    **protected int mProtected;**<br>
**}**<br>
