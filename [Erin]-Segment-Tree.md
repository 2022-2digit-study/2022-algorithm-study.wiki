# 2042

solved.ac 기준 골드1에 해당하는 문제여서 쉽지 않겠거니 생각했었는데 내가 모르는 세그먼트 트리 문제였다. 

세그먼트 트리에 대해 적어보겠다. 



## Segment Tree

세그먼트 트리는 말그대로 구간(segment)에 대한 것들을 처리할 때 사용할 수 있는 특수한 트리이다.

이진트리의 형태를 하고 있으며 구간합을 구하는 가장 빠른 구조이다.(시간복잡도: O(logN))



그리고 세그먼트 트리의 리프 노드와 리프 노드가 아닌 다른 노드는 다음과 같은 의미를 가진다.

- 리프 노드: 배열의 수 자체
- 다른 노드: 왼쪽 자식과 오른쪽 자식의 합



또한 어떤 노드의 번호가 x라고 할때 자식 노드의 번호는 다음과 같다.

- 왼쪽 자식 노드 번호: 2 * x
- 오른쪽 자식 노드 번호: 2 * x + 1



![seg](https://user-images.githubusercontent.com/55227276/170446128-759dad83-ce81-4392-ac5d-56971ff8a80d.png)

> 왼쪽은 배열의 합
>
> 오른쪽은 노드 번호



## 구현하기

### 트리 초기화 및 생성

세그먼트 트리의 크기를 구하는 방법은 다음과 같다.

배열의 크기를 N이라고 할 때, 트리의 크기는 **(N보다 큰 가장 작은 제곱수) * 2** 로 정한다.

이는 배열의 크기에 4를 곱한 것과 근사한 값을 가지므로 배열의 크기에 4를 곱하여 tree를 초기화한다.

```python
tree = [0] * (len(arr) * 4)
```

트리를 초기화했다면 입력에 맞도록 트리를 생성해야한다.

이 때, 재귀적인 방법을 사용하여 트리를 생성하는데

위에 설명한 바와 같이 리프 노드라면 해당 값이 들어가게 되고(start == end인 경우)

리프 노드가 아닌 다른 노드라면 왼쪽 자식과 오른쪽 자식의 합으로 표현되어야한다.

이 때 왼쪽 자식의 노드번호는 `노드번호 * 2`, 오른쪽 자식의 노드번호는 `노드번호 * 2 + 1` 로 정해주며

왼쪽 자식의 end값과 오른쪽 자식의 start값은 `(start + end) // 2`가 된다.

```python
def init_tree(node, start, end):
    if start == end:  # 리프노드
        tree[node] = arr[start]
        return tree[node]
    else:  # 리프노드가 아닐 경우
        tree[node] = init_tree(node * 2, start, (start + end) // 2)   # 왼쪽 자식
        				+ init_tree(node * 2 + 1, (start + end) // 2 + 1, end)  #  오른쪽 자식
        return tree[node]
```

이렇게하면 트리를 초기화하고 생성할 수 있다.



### 구간합을 구하는 함수

트리가 생성되었다면 본래의 목적인 구간합을 구해야하는데,  

먼저 구간이 범위를 벗어나는 경우와 구간이 범위를 모두 포함하는 경우에 대해 예외처리를 해준다.  

그리고 두 경우에 포함되지 않을 경우 이진트리이므로 `(start + end) // 2`를 기준으로 구간합을 찾아간다.  

```python
def subSum(node, start, end, left, right):
    if left > end or right < start:
        return 0

    if left <= start and end <= right:
        return tree[node]

    return subSum(node * 2, start, (start + end) // 2, left, right) 
			+ subSum(node * 2 + 1, (start + end) // 2 + 1, end, left, right)
```

이렇게 재귀적으로 구간의 `left`와 `right`가 `(start + end) // 2`로 줄어든 값과 만날 때까지  

즉, 정해진 구간만큼을 모두 합할 수 있게 된다.  



### 원소 값을 수정하는 함수

원소 값을 수정해야하는 경우 수정할 노드의 인덱스와 `(수정 전 값) - (수정할 값)`이 필요한데,  

이런 값의 차이가 필요한 이유는 트리의 각 노드가 구간합으로 되어있기 때문에 단순한 값 대체를 할 수 없기 때문이다.  

따라서 인덱스가 포함된 구간합을 모두 찾아서 변경하려는 값의 차이만큼 연산을 해줘야 한다.   

인덱스를 찾는 방법은 구간합에서 인덱스를 구하는 것과 같은 방식으로 `(start + end) // 2`로 아래로 내려가면서 범위를 좁혀가며 인덱스가 포함된 구간을 모두 찾는다.  

```python
def update(node, start, end, index, diff):
    if index < start or index > end:
        return

    tree[node] += diff

    if start != end:
        update(node * 2, start, (start + end) // 2, index, diff)
        update(node * 2 + 1, (start + end) // 2 + 1, end, index, diff)
    return
```



## Reference

- https://www.acmicpc.net/blog/view/9
- https://velog.io/@kimdukbae/%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0-%EC%84%B8%EA%B7%B8%EB%A8%BC%ED%8A%B8-%ED%8A%B8%EB%A6%AC-Segment-Tree

