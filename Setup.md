For all systems JDK 7 or higher is required

###Windows Setup

On Windows systems the **JAVA_HOME** and **PATH** environment variables must point to the JDK

    From the command line:
         1. `set JAVA_HOME = "C:\Path\To\JDK"`
         2. `set PATH = "%PATH%;%JAVA_HOME%\bin"'

    Using the File Explorer:
         1. Right click My Computer/This PC (depending on Windows version)
         2. Select Properties
         3. Select System Properties. Must have admin privileges.
         4. Click Environment Variables
         5. Check if JAVA_HOME is in the list of system variables, if not click New
              5a. Name the variable JAVA_HOME, set the value to C:\PATH\TO\JDK
         6. Find the PATH system variable and click Edit (be careful!)
         7. At the end of the value add: `;C:\PATH\TO\JDK\bin`
         8. Click OK and close all the Windows.

To install the application run the `build.xml` file with ANT in Eclipse or from the command line.

To test that the system is using the JDK open the Command Line and type `javac -version` to make sure the correct compiler version is used and `java -version` to check which runtime is being used.

***
###Unix Setup

For Unix systems refer to [Oracle's Java Setup](http://docs.oracle.com/cd/E19509-01/820-3208/inst_cli_jdk_javahome_t/) to  set the system variables.

To install the application run the `build.xml` file with ANT in Eclipse or from the command line.

***

_Mac OS's are currently not supported._