# Segement Tree

## Basic Segment Tree

```cpp
const int MAXN = 1e5+1;
ll t[4*MAXN], a[MAXN];  // a is ONE-INDEXED
int n;

ll combine(ll x, ll y);

void build(int v = 1, int tl = 1, int tr = n) {
    if (tl == tr) {
        t[v] = a[tl];
    } else {
        int tm = (tl + tr) / 2;
        build(v*2, tl, tm);
        build(v*2+1, tm+1, tr);
        t[v] = combine(t[v*2], t[v*2+1]);
    }
}

void update(int pos, int new_val, int v = 1, int tl = 1, int tr = n) {
    if (tl == tr) {
        t[v] = new_val;
    } else {
        int tm = (tl + tr) / 2;
        if (pos <= tm)
            update(pos, new_val, 2*v, tl, tm);
        else
            update(pos, new_val, 2*v+1, tm+1, tr);
        t[v] = combine(t[v*2], t[v*2+1]);
    }
}

// l and r are ONE-INDEXED
ll get_ans(int l, int r, int v = 1, int tl = 1, int tr = n) {
    if (l > r) return 0ll;
    if (tl == l && tr == r) return t[v];
    int tm = (tl + tr) / 2;
    return get_ans(l, min(r, tm), 2*v, tl, tm) +
        get_ans(max(l, tm+1), r, 2*v+1, tm+1, tr);
}
```

## Merge Segment Tree

### No Update

```cpp
const int MAXN = 1e5 + 5;
vector<int> t[4*MAXN];
int a[MAXN], n; // a is ONE-INDEXED

void build(int v = 1, int tl = 1, int tr = n) {
    if (tl == tr) {
        t[v].pb(a[tl]);
    } else {
        int tm = (tl + tr) / 2;
        build(v*2, tl, tm);
        build(v*2+1, tm+1, tr);
        merge(
            t[v*2].begin(), t[v*2].end(),
            t[v*2+1].begin(), t[v*2+1].end(),
            back_inserter(t[v])
            );
    }
}

// l and r are ONE-INDEXED
int get_occ(int l, int r, int x, int v = 1, int tl = 1, int tr = n) {
    if (l > r) return 0;
    if (tl == l && tr == r) {
        return upper_bound(t[v].begin(), t[v].end(), x) -
            lower_bound(t[v].begin(), t[v].end(), x);
    }
    int tm = (tl + tr) / 2;
    return get_occ(l, min(r, tm), x, 2*v, tl, tm) +
        get_occ(max(l, tm+1), r, x, 2*v+1, tm+1, tr);
}

//hedha fi cas aamelna multiset
void update(int v, int tl, int tr, int pos, int new_val) {
    t[v].erase(t[v].find(a[pos]));
    t[v].insert(new_val);
    if (tl != tr) {
        int tm = (tl + tr) / 2;
        if (pos <= tm)
            update(v*2, tl, tm, pos, new_val);
        else
            update(v*2+1, tm+1, tr, pos, new_val);
    } else {
        a[pos] = new_val;
    }
}
// merge for set
merge(s1.begin(), s1.end(), s2.begin(), s2.end(), inserter(s3, s3.begin()));
```

### With Update

```cpp
const int MAXN = 1e5 + 5;
multiset<int> t[4*MAXN];
int a[MAXN], n; // a is ONE-INDEXED

void build(int v = 1, int tl = 1, int tr = n) {
    if (tl == tr) {
        t[v].insert(a[tl]);
    } else {
        int tm = (tl + tr) / 2;
        build(v*2, tl, tm);
        build(v*2+1, tm+1, tr);
        merge(
            t[v*2].begin(), t[v*2].end(),
            t[v*2+1].begin(), t[v*2+1].end(),
            inserter(t[v], t[v].begin())
            );
    }
}

void update(int pos, int new_val, int v = 1, int tl = 1, int tr = n) {
    t[v].erase(t[v].find(a[pos]));
    t[v].insert(new_val);
    if (tl != tr) {
        int tm = (tl + tr) / 2;
        if (pos <= tm)
            update(pos, new_val, v*2, tl, tm);
        else
            update(pos, new_val, v*2+1, tm+1, tr);
    } else {
        a[pos] = new_val;
    }
}
```

### Notes

- case mtaa updates: tejjem tbedel vector b **multiset** hakkeya twalli tejjem taamel updates ala a[i] wtakaad sorted. Sinon tejjem thot ay data structure testhakha.
- fel case mtaa multiset you can’t get occurrence with the dif of upper and lower bounds

## Lazy Propagation

### **Assignment of value p on segment [L, R]**

