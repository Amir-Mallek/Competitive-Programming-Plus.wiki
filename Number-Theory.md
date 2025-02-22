# General
## Usefull knowledge

- upperbound mtaa number of divisors houwa ~ n^(1/3): 
-10^9 : 1344 divisors max
- pi(n) = n / ln(n) (presque)
- concept sieve lezem testaamou win mathamma contribution mtaa divisors lhaja w theb tprcomputiha.

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory1.png)
![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory2.png)

## Sieve

```cpp
const int MAX = 1e7 + 1;
vi smallestDiv;

void sieve() {
    rep(i, 0, MAX) smallestDiv.pb(i);
    for (ll i = 2; i*i < MAX; i++) {
        if (smallestDiv[i] != i) continue;
        for (ll j = i*i; j < MAX; j+=i)
            if (smallestDiv[j] == j) smallestDiv[j] = i;
    }
}
```

## Linear Sieve

```cpp
const int N = 10000000;
vector<int> lp(N+1);
vector<int> pr;

for (int i=2; i <= N; ++i) {
    if (lp[i] == 0) {
        lp[i] = i;
        pr.push_back(i);
    }
    for (int j = 0; i * pr[j] <= N; ++j) {
        lp[i * pr[j]] = pr[j];
        if (pr[j] == lp[i]) {
            break;
        }
    }
}
```

### Notes

- sieve tejjem tbedelha ofc bech testaamelha fi hweyej okhrin khstn ken : 
kima bech talaa divisors, number of unique prime factors, euler phi00
- billehi modified sieve matinsehech ara contest number theory prob e
- tejjem testaamel sieve bech tehseb les multiples les nombres

## Number of divisors

N = a^i X b^j X . . . X c^k, then N has (i+1) X (j +1) X . . . X (k +1) divisors.

## Sum of divisors

N = a^i X b^j X . . . X c^k, then sum of its divisors is:

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory3.png)

## Factorials

The highest power of prime factor p that divides n! is equal to:

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory4.png)

## Modular Arithmetic

### Modular Inverse:

**if m prime:** modinverse(a) = (a ^ m-2) % m 

**if gcd(m, a) = 1:** modinverse(a) = (a ^ eulerPhi(m)) % m

### Notes

- if you want to calculate sqrt(x) % m:
    
    ![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory5.png)
    

## Extended Euclidian Algorithm and Diophantine Equations

ax + by = c, gcd(a, b) = g

```cpp
int gcd(int a, int b, int& x, int& y) {
    if (b == 0) {
        x = 1;
        y = 0;
        return a;
    }
    int x1, y1;
    int d = gcd(b, a % b, x1, y1);
    x = y1;
    y = x1 - y1 * (a / b);
    return d;
}

bool find_any_solution(int a, int b, int c, int &x0, int &y0, int &g) {
    g = gcd(abs(a), abs(b), x0, y0);
    if (c % g) {
        return false;
    }

    x0 *= c / g;
    y0 *= c / g;
    if (a < 0) x0 = -x0;
    if (b < 0) y0 = -y0;
    return true;
}
```

General solution is:

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory6.png)

## Binpow

```cpp
const long long MOD = 1e9 + 7; // chose any MOD
long long binpow(long long a, long long b) {
    a %= MOD;
		long long res = 1;
	  while (b > 0) {
        if (b & 1)
            res = (res * a) % MOD;
        a = (a * a) % MOD;
        b >>= 1;
    }
    return res;
}
```

## Primality test in O((ln n)^2)

```cpp
using u64 = uint64_t;
using u128 = __uint128_t;

u64 binpower(u64 base, u64 e, u64 mod) {
    u64 result = 1;
    base %= mod;
    while (e) {
        if (e & 1)
            result = (u128)result * base % mod;
        base = (u128)base * base % mod;
        e >>= 1;
    }
    return result;
}

bool check_composite(u64 n, u64 a, u64 d, int s) {
    u64 x = binpower(a, d, n);
    if (x == 1 || x == n - 1)
        return false;
    for (int r = 1; r < s; r++) {
        x = (u128)x * x % n;
        if (x == n - 1)
            return false;
    }
    return true;
}

bool MillerRabin(u64 n) { // returns true if n is prime, else returns false.
    if (n < 2)
        return false;

    int r = 0;
    u64 d = n - 1;
    while ((d & 1) == 0) {
        d >>= 1;
        r++;
    }

    for (int a : {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37}) {
        if (n == a)
            return true;
        if (check_composite(n, a, d, r))
            return false;
    }
    return true;
}
```

