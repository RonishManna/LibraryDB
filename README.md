CREATE DATABASE LibraryDB;
USE LibraryDB;

CREATE TABLE Student (
    student_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(15),
    course VARCHAR(50)
);

CREATE TABLE Book (
    book_id INT PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    author VARCHAR(100),
    category VARCHAR(50),
    publisher VARCHAR(100),
    available_copies INT
);

CREATE TABLE LibraryStaff (
    staff_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    position VARCHAR(50),
    contact VARCHAR(15)
);

CREATE TABLE Borrow (
    borrow_id INT PRIMARY KEY,
    student_id INT,
    book_id INT,
    staff_id INT,
    issue_date DATE,
    due_date DATE,
    return_date DATE,
    FOREIGN KEY (student_id) REFERENCES Student(student_id),
    FOREIGN KEY (book_id) REFERENCES Book(book_id),
    FOREIGN KEY (staff_id) REFERENCES LibraryStaff(staff_id)
);

CREATE TABLE Fine (
    fine_id INT PRIMARY KEY,
    borrow_id INT,
    amount DECIMAL(10,2),
    status VARCHAR(20),
    FOREIGN KEY (borrow_id) REFERENCES Borrow(borrow_id)
);

INSERT INTO Student VALUES (1, 'Amit Sharma', 'amit@gmail.com', '9876543210', 'B.Sc Physics');
INSERT INTO Student VALUES (2, 'Priya Mehta', 'priya@gmail.com', '9876543211', 'B.A English');
INSERT INTO Student VALUES (3, 'Ravi Kumar', 'ravi@gmail.com', '9876543212', 'B.Com');
INSERT INTO Student VALUES (4, 'Sneha Patil', 'sneha@gmail.com', '9876543213', 'B.Sc CS');
INSERT INTO Student VALUES (5, 'Arjun Singh', 'arjun@gmail.com', '9876543214', 'B.A History');

INSERT INTO Book VALUES (101, 'Database Management Systems', 'Navathe', 'Computer Science', 'Pearson', 5);
INSERT INTO Book VALUES (102, 'Modern Physics', 'Arthur Beiser', 'Physics', 'McGraw Hill', 3);
INSERT INTO Book VALUES (103, 'Indian History', 'Bipan Chandra', 'History', 'Orient BlackSwan', 4);
INSERT INTO Book VALUES (104, 'Operating Systems', 'Galvin', 'Computer Science', 'Wiley', 2);
INSERT INTO Book VALUES (105, 'Business Economics', 'HL Ahuja', 'Commerce', 'S Chand', 6);

INSERT INTO LibraryStaff VALUES (1, 'Sunita Verma', 'Librarian', '9123456780');
INSERT INTO LibraryStaff VALUES (2, 'Rohit Singh', 'Assistant', '9234567890');

INSERT INTO Borrow VALUES (1, 1, 101, 1, '2025-09-01', '2025-09-15', NULL);
INSERT INTO Borrow VALUES (2, 2, 102, 2, '2025-09-05', '2025-09-19', '2025-09-18');
INSERT INTO Borrow VALUES (3, 3, 103, 1, '2025-09-07', '2025-09-21', NULL);
INSERT INTO Borrow VALUES (4, 4, 104, 1, '2025-09-10', '2025-09-24', NULL);
INSERT INTO Borrow VALUES (5, 5, 105, 2, '2025-09-12', '2025-09-26', NULL);

INSERT INTO Fine VALUES (1, 1, 50.00, 'Unpaid');
INSERT INTO Fine VALUES (2, 2, 0.00, 'Paid');
INSERT INTO Fine VALUES (3, 3, 20.00, 'Unpaid');

SELECT s.name, b.title, br.issue_date, br.due_date
FROM Borrow br
JOIN Student s ON br.student_id = s.student_id
JOIN Book b ON br.book_id = b.book_id
WHERE s.name = 'Amit Sharma';

SELECT s.name, b.title, br.due_date
FROM Borrow br
JOIN Student s ON br.student_id = s.student_id
JOIN Book b ON br.book_id = b.book_id
WHERE br.return_date IS NULL AND br.due_date < CURDATE();

SELECT s.name, COUNT(br.borrow_id) AS total_books
FROM Student s
JOIN Borrow br ON s.student_id = br.student_id
GROUP BY s.name;

SELECT s.name, f.amount, f.status
FROM Fine f
JOIN Borrow br ON f.borrow_id = br.borrow_id
JOIN Student s ON br.student_id = s.student_id 
WHERE f.status = 'Unpaid';

SELECT b.title, COUNT(br.borrow_id) AS borrow_count
FROM Borrow br
JOIN Book b ON br.book_id = b.book_id
GROUP BY b.title
ORDER BY borrow_count DESC
LIMIT 3;
