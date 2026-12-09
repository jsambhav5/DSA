# Java String & Collections Framework Notes

## 1. `String` & `StringBuilder`
Strings in Java are immutable objects (`java.lang.String`), not primitive character arrays (so `s[i]` is not allowed).

### Essential `String` Methods
```java
String s = "  Hello Java  ";
```
* **`length()`**: Character count → `"Java".length()` → `4`
* **`charAt(index)`**: Character at `0`-based index → `"Java".charAt(1)` → `'a'`
* **`substring(start, end)`**: `start` inclusive, `end` exclusive → `"Java".substring(1, 3)` → `"av"`; `"Java".substring(2)` → `"va"`
* **`equals(str)` vs `equalsIgnoreCase(str)`**: Always compare content with `.equals()`, never `==` (which checks memory reference) → `"java".equalsIgnoreCase("JAVA")` → `true`
* **`contains(str)`**: Checks if substring exists → `"Hello Java".contains("Java")` → `true`
* **`indexOf(str)` vs `lastIndexOf(str)`**: First vs. last index (`-1` if missing) → `"banana".indexOf("a")` → `1`; `"banana".lastIndexOf("a")` → `5`
* **`toLowerCase()` / `toUpperCase()`**: Case conversion → `"Java".toUpperCase()` → `"JAVA"`
* **`trim()` vs `strip()`**: Removes outer whitespace (`strip()` handles all Unicode whitespace) → `s.strip()` → `"Hello Java"`
* **`replace(old, new)`**: Replaces all literal matches → `"aabaa".replace("a", "x")` → `"xxbxx"`
* **`split(regex)`**: Splits into `String[]` → `"1,2,3".split(",")` → `["1", "2", "3"]`
* **`toCharArray()`**: Converts to `char[]` → `"Hi".toCharArray()` → `['H', 'i']`
* **`String.valueOf(val)`**: Converts primitive/object to `String` → `String.valueOf(42)` → `"42"`

### `StringBuilder` (Mutable Strings)
Use `StringBuilder` instead of `String` concatenation inside loops (`O(n)` instead of `O(n²)`):
```java
StringBuilder sb = new StringBuilder("Java");
sb.append(" 21");        // "Java 21"
sb.insert(0, "Hi ");    // "Hi Java 21"
sb.deleteCharAt(2);     // "HiJava 21"
sb.reverse();           // "12 avaJiH"
String res = sb.toString();
```

---

## 2. Custom Classes in Collections
Collections can store custom objects. If you store custom objects in a `HashSet` or use them as keys in a `HashMap`, **you must override `equals()` and `hashCode()`** so Java compares field values rather than memory addresses.

```java
import java.util.Objects;

class Person {
    String name;
    int age;

    Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public String toString() {
        return name + " (" + age + ")";
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Person p)) return false;
        return age == p.age && Objects.equals(name, p.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }
}
```

---

## 3. `List` Interface (Ordered, Allows Duplicates)
Provides index-based positional access.

### Implementations
1. **`ArrayList`**: Resizable array. Fast random access (`O(1)`), slower middle insertions/deletions (`O(n)`) due to shifting.
2. **`LinkedList`**: Doubly linked list. Fast insertions/deletions at ends or via iterator (`O(1)`), slower random access (`O(n)`). Implements both `List` and `Deque`.
3. **`Vector`**: Legacy synchronized (thread-safe) resizable array. Slower due to lock overhead; prefer `ArrayList` in single-threaded code.
4. **`Stack`**: Legacy subclass of `Vector` (LIFO). Prefer `ArrayDeque` for stack operations.

### Key `List` Methods & Overloads
```java
List<String> list = new ArrayList<>();
```
* **`add(val)` vs `add(idx, val)`**:
  * `list.add("A")` → appends `"A"` to the end.
  * `list.add(0, "B")` → inserts `"B"` at index `0`, shifting elements right.
