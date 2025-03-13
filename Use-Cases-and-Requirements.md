### 1. Track Reading Progress (Page Number Input)  
**Purpose:** Allow the user to track where they left off in a book.  
**User:** Any user of the app  
**Description:**  
- The user selects a book from their reading list.  
- They enter the last page read before stopping.  
- The app saves the progress, allowing them to resume reading later.  

#### Functional Requirements:  
- [**FR8: Page Tracking**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/8) – The user can input the last page number read for a book.  
- [**FR9: View Page Progress**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/9) – The user can view the last page number entered for books.  

#### Non-Functional Requirement:  
- [**NFR1: Performance**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/17) – Data entry and updates should have a response time of ≤ 2 seconds.  

---

### 2. Add a Book to the “Books to Read” List  
**Purpose:** Enable the user to track new books they want to read.  
**User:** Any user of the app  
**Description:**  
- The user enters the Title, Author, and ISBN of a book.  
- They mark it with a “To Read” flag.  
- The book is stored in their “Books to Read” list for future reference.  

#### Functional Requirements:  
- [**FR1: Book Entry**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/1) – The user can input the Title, Author, and optionally ISBN for books.  
- [**FR4: To-Read Tracking**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/4) – The user can flag a book as “To Read.”  
- [**FR5: To-Read List**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/5) – The user can view a list of books flagged as “To Read.”  
- [**FR10: Editing & Deleting Books**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/10) – The user can modify book details or remove them if needed.  

#### Non-Functional Requirement:  
- [**NFR2: Intuitive UI**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/18) – The app must be easy to navigate and require minimal learning.  

---

### 3. Mark a Book as “Finished”  
**Purpose:** Allow the user to track books they have completed.  
**User:** Any user of the app  
**Description:**  
- The user selects a book from their list.  
- They mark it as “Finished.”  
- The book is moved to the “Finished” section, updating their reading history.  

#### Functional Requirements:  
- [**FR6: Mark as Finished**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/6) – The user can flag a book as “Finished.”  
- [**FR7: Finished Books List**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/7) – The user can view a list of books flagged as “Finished.”  

#### Non-Functional Requirement:  
- [**NFR3: Availability & Reliability**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/21) – The app should maintain 99.9% uptime.  

---

### 4. Track Owned Books  
**Purpose:** Help the user keep track of books they own to avoid duplicates.  
**User:** Any user of the app  
**Description:**  
- The user enters the Title, Author, and ISBN of books they own.  
- They mark them as “Already Owned,” “To Read,” or “Finished.”  
- This allows them to check their collection before purchasing new books.  

#### Functional Requirements:  
- [**FR2: Book Ownership Tracking**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/2) – The user can flag a book as “Already Owned.”  
- [**FR3: Owned Books List**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/3) – The user can view a list of books flagged as “Already Owned.”  

#### Non-Functional Requirement:  
- [**NFR4: Data Integrity & Loss Prevention**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/22) – The app should maintain a two-sigma level of data accuracy (99.73% reliability).  

---

### 5. Track “Currently Reading” Books  
**Purpose:** Help the user differentiate between books they own and books they are actively reading.  
**User:** Any user of the app  
**Description:**  
- The user marks books they are actively reading with a “Currently Reading” status.  
- They can view this list separately from “To Read” and “Finished” books.  

#### Functional Requirements:  
- [**FR11: Currently Reading Tracking**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/11)* – The user can flag a book as “Currently Reading.”  
- [**FR12: Currently Reading List**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/12) – The user can view a list of books flagged as “Currently Reading.”  

#### Non-Functional Requirement:  
- [**NFR5: Stability**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/23) – The app should not freeze more than twice per 1,000 runs. 

---

### 6. Search for a Book  
**Purpose:** Help the user quickly find a book in their collection.  
**User:** Any user of the app  
**Description:**  
- The user searches by title, author, or ISBN.  
- The app returns the book's status (Owned, To Read, Currently Reading, or Finished).  

#### Functional Requirement:  
- [**FR13: Book Search**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/13) – The user can search for a book in their list and return its status.  

#### Non-Functional Requirement:  
- [**NFR6: Ease of Installation**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/24) – The app should be easy to install and set up within 5 minutes.  

---

### 7. Sorting & Filtering Books  
**Purpose:** Allow the user to organize their book lists effectively.  
**User:** Any user of the app  
**Description:**  
- The user can sort books by title, author, genre, or status.  
- Filters let them quickly view books based on specific categories.  

#### Functional Requirement:  
- [**FR14: Sorting & Filtering Options**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/14) – The user can organize book lists by author, genre, or status.  

#### Non-Functional Requirement:  
- [**NFR7: Offline Mode**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/25) – Users should be able to add/edit books without an internet connection, syncing once online.  

---

### 8. Take Notes & Highlight Books  
**Purpose:** Let the user write personal notes or highlight passages in their books.  
**User:** Any user of the app  
**Description:**  
- The user can attach notes to books.  
- They can highlight specific topics for future reference.  

#### Functional Requirement:  
- [**FR15: Notes & Highlights**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/15) – The user can write notes and highlight topics in books.  

#### Non-Functional Requirement:  
- [**NFR8: Scalability**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/26) – The app should scale to handle growing data and user base without performance degradation.  

---

### 9. Set a Reading Challenge  
**Purpose:** Encourage the user to set and track a yearly reading goal.  
**User:** Any user of the app  
**Description:**  
- The user sets a goal for how many books they want to read in a year.  
- The app tracks their progress and notifies them of milestones.  

#### Functional Requirement:  
- [**FR16: Reading Challenge**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/16) – The user can set a yearly reading challenge goal.  

#### Non-Functional Requirement:  
- [**NFR9: Cross-Device Syncing & Compatibility**](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate/issues/27) – The app should support syncing across multiple devices.  
