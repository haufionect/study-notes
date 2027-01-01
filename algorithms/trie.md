# 算法：Trie 字典树，前缀查找

```python
class Trie:
    def __init__(self):
        self.children = {}
        self.end = False

    def insert(self, word):
        node = self
        for ch in word:
            node = node.children.setdefault(ch, Trie())
        node.end = True

    def starts_with(self, prefix):
        node = self
        for ch in prefix:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return True

t = Trie()
for w in ["apple", "app", "banana"]:
    t.insert(w)
print(t.starts_with("app"))  # True
print(t.starts_with("apx"))  # False
```

- 每个节点是一个字符，公共前缀共享路径；查前缀的时间只和前缀长度有关，和词表大小无关。
- 搜索框自动补全、拼写检查、IP 路由最长前缀匹配，底层都是 Trie 的变体。
- `end` 标记区分"是完整单词"和"只是某个单词的前缀"（app 既是单词又是 apple 的前缀）。
