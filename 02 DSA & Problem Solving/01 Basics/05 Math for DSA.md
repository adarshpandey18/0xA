**Definition:** Small math tools that appear often in problems.

|Tool|Idea|Time|
|---|---|---|
|GCD|`gcd(a, b) = gcd(b, a % b)`|$O(\log \min(a,b))$|
|LCM|`a / gcd(a, b) * b`|same|
|Is prime|Try divisors up to $\sqrt n$|$O(\sqrt n)$|
|Sieve|Cross out multiples|$O(n \log \log n)$|
|Fast power|Square and halve|$O(\log n)$|

## Modulo Rules

Big answers are often asked "mod $10^9+7$".

- `(a + b) % m = ((a % m) + (b % m)) % m`
- `(a * b) % m = ((a % m) * (b % m)) % m`, using `long`
- For minus, add `m`: `((a - b) % m + m) % m`
- Division needs the **modular inverse**: `b^(m-2) % m`, when `m` is prime and `b` is not a multiple of `m`.

## Implementation

```java
import java.util.*;

public class Main {
    static final int MOD = 1_000_000_007;

    static long gcd(long a, long b) { return b == 0 ? a : gcd(b, a % b); }
    static long lcm(long a, long b) { return a / gcd(a, b) * b; }

    static List<Integer> primesUpTo(int n) {
        boolean[] notPrime = new boolean[n + 1];
        List<Integer> primes = new ArrayList<>();
        for (int i = 2; i <= n; i++) {
            if (notPrime[i]) continue;
            primes.add(i);
            for (long j = (long) i * i; j <= n; j += i) notPrime[(int) j] = true;
        }
        return primes;
    }
    static long modPow(long base, long exp, long mod) {
        long result = 1;
        base %= mod;
        while (exp > 0) {
            if ((exp & 1) == 1) result = result * base % mod;
            base = base * base % mod;
            exp >>= 1;
        }
        return result;
    }
    static long choose(int n, int r) { // nCr mod prime
        if (r < 0 || r > n) return 0;
        long top = 1, bottom = 1;
        for (int i = 1; i <= r; i++) {
            top = top * (n - r + i) % MOD;
            bottom = bottom * i % MOD;
        }
        return top * modPow(bottom, MOD - 2, MOD) % MOD;
    }
    public static void main(String[] args) {
        System.out.println(gcd(12, 18) + " " + lcm(12, 18));
        System.out.println(primesUpTo(30));
        System.out.println(modPow(2, 100, MOD));
        System.out.println(choose(10, 3));
    }
}
```

**Output**

```text
6 36
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
976371285
120
```

## Digits

- Last digit: `n % 10`. Remove it: `n / 10`.
- In Java, `-7 % 3 = -1`. Fix with `Math.floorMod(-7, 3) = 2`.

## Practice

- [ ] [9. Palindrome Number](https://leetcode.com/problems/palindrome-number/) · Easy
- [ ] [7. Reverse Integer](https://leetcode.com/problems/reverse-integer/) · Medium
- [ ] [204. Count Primes](https://leetcode.com/problems/count-primes/) · Medium
- [ ] [66. Plus One](https://leetcode.com/problems/plus-one/) · Easy
- [ ] [172. Factorial Trailing Zeroes](https://leetcode.com/problems/factorial-trailing-zeroes/) · Medium
- [ ] [202. Happy Number](https://leetcode.com/problems/happy-number/) · Easy
- [ ] [1071. Greatest Common Divisor of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings/) · Easy
- [ ] [372. Super Pow](https://leetcode.com/problems/super-pow/) · Medium
- [ ] [62. Unique Paths](https://leetcode.com/problems/unique-paths/) · Medium

**Remember:** Use `long` before you multiply, not after.
