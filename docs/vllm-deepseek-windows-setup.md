# Windows + RTX 5060 Ti에서 vLLM으로 DeepSeek 실행하기 (처음부터)

## 내 PC 사양

| 항목 | 값 |
|---|---|
| CPU | Intel Core Ultra 7 265K |
| GPU | NVIDIA RTX 5060 Ti **16GB** (16311MiB) |
| NVIDIA 드라이버 | CUDA 13.3 지원 (vLLM 요구 조건인 12.8 이상 충족) |
| OS | Windows 11 (빌드 10.0.26200) |
| 목표 모델 | DeepSeek-R1-Distill-Qwen **7B**로 테스트한 뒤 **14B AWQ**로 정식 사용 |

## 구조 한눈에 보기

```
Windows ─ NVIDIA 드라이버 (Windows에만 설치)
   └─ WSL2 (Windows 안의 리눅스 실행 환경)
        └─ Ubuntu
             └─ vLLM ─ DeepSeek 모델 (Hugging Face에서 다운로드)
```

vLLM은 **Linux 전용**이라 WSL2가 꼭 필요합니다.
WSL2가 끝내 동작하지 않으면 → [플랜 B: Ollama for Windows](#플랜-b-wsl-없이-ollama-for-windows로-실행)

## 명령어를 어디서 실행하나

| 프롬프트 모양 | 창 | 실행할 명령 |
|---|---|---|
| `PS C:\...>` | **PowerShell (관리자 권한)** | `wsl`, `dism`, `bcdedit`, `sfc`, `Get-Service` |
| `사용자이름@PC이름:~$` | **Ubuntu 터미널** | `nvidia-smi`, `curl`, `uv`, `python`, `vllm` |

> PowerShell 관리자 권한으로 여는 법: 시작 메뉴에서 "PowerShell" 검색 → 마우스 오른쪽 클릭 → **관리자 권한으로 실행**

---

## 0단계. 기존 설치 정리 (처음부터 다시 할 때만)

**PowerShell (관리자 권한)**

설치된 배포판 확인:

```powershell
wsl -l -v
```

배포판이 있으면 하나씩 삭제합니다. **그 안의 파일도 모두 지워집니다.**

```powershell
wsl --unregister Ubuntu-26.04
```

- 설정 → 앱 → 설치된 앱에서 **Ubuntu**를 제거합니다.
- WSL 자체를 제거합니다.

```powershell
wsl --uninstall
```

**재부팅**합니다.

---

## 1단계. 사전 점검

### 1-1. 가상화 켜져 있는지

작업 관리자 → 성능 → CPU → 오른쪽 아래 **가상화: 사용**인지 확인합니다.
"사용 안 함"이면 BIOS에서 **Intel VT-x / Virtualization Technology**를 켭니다.

### 1-2. Windows 에디션 확인

```powershell
(Get-CimInstance Win32_OperatingSystem).Caption
```

결과(Home / Pro 등)를 기록해 둡니다. Pro 이상이면 3-2단계를 추가로 진행합니다.

### 1-3. Windows 업데이트

설정 → Windows 업데이트에서 대기 중인 업데이트를 **모두 설치**하고 재부팅합니다.

---

## 2단계. Windows 시스템 파일 복구 ⚠️ 이번에 막힌 부분

**증상:**

- `vmcompute` 서비스가 없음
- DISM 진행률이 **37.8%에서 멈춤**

이 증상은 **Windows 구성 요소 저장소 손상**의 신호입니다. 이걸 먼저 고쳐야 다음 단계가 진행됩니다.

**PowerShell (관리자 권한)**

① 구성 요소 저장소 복구 (10~30분 걸리고, 중간에 멈춘 듯 보여도 기다립니다)

```powershell
DISM /Online /Cleanup-Image /RestoreHealth
```

② 시스템 파일 검사

```powershell
sfc /scannow
```

③ **재부팅**합니다.

### 2-1. DISM 복구도 실패하거나 멈출 때: Windows 재설치(파일 유지)

내 파일과 앱은 그대로 두고 Windows 시스템 파일만 새로 설치하는 방법입니다.

1. **설정 → 시스템 → 복구**로 갑니다.
2. **"Windows 업데이트로 문제 해결"** 항목의 **지금 다시 설치**를 누릅니다.
3. 1시간 안팎 걸리며, 끝나면 2단계를 다시 실행합니다.

> 해당 메뉴가 없다면 Microsoft 공식 "Windows 11 다운로드" 페이지의 **설치 도우미**로 같은 버전을 덮어 설치합니다. 이때 "개인 파일 및 앱 유지"를 선택합니다.

---

## 3단계. Windows 기능 켜기

**PowerShell (관리자 권한)**

### 3-1. 필수 기능 (모든 에디션)

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

```powershell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

```powershell
bcdedit /set hypervisorlaunchtype auto
```

> DISM이 특정 %에서 오래 멈추면 **20~30분 기다립니다.** 창을 닫거나 강제로 재부팅하지 마세요.
>
> 명령 대신 화면에서 켜는 방법:
> 1. **Win + R** → `optionalfeatures` → Enter
> 2. **Linux용 Windows 하위 시스템**과 **가상 머신 플랫폼**에 체크합니다.

### 3-2. Pro / Enterprise / Education 에디션만 추가

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Hyper-V-All /all /norestart
```

### 3-3. **재부팅**

### 3-4. 확인 (모두 통과해야 다음 단계로)

| 확인 | 명령 | 정상 결과 |
|---|---|---|
| 가상 머신 플랫폼 기능 | `Get-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform \| Select FeatureName, State` | `Enabled` |
| WSL 기능 | `Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux \| Select FeatureName, State` | `Enabled` |
| 하이퍼바이저 설정 | `bcdedit /enum \| findstr -i hypervisor` | `hypervisorlaunchtype Auto` |
| **가상 머신 서비스** | `Get-Service vmcompute` | **`Running`** ← 이번에 실패한 항목 |

`vmcompute`가 없으면 → 2단계(시스템 복구) 또는 2-1(Windows 재설치)로 돌아갑니다.

---

## 4단계. WSL 설치

**PowerShell (관리자 권한)**

```powershell
wsl --install --no-distribution
```

오류(예: `REGDB_E_CLASSNOTREG`)가 나면 직접 설치합니다.

1. https://github.com/microsoft/WSL/releases 에서 최신 **`wsl.x.x.x.x64.msi`**를 다운로드해 실행합니다.
2. **재부팅**합니다.

설치 확인 (버전 정보가 여러 줄 나오면 정상):

```powershell
wsl --version
```

---

## 5단계. Ubuntu 설치

**PowerShell (관리자 권한)**

설치 가능한 배포판 이름을 확인합니다.

```powershell
wsl --list --online
```

목록에 있는 이름으로 설치합니다. 예: `Ubuntu-24.04` 또는 `Ubuntu-26.04`

```powershell
wsl --install Ubuntu-24.04
```

다운로드 오류가 나면 `--web-download`를 붙입니다.

```powershell
wsl --install Ubuntu-24.04 --web-download
```

- `Enter new UNIX username:`이 나오면 영문 소문자로 사용자 이름을 정하고, 비밀번호를 입력합니다(입력해도 화면에 표시되지 않습니다).
- 이후 Ubuntu는 시작 메뉴에서 "Ubuntu"를 검색하거나 PowerShell에서 `wsl`을 입력해 실행합니다.

---

## 6단계. GPU 인식 확인

**Ubuntu 터미널**

```bash
nvidia-smi
```

**RTX 5060 Ti**와 **16311MiB**가 보이면 정상입니다.

> Ubuntu 안에는 NVIDIA 드라이버를 **설치하지 않습니다.** Windows 드라이버를 그대로 씁니다.

---

## 7단계. vLLM 설치

**Ubuntu 터미널**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

```bash
source ~/.bashrc && uv venv ~/vllm-env --python 3.12 && source ~/vllm-env/bin/activate
```

```bash
uv pip install vllm
```

PyTorch에서 GPU를 인식하는지 확인합니다. `True RTX 5060 Ti ...`가 나오면 정상입니다.

```bash
python -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

> RTX 50 시리즈(Blackwell)는 **CUDA 12.8 이상으로 빌드된 최신 vLLM / PyTorch**가 필요합니다. "지원하지 않는 GPU" 오류가 나면 아래로 최신 버전을 다시 설치합니다.
>
> ```bash
> uv pip install -U vllm
> ```

---

## 8단계. DeepSeek 실행

**Ubuntu 터미널**

### 8-1. 7B로 설치 확인

처음 실행하면 약 15GB를 다운로드합니다.

```bash
vllm serve deepseek-ai/DeepSeek-R1-Distill-Qwen-7B --max-model-len 8192 --gpu-memory-utilization 0.85
```

로그에 `Application startup complete`가 보이면 성공입니다.

### 8-2. 테스트

**새 Ubuntu 터미널**을 열고 실행합니다.

```bash
curl http://localhost:8000/v1/chat/completions -H "Content-Type: application/json" -d '{"model":"deepseek-ai/DeepSeek-R1-Distill-Qwen-7B","messages":[{"role":"user","content":"안녕하세요, 자기소개 해주세요"}]}'
```

> 답변 앞에 `<think>...</think>`로 생각 과정이 먼저 나오는 것은 정상입니다.

### 8-3. 14B AWQ로 업그레이드 (최종 추천 구성)

1. https://huggingface.co 에서 `DeepSeek-R1-Distill-Qwen-14B AWQ`를 검색합니다.
2. 다운로드 수가 많은 저장소를 골라 이름(`작성자/모델명`)을 복사합니다.
3. 아래 명령의 `<저장소이름>`에 넣어 실행합니다.

```bash
vllm serve <저장소이름> --quantization awq_marlin --max-model-len 8192 --gpu-memory-utilization 0.85
```

> AWQ 버전은 DeepSeek 공식이 아니라 **제3자가 변환한 것**입니다. 회사 업무용이라면 출처를 확인합니다.

### 8-4. 다음에 다시 실행할 때

```bash
source ~/vllm-env/bin/activate
```

그다음 8-1 또는 8-3의 `vllm serve ...` 명령을 실행합니다.

---

## 문제 해결 기록

| 증상 / 오류 | 원인 | 해결 |
|---|---|---|
| `Wsl/CallMsi/Install/REGDB_E_CLASSNOTREG` | WSL 설치 손상 | 4단계: GitHub에서 WSL msi를 받아 직접 설치 ✅ 해결됨 |
| `sh : 'sh' 용어가 ... 인식되지 않습니다` | Linux 명령을 PowerShell에서 실행 | Ubuntu 터미널(`~$`)에서 실행 |
| `wsl -l -v` → "설치된 배포가 없습니다" | Store에서 설치만 하고 첫 실행을 안 함 | Ubuntu를 열어 첫 실행 완료 |
| `WslRegisterDistribution failed with error: 0x80370114` | WSL2에 필요한 Windows 기능이 동작하지 않음 | 3단계 확인표 점검 |
| `Get-Service vmcompute` → 서비스 없음 | **Windows 구성 요소 손상** (기능은 `Enabled`인데 실제 구성 요소가 없음) | 2단계(DISM/SFC) → 안 되면 2-1(Windows 재설치) ⏳ **미해결** |
| `vmcompute.exe` 없음 + CBS 패키지 `VirtualMachinePlatform` 상태코드 5(제거 대기), `RebootPending` 있음 (2026-12-14 진단) | 끝나지 않은 Windows 서비스 작업이 재부팅을 기다리는 중 | 재부팅 → `deepseek-setup\1-windows-features.ps1`(관리자) → 재부팅 → `2-check.ps1` |
| DISM이 37.8%에서 멈춤 | 구성 요소 저장소 손상 | 2단계 → 2-1 |
| `Get-WindowsOptionalFeature ... 'System.Object[]'을(를) ...` | 기능 이름을 한 번에 두 개 넣음 | 기능 이름을 하나씩 넣어 실행 |
| vLLM 메모리 부족 (OOM) | VRAM 초과 | `--max-model-len 4096` 또는 `--gpu-memory-utilization 0.80` |

---

## 플랜 B: WSL 없이 Ollama for Windows로 실행

WSL2가 계속 실패하면, **Windows에서 바로 GPU를 쓰는 Ollama**로 먼저 사용을 시작할 수 있습니다. 혼자 테스트하고 업무에 써 보기에는 충분합니다.

1. https://ollama.com 에서 Windows용 설치 파일을 받아 설치합니다.
2. PowerShell(일반 권한)에서 실행합니다.

```powershell
ollama run deepseek-r1:14b
```

3. 다른 프로그램에서 API로 쓰려면 `http://localhost:11434`로 접속합니다(OpenAI 호환 주소: `http://localhost:11434/v1`).

| | Ollama (플랜 B) | vLLM (원래 계획) |
|---|---|---|
| WSL 필요 | ❌ | ✅ |
| 설치 난이도 | 매우 쉬움 | 중간 |
| 동시 사용자 | 소수 | 다수 (사내 서비스용) |
| LoRA 파인튜닝 모델 | GGUF로 변환해서 사용 | 어댑터를 바로 붙여 사용 |

> 나중에 WSL 문제가 해결되면 같은 PC에서 vLLM으로 옮기면 됩니다.

### 플랜 B 실제 구성 (2026-12-14 완료)

| 항목 | 값 |
|---|---|
| Ollama | 0.40.22 (`winget install Ollama.Ollama`) |
| 모델 | `deepseek-r1:14b` (9GB, 100% GPU, 초당 약 43토큰) |
| 문맥 길이 | 16384 (`OLLAMA_CONTEXT_LENGTH`, 사용자 환경변수) + `OLLAMA_FLASH_ATTENTION=1`, `OLLAMA_KV_CACHE_TYPE=q8_0` |
| 서류작업 화면 | Open WebUI (`uv tool install --python 3.11 open-webui`) → http://localhost:3000 |
| 실행 | 바탕화면 **DeepSeek 서류작업** 바로가기 (= `C:\Users\PCN\deepseek-setup\start-ollama.ps1`) |
| 데이터 위치 | 대화·업로드 문서: `C:\Users\PCN\openwebui-data`, 모델: `C:\Users\PCN\.ollama\models` |

### WSL 막힌 원인 (2026-12-14 진단)

`VirtualMachinePlatform` 켜기가 15.1%에서 멈춤 → CBS 로그에 Windows 업데이트 다운로드가 `0 of 0 bytes`로 2초마다 재시작. 이 PC에 해당 구성 요소 원본이 없고 Windows 업데이트로도 받지 못하는 상태. **해결: 2-1(Windows 재설치, 파일 유지)** 후 `deepseek-setup\1-windows-features.ps1` 다시 실행.
