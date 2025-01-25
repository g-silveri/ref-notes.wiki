# Summary

Java is a high-level, object-oriented programming language designed to be platform-independent through the use of the Java Virtual Machine (JVM).<br>
It is widely used for building applications across a variety of domains, including web, mobile, and enterprise software.<br>
Java emphasizes reliability, scalability, and maintainability, with features like garbage collection and a strong standard library.

An object-oriented programming (OOP) language is a way of coding that organizes everything into "objects."

Think of objects as digital versions of real-world things—like a car, a person, or a book. Each object has:

- Properties (like a car's color or speed).
- Actions (like a car can drive or stop).

OOP makes it easier to build and organize programs by grouping related stuff together.<br>
Instead of repeating code, you can reuse objects, making programs easier to understand and maintain.

# Environment

### Java Environment Setup on Windows 11 (Using VS Code)

#### [FIRST-TIME & UPDATES]
1. **Install Java Development Kit (JDK):**
   - Download JDK from [[Oracle](https://www.oracle.com/java/technologies/javase-downloads.html)](https://www.oracle.com/java/technologies/javase-downloads.html) or [[OpenJDK](https://openjdk.org/)](https://openjdk.org/).
   - Install and add the `bin` directory to the `PATH` environment variable.
   - Verify installation:
     ```bash
     java -version
     javac -version
     ```

2. **Install [VS Code](https://code.visualstudio.com/):**
   - Download from [VS Code](https://code.visualstudio.com/).
   - Install the **Extension Pack for Java** from the Extensions Marketplace.

3. **Set Up Project:**
   - Open VS Code.
   - Create a folder (e.g., `MyJavaApp`) and open it in VS Code.
   - Add a `src` folder for your source code:
     ```
     MyJavaApp/
     ├── src/
     └── README.md
     ```

---

#### Write and Run Code
1. **Create Your First Java File:**
   - Create `src/Main.java`:
     ```java
     public class Main {
         public static void main(String[] args) {
             System.out.println("Hello, Java!");
         }
     }
     ```

2. **Run the Code:**
   - Open the Command Palette (`Ctrl+Shift+P`) → Select `Java: Compile and Run`.

---

#### Build a Java Application
1. **Basic Structure:**
   - Follow the Maven directory structure:
     ```
     MyJavaApp/
     ├── src/
     │   └── main/
     │       ├── java/
     │       │   └── App.java
     │       └── resources/
     ├── pom.xml
     ```

2. **Use Maven for Dependency Management:**
   - Install Maven via [[Maven Download](https://maven.apache.org/)](https://maven.apache.org/).
   - Create `pom.xml` for Maven configuration:
     ```xml
     <project xmlns="http://maven.apache.org/POM/4.0.0">
         <modelVersion>4.0.0</modelVersion>
         <groupId>com.example</groupId>
         <artifactId>MyJavaApp</artifactId>
         <version>1.0-SNAPSHOT</version>
     </project>
     ```

3. **Run the Application:**
   - Use Maven commands:
     ```bash
     mvn clean package
     java -cp target/MyJavaApp-1.0-SNAPSHOT.jar com.example.App
     ```

You're ready to build and scale applications!








Configure VS Code to Use Debian (WSL)
Set the Default Integrated Terminal to WSL:

Open VS Code settings (Ctrl+,).
Search for terminal.integrated.defaultProfile.windows.
Set it to "Debian (WSL)":
json
Copy
Edit
{
  "terminal.integrated.defaultProfile.windows": "Debian"
}
Use WSL for Debugging:

Open the Command Palette (Ctrl+Shift+P).
Select Remote-WSL: New Window.
Open your project in the WSL environment. This ensures all tasks (run/debug) happen in Debian.
Verify Environment:

In your terminal, type:
bash
Copy
Edit
java -version
Ensure Java is installed in WSL and matches the version needed for your project.
Once configured, VS Code will use Debian for running/debugging.

Java installed on Windows does not automatically propagate to your WSL environment because WSL runs a Linux distribution separately. Here's how to install Java on WSL (e.g., Debian):

---

### Steps to Install Java on WSL (Debian)

1. **Update Package List**:
   Open your WSL terminal and run:
   ```bash
   sudo apt update
   sudo apt upgrade -y
   ```

2. **Install OpenJDK**:
   For the latest Java version:
   ```bash
   sudo apt install default-jdk -y
   ```
   Alternatively, for a specific version (e.g., Java 11 or Java 17):
   ```bash
   sudo apt install openjdk-11-jdk -y  # Java 11
   sudo apt install openjdk-17-jdk -y  # Java 17
   ```

3. **Verify Installation**:
   Check the installed Java version:
   ```bash
   java -version
   ```

4. **Set JAVA_HOME (Optional)**:
   Add `JAVA_HOME` to your `.bashrc` or `.zshrc` file for convenience:
   ```bash
   echo 'export JAVA_HOME=$(dirname $(dirname $(readlink -f $(which java))))' >> ~/.bashrc
   echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bashrc
   source ~/.bashrc
   ```

5. **Check JAVA_HOME**:
   Confirm the environment variable is set:
   ```bash
   echo $JAVA_HOME
   ```

---

### Run Java Projects from WSL
Once Java is installed in WSL, you can use it to compile and run Java applications directly in your WSL terminal.

If you want to run/debug in VS Code, ensure:
- The **Java extension pack** is installed in WSL (use `Remote-WSL` to open VS Code in WSL).
- Your project settings point to the correct WSL Java environment.


Here's how to install Maven on **Windows** and **WSL** using the ZIP file you downloaded:

---

### **Install Maven on Windows**

1. **Extract the ZIP File**:
   - Extract the folder containing `bin`, `boot`, `conf`, etc., to a directory like `C:\Program Files\Apache\Maven`.

2. **Set Environment Variables**:
   - Open **System Properties** → **Advanced** → **Environment Variables**.
   - Add a new **System Variable**:
     - **Variable Name**: `MAVEN_HOME`
     - **Variable Value**: `C:\Program Files\Apache\Maven` (or your installation directory).
   - Edit the `PATH` variable and append:
     ```plaintext
     %MAVEN_HOME%\bin
     ```

3. **Verify Installation**:
   - Open a Command Prompt or PowerShell and run:
     ```bash
     mvn -v
     ```
   - This should display the Maven version.

---

### **Install Maven on WSL**

1. **Extract the ZIP File in Windows**:
   - Extract it to a shared location accessible to WSL (e.g., `C:\Users\<YourUser>\maven`).

2. **Move Files to WSL**:
   - Open your WSL terminal and move the extracted files:
     ```bash
     mv /mnt/c/Users/<YourUser>/maven /usr/local/apache-maven
     ```

3. **Set Environment Variables in WSL**:
   - Add Maven to your WSL `PATH` by editing `~/.bashrc` or `~/.zshrc`:
     ```bash
     echo 'export M2_HOME=/usr/local/apache-maven' >> ~/.bashrc
     echo 'export PATH=$M2_HOME/bin:$PATH' >> ~/.bashrc
     source ~/.bashrc
     ```

4. **Verify Installation in WSL**:
   - Run:
     ```bash
     mvn -v
     ```
   - This should display the Maven version.

---

Now Maven will be accessible on both Windows and WSL environments! Let me know if you need further assistance.











Great! Let's install Maven in your WSL environment and ensure it's set up properly to work in `Debian > home > admin`.

---

### Steps to Install Maven in WSL (Debian)
1. **Move Maven Files to WSL**:
   - Assuming you've already downloaded and extracted Maven on Windows:
     ```bash
     mv /mnt/c/Path/To/Maven /home/admin/apache-maven
     ```
   - Replace `/mnt/c/Path/To/Maven` with the actual path to the extracted Maven folder on your Windows machine.

2. **Set Environment Variables**:
   - Open or create your `.bashrc` or `.zshrc` file:
     ```bash
     nano ~/.bashrc
     ```
   - Add the following lines:
     ```bash
     export M2_HOME=/home/admin/apache-maven
     export PATH=$M2_HOME/bin:$PATH
     ```
   - Save and reload the configuration:
     ```bash
     source ~/.bashrc
     ```

3. **Verify Maven Installation**:
   - Check Maven version:
     ```bash
     mvn -v
     ```

4. **Place Your Projects in `home/admin`**:
   - Create a projects folder if you haven't:
     ```bash
     mkdir ~/projects
     ```
   - Place your Java projects there (e.g., `~/projects/MyJavaApp`).

---

### Notes:
- Ensure Java is installed in WSL since Maven relies on it.
  - You can check with:
    ```bash
    java -version
    ```
  - If not installed, follow earlier steps to install OpenJDK in WSL.

Let me know if you encounter any issues!









Got it! Since you're placing your apps in `Debian > home > admin` on WSL, here's the first thing to do:

---

### Steps to Install Maven in WSL
1. **Copy the Extracted Files to WSL**:
   - In your WSL terminal, copy the extracted Maven files from Windows to a suitable folder in WSL:
     ```bash
     cp -r /mnt/c/Path/To/Extracted/Maven /home/admin/apache-maven
     ```
   - Replace `/mnt/c/Path/To/Extracted/Maven` with the actual path to the extracted Maven directory on Windows.

2. **Choose a Folder in WSL**:
   - Place Maven in `/home/admin/apache-maven` for user-specific use or in `/usr/local/apache-maven` if you want it globally accessible.
   - Example for global use:
     ```bash
     sudo mv /home/admin/apache-maven /usr/local/apache-maven
     ```

3. **Set Environment Variables**:
   - Add the Maven binaries to your `PATH`. Edit your `~/.bashrc` (or `~/.zshrc`):
     ```bash
     nano ~/.bashrc
     ```
   - Add:
     ```bash
     export M2_HOME=/home/admin/apache-maven   # Or /usr/local/apache-maven for global
     export PATH=$M2_HOME/bin:$PATH
     ```
   - Save and apply changes:
     ```bash
     source ~/.bashrc
     ```

4. **Verify Maven**:
   - Run:
     ```bash
     mvn -v
     ```
   - This should display the Maven version and Java details.

---

### Recommended Folder Structure in WSL
If you're keeping your apps in `home/admin`:
- Place Maven: `/home/admin/apache-maven`
- Place projects: `/home/admin/projects`  
  Example:
  ```
  /home/admin/
  ├── apache-maven/
  └── projects/
      ├── MyJavaApp/
      ├── AnotherApp/
  ```

This keeps everything organized under your home directory. Let me know if you need further clarification!






Ah, I see! If you're looking for a structure similar to "Program Files" in WSL for better organization, you can create a dedicated folder under `/usr/local` or another suitable directory for storing software like Maven. Here's what you can do:

---

### Create a "Program Files"-like Folder
1. **Create a General Folder for Tools**:
   - For example:
     ```bash
     sudo mkdir -p /usr/local/programs
     ```

2. **Move Maven into This Folder**:
   - Include a version-specific folder name for clarity:
     ```bash
     sudo mv /home/admin/apache-maven /usr/local/programs/apache-maven-<version>
     ```

3. **Create a Symlink for Convenience**:
   - Point to the versioned folder:
     ```bash
     sudo ln -s /usr/local/programs/apache-maven-<version> /usr/local/programs/apache-maven
     ```

4. **Set Environment Variables**:
   - Update your `~/.bashrc` to reflect the symlink:
     ```bash
     export M2_HOME=/usr/local/programs/apache-maven
     export PATH=$M2_HOME/bin:$PATH
     ```
   - Apply changes:
     ```bash
     source ~/.bashrc
     ```

---

### Resulting Structure
Your `/usr/local/programs` directory will look like this:
```plaintext
/usr/local/programs/
├── apache-maven-<version>/
└── apache-maven -> apache-maven-<version>
```

This approach keeps tools well-organized, like "Program Files," and makes it easy to manage multiple versions of software. Let me know if you need more details!

You should replace `<version>` with the actual version number of Maven. For example, if your Maven version is `3.9.9`, the exact command would be:

```bash
sudo ln -s /usr/local/programs/apache-maven-3.9.9 /usr/local/programs/apache-maven
```

This creates a symlink named `apache-maven` that points to the `apache-maven-3.9.9` folder, allowing you to refer to it without needing to specify the version each time.


Here’s how to set environment variables for both **Bash** (`~/.bashrc`) and **Zsh** (`~/.zshrc`):

---

### For **Bash** (`~/.bashrc`)
1. Open `~/.bashrc`:
   ```bash
   nano ~/.bashrc
   ```

2. Add these lines:
   ```bash
   export M2_HOME=/usr/local/programs/apache-maven
   export PATH=$M2_HOME/bin:$PATH
   ```

3. Apply changes:
   ```bash
   source ~/.bashrc
   ```

---

### For **Zsh** (`~/.zshrc`)
1. Open `~/.zshrc`:
   ```bash
   nano ~/.zshrc
   ```

2. Add these lines:
   ```bash
   export M2_HOME=/usr/local/programs/apache-maven
   export PATH=$M2_HOME/bin:$PATH
   ```

3. Apply changes:
   ```bash
   source ~/.zshrc
   ```

---

### Notes
- The `M2_HOME` path should always match the symlink: `/usr/local/programs/apache-maven`.
- Restart your terminal session or manually reload the shell configuration (`source` command) to apply the changes.

Let me know if this works for you!





Yes, in **Nano**, you can save the file by following these steps:

1. After adding the lines:
   ```bash
   export M2_HOME=/usr/local/programs/apache-maven
   export PATH=$M2_HOME/bin:$PATH
   ```

2. **Press**:  
   `Ctrl+O` (to write/save the file).

3. **Press Enter**:  
   To confirm the filename (it should already be displayed, e.g., `~/.bashrc` or `~/.zshrc`).

4. **Exit**:  
   `Ctrl+X` (to close Nano).

---

Let me know if you'd like more help!







MyJavaApp/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │           └── example/
│       │                   └── App.java
└── pom.xml







<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>MyJavaApp</artifactId>
    <version>1.0-SNAPSHOT</version>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>11</source> <!-- Adjust Java version if necessary -->
                    <target>11</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>






jar tf path/to/your-file.jar
Example:
jar tf target/MyJavaApp-1.0-SNAPSHOT.jar





### Summary of Points Discussed

- **Setting Up Maven on Windows**:
  - Extract the Maven files to a folder (e.g., `C:\Program Files\Apache\Maven`).
  - Set the `MAVEN_HOME` environment variable to `%ProgramFiles%\Apache\Maven`.
  - Add `%MAVEN_HOME%\bin` to the `Path` system variable.
  - Verified Maven installation using `mvn -v`.

- **Setting Up Maven on WSL (Debian)**:
  - Copied the extracted Maven files from Windows to `/home/admin/apache-maven`.
  - Created a "Program Files"-like directory (`/usr/local/programs`) for better organization.
  - Moved Maven into `/usr/local/programs/apache-maven-3.9.9` and created a symlink:
    ```bash
    sudo ln -s /usr/local/programs/apache-maven-3.9.9 /usr/local/programs/apache-maven
    ```
  - Added the following lines to both `~/.bashrc` and `~/.zshrc`:
    ```bash
    export M2_HOME=/usr/local/programs/apache-maven
    export PATH=$M2_HOME/bin:$PATH
    ```
  - Applied changes using `source ~/.bashrc` or `source ~/.zshrc`.

- **Ensuring Correct File Naming for Maven**:
  - Renamed `pom-xml` to `pom.xml` to resolve Maven errors.

- **Correcting Project Structure for Java**:
  - Ensured the project directory structure is:
    ```
    MyJavaApp/
    ├── src/
    │   └── main/
    │       ├── java/
    │       │   └── com/
    │       │           └── example/
    │       │                   └── App.java
    └── pom.xml
    ```
  - Verified the `pom.xml` contains the `<build>` section with a proper `maven-compiler-plugin`.

- **Building and Running Java Applications**:
  - Built the application using:
    ```bash
    mvn clean package
    ```
  - Ran the application using:
    ```bash
    java -cp target/MyJavaApp-1.0-SNAPSHOT.jar com.example.App
    ```

- **Troubleshooting `ClassNotFoundException`**:
  - Ensured `App.java` has the correct package declaration: `package com.example;`.
  - Confirmed `App.java` is located at `src/main/java/com/example/App.java`.
  - Verified the `.jar` file contents using:
    ```bash
    jar tf target/MyJavaApp-1.0-SNAPSHOT.jar
    ```

- **Opening and Inspecting a `.jar` File**:
  - Used `jar tf` to list contents:
    ```bash
    jar tf target/MyJavaApp-1.0-SNAPSHOT.jar
    ```
  - Alternatively, extracted it using:
    ```bash
    unzip target/MyJavaApp-1.0-SNAPSHOT.jar -d jar-contents
    ```

---

Let me know if you'd like further clarification!







Here’s the process for maintaining versioned Maven directories while keeping the `PATH` consistent using a symlink:

---

### 1. **Install the New Version**
- Extract the new Maven version (e.g., `apache-maven-3.9.10`) into the same directory where the current version is stored, such as `/usr/local/programs`.

---

### 2. **Update the Symlink**
- Remove the old symlink:
  ```bash
  sudo rm /usr/local/programs/apache-maven
  ```
- Create a new symlink pointing to the new version:
  ```bash
  sudo ln -s /usr/local/programs/apache-maven-3.9.10 /usr/local/programs/apache-maven
  ```

---

### 3. **Verify the Update**
- Ensure the symlink is updated:
  ```bash
  ls -l /usr/local/programs/apache-maven
  ```
  Output should show:
  ```
  apache-maven -> apache-maven-3.9.10
  ```

---

### 4. **Keep `PATH` Consistent**
- The `PATH` variable remains unchanged:
  ```bash
  export M2_HOME=/usr/local/programs/apache-maven
  export PATH=$M2_HOME/bin:$PATH
  ```

---

### Advantages
- **Clarity**: Versioned folders make it easy to know which version is installed.
- **Convenience**: Only the symlink needs updating, not the `PATH`.
- **Rollback**: Quickly revert to a previous version by adjusting the symlink.