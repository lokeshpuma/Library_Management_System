# Library Management System

A desktop application built with Java Swing for managing library operations efficiently. This system provides a user-friendly interface for managing books, staff, and administrative functions.

## Features

- **User Authentication**: Secure login system for authorized access
- **Book Management**: 
  - View all available books
  - Add new books to the library
  - Remove books from inventory
- **Staff Management**:
  - View staff details
  - Add new staff members
  - Remove staff members
- **Admin Panel**: Edit admin credentials and manage system settings
- **Dashboard**: Centralized control panel for all library operations
- **Database Integration**: MySQL database for persistent data storage

## Project Structure

```
library-Management-system/
├── src/                          # Source files
│   ├── LoginPage.java           # Login authentication module
│   ├── LoginPage.form           # Login UI form
│   ├── Dashboard.java           # Main dashboard
│   ├── Dashboard.form           # Dashboard UI form
│   ├── Books_Available.java     # Book listing and management
│   ├── Books_Available.form     # Books UI form
│   ├── Add_Books.java           # Book addition module
│   ├── Add_Books.form           # Add books UI form
│   ├── Remove_Books.java        # Book removal module
│   ├── Remove_Books.form        # Remove books UI form
│   ├── Staff_Details.java       # Staff information display
│   ├── Staff_Details.form       # Staff details UI form
│   ├── Add_Staff.java           # Staff addition module
│   ├── Add_Staff.form           # Add staff UI form
│   ├── Remove_Staff.java        # Staff removal module
│   ├── Remove_Staff.form        # Remove staff UI form
│   ├── Edit_Admin.java          # Admin settings module
│   └── Edit_Admin.form          # Edit admin UI form
├── build/                        # Compiled class files
├── lib/                          # External libraries and dependencies
├── nbproject/                    # NetBeans project configuration
├── build.xml                     # Ant build configuration
├── manifest.mf                   # Manifest file for JAR
└── README.md                     # This file
```

## Technology Stack

- **Language**: Java (JDK 8 or higher)
- **GUI Framework**: Java Swing
- **Database**: MySQL
- **Build Tool**: Apache Ant / NetBeans IDE
- **IDE**: NetBeans

## Prerequisites

Before running the application, ensure you have:

1. **Java Development Kit (JDK)** - Version 8 or higher
   - Download from: https://www.oracle.com/java/technologies/downloads/
   - Set `JAVA_HOME` environment variable

2. **MySQL Server** - Version 5.7 or higher
   - Download from: https://www.mysql.com/downloads/
   - Default port: 3306

3. **MySQL Connector/J** - JDBC driver for Java
   - Usually included in the `lib/` directory

## Database Setup

1. **Create the database:**
   ```sql
   CREATE DATABASE library_db;
   ```

2. **Create necessary tables:**
   ```sql
   USE library_db;
   
   CREATE TABLE books (
       book_id INT PRIMARY KEY AUTO_INCREMENT,
       title VARCHAR(255) NOT NULL,
       author VARCHAR(255) NOT NULL,
       isbn VARCHAR(20),
       quantity INT,
       publication_year INT
   );
   
   CREATE TABLE staff (
       staff_id INT PRIMARY KEY AUTO_INCREMENT,
       name VARCHAR(255) NOT NULL,
       email VARCHAR(255),
       phone VARCHAR(15),
       position VARCHAR(100),
       hire_date DATE
   );
   
   CREATE TABLE admin (
       admin_id INT PRIMARY KEY AUTO_INCREMENT,
       username VARCHAR(100) UNIQUE NOT NULL,
       password VARCHAR(255) NOT NULL
   );
   ```

3. **Update database credentials in code:**
   - Open `src/Dashboard.java`
   - Modify the connection string, username, and password in the `connectToDatabase()` method:
   ```java
   String url = "jdbc:mysql://localhost:3306/library_db";
   String user = "root";           // Your MySQL username
   String password = "cse123";     // Your MySQL password
   ```

## Installation & Compilation

### Using NetBeans IDE:
1. Open NetBeans IDE
2. Go to `File` → `Open Project`
3. Navigate to the project directory and open it
4. Right-click on the project → `Build` (or press F11)
5. Right-click on the project → `Run` (or press F6)

### Using Command Line (macOS/Linux):
```bash
# Navigate to project directory
cd library-Management-system

# Compile the project
javac -cp lib/*:src src/*.java -d build/classes

# Run the application
java -cp lib/*:build/classes LoginPage
```

### Using Command Line (Windows):
```bash
# Navigate to project directory
cd library-Management-system

# Compile the project
javac -cp lib\*;src src\*.java -d build\classes

# Run the application
java -cp lib\*;build\classes LoginPage
```

## Usage

1. **Launch the Application:**
   - Run the application using NetBeans or command line
   - The login page will appear

2. **Login:**
   - Enter your admin credentials (default or previously created)
   - Click the login button

3. **Navigate Dashboard:**
   - **Books Available**: View all books in the library
   - **Add Books**: Register new books into the system
   - **Remove Books**: Delete books from inventory
   - **Staff Details**: View information about library staff
   - **Add Staff**: Register new staff members
   - **Remove Staff**: Remove staff from the system
   - **Edit Admin**: Modify administrator credentials

## Building the Project

### Using Ant:
```bash
ant clean build
ant jar
```

This will create a JAR file in the `dist/` directory.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Database connection failed | Ensure MySQL server is running and credentials are correct in Dashboard.java |
| JAR file not found | Run `ant jar` to build the JAR file |
| Missing MySQL Connector | Add MySQL JDBC driver JAR to the `lib/` folder |
| ClassNotFoundException | Ensure all JAR files in `lib/` are in the classpath |

## Default Credentials

- **Username**: admin
- **Password**: admin123

**Note**: Change these credentials after first login for security.

## Future Enhancements

- [ ] Add user roles and permissions
- [ ] Implement book reservation system
- [ ] Add fine management for overdue books
- [ ] Create reporting and statistics features
- [ ] Implement search and filter functionality
- [ ] Add backup and restore functionality
- [ ] Support for multiple library branches

## Contributing

Feel free to fork this project and submit pull requests for any improvements.

## License

This project is open source and available under the MIT License.

## Author

- Created by: HP

## Support

For issues, questions, or suggestions, please create an issue in the project repository.

---

**Last Updated**: February 2026
