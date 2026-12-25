**Level:** Medium · **Main idea:** HashMap + doubly linked list

## **1. Requirements**

- Fixed capacity.
- `get` and `put` in O(1).
- When full, remove the **least recently used** item.

## **2. Why Two Structures?**

|Need|Structure|
|---|---|
|Find a key fast|HashMap|
|Move an item to front and remove the last fast|Doubly linked list|

```mermaid
flowchart LR
    H["head"] <--> A["newest"] <--> B["..."] <--> C["oldest"] <--> T["tail"]
    M["HashMap<br/>key → node"] -.-> A
    M -.-> C
```

## **3. Implementation**

```java
import java.util.*;

class LruCache<K, V> {
    private static class Node<K, V> {
        K key; V value; Node<K, V> prev, next;
        Node(K key, V value) { this.key = key; this.value = value; }
    }

    private final int capacity;
    private final Map<K, Node<K, V>> map = new HashMap<>();
    private final Node<K, V> head = new Node<>(null, null); // fake ends: no null checks
    private final Node<K, V> tail = new Node<>(null, null);

    LruCache(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException("Capacity must be positive");
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    // get also changes the order, so it needs the lock too
    synchronized Optional<V> get(K key) {
        Node<K, V> node = map.get(key);
        if (node == null) return Optional.empty();
        unlink(node);
        addFirst(node);
        return Optional.of(node.value);
    }

    synchronized void put(K key, V value) {
        Node<K, V> node = map.get(key);
        if (node != null) {
            node.value = value;
            unlink(node);
            addFirst(node);
            return;
        }
        if (map.size() == capacity) {
            Node<K, V> oldest = tail.prev;
            unlink(oldest);
            map.remove(oldest.key); // this is why the node keeps its key
        }
        Node<K, V> fresh = new Node<>(key, value);
        addFirst(fresh);
        map.put(key, fresh);
    }

    private void unlink(Node<K, V> n) { n.prev.next = n.next; n.next.prev = n.prev; }
    private void addFirst(Node<K, V> n) {
        n.next = head.next; n.prev = head;
        head.next.prev = n; head.next = n;
    }
}

public class Main {
    public static void main(String[] args) {
        LruCache<String, Integer> cache = new LruCache<>(2);
        cache.put("a", 1);
        cache.put("b", 2);
        cache.get("a");       // a is now newest
        cache.put("c", 3);    // removes b
        System.out.println("a=" + cache.get("a") + " b=" + cache.get("b") + " c=" + cache.get("c"));
    }
}
```

**Output**

```text
a=Optional[1] b=Optional.empty c=Optional[3]
```

## **4. Short Version With `LinkedHashMap`**

```java
class LruMap<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    LruMap(int capacity) { super(16, 0.75f, true); this.capacity = capacity; } // true = order by use
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> e) { return size() > capacity; }
}
```

Tell the interviewer about this, but be ready to write the full one.

## **5. Follow-up Questions**

- **Support LFU also?** Create an `EvictionPolicy` interface: `onAccess(key)`, `evict()` ([[Strategy Design Pattern]]).
- **Add expiry time (TTL)?** Save the expiry in the node. Check it in `get()`. Clean the rest in the background.
- **One lock is slow?** Split the cache into parts, each with its own lock. In projects, use a library such as Caffeine.
