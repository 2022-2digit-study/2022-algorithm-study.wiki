
# 2042
> 세그먼트 트리라는 것을 모르고, 엥 골드 문제 치고 너무 쉽잖아 라고 생각했다.
> 이거 줄이면 한줄 되겠는데? 라고 생각했다.

```python
import sys

N, M, K = map(int, sys.stdin.readline().split())

nums = [int(sys.stdin.readline()) for _ in range(N)]

for _ in range(M + K):
    a, b, c = map(int, sys.stdin.readline().split())
    if a == 1:
        nums[b-1] = c
    else:
        print(sum(nums[b-1:c]))
```

<img width="947" alt="image" src="https://user-images.githubusercontent.com/59782504/169847266-00afe84a-8c91-4fd3-a521-e37b52b95cfc.png">

> 이걸 보기 전까진.

# Segment Tree
특수한 경우에 사용되는 특수 목적 트리이다.
각 노드는 구간별 합을 담고 있는 노드로 구성되며, 리프 노드끼리의 차이가 1이 넘지 않는 Balanced Tree이다. (Full Binary Tree는 아님)<br>
<br>
Segment Tree의 특징은 아래와 같다.

## 분할정복 (Devide and Conquer)
Segment Tree는 분할정복 알고리즘을 사용한다.
분할 정복이란 각 문제를 잘게 쪼개서 해결한 후 해답을 합치는 형식의 알고리즘이다.
Tree를 통한 대부분의 알고리즘이 DC이며, Tree가 Balanced Tree인 경우 대부분의 DC 알고리즘의 시간복잡도는 `O(n)`을 넘지 않는다는 장점이 있다.

## Leaf Node
Segment Tree에서 자식이 없는 노드(Leaf Node)들은 구간합을 구하고자 하는 기초 배열의 요소들로 채워지며, 이외의 값은 갖지 않는다는 특징이 있다.

## Parent Node
Segment Tree에서의 부모 노드(Parent Node)는 자식 노드의 합을 나타낸다.

## Root Node
Segment Tree에서의 뿌리노드(Root Node)는 총 구간 합을 의미한다. 즉 **기초 배열의 전체 합**이다.

---

# 구성도
위의 특징들을 토대로 배열 `[1,2,3,4,5,6,7,8]`의 Segment Tree의 구성도를 그리면 아래와 같이 나타낼 수 있다.

<img width="533" alt="image" src="https://user-images.githubusercontent.com/59782504/169819877-f064f471-e6f3-4c11-ac0a-bf42e70bacf2.png">

---
# 연산
## 구간합을 구하는 가장 효율적인 알고리즘?
연산을 설명하기 전에 확실히 해둘 것이 있다. <br>
<br>
우선 세그먼트 트리는 구간 합을 구하는 가장 빠른 알고리즘이 아니라는 점이다. 딕셔너리와 해싱을 이용해 합마다 인덱싱을 해놓으면 이론적으로 O(1)만에 구간합을 구할 수 있다.

```python
num_dict = {
    "0": 1,
    "1": 2,
    "2": 3,
    "3": 4,
    "4": 5,
    "6": 7,
    "7": 8,
    "0:1": 3,
    "1:2": 5,
    "2:3": 7,
    "3:4": 9,
   ...
}
```
간단하지만, 매우 치명적인 단점이 존재한다. 그리고 세그먼트 트리 역시, 단점이 존재하는 자료구조인 것을 알고 있어야 한다.

## 왜 써?
단순히 합에 대한 조회만 자주 일어난다면, 앞에 말한대로 합에 인덱싱을 해주는 것만으로 연산시간을 단축할 수 있다. <br>
하지만 데이터들의 많은 경우에서 수정과, 변경이 자주일어나는 상황이 많다.<br>
<br>
예를 들어 특정한 그룹별로 묶어서 구간 합을 구한다거나, 평균을 낸다거나 하는 경우가 바로 그런 것이다.<br>
마침 그룹에 속한 데이터가 변경이 자주 일어난다면, 세그먼트 트리가 답이 될 수 있다. <br>
<br>
세그먼트 트리는 이러한 변경 값에 대해 노드가 서로 연결됨으로써 최적의 시간에 구할 수 있다. 만약 해싱의 경우와 같이 인덱싱을 해두었다면, 수정한 노드를 찾고, 해당 노드가 포함된 인덱스를 찾는 과정에서 전체 인덱싱 된 합 노드를 뒤져야 할 것이다. ~~(끔찍하다.)~~<br>
<br>
자, 이제 왜 쓰는지 알았으니, ~~끔찍한~~ 구현에 대해 설명해보자

