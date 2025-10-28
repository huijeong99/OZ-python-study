# 문제 제목: 
A/B

## 문제 정보
- **출처:** 
https://www.acmicpc.net/problem/1008
- **난이도:** 
Easy

## 문제 설명
두 정수 A와 B를 입력받은 다음, A/B를 출력하는 프로그램을 작성하시오.

## 해결 과정


### 접근 방법
1. input()을 이용해 문자열을 입력받고
2. .split을 사용해 문자열을 분할
3. 분할한 문자열 리스트를 int로 형변환
4. index로 리스트 원소를 불러와 연산처리

## 코드
```python
(1)
a,b = map(int, input().split())

print(a/b)

(2)
num1 = input()

split_num = num1.split()

num2 = list(map(int, split_num))

print(num2[0]/num2[1])
