# 11266

문제 이름인 `단절점` 그 자체가 나에게 큰 거부감을 주었다.  

얼핏 봐도 생소한~~(어려운)~~ 이름이었다.. 



## 단절점

단절점의 정의는 문제에도 나와있었다.  

단절점이란 그 정점을 제거했을 때, 그래프가 두 개 또는 그 이상으로 나누어지는 정점을 말한다.  

쭉 연결된 그래프는 하나의 컴포넌트로 되어있는 것인데 그래프가 잘려서 컴포넌트가 2개 이상으로 변경되도록 하는 것이 바로 단절점이다.  



### 단절점을 찾는 방법

단절점을 찾으려면 우선 단절점이 가지는 특징을 알아야한다.  

어떤 정점 A에서 연결된 모든 정점들 중 **두 정점들 간에 정점 A를 거치지 않고 갈 수 있는 우회경로가 존재하지 않는 경우** 정점 A를 단절점이라고 할 수 있다.  

![Articulation Point](https://user-images.githubusercontent.com/55227276/172702123-b8a4a6bf-ee22-43b9-af78-211d1b3b472f.PNG)

>빨간 정점이 단절점이며, 초록 정점은 단절점과 연결된 정점임
>
>최하단 초록 정점에서 우측 상단 초록 정점으로 단절점을 거치지 않고 갈 수 있는 경로가 존재하지 않음



### 단절점 찾기 구현 방법

그렇다면 방금 알아본 단절점의 특성을 어떻게 구현할 수 있을까?  

DFS 알고리즘을 사용하여 구현할 수 있다.  

~~(DFS에게 여러모로 뒤통수...)~~

현재 탐색하고 있는 정점 A에서 A를 탐색하는 시점에 이미 탐색된 정점에서 탐색되지 않은 정점으로 가는 경로가 없는 경우 정점 A가 단절점이라고 할 수 있다.  

구체적으로 다음과 같이 구현할 수 있다. 

1. DFS에서 탐색되는 순서대로 번호를 매기고
2. 탐색이 안된 정점에서 DFS를 탐색하여 나오는 정점 중 가장 작은 번호와 나의 번호 비교
3. 크거나 같다면 단절점
4. 단, 루트가 되는 정점은 자식이 2이상일 경우 단절점으로 체크



## 구현하기

단절점 찾기 구현방법대로 DFS를 쪼개보겠다.  

1. 먼저 탐색되는 정점에 정적 변수 `node_cnt`로 번호를 매겨준다.

이 때 child 값도 초기화해준다.

```python
node_cnt = 0

def DFS(curr_node, is_root):
    global node_cnt
    node_cnt += 1
    discover[curr_node] = node_cnt

    node_disc = discover[curr_node]
    child = 0
```

2. 탐색이 안된 정점에서 DFS를 탐색하여 나오는 정점 중 가장 작은 번호와 나의 번호 비교한다.

현재 노드와 연결된 노드 중에서 `discover`가 0인(탐색되지 않은) 정점일 경우  

`child`를 추가해주고(나중에 루트 예외처리를 위해)

다시 DFS로 `min_disc`(가장 작은 번호의 정점)를 찾아주고   

```python
	for next_node in graph[curr_node]:
        if discover[next_node] == 0:
            child += 1

            min_disc = DFS(next_node, 0)
```

3. 현재 노드의 번호보다 `min_disc`가 크거나 같으면 단절점으로 추가한다.

단절점 여부와 관계없이 현재 노드의 번호를 `min_disc`와 비교하여 작은 것으로 바꾸어 저장한다.  

추가적으로 이미 탐색한 노드일경우에도 현재 노드의 번호를 이미 탐색한 노드의 번호와 비교하여 작은 것으로 저장한다.(이미 탐색한 노드는 또 가장 작은 번호를 가지고 있을 것이므로)

```python
			if not is_root and min_disc >= discover[curr_node]:
                cut[curr_node] = 1

            node_disc = min(node_disc, min_disc)

        else:
            node_disc = min(node_disc, discover[next_node])
```

4. 루트노드이면서 자식노드가 1개 초과이면 단절점으로 추가한다.

```python
    if is_root and child > 1:
        cut[curr_node] = 1
```



## 짧은 후기

이름은 매우 거부감이 들었지만, 특징을 알고나서 하나하나 구현해가니 생각보다 어렵지 않았다.  

단절선 문제도 있던데.. 한 번 봐야할까?

  

## Reference

- https://jason9319.tistory.com/119
- https://velog.io/@leehe228/boj11266