<p align="center"><img src="docs/images/chj_logo.png" width="110" alt="CHJ"></p>

<h1 align="center">HeuriLab</h1>

<p align="center"><b>휴리스틱 최적화 실험실 · Heuristic optimization lab</b><br>by CHJ</p>

데이터를 불러와 무엇을 최적화할지 고르면, 최신 휴리스틱 최적화 방법(RDEx, L-SRTDE, CMA-ES 등)으로 답을 찾아 주는 데스크톱 프로그램입니다. 한국어와 영어 화면을 지원하고, Windows와 Linux에서 설치해 바로 쓸 수 있습니다.

A desktop program that finds answers with modern heuristic optimizers (RDEx, L-SRTDE, CMA-ES, …): load a table, pick what to optimize, press Run. Korean and English UI, for Windows and Linux.

![HeuriLab](docs/images/fit.png)

## 다운로드 · Download

[Releases](../../releases/latest)에서 내려받으세요. · Get the files from [Releases](../../releases/latest).

| 운영체제 · OS | 파일 · File | 비고 · Notes |
|---|---|---|
| Windows 10/11 (64-bit) | `HeuriLab-1.0.0-Setup.exe` | 설치 프로그램. 관리자 권한 필요 없음 · Installer, no admin rights needed |
| Windows 10/11 (64-bit) | `HeuriLab-1.0.0-windows-x64-portable.zip` | 설치 없이 압축만 풀어서 실행 · Unzip and run |
| Linux x86-64 | `HeuriLab-1.0.0-linux-x86_64.tar.gz` | 압축 해제 후 `./install.sh` · Unpack, then `./install.sh` |

- 인터넷 연결이 필요 없습니다(오프라인 동작). · Works fully offline.
- Linux는 glibc 2.28 이상(Ubuntu 20.04, Debian 10, RHEL 8 이후)이 필요합니다. Ubuntu에서 창이 뜨지 않으면 `sudo apt install libxcb-cursor0`를 실행하세요.
  Linux needs glibc 2.28 or newer (Ubuntu 20.04, Debian 10, RHEL 8 and later). If the window does not open on Ubuntu, run `sudo apt install libxcb-cursor0`.
- Windows SmartScreen이 "알 수 없는 게시자"라고 경고하면 **추가 정보 → 실행**을 누르세요. 프로그램에 코드 서명이 없어서 나오는 경고입니다.
  If Windows SmartScreen warns about an unknown publisher, choose **More info → Run anyway** (the program is not code-signed).

## 할 수 있는 것 · What it does

| 최적화할 것 · Problem | 입력 · Input | 결과 · Result |
|---|---|---|
| **식 계수 맞추기** · Fit a formula | X·Y 열, 식 종류(선형, 다항식, 지수, 거듭제곱, 로지스틱, 사인, 가우스) 또는 직접 쓴 식 · X/Y columns and a model, or your own formula | 계수, 맞춘 식, R², 잔차 · Coefficients, the fitted formula, R², residuals |
| **변수(특성) 선택** · Feature selection | 목표 열, 후보 열 (회귀·분류 자동 판단) · Target and candidate columns (regression or classification) | 가장 좋은 열 조합, 교차 검증 오차 · The best column subset and its cross-validated error |
| **경로 최적화 (TSP)** · Route optimisation | 좌표 열 2개 (평면 또는 위경도) · Two coordinate columns (plane or lat/lon) | 모든 지점을 도는 최단 경로 · The shortest route through every point |
| **사용자 수식 최소화** · Minimise a formula | 식, 변수 범위, 제약 조건, 정수 변수 (데이터 없이) · Formula, ranges, constraints, integer variables (no data) | 최솟값(또는 최댓값)과 그 위치 · The minimum (or maximum) and where it is |

