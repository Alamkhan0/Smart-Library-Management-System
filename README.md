# Library Management System — Java + MySQL

A desktop Library Management System built for the TechnGlobal Java Minor
Project. Manages books, members, and borrow/return transactions with a
Swing GUI backed by a MySQL database via JDBC.

---

## 1. Project Scope

- Manage a catalog of **books** (add, edit, delete, search, sort).
- Manage **members** (add, edit, delete, search, sort).
- **Issue** and **return** books, with automatic due-date tracking and
  late-fee calculation.
- Track transaction status (`ISSUED`, `RETURNED`, `OVERDUE`) and filter by it.

---

## 2. Architecture

The project follows a layered architecture — standard practice for any
real Java application, and something worth pointing out in an interview:

```
UI Layer (Swing)        ui/            MainFrame, BooksPanel, MembersPanel, TransactionsPanel
        |
Business/Data Layer     dao/           BookDAO, MemberDAO, TransactionDAO
        |
Data Access             db/            DBConnection (JDBC connection factory)
        |
Domain Models           model/         Book, Member, Transaction
        |
Cross-cutting           util/          ValidationUtil
                         exception/     LibraryException
```

**Why this matters:** the UI never touches SQL directly, and the DAOs never
know about Swing. That separation is what makes the app testable and lets
you swap the UI (e.g. to JavaFX or a web frontend) without rewriting the
data layer.

**Key design decisions:**
- **PreparedStatement everywhere** — no string-concatenated SQL, so the app
  is not vulnerable to SQL injection.
- **Real JDBC transactions** for issuing/returning books
  (`TransactionDAO`): decrementing `available_copies` and inserting the
  transaction row happen inside one commit — if either step fails, both
  roll back, so the two tables can never drift out of sync.
- **Row-level locking** (`SELECT ... FOR UPDATE`) when checking book
  availability, to prevent a race condition if two users tried to issue the
  last copy at the same time.
- **Custom `LibraryException`** wraps both validation failures and SQL
  errors into clean, user-facing messages instead of leaking stack traces
  into the UI.
- **Centralized `ValidationUtil`** enforces input rules (email format, ISBN
  format, non-blank fields) consistently across every form.

---

## 3. Database Schema

Three tables (`sql/schema.sql`):

| Table          | Purpose                                                  |
|----------------|-----------------------------------------------------------|
| `books`        | Catalog: ISBN, title, author, genre, total/available copies |
| `members`      | Library members: name, email, phone, address              |
| `transactions` | Borrow/return records, linked to `books` and `members` via foreign keys |

`transactions.status` is an ENUM (`ISSUED`, `RETURNED`, `OVERDUE`).
Foreign keys use `ON DELETE CASCADE`. See `sql/schema.sql` for full DDL and
`sql/sample_data.sql` for test data.

---

## 4. Setup Instructions

### Prerequisites
- JDK 17+
- MySQL 8.x
- Maven (or import as a Maven project into NetBeans / Eclipse / IntelliJ)

### Step 1 — Create the database
```bash
mysql -u root -p < sql/schema.sql
mysql -u root -p < sql/sample_data.sql
```

### Step 2 — Configure credentials
Edit `src/main/resources/db.properties`:
```properties
db.url=jdbc:mysql://localhost:3306/library_management?useSSL=false&serverTimezone=UTC
db.user=root
db.password=your_password_here
```

### Step 3 — Build and run

**With Maven:**
```bash
mvn clean package
java -jar target/library-management-system.jar
```

**With NetBeans / Eclipse:**
1. File → Open Project → select the `LibraryManagementSystem` folder
   (both IDEs recognize `pom.xml` automatically).
2. Let the IDE download the `mysql-connector-j` dependency.
3. Run `Main.java`.

---

## 5. Usage

- **Books tab** — search by title/author/genre/ISBN, sort by any column,
  add/edit/delete books.
- **Members tab** — search by name/email/phone, sort, add/edit/delete
  members.
- **Transactions tab** — issue a book to a member (auto-sets a 14-day due
  date), return a book (auto-calculates a ₹5/day late fine if overdue),
  filter by status. Overdue transactions are recalculated automatically
  every time the tab loads.

---

## 6. Tools & Technologies

- Java (JDK 17), Swing (GUI)
- MySQL 8
- JDBC (`mysql-connector-j`)
- Maven (build/dependency management)

---

## 7. Possible Extensions

- Reservation queue for books that are fully checked out
- Email notifications for due/overdue books
- Admin login / role-based access
- Export reports (CSV/PDF) of overdue books or transaction history