* **`get(idx)` / `set(idx, val)`**:
  * `list.get(0)` → reads element at index `0`.
  * `list.set(0, "C")` → **overwrites** element at index `0` (does not shift).
* **`remove(idx)` vs `remove(obj)`** *(Critical Overload!)*:
  * For `List<String>`, `remove(0)` deletes by **index**, while `remove("A")` deletes the **first matching value**:
    ```java
    List<String> names = new ArrayList<>(List.of("Ali", "Bob", "Ali"));
    names.remove(0);     // Removes index 0 ("Ali") -> ["Bob", "Ali"]
    names.remove("Ali"); // Removes first "Ali" -> ["Bob"]
    ```
  * **Watch out with `List<Integer>`**: Passing a raw `int` calls `remove(int index)`, NOT `remove(Integer value)`:
    ```java
    List<Integer> nums = new ArrayList<>(List.of(10, 20, 30));
    nums.remove(1);                   // Removes index 1 (value 20) -> [10, 30]
    nums.remove(Integer.valueOf(30)); // Removes value 30 -> [10]
    ```
* **`contains(val)` / `indexOf(val)`**: `contains` returns `boolean`; `indexOf` returns first index (`-1` if absent).
* **`size()` / `isEmpty()` / `clear()`**: Count, empty check, or remove all elements.

---

## 4. `Set` Interface (Unique Elements Only)
Does not allow duplicates (`add()` returns `false` if element already exists).

### Implementations
1. **`HashSet`**: Hash table; **unordered**, `O(1)` average time for `add`, `remove`, `contains`. Allows one `null`.
2. **`LinkedHashSet`**: Hash table + doubly linked list; preserves **insertion order** with `O(1)` operations.
3. **`TreeSet`**: Red-Black tree; stores elements in **sorted order** (`O(log n)` operations). Does **not** allow `null`.

### Key `Set` Methods
```java
Set<Integer> set = new HashSet<>();
set.add(10);        // true (added)
set.add(10);        // false (duplicate ignored)
set.contains(10);   // true
set.remove(10);     // removes by value (no index access in Set)
```
* **Set Math** (modifies `set1`):
  * `set1.addAll(set2)` → **Union**
  * `set1.retainAll(set2)` → **Intersection**
  * `set1.removeAll(set2)` → **Difference** (`set1 - set2`)

---

## 5. `Queue` & `Deque` Interfaces
* **`Queue`**: First-In, First-Out (FIFO).
* **`Deque`** (*Double-Ended Queue*): Insert/remove from both front and back in `O(1)` time.

### Implementations
1. **`ArrayDeque`**: Resizable circular array implementing `Deque` and `Queue`. **Best choice** for both FIFO queues and LIFO stacks (faster than `LinkedList` and legacy `Stack`). Does not allow `null`.
2. **`LinkedList`**: Doubly linked nodes implementing `List`, `Deque`, and `Queue` (allows `null`, slightly higher memory overhead).
3. **`PriorityQueue`**: Resizable binary heap array (`Object[]`) implementing `Queue` only (not `Deque`).

### Key `Queue` & `Deque` Methods
*(Prefer `offer`/`poll`/`peek` over `add`/`remove`/`element` because they return `false`/`null` when empty instead of throwing exceptions).*
```java
// 1. FIFO Queue using ArrayDeque
Queue<String> queue = new ArrayDeque<>();
queue.offer("First");
queue.offer("Second");
queue.peek();  // "First" (views front)
queue.poll();  // "First" (removes & returns front)

// 2. LIFO Stack using ArrayDeque
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1);
stack.push(2);
stack.peek();  // 2 (views top)
stack.pop();   // 2 (removes & returns top)
```

