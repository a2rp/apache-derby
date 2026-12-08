# Chapter 008: Configure Derby Environment Variables

## What you will learn

- Understand what environment variables are and when a process reads them.
- Set `JAVA_HOME` and `DERBY_HOME` for a terminal session.
- Add a tool folder to `PATH` without replacing the existing path.
- Distinguish command search paths from Java class paths.
- Diagnose variables that are unset or point to the wrong directory.

## What is an environment variable?

An environment variable is a named value supplied to a program by the operating system or the shell that starts it. Programs use these values for configuration. For example, a Java tool can read `JAVA_HOME` to find a Java installation, and a shell can use `PATH` to find commands.

An environment variable set in one terminal window usually affects programs launched from that window. It does not automatically change every open terminal or IDE. This makes temporary settings useful for practice and troubleshooting.

## The variables you may encounter

| Variable | Purpose |
| --- | --- |
| `JAVA_HOME` | Points to the root of a Java development kit or runtime installation, depending on the tool's needs |
| `DERBY_HOME` | Points to the extracted Derby distribution root |
| `PATH` | Lists folders the shell searches for executable commands |
| `CLASSPATH` | Java's default list of locations to search for classes and JAR files when no class path is supplied another way |

For Java application work, prefer an explicit `-cp` or `--class-path` argument, or a project build configuration, instead of a machine-wide `CLASSPATH`. A global class path can make one project accidentally load libraries from another project.

## Set variables in PowerShell

Temporary settings in the current PowerShell window:

```powershell
$env:JAVA_HOME = 'C:\Program Files\Java\jdk-example'
$env:DERBY_HOME = 'C:\tools\db-derby-example-bin'
$env:Path = "$env:JAVA_HOME\bin;$env:DERBY_HOME\bin;$env:Path"
```

The paths are examples. Replace them with real folders. The last line adds the example `bin` folders before the current path while preserving the existing `PATH` value for this process.

Inspect the values:

```powershell
$env:JAVA_HOME
$env:DERBY_HOME
$env:Path -split ';'
```

Check that the expected files exist:

```powershell
Test-Path "$env:JAVA_HOME\bin\java.exe"
Test-Path "$env:DERBY_HOME\lib\derbyrun.jar"
```

## Set variables in Windows Command Prompt

```bat
set JAVA_HOME=C:\Program Files\Java\jdk-example
set DERBY_HOME=C:\tools\db-derby-example-bin
set PATH=%JAVA_HOME%\bin;%DERBY_HOME%\bin;%PATH%
```

Display a value with:

```bat
echo %JAVA_HOME%
echo %DERBY_HOME%
```

`set` changes the current Command Prompt and its child processes. It does not permanently save a system-wide value.

## Set variables in a Unix-like shell

```sh
export JAVA_HOME="$HOME/tools/jdk-example"
export DERBY_HOME="$HOME/tools/db-derby-example-bin"
export PATH="$JAVA_HOME/bin:$DERBY_HOME/bin:$PATH"
```

Inspect them with:

```sh
printf '%s\n' "$JAVA_HOME" "$DERBY_HOME"
printf '%s\n' "$PATH" | tr ':' '\n'
```

The path separator between entries is platform-specific. Windows commonly uses a semicolon, while Unix-like shells commonly use a colon.

## Example 1: Use Derby's tool runner directly

If you do not add Derby's `bin` folder to `PATH`, you can still run a tool by giving the runner's full path:

```powershell
java -jar "$env:DERBY_HOME\lib\derbyrun.jar" sysinfo
```

This command relies on Java being available through the shell's `PATH`, while `DERBY_HOME` helps construct the JAR path. `derbyrun.jar` can start Derby tools without requiring a global `CLASSPATH` for this command.

## Example 2: Understand Java's explicit class path

The shell's `PATH` helps locate the `java` executable. Java's class path helps the running Java process locate compiled classes and libraries. These are separate ideas.

```text
PATH:      find java.exe or another command
CLASSPATH: find Java classes and JAR files
```

