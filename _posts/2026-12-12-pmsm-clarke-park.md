---
layout: post
title: "PMSM 개념 정리 (3) Clarke 변환과 Park 변환"
date: 2026-12-12 19:00:00 +0900
categories: [임베디드, 모터]
tags: [pmsm, foc, clarke, park, 좌표변환, 모터제어]
math: true
---

FOC(Field Oriented Control)의 핵심인 두 좌표 변환, **Clarke 변환(abc → αβ)**과 **Park 변환(αβ → dq)**을 정리한다.
둘 다 결국 **"벡터를 원하는 축 방향 단위벡터와 내적하는 것"**이라는 한 가지 아이디어로 설명된다.

---

## 0. 왜 좌표 변환이 필요한가

### 3상 전류를 그대로 제어하면 안 되는 이유

모터에서 실제로 측정하고 만들어 내는 값은 3상 전류 $i_a, i_b, i_c$다. 그런데 이 값을 그대로 제어 변수로 쓰면 다음 문제가 생긴다.

| 항목 | abc 좌표 (그대로) | dq 좌표 (변환 후) |
|---|---|---|
| 제어할 신호 | 속도에 따라 주파수가 바뀌는 **정현파** | 정상상태에서 **직류** |
| PI 제어기 | 적분기는 DC에서만 이득이 무한대라 정현파 지령은 오차 없이 못 따라간다. 속도가 오를수록 위상 지연과 크기 오차가 커진다 | 직류 지령이라 적분기가 정상상태 오차를 0으로 만든다 |
| 토크와 자속 | 세 상 전류에 섞여 있어 따로 다룰 수 없다 | $i_q$ = 토크, $i_d$ = 자속으로 **분리**된다 (DC 모터의 전기자 전류·계자 전류와 같은 구조) |
| 모델 | 상 인덕턴스가 회전자 각에 따라 변한다 (IPM: $L(\theta) \approx L_0 + L_2\cos 2\theta$) → 시변 시스템 | $L_d, L_q$가 상수 → 시불변 1차계라 게인 설계가 쉽다 |
| 변수 개수 | $i_a + i_b + i_c = 0$이라 셋 중 하나는 중복 | 독립 변수 2개 |

예를 들어 4극 모터가 3000 rpm으로 돌면 전류 지령은 100 Hz 정현파다. abc 좌표의 PI 제어기는 이 정현파를 따라가면서 위상 지연이 생기고, 속도가 오를수록 오차가 커져 토크가 줄고 전류각이 틀어진다. 같은 상황을 dq 좌표에서 보면 $i_d, i_q$ 지령이 상수라서 속도와 무관하게 오차 없이 추종한다.

정리하면 좌표 변환의 목적은 **"속도에 따라 출렁이고 서로 얽힌 3상 교류 문제"를 "토크용 직류 $i_q$ + 자속용 직류 $i_d$"라는 DC 모터 같은 문제로 바꾸는 것**이다. 아래에서는 먼저 토크가 왜 $i_q$ 하나로 정리되는지 본다.

### 토크는 왜 $i_q$로 정리되나


PMSM의 토크는 회전자 자속 $\vec{\psi}$와 고정자 전류 $\vec{i}$의 **외적**에 비례한다.

$$
\vec{T} \propto \vec{\psi} \times \vec{i}, \qquad |\vec{T}| \propto |\psi|\,|i|\sin\theta
$$

회전자 자속 방향을 d축, 그와 직교하는 방향을 q축으로 잡으면 외적이 $\psi_f\, i_q$ 하나로 정리된다.

$$
T = \frac{3}{2}\,p\,\psi_f\, i_q \quad (\text{SPM}, L_d = L_q)
$$

### 각 인자의 의미

