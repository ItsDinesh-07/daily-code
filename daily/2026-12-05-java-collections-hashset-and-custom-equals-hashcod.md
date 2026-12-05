# Java HashSet with Custom equals() and hashCode()

A `HashSet` relies on `hashCode()` to distribute elements into buckets and `equals()` to check for element equality within those buckets. When storing custom objects, you must override both methods consistently; otherwise, the set will fail to detect duplicates or retrieve items correctly.

```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

public class HashSetExample {
    // Custom class representing a book, using ISBN as its unique identity
    static class Book {
        private final String isbn;
        private final String title;

        public Book(String isbn, String title) {
            this.isbn = isbn;
            this.title = title;
        }

        // Custom equals based on ISBN
        @Override
        public boolean equals(Object o) {
            if (this == o) return true;
            if (o == null || getClass() != o.getClass()) return false;
            Book book = (Book) o;
            return Objects.equals(isbn, book.isbn);
        }

        // Consistent hashCode matching equals: if a.equals(b), then a.hashCode() == b.hashCode()
        @Override
        public int hashCode() {
            return Objects.hash(isbn);
        }

        @Override
        public String toString() {
            return title + " (ISBN: " + isbn + ")";
        }
    }

    public static void main(String[] args) {
        Set<Book> library = new HashSet<>();

        Book b1 = new Book("978-0134685991", "Effective Java - 3rd Ed");
        Book b2 = new Book("978-0134685991", "Effective Java"); // Duplicate ISBN
        Book b3 = new Book("978-0596009205", "Head First Design Patterns");

        library.add(b1);
        library.add(b2); // Ignored: same ISBN triggers duplicate detection
        library.add(b3);

        // Prints size: 2 because b1 and b2 are considered identical
        System.out.println("Library size: " + library.size());
        for (Book book : library) {
            System.out.println(" - " + book);
        }
    }
}
```

## Key takeaways

* **The Hash Contract**: If two objects are equal according to `equals(Object)`, they must return the same integer value from `hashCode()`.
* **Broken Uniqueness**: Overriding `equals` without `hashCode` causes identical objects to land in different buckets, leading to duplicate entries in a `HashSet`.
* **Performance Impact**: Overriding `hashCode` without `equals` causes collisions where objects share a bucket but cannot be matched, degrading lookup performance from $O(1)$ to $O(n)$.
* **Field Consistency**: Ensure that every field used in `equals()` is also included in `hashCode()`, preferably using immutable fields to prevent lookup failures after mutation.
