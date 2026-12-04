---
exchange: binance
source_url: https://developers.binance.com/en/docs/products/mini-program/framework/api/interface/hideToast
api_type: Guide
updated_at: 2026-12-04 18:49:09.922068
---

# bn.hideToast

▸ **hideToast**(): `Promise`<`void`\>

**`description`** The api to hide the toast created by showToast

**`remark`** supported jssdk >= 1.1.0

**`example`**

```ts
bn.showToast({
  title: "Success!",
  icon: "success",
  duration: 2000,
}).then(() => {
  setTimeout(() => {
    bn.hideToast().then(() => {
      console.log("manual hide the toast");
    });
  }, 1000);
});
```

Returns

`Promise`<`void`\>

---

# bn.hideToast

▸ **hideToast**(): `Promise`<`void`\>

**`description`** The api to hide the toast created by showToast

**`remark`** supported jssdk >= 1.1.0

**`example`**

```ts
bn.showToast({
  title: "Success!",
  icon: "success",
  duration: 2000,
}).then(() => {
  setTimeout(() => {
    bn.hideToast().then(() => {
      console.log("manual hide the toast");
    });
  }, 1000);
});
```

Returns

`Promise`<`void`\>