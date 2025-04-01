Welcome to **ShelfMate**, a simple and efficient book-tracking application. This guide will help you understand how to use ShelfMate’s features, from adding books to updating their status and page numbers.

---

## **1. Getting Started**  

### **1.1 Running ShelfMate**  
1. Open a terminal or command prompt.  
2. Navigate to the folder where ShelfMate is installed using:  

   ```sh
   cd /path/to/ShelfMate
   ```

3. Start the application with:  

   ```sh
   dotnet run
   ```

4. The application will launch and display a menu with available actions.

![Home Page](https://github.com/user-attachments/assets/bac1051b-081a-4187-881d-6c71bff5c7de)

---

## **2. Main Features**  

ShelfMate provides several options for managing your book library:

### **2.1 Search for a Book**  
1. Select **"Search for a Book"** from the menu.  
2. Enter the **Book Title** or **Author Name**.  
3. The application will search through your library and display matching results. If no matches are found, you will be informed.  
4. Once a book is found, you can view its details or return to the main menu.

![SearchBook](https://github.com/user-attachments/assets/9bc9760b-5b75-41fb-9952-0ef857522461)

### **2.2 Adding a New Book**  
1. Select **"Add New Book"** from the menu.  
2. Enter the book’s **Title, Author, Genre**.  
3. Choose its **Status** from:  
   - Owned  
   - To Read  
   - Currently Reading  
   - Finished  
4. The book will be saved to your library.

![AddNewBook](https://github.com/user-attachments/assets/8243a0a4-a38e-45e3-bc2e-a30f03d616a3)

---

### **2.3 Viewing Books**  

#### **View All Books**  
- Select **"View All Books"** from the menu to see all books in your library.  
- Books are displayed in a table format with **Title, Author, Genre, Status, and Page Number**.  


#### **View Books by Status**  
- Choose one of the following options:  
  - **View Owned Books**  
  - **View To Read Books**  
  - **View Currently Reading Books**  
  - **View Finished Books**  
- This will filter and display books based on their status.

![ViewBookLibrary](https://github.com/user-attachments/assets/8b1572b0-9289-4a4f-8497-054f4f135639)


---

### **2.4 Updating a Book’s Status**  
1. Select **"Edit Book Status"** from the menu.  
2. Choose a book from the list.  
3. Select a new status from the available options.  
4. The book’s status will be updated.

![BookStatusUpdate](https://github.com/user-attachments/assets/56b6e3a0-5280-4e1e-bfe2-99e76840dd38)

---

### **2.5 Managing Page Numbers**  

#### **Check Current Page Number**  
1. Select **"View or Save Page Number"** from the menu.  
2. Choose a book from the list.  
3. Select **"Check Current Page Number"** to see the last recorded page number.  

#### **Save a New Page Number**  
1. Follow steps **1-2** above.  
2. Select **"Save New Page Number"**.  
3. Enter the new page number.  
4. The page number will be updated in the library.

![PageNumber](https://github.com/user-attachments/assets/1bf023a2-df2a-43f8-ba5e-cc916cc44913)


---

## **3. Exiting ShelfMate**  
- To exit the application, close the terminal window, press **Ctrl + C**, or select the "Exit" command from the main menu.

---

## **4. Troubleshooting**  

### **Issue: No Books Found**  
- Ensure that books have been added.  
- If using a manually created file, verify it follows the format:  
  ```
  Title,Author,Genre,Status,PageNumber
  ```

### **Issue: Cannot Save Page Number**  
- If the book does not have a recorded page number, ShelfMate will insert `"N/A"` initially.  
- Once updated, the number will be stored properly.

---

## **5. Additional Tips**  
- Keep your book library organized by regularly updating statuses.  
- Use the **Currently Reading** status to track progress in active books.  
- Use **"Save New Page Number"** frequently to avoid losing your reading position.

---