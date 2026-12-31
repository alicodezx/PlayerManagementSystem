# Player Management System

A Java Swing desktop app for managing players from different sports, backed by a MySQL database. Built as an object-oriented programming project.

![Player Management System GUI](PlayerManagementSystem/images/gui.png)

## Features

- **Insert** a player with name, age, team, position and sport
- **Delete** a player by name
- **Search** for a player by name
- **Display all** players in the database
- Four sports: Cricket, Football, Basketball and Tennis

## OOP concepts

- An abstract `Player` base class with one subclass per sport: `CricketPlayer`, `FootballPlayer`, `BasketballPlayer`, `TennisPlayer`
- A `Displayable` interface for showing player details
- Inheritance, abstraction, polymorphism and encapsulation

## Database setup

Create the database and table in MySQL. `PlayerManagementSystem/schema.sql` holds a full dump.

```sql
CREATE DATABASE PlayerDB;
USE PlayerDB;

CREATE TABLE players (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    category VARCHAR(50),
    team VARCHAR(100),
    position VARCHAR(100)
);
```

The app connects to `jdbc:mysql://localhost:3306/PlayerDB` as `root` with an empty password, which is the XAMPP default. Change the connection in `PlayerGUI.java` if your setup differs.

## How to run

Requires Java 8 or newer, a running MySQL server, and [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/).

```bash
cd PlayerManagementSystem/src
javac -d ../out PlayerManagementSystem/*.java
java -cp "../out;mysql-connector-j.jar" PlayerManagementSystem.PlayerGUI
```

On macOS or Linux, use `:` instead of `;` in the classpath. Point the `mysql-connector-j.jar` path at wherever you saved the driver.

## License

[MIT](PlayerManagementSystem/LICENSE.txt)
