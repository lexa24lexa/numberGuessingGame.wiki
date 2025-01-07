## 1. Verifying Java Installation
To check if Java is installed, open the Command Prompt (Windows) or Terminal (Mac/Linux), and type the following:

```bash
java -version
```

If Java is installed, you should see output similar to:

```bash
java version "17.0.1" 2021-10-19
Java(TM) SE Runtime Environment (build 17.0.1+12-LTS-39)
```

If you see an error like `'javac' is not recognized...`, it means the Java Development Kit (JDK) is not properly installed.

## 2. Installing the JDK (if needed)
If Java is not installed, follow these steps to install the JDK:
1. Download the latest version of the JDK from one of the following links:
   - [[JDK Downloads (OpenJDK)](https://jdk.java.net/)](https://jdk.java.net)
   - [[JDK Downloads (Oracle)](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)
   
2. Follow the installation instructions provided on the website to install the JDK.

## 3. Configuring the Environment Variable (Windows)
1. Open the Start menu and search for *Edit the system environment variables*.
2. Click *Environment Variables*.
3. In the *System Variables* section, find the `Path` variable and click *Edit*.
4. Click *New* and add the JDK's `bin` folder path. For example:
   
   ```bash
   C:\Program Files\Java\jdk-XX.X.X\bin
   ```

   (Replace `XX.X.X` with the actual version number.)

5. Click *OK* to save the changes.
6. (Optional) If the `JAVA_HOME` variable does not already exist, create a new system variable named `JAVA_HOME` and set its value to the root folder of the JDK, for example:

   ```bash
   C:\Program Files\Java\jdk-XX.X.X
   ```

## 4. Testing the Configuration
1. Close the current terminal or command prompt and open a new one.
2. Verify the installation by typing:

   ```bash
   java -version
   javac -version
   ```

   If Java is correctly installed, you should see output similar to:

   ```bash
   java version "17.0.1" 2021-10-19
   Java(TM) SE Runtime Environment (build 17.0.1+12-LTS-39)
   javac 17.0.1
   ```

   If you still encounter errors, refer to the previous steps to ensure that the JDK and environment variables are correctly configured.

## 5. Compiling Your Java Project
To compile your Java project, navigate to the root of your project and run the following command:

```bash
javac -d out -sourcepath src src/Main.java
```

This will compile your `Main.java` file and place the compiled `.class` files in the `out` directory.

## 6. Running Your Java Project
To run your Java project, use the following command:

```bash
java -cp out src.Main
```

This will run the `Main` class located in the `src` package from the compiled `out` directory.

---

Let me know if you'd like to make any changes!