| 기호 | 이름 | 단위 | 의미 |
|---|---|---|---|
| $T$ | 토크 | N·m | 모터 축에 나오는 전자기 토크 |
| $\tfrac32$ | 변환 계수 | - | 진폭 불변 Clarke/Park 변환($k=\tfrac23$)을 썼기 때문에 붙는 값 (아래 유도 참고) |
| $p$ | 극쌍수 | - | N–S 극 쌍의 수 (= 극 수 / 2). 기계각 1회전에 전기각이 $p$회전 |
| $\psi_f$ | 영구자석 쇄교자속 | Wb·turn | 자석이 고정자 **한 상 권선**과 쇄교하는 자속의 최대값. $\psi = N\Phi$ (권선 수 × 자속) |
| $i_q$ | q축 전류 | A | 전류 벡터 중 자석 자속(d축)과 **수직인** 성분. 진폭 불변 기준이라 상전류 피크값과 같은 스케일 |
| SPM | 표면부착형 PMSM | - | 자석을 회전자 표면에 붙인 구조 |
| $L_d = L_q$ | d·q축 인덕턴스가 같음 | H | SPM은 자석의 투자율이 공기와 비슷해서 어느 방향으로 봐도 공극이 같음 → 릴럭턴스 토크 항이 사라지는 조건 |

$\tfrac32 p \psi_f$를 하나로 묶은 것이 **토크 상수** $K_t$ [N·m/A]이고, $T = K_t\, i_q$로 쓴다.

### $T = \tfrac32 p\,\psi_f\, i_q$ 식의 간단한 유도

**① dq 전압 방정식** (회전자와 같이 도는 좌표계에서 본 고정자 전압)

$$
v_d = R\,i_d + L_d\frac{di_d}{dt} - \omega_e L_q\, i_q
$$

$$
v_q = R\,i_q + L_q\frac{di_q}{dt} + \omega_e L_d\, i_d + \omega_e\,\psi_f
$$

$\omega_e$가 곱해진 항이 회전 때문에 생기는 전압(속도 기전력)이고, $\omega_e\psi_f$가 자석이 만드는 **역기전력**이다.

**② 입력 전력**

진폭 불변 변환에서는 $v_d, v_q, i_d, i_q$가 상전압·상전류의 **피크값** 스케일이다.
3상 전력은 한 상 평균전력 $\tfrac12 V_{pk} I_{pk}$의 3배이므로

$$
P_{in} = \frac{3}{2}\left(v_d\, i_d + v_q\, i_q\right)
$$

**→ $\tfrac32$는 여기서 나온다.** (전력 불변 변환 $k=\sqrt{2/3}$을 쓰면 이 계수가 1이 되고 토크식도 $T = p\,\psi_f\, i_q$가 된다.)

**③ 전력을 세 부분으로 나누기**

①을 ②에 대입하면

$$
P_{in} = \underbrace{\tfrac32 R\,(i_d^2 + i_q^2)}_{\text{구리손}}
+ \underbrace{\tfrac32\left(L_d i_d \tfrac{di_d}{dt} + L_q i_q \tfrac{di_q}{dt}\right)}_{\text{자기 에너지 변화}}
+ \underbrace{\tfrac32\,\omega_e\left[\psi_f\, i_q + (L_d - L_q)\, i_d\, i_q\right]}_{\text{기계 출력 } P_{mech}}
$$

$\omega_e$가 붙은 항만 회전과 관련된 에너지이므로 이것이 축으로 나가는 기계 출력이다.

**④ 토크로 바꾸기**

$T = P_{mech}/\omega_m$ 이고, 전기각속도와 기계각속도는 $\omega_e = p\,\omega_m$ 관계이므로

$$
T = \frac{P_{mech}}{\omega_m} = \frac32\, p\left[\psi_f\, i_q + (L_d - L_q)\, i_d\, i_q\right]
$$

- 첫째 항 $\psi_f\, i_q$ : **마그넷 토크** (자석 자속 × 수직 전류)
- 둘째 항 $(L_d - L_q)\, i_d\, i_q$ : **릴럭턴스 토크** (IPM처럼 $L_q > L_d$일 때 $i_d < 0$을 흘리면 양수가 됨)

**SPM은 $L_d = L_q$이므로 둘째 항이 0**이 되어 $T = \tfrac32 p\,\psi_f\, i_q$만 남는다.

### 직관적으로 보면