```cpp
void push(int v) {
    if (marked[v]) {
        t[v*2] = t[v*2+1] = t[v];
        marked[v*2] = marked[v*2+1] = true;
        marked[v] = false;
    }
}

void update(int v, int tl, int tr, int l, int r, int new_val) {
    if (l > r) 
        return;
    if (l == tl && tr == r) {
        t[v] = new_val;
        marked[v] = true;
    } else {
        push(v);
        int tm = (tl + tr) / 2;
        update(v*2, tl, tm, l, min(r, tm), new_val);
        update(v*2+1, tm+1, tr, max(l, tm+1), r, new_val);
				t[v] = combine(t[2*v], t[2*v+1]);
    }
}
```

### **Adding value p on segment [L, R]**

```cpp
void push(int v) {
    t[v*2] += lazy[v];
    lazy[v*2] += lazy[v];
    t[v*2+1] += lazy[v];
    lazy[v*2+1] += lazy[v];
    lazy[v] = 0;
}

void update(int v, int tl, int tr, int l, int r, int addend) {
    if (l > r) 
        return;
    if (l == tl && tr == r) {
        t[v] += addend;
        lazy[v] += addend;
    } else {
        push(v);
        int tm = (tl + tr) / 2;
        update(v*2, tl, tm, l, min(r, tm), addend);
        update(v*2+1, tm+1, tr, max(l, tm+1), r, addend);
        t[v] = max(t[v*2], t[v*2+1]);
    }
}
```

### Notes

- lezem ki bech taamel fonction testaamel el tree lezem taamel fiha push bech taamel el updates al vertex wakt li testhakou.
- ofc mouch bedharoura ken addition tejjem tkoun el operation haja okhra wel lazy structure okhra
- rodbelek too much pushes (ken par exemple keed taamel pushes lel children fel push, twalli TLE, mkach lazy waktha)
- aamel talla al problem 121E chouf chni ghaltek li atatek TLE
- problem 610E behi bech yhottek tkhammem btarika jdida w tzid tkhammem al warka akthar
(elli fih alphabet w sub seq)

## 2D segment Tree

```cpp
void build_y(int vx, int lx, int rx, int vy, int ly, int ry) {
    if (ly == ry) {
        if (lx == rx)
            t[vx][vy] = a[lx][ly];
        else
            t[vx][vy] = t[vx*2][vy] + t[vx*2+1][vy];
    } else {
        int my = (ly + ry) / 2;
        build_y(vx, lx, rx, vy*2, ly, my);
        build_y(vx, lx, rx, vy*2+1, my+1, ry);
        t[vx][vy] = t[vx][vy*2] + t[vx][vy*2+1];
    }
}

void build_x(int vx, int lx, int rx) {
    if (lx != rx) {
        int mx = (lx + rx) / 2;
        build_x(vx*2, lx, mx);
        build_x(vx*2+1, mx+1, rx);
    }
    build_y(vx, lx, rx, 1, 0, m-1);
}
int sum_y(int vx, int vy, int tly, int try_, int ly, int ry) {
    if (ly > ry) 
        return 0;
    if (ly == tly && try_ == ry)
        return t[vx][vy];
    int tmy = (tly + try_) / 2;
    return sum_y(vx, vy*2, tly, tmy, ly, min(ry, tmy))
         + sum_y(vx, vy*2+1, tmy+1, try_, max(ly, tmy+1), ry);
}

int sum_x(int vx, int tlx, int trx, int lx, int rx, int ly, int ry) {
    if (lx > rx)
        return 0;
    if (lx == tlx && trx == rx)
        return sum_y(vx, 1, 0, m-1, ly, ry);
    int tmx = (tlx + trx) / 2;
    return sum_x(vx*2, tlx, tmx, lx, min(rx, tmx), ly, ry)
         + sum_x(vx*2+1, tmx+1, trx, max(lx, tmx+1), rx, ly, ry);
}
```

## Persistent Segment Tree

```cpp
const int MAXN = 1e5 + 5;

int n, a[MAXN], t[25*MAXN], tlv[25*MAXN], trv[25*MAXN], curt = 0;

int combine(int, int);

int build(int tl = 1, int tr = n) {
    if (tl == tr) {
        t[curt++] = a[tl];
        return curt-1;
    }
    int tm = (tl + tr) / 2;
    int myId = curt++;
    tlv[myId] = build(tl, tm);
    trv[myId] = build(tm+1, tr);
    t[myId] = combine(tlv[myId], trv[myId]);
    return myId;
}

int update(int p, int x, int v, int tl, int tr) {
    if (tl == tr) {
        t[curt++] = x;
        a[tl] = x;
        return curt-1;
    }
    int tm = (tl + tr) / 2;
    int myId = curt++;
    if (p > tm) {
        tlv[myId] = tlv[v];
        trv[myId] = update(p, x, trv[v], tm+1, tr);
    } else {
        trv[myId] = trv[v];
        tlv[myId] = update(p, x, tlv[v], tl, tm);
    }
    t[myId] = combine(tlv[myId], trv[myId]);
}
```