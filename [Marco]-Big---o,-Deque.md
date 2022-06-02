

# Big - O, Deque

* 프로그래머스 스택/큐: 프린터
- https://programmers.co.kr/learn/courses/30/lessons/42587

# 참고한 풀이

긴 시간동안 이 문제로 해메고 있었다.

이미 힌트도 다 받았는데 시야가 좁아져 못풀고있었다.
아래는 문제에 표현된 그대로 구현한 코드다.
> 1. 인쇄 대기목록의 가장 앞에 있는 문서(J)를 대기목록에서 꺼냅니다.
> 2. 나머지 인쇄 대기목록에서 J보다 중요도가 높은 문서가 한 개라도 존재하면 J를 대기목록의 가장 마지막에 넣습니다.
> 3. 그렇지 않으면 J를 인쇄합니다.
```python
def solution(p, l):
    answer = 0
    m = max(p)
    while True:
        v = p.pop(0)
        if m == v:
            answer += 1
            if l == 0:
                break
            else:
                l -= 1
            m = max(p)
        else:
            p.append(v)
            if l == 0:
                l = len(p)-1
            else:
                l -= 1
    return answer
```
풀이를 참고하던 중 시간복잡도, deque 가 많이 언급 되기에 공부 해 보려 한다.
> 잘 봤습니다~ list 의 0번째 요소를 pop() 하면 log n 만큼의 시간복잡도가 소요될텐데 deque 을 사용하면 더 효율적으로 처리할 수 있는 것 같아요 :)

## 시간복잡도
알고리즘을 평가할 때 사용
- 시간 복잡도: 알고리즘의 수행시간 평가
- 공간 복잡도: 알고리즘 수행에 필요한 메모리 양을 평가

여기선 시간 복잡도만 정리 하겠다

수행시간은 기본 연산의 실행 횟수로 시간을 평가하는데 3가지 경우가 있다

1. 최악: 빅 오 표기법
   - 최악의 시나리오로 아무리 오래 걸려도 이 시간보다 덜걸림
2. 평균: 빅 세타 표기법
   - 평균 시간
3. 최선: 빅 오메가 표기법
   - 최선의 시나리오로 최소 이만큼 걸림
    
일반적으로 빅 오(Big - O) 표기법을 사용하는데 

이는 실행과정에서 최악의 시나리오까지 고려 할 수 있기 때문에 적절한 이슈 대응이 가능하다고 판단 된다.

## Big - O 표기법

![image](https://blog.chulgil.me/content/images/2019/02/Screen-Shot-2019-02-07-at-2.31.54-PM-1.png)
#### 출처 :http://bigocheatsheet.com/


아래는 실행시간이 빠른순으로 입력값 N에 따른 시간복잡도이다.
```python

Complexity	1	10	100
O(1)   	        1	1	1
O(log N)	0	2	5
O(N)	        1	10	100
O(N log N)	0	20	461
O(N^2)	        1	100	10000
O(2^N)	        1	1024	1267650600228229401496703205376
O(N!)	        1	3628800	화면에 표현할 수 없음!

```
- O(1) - 상수 시간
    - 입력크기(N)에 상관없이 일정한 연산 수행
- O(log N) - 로그 시간
    - 프로세스 단계들이 연산마다 특정 요인에 의해 줄어듦
- O(N) - 선형 시간
    - 입력값과 처리시간이 1:1 관계, 입력이 증가할 수록 시간 사용이 선형적 증가
- O(N^2) - 2차 복잡도
    - 예를 들면 2중 for loop
- O(2^N)
    - 재귀로 구현하는 피보나치수열이 여기에 속함

## Deque
큐(Queue)는 선입선출(FIFO) 방식이다.

반면 데크, 덱(deque)은 양방향큐(Double-ended queue)

양쪽 방향에서 요소를 추가/ 제거할 수 있다.

## Python에서의 deque
위에서 설명한 시간복잡도로 python list() 와 비교하자면 

양끝의 엘리먼트에 접근하여 

삽입 또는 제거를 할 경우 연산속도는 다음과 같다.
- List -> O(n)

- Deque -> O(1) 

그러나 인덱스로 조회시엔 다음과 같다.
- List -> O(1)

- Deque -> O(n) 

## Python deque method
- deque.append(item): item을 데크의 오른쪽 끝에 삽입한다.
- deque.appendleft(item): item을 데크의 왼쪽 끝에 삽입한다.
- deque.pop(): 데크의 오른쪽 끝 엘리먼트를 가져오는 동시에 데크에서 삭제한다.
- deque.popleft(): 데크의 왼쪽 끝 엘리먼트를 가져오는 동시에 데크에서 삭제한다.
- deque.extend(array): 주어진 배열(array)을 순환하면서 데크의 오른쪽에 추가한다.
- deque.extendleft(array): 주어진 배열(array)을 순환하면서 데크의 왼쪽에 추가한다.
- deque.remove(item): item을 데크에서 찾아 삭제한다.
- deque.rotate(num): 데크를 num만큼 회전한다(양수면 오른쪽, 음수면 왼쪽).

## 정리
- 인덱스는 리스트!
- 푸시/팝은 데크!

## 참고링크
- 위키백과
- https://yoongrammer.tistory.com/79#:~:text=%EC%8B%9C%EA%B0%84%20%EB%B3%B5%EC%9E%A1%EB%8F%84%EB%8A%94%20%EC%9D%BC%EB%B0%98%EC%A0%81%EC%9C%BC%EB%A1%9C,%2B%202%20n%20%2B%201%20%3D%20O
- https://chancoding.tistory.com/43
- https://blog.chulgil.me/algorithm/
- https://leonkong.cc/posts/python-deque.html

