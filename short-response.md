# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:** This table violates a few normalization rules. The biggest one is that patron info like name and email is repeated every time that patron checks out a book, and book info like title and author is repeated every time that book gets checked out, so you have a ton of duplicate data. The genres column also stores multiple values in one cell which is a problem because you can't query a single genre cleanly. To fix it I would split this into separate tables: a patrons table, a books table, a genres table, a checkouts table that links patrons to books using their ids, and a book_genres association table that links books to genres. That way each piece of info only lives in one place and the tables just reference each other with foreign keys.

---

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:** A one-to-many relationship is when one row in a table can relate to many rows in another table, but not the other way around. A real world example is one author writing many books, but each book only has one author. In the database you represent this by putting a foreign key on the many side, so the books table would have an author_id column pointing back to the authors table. A many-to-many relationship is when rows on both sides can relate to multiple rows on the other side, like students and classes since one student takes many classes and one class has many students. You can't represent that with just a foreign key on one side, so you need an association/bridge table that sits in between with a foreign key for each side, linking them together.

---

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:** Referential integrity means that a foreign key in one table always points to a row that actually exists in the other table, so you can never have a reference to something that doesn't exist. PostgreSQL enforces this by rejecting any insert or delete that would break that rule, so if you try to add a row with a foreign key that has no matching primary key somewhere else it will throw an error. This is why the order you create and drop tables matters. You have to create the table being referenced first before you create the table that references it, because the foreign key needs something to point to. And when dropping, you have to do it in reverse and drop the table with the foreign key first, otherwise PostgreSQL will block you because the other table still has rows depending on it.

---

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:** The association table needs a `UNIQUE (col1, col2)` constraint to prevent the same pair from being inserted more than once, like a student being enrolled in the same class twice. Without it nothing stops you from adding duplicate rows for the exact same relationship. Making each column individually `UNIQUE` would actually break everything because that would mean each student could only appear once in the whole table and each class could only appear once too, which defeats the whole point of a many-to-many relationship. The constraint needs to be on the combination of both columns together, so the same pair can't repeat but each individual id can still show up in multiple rows.

---