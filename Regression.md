### linearRegression()

```c++
Matrix linearRegression(Matrix _x, Matrix _y)
```

이 함수는 데이터가 주어지면 그 데이터들을 선형으로 회귀하는 계수값을 준다. 계수의 값은 [0]에서부터 1차계수 [1]은 상수이다. 2x1으로 반환 함으로 2x1의 함수로 받는다.  arr2Mat을 써서 배열을 행렬로 만들 수 도 있다. 
$$
a[0]\times x+a[1]
$$

##### 파라미터

- _x : x의 데이터 값들
- _y : y의 데이터 값들



### polyfit()

```c++
Matrix polyfit(Matrix x, Matrix y, int n)
```

이 함수는 데이터가 주어지면 그 데이터들로 n차 식으로 curve fitting을 해서 그 앞의 계수를 반환한다. 차수가 높은 것부터 반환 한다. 

##### 파라미터

- _x : x의 데이터 값들
- _y : y의 데이터 값들
- n : 몇 차식인지 결정해주는 수



### newtonRoots()

```c++
Matrix newtonRoots(Matrix z, Matrix f(Matrix z), Matrix J(Matrix z), double tol);
```

이 함수는 뉴턴랩슨을 행렬로 푸는 것이라고 생각할 수 있다.  f 는  함수 행렬형태이다. J는 조코비안 함수이다. f의 미분 행렬이라고도 볼수 있다. z 와 f안의 함수의 갯수는 같아야 한다. z의 크기는 변수의 갯수이다.  

##### 파라미터

- z : 해를 받아오는 행렬 처음에는 초기값도 준다.  함수안에서 루프를 돌면서 계속 값이 바뀐다.
- f : 행렬 함수
- J : f' 행렬 함수 (미분된것이고 크기가 달라진다.)