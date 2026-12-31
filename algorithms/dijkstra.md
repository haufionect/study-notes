# 算法：Dijkstra，非负权图的最短路径

```python
import heapq

def dijkstra(graph, start):
    dist = {start: 0}
    pq = [(0, start)]
    while pq:
        d, u = heapq.heappop(pq)
        if d > dist.get(u, float("inf")):
            continue  # 过期条目，跳过
        for v, w in graph.get(u, []):
            nd = d + w
            if nd < dist.get(v, float("inf")):
                dist[v] = nd
                heapq.heappush(pq, (nd, v))
    return dist

g = {"A": [("B", 1), ("C", 4)], "B": [("C", 2)], "C": []}
print(dijkstra(g, "A"))  # {'A': 0, 'B': 1, 'C': 3}
```

- 前提：边权非负；有负权要用 Bellman-Ford。
- 堆里可能有同一节点的旧条目，弹出时和 dist 比一下跳过即可，不用删。
- 复杂度 O((V+E) log V)，地图导航、网络路由都是它。