## Precision of Inverse (Chat GPT)

```cpp
long double inverse(ll a) {
    // Initial guess
    long double x = 1.0 / a; // or any initial guess like x = 1.0
    const double tolerance = 1e-10; // Desired precision (10 digits)
    const int max_iterations = 100; // Safety limit on iterations
    int iterations = 0;

    // Newton-Raphson iteration
    while (iterations < max_iterations) {
        double next_x = x * (2.0 - a * x); // Newton-Raphson step
        if (std::fabs(next_x - x) < tolerance) {
            break; // Stop if the result is precise enough
        }
        x = next_x;
        iterations++;
    }

    return x; // This is 1/a with high precision
}
```
# Advanced arithmetic

## EulerPhi:

### EulerPhi(N) in O(sqrt(n)):

Count the number of positive integers < N that are relatively prime to N.

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory7.png)

formula for EulerPhi, where pi is a prime factor of N

```cpp
int phi(int n) {
    int result = n;
    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0) {
            while (n % i == 0)
                n /= i;
            result -= result / i;
        }
    }
    if (n > 1)
        result -= result / n;
    return result;
}
```

### EulerPhi(N) precomputation in O(n log log n):

```cpp
void phi_1_to_n(int n) {
    vector<int> phi(n + 1);
    for (int i = 0; i <= n; i++)
        phi[i] = i;

    for (int i = 2; i <= n; i++) {
        if (phi[i] == i) {
            for (int j = i; j <= n; j += i)
                phi[j] -= phi[j] / i;
        }
    }
}
```

### EulerPhi properties:

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory8.png)

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory9.png)

## Generalization of Fermat Theorem:

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory10.png)

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory11.png)

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory12.png)

## Chineese remainder:

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory13.png)

### Implementation of coprime moduli:

```cpp
struct Congruence {
    long long a, m;
};

long long chinese_remainder_theorem(vector<Congruence> const& congruences) {
    long long M = 1;
    for (auto const& congruence : congruences) {
        M *= congruence.m;
    }

    long long solution = 0;
    for (auto const& congruence : congruences) {
        long long a_i = congruence.a;
        long long M_i = M / congruence.m;
        long long N_i = mod_inv(M_i, congruence.m);
        solution = (solution + a_i * M_i % M * N_i) % M;
    }
    return solution;
}
```
# Fibonaci

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory14.png)

```cpp
vll nbfib1(3e5+1);
void precompute() {
		nbfib1[0] = 0; nbfib1[1] = 1; nbfib1[2] = 0;
    for (int i = 3; i < 3e5+1; ++i)
			  nbfib1[i] = (nbfib1[i-1] + nbfib1[i-2]) % MOD;
}

int nthFib(int n, ll f1 = 1, ll f2 = 1){
    return ((f1*nbfib1[n]) % MOD + (f2*nbfib1[n+1]) % MOD) % MOD;
} 
```

## Fibonacci Matrix Form
![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/nbtheory15.png)

```cpp
struct matrix {
    long long mat[2][2];
    matrix friend operator *(const matrix &a, const matrix &b){
        matrix c;
        for (int i = 0; i < 2; i++) {
          for (int j = 0; j < 2; j++) {
              c.mat[i][j] = 0;
              for (int k = 0; k < 2; k++) {
                  c.mat[i][j] += a.mat[i][k] * b.mat[k][j];
              }
          }
        }
        return c;
    }
};

matrix matpow(matrix base, long long n) {
    matrix ans{ {
      {1, 0},
      {0, 1}
    } };
    while (n) {
        if(n&1)
            ans = ans*base;
        base = base*base;
        n >>= 1;
    }
    return ans;
}

long long fib(int n) {
    matrix base{ {
      {1, 1},
      {1, 0}
    } };
    return matpow(base, n).mat[0][1];
}
```

### Notes

- ofc f1 and f2 can be any number, than to calculate any fibonacci number with any f1 and f2 we need to know the occurrence of f1 and f2 in each fibonacci number. Second the number of f2 in the nth fibonacci number is the number of f1 in the (n+1)th fibonacci number.

zid fazet prod of seq mod n = 1