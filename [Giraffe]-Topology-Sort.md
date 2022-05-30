과거의 나는 놀랍게도 이 문제를 풀었다.
그 때는 그래프가 귀엽게 느껴졌는데... 너무 오랜 시간이 지난 탓일까

---

# 위상 정렬
각설하고, 일반적인 정렬과는 다르게 위상 정렬은 값들이 주어지는 것이 아니다. 정확히는 순서가 주어진다.

만약 `A`, `B`, `C` 3개의 작업이 있다고 하자. 이 중 `A`는 `B`보다 빨리 해야 하며, `C`는 `B`보다 먼저 해야한다고 생각해보자.

그럼 순서도는 다음과 같이 그릴 수 있다.

<img width="200" alt="image" src="https://user-images.githubusercontent.com/59782504/171008638-46a36849-0ea9-4397-81b2-c59cf2e5dfbe.png">

각 우선 순위만 조합해 보았을 뿐인데, 우리는 어떤 것이 우선순위가 가장 높은 작업인지 알고 있다. 바로 `C`이다.

이처럼 순서, 혹은 비교를 통해 자료를 정렬하는 알고리즘을 우리는 위상정렬이라고 한다.

## 어떻게 알았을까?

단지 순서, 즉 우선순위의 비교 값만 주어졌을 뿐이다. 근데 우리는 어떻게 알았을까?

그것은 우리가 정렬을 할 때 가장 중요한 연산이 `비교연산`이기 때문이다.

우리가 정렬을 할 때 비교연산을 하는 이유는 값들의 순서를 알기 위해서이다. 

값을 통해 순서를 알았듯이, 순서를 알고 있으면 값은 모를지언정, 값의 우위는 정할 수 있다. 바로 이것이 위상정렬의 기본 아이디어이다.

## 어떻게 정렬할까?

순서가 주어졌다고 해서 일반적으로 수행하는 삽입정렬과 같은 알고리즘을 사용하려 한다면 큰 오산일 수 있다. 

왜냐하면 비교값으로 삽입정렬에 필요한 만큼의 순서가 보장되지 않는 이상, 우리는 우위를 알아낼 수 없다. 즉, 일반적인 정렬 알고리즘에 필요한 **정보량이 부족한 것**이다.

따라서, 더욱 효율적인 알고리즘이 필요하다.

## 그래프

위상정렬을 할 때에는 그래프가 사용된다. 그래프는 앞에서 그렸던 사진에서 `A`, `B`, `C`는 각 정점(`vertex`), 화살표로 노드를 있는 선은 간선(`edge`)이라고 표현한다.

그렇다면, 시작점을 가장 먼저 수행되는 정점, 즉 우선순위가 가장 낮은 정점은 무엇일까?

"딱" 봐도, `C`이다. 왜일까? 우리는 저 그래프를 보고 어떤 것이 가장 우선순위가 높다고 판단할 수 있었을까? 바로 가르키는 화살표의 개수이다.

그래프에서는 정점을 가르키는 화살표의 개수를 진입 차수(`degree`)라고 한다. 위에서 설명한 바와 같이 위상 정렬은 진입차수가 낮은 노드들을 기준으로 정렬을 진행한다.

### 그렇다면 다음 노드가 `B`인 것을 어떻게 아는가? 

`C`가 단순하게 가르키고 있으니까? 물론 그럴 수 있지만, 조금 더 컴퓨터 공학스럽게 생각해보자. 

`B`를 결정하는 시점에는 `C`는 이미 찾았기에 쓸모 없어 버렸다고 생각한다면, `C`의 간선을 배제했을 때, `B`의 진입차수는 `0`이 된다. 새로운 우선순위가 높은 노드, `B`가 탄생한 것이다.

<img width="300" alt="image" src="https://user-images.githubusercontent.com/59782504/171013722-ef645b87-eb22-4810-8e5f-7ae0e3e2a9cb.png">

### 사이클 (Cycle)
사이클은 보통 주기, n바퀴 와 같은 순환을 뜻하는 말이다.

그래프에서의 Cycle 역시 마찬가지이며 대표적인 상황은 아래와 같다.

<img width="215" alt="image" src="https://user-images.githubusercontent.com/59782504/171015727-8aeee231-56e7-4101-b222-4dd861d91198.png">

자, 이제 만약 사이클이 발생을 때는 위상정렬이 어떻게 이루어질까? 정답은 알 수 없다이다. 이는 머릿속으로 생각해보면 복잡해서 이해하기 어려운데, 말로 해보면 쉽다.

자 이제 아래 문장을 보고 어떤 일이 우선순위가 높은지 판단해 보라

> _"`A`는 `C`보다 빨리 되어야 하며, `C`는 `B`보다 빨라야 하며, `B`는 `A`보다 빨라야 한다."_

