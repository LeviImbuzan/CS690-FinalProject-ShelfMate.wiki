## Purpose
This guide is for future developers to replicate the project environment, set up the development process, and maintain/update the **ShelfMate** project efficiently.

---

## Tools & Requirements

### • .NET SDK
Required for building, running, and testing the application.

### • Git
Required for cloning the repository and managing code versions.

### • xUnit
The testing framework used to write and run unit tests for the project.

---

## Setting Up the Project

### Clone the Repository
To clone the project to your local machine, run the following command:
```bash
git clone https://github.com/LeviImbuzan/CS690-FinalProject-ShelfMate.git
```
```bash
cd CS690-FinalProject-ShelfMate/ShelfMateProject/ShelfMate
```
---

## Testing the Project

### • Running Tests Locally
Navigate to the solution directory where the project test files are located and run:
```bash
cd CS690-FinalProject-ShelfMate/ShelfMateProject/ShelfMate.Tests
```
```bash
dotnet test
```
This will execute all unit tests in the project.

---

## Development Practices

### 1. Branching
- **Always create a new branch** for any changes, rather than working directly in the `main` branch.
- Use a naming convention like `feature/<feature-name>` or `bugfix/<issue-id>`.

### 2. Committing & Pushing
- **Commit your changes** to your branch with a descriptive message explaining what has been changed:
  - Example commit message: `Added functionality to add new transportation stops`
- Push your branch to the remote repository:
```bash
git push origin <branch-name>
```

### 3. Creating Pull Requests
After testing your changes locally:
1. Go to GitHub and open a **pull request** from your branch to `main`.
2. Describe the changes made, any issues fixed, or features added in the pull request description.
3. Wait for the **code review** by another developer before proceeding to merge.

### 4. Merging a Pull Request After Review
Your pull request will need to be reviewed by one other person. Once it has been reviewed and feedback has been addressed, follow these steps to merge the request:

1. **Ensure all checks have passed** (e.g., tests, linters, etc.).
2. **Address any review comments**:
   - Push additional changes if needed based on feedback.
3. When ready to merge:
   - Click the **Merge pull request** button in GitHub.
   - Choose the merge method:
     - **Create a merge commit**: Standard merge, keeps the commit history.
     - **Squash and merge**: Combines all commits into one commit, maintaining a cleaner history.
     - **Rebase and merge**: Rewrites the commit history to integrate the changes in a linear fashion.
4. After merging, delete the branch (if it's no longer needed) to keep the repository clean.

---

## Creating a Release

### 1. Build the Application
To build the application, navigate to the project directory:
```bash
cd CS690-FinalProject-ShelfMate/ShelfMateProject/ShelfMate
```
Then use the following command:
```bash
dotnet publish
```

### 2. Create a Zip File
After building the application, navigate to the output folder containing the compiled `.dll` and other necessary files. Zip this folder for distribution.
```bash
cd CS690-FinalProject-ShelfMate/ShelfMateProject/ShelfMate/bin/Release/net8.0
```
```bash
zip -r ShelfMateProject.zip *
```

### 3. Create a GitHub Release
1. On GitHub, go to the **Releases** section of the repository.
2. Click **Create a new release**.
3. Attach the zip file to the release.
4. Tag the release with an appropriate version (e.g., `v4.0.0`).
5. Add release notes that describe new features, changes, or fixes included in the release.

---