A Java command can provide an explicit class path:

```text
java -cp "classes;lib/derby.jar" app.Main
```

On a Unix-like system the separator between class path entries is usually `:`:

```sh
java -cp "classes:lib/derby.jar" app.Main
```

These are examples only. A complete Derby program may need additional JARs, and the exact libraries depend on the Derby release and whether the application uses embedded or network access.

## Example 3: Diagnose a blank variable

If this prints nothing:

```powershell
$env:DERBY_HOME
```

then the variable is not set in the current PowerShell session. Set it again in that window and run the command. A variable configured in another shell or in a settings dialog may not be available to a terminal that was opened before the change.

## Avoid common mistakes

- Replacing all of `PATH` with one new folder and losing the existing entries.
- Adding the `lib` folder to `PATH` when the goal is to locate Java classes. That is a class path concern.
- Adding unrelated or multiple Derby releases to a global `CLASSPATH`.
- Assuming a variable set in one shell exists in every application.
- Forgetting that `JAVA_HOME` should point to the JDK root, not its `bin` folder.
- Copying the example directories literally instead of using the real installation paths.

## Key ideas

- Environment variables are inherited by processes started from a shell.
- `JAVA_HOME` and `DERBY_HOME` point to installation roots.
- `PATH` locates commands; a Java class path locates Java classes and libraries.
- Add to `PATH` while preserving its existing value.
- Prefer project-specific class paths over a global `CLASSPATH`.

## Exercises with solutions

### Exercise 1

Which variable helps a terminal find the `java` command?

**Solution:** `PATH` contains directories searched for commands. `JAVA_HOME` can help tools identify the Java installation, but the command search itself uses `PATH`.

### Exercise 2

Which variable should point to the Derby distribution root?

**Solution:** `DERBY_HOME` should point to the extracted distribution root, usually the folder containing `lib` and possibly `bin`.

### Exercise 3

Why is `PATH` different from Java's class path?

**Solution:** `PATH` locates executable programs such as `java`. A Java class path locates classes and JAR libraries used by the running Java program.

### Exercise 4

In PowerShell, what does `$env:Path = "$env:DERBY_HOME\bin;$env:Path"` preserve?

**Solution:** It places the Derby `bin` directory first and appends the existing path, so the previous command-search entries remain available in that PowerShell process.

### Exercise 5

Why can a terminal opened before a persistent environment change fail to see the new variable?

**Solution:** A process receives its environment when it starts. An already running terminal keeps its earlier environment, so opening a new terminal or setting the value in the current one is needed.

## Coding challenge with solution

### Challenge: Print a Derby setup report

Write a Java program that prints `JAVA_HOME` and `DERBY_HOME`, reports whether each is set, and checks for `lib/derbyrun.jar` under `DERBY_HOME` when that variable exists.

### One solved answer

Save this as `DerbyEnvironmentReport.java`:

```java
import java.nio.file.Files;
import java.nio.file.Paths;

public class DerbyEnvironmentReport {
    public static void main(String[] args) {
        String javaHome = System.getenv("JAVA_HOME");
        String derbyHome = System.getenv("DERBY_HOME");

        System.out.println("JAVA_HOME: " + show(javaHome));
        System.out.println("DERBY_HOME: " + show(derbyHome));

        if (derbyHome == null || derbyHome.trim().isEmpty()) {
            System.out.println("Set DERBY_HOME to check the Derby files.");
            return;
        }

        boolean runnerExists = Files.isRegularFile(
                Paths.get(derbyHome, "lib", "derbyrun.jar"));
        System.out.println("derbyrun.jar found: " + runnerExists);
    }

    private static String show(String value) {
        return value == null || value.trim().isEmpty() ? "not set" : value;
    }
}
```

Compile with `javac DerbyEnvironmentReport.java` and run with `java DerbyEnvironmentReport`. The report checks variable values and one file. It does not replace running `sysinfo` or checking version compatibility.
