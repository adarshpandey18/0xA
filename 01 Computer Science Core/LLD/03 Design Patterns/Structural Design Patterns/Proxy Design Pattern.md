**Definition:** Proxy is a structural pattern where a stand-in object **controls access** to the real object.

## **Types**

|Type|Job|
|---|---|
|**Virtual**|Creates the heavy object only when needed (lazy loading)|
|**Protection**|Checks permission first|
|**Caching**|Returns saved results|
|**Remote**|Local object that talks to a service on another machine|

```mermaid
classDiagram
    class ProductService {
        <<interface>>
        +find(String id) String
    }
    ProductService <|.. RealProductService
    ProductService <|.. CachingProxy
    CachingProxy --> ProductService : calls if not cached
```

## **Implementation**

```java
import java.util.*;

interface ProductService { String find(String id); }

class RealProductService implements ProductService {
    public String find(String id) {
        System.out.println("  slow database call for " + id);
        return "Product-" + id;
    }
}

class CachingProxy implements ProductService {
    private final ProductService real;
    private final Map<String, String> cache = new HashMap<>();
    CachingProxy(ProductService real) { this.real = real; }

    public String find(String id) { return cache.computeIfAbsent(id, real::find); }
}

public class Main {
    public static void main(String[] args) {
        ProductService service = new CachingProxy(new RealProductService());
        System.out.println(service.find("7"));
        System.out.println(service.find("7")); // from cache
    }
}
```

**Output**

```text
  slow database call for 7
Product-7
Product-7
```

## **Spring Uses Proxies**

- `@Transactional`, `@Cacheable` and `@Async` work through a proxy around your bean.
- **Common bug:** calling `this.save()` inside the same class skips the proxy, so `@Transactional` on `save()` does not start.

## **Real-World Examples**

- Hibernate lazy loading
- `java.lang.reflect.Proxy`: makes proxies at runtime

**Remember:** Decorator adds features. Proxy decides *if, when and how* the real object is called.
