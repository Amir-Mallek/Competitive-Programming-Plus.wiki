# Matrix implementation:

```cpp
const ll MOD = 1e9 + 7;

class Matrix {
public:
    vector<vector<ll>> M;
    int n, m;
    Matrix(int _n, int _m): M(vector(_n, vector<ll>(_m))), n(_n), m(_m) {}
    friend Matrix operator *(const Matrix& a, const Matrix& b) {
        assert(a.m == b.n);
        Matrix product(a.n, b.m);
        for (int i = 0; i < a.n; ++i) {
            for (int j = 0; j < b.m; ++j) {
                for (int k = 0; k < a.m; ++k) {
                    ll x = a.M[i][k] * b.M[k][j] % MOD;
                    product.M[i][j] = (product.M[i][j] + x) % MOD;
                }
            }
        }
        return product;
    }
};
```

# Matrix Exponentiation:

```cpp
Matrix expo_power(Matrix a, ll k) {
    assert(a.n == a.m);
    Matrix product(a.n, a.n);
    for (int i = 0; i < a.n; ++i) product.M[i][i] = 1;
    while(k > 0) {
        if(k & 1)
            product = product * a;
        a = a * a;
        k >>= 1;
    }
    return product;
}
```