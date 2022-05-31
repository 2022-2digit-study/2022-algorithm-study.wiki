# Minimum Spanning Tree

굉장히 특히한 말이다. 실제로 우리 일상생활에서는 크게 쓰이진 않지만, 효율적인 연산, 트리 구조의 최대 효율을 내기 위해 해당 트리를 사용한다.
(그래프가 궁금하다면 이전 위키에서 설명 했던, [위상 정렬 포스팅](https://github.com/2022-2digit-study/2022-algorithm-study/wiki/%5BGiraffe%5D-Topology-Sort)을 보자

먼저 정의를 간단히 하면 특정 그래프 `G`를 구성하는 간선의 합이 최소인 트리이다.

### 엥? 그래프라며, 갑자기 왠 트리야?

그래프와 트리의 가장 큰 차이점이 무엇인지 아는가?

그것은 바로 사이클 여부이다. 사이클이 없이 정점으로 연결되어 있는 것은 트리이다. 

따라서 트리는 그래프의 부분집합 개념으로 보아도 좋다.

## 용도

굉장히 생소한 개념이지만, 생각보다 쓰고 있는 것은 많다.

전통적으로 선을 까는 작업에 굉장히 많이 이용되는데, Mininum Spanning Tree는 간선의 합이 최소임을 보장하기 때문에 미터당 많은 비용이 드는 전선을 최소한의 비용으로 연결하는 데 많이 사용되었다.


# 크루스칼 알고리즘

크루스칼이란 사람이 만들었기 때문에 그렇게 명명됐다.

앞서 설명한 것처럼 Minimum Spanning Tree 형태를 찾아내는 알고리즘이다. 

해당 알고리즘을 거친 Tree형태의 데이터는 비용이 최소임을 보장한다.

비슷한 알고리즘을 Prim 알고리즘이 있으나, 만들어진 트리형태의 결과물이 동일하지 않음을 명심하여야 한다.

알고리즘 자체는 매우 간단하다.

1. 데이터를 트리 형태로 만든다

2. 정점 연결하는 간선을 비용을 기준으로 오름차순으로 정렬한다.
3. 적은 비용을 가진 간선 순으로 간선이 연결하는 노드를 기준으로 트리를 합친다.

   3-1. 이 때 사이클이 발생할 경우 해당 간선을 버린다.

이렇게 하면 Minimum Spanning Tree를 구할 수 있다.
이제 위 순서에 맞게 코드를 구현해 보자

## 구현

### 0. 필요한 자료구조 구현 (Edge, UnionFind)
#### UnionFind

합치기 좋은 트리로 만들기 위해 트리를 구성하는 자료구조를 유니온 파인드로 만든다.

```python
class UnionFind:
    def __init__(self, size):
        self.parent = [i for i in range(size)]

    def find(self, elem, with_initialize: bool = False):
        if self.parent[elem] == elem:
            return elem
        elem_parent = self.find(self.parent[elem])
        if with_initialize:
            self.parent[elem] = elem_parent
        return elem_parent

    def union(self, elem1, elem2):
        elem1_parent = self.find(elem1, True)
        elem2_parent = self.find(elem2, True)
        if elem1_parent > elem2_parent:
            self.parent[elem1_parent] = elem2_parent
        elif elem1_parent < elem2_parent:
            self.parent[elem2_parent] = elem1_parent
```

#### Edge

간선을 구성하는 기본적인 자료구조이다.
정렬 함수(`sort()`)를 사용하기 위해 미만 연산자를 오버로딩한다.

```python
class Edge:
    def __init__(self, src, dst, cost):
        self.src = src
        self.dst = dst
        self.cost = cost

    def __lt__(self, edge):
        return self.cost < edge.cost
```

### 1. 데이터를 트리 형태로 만든다

실제로는 단순히 유니온 파인드 자료구조를 크기에 맞게 초기화한다.

```python
# 1. 모든 노드를 트리로 만들기
uf = UnionFind(N + 1)
```

### 2. 데이터를 연결하는 간선을 비용을 기준으로 오름차순으로 정렬한다.

```python
# 2. 정점을 연결하는 간선을 비용 기준으로 오름차순 정렬하기
edges = []
for _ in range(M):
    a, b, c = map(int, sys.stdin.readline().split())
    edges.append(Edge(a, b, c))
edges.sort()
```

### 3. 적은 비용을 가진 간선 순으로 간선이 연결하는 노드를 기준으로 트리를 합친다.
```python
# 3. 적은 비용을 가진 간선 순으로 간선을 연결하는 노드를 기준으로 트리를 합침
for edge in edges:
    if uf.find(edge.src) != uf.find(edge.dst):
        uf.union(edge.src, edge.dst)
        answer += edge.cost
```

#### 3-1. 이 때 사이클이 발생할 경우 해당 간선을 버린다.

```python
    # 3-1: 사이클이 발생할 경우 해당 간선을 버린다.
    else:
        continue
```

## 전체 구현 코드
```python
# (BOJ-1922) 네트워크 연결: https://www.acmicpc.net/problem/1922

import sys


class Edge:
    def __init__(self, src, dst, cost):
        self.src = src
        self.dst = dst
        self.cost = cost

    def __lt__(self, edge):
        return self.cost < edge.cost


class UnionFind:
    def __init__(self, size):
        self.parent = [i for i in range(size)]

    def find(self, elem, with_initialize: bool = False):
        if self.parent[elem] == elem:
            return elem
        elem_parent = self.find(self.parent[elem])
        if with_initialize:
            self.parent[elem] = elem_parent
        return elem_parent

    def union(self, elem1, elem2):
        elem1_parent = self.find(elem1, True)
        elem2_parent = self.find(elem2, True)
        if elem1_parent > elem2_parent:
            self.parent[elem1_parent] = elem2_parent
        elif elem1_parent < elem2_parent:
            self.parent[elem2_parent] = elem1_parent


N = int(sys.stdin.readline())
M = int(sys.stdin.readline())

# 1. 모든 노드를 트리로 만들기
uf = UnionFind(N + 1)

# 2. 정점을 연결하는 간선을 비용 기준으로 오름차순 정렬하기
edges = []
for _ in range(M):
    a, b, c = map(int, sys.stdin.readline().split())
    edges.append(Edge(a, b, c))
edges.sort()

answer = 0

# 3. 적은 비용을 가진 간선 순으로 간선을 연결하는 노드를 기준으로 트리를 합침
for edge in edges:
    if uf.find(edge.src) != uf.find(edge.dst):
        uf.union(edge.src, edge.dst)
        answer += edge.cost
    # 3-1: 사이클이 발생할 경우 해당 간선을 버린다.
    else:
        continue
print(answer)
```

---
## Reference
BOJ-1922(네트워크 연결): https://www.acmicpc.net/problem/1922

과거의 나: https://github.com/YangTaeyoung/Algorithm/blob/master/Kruskal-Algorithm/main.cpp
