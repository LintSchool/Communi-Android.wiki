This page is a guidelines for naming convention 

#Choosing good names
The name of a class is usually a noun or a noun phrase explaining what the class is: List, PersonReader.

The name of a method is usually a verb or a verb phrase saying what the method does: close, readPersons. The name should also suggest if the method is mutating the object or returning a new one. For instance sort is sorting a collection in place, while sorted is returning a sorted copy of the collection.

The names should make it clear what the purpose of the entity is, so it's best to avoid using meaningless words (Manager, Wrapper etc.) in names.

When using an acronym as part of a declaration name, capitalize it if it consists of two letters (IOStream); capitalize only the first letter if it is longer (XmlFormatter, HttpInputStream).


# Github Branches

These are the naming conventions when creating any branch. 
- We have a `master` branch it is for production(aka playstore) versions.
- `release` for staging and prelaunch *release branch must be a working branch so that anytime we want to release everything will be ready*.
-`develop` that contains all of our features development, once a feature branch is done and feature is working we create a `Pull Request` to `develop` from the feature branch. if we want to upload APK for Testing is from `develop` branch.
- Then we have three types of feature branches .
`feature` , `fix`

and it's naming conversion as follows
```
feature/branchName
```

- `feature` is used for any new feature
- `fix` is for non fatal issues that is required by product
Once a feature branch is done and feature is working we create a `Pull Request` to `develop` from the feature branch.

> branch names are camel case with first letter is small then each word begins with a capital letter
> eg feature/loginUI
> eg fix/feedComments


### WIP

We are allowed to make a PR when task is finished or if it is a big task we can create a PR and write `WIP` or `work in progress` at PR name so that the reviewer won't merge this branch

# Naming Conventions

## Packages

When creating any package we use it all lower case with underscore as separator between words

```kotlin
utilites
eventdetails
```

## XML

### Layout Files

Of course when creating any layout file we must use lower case and we separate them with underscore

- When creating any xml layout file to be included at any file we name it `layout_view_name` we start it with layout
- When creating any adapter item we start it with `item` so file name will be `item_adapter_name`
- When creating any layout for activities we start it with `activity` so name will be `activity_activity_name`
- Also with fragments are the same `fragment_fragment_name`
- With dialogs we start it with `dialog` so file will be `dialog_dialog_name`

### Drawables

- When creating a drawable for any rounded background we name it `rounded_color_name` and if it has a stroke `rounded_color_name_with_stroke` ie: `rounded_white_with_stroke`
- If it is circle then it will be `circle_color_name`

### Variables Naming

When giving any id to any view at xml we us the initial of the used view then underscore then variable name with underscore

*we don't use Capital letters in naming any view.*

```java
android:id="@+id/tv_text_view" //text view
android:id="@+id/rl_relative_layout" //relative Layout
android:id="@+id/btn_button" //button
```

### icons / drawables

When defining any drawable (SVG or PNG) we use `ic_icon_name` for defining

```java
android:id="@+id/fa_text_view"
```

### Colors

We define each color by its name but if this color has different implementations with different values then it will be `color_name_hex_color` ie `grey_70`

### Strings

Each string id has a meaningful name as its value and if the string is presented multiple times as with colon at it we name it `title` ie `name` will be "Name" and `name_title` will be "Name:" difference is that the second contains colon

## Code

### File Names

Any File must be named as UpperCamelCase first letter of each of the multiple words capitalized

- When creating new Activity we name it as `ActivityNameActivity`
- With Fragments we start it with `FragmentNameFragment`

### Property names

Names of constants (properties marked with const, or top-level or object val properties with no custom get function that hold deeply immutable data) should use uppercase underscore-separated names:

```kotlin
const val MAX_COUNT = 8
val USER_NAME_FIELD = "UserName"
```
Names of top-level or object properties which hold objects with behavior or mutable data should use camel-case names:
```
val mutableCollection: MutableSet<String> = HashSet()
```

Names of properties holding references to singleton objects can use the same naming style as object declarations:
```
val PersonComparator: Comparator<Person> = /*...*/
```
For enum constants, it's OK to use either uppercase underscore-separated names (`enum class Color { RED, GREEN }`) or regular camel-case names starting with an uppercase first letter, depending on the usage.

### Class layout
Generally, the contents of a class is sorted in the following order:

Property declarations and initializer blocks
Secondary constructors
Method declarations
Companion object

> Do not sort the method declarations alphabetically or by visibility, and do not separate regular methods from
> extension methods. Instead, put related stuff together, so that someone reading the class from top to bottom can > follow the logic of what's happening. Choose an order (either higher-level stuff first, or vice versa) and stick > to it.
> Put nested classes next to the code that uses those classes. If the classes are intended to be used externally
> and aren't referenced inside the class, put them in the end, after the companion object.

### Function names
Names of functions, properties and local variables start with a lower case letter and use the camel case and no underscores:

```kotlin
fun processDeclarations() { /*...*/ }
var declarationCount = 1
```
Exception: factory functions used to create instances of classes can have the same name as the abstract return type:

```kotlin
interface Foo { /*...*/ }

class FooImpl : Foo { /*...*/ }

fun Foo(): Foo { return FooImpl() }
```