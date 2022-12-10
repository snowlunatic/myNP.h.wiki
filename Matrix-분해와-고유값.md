### matAriOp()

```c++
Matrix matAriOp(Matrix A, Matrix B, int w)
```

위 함수는 행렬의 덧셈과 뻴셈을 하는 함수이다. A에서 B를 더하거나 빼는 것이다.  w에 양수를 넣으면 더하기 음수면 빼기를 한다. 

##### 파라미터 

- A : 더하거나 빼지는 행렬
- B : 더하거난 빼는 행렬
- w : 음수이면 빼기 양수면 더하기



### QRdecomp()

```c++
void QRdecomp(Matrix A, Matrix R, Matrix Q);
```

위 함수는 행렬 A를 고유값이 보존되는 QR로 분해하는 함수이다. 

##### 파라미터 

- A : 분해 행렬
- R : upper triangualr 행렬이다. A와 같은 크기의 행렬이다.
- Q : Q 행렬, 처음에  단위행렬로 초기화 해야한다.



### LUdecomp()

```c++
void LUdecomp(Matrix A, Matrix L, Matrix U, Matrix P);
```

위 함수는 행렬 A를 가우스 소거법을 사용하여 LU로 분해한다.  A행렬은 바뀌지 않는다.

##### 파라미터 

- A : 분해 행렬
- L : 상삼각 행렬 A와 같은 크기를 주어야 한다.
- U : 하삼각 행렬 A와 같은 크기를 주어야 한다.
- P : pivoting 계산, 초기 행렬은 단위 행렬로 주어야 한다.



### solveLU()

```c++
void solveLU(Matrix L, Matrix U, Matrix P, Matrix b, Matrix x)
```

위 함수는 LU로 분해된 행렬로 b행렬에 대한 해를 구하는 함수이다. 

##### 파라미터

- L : 만들어진 하삼각 행렬
- U : 만들어진 상삼각 행렬
- P : 피보팅된  



### invMat()

```c++
void invMat(Matrix A, Matrix Ainv);
```

위 함수는 역행렬을 구하는 함수이다. 

##### 파라미터

- A : 관심 있는 행렬
- Ainv : A의 역행렬 // A와 같은 크기 주어야 한다.



### eig()

```c++
Matrix eig(Matrix A)
```

위 함수는 고유값을 구해주는 함수이다. 주의 해야하는 것은 함수 적용 후 A의 행렬 값이 바뀐다는 것이다. 

##### 파라미터 

- A : 고유값을 구하고 싶은 행렬



### eigvec()

```c++
Matrix eigvec(Matrix A);
```

위 함수는 고유값에 따흔 고유 벡터를 구하는 함수이다. 

##### 파라미터 

- A : 고유벡터를 구하고 싶은 행렬