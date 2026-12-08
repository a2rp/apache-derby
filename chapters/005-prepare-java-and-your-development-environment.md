# Chapter 005: Prepare Java and Your Development Environment

## What you will learn

- Tell a Java Development Kit apart from a Java runtime.
- Check that Java tools are available from a terminal.
- Understand `JAVA_HOME` and `PATH` without confusing them.
- Create and run a tiny Java program before adding Derby.
- Keep Java, Derby, and JDBC library versions compatible.

## Why Java setup comes before Derby

Derby runs in Java applications, so a working Java development environment makes database examples easier to understand. The development kit, usually called a JDK, includes tools for compiling Java source code. A runtime can execute compiled Java programs but may not include the compiler.

You will use two commands often:

```text
java -version
javac -version
```

`java` runs a compiled program. `javac` compiles a `.java` source file. If the first command works but the second does not, the JDK may be missing or the command path may not include its tools.

## Check your Java installation

Open a terminal and run:

```text
java -version
javac -version
```

You should see version information from both commands. Exact output depends on the Java vendor and release. For example, it may start with text such as `openjdk version` or `javac` followed by a version number.

Do not compare version strings by guessing from memory. A Java release can have a major version and extra update numbers. When you later choose a Derby distribution, check that its documented Java requirements match the JDK you plan to use.

## Understand `JAVA_HOME` and `PATH`

`JAVA_HOME` is a variable that points to the root directory of a JDK installation. `PATH` is a list of directories the operating system searches when you type a command. Adding the JDK's `bin` directory to `PATH` makes commands such as `java` and `javac` available in a terminal.

Conceptually:

```text
JAVA_HOME = C:\Program Files\Java\jdk-sample
PATH includes %JAVA_HOME%\bin
```

The directory shown is only an example. Use the actual installation directory on your computer.

To inspect variables in PowerShell:

```powershell
$env:JAVA_HOME
$env:Path
```

In Windows Command Prompt:

```bat
echo %JAVA_HOME%
echo %PATH%
```

In a Unix-like shell:

```sh
echo "$JAVA_HOME"
echo "$PATH"
```

If `JAVA_HOME` is blank but `java -version` works, Java may still be installed. Some tools use `JAVA_HOME`, so setting it to the correct JDK directory can be useful. If `java` works but `javac` does not, check that the JDK's `bin` directory is on `PATH`.

## Example 1: Find out which Java command is running

On PowerShell or Command Prompt, Windows can show the executable path with:

```bat
where java
where javac
```

On macOS or Linux, use:

```sh
which java
which javac
```

If more than one location is printed, the first matching command in `PATH` is normally the one the shell selects. An IDE can use a different JDK from the terminal, so compare their configuration if the versions disagree.

## Example 2: Compile and run a small Java file

Create a file named `HelloDatabase.java`:

```java
public class HelloDatabase {
    public static void main(String[] args) {
        System.out.println("Java is ready for database practice.");
    }
}
```

From the folder containing the file, run:

```text
javac HelloDatabase.java
java HelloDatabase
```

The expected output is:

```text
Java is ready for database practice.
```

The compiler creates `HelloDatabase.class`. The `java` command runs the class. You do not include `.class` after the class name.

## Example 3: Use a clean project folder

Keep learning files in a project directory, for example:

```text
derby-practice/
  src/
    HelloDatabase.java
  data/
```

Later, a database directory may appear under `data`. Do not add a live database directory to Git as if it were source code. Database files may contain personal or test data, and their internal formats are managed by the engine.

For early examples that use a classpath, keep track of the current working directory. A relative path such as `lib/derby.jar` is interpreted from the directory where the command runs, not automatically from the source file's location.

## Example 4: Read command errors calmly

If the terminal says `java is not recognized` or `command not found`, the shell cannot find the Java executable. Check the JDK installation and `PATH`.

If it says `javac is not recognized`, a runtime may be installed without compiler tools, or the JDK `bin` path may be missing.

If Java starts but a later program reports an unsupported class version, the program was compiled for a newer Java release than the runtime can execute. Use compatible build and runtime versions.

## Version compatibility habit

When choosing Java and Derby, record the exact versions used by your practice project:

```text
JDK:       write the output of java -version
Compiler:  write the output of javac -version
Derby:     write the release printed by its tools or distribution
Driver:    note whether the application uses embedded or client JDBC
```

Do not copy an old installation recipe without checking the release it describes. Driver names, runtime requirements, and module behavior can vary between Derby releases. This course will call out version assumptions as the examples get specific.

## Key ideas

- A JDK provides development tools such as `javac`.
- `java -version` checks the runtime command; `javac -version` checks the compiler.
- `JAVA_HOME` points to a JDK installation. `PATH` helps the terminal find commands.
- A terminal and an IDE can select different Java installations.
- Match the Java runtime and Derby release before running database code.

## Exercises with solutions

### Exercise 1

Which command compiles `HelloDatabase.java`?

**Solution:** `javac HelloDatabase.java` compiles the source file.

### Exercise 2

Which command runs the compiled `HelloDatabase` class?

**Solution:** `java HelloDatabase` runs it. The class name is supplied without `.java` or `.class`.

### Exercise 3

`java -version` succeeds, but `javac -version` fails. Give two likely causes.

**Solution:** Only a runtime may be installed, or the JDK is installed but its `bin` directory is not on `PATH`.

### Exercise 4

What is the difference between `JAVA_HOME` and `PATH`?

**Solution:** `JAVA_HOME` identifies the JDK root directory. `PATH` lists directories searched for executable commands. A shell can find Java through `PATH` even if `JAVA_HOME` is unset, but some build tools also need `JAVA_HOME`.

## Coding challenge with solution

### Challenge: Print the active Java runtime

Write a Java program that prints the runtime version and Java home directory. Compile and run it from a terminal.

### One solved answer

Save this as `RuntimeCheck.java`:

```java
public class RuntimeCheck {
    public static void main(String[] args) {
        System.out.println("Runtime version: "
                + System.getProperty("java.version"));
        System.out.println("Java home: "
                + System.getProperty("java.home"));
    }
}
```

Compile and run:

```text
javac RuntimeCheck.java
java RuntimeCheck
```

The output values come from the runtime that launched the program. If they do not match the JDK you expected, inspect the command path and the terminal or IDE configuration.
