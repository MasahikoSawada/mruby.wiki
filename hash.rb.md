# 値の格納と取り出し
## 取り出し(Hash#[])
取り出しの元となる関数は、`mrb_hash_get(mrb, self, key)`。`self`はhash table、`key`はHashのキーが入る。

```c
MRB_API mrb_value
mrb_hash_get(mrb_state *mrb, mrb_value hash, mrb_value key)
{
  /*
   * hashテーブルの取り出し。RHASH_TBL(h)は、RHASH(h)->htで、さらにRHASH(obj)は
   * (struct RHash*) (mrb_ptr(obj))である。
   */
  khash_t(ht) *h = RHASH_TBL(hash);
  khiter_t k; /* 実体はuint32_t */
  mrb_sym mid;

  if (h) {
    k = kh_get(ht, mrb, h, key);
    if (k != kh_end(h))
      return kh_value(h, k).v;
  }

  mid = mrb_intern_lit(mrb, "default");
  if (mrb_func_basic_p(mrb, hash, mid, mrb_hash_default)) {
    return hash_default(mrb, hash, key);
  }
  /* xxx mrb_funcall_tailcall(mrb, hash, "default", 1, key); */
  return mrb_funcall_argv(mrb, hash, mid, 1, &key);
}
```

`h[:hoge]`みたいに値を取得する。


