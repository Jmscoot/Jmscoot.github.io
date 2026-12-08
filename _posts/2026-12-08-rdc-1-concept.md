---
layout: post
title: "RDC 1편 (개념)"
date: 2026-12-08 23:50:00 +0900
categories: [임베디드, i.MX8MP]
tags: [imx8mp, rdc, tf-a, cortex-m7, amp, security]
---

i.MX 8M Plus는 Cortex-A53(Linux)과 Cortex-M7(베어메탈/RTOS)을 한 칩에서 같이 돌릴 수 있다. 이때 두 코어가 같은 주변장치와 메모리를 건드리지 않도록 하드웨어로 막아 주는 장치가 **RDC(Resource Domain Controller)**다. 1편에서는 개념만 간단히 정리하고, 2편에서 i.MX 8M Plus EVK로 직접 확인해 본다.

## 1. 왜 필요한가

두 코어는 주변장치와 메모리를 공유한다. 한쪽 소프트웨어가 설정해 둔 레지스터나 메모리를 다른 쪽이 덮어쓰면 오동작한다. 예를 들어 M7이 쓰는 UART를 Linux 드라이버가 초기화하면 M7의 출력이 깨진다.

소프트웨어 약속(디바이스 트리에서 끄기 등)만으로는 실수나 버그를 막을 수 없다. RDC는 **"이 코어는 이 자원에만 접근 가능"이라는 규칙을 버스 수준에서 강제**한다.

## 2. 구성

![RDC 구성](/assets/rdc/rdc-overview.png)
_마스터는 MDA로 도메인 ID를 받고, RDC는 버스 트랜잭션의 도메인 ID로 주변장치·메모리 접근 권한을 검사한다._

| 요소 | 레지스터 | 하는 일 |
|---|---|---|
| 마스터 → 도메인 | MDA (Master Domain Assignment) | A53 클러스터, M7, DMA 같은 버스 마스터를 **하나의** 도메인에 배정 |
| 주변장치 권한 | PDAP (Peripheral Domain Access Permission) | 주변장치마다 도메인별 읽기/쓰기 권한 지정. 여러 도메인 허용 가능 |
| 메모리 영역 권한 | MRSA / MREA / MRC | 시작·끝 주소로 구간을 정하고 도메인별 읽기/쓰기 권한 지정 |

주요 특징은 다음과 같다.

- **도메인 ID(DID)는 0~3, 네 개**다. 보통 A53 = DID0, M7 = DID1로 쓴다.
- 메모리 영역은 **작은 메모리 128 B, 큰 메모리(DDR) 4 KB 단위**로 나눈다. 공유 메모리 구간은 이 경계에 맞춰야 한다.
- 메모리 영역은 **enable해야 권한이 적용**된다. enable하지 않으면 제한이 없다. 즉 기본은 "열려 있음"이다.
- 영역이 겹치면 정해진 우선순위에 따라 한쪽 권한이 적용된다. "큰 영역 안에 구멍 뚫기"에 쓸 수 있다.
- 두 도메인이 번갈아 써야 하는 주변장치는 **세마포어(SREQ 비트 + SEMA42)**로 하드웨어 독점 접근을 강제할 수 있다.
- 각 레지스터의 **LCK 비트**를 켜면 다음 리셋까지 설정을 바꿀 수 없다.
- 권한 없는 접근은 **버스 오류**가 된다. Linux나 U-Boot에서는 abort, 커널 패닉, 부팅 멈춤으로 나타난다.

## 3. 누가 설정하나: TF-A

RDC는 보호받을 대상(Linux)보다 **먼저, 더 높은 권한에서** 설정해야 의미가 있다. NXP BSP에서는 Linux 이전에 EL3에서 실행되는 **TF-A(Trusted Firmware-A)**가 이 일을 한다.

```
BootROM → U-Boot SPL → TF-A (RDC 설정) → U-Boot → Linux
```

설정 위치는 `imx-atf`의 `plat/imx/imx8m/imx8mp/imx8mp_bl31_setup.c`에 있는 `imx_rdc_cfg` 배열이다. NXP 기본값은 대략 다음과 같다.

```c
static const struct imx_rdc_cfg rdc[] = {
	RDC_MDAn(RDC_MDA_M7, DID1),                 /* M7 = 도메인 1 */
	RDC_PDAPn(RDC_PDAP_UART4, D1R | D1W),       /* UART4 → M7 전용 */
	RDC_PDAPn(RDC_PDAP_UART2, D0R | D0W),       /* UART2 → Linux 전용 (디버그 콘솔) */
	RDC_PDAPn(RDC_PDAP_RDC,   D0R | D0W | D1R), /* RDC 자체: Linux 읽기·쓰기, M7 읽기 */
	{0},
};
```

M7 SDK 예제가 UART4를 쓰고 Linux 콘솔이 UART2인 이유가 이 설정이다.

> TF-A는 U-Boot와 함께 **imx-boot(flash.bin)** 하나로 묶여 SD/eMMC의 부트 영역에 들어간다. RDC 설정을 바꾸려면 커널이나 dtb가 아니라 **imx-boot를 다시 빌드해서 구워야** 한다.
{: .prompt-info }

> NXP 기본 설정은 Linux(DID0)가 RDC 레지스터를 쓸 수 있고 잠금도 걸려 있지 않다. 개발에는 편하지만, 격리가 보안 요구사항이라면 RDC 자체의 접근 권한을 줄이고 LCK 비트를 거는 것까지 검토해야 한다.
{: .prompt-warning }

## 4. 디바이스 트리와의 관계

