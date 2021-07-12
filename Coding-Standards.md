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