## Top Down/Bottom Up
트리의 연산, DC에 관한 연산을 설명할 때 Top-Down, Bottom-up에 대해 말하곤 한다. Bottom-up은 가장 작은 해 부터 큰해를 역산해가며 올라가는 알고리즘이고, Top-down은 큰 해를 분해해가며 작은해로써 정답을 완성하는 알고리즘이다.<br>
<br>
단, 학자에 따라 이를 구분하는 경계가 모호하기 때문에(연산의 종류에 따라 다름) 해당 위키에서는 따로 구분하진 않겠다. ~~(개인적으로는 인덱스를 구하는 과정이 메인이라고 생각하기 떄문에, 해당 알고리즘은 Top Down이라고 생각한다.)~~


## 생성 연산
생각해보자, 이 연산을 하기 위해서는 먼저 몇 가지의 결정이 필요하다
* 트리의 종류
> 본인은 Linked Structure Based Tree가 아닌, Array(≒ Vector) Based Binary Tree를 채택한다.

* 트리 크기 결정
> 기본적으로 배열은 고정된 크기가 필요하므로 크기를 계산해보자, **크기와 가장 밀접한 2의 제곱수의 로그를 취한 값을 2에 제곱하여 올림한 수를 채택하는 것**이 정확하나. 필자는 편의를 위해 입력 배열의 길이에 4를 곱한 값을 크기로 취하도록 하였다. (제곱만큼 올림을 하는 과정은 생각보다 간단하지 않다.)

* 인덱스 결정 및 트리배열 초기화

해당 트리의 가장 큰 문제점은 **리프노드의 시작점을 아무도 모른다**는 것이다. ~~(기가 막힌 수학 알고리즘이 존재하는지는 찾아보지 못했다.)~~ <br>
<br>
만약 리프노드들의 인덱스를 따로 저장하고 있다면 _(실제로 대다수의 트리들은 노드들을 따로 보관하는 배열을 멤버변수로 두는 경우가 많다.)_ Bottom-up 알고리즘을 구현하여 작은 해부터 큰 해로 합쳐가며 연산을 수행할 수 있다. <br>
<br>
그러나 지금과 같은 경우에서는 연산의 중간 과정은 미정인 상태로 내려가야 하며, 재귀적인 호출을 통해서 다시 반환값이 올라와야 하는 경우에서 실제 코드와, 이론에 혼동이 생길 수 있다.

<img width="666" alt="image" src="https://user-images.githubusercontent.com/59782504/169825309-e15650d7-1735-4b35-aa19-17d62a66847a.png">

위의 그림처럼 인덱스 탐색은 모르는 채로, 배열의 요소는 리프노드가 결정된 이후 시점에 결정되게 동작해야 한다.

이를 코드로 나타낸 것은 다음과 같다.
```python
def init(start, end, ti):
    print(f"{start} {end} {ti}")
    if start == end:
        trees[ti] = nodes[start - 1]
    else:
        mid = (start + end) // 2
        trees[ti] = init(start, mid, ti * 2) + init(mid + 1, end, ti * 2 + 1)
    return trees[ti]
```
start, end는 구간의 시작점과 끝점을 의미한다. leaf노드의 경우 start와 end가 같은 시점, 즉 `if start == end:`를 의미하며, 이외의 노드는 각 자식노드들의 구간합을 담고 있다.
```python
mid = (start + end) // 2
trees[ti] = init(start, mid, ti * 2) + init(mid + 1, end, ti * 2 + 1)
```