### Deep Dive: `PriorityQueue` (Architecture & Behavior)
* **What it implements:** `Queue<E>` (inherits from `AbstractQueue<E>`). It does **not** implement `Deque` or `List`, so there is no `get(index)`, `offerFirst()`, or `pollLast()`.
* **Internal Data Structure:** Backed by a **resizable `Object[]` array** structured as a **Binary Heap** (Min-Heap by default). Every parent node is smaller than or equal to its children (`parent <= children`).
* **Key Rules & Quirks:**
  * **No `null` elements:** Throws `NullPointerException` if you try to insert `null`.
  * **Elements must be comparable:** Objects must either implement `Comparable` or you must pass a `Comparator` to the constructor (otherwise it throws `ClassCastException` at runtime).
  * **Iteration order is NOT sorted:** Printing a `PriorityQueue` or looping over it with a `for-each` loop prints the internal heap array order, **not** sorted order. Elements only come out in sorted priority order when you repeatedly call `poll()`.
  * **Not thread-safe:** For multi-threaded environments, Java provides `PriorityBlockingQueue`.

```java
// 1. Default Min-Heap (smallest element at head)
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
minHeap.offer(30);
minHeap.offer(10);
minHeap.offer(20);
System.out.println(minHeap.peek()); // 10 (O(1))
System.out.println(minHeap.poll()); // 10 (O(log n)) -> next poll() returns 20

// 2. Max-Heap (largest element at head)
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
maxHeap.offer(30);
maxHeap.offer(10);
maxHeap.offer(20);
System.out.println(maxHeap.poll()); // 30

// 3. Custom Objects (e.g., youngest Person has highest priority)
PriorityQueue<Person> pq = new PriorityQueue<>(Comparator.comparingInt(p -> p.age));
pq.offer(new Person("John", 30));
pq.offer(new Person("Alice", 25));
System.out.println(pq.poll()); // Alice (25)
```

### Comparison: `ArrayDeque` vs. `LinkedList` vs. `PriorityQueue`

| Feature | `ArrayDeque` | `LinkedList` | `PriorityQueue` |
| :--- | :--- | :--- | :--- |
| **Interfaces Implemented** | `Deque`, `Queue` | `List`, `Deque`, `Queue` | `Queue` only |
| **Internal Structure** | Circular resizable array | Doubly linked nodes | Binary heap array (`Object[]`) |
| **Ordering** | Insertion order (FIFO / LIFO) | Insertion order (FIFO / LIFO) | Priority order (Min/Max heap) |
| **Allows `null`?** | No | Yes | No |
| **Best Use Case** | General Stack & FIFO Queue | Frequent mid-list iterator edits | Scheduling, Dijkstra's, Top-K |

---

## 6. `Map` Interface (Key-Value Pairs)
Stores unique keys mapped to values (duplicate values are allowed). `Map` does not extend `Collection`.

### Implementations
1. **`HashMap`**: Hash table; **unordered**, `O(1)` average time. Allows one `null` key and multiple `null` values.
2. **`LinkedHashMap`**: Preserves **insertion order** (or access order for LRU caches) with `O(1)` performance.
3. **`TreeMap`**: Red-Black tree; stores entries **sorted by keys** (`O(log n)`). Does **not** allow `null` keys.

### Key `Map` Methods
```java
Map<String, Integer> map = new HashMap<>();
```
* **`put(key, val)` vs `putIfAbsent(key, val)`**:
  * `map.put("Apple", 10)` → inserts or **overwrites** existing value.
  * `map.putIfAbsent("Apple", 20)` → inserts `20` **only if** `"Apple"` is absent (or `null`).
* **`get(key)` vs `getOrDefault(key, defaultVal)`**:
  * `map.get("Pear")` → returns `null` if key is missing.
  * `map.getOrDefault("Pear", 0)` → returns `0` if missing (ideal for frequency maps: `map.put(k, map.getOrDefault(k, 0) + 1)`).
* **`computeIfAbsent(key, mappingFunc)`**: Great for grouping / adjacency lists:
  ```java
  Map<String, List<String>> graph = new HashMap<>();
  graph.computeIfAbsent("A", k -> new ArrayList<>()).add("B");
  ```
