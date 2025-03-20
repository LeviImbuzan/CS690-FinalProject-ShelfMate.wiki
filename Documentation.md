# Deployment Documentation 

This guide covers the steps to deploy **ShelfMate** locally, including installation via **GitHub Web UI** and **Git CLI**.

---

## **1. Prerequisites**  

Before setting up ShelfMate, ensure you have the following installed:  

### **1.1 System Requirements**  
- **OS:** Windows, macOS, or Linux  
- **.NET SDK:** Version 8.0 or later ([[Download Here](https://dotnet.microsoft.com/en-us/download)](https://dotnet.microsoft.com/en-us/download))  
- **Git:** Installed and configured ([[Download Here](https://git-scm.com/downloads)](https://git-scm.com/downloads))  
- **Text Editor/IDE:** Visual Studio Code, Visual Studio, or JetBrains Rider (optional)  

### **1.2 Verifying Installations**  
Open a terminal and run the following commands to verify your installations:  

```sh
dotnet --version  # Should return .NET SDK version
git --version     # Should return Git version
```

---

## **2. Downloading ShelfMate from GitHub**  

You can download the project either via the **GitHub Web UI** or **Git CLI**.

### **2.1 Method 1: Downloading via GitHub Web UI**  
1. Go to the **ShelfMate GitHub Repository**:  
   - Visit: `[https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate](https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate)`   
2. Click the **"Code"** button.
3. Select **"Download ZIP"**.
4. Extract the downloaded ZIP file to your preferred location.
5. Open a terminal and navigate to the extracted folder using:  

   ```sh
   cd /path/to/extracted-folder
   ```

### **2.2 Method 2: Cloning via Git CLI**  
1. Open a terminal and navigate to the desired installation directory.  
2. Clone the repository:  

   ```sh
   git clone https://github.com/YOUR-USERNAME/ShelfMate.git
   cd ShelfMate
   ```

---

## **3. Building and Running ShelfMate**  

### **3.1 Restore Dependencies**  
Run the following command inside the project directory:  

```sh
dotnet restore
```

### **3.2 Build the Project**  
Compile the project using:  

```sh
dotnet build
```

### **3.3 Run the Application**  
Start ShelfMate locally with:  

```sh
dotnet run
```

The application should now launch, displaying the **ShelfMate Console UI**.

---

## **4. Using ShelfMate**  

Once running, follow the interactive console prompts to:  
- **Add books**  
- **View books by status**  
- **Update book status**  
- **Save and update page numbers**  

---

## **5. Updating ShelfMate**  

### **5.1 If Downloaded via ZIP**  
To get the latest version:  
- Repeat **Step 2.1** (Download ZIP again).  
- Replace the old files with the new ones.  

### **5.2 If Cloned via Git**  
To pull the latest changes from GitHub:  

```sh
git pull origin main
```

If you have local changes, commit them before pulling:  

```sh
git add .
git commit -m "Your commit message"
git pull origin main
```

---

## **6. Troubleshooting**  

### **Issue: .NET Not Recognized**  
If `dotnet` is not recognized, ensure the .NET SDK is installed and added to the system path.

### **Issue: Git Clone Fails**  
Check your internet connection and verify that you have access to the repository.

### **Issue: Compilation Errors**  
Ensure all required dependencies are installed by running:  

```sh
dotnet restore
```
---
