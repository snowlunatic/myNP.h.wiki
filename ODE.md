### odeEU()

```c++
void odeEU(double myfunc(const double t, const double y), double y[], double t0, double tf, double h, double y0);
```

위 함수는 1차 미방을 푸는 함수이다. Euiler 방식을 쓴 함수이다.  이 함수는 미방으로 푼 함수를 수식을 구해주는 것이 아닌 하나하나에 해당하는 값을 준다. (그래프를 그려준다고 생각하면 편하다)  함수 자체에서  값을 출력한다.

##### 파라미터

- myfunc : 미분 방정식
- y[] : 미분 방정식의 해, 크기 N = (tf-t0)/h  +1를 주어야 한다. 
- t0 : 시작점
- tf : 끝점 
- h : 간격 
- y0 : y(t) 의 초기값



### odeEM

```c++
void odeEM(double myfunc(const double t, const double y), double y[], double t0, double tf, double h, double y0);
```

위 함수는 오일러 modify의 방식으로 미분 방정식을 푸는 함수이다.  함수 자체에서  값을 출력한다.

##### 파라미터

- myfunc : 미분 방정식
- y[] : 미분 방정식의 해, 크기 N = (tf-t0)/h  +1를 주어야 한다. 
- t0 : 시작점
- tf : 끝점 
- h : 간격 
- y0 : y(t) 의 초기값



### odeRK2()

```c
void odeRK2(double myfunc(const double t, const double y), double y[], double t0, double tf, double h, double y0);
```

위 함수는 룬지쿤타2의 방식으로 미분 방정식을 푼 것이다.  함수 자체에서  값을 출력한다.

##### 파라미터

- myfunc : 미분 방정식
- y[] : 미분 방정식의 해, 크기 N = (tf-t0)/h  +1를 주어야 한다. 
- t0 : 시작점
- tf : 끝점 
- h : 간격 
- y0 : y(t) 의 초기값



### odeRK3()

```c++
void odeRK2(double myfunc(const double t, const double y), double y[], double t0, double tf, double h, double y0);
```

위 함수는 룬지쿤타3의 방식으로 미분 방정식을 푼 것이다.  함수 자체에서  값을 출력한다.

##### 파라미터

- myfunc : 미분 방정식
- y[] : 미분 방정식의 해, 크기 N = (tf-t0)/h  +1를 주어야 한다. 
- t0 : 시작점
- tf : 끝점 
- h : 간격 
- y0 : y(t) 의 초기값



### ode()

```c++
void ode(double myfunc(const double t, const double y), double y[], double t0, double tf, double h, double yinitial,int method);
```

이 함수는 0이면 odeEU,   1이면 odeRK2,   2이면 odeRK3를 사용하여 푼다.

##### 파라미터

- myfunc : 미분 방정식
- y[] : 미분 방정식의 해, 크기 크기 N = (tf-t0)/h  +1를 주어야 한다. 
- t0 : 시작점
- tf : 끝점 
- h : 간격 
- yinitial : y(t) 의 초기값
- method : 0,1,2 값만 집어 넣어야 한다.



### sys2RK2()

```c++
void sys2RK2(void func(const double t, const double Y[], double dYdt[]), double y1[], double y2[], double t0, double tf, double h, double y1_init, double y2_init);
```

이 함수는 2계 미분 방정식을 푸는 함수이다. 1초일때의 값에 관심이 있다면 tf= 1을 넣으면 된다. 

##### 파라미터

- func : 미분 방정식
- y1[] : y(t)의 미분 방정식의 해, 크기 N = (tf-t0)/h  +1를 주어야 한다. 
- y2[] : y'(t)의 미분 방정식의 해, 크기 N = (tf-t0)/h  +1를 주어야 한다. 
- t0 : 시작점
- tf : 끝점 
- h : 간격 
- y0 : y(t) 의 초기값