생성 코드는 구간합을 합쳐가며 아래로 탐색해가게 된다.<br>
실질적으로 `init`가 계속 재귀적으로 호출되고 있기 때문에, start와 end는 최종적으로 일치하게 되며, leaf노드에 도달하게 된다.<br>
여기서 미정인 것은 바로 트리의 인덱스인 `ti`이다.(어떤 인덱스가 어떤 범위를 갖는지 생성시점에 알 수 없다.)<br>
_(start와 end값은 직관적으로 알 수 있지 않은가?)_<br>
<br>
말했던 것처럼 주목할 점은 매개변수로 들어가는 `ti`인데, `ti`는 좌측 자식은 `* 2`를, 우측 자식은 `* 2 + 1`를 통해 값을 구한다.(각 자식노드를 초기화해주는 것이다.)<br>
즉 `trees[ti]`를 구하는 코드는 자신의 좌측 자식과 우측자식을 합친것을 의미한다는 것이다.<br>

## 합 연산
가장 중요한 연산이며, 어려운 연산이기도 하다. 특히 인덱스가 어렵다. 

그림으로 먼저 설명하도록 하자<br>
먼저 `1:4`까지의 합을 구한다고 생각해보자 _(여기서 `left:right`는 `left <= x <= right` 를 의미한다.)_<br>
<br>
가장 심플한 케이스이다. 이미 구해진 노드가 있다.

<img width="574" alt="image" src="https://user-images.githubusercontent.com/59782504/169830320-488aba38-3dfb-41d4-9cd3-9304f8acf5b5.png">

2번 인덱스의 노드가 이미 `1:4`의 구간합을 담고 있기 때문에 이를 반환하면 된다.<br>
그렇다면 `2:5`는 어떤가?<br>
<br>
그림에서 보아도 `2:5`를 따로 담고 있지 않다는 사실을 알 수 있다. 이 경우 우리는 각각의 합을 담고있는 노드를 구해야 한다.<br>
이 경우 `2:2`, `3:4`, `5:5`에 해당하는 노드들의 합을 더하면 간단하게 구할 수 있을 것이다. <br>

<img width="578" alt="image" src="https://user-images.githubusercontent.com/59782504/169830910-20f8c444-ccaf-4e8f-afb4-50033745ff1f.png">

이를 종합하여 조금 깊에 생각해보면 나타날 수 있는 케이스는 3가지의 경우로 좁혀볼 수 있다.

1. 구하려는 범위 안에 노드가 있는 경우
2. 구하려는 범위 밖에 노드가 있는 경우
3. 구하려는 노드가 범위에 겹쳐 있는 경우

1번의 경우 이미 범위 안에 노드가 있으므로 해당 노드를 반환하게 두면 된다.<br>
2번의 경우 범위 밖에 있으므로 합에 영향을 주지 않기 위해 0을 리턴한다.<br>
3번의 경우 노드범위에 겹쳐 있으므로, 둘로 나누어 각각 따로 범위 합을 구한다.<br>
<br>
이를 코드로 나타내면 다음과 같이 구할 수 있다.

```python
def segment_sum(start, end, left, right, ti):
    if end < left or start > right:  # 구하려는 범위 밖에 노드 범위가 위치
        return 0
    if start >= left and right >= end:  # 구하려는 범위 안에 노드 범위가 위치
        return trees[ti]
    # 범위에 겹쳐있음
    mid = (start + end) // 2
    return segment_sum(start, mid, left, right, ti * 2) + segment_sum(mid + 1, end, left, right, ti * 2 + 1)
```

## 갱신 연산
가장 간단한 연산이다.<br>
앞서 설명한 연산들 중 가장 중요한 것은 `start`, `end`의 인덱스가 변경되는 것이지, 기준점이 변화되는 것이 아니라는 것이다.<br>
각설하고, 갱신 연산은 갱신을 하려는 인덱스가 기준점이 되며, 부모 노드의 범위가 기준 노드의 인덱스를 포함하고 있는 경우 변화된 값을 반영시켜주면 된다.<br>
<br>
이를 코드로 나타내면 다음과 같다.

```python
def update_node(start, end, node, ti, dif):
    if start <= node <= end:
        trees[ti] += dif
        if start != end:  # 리프노드가 아닌 경우
            mid = (start + end) // 2
            update_node(start, mid, node, ti * 2, dif)
            update_node(mid + 1, end, node, ti * 2 + 1, dif)
```

# 정리
코드는 정말, 무심할 정도로 간단하나 인덱스의 흐름, Divide and conquer 과정을 코드로 나타내는 것이 매우 어렵다. 특히 인덱스 부분의 조정은 지속적으로 학습하여 익숙해지는 것이 무엇보다 중요하다고 생각이 들었다.<br>