그 밖에 · Also:
- **방법 비교** 화면: 같은 문제를 여러 방법으로 여러 번 풀고, 통계 검정(Mann-Whitney)으로 어느 방법이 확실히 나은지 알려 줍니다. · **Compare methods**: runs every method several times on the same problem and tests which are really better (Mann-Whitney).
- 결과 내보내기: 결과 표(CSV), 자세한 결과(CSV), 그래프(PNG), 설정과 수치(JSON). · Export: result table (CSV), details (CSV), chart (PNG), settings and numbers (JSON).
- CSV, TSV, TXT, Excel(xlsx) 파일을 읽습니다. 한글 CSV(UTF-8, CP949)도 됩니다. · Reads CSV, TSV, TXT and Excel; Korean CSV in UTF-8 or CP949 works.
- 예제 데이터가 함께 설치됩니다 (`examples` 폴더). · Example data is installed alongside (`examples` folder).

## 최적화 방법 · Methods

| 방법 · Method | 설명 · About |
|---|---|
| RDEx | 차분 진화, CEC 2025 경진대회 1위 · Differential evolution, CEC 2025 winner |
| L-SRTDE | 차분 진화, CEC 2024 경진대회 1위 · Differential evolution, CEC 2024 winner |
| CMA-ES | 재시작 진화 전략 · Evolution strategy with restarts |
| BRKGA | 편향 랜덤키 유전 알고리즘 · Biased random-key genetic algorithm |
| PSO | 입자 군집 (비교용) · Particle swarm (reference) |
| Random search | 최소 기준선 · Lower baseline |
| Bandit portfolio | 직접 고안: 이동 방식 6개를 톰슨 샘플링으로 골라 쓰는 하이퍼휴리스틱 · Own idea: a Thompson-sampling hyper-heuristic over six moves |
| Screened RDEx | 직접 고안: 대리 모델로 후보를 미리 걸러 계산 횟수를 아끼는 RDEx · Own idea: RDEx with surrogate pre-screening |

모든 방법은 [0, 1] 구간의 "랜덤 키" 위에서 동작하므로, 문제 4종 모두에 같은 방법을 쓸 수 있습니다.
Every method works on random keys in [0, 1], so all of them run on all four problems.

## 화면 · Screenshots

| | |
|---|---|
| ![식 맞추기](docs/images/fit.png) 식 계수 맞추기 · Fit a formula | ![변수 선택](docs/images/feature.png) 변수 선택 · Feature selection |
| ![경로](docs/images/route.png) 경로 최적화 · Route | ![수식](docs/images/formula.png) 제약 있는 수식 최소화 · Constrained formula |
| ![비교](docs/images/compare.png) 방법 비교 · Compare methods | ![English](docs/images/fit_en.png) English UI |

## 빠른 시작 · Quick start

1. 프로그램을 열고 오른쪽 위 **데이터 불러오기**로 `examples/cooling_curve.csv`를 엽니다. · Open `examples/cooling_curve.csv` with **Open data**.
2. **최적화** 화면에서 *식 계수 맞추기*, 식 종류 *지수*, Y = `temp_C`, X = `time_min`을 고릅니다. · On **Optimize**, choose *Fit a formula*, model *Exponential*, Y = `temp_C`, X = `time_min`.
3. **최적화 실행**을 누릅니다. · Press **Run**.

| 예제 파일 · Example | 써 볼 문제 · Try with |
|---|---|
| `cooling_curve.csv` | 식 계수 맞추기 (지수) · Fit (exponential) |
| `house_prices.csv` | 식 계수 맞추기 (선형), 변수 선택 · Fit (linear), feature selection |
| `machine_states.csv` | 변수 선택 (분류) · Feature selection (classification) |
| `korea_cities.csv` | 경로 최적화 (위경도 → km) · Route (lat/lon → km) |
| `points_120.csv` | 경로 최적화 (평면) · Route (plane) |
| (데이터 없음 · none) | 수식 최소화: 예제 식 7개 · Formula: 7 built-in examples |

예제 데이터는 도시 좌표(대략적인 도심 위치)를 빼면 모두 프로그램 시연용으로 만든 합성 데이터입니다.
Apart from the city coordinates (approximate city centres), the example data is synthetic, made for demonstration.

## 라이선스 · License

© 2026 CHJ ([Gansaw](https://github.com/Gansaw)). 무료로 사용할 수 있습니다. 소스 코드는 공개하지 않습니다. · Free to use. The source code is not published.
