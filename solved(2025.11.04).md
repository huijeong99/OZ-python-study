# 문제 제목: X보다 작은 수

## 문제 정보
- **출처:** 
https://www.acmicpc.net/problem/10871
- **난이도:** 
Medium

## 문제 설명
정수 N개로 이루어진 수열 A와 정수 X가 주어진다. 이때, A에서 X보다 작은 수를 모두 출력하는 프로그램을 작성하시오.

## 해결 과정

### 접근 방법
1. 조건에 해당하는 N과 X를 담은 리스트(nx_list)를 만들어 int로 형변환한다.
2. 수열을 입력받아 리스트(num_list)화하고, int로 형변환한다.
3. 답을 받을 리스트(small_num)를 하나 초기화한다.
4. 입력받은 N회만큼 반복문을 통해 num_list내 원소를 기준 수(N)와 비교하여 검사하고, 조건에 해당하는 원소만 small_num에 추가한다.
5. small_num를 join함수로 합쳐 출력한다.

## 코드
```python

nx_list = list(map(int,input().split()))
num_list = list(map(int,input().split()))
small_num = []

for i in range(0,nx_list[0],1):
    if num_list[i]<nx_list[1]:
        small_num.append(num_list[i])

answer = " ".join(map(str,small_num))

print(answer)