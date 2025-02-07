# Prefix function

```cpp
const int MAXN = 1e5 + 1;
int pi[MAXN];
void prefix_function(const string& s) {
    int n = (int)s.length();
    pi[0] = 0;
    for (int i = 1; i < n; i++) {
        int j = pi[i-1];
        while (j > 0 && s[i] != s[j])
            j = pi[j-1];
        if (s[i] == s[j])
            j++;
        pi[i] = j;
    }
}
```

# Z-Function

```cpp
vector<int> z_function(string s) {
    int n = s.size();
    vector<int> z(n);
    int l = 0, r = 0;
    for(int i = 1; i < n; i++) {
        if(i < r) {
            z[i] = min(r - i, z[i - l]);
        }
        while(i + z[i] < n && s[z[i]] == s[i + z[i]]) {
            z[i]++;
        }
        if(i + z[i] > r) {
            l = i;
            r = i + z[i];
        }
    }
    return z;
}
```

# Trie (Aho-Corasick)

```cpp
const int K = 26;
vector<Vertex> trie(1);

struct Vertex {
    int next[K];
		int count = 0;
		bool output = false;
    Vertex() {
        memset(next, -1, sizeof(next));
    }
};

void add_string(string const& s) {
    int v = 0;
    for (char ch : s) {
        int c = ch - 'a';
        if (trie[v].next[c] == -1) {
            trie[v].next[c] = trie.size();
            trie.emplace_back();
        }
        v = trie[v].next[c];
    }
    trie[v].output = true;
}
```

# Trie with failure links with BFS O(n log K)

```cpp
const int K = 26;

struct Vertex {
    int next[K];
    bool output = false;

    Vertex() {
        fill(begin(next), end(next), -1);
    }
};

vector<Vertex> t(1);

void add_string(string const& s) {
    int v = 0;
    for (char ch : s) {
        int c = ch - 'a';
        if (t[v].next[c] == -1) {
            t[v].next[c] = t.size();
            t.emplace_back();
        }
        v = t[v].next[c];
    }
    t[v].output = true;
}

vvi go; 
vi link;

void buildLinks() {
    go = vvi(t.size(), vi(K, -1));
    link = vi(t.size());
    link[0] = 0;
    queue<int> q;
    rep(c, 0, K) {
        int& u = t[0].next[c];
        if (u == -1)
            go[0][c] = 0;
        else {
            go[0][c] = u;
            link[u] = 0;
            q.push(u);
        }
    }
    int v;
    while (!q.empty()) {
        v = q.front();
        q.pop();
        rep(c, 0, K) {
            int& u = t[v].next[c];
            if (u == -1) {
                go[v][c] = go[link[v]][c];
            } else {
                link[u] = go[link[v]][c];
                go[v][c] = u;
                q.push(u);
            }
        }
    }
} 

```

# Trie with failure links with BFS for big alphabet

```cpp
struct Vertex {
    unordered_map<char, int> next;
    bool output = false;

    int findNext(int c) {
        if (next.count(c)) return next[c];
        return -1;
    }
};

int nb = 1;
vector<Vertex> t(1);

void add_string(string const& s) {
    int v = 0;
    for (char ch : s) {
        if (t[v].findNext(ch) == -1) {
            t[v].next[ch] = nb++;
            t.emplace_back();
        }
        v = t[v].next[ch];
    }
    t[v].output = true;
}

vector<map<char, int>> go;
vi link;

int goTo(int v, char c) {
    if (go[v].count(c)) return go[v][c];
    if (v == 0) return 0;
    return go[v][c] = goTo(link[v], c);
}

void buildLinks() {
    go = vector<map<char, int>>(nb);
    link = vi(nb);
    link[0] = 0;
    queue<int> q;
    q.push(0);
    int v;
    while (!q.empty()) {
        v = q.front();
        q.pop();
        for (auto &[c, u] : t[v].next) {
					//TARTIB VERY IMPORTANT MATBEDLOUCH
            link[u] = goTo(link[v], c);
            go[v][c] = u;
            q.push(u);
        }
    }
}
```

## Notes

- tparkourih kima taddi string presque
- next yejjem ykoun map ken alphabet mteek kbira

# String Hashing Rabin-Karp

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/strings1.png)

![](https://github.com/Amir-Mallek/Competitive-Programming-Plus/blob/main/images/strings2.png)

### Notes

- IMPORTANT: Ken tnejjem tnakass mel strings li tcomparihom behi bech tnakkas colisions kima par exemple tkaren string of length l bebaadhom
- p1 = 31, p2 = 53 - m1 = 1e9+9, m2 = 1e9+7
- ken tcompari fi $10^6$ strings bin baadhhom zid aamel hash theni
- estaamel p fi kobr alphabet mteek
- dima haael elka relationet bin les hash hasb el problem kima problem li khdemtou maa mahmoud men sheet mtaylor

```cpp
const int MAXN = 6e5 + 5;

// prefix hash 0-indexed
int prefixHash[MAXN];
int p_pow[MAXN], ip_pow[MAXN];
const long long p = 29, ip = 517241384, MOD = 1e9 + 9;

void precompute() {
    p_pow[0] = ip_pow[0] = 1;
    for (int i = 1; i < MAXN; i++) {
        p_pow[i] = (p_pow[i-1] * p) % MOD;
        ip_pow[i] = (ip_pow[i-1] * ip) % MOD;
    }
}

int hashString(const string &s) {
    int n = s.size();
    ll res = 0;
    for (int i = 0; i < n; i++) {
        res = (res + (s[i]-'a'+1) * (ll)p_pow[i]) % MOD;
    }
    return res;
}

void procPrefixHash(const string &s) {
    int n = s.size();
    ll prv = 0;
    for (int i = 0; i < n; ++i) {
        prefixHash[i] = (prv + (s[i]-'a'+1) * (ll)p_pow[i]) % MOD;
        prv = prefixHash[i];
    }
}

// l and r 0-indexed
int gibHash(int l, int r) {
    if (l > r) return 0;
    if (l == 0) return prefixHash[r];
    ll res = (prefixHash[r] - prefixHash[l-1] + MOD) % MOD;
    res = (res * ip_pow[l]) % MOD;
    return res;
}
```