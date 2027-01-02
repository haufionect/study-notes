# JavaScript：TextEncoder / TextDecoder

```js
const enc = new TextEncoder();
const bytes = enc.encode("你好");
console.log(bytes); // Uint8Array(6) [228, 189, 160, 229, 165, 189]

const dec = new TextDecoder("utf-8");
console.log(dec.decode(bytes)); // 你好

// 算字符串的字节长度（不是字符数）
console.log(enc.encode("hello").length); // 5
console.log("你好".length);               // 2，字符数
```

- TextEncoder 只支持 UTF-8 编码；TextDecoder 可以解 gbk 等其他编码。
- 处理二进制协议、算存储占用时，先想清楚要的是字符数还是字节数。
- Node 和浏览器都内置，不用再引第三方库。
