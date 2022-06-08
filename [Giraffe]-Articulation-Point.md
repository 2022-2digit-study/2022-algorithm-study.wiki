# Connected Component

<img width="312" alt="image" src="https://user-images.githubusercontent.com/59782504/172616549-bd87bc1b-cd3a-4f41-9b7c-013856958b3e.png">

이름과 같이 그래프가 서로 연결되어 있는 형태를 뜻한다. 

위 그림에서는 연결되어 있는 `1, 2`와 `3, 4, 5`가 각각 `A`, `B` 두 개의 Connected Component에 속한다고 볼 수 있다.


# 단절점 (Articulation Point)
그래프 자료구조를 활용한 알고리즘으로 한 그래프의 특정 노드를 제거했을 때 Connected Component가 두개로 쪼개어 진다면 해당 노드를 `단절점`이라고 한다.

## 구현 방식

### 브루트 포스
가장 흔한 알고리즘을 선택한다면, 브루트 포스가 있을 것이다. 무작위 정점을 골라서 실제 그래프에서 정점을 제거한 뒤, 다른 정점에서 DFS등과 같은 탐색 알고리즘을 썼을 때 그래프가 서로 같은 지 확인하는 것이다.
정점의 개수를 `V`, 간선의 개수를 `E`로 한다면 해당 방식으로 구현하는 것은 대충 생각해봐도
`O(O(DFS) * V)`인데 DFS의 시간 복잡도는 일반적으로 `O(V+E)` 로 알려져 있으므로 `O((V+E) * V)`로 시간복잡도가 좋지 않은 편임을 알 수 있다.

백준 11246번의 문제에서는 `1 < V < 10000`,  `1 < E < 100000` 이므로 최악의 경우 `1100000000회`의 연산이 필요함을 알 수 있다. (물론 시간초과가 나겠지만)

### DST(DFS Spanning Tree)

Spanning Tree는 그래프에서 사이클이 형성되지 않은 그래프를 뜻한다. 일반적으로 DFS의 경우 한번 방문한 노드를 다시 방문하지 않으므로 사이클이 발생하지 않는데, 해당 순서대로 간선을 그려  그래프를 만든 것이 DST(DFS Spanning Tree)라고 한다.

굉장한 장점이 있는 것은 아니지만, 어떤 정점이 먼저 방문하는지에 대한 순서에 대한 정보를 얻을 수 있으며, 해당 구조는 `V > E` 를 보장하므로 간선의 개수가 적어져 조금 더 직관적으로 그래프를 볼 수 있는 것이 장점이다. 

이를 언급한 까닭은 적어도 해당 알고리즘에서는 DST가 굉장한 효과를 보이는 알고리즘이기 때문인데, 바로 방문 순서를 통한 단절점 찾기이다.

먼저 단절점을 찾아내기 위해선 어떤 조건이 필요할까? 아래의 그래프를 보자

<img width="363" alt="image" src="https://user-images.githubusercontent.com/59782504/172619279-316b0ece-bd90-4731-be4a-c8a4f27f28e4.png">



먼저 `1`번 노드이다. `1`번 노드가 없다면, `(4, 5), (2, 3, 6, 7)`로 각 두개의 Connected Component를 얻을 수 있을 것이다. 이렇게 두 개로 그래프가 나누어 질때 1번을 단절점이라 한다. 다만 간선의 개수가 많아 조금 혼잡스러으므로 위에서 언급했던 DST를 그려보자 

<img width="391" alt="image" src="https://user-images.githubusercontent.com/59782504/172620054-33e944ef-23a9-47e3-91dc-561233c75449.png">

파란 글씨는 방문 순서이며 빨간 점선은 기존의 간선 중 지워진 간선을 그린 것이다.

파란 글씨와 간선을 보면 조금 특징적인 것을 볼 수 있는데, 바로 아래와 같은 조건이다.

> _"특정 노드보다 순서가 높은 자손노드의 경우 우회로를 통해 이전 순서로 돌아올 수 없다면 단절점이다."_

지금은 해당 조건을 새웠는데 사실 이를 이해하는 것은 코드를 보며 해도 늦지 않다. 그냥 먼저 해당 조건이 맞는지 확인해보자

**먼저 `6`번노드를 보자.**

`6`번 노드의 이전 순서를 가진 노드는 `1, 4, 5`번 노드이며, 이후 순서를 가진 노드는 `7, 2, 3`번 노드이다. 여기사 `7, 2, 3`번 노드는 `1, 4, 5`로 가는 간선이 존재하지 않으므로 단절점이라 볼 수 있다.
`7`번도 마찬가지이다. 순서가 더 높은 자손노드 `2, 3` 번 노드는 `6, 1, 4, 5` 번으로 갈 우회로를 갖고 있지 않다.

**그럼 단절점이 아닌 `4`번노드를 보자.**

`4`번노드보다 순서가 큰 자손노드는 3번째로 방문하게 되는 `5`번 노드이다. 5번 노드는 이전 순서인 `1`번 노드로 돌아갈 수 있으므로, 이는 단절점이 아니며, 실제 그래프를 확인해도 아님을 알 수 있다.

한 노드를 빼고는 이전노드가 존재하여 위와 같은 조건을 적용할 수 있지만 DST에서 한 노드는 이전 노드가 존재하지 않는다. 바로 루트 노드였던 `1`번 노드이다. 

루트 노드도 바로 조건 부터 주자면

> _"방문 하지 않은 자손 노드가 `2`개이상 있다면 루트노드는 단절점이다."_

