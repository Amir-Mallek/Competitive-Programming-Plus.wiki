# Range min/max in O(1)

```cpp
const int MAXN = 1e5 + 5;
const int LOG = 17;
int Sp[MAXN][LOG], a[MAXN], n;

// max or min
void build() {
    for (int i = 0; i < n; i++)
        Sp[i][0] = a[i];
    for (int j = 1; j < LOG; j++) {
        for (int i = 0; i+ (1<<j)-1 < n; i++) {
            Sp[i][j] = max(Sp[i][j-1], Sp[i+(1<<(j-1))][j-1]);
        }
    }
}

// max or min
int get(int qs, int qe) {
    int len = qe-qs+1;
    int k = 0;
    while (1 << (k+1) <= len)
        k++;
    return max(Sp[qs][k], Sp[qe-(1<<k)+1][k]);
}
```