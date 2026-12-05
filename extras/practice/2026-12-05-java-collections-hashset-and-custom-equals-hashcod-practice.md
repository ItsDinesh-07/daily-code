# Practice Exercises: Java Collections: HashSet and Custom Equals/HashCode

Practice implementing and troubleshooting the `equals()` and `hashCode()` contract to ensure reliable duplicate detection and retrieval in `HashSet`.

---

### Exercise 1: Resolve Duplicate Entries in a Set

**Task:**  
The `Student` class overrides `equals()` to treat students with the same `id` as identical, but adding two distinct instances with the same `id` results in duplicate entries in a `HashSet`. Implement the missing method to ensure the set properly eliminates duplicates.

**Starter Code:**
```java
import java.util.HashSet;
import java.util.Set;

public class Student {
    private final int id;
    private final String name;

    public Student(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Student)) return false;
        Student student = (Student) o;
        return this.id == student.id;
    }

    // TODO: Implement the missing method required by HashSet

    public static void main(String[] args) {
        Set<Student> students = new HashSet<>();
        students.add(new Student(101, "Alice"));
        students.add(new Student(101, "Alice"));

        System.out.println("Set size: " + students.size());
    }
}
```

**Expected Output & Solution Snippet:**
```java
// Expected Output:
// Set size: 1

// Solution Snippet:
@Override
public int hashCode() {
    return Integer.hashCode(id);
}
```

---

### Exercise 2: Prevent the "Disappearing Key" Bug

**Task:**  
The `Book` class uses mutable fields in both `equals()` and `hashCode()`. In the scenario below, modifying a book's `title` after it has been stored in a `HashSet` causes `contains()` to fail. Refactor `equals()` and `hashCode()` so that identity is tied strictly to an immutable business key (`isbn`), ensuring lookup consistency even if mutable fields change.

**Starter Code:**
```java
import java.util.Objects;

public class Book {
    private final String isbn; // Unique, immutable business key
    private String title;

    public Book(String isbn, String title) {
        this.isbn = isbn;
        this.title = title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Book)) return false;
        Book book = (Book) o;
        return Objects.equals(isbn, book.isbn) && Objects.equals(title, book.title);
    }

    @Override
    public int hashCode() {
        return Objects.hash(isbn, title);
    }
}
```

**Solution Snippet:**
```java
// Rely strictly on the immutable business key (isbn)
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof Book)) return false;
    Book book = (Book) o;
    return Objects.equals(isbn, book.isbn);
}

@Override
public int hashCode() {
    return Objects.hash(isbn);
}

// Verification assertion:
// Set<Book> library = new HashSet<>();
// Book book = new Book("978-0134685991", "Effective Java");
// library.add(book);
// book.setTitle("Effective Java (3rd Edition)");
// assert library.contains(book) == true;
```

---

### Exercise 3: Correct Equality with Primitive, Reference, and Array Types

**Task:**  
Implement robust `equals()` and `hashCode()` methods for a `UserProfile` class containing a primitive `long`, a nullable `String`, and a `byte[]` payload. Ensure standard contracts are respected (null-safety, array contents comparison rather than reference equality).

**Starter Code:**
```java
public class UserProfile {
    private final long userId;
    private final String email;
    private final byte[] signature;

    public UserProfile(long userId, String email, byte[] signature) {
        this.userId = userId;
        this.email = email;
        this.signature = signature;
    }

    // TODO: Implement equals(Object o)
    // TODO: Implement hashCode()
}
```

**Solution Snippet:**
```java
import java.util.Arrays;
import java.util.Objects;

@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof UserProfile)) return false;
    UserProfile that = (UserProfile) o;
    return this.userId == that.userId &&
           Objects.equals(this.email, that.email) &&
           Arrays.equals(this.signature, that.signature);
}

@Override
public int hashCode() {
    int result = Objects.hash(userId, email);
    result = 31 * result + Arrays.hashCode(signature);
    return result;
}
```

---

## Self-Check Checklist

- [ ] **Contract Consistency:** Does every pair of objects where `a.equals(b) == true` also yield `a.hashCode() == b.hashCode()`?
- [ ] **Symmetric Field Matching:** Are all non-transient, relevant fields used in `equals()` also accounted for in `hashCode()`?
- [ ] **Array Handling:** Did you use `Arrays.equals()` and `Arrays.hashCode()` instead of standard reference equality for array fields?
- [ ] **Immutability:** Are fields used in bucket calculations (`hashCode`) immutable or protected from modification while residing in a `HashSet`?