조금 어려울 수 있으나 단순한 얘기이다. `1`번 루트노드부터 DFS가 `4`번을 먼저 가면 `4`번은 `5`번을 연쇄적으로 호출하고 종료한다. 이후 `1`번의 방문하지 않은 자손노드는 `6`번이 있어서 한번 더 DFS를 호출할 수 있으므로 `1`번은 단절점이다.

반대로 `4`번이 루트노드였다면 `5`번이 호출 된 후 `5`번은 연쇄적으로 `1`번을 호출하기 때문에 `4`번 루트노드는 아무 자손 노드도 DFS를 호출할 수 없다. 따라서 단절점이 아니다.

**이처럼 방문 하지 않은 자손 노드의 의미는 루트노드가 가진 자손노드의 DFS 호출 수 였던 것이다.**

## 알고리즘

1. Graph를 DST로 바꾸는 로직이 필요하다.
2. DST에서 특정 노드보다 순서가 높은 자손노드의 경우 우회로를 통해 이전 순서로 돌아올 수 있는지를 체크해야 한다.
> 해당 DFS는 재귀적으로 호출해가며 DST를 만들면서 바로 답을 찾는 알고리즘이다. 따라서 모든 자손노드를 한 지점에서 체크하기 보다는 재귀적으로 현재 정점에서의 자손노드가 가진 최소 순서를 반환하도록 만들 것이다. 그렇게 DFS가 반환한 최소순서는 순서가 큰 자손노드가 갈 수 있는 최소순서를 담고 있으므로, 현 노드의 순서와 비교해서 현노드의 순서가 더 작을 경우 단절점으로 인식하여 추가할 것이다.
3. 루트를 검사하여 자손 노드가 있는지를 확인한다.

## 구현
1. Graph를 DST로 바꾸는 로직이 필요하다.
```python
def dfs(node, is_root=False):
    global dfs_order
    dfs_orders[node] = dfs_order  # Spanning Tree 생성
    min_order = dfs_orders[node]  # 자손 노드 중 가장 빠른 순서가 담김
```

2. DST에서 특정 노드보다 순서가 높은 자손노드의 경우 우회로를 통해 이전 순서로 돌아올 수 있는지를 체크해야 한다.
```python
    for adj_node in graph[node]:
        if dfs_orders[adj_node] > 0:  # 방문한 노드의 경우
            # 자식노드가 갈 수 있는 노드 중 최소 순서를 저장만 함
            min_order = min(dfs_orders[adj_node], min_order)
            continue

        # 방문하지 않은 노드의 경우
        deg += 1
        # 자손 노드가 갈 수 있는 가장 빠른 순서를 찾아 저장
        result = dfs(adj_node)

        # 루트 노드가 아니면서 자손 노드 중 node의 순서보다 더 빠른 순서를 가진 노드가 없는 경우
        if not is_root and dfs_orders[node] <= result:
            # 단절점 추가
            answer.add(node)
```

3. 루트를 검사하여 자손 노드가 있는지를 확인한다.
```python
    # 루트이면서 방문하지 않은 루트의 차수가 2이상인 경우 단절점
    if is_root and deg > 1:
        answer.add(node)
```

## Full Code
```python
# (BOJ - 11266) 단절점: https://www.acmicpc.net/problem/11266
import sys

sys.setrecursionlimit(100000)
V, E = map(int, sys.stdin.readline().split())

# Target Graph
graph = [[] for _ in range(V + 1)]

# DFS Spanning Tree
dfs_orders = [0] * (V + 1)

# 방문 순서를 저장할 변수
dfs_order = 1

# 단절점 집합(중복 제거용)
answer = set()


# 그래프 초기화 함수
def init(graph, edge_num):
    for _ in range(edge_num):
        src, dst = map(int, sys.stdin.readline().split())
        graph[src].append(dst)
        graph[dst].append(src)


# DFS 함수
def dfs(node, is_root=False):
    global dfs_order
    dfs_orders[node] = dfs_order  # Spanning Tree 생성
    min_order = dfs_orders[node]  # 자손 노드 중 가장 빠른 순서가 담김
    dfs_order += 1
    deg = 0  # 방문하지 않은 노드의 차수 (루트 구분용)

    for adj_node in graph[node]:
        if dfs_orders[adj_node] > 0:  # 방문한 노드의 경우
            # 자식노드가 갈 수 있는 노드 중 최소 순서를 저장만 함
            min_order = min(dfs_orders[adj_node], min_order)
            continue

        # 방문하지 않은 노드의 경우
        deg += 1
        # 자손 노드가 갈 수 있는 가장 빠른 순서를 찾아 저장
        result = dfs(adj_node)

        # 루트 노드가 아니면서 자손 노드 중 node의 순서보다 더 빠른 순서를 가진 노드가 없는 경우
        if not is_root and dfs_orders[node] <= result:
            # 단절점 추가
            answer.add(node)
        # 최소 노드에는 가장 방문 순서가 빠른 노드의 순서를 저장
        min_order = min(min_order, result)

    # 루트이면서 방문하지 않은 루트의 차수가 2이상인 경우 단절점
    if is_root and deg > 1:
        answer.add(node)
    return min_order


# 그래프 초기화
init(graph, E)

# 단절점 찾기
for node in range(1, V + 1):
    if dfs_orders[node] == 0:
        dfs(node, True)

answer = list(answer)
answer.sort()

print(len(answer))
print(" ".join(map(str, answer)))

```
# Reference
https://4legs-study.tistory.com/99#recentComments

https://www.youtube.com/watch?v=H_Cg3-rv7RU
