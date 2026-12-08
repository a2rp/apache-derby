# Chapter 055 - Build a Java Command-Line Database Application

## What you will learn

- Organize a small Java application around Derby and JDBC.
- Create a database schema safely.
- Add, list, and update records with prepared statements.
- Separate console input from database operations.
- Run the application and handle errors cleanly.

## 1. Project goal

Build a command-line task tracker. A user can add a task, list tasks, and mark a task complete. The application uses an embedded Derby database and keeps committed tasks between runs.

The design has three responsibilities:

- Console code reads input and displays output.
- A repository class performs SQL operations.
- A database helper opens connections and creates the schema.

## 2. Create the task table

~~~sql
CREATE TABLE task (
    task_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(120) NOT NULL,
    completed BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
~~~

Create the table once. The application should detect or migrate the schema rather than dropping and recreating it on each launch.

## 3. Open the database

~~~java
final class Database {
    private static final String URL = "jdbc:derby:taskDB;create=true";

    static Connection open() throws SQLException {
        return DriverManager.getConnection(URL);
    }

    private Database() {}
}
~~~

The working directory determines where the relative database path is created. Use a configured stable path for an installed application.

## 4. Create the repository

A repository keeps SQL away from console parsing:

~~~java
final class TaskRepository {
    int add(String title) throws SQLException {
        String sql = "INSERT INTO task (title) VALUES (?)";
        try (Connection connection = Database.open();
             PreparedStatement statement = connection.prepareStatement(sql)) {
            statement.setString(1, title);
            return statement.executeUpdate();
        }
    }

    List<String> list() throws SQLException {
        String sql =
            "SELECT task_id, title, completed FROM task ORDER BY task_id";
        List<String> tasks = new ArrayList<>();

        try (Connection connection = Database.open();
             PreparedStatement statement = connection.prepareStatement(sql);
             ResultSet rows = statement.executeQuery()) {
            while (rows.next()) {
                tasks.add(rows.getInt("task_id") + " | "
                        + rows.getString("title") + " | "
                        + (rows.getBoolean("completed")
                           ? "done" : "open"));
            }
        }
        return tasks;
    }
}
~~~

A production app may reuse a pool or a longer-lived service connection. This small example opens a connection per operation so resource ownership stays simple.

## 5. Mark a task complete

~~~java
int markComplete(int taskId) throws SQLException {
    String sql = "UPDATE task SET completed = TRUE WHERE task_id = ?";
    try (Connection connection = Database.open();
         PreparedStatement statement = connection.prepareStatement(sql)) {
        statement.setInt(1, taskId);
        return statement.executeUpdate();
    }
}
~~~

The caller checks whether one row changed. If the result is zero, no task had that ID.

## 6. Read console input

Use a single Scanner for the console:

~~~java
Scanner input = new Scanner(System.in);
System.out.print("Task title: ");
String title = input.nextLine().trim();

if (title.isEmpty()) {
    System.out.println("Title cannot be empty.");
}
~~~

Do not construct SQL using user text. Pass it as a PreparedStatement value.

## 7. Build a simple menu

~~~java
while (true) {
    System.out.println("1. Add task");
    System.out.println("2. List tasks");
    System.out.println("3. Complete task");
    System.out.println("0. Exit");
    System.out.print("> ");

    String choice = input.nextLine().trim();
    switch (choice) {
        case "1" -> addTask(input, repository);
        case "2" -> listTasks(repository);
        case "3" -> completeTask(input, repository);
        case "0" -> { return; }
        default -> System.out.println("Choose a listed option.");
    }
}
~~~

Separate each menu action into a small method. Validate numbers before parsing and show a friendly message for invalid input.

## 8. Handle errors at the application boundary

Catch SQLException around a user operation, log its SQLState and safe details, and show a useful message. Do not catch broad Exception and silently continue.

If the database cannot open, explain that the task could not be saved. Do not claim success until the SQL statement succeeds.

## 9. Compile and run

Add compatible Derby libraries to the Java classpath. Compile the source files and start the main class with the same classpath. The exact command depends on the project's JDK and Derby distribution layout.

On first run, the application creates or opens the database. On later runs, it reads the same committed tasks from the same database path.

## 10. Test the project manually

- Add a task with normal text.
- Try an empty title.
- List tasks.
- Mark an existing task complete.
- Try an unknown ID.
- Exit and restart the application.
- Confirm the task remains and its completion state is preserved.
- Test text with quotes to confirm parameters are handled safely.

## Worked examples

### Example A: Apostrophe in a title

A title such as "Read the user's guide" works with PreparedStatement because the title is data, not SQL syntax.

### Example B: Invalid menu input

If the user enters words where a task ID is expected, catch NumberFormatException at the input boundary and ask again. Do not send malformed input to SQL.

### Example C: Database path change

If the application is started from a different working directory, a relative taskDB path may open another database. Configure the path consistently.

## Exercises with answers

### 1. Why separate TaskRepository from menu code?

**Answer:** It keeps SQL and persistence logic separate from input and display, making each part easier to test and change.

### 2. Why use PreparedStatement for the title?

**Answer:** It binds user text as a value and prevents it from becoming SQL syntax.

### 3. What should the app do when UPDATE affects zero rows?

**Answer:** Report that no task matched the supplied ID.

### 4. Why should a successful message appear only after executeUpdate succeeds?

**Answer:** The app must not claim data was saved if the database operation failed.

### 5. Why can restarting from a different working directory show no tasks?

**Answer:** A relative URL may resolve to a different database folder.

### 6. What should happen to an empty task title?

**Answer:** Reject it before calling the repository, while the database NOT NULL rule remains a second layer of protection.

### 7. Why avoid catching and ignoring every exception?

**Answer:** It hides failures and leaves the user believing an operation succeeded when it may not have.

## Coding challenge: Complete a task tracker repository

Implement a repository with add, list, and markComplete methods. All resources must close, and user values must be bound as parameters.

### Solution

~~~java
final class TaskRepository {
    int add(String title) throws SQLException {
        if (title == null || title.isBlank()) {
            throw new IllegalArgumentException("Title is required");
        }

        try (Connection connection = Database.open();
             PreparedStatement statement = connection.prepareStatement(
                     "INSERT INTO task (title) VALUES (?)")) {
            statement.setString(1, title.trim());
            return statement.executeUpdate();
        }
    }

    List<String> list() throws SQLException {
        List<String> result = new ArrayList<>();
        String sql =
            "SELECT task_id, title, completed FROM task ORDER BY task_id";

        try (Connection connection = Database.open();
             PreparedStatement statement = connection.prepareStatement(sql);
             ResultSet rows = statement.executeQuery()) {
            while (rows.next()) {
                result.add(rows.getInt("task_id") + " | "
                        + rows.getString("title") + " | "
                        + (rows.getBoolean("completed") ? "done" : "open"));
            }
        }
        return result;
    }

    int markComplete(int taskId) throws SQLException {
        try (Connection connection = Database.open();
             PreparedStatement statement = connection.prepareStatement(
                     "UPDATE task SET completed = TRUE WHERE task_id = ?")) {
            statement.setInt(1, taskId);
            return statement.executeUpdate();
        }
    }
}
~~~

The main method should create the schema when needed, validate console input, and report the update count. Add migrations as the table evolves rather than dropping it on each run.

## Chapter recap

- A command-line app can use a console layer, repository, and database helper.
- Use prepared statements and try-with-resources.
- Keep the database path stable across runs.
- Validate input and report actual operation results.
- Test persistence, edge cases, and restart behavior.
