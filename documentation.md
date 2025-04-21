# Library Management system : 

## ✅ 1. User Stories
User Story 1: Add a Book

As a user
I want to add a new book
So that I can keep track of my library

Acceptance Criteria:
Book data is saved (title, author, date, isbn, availability)
Book appears in the list after submission

BDD Scenario:
Scenario: Adding a new book
  Given I am on the add book page
    When I enter "The Alchemist" by "Paulo Coelho" published on "1988-01-01" with ISBN "9780061122415" and submit
    Then I should see "The Alchemist" in the list of books

User Story 2: Update a Book
As a user
I want to edit book information
So that I can correct or improve existing records

BDD Scenario:

Scenario: Updating the author of a book
  Given a book titled "1984" by "George Orwell" with ISBN "1234567890123" exists
  When I update the author to "Eric Arthur Blair"
  Then the book should have "Eric Arthur Blair" as the author

User Story 3: Delete a Book
As a user
I want to remove a book
So that I can clean up books that are no longer needed

BDD Scenario:

Scenario: Deleting a book
  Given a book titled "Clean Code" exists
  When I delete the book
  Then the book should not exist in the system

## ✅ 2. Feature Files

features/addbook.feature

features/updatebook.feature

features/deletebook.feature


## ✅ 3. Test Results

3 features passed, 0 failed
3 scenarios passed, 0 failed
9 steps passed, 0 failed

![BDD Test screenshot](https://github.com/user-attachments/assets/07d23de3-0b2d-47ba-b28c-4c7af6a3fb56)


## ✅ 4. Summary
This Django project demonstrates a simple library management system using BDD methodology.
All core features (Add, Update, Delete) are tested using Gherkin scenarios in Behave with step definitions in Python.
The tests pass successfully, validating the correct behavior of the system.

