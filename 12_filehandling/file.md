# Java File Handling & I/O Streams

[Basics](#basics) | [File Class](#file-class) | [Character Streams (Text)](#character-streams-text-format) | [Byte Streams (Binary)](#byte-streams-binary-format) | [Serialization & Deserialization](#serialization-and-deserialization) | [Modern NIO & Best Practices](#modern-java-nio--try-with-resources) | [Interview Questions](#interview-questions) | [Quick Revision](#quick-revision)

---

## Basics

### What is an I/O Stream?

- **I/O** stands for **Input / Output**.
- A **Stream** is a continuous flow of data used to transfer data from a source to a destination (files, keyboard, console, memory, network sockets).
  - **Input Stream:** Reads data from a source into the Java program.
  - **Output Stream:** Writes data from the Java program to a destination.
- Java provides core I/O classes in the **`java.io`** package (and modern file APIs in **`java.nio.file`**).

```text
Source (File / Keyboard / Network) ──► Input Stream ──► Java Program ──► Output Stream ──► Destination (File / Console / Network)
```

### Text (Character) Streams vs Binary (Byte) Streams

| Feature | Character Streams (`Reader` / `Writer`) | Byte Streams (`InputStream` / `OutputStream`) |
| --- | --- | --- |
| Unit of Data | 16-bit Unicode characters | 8-bit raw bytes |
| Used For | Text files (`.txt`, `.csv`, `.json`, `.java`) | Binary files (images, audio, video, `.pdf`, `.exe`) |
| Base Abstract Classes | `Reader`, `Writer` | `InputStream`, `OutputStream` |

---

## `File` Class

The `java.io.File` class represents a **file or directory path** on the system.

> **Important:** `File` is used for **path and metadata operations** (creating, deleting, checking existence, listing files/drives), **not** for reading or writing file contents.

### Common `File` Methods

| Method | Return Type | Purpose |
| --- | --- | --- |
| `exists()` | `boolean` | Checks whether file or folder exists at the path |
| `mkdir()` | `boolean` | Creates a single folder (parent folder must already exist) |
| `mkdirs()` | `boolean` | Creates folder along with any missing parent folders |
| `createNewFile()` | `boolean` | Creates a new empty file if it does not exist |
| `isFile()` / `isDirectory()` | `boolean` | Checks if path is a file or a directory |
| `length()` | `long` | Returns file size in **bytes** |
| `delete()` | `boolean` | Deletes a file or empty directory |
| `list()` / `listFiles()` | `String[]` / `File[]` | Lists file/folder names or `File` objects inside a directory |
| `File.listRoots()` | `File[]` (static) | Returns available system drives / root partitions |
| `getTotalSpace()` / `getFreeSpace()` | `long` | Returns total or free partition space in **bytes** (`1 GB = 1024³ = 1,073,741,824 bytes`) |

### 1. Get List of System Drives & Storage Space

```java
import java.io.*;

public class DriveListApplication {
    public static void main(String[] args) {
        File[] drives = File.listRoots();
        for (File drive : drives) {
            long totalBytes = drive.getTotalSpace();
            long freeBytes = drive.getFreeSpace();
            System.out.println(drive + "\tTotal: " + (totalBytes / 1073741824)
                    + " GB\tFree: " + (freeBytes / 1073741824) + " GB");
        }
    }
}
```

### 2. Create a Folder (`mkdir` / `mkdirs`)

```java
import java.io.*;

public class CreateFolderApplication {
    public static void main(String[] args) {
        File f = new File("D:\\aug2025\\demofile123");
        if (f.exists()) {
            System.out.println("Folder already exists");
        } else {
            boolean created = f.mkdirs(); // mkdirs() creates parent folders too if missing
            if (created) {
                System.out.println("Folder created successfully");
            } else {
                System.out.println("Could not create folder");
            }
        }
    }
}
```

### 3. Create a File (`createNewFile`)

```java
import java.io.*;

public class CreateFileApplication {
    public static void main(String[] args) throws IOException {
        File f = new File("D:\\aug2025\\demofile\\resume.txt");
        if (f.exists()) {
            System.out.println("File is already present");
        } else {
            boolean created = f.createNewFile();
            if (created) {
                System.out.println("File created");
            } else {
                System.out.println("File not created");
            }
        }
    }
}
```

---

## Character Streams (Text Format)

Used when working with **text data** (`.txt`, `.csv`, `.log`, `.doc` text, source files). Class names end with **`Writer`** or **`Reader`**.

### Hierarchy of `Writer` and `Reader`

```text
java.io.Writer (abstract)                  java.io.Reader (abstract)
├── OutputStreamWriter                     ├── InputStreamReader
│   └── FileWriter                         │   └── FileReader
├── BufferedWriter                         ├── BufferedReader
├── PrintWriter                            └── StringReader / CharArrayReader
└── StringWriter / CharArrayWriter
```

---

### `Writer` Class Methods

| Method | Description |
| --- | --- |
| `void write(int c)` | Writes a single character |
| `void write(char[] cbuf)` | Writes an entire character array |
| `void write(char[] cbuf, int offset, int len)` | Writes `len` characters starting from index `offset` |
| `void write(String str)` | Writes a `String` |
| `void write(String str, int offset, int len)` | Writes `len` characters of `str` starting at `offset` |
| `Writer append(CharSequence csq)` | Appends a `CharSequence` (`String`, `StringBuilder`) |
| `Writer append(CharSequence csq, int start, int end)` | Appends slice `[start, end)` of `csq` |
| `Writer append(char c)` | Appends a single character |
| `void flush()` | Flushes buffered characters immediately to the destination |
| `void close()` | Flushes and closes the stream |

---

### `FileWriter` Class

`FileWriter` writes character/text data directly to a file. It supports two modes:

- **Write Mode (`append = false`, default):** Creates the file if missing; if it already exists, **deletes/overwrites** previous content and writes new data.
- **Append Mode (`append = true`):** Creates the file if missing; if it already exists, **keeps previous data** and appends new data at the end.

#### `FileWriter` Constructors

- `FileWriter(String path)` — write mode
- `FileWriter(File file)` — write mode
- `FileWriter(String path, boolean append)` — `true` for append mode, `false` for write mode
- `FileWriter(File file, boolean append)` — `true` for append mode, `false` for write mode

#### Example: Writing Text Using `FileWriter`

```java
import java.io.*;
import java.util.Scanner;

public class SaveFileApplication {
    public static void main(String[] args) throws IOException {
        try (FileWriter fw = new FileWriter("D:\\aug2025\\demofile\\first.txt", true);
             Scanner sc = new Scanner(System.in)) {

            System.out.println("Enter data in file:");
            String data = sc.nextLine();
            fw.write(data);
            System.out.println("Data Saved Successfully!");
        }
    }
}
```

---

### `BufferedWriter` Class

`FileWriter` writes everything on the same line unless you manually add `\n`. **`BufferedWriter`** wraps a `Writer`, buffers characters in memory for higher performance, and provides **`newLine()`** to write a platform-independent newline.

**Constructor:** `BufferedWriter(Writer out)`

```java
import java.io.*;
import java.util.Scanner;

public class BufferedWriteApp {
    public static void main(String[] args) throws IOException {
        try (FileWriter fw = new FileWriter("D:\\aug2025\\demofile\\second.txt", true);
             BufferedWriter bw = new BufferedWriter(fw);
             Scanner sc = new Scanner(System.in)) {

            System.out.println("Enter data in file:");
            String data = sc.nextLine();
            bw.write(data);
            bw.newLine();
            System.out.println("Data Saved Successfully!");
        }
    }
}
```

---

### `Reader` Class Methods

| Method | Description |
| --- | --- |
| `int read()` | Reads a single character (`0`–`65535`); returns **`-1`** at end of file (EOF) |
| `int read(char[] cbuf)` | Reads characters into `cbuf`, returns count read, or **`-1`** at EOF |
| `int read(char[] cbuf, int offset, int len)` | Reads up to `len` characters into `cbuf` starting at index `offset` |
| `void close()` | Closes the reader |

---

### `FileReader` Class

Reads character data from a file.

**Constructors:**
- `FileReader(String path)`
- `FileReader(File file)`

#### Example 1: Read Character by Character

```java
import java.io.*;

public class ReadCharApp {
    public static void main(String[] args) throws IOException {
        try (FileReader fr = new FileReader("D:\\aug2025\\demofile\\second.txt")) {
            int data;
            while ((data = fr.read()) != -1) {
                System.out.print((char) data);
            }
        }
    }
}
```

#### Example 2: Read Into a `char[]` Buffer (All or Offset/Length)

```java
import java.io.*;

public class ReadBufferApp {
    public static void main(String[] args) throws IOException {
        File file = new File("D:\\aug2025\\demofile\\second.txt");
        try (FileReader fr = new FileReader(file)) {
            char[] ch = new char[(int) file.length()];
            int count = fr.read(ch); // or fr.read(ch, 0, 10) for up to 10 chars
            for (int i = 0; i < count; i++) {
                System.out.print(ch[i]);
            }
        }
    }
}
```

---

### `BufferedReader` Class

Wraps a `Reader` and reads text efficiently **line by line** using **`String readLine()`**, which returns **`null`** when the end of the file is reached.

**Constructor:** `BufferedReader(Reader in)`

```java
import java.io.*;

public class BufferedReadApp {
    public static void main(String[] args) throws Exception {
        try (BufferedReader br = new BufferedReader(
                new FileReader("D:\\aug2025\\demofile\\second.txt"))) {
            String line;
            while ((line = br.readLine()) != null) {
                System.out.println(line);
            }
        }
    }
}
```

---

## Byte Streams (Binary Format)

Used for **binary files** (images, audio, video, PDFs, serialized objects, raw bytes). Class names end with **`OutputStream`** or **`InputStream`**.

### Hierarchy of `OutputStream` and `InputStream`

```text
java.io.OutputStream (abstract)            java.io.InputStream (abstract)
├── FileOutputStream                       ├── FileInputStream
├── BufferedOutputStream                   ├── BufferedInputStream
├── ObjectOutputStream                     ├── ObjectInputStream
├── DataOutputStream                       ├── DataInputStream
└── ByteArrayOutputStream                  └── ByteArrayInputStream
```

---

### `OutputStream` Methods & `FileOutputStream`

| Method | Description |
| --- | --- |
| `void write(int b)` | Writes a single byte |
| `void write(byte[] b)` | Writes an entire byte array |
| `void write(byte[] b, int off, int len)` | Writes `len` bytes from `b` starting at `off` |
| `void flush()` | Flushes buffered output bytes |
| `void close()` | Closes the stream |

**`FileOutputStream` Constructors:**
- `FileOutputStream(String path)`
- `FileOutputStream(File file)`
- `FileOutputStream(String path, boolean append)`
- `FileOutputStream(File file, boolean append)`

#### Example: Writing Bytes with `FileOutputStream`

```java
import java.io.*;
import java.util.Scanner;

public class StreamApplication {
    public static void main(String[] args) throws IOException {
        try (FileOutputStream fout = new FileOutputStream("D:\\aug2025\\demofile\\sdemo.txt");
             Scanner sc = new Scanner(System.in)) {

            System.out.println("Enter data in file:");
            String data = sc.nextLine();
            byte[] b = data.getBytes();
            fout.write(b);
            System.out.println("Data saved successfully!");
        }
    }
}
```

---

### `InputStream` Methods & `FileInputStream`

| Method | Description |
| --- | --- |
| `int read()` | Reads one byte (`0`–`255`); returns **`-1`** at EOF |
| `int read(byte[] b)` | Reads bytes into `b`, returns count read, or **`-1`** at EOF |
| `int read(byte[] b, int offset, int length)` | Reads up to `length` bytes into `b` starting at index `offset` |
| `byte[] readAllBytes()` *(Java 9+)* | Reads all remaining bytes into a `byte[]` |
| `byte[] readNBytes(int len)` *(Java 9+)* | Reads up to `len` bytes into a `byte[]` |

#### Example: Reading Bytes with `FileInputStream`

```java
import java.io.*;

public class ReadStreamApp {
    public static void main(String[] args) throws IOException {
        try (FileInputStream fin = new FileInputStream("D:\\aug2025\\demofile\\sdemo.txt")) {
            int data;
            while ((data = fin.read()) != -1) {
                System.out.print((char) data);
            }
        }
    }
}
```

#### Example: Copy an Image / Binary File

```java
import java.io.*;

public class CopyImageApp {
    public static void main(String[] args) throws IOException {
        try (FileInputStream fin = new FileInputStream("D:\\JULY-2025\\a.png");
             FileOutputStream fout = new FileOutputStream("D:\\aug2025\\a.png")) {

            byte[] buffer = new byte[4096]; // buffered copy is much faster than 1 byte at a time
            int bytesRead;
            while ((bytesRead = fin.read(buffer)) != -1) {
                fout.write(buffer, 0, bytesRead);
            }
            System.out.println("Image copied successfully!");
        }
    }
}
```

---

## Serialization and Deserialization

### What is Serialization?

**Serialization** is the process of converting a Java object's state into a **byte stream** so it can be saved to a file, stored in a database/cache, or sent over a network.

**Deserialization** is the reverse process: reconstructing the Java object back from that byte stream.

### Requirements for Serialization

1. The class must implement **`java.io.Serializable`** — a **marker interface** (contains zero methods) that signals to the JVM that the class's objects may be serialized. (Otherwise `NotSerializableException` is thrown.)
2. Recommended: declare `private static final long serialVersionUID = 1L;` so class version mismatches don't cause `InvalidClassException`.
3. Use **`ObjectOutputStream`** (`writeObject(obj)`) for serialization and **`ObjectInputStream`** (`readObject()`) for deserialization.

### Complete Serialization & Deserialization Example

```java
import java.io.*;

class Employee implements Serializable {
    private static final long serialVersionUID = 1L;

    private int id;
    private String name;
    private long sal;

    public int getId() { return id; }
    public void setId(int id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public long getSal() { return sal; }
    public void setSal(long sal) { this.sal = sal; }
}

public class SerializeDeserializeApp {
    public static void main(String[] args) throws Exception {
        String path = "D:\\aug2025\\empstr.txt";

        // 1. Serialization
        Employee emp = new Employee();
        emp.setId(1);
        emp.setName("ABC");
        emp.setSal(10000L);

        try (ObjectOutputStream oout = new ObjectOutputStream(new FileOutputStream(path))) {
            oout.writeObject(emp);
            System.out.println("Object serialized!");
        }

        // 2. Deserialization
        try (ObjectInputStream oin = new ObjectInputStream(new FileInputStream(path))) {
            Object obj = oin.readObject();
            if (obj instanceof Employee loaded) {
                System.out.println(loaded.getId() + "\t" + loaded.getName() + "\t" + loaded.getSal());
            }
        }
    }
}
```

### `transient` (and `static`) Fields

- **`transient`** is a modifier that **excludes a field from serialization** (e.g., passwords, OTPs, derived fields).
- When deserialized, a `transient` field gets its default value (`null` for objects, `0` for numbers, `false` for `boolean`).
- **`static` fields** also are **not** serialized because they belong to the class, not an individual object instance.

```java
class UserAccount implements Serializable {
    private static final long serialVersionUID = 1L;

    private int id;
    private transient String password; // skipped during serialization -> null when deserialized
}
```

---

## Modern Java NIO & Try-with-Resources

### Try-with-Resources (Java 7+)

Always open streams inside `try (...)` so Java closes them automatically (all streams implement `AutoCloseable`), preventing file descriptor leaks.

### `java.nio.file` (`Path` & `Files`, Java 11+)

For modern Java projects, `Files` makes simple file operations one-liners:

```java
import java.nio.file.*;
import java.io.IOException;

public class NioFileDemo {
    public static void main(String[] args) throws IOException {
        Path path = Path.of("demo.txt");

        // Write string to file
        Files.writeString(path, "Hello Java NIO!\n");

        // Append string to file
        Files.writeString(path, "Second line\n", StandardOpenOption.APPEND);

        // Read entire file as String
        String content = Files.readString(path);
        System.out.println(content);
    }
}
```

---

## Interview Questions

### Q1. What is the difference between Byte Streams and Character Streams?

Byte streams (`InputStream`, `OutputStream`) read/write 8-bit raw bytes and are used for binary data (images, PDFs, audio). Character streams (`Reader`, `Writer`) handle 16-bit Unicode characters and are used for text files.

### Q2. Why use `BufferedReader` / `BufferedWriter` over `FileReader` / `FileWriter`?

`FileReader` and `FileWriter` interact directly with the disk per character/call. `BufferedReader` and `BufferedWriter` use an internal memory buffer (dramatically reducing disk I/O) and add convenient line methods (`readLine()` and `newLine()`).

### Q3. What is the difference between `mkdir()` and `mkdirs()`?

`mkdir()` creates only a single directory and fails if parent directories do not exist. `mkdirs()` creates the target directory along with any missing parent directories.

### Q4. What does `read()` return at the end of a file vs `readLine()`?

- `InputStream.read()` and `Reader.read()` return **`-1`** at end of file.
- `BufferedReader.readLine()` returns **`null`** at end of file.

### Q5. What is a Marker Interface? Give an example.

A marker interface has no methods or fields and conveys metadata to the JVM/compiler. Example: `java.io.Serializable` marks a class as eligible for serialization.

### Q6. What is the `transient` keyword in Java?

`transient` prevents a field from being saved during serialization. Upon deserialization, `transient` fields revert to their default values (`null`, `0`, `false`).

### Q7. What is `serialVersionUID`?

It is a version identifier used during deserialization to verify that the sender and receiver have compatible versions of the serialized class. If they don't match, `InvalidClassException` is thrown.

---

## Quick Revision

| Class | Category | Primary Purpose |
| --- | --- | --- |
| `File` | Metadata / Path | Manage paths, files, directories, and drives |
| `FileWriter` / `BufferedWriter` | Character Output | Write text (`append=true` to append; `newLine()` for newline) |
| `FileReader` / `BufferedReader` | Character Input | Read text (`read()` → `-1`; `readLine()` → `null`) |
| `FileOutputStream` | Byte Output | Write binary/byte data |
| `FileInputStream` | Byte Input | Read binary/byte data (`readAllBytes()`, `read()`) |
| `ObjectOutputStream` | Serialization | Convert `Serializable` object → byte stream (`writeObject()`) |
| `ObjectInputStream` | Deserialization | Convert byte stream → object (`readObject()`) |
| `Files` & `Path` (`java.nio.file`) | Modern NIO | Concise modern file reading/writing (`Files.readString`, `Files.writeString`) |
