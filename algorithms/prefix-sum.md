# 算法：前缀和，区间求和 O(1)

```python
nums = [3, 1, 4, 1, 5, 9]
# prefix[i] = 前 i 个元素之和，prefix[0] = 0
prefix = [0]
for n in nums:
    prefix.append(prefix[-1] + n)

def range_sum(l, r):  # 求 nums[l..r]（含两端）
    return prefix[r + 1] - prefix[l]

print(range_sum(1, 3))  # 1+4+1 = 6
print(range_sum(0, 5))  # 23
```

- 预处理 O(n)，之后任意区间和都是两次查表相减，O(1)。
- prefix 多留一个 0 是为了让 l=0 时公式不用特判。
- 变体很多：二维前缀和求子矩阵和、前缀和+哈希表数"和为 k 的子数组"个数。
- 数组频繁修改时前缀和失效，那是树状数组/线段树的地盘。