- **$\psi_f$가 크면** (강한 자석) 같은 전류로 더 큰 토크
- **$p$가 크면** 기계각 1회전 동안 전기적으로 $p$번 일을 하므로, 같은 전기 출력을 더 느린 회전으로 내놓는다 → 토크가 $p$배
- **$i_q$만 들어가는 이유** : 토크는 $\vec\psi \times \vec i$이고 $\psi_f$가 d축 방향이므로, 외적에는 d축에 수직인 $i_q$만 남는다
- **역기전력 상수와의 관계** : ①에서 q축 역기전력이 $\omega_e\psi_f = p\,\psi_f\,\omega_m$이다. 토크 상수와 역기전력 상수는 같은 $\psi_f$에서 나오고, 둘 다 같은 자석의 세기를 나타낸다

즉 토크를 제어하려면 **$i_q$를 알아야** 한다. 그런데 실제로 측정되는 것은 3상 전류 $i_a, i_b, i_c$뿐이므로,
두 개의 변환을 **차례로** 적용해서 $i_q$를 얻는다.

1. **Clarke 변환** : $i_a, i_b, i_c$ → $i_\alpha, i_\beta$
   - 좌표축 : 120° 간격의 고정된 3축(a, b, c) → 고정된 직교 2축(α, β)
   - 신호 : 3상 교류 → 2상 교류
2. **Park 변환** : $i_\alpha, i_\beta$ → $i_d, i_q$
   - 좌표축 : 고정된 직교 2축(α, β) → 회전자와 같이 도는 직교 2축(d, q)
   - 신호 : 2상 교류 → 직류 (정상상태 기준)

<iframe src="/assets/pmsm/clarke-park-pipeline.html" width="100%" height="820" style="border:0;" loading="lazy" title="Clarke → Park 단계별 애니메이션"></iframe>

- **①→②** : Clarke 변환은 축을 고정한 채 3축을 직교 2축으로 바꾼다. 값의 개수만 3개 → 2개로 줄고, $i_\alpha, i_\beta$는 여전히 출렁이는 교류다.
- **②→③** : Park 변환은 좌표축을 회전자 각 θ만큼 돌린다. 축이 전류 벡터와 같은 속도로 돌기 때문에 $i_d, i_q$는 평평한 직류가 된다.
- **전류각 γ**를 바꾸면 ③의 $i_d, i_q$ 높이만 바뀐다. 90°면 $i_d=0$이고 전류 전부가 $i_q$(토크)가 된다.

---

## 1. 준비: 상 값과 축 단위벡터

- $f_a, f_b, f_c$ : 그 순간 **각 상의 값**(스칼라, 부호 있음, 시간에 따라 변함). 전류면 $i_a$, 전압이면 $v_a$.
- $\hat{a}, \hat{b}, \hat{c}$ : 각 상 **권선 축 방향 단위벡터**(크기 1, 고정). 권선이 공간적으로 전기각 120° 간격으로 감겨 있으므로

$$
\hat{a} = (1,\ 0),\qquad
\hat{b} = (\cos 120^\circ,\ \sin 120^\circ) = \left(-\tfrac12,\ \tfrac{\sqrt3}{2}\right),\qquad
\hat{c} = (\cos 240^\circ,\ \sin 240^\circ) = \left(-\tfrac12,\ -\tfrac{\sqrt3}{2}\right)
$$

각 상의 벡터는 **값 × 축 방향**이다.

$$
\vec{f_a} = f_a\,\hat{a},\qquad \vec{f_b} = f_b\,\hat{b},\qquad \vec{f_c} = f_c\,\hat{c}
$$

> $f_c$가 음수인 순간에는 화살표가 c축 반대 방향(60°)을 향한다. 그래서 그림만 보면 60°로 보이지만,
> 공식에는 **축 각도 240°**를 쓰고 $f_c$를 부호째 넣는다. $f_c\cos240^\circ = |f_c|\cos60^\circ$ 로 값은 같고,
> 축 각도를 쓰면 $f_c$의 부호와 상관없이 항상 같은 식이 성립한다.