RDC로 어떤 주변장치를 M7 전용으로 막았다면, Linux 디바이스 트리에서도 그 노드를 반드시 꺼야 한다.

```dts
&uart4 {
	status = "disabled";
};
```

켜 두면 Linux 드라이버가 probe하면서 레지스터를 읽는 순간 버스 오류가 나고, 부팅이 멈춘다. **RDC는 하드웨어 차단, 디바이스 트리는 Linux가 시도조차 하지 않게 하는 설정**이라 둘을 같이 맞춰야 한다.

## 5. 자주 헷갈리는 점: RDC는 클럭을 지켜 주지 않는다

M7이 PWM1을 쓰도록 Linux 디바이스 트리(dts)에서 `&pwm1`을 disabled로 했는데, **Linux 부팅 후반에 PWM 출력이 멈춘 적이 있다.** RDC로 PWM1을 M7에 할당하면 해결될 거라 생각했지만 아니었다.

![CCM 클럭 게이트와 RDC의 역할](/assets/rdc/pwm1-ccm-vs-rdc.png)
_Linux는 CCM의 PWM1 클럭 게이트를 끌 수 있다(①). RDC는 PWM1 레지스터 접근만 막는다(②)._

- Linux는 부팅 후반(late_initcall)에 `clk_disable_unused()`를 실행해서 **켜져 있지만 사용 등록이 없는 클럭을 끈다.**
- dts에서 `&pwm1`을 disabled로 하면 Linux PWM 드라이버가 붙지 않는다(probe되지 않는다). PWM1 클럭을 사용 등록하는 쪽이 없으니 이 클럭이 꺼지고, PWM1을 쓰던 M7 펌웨어의 PWM 출력이 멈춘다.
- 클럭 게이트는 PWM1 블록이 아니라 **CCM(클럭 제어 모듈)**에 있다. RDC로 PWM1을 막아도 CCM은 Linux가 계속 쓰므로 클럭은 꺼진다.

### 미봉책: `clk_ignore_unused`

부트 인자에 `clk_ignore_unused`를 넣으면 부팅 후반에 한 번 실행되는 "안 쓰는 클럭 일괄 정리"를 건너뛴다. 그러면 PWM1 클럭이 꺼지지 않아 M7 펌웨어가 정상 동작한다. 하지만 문제가 남는다.

- Linux가 넘겨받을 때 **켜져 있던 클럭이 전부 그대로 남는다.** i.MX 8M은 리셋 기본값으로 켜진 게이트가 많아서, 쓰지 않는 주변장치에도 클럭이 계속 들어가 전력과 발열 면에서 손해다. (꺼져 있던 클럭을 새로 켜 주지는 않는다.)
- PWM1 게이트가 "사용 중"으로 등록되는 것은 아니다. 같은 부모 클럭(소스 mux, PLL)을 쓰는 Linux 드라이버가 클럭을 내려서 부모가 꺼지면, PWM1도 다시 멈출 수 있다.

원인 확인용으로는 쓸 만하지만 최종 해법은 아니다.

### 해결: `init-on-array`

필요한 클럭만 켜 두려면 Linux가 쓰는 장치는 dts에서 `okay`로, M7이 쓰는 장치는 `disabled`로 두고, **M7이 쓰는 장치의 클럭을 NXP 커널 클럭 노드의 `init-on-array`에 추가**한다. 여기에 넣은 클럭은 Linux가 부팅 중에 직접 켜고 "사용 중"으로 잡아 두므로, 일괄 정리 대상에서 빠지고 부모 클럭도 함께 유지된다.

```dts
&pwm1 {
	status = "disabled";
};

&clk {
	init-on-array = < /* 기존 항목들 그대로 */
			  IMX8MP_CLK_PWM1_ROOT >;
};
```

> `init-on-array`를 다시 쓰면 배열 전체가 교체된다. rpmsg용 dts에 이미 있는 항목(UART4 등)을 복사한 뒤 덧붙여야 한다.
{: .prompt-warning }

반영 여부는 보드에서 `clk_summary`로 확인한다. `pwm1_root_clk`의 enable count가 1 이상이면 Linux가 이 클럭을 끄지 않는다. 확인되면 부트 인자에서 `clk_ignore_unused`를 뺀다.

```bash
mount -t debugfs none /sys/kernel/debug 2>/dev/null
grep -i pwm1 /sys/kernel/debug/clk/clk_summary
```

정리하면 M7 전용 주변장치에는 세 가지가 각각 필요하다.

| 설정 | 막는 것 | 위치 |
|---|---|---|
| DT `status = "disabled"` | Linux 드라이버가 붙는 것 | dtb |
| DT `init-on-array` | Linux가 **클럭**을 끄는 것 | dtb |
| TF-A RDC PDAP | Linux가 **레지스터**에 접근하는 것 | imx-boot |

## 정리

- RDC는 마스터에 도메인 ID를 붙이고(MDA), 주변장치(PDAP)와 메모리 영역(MR)의 접근 권한을 도메인별로 하드웨어에서 강제한다.
- 설정은 Linux보다 먼저 실행되는 TF-A가 하고, 결과물은 imx-boot에 들어간다.
- RDC로 막은 주변장치는 디바이스 트리에서도 꺼야 한다.
- RDC는 레지스터·메모리 접근만 다룬다. 클럭 공급은 별개 문제다.

2편에서는 EVK에서 실제 RDC 레지스터를 읽어 보고, 접근 위반을 일으켜 보고, TF-A를 고쳐 권한을 바꿔 본다.
