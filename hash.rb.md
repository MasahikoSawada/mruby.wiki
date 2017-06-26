# Hash関数の定義
mrubyではkhashという少し汎用性をもたせたHash機構の" **(ソースの)書き方** "をしている。"汎用性をもたせた"というのは、Hashが持つデータ構造によって複数のタイプ(ht, mt, iv, st, n2s) のHashが定義できるようになっている、ということである。
例えば、Hashクラスを使って値を取得する(`h[:hoge]`みたいな)をすると、C関数では`mrb_hash_aget()`->`mrb_hash_get(ht, mrb, h, key)`が呼ばれ、htのHashを使用している。そして、その内部で「Hash値を計算して取り出す」という処理は、`kh_get()`を使っているが、`kh_get()`の定義を見ると以下のようになっている。

```c
#define kh_get(name, mrb, h, k) kh_get_##name(mrb, h, k)
```

第一引数にHashのタイプ(今回の場合は'ht')を指定している。なので、結局呼ばれる関数は`kh_get_ht(mrb, h, k)`となる。

で、この`kh_get_ht(mrb, h, k)`の定義はどこにあるかと言うと、今回のkh_get_XXX()も含めて全種類のHashのアクセス関数は以下のような**巨大な#define　KHASH_DEFINE**で定義されている。

