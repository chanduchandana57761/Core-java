# SET 1 – Student Management Answer Key

## Section A – Core Java Programs

Save each program in a file matching its public class name.

### 1. Even or odd using the ternary operator

```java
import java.util.Scanner;

public class EvenOdd {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter a number: ");
        int number = scanner.nextInt();
        String result = (number % 2 == 0) ? "Even" : "Odd";
        System.out.println(result);
        scanner.close();
    }
}
```

### 2. Largest of three numbers using if-else

```java
import java.util.Scanner;

public class LargestOfThree {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter three numbers: ");
        int a = scanner.nextInt();
        int b = scanner.nextInt();
        int c = scanner.nextInt();

        if (a >= b && a >= c) {
            System.out.println("Largest: " + a);
        } else if (b >= a && b >= c) {
            System.out.println("Largest: " + b);
        } else {
            System.out.println("Largest: " + c);
        }
        scanner.close();
    }
}
```

### 3. Multiplication table using a for loop

```java
import java.util.Scanner;

public class MultiplicationTable {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter a number: ");
        int number = scanner.nextInt();
        for (int i = 1; i <= 10; i++) {
            System.out.println(number + " x " + i + " = " + (number * i));
        }
        scanner.close();
    }
}
```

### 4. Sum of digits

```java
import java.util.Scanner;

public class SumOfDigits {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter an integer: ");
        int number = Math.abs(scanner.nextInt());
        int sum = 0;
        while (number > 0) {
            sum += number % 10;
            number /= 10;
        }
        System.out.println("Sum of digits: " + sum);
        scanner.close();
    }
}
```

### 5. Number palindrome

```java
import java.util.Scanner;

public class NumberPalindrome {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter an integer: ");
        int number = scanner.nextInt();
        int original = number;
        int reversed = 0;
        while (number > 0) {
            reversed = reversed * 10 + number % 10;
            number /= 10;
        }
        if (original >= 0 && original == reversed) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not a palindrome");
        }
        scanner.close();
    }
}
```

## Section B – MySQL

### 1. Create the database

```sql
CREATE DATABASE college_db;
```

### 2. Create the students table

```sql
USE college_db;

CREATE TABLE students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100),
    age INT,
    department VARCHAR(50),
    marks DOUBLE
);
```

### 3. Insert one student record

```sql
INSERT INTO students (student_id, student_name, age, department, marks)
VALUES (101, 'Asha Kumar', 20, 'Computer Science', 82.5);
```

### 4. Display students scoring more than 75

```sql
SELECT * FROM students WHERE marks > 75;
```

### 5. Update marks for student ID 101

```sql
UPDATE students SET marks = 90.0 WHERE student_id = 101;
```

## Section C – OOPS Coding

### Question 1 – Student Class

```java
public class Student {
    private int studentId;
    private String studentName;
    private double marks;

    public Student(int studentId, String studentName, double marks) {
        this.studentId = studentId;
        this.studentName = studentName;
        this.marks = marks;
    }

    public int getStudentId() { return studentId; }
    public void setStudentId(int studentId) { this.studentId = studentId; }
    public String getStudentName() { return studentName; }
    public void setStudentName(String studentName) { this.studentName = studentName; }
    public double getMarks() { return marks; }
    public void setMarks(double marks) { this.marks = marks; }

    public void displayDetails() {
        System.out.println("Student ID: " + studentId);
        System.out.println("Student Name: " + studentName);
        System.out.println("Marks: " + marks);
    }

    public static void main(String[] args) {
        Student student = new Student(101, "Asha Kumar", 82.5);
        student.displayDetails();
    }
}
```

### Question 2 – Inheritance and Method Overriding

```java
class Student {
    protected int studentId;
    protected String studentName;

    public Student(int studentId, String studentName) {
        this.studentId = studentId;
        this.studentName = studentName;
    }

    public void displayDetails() {
        System.out.println("Student ID: " + studentId);
        System.out.println("Student Name: " + studentName);
    }
}

class ScholarshipStudent extends Student {
    private double scholarshipAmount;

    public ScholarshipStudent(int studentId, String studentName, double scholarshipAmount) {
        super(studentId, studentName);
        this.scholarshipAmount = scholarshipAmount;
    }

    @Override
    public void displayDetails() {
        super.displayDetails();
        System.out.println("Scholarship Amount: " + scholarshipAmount);
    }
}

public class ScholarshipDemo {
    public static void main(String[] args) {
        ScholarshipStudent student =
                new ScholarshipStudent(102, "Ravi Shah", 15000.0);
        student.displayDetails();
    }
}
```