<iframe src="/assets/pmsm/fc-sign.html" width="100%" height="640" style="border:0;" loading="lazy" title="f_c 부호와 축 각도 애니메이션"></iframe>

- $f_c$가 양수 ↔ 음수로 바뀔 때마다 분홍 화살표가 240° ↔ 60°로 뒤집힌다. 초록 화살표는 dˢ축 성분이다.
- **방법 1**(축 각도 240° + 부호째)은 각도가 항상 240°로 고정이고, **방법 2**(화살표 각도 + 크기)는 부호에 따라 각도를 바꿔야 한다. 두 방법의 결과값은 언제나 같다.

### 120°는 두 종류다

| | 의미 | 변환식에서 |
|---|---|---|
| 공간상 120° | 권선 축 배치 | $\cos120^\circ$ 등 **상수**로 들어감 |
| 시간상 120° | 각 상 파형의 위상 지연 | $f_a, f_b, f_c$ **값 안에** 이미 들어 있음 |

공간 120° 배치 권선에 시간 120° 차이 전류를 흘리면 합 벡터가 **크기 일정, 각속도 ω로 회전**한다(회전 자계).

<iframe src="/assets/pmsm/space-time-120.html" width="100%" height="660" style="border:0;" loading="lazy" title="공간 120°와 시간 120° 애니메이션"></iframe>

- 각 상 화살표는 **자기 축 위에서만** 길어졌다 짧아졌다 한다(위치는 공간 간격, 길이는 시간 파형).
- 세 화살표를 더한 **합 벡터**(보라)만 회전한다. 흐린 선은 합 벡터 끝이 지나간 궤적이다.
- 공간 간격과 시간 간격을 바꿔 보면
  - 120° / 120° : 원형 회전 자계
  - 그 밖의 조합 : 타원(토크 리플), 한 직선 위의 맥동, 또는 합이 항상 0 중 하나가 된다. 결과는 그림 아래 문구에 표시된다.
  - 예) 공간 120° / 시간 0° : 세 상이 같이 커지고 작아져서 합이 항상 0

---

## 2. Clarke 변환 (abc → αβ, 정지 좌표계)

세 상 벡터를 더한 합 벡터를 **고정된 직교 두 축** $\hat{\alpha} = (1,0)$, $\hat{\beta} = (0,1)$에 내적한다.
(교재에 따라 α, β를 $d^s, q^s$로 표기하기도 한다.)

$$
f_\alpha = k\left[f_a(\hat{a}\cdot\hat{\alpha}) + f_b(\hat{b}\cdot\hat{\alpha}) + f_c(\hat{c}\cdot\hat{\alpha})\right]
$$

$$
f_\beta = k\left[f_a(\hat{a}\cdot\hat{\beta}) + f_b(\hat{b}\cdot\hat{\beta}) + f_c(\hat{c}\cdot\hat{\beta})\right]
$$

| 내적 | α축 (cos) | β축 (sin) |
|---|---|---|
| $\hat{a}$ | $\cos0^\circ = 1$ | $\sin0^\circ = 0$ |
| $\hat{b}$ | $\cos120^\circ = -\tfrac12$ | $\sin120^\circ = +\tfrac{\sqrt3}{2}$ |
| $\hat{c}$ | $\cos240^\circ = -\tfrac12$ | $\sin240^\circ = -\tfrac{\sqrt3}{2}$ |

대입하면

$$
f_\alpha = k\left[f_a - \tfrac12 f_b - \tfrac12 f_c\right],\qquad
f_\beta = k\,\tfrac{\sqrt3}{2}\,(f_b - f_c)
$$

### k 값

$f_a + f_b + f_c = 0$ 이므로 $f_\alpha = \tfrac32 k\, f_a$.

- $k = \tfrac23$ (**진폭 불변**) : $f_\alpha = f_a$, 진폭 보존. 실무에서 가장 흔함. 토크식의 $\tfrac32$가 이 기준.
- $k = \sqrt{\tfrac23}$ (**전력 불변**) : 전력식 형태 보존, 토크식 계수가 1이 됨.

$k = \tfrac23$ 일 때