```c
/* define kh_xxx_funcs

   name: hash name
   khkey_t: key data type
   khval_t: value data type
   kh_is_map: (0: hash set / 1: hash map)
   __hash_func: hash function
   __hash_equal: hash comparation function
*/
#define KHASH_DEFINE(name, khkey_t, khval_t, kh_is_map, __hash_func, __hash_equal) \
  void kh_alloc_##name(mrb_state *mrb, kh_##name##_t *h)                \
  {                                                                     \
    khint_t sz = h->n_buckets;                                          \
    size_t len = sizeof(khkey_t) + (kh_is_map ? sizeof(khval_t) : 0);   \
    uint8_t *p = (uint8_t*)mrb_malloc(mrb, sizeof(uint8_t)*sz/4+len*sz); \
    h->size = h->n_occupied = 0;                                        \
    h->keys = (khkey_t *)p;                                             \
    h->vals = kh_is_map ? (khval_t *)(p+sizeof(khkey_t)*sz) : NULL;     \
    h->ed_flags = p+len*sz;                                             \
    kh_fill_flags(h->ed_flags, 0xaa, sz/4);                             \
  }                                                                     \
  kh_##name##_t *kh_init_##name##_size(mrb_state *mrb, khint_t size) {  \
    kh_##name##_t *h = (kh_##name##_t*)mrb_calloc(mrb, 1, sizeof(kh_##name##_t)); \
    if (size < KHASH_MIN_SIZE)                                          \
      size = KHASH_MIN_SIZE;                                            \
    khash_power2(size);                                                 \
    h->n_buckets = size;                                                \
    kh_alloc_##name(mrb, h);                                            \
    return h;                                                           \
  }                                                                     \
  kh_##name##_t *kh_init_##name(mrb_state *mrb) {                       \
    return kh_init_##name##_size(mrb, KHASH_DEFAULT_SIZE);              \
  }                                                                     \
  void kh_destroy_##name(mrb_state *mrb, kh_##name##_t *h)              \
  {                                                                     \
    if (h) {                                                            \
      mrb_free(mrb, h->keys);                                           \
      mrb_free(mrb, h);                                                 \
    }                                                                   \
  }                                                                     \
  void kh_clear_##name(mrb_state *mrb, kh_##name##_t *h)                \
  {                                                                     \
    (void)mrb;                                                          \
    if (h && h->ed_flags) {                                             \
      kh_fill_flags(h->ed_flags, 0xaa, h->n_buckets/4);                 \
      h->size = h->n_occupied = 0;                                      \
    }                                                                   \
  }                                                                     \
  khint_t kh_get_##name(mrb_state *mrb, kh_##name##_t *h, khkey_t key)  \  ★ここがkh_get_ht()に対応する所
  {                                                                     \
    khint_t k = __hash_func(mrb,key) & khash_mask(h), step = 0;         \
    (void)mrb;                                                          \
    while (!__ac_isempty(h->ed_flags, k)) {                             \
      if (!__ac_isdel(h->ed_flags, k)) {                                \
        if (__hash_equal(mrb,h->keys[k], key)) return k;                \
      }                                                                 \
      k = (k+(++step)) & khash_mask(h);                                 \
    }                                                                   \
    return kh_end(h);                                                   \
  }                                                                     \
  void kh_resize_##name(mrb_state *mrb, kh_##name##_t *h, khint_t new_n_buckets) \
  {                                                                     \
    if (new_n_buckets < KHASH_MIN_SIZE)                                 \
      new_n_buckets = KHASH_MIN_SIZE;                                   \
    khash_power2(new_n_buckets);                                        \
    {                                                                   \
      kh_##name##_t hh;                                                 \
      uint8_t *old_ed_flags = h->ed_flags;                              \
      khkey_t *old_keys = h->keys;                                      \
      khval_t *old_vals = h->vals;                                      \
      khint_t old_n_buckets = h->n_buckets;                             \
      khint_t i;                                                        \
      hh.n_buckets = new_n_buckets;                                     \
      kh_alloc_##name(mrb, &hh);                                        \
      /* relocate */                                                    \
      for (i=0 ; i<old_n_buckets ; i++) {                               \
        if (!__ac_iseither(old_ed_flags, i)) {                          \
          khint_t k = kh_put_##name(mrb, &hh, old_keys[i], NULL);       \
          if (kh_is_map) kh_value(&hh,k) = old_vals[i];                 \
        }                                                               \
      }                                                                 \
      /* copy hh to h */                                                \
      *h = hh;                                                          \
      mrb_free(mrb, old_keys);                                          \
    }                                                                   \
  }                                                                     \
  khint_t kh_put_##name(mrb_state *mrb, kh_##name##_t *h, khkey_t key, int *ret) \
  {                                                                     \
    khint_t k, del_k, step = 0;                                         \
    if (h->n_occupied >= khash_upper_bound(h)) {                        \
      kh_resize_##name(mrb, h, h->n_buckets*2);                         \
    }                                                                   \
    k = __hash_func(mrb,key) & khash_mask(h);                           \
    del_k = kh_end(h);                                                  \
    while (!__ac_isempty(h->ed_flags, k)) {                             \
      if (!__ac_isdel(h->ed_flags, k)) {                                \
        if (__hash_equal(mrb,h->keys[k], key)) {                        \
          if (ret) *ret = 0;                                            \
          return k;                                                     \
        }                                                               \
      }                                                                 \
      else if (del_k == kh_end(h)) {                                    \
        del_k = k;                                                      \
      }                                                                 \
      k = (k+(++step)) & khash_mask(h);                                 \
    }                                                                   \
    if (del_k != kh_end(h)) {                                           \
      /* put at del */                                                  \
      h->keys[del_k] = key;                                             \
      h->ed_flags[del_k/4] &= ~__m_del[del_k%4];                        \
      h->size++;                                                        \
      if (ret) *ret = 2;                                                \
      return del_k;                                                     \
    }                                                                   \
    else {                                                              \
      /* put at empty */                                                \
      h->keys[k] = key;                                                 \
      h->ed_flags[k/4] &= ~__m_empty[k%4];                              \
      h->size++;                                                        \
      h->n_occupied++;                                                  \
      if (ret) *ret = 1;                                                \
      return k;                                                         \
    }                                                                   \
  }                                                                     \
  void kh_del_##name(mrb_state *mrb, kh_##name##_t *h, khint_t x)       \
  {                                                                     \
    (void)mrb;                                                          \
    mrb_assert(x != h->n_buckets && !__ac_iseither(h->ed_flags, x));    \
    h->ed_flags[x/4] |= __m_del[x%4];                                   \
    h->size--;                                                          \
  }                                                                     \
  kh_##name##_t *kh_copy_##name(mrb_state *mrb, kh_##name##_t *h)       \
  {                                                                     \
    kh_##name##_t *h2;                                                  \
    khiter_t k, k2;                                                     \
                                                                        \
    h2 = kh_init_##name(mrb);                                           \
    for (k = kh_begin(h); k != kh_end(h); k++) {                        \
      if (kh_exist(h, k)) {                                             \
        k2 = kh_put_##name(mrb, h2, kh_key(h, k), NULL);                \
        if (kh_is_map) kh_value(h2, k2) = kh_value(h, k);               \
      }                                                                 \
    }                                                                   \
    return h2;                                                          \
  }
```