* **`containsKey(key)` / `containsValue(val)`**: Checks existence (`O(1)` for key, `O(n)` for value in `HashMap`).
* **`remove(key)` vs `remove(key, val)`**:
  * `map.remove("Apple")` → removes key and returns its value.
  * `map.remove("Apple", 10)` → removes entry **only if** `"Apple"` maps to `10`.
* **Iterating a Map**:
  ```java
  for (Map.Entry<String, Integer> entry : map.entrySet()) {
      System.out.println(entry.getKey() + " -> " + entry.getValue());
  }
  // Or using keySet() / values()
  ```

---

## 7. Iteration & Safe Removal
* **`Iterator`**: Forward traversal for any `Collection`.
* **`ListIterator`**: Bidirectional traversal (`hasNext()`, `next()`, `hasPrevious()`, `previous()`) for `List` only.
* **Safe Removal**: Never call `list.remove()` inside a `for-each` loop (throws `ConcurrentModificationException`). Use `Iterator.remove()` or `removeIf()`:
  ```java
  Iterator<String> it = list.iterator();
  while (it.hasNext()) {
      if (it.next().equals("Two")) {
          it.remove(); // Safe
      }
  }
  // Java 8+ one-liner:
  list.removeIf(s -> s.equals("Two"));
  ```

---

## 8. Sorting: `Comparable` vs. `Comparator`
1. **`Comparable`** (`compareTo`): Implemented **inside** the class to define its default/natural ordering (`class Person implements Comparable<Person>`).
2. **`Comparator`** (`compare`): External custom sorting logic. Use `Integer.compare(a, b)` rather than `a - b` to prevent integer overflow.

```java
// Sort by age ascending, then by name alphabetically (Java 8+)
people.sort(Comparator.comparingInt((Person p) -> p.age)
                      .thenComparing(p -> p.name));

// Sort descending by age
people.sort((p1, p2) -> Integer.compare(p2.age, p1.age));
```

---

## 9. Essential `Collections`, `Arrays` & Factory Utilities
```java
// Sorting & Searching
Arrays.sort(arr);                                       // Sort primitive/object array
Collections.sort(list);                                 // Sort List ascending
Collections.sort(list, Collections.reverseOrder());     // Sort List descending
int idx = Collections.binarySearch(sortedList, target); // >= 0 if found, < 0 if missing

// Common Algorithms
int max = Collections.max(list);                        // Maximum element
int min = Collections.min(list);                        // Minimum element
Collections.reverse(list);                              // Reverses List in-place
int freq = Collections.frequency(list, target);         // Count occurrences of target

// List Creation & Conversion
List<String> fixed = Arrays.asList("A", "B");           // Fixed-size (set allowed; add/remove throw)
List<String> immutList = List.of("A", "B");             // Immutable (no modifications, no nulls)
Set<Integer> immutSet = Set.of(1, 2, 3);                // Immutable Set
Map<String, Integer> immutMap = Map.of("A", 1, "B", 2); // Immutable Map
```

---

## 10. Quick Time Complexity Cheat Sheet

| Data Structure | Access / Get | Search / Contains | Insert / Delete | Ordering |
| :--- | :--- | :--- | :--- | :--- |
| **`ArrayList`** | `O(1)` | `O(n)` | `O(n)` (`O(1)` at end) | Insertion order |
| **`LinkedList`** | `O(n)` | `O(n)` | `O(1)` (at ends/iterator) | Insertion order |
| **`ArrayDeque`** | `O(1)` (ends) | `O(n)` | `O(1)` (amortized at ends) | Insertion / FIFO / LIFO |
| **`HashSet` / `HashMap`** | `O(1)` | `O(1)` | `O(1)` | Unordered |
| **`LinkedHashSet` / `Map`** | `O(1)` | `O(1)` | `O(1)` | Insertion (or access) order |
| **`TreeSet` / `TreeMap`** | `O(log n)` | `O(log n)` | `O(log n)` | Sorted order |
| **`PriorityQueue`** | `O(1)` (`peek`) | `O(n)` | `O(log n)` | Heap priority (Min/Max) |