이처럼 위상정렬 대상 그래프에 사이클이 생겼을 경우에는 어떤 것이 우선순위가 높은 것인지 판단할 수 없다.

### 연결된 정점의 차수가 같을 때

아래와 같은 그래프는 사이클은 아니다. 그런데 우선 순위가 가장 높은 `A`를 처리하고 나면 문제가 생긴다. `B`, `C`의 우선순위가 같은 것이다.


<img width="315" alt="image" src="https://user-images.githubusercontent.com/59782504/171016870-91516ca1-d044-4148-9aa6-1596b198b75d.png">


`D`는 `B`와 `C`가 명백히 끝나고 해야 하는 일이기 때문에, `D`는 고려사항이 없다. 이 때 우리는 이렇게 생각할 것이다.

> _'아 `B`, `C` 중에 손에 잡히는 일 먼저 해야겠다'_

합리적인 사람은 `B`와 `C`를 내 머릿속 `할 일 리스트`에 넣어놓고, 일을 처리할 것이다. 여기서 컴퓨터 공학에서의 `할 일 리스트`는, 큐나 혹은 스택으로 구현하는 경우가 대부분이다. 

## 위상 정렬 알고리즘

### 1-1. 그래프의 생성

위상 정렬을 수행하기 위해서는 그래프를 생성해야 한다. 그래프는 인접행렬(Adjacent Matrix), 인접 리스트(Adjacent List) 두 가지 방식이 있으나, 편의상 인접 리스트 방식을 따르기로 한다. 또한 차수(`degree`)를 계산하는 것이 상당히 번거롭기 떄문에, 이를 담기 위해 따로 배열을 생성하도록 한다.
```python
adjacent_nodes = [list() for _ in range(N + 1)]
in_degree = [0] * (N + 1)
```

그리고 각 정점과 간선에 대한 정보를 입력 받는다.

### 1-2. 초기화

```python
for _ in range(M):
    A, B = map(int, sys.stdin.readline().split())
    adjacent_nodes[A].append(B)
    in_degree[B] += 1
```
> 백준 2252번 문제 조건 상 우선순위가 높은 개체가 `A`, `B` 중 `B`이기 떄문에, `A`의 인접 리스트에 `B`의 정보를 담고 `B`의 차수를 `1` 증가시킨다.

### 2. 차수가 `0`인 노드를 찾고 큐에 넣기

```python
# 초기 큐 형성: 진입차수 0 찾기
for student_i in range(1, N+1):
    if in_degree[student_i] == 0:
        queue.append(student_i)
```
### 2-1. 사이클이 감지되었으면, 답이 없다
```python
# 노답인경우
if not queue:
    print("답 없음")
    break
```
### 3. 할 일 하고, 방금 한 일과 연결된 정점의 진입차수 1 낮추기 
```python
# 할 일 하기
front = queue[0]
queue.pop(0)
result.append(front)
# 연결된 정점의 진입차수 1 낮추기
for j in range(len(adjacent_nodes[front])):
    y = adjacent_nodes[front][j]
    in_degree[y] -= 1
```

이 때 새롭게 진입차수가 `0`이 된 할 일(우선순위가 높은 할 일)은 우선순위 리스트에 담는다.

```python
    if not in_degree[y]:
        queue.append(y)
```

## 전체 코드

위 과정을 거쳐 완성된 코드는 다음과 같다.

```python
import sys

N, M = map(int, sys.stdin.readline().split())
adjacent_nodes = [list() for _ in range(N + 1)]
in_degree = [0] * (N + 1)
result = list()
queue = list()

# 초기화
for _ in range(M):
    A, B = map(int, sys.stdin.readline().split())
    adjacent_nodes[A].append(B)
    in_degree[B] += 1

# 초기 큐 형성: 진입차수 0
for student_i in range(1, N+1):
    if in_degree[student_i] == 0:
        queue.append(student_i)

# 노답인경우
for i in range(N):
    if not queue:
        print("답 없음")
        break
    # 유답인 경우
    front = queue[0]
    queue.pop(0)
    result.append(front)

    for j in range(len(adjacent_nodes[front])):
        y = adjacent_nodes[front][j]
        in_degree[y] -= 1
        if not in_degree[y]:
            queue.append(y)
if len(result) == N:
    for res in result:
        print(res)
```

---
## Reference
"줄 세우기" 문제(BOJ-2252): [https://www.acmicpc.net/problem/2252](https://www.acmicpc.net/problem/2252)

과거의 나: [https://github.com/YangTaeyoung/Algorithm/tree/master/TopologySort](https://github.com/YangTaeyoung/Algorithm/tree/master/TopologySort)