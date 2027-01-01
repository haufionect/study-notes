# JavaScript：Object.freeze，冻结对象防改

```js
const config = Object.freeze({ host: "localhost", port: 8080 });
config.port = 9000;          // 静默失败（严格模式下抛错）
console.log(config.port);    // 8080
console.log(Object.isFrozen(config)); // true

// 注意：freeze 是浅的
const nested = Object.freeze({ db: { port: 5432 } });
nested.db.port = 5433;       // 可以改！内层没冻结
console.log(nested.db.port); // 5433
```

- 浅冻结：只锁第一层属性的增删改，嵌套对象要递归 freeze。
- 数组也能 freeze，之后 push 会失败。
- 适合常量配置、枚举表这类"定义完就不该动"的数据。
