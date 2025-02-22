# Bucketing / Blocks

```cpp
const int MAXN = 1e5 + 5, BLOCK = 317;
int a[MAXN], b[BLOCK];

// 0 indexed kolchay khir khtr taksam ala BLOCK

int n, q;
for (int i = 0; i < n; ++i) {
    b[i / BLOCK] += a[i];
}

while (q--) {
    int l, r;
    int sum = 0;
    int bl = l / BLOCK,   br = r / BLOCK;

    if (bl == br) {
        for (int i = l; i <= r; ++i) {
            sum += a[i];
        }
    } else {
        if (l == bl*BLOCK) {
            // l fi awel lblock
            sum += b[bl];
        } else {
            for (int i = l; i < (bl+1)*BLOCK; ++i) {
                sum += a[i];
            }
        }

        for (int i = bl+1; i <= br-1; ++i) {
            sum += b[i];
        }

        if (r == (br+1)*BLOCK-1) {
            // r fi okher lblock
            sum += b[br];
        } else {
            for (int i = br*BLOCK; i <= r; ++i) {
                sum += a[i];
            }
        }
    }
}
```

# Mo’s Algorithm

```cpp
void remove(int);  // TODO: remove value at idx from data structure
void add(int);     // TODO: add value at idx from data structure
int get_ans();  // TODO: extract the current answer of the data structure

const int MAXN = 1e5 + 5, BLOCK = 317;
int n, q, qid[MAXN], ql[MAXN], qr[MAXN], ans[MAXN];

bool cmp(int id1, int id2) {
    return make_pair(ql[id1] / BLOCK, qr[id1]) <
           make_pair(ql[id2] / BLOCK, qr[id2]);
}

void mo() {
    sort(qid, qid+q, cmp);

    // TODO: initialize data structure

    int cur_l = 0;
    int cur_r = -1;
    for (int i = 0; i < q; ++i) {
        int id = qid[i];
        int l = ql[id], r = qr[id];
        while (cur_l > l) {
            cur_l--;
            add(cur_l);
        }
        while (cur_r < r) {
            cur_r++;
            add(cur_r);
        }
        while (cur_l < l) {
            remove(cur_l);
            cur_l++;
        }
        while (cur_r > r) {
            remove(cur_r);
            cur_r--;
        }
        ans[id] = get_ans();
    }
}
```