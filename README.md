# EVENT_DRIVENT_PROGRAMMING_GROUP_2_BIT2101_SEMESTER_5[README.md](https://github.com/user-attachments/files/35912466/README.md)
# Airline Check-In Management System

Desktop event-driven Java Swing application developed for PROG209 at Limkokwing University of Creative Technology, Sierra Leone.

---

## 1. System Overview

This application provides an airport check-in counter interface for airline agents. It manages flights, passenger profiles, reservations, interactive visual seat assignment, baggage validation, and printable boarding passes.

### Technologies
- **Language**: Java 21
- **GUI Framework**: Java Swing
- **Build Tool**: Apache Maven
- **Database**: MySQL via JDBC (`PreparedStatement`)
- **Theme**: FlatLaf Light Look and Feel

---

## 2. Academic Project Alignment

- **GUI Components**: `JButton`, `JTextField`, `JComboBox`, `JTable`, `JRadioButton`, `JCheckBox`, `JScrollPane`, `JLabel`, `JDialog`.
- **Event Handling**: 
  - `ActionListener`: Form submissions, view transitions, filter updates.
  - `MouseListener`: Interactive visual seat selection on aircraft cabin layout and table double-clicks.
  - `DocumentListener`: Real-time searching as user types.
- **Layout Management**: `BorderLayout`, `CardLayout`, `GridLayout`, `FlowLayout`, `BoxLayout`.
- **Object-Oriented Programming**:
  - `Person` (abstract base class) extended by `User` and `Passenger` demonstrating polymorphism via `getRoleDescription()`.
  - `BaseViewPanel` (abstract UI panel) extended by each module view.
  - `ModernButton` extending `JButton` with custom drawing.
- **Accessibility**: Component descriptions via `AccessibleContext`, keyboard shortcuts (`Alt+L`, `Alt+C`, `Alt+X`), and field tooltips.

---

## 3. Database Setup

1. Start Apache and MySQL in XAMPP.
2. The application automatically initializes the database schema (`airline_db`) and sample data on startup.
3. Alternatively, manually import `database/schema.sql` via phpMyAdmin or the MySQL CLI:
   ```bash
   mysql -u root -p < database/schema.sql
   ```
4. Default credentials:
   - Host: `localhost:3306`
   - Database: `airline_db`
   - User: `root`
   - Password: *(empty)*

---

## 4. How to Run in IntelliJ IDEA

1. Open **IntelliJ IDEA**.
2. Select **File -> Open...** and navigate to this folder (`Airline_CheckIn_System`).
3. IntelliJ will automatically detect the Maven project. If prompted, click **Trust Project** and **Load Maven Project**.
4. Set the Project SDK to Java 21:
   - Navigate to **File -> Project Structure -> Project**.
   - Ensure SDK is set to **openjdk-21**.
5. Locate `src/main/java/com/airline/Main.java`.
6. Right-click `Main.java` and select **Run 'Main.main()'**.

---

## 5. Default Demonstration Credentials

- **Administrator**:
  - Username: `admin`
  - Password: `admin123`
- **Check-In Agent**:
  - Username: `agent`
  - Password: `agent123`