そして、これらの関数の宣言はどうしているかというと、これまた**巨大な#define　KHASH_DECLARE**が定義されている。

```c
/* declare struct kh_xxx and kh_xxx_funcs

   name: hash name
   khkey_t: key data type
   khval_t: value data type
   kh_is_map: (0: hash set / 1: hash map)
*/
#define KHASH_DECLARE(name, khkey_t, khval_t, kh_is_map)                \
  typedef struct kh_##name {                                            \
    khint_t n_buckets;                                                  \
    khint_t size;                                                       \
    khint_t n_occupied;                                                 \
    uint8_t *ed_flags;                                                  \
    khkey_t *keys;                                                      \
    khval_t *vals;                                                      \
  } kh_##name##_t;                                                      \
  void kh_alloc_##name(mrb_state *mrb, kh_##name##_t *h);               \
  kh_##name##_t *kh_init_##name##_size(mrb_state *mrb, khint_t size);   \
  kh_##name##_t *kh_init_##name(mrb_state *mrb);                        \
  void kh_destroy_##name(mrb_state *mrb, kh_##name##_t *h);             \
  void kh_clear_##name(mrb_state *mrb, kh_##name##_t *h);               \
  khint_t kh_get_##name(mrb_state *mrb, kh_##name##_t *h, khkey_t key);           \　　★ここがkh_get_ht()の宣言に対応する所
  khint_t kh_put_##name(mrb_state *mrb, kh_##name##_t *h, khkey_t key, int *ret); \
  void kh_resize_##name(mrb_state *mrb, kh_##name##_t *h, khint_t new_n_buckets); \
  void kh_del_##name(mrb_state *mrb, kh_##name##_t *h, khint_t x);                \
  kh_##name##_t *kh_copy_##name(mrb_state *mrb, kh_##name##_t *h);
```

## まとめ
これまでをまとめると、
* mrubyのhashは一つのコードで複数のタイプのオブジェクトを扱えるようにするために、汎用性を持ったコードの書き方になっている。
* タイプに応じたHash関数郡の宣言は、`KHASH_DECLARE(name, khkey_t, khval_t, kh_is_map)`で行う
     * Hashクラスの場合は、hash.hに`KHASH_DECLARE(ht, mrb_value, mrb_hash_value, TRUE)`と記載
* タイプに応じたHash関数郡の実体は、`KHASH_DEFINE(name, khkey_t, khval_t, kh_is_map, __hash_func, __hash_equal)`で行う。
     * Hashクラスの場合は、hash.cに`KHASH_DEFINE (ht, mrb_value, mrb_hash_value, TRUE, mrb_hash_ht_hash_func, mrb_hash_ht_hash_equal)`と記載
* 関数呼び出しのエントリポイントはどのタイプでも同じ。mrb_hash_aget/asetなどなど。
* そのあと、kh_get(**ht**, mrb, h, key)みたいにして、目的のタイプのHash関数群を使用する。
     * Hashクラスの場合は、以下のような流れになる。
```
★Hash値を取得する所
mrb_hash_aget()
  -> mrb_hash_get()
    -> k = kh_get(ht, mrb_h, key)
      -> kh_get_ht(mrb, h, k)
        -> 中で__hash_func(mrb,key)が呼ばれる。__hash_func()の実体は、KHASH_DEFINE()の第５引数で指定していて
　　　　　　　　　Hashクラスの場合は、KHASH_DEFINE (ht, mrb_value, mrb_hash_value, TRUE, mrb_hash_ht_hash_func, 
　　　　　　　　　mrb_hash_ht_hash_equal)としているので、mrb_hash_ht_hash_funcが呼ばれる
          -> k = mrb_hash_ht_hash_func(mrb, key)
             -> ここで実際にHash値の計算が行われる。
          -> kを使って、値が一致するまで見つける。mrubyのHashはオープン○○法を採用している。
★Hash値を元に値を取得する所(mrb_hash_get()の戻り値を元に)
    -> return kh_value(h, k).v
      -> kh_value(h, x)は (h)->vals[x]と定義
        -> valsはkhval_t型で、これもやはり、KHAHS_DECLARE()で定義済み。実体はmrb_hash_value。mrb_hash_valueは、以下の通り。
           -------------------
           typedef struct {
              mrb_value v;
              mrb_int n;
           } mrb_hash_value;
           -------------------
　　　　　　　　これを返し、最終的にはこれもvが返る。
```

