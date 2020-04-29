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

