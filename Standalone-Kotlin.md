To configure a stand-alone kotlin project you need the Kotlin compiler. Installation instructions for the kotlin compiler are given here:

[Installing kotlin compiler](https://kotlinlang.org/docs/tutorials/command-line.html)

Once you the compiler is installed at your computer, you can run a little program to test it:

MyTest.kt

```kotlin
fun greetings() {
    println("hello world!")
}

fun main(args: Array<String>) {
    greetings()
}
```

To compile this file: `kotlinc MyTest.kt`

To run this program: `kotlin MyTestKt`

Usually you want to add some libraries to your programs, so you can download their jar files or delegate this to a program like gradle. This last option is recommended because gradle has a lot of nice features out of the box like git repository configuration, automated dependency management and a set of very useful predefined tasks (build, run, clean, etc).

To install gradle you can follow the instructions on this page:

[Installing gradle](https://gradle.org/install/)

Once installed, gradle can initialize project structures for some common languages, like kotlin, with:

`gradle init --type=kotlin-application` 

Or simply

`gradle init`

and follow the steps shown in the console.

I think letting gradle build the project structure is the best option, because it generates the `gradle.build` script.

As a comment, if you want the execution of gradle commands to be faster is recommended to configure gradle as a deamon. You can achieve this by adding the following line:

`org.gradle.daemon=true`

to the file

~/.gradle/gradle.properties
