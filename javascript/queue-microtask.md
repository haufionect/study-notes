# JavaScript：queueMicrotask，排一个微任务

```js
console.log("1 sync");
setTimeout(() => console.log("4 timeout"), 0);
queueMicrotask(() => console.log("3 microtask"));
Promise.resolve().then(() => console.log("3.5 promise"));
console.log("2 sync");
// 输出顺序：1 sync, 2 sync, 3 microtask, 3.5 promise, 4 timeout
```

- 微任务在当前同步代码跑完后、下一个宏任务（setTimeout 等）之前执行。
- `queueMicrotask` 比 `Promise.resolve().then()` 更直白，不用造一个假 Promise。
- 微任务里再排微任务会一直优先执行，写死循环会饿死渲染和定时器。