$$
\boxed{f_\alpha = f_a,\qquad f_\beta = \tfrac{1}{\sqrt3}(f_b - f_c)}
$$

### 검산

$f_a = \cos\omega t,\ f_b = \cos(\omega t - 120^\circ),\ f_c = \cos(\omega t + 120^\circ)$ 을 넣으면

$$
f_b - f_c = \sqrt3\,\sin\omega t \;\Rightarrow\; f_\alpha = \cos\omega t,\quad f_\beta = \sin\omega t
$$

크기 1로 일정하고 반시계로 도는 벡터. 단, **αβ축은 고정이므로 $f_\alpha, f_\beta$는 여전히 교류**다.

### 사용 목적

1. **변수 3개 → 2개** : 3상 합이 0이라 독립 변수는 2개뿐. 직교 2축으로 중복 없이 표현.
2. **센서 2개로 충분** : $i_a, i_b$만 측정, $i_c = -i_a - i_b$. 이때 $i_\beta = (i_a + 2i_b)/\sqrt3$.
3. **복소수(공간 벡터)로 취급** : $i_\alpha + j\,i_\beta$. 회전을 $e^{j\theta}$ 곱으로 처리(통신의 I/Q와 같은 구조).
4. **SVPWM이 αβ 평면에서 동작** : 전압 벡터 선택에 그대로 사용.

---

## 3. Park 변환 (αβ → dq, 회전 좌표계)

좌표축을 **회전자 전기각 $\theta_e$**만큼 돌린 축 $\hat{d} = (\cos\theta,\ \sin\theta)$, $\hat{q} = (-\sin\theta,\ \cos\theta)$ 에 다시 내적한다.

$$
f_d = f_\alpha\cos\theta + f_\beta\sin\theta,\qquad
f_q = -f_\alpha\sin\theta + f_\beta\cos\theta
$$

전류 벡터와 dq축이 **같은 속도로 돌기 때문에**, dq축에서 보면 전류 벡터가 멈춰 있다. 정상상태에서 $i_d, i_q$는 **직류**가 된다.

### 사용 목적

1. **교류 → 직류** : PI 제어기로 정상상태 오차 없이 추종 가능. 통신에서 반송파를 곱해 기저대역으로 내리는 복조와 같은 원리($\theta_e$가 반송파 위상 역할).
2. **토크와 자속 분리 제어**
   - $i_q$ : 토크 생성, $T = \tfrac32 p\,\psi_f\, i_q$
   - $i_d$ : 자속 강화/약화. 음의 $i_d$ → 약계자(고속 운전), IPM에서는 릴럭턴스 토크(MTPA)
   - DC 모터의 전기자 전류/계자 전류 분리 제어를 교류 모터에서 구현 → FOC라는 이름의 유래
3. **모델 단순화** : abc에서는 위치에 따라 변하는 인덕턴스가 dq에서는 상수 계수가 됨 → 제어기 설계가 쉬움.

### 조건

$\theta_e$를 정확히 알아야 한다. θ가 틀리면 $i_d$와 $i_q$가 섞여 토크 제어가 틀어진다.
→ 엔코더, 홀 센서, 센서리스 관측기가 필요한 이유.

---

## 4. 교재 식의 각도 부호 (−2π/3, −4π/3)

### 애니메이션으로 확인하기

<iframe src="/assets/pmsm/clarke-park.html" width="100%" height="860" style="border:0;" loading="lazy" title="Clarke / Park 변환 애니메이션"></iframe>

- **상 벡터 합** : $\tfrac23 f_a\hat{a},\ \tfrac23 f_b\hat{b},\ \tfrac23 f_c\hat{c}$ 를 꼬리-머리로 이으면 끝점이 전류 벡터에 도착한다.
- **Clarke(αβ)** : 전류 벡터를 고정된 α, β축에 투영한 값. b축이 +120°, β(qˢ)축이 위쪽인 배치에서 $f_b > 0$ 이면 β 성분이 양수가 되는 것을 직접 확인할 수 있다.
- **Park(dq)** : 회전자와 같이 도는 dʳ, qʳ축에 투영한 값. **회전자 시점**으로 바꾸면 전류 벡터가 멈춰 보이고, 아래 파형에서 dq만 평평한 직류가 된다.
- **전류각 γ** : 90°면 $i_d = 0,\ i_q = 1$(전류 전부가 토크), 0°면 $i_q = 0$(토크 없음), 음수 쪽이면 $i_d < 0$(약계자).

