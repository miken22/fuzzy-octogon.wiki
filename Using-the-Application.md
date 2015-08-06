##Basic Usage

In this section we will quickly cover some general ways to use the application. You are able to quickly write and run Java code within the editor without needing to worry about project setups or any main methods. We will show some quick examples below to illustrate this.

___

###Simple Java Example

You can write Java commands in the editor and have it be compiled and run. To quickly illustrate this try something like:

    System.out.println("Hello World");

And hit the Build Script button. You should see `Hello World` printed in the log below.

Within the editing environment it is possible to declare field variables, write methods and write classes.

___

###Importing Java Packages

To use classes from a Java package, or the JUNG2 package or library provided, simply click **Build Tools** and click **Set Package Imports**. Look through the lists and check off the packages you wish to include and it can be used in your code.

For example, if the `java.util` package is imported any class within the `util` package can be used, so the following code will compile and run:

    ArrayList<Integer> list = new ArrayList<>();

    list.add(1);
    list.add(2);

    for (Integer i : list) {
        System.out.print(i);
    }

And the build log will display: `12`. Any imports added to the script will be saved along with the script so you do not have to re-select the packages when you load your work.

___

###Command Line Arguments

Command line arguments can be set to adjust the JVM run-time environment or as other parameters for the script being created. Simply go to **Build Tools** and choose **Set Command Line Arguments**, and set the arguments as needed.