# 格納(mrb_hash_aset)
Hashへの値格納のエントリとなる関数は、`mrb_hash_aset`だが実体は、`mrb_hash_set（mrb, self, keyl, val)`である。
```c
MRB_API void
mrb_hash_set(mrb_state *mrb, mrb_value hash, mrb_value key, mrb_value val)
{
  khash_t(ht) *h;
  khiter_t k;
  int r;

  mrb_hash_modify(mrb, hash); /* hashが凍結されていたらerrorになる */
  h = RHASH_TBL(hash);

  if (!h) h = RHASH_TBL(hash) = kh_init(ht, mrb); /* hashがない場合は、初期化 */
  k = kh_put2(ht, mrb, h, key, &r);
  kh_value(h, k).v = val;

  if (r != 0) {
    /* expand */
    int ai = mrb_gc_arena_save(mrb);
    key = kh_key(h, k) = KEY(key);
    mrb_gc_arena_restore(mrb, ai);
    kh_value(h, k).n = kh_size(h)-1;
  }

  mrb_field_write_barrier_value(mrb, (struct RBasic*)RHASH(hash), key);
  mrb_field_write_barrier_value(mrb, (struct RBasic*)RHASH(hash), val);
  return;
}
```

本当の実体である、`kh_put2()`のコードは以下の通り。**当たり前だけど、この関数はHashにキーを入れるところまで**。そこにValueを入れるのは`mrb_hash_set`内の`kh_puts`の後続の処理。

```c
khint_t kh_put_##name(mrb_state *mrb, kh_##name##_t *h, khkey_t key, int *ret) \
{                                                                     \
  khint_t k, del_k, step = 0;                                         \
  if (h->n_occupied >= khash_upper_bound(h)) {                        \ // これ以上Hashに値を入れられない場合はHashを拡張
    kh_resize_##name(mrb, h, h->n_buckets*2);                         \
  }                                                                   \
  k = __hash_func(mrb,key) & khash_mask(h);                           \ // Hash値を取得
  del_k = kh_end(h);                                                  \
  while (!__ac_isempty(h->ed_flags, k)) {                             \ // kの位置が空でない間…
    if (!__ac_isdel(h->ed_flags, k)) {                                \ // kの位置が削除済みでない
      if (__hash_equal(mrb,h->keys[k], key)) {                        \ // kの位置にあるものと今入れたいものが一致したら
        if (ret) *ret = 0;                                            \
        return k;                                                     \ // その位置kを返す
      }                                                               \
    }                                                                 \
    else if (del_k == kh_end(h)) {                                    \ // kの位置が削除済みだったら、del_kに記録
      del_k = k;                                                      \
    }                                                                 \
    k = (k+(++step)) & khash_mask(h);                                 \ // kの位置が空でなく、削除済みか、削除済み出ないけど、hash値が一致しない場合は、kを進める
  }                                                                   \
  if (del_k != kh_end(h)) {                                           \ // 上記で記録した削除済みのところが最後のbucketでなければ、
    /* put at del */                                                  \ 
    h->keys[del_k] = key;                                             \ // そこにキーを格納して、
    h->ed_flags[del_k/4] &= ~__m_del[del_k%4];                        \
    h->size++;                                                        \
    if (ret) *ret = 2;                                                \
    return del_k;                                                     \ // その位置del_kを返す
  }                                                                   \
  else {                                                              \ // 削除済みのところが最後のbucketである場合は、
    /* put at empty */                                                \
    h->keys[k] = key;                                                 \ // 上記でも求めたkの位置(空き領域)にキーを格納して
    h->ed_flags[k/4] &= ~__m_empty[k%4];                              \
    h->size++;                                                        \
    h->n_occupied++;                                                  \
    if (ret) *ret = 1;                                                \
    return k;                                                         \ // その位置kを返す
  }                                                                   \
}                                                                     \
```

# 参考
* [mrubyのkhashとHashの高速化](http://d.hatena.ne.jp/mirichi/20140413/p1)
* [mrubyのハッシュ](http://d.hatena.ne.jp/mirichi/20130706/p1)