### 교재 식의 각도 부호

일부 교재는 Clarke 식을 다음처럼 쓴다.

$$
f_d^s = k\left[f_a\cos 0 + f_b\cos\!\left(-\tfrac{2\pi}{3}\right) + f_c\cos\!\left(-\tfrac{4\pi}{3}\right)\right]
$$

이는 일반 Park 식 $\cos\theta,\ \cos(\theta - \tfrac{2\pi}{3}),\ \cos(\theta - \tfrac{4\pi}{3})$ 에 $\theta = 0$을 넣은 것이다.
각도를 **(d축 각) − (상 축 각)** 방향으로 쟀기 때문에 음수가 붙을 뿐, 두 축 사이 각 크기는 120°, 240° 그대로다.

- **cos** : 짝함수라 부호 무관 → d축 식은 그대로 맞다.
- **sin** : 홀함수라 부호가 뒤집힌다. q축은 d축보다 90° 앞서므로

$$
\hat{b}\cdot\hat{q} = \cos\!\left(\theta + \tfrac{\pi}{2} - \tfrac{2\pi}{3}\right) = -\sin\!\left(\theta - \tfrac{2\pi}{3}\right)
$$

따라서 이 각도 표기로 q축을 쓰려면 **앞에 −k**가 붙어야 한다.

$$
f_q^s = -k\left[f_a\sin0 + f_b\sin\!\left(-\tfrac{2\pi}{3}\right) + f_c\sin\!\left(-\tfrac{4\pi}{3}\right)\right] = k\,\tfrac{\sqrt3}{2}(f_b - f_c)
$$

마이너스를 빠뜨리면 $f_q$ 부호가 뒤집힌다. 코드에서 이 부호가 틀리면 $i_q$가 반대로 나와 **토크 방향 반전 또는 전류 루프 발산(양의 피드백)**이 생긴다.
교재를 볼 때 축 배치 그림과 식의 부호가 맞는지 반드시 확인할 것.

---

## 5. FOC 한 주기에서의 위치

| 단계 | 내용 | 목적 |
|---|---|---|
| ① 측정 | ADC로 $i_a, i_b$ | |
| ② Clarke | abc → αβ | 3개 → 2개, 직교 축 |
| ③ Park | αβ → dq ($\theta_e$ 사용) | 교류 → 직류, 토크/자속 분리 |
| ④ PI 제어 | $i_d^*$(보통 0), $i_q^* = T^*/K_t$ 추종 → $v_d, v_q$ | 직류라 오차 없이 추종 |
| ⑤ 역Park | dq → αβ | 고정 좌표로 복귀 |
| ⑥ SVPWM | αβ → 3상 듀티 | 인버터 구동 |

```c
/* 진폭 불변(k = 2/3) Clarke + Park */
void clarke(float ia, float ib, float *ialpha, float *ibeta)
{
    *ialpha = ia;
    *ibeta  = (ia + 2.0f * ib) * 0.57735027f;   /* 1/sqrt(3) */
}

void park(float ialpha, float ibeta, float sin_t, float cos_t, float *id, float *iq)
{
    *id =  ialpha * cos_t + ibeta * sin_t;
    *iq = -ialpha * sin_t + ibeta * cos_t;
}
```

---

## 정리

- **Clarke** : 3상을 다루기 쉬운 **고정된 직교 2축**으로 정리한다. 결과는 아직 교류.
- **Park** : 회전자와 함께 도는 축으로 옮겨 **회전을 멈춰 보이게** 만든다. 결과는 직류이고, $i_q$는 토크, $i_d$는 자속을 담당한다.
- 두 변환 모두 본질은 **"합 벡터를 원하는 축 단위벡터와 내적"**이다.