## Section D – JDBC CRUD Application

The application expects MySQL and the MySQL Connector/J driver to be available. Set the database username and password in `DBConnection` for your MySQL installation.

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Scanner;

class DBConnection {
    private static final String URL = "jdbc:mysql://localhost:3306/college_db";
    private static final String USER = "root";
    private static final String PASSWORD = "your_password";

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }
}

public class StudentManagementApp {
    public static void addStudent(Scanner scanner, Connection connection)
            throws SQLException {
        System.out.print("Student ID: ");
        int id = scanner.nextInt();
        scanner.nextLine();
        System.out.print("Student name: ");
        String name = scanner.nextLine();
        System.out.print("Age: ");
        int age = scanner.nextInt();
        scanner.nextLine();
        System.out.print("Department: ");
        String department = scanner.nextLine();
        System.out.print("Marks: ");
        double marks = scanner.nextDouble();

        String sql = "INSERT INTO students (student_id, student_name, age, department, marks) "
                   + "VALUES (?, ?, ?, ?, ?)";
        try (PreparedStatement statement = connection.prepareStatement(sql)) {
            statement.setInt(1, id);
            statement.setString(2, name);
            statement.setInt(3, age);
            statement.setString(4, department);
            statement.setDouble(5, marks);
            System.out.println(statement.executeUpdate() + " student record added.");
        }
    }

    public static void displayStudents(Connection connection) throws SQLException {
        String sql = "SELECT student_id, student_name, age, department, marks FROM students";
        try (PreparedStatement statement = connection.prepareStatement(sql);
             ResultSet resultSet = statement.executeQuery()) {
            while (resultSet.next()) {
                System.out.println("ID: " + resultSet.getInt("student_id")
                        + ", Name: " + resultSet.getString("student_name")
                        + ", Age: " + resultSet.getInt("age")
                        + ", Department: " + resultSet.getString("department")
                        + ", Marks: " + resultSet.getDouble("marks"));
            }
        }
    }

    public static void updateStudent(Scanner scanner, Connection connection)
            throws SQLException {
        System.out.print("Enter student ID: ");
        int id = scanner.nextInt();
        System.out.print("Enter new marks: ");
        double marks = scanner.nextDouble();
        String sql = "UPDATE students SET marks = ? WHERE student_id = ?";
        try (PreparedStatement statement = connection.prepareStatement(sql)) {
            statement.setDouble(1, marks);
            statement.setInt(2, id);
            System.out.println(statement.executeUpdate() + " student record updated.");
        }
    }

    public static void deleteStudent(Scanner scanner, Connection connection)
            throws SQLException {
        System.out.print("Enter student ID to delete: ");
        int id = scanner.nextInt();
        String sql = "DELETE FROM students WHERE student_id = ?";
        try (PreparedStatement statement = connection.prepareStatement(sql)) {
            statement.setInt(1, id);
            System.out.println(statement.executeUpdate() + " student record deleted.");
        }
    }

    public static void main(String[] args) {
        try (Scanner scanner = new Scanner(System.in);
             Connection connection = DBConnection.getConnection()) {
            int choice;
            do {
                System.out.println("\n1. Add Student");
                System.out.println("2. View Students");
                System.out.println("3. Update Student Marks");
                System.out.println("4. Delete Student");
                System.out.println("5. Exit");
                System.out.print("Choose an option: ");
                choice = scanner.nextInt();

                try {
                    switch (choice) {
                        case 1 -> addStudent(scanner, connection);
                        case 2 -> displayStudents(connection);
                        case 3 -> updateStudent(scanner, connection);
                        case 4 -> deleteStudent(scanner, connection);
                        case 5 -> System.out.println("Exiting...");
                        default -> System.out.println("Invalid option.");
                    }
                } catch (SQLException e) {
                    System.out.println("Database operation failed: " + e.getMessage());
                }
            } while (choice != 5);
        } catch (SQLException e) {
            System.out.println("Could not connect to the database: " + e.getMessage());
        }
    }
}
```
