# Blender MCP와 Codex 연동하기 (Windows)

이 문서는 Windows에서 **Blender MCP**를 설치하고 Blender를 **Codex CLI/IDE 확장**과 연결하는 전체 과정을 정리한 가이드입니다.

검증일: 2026-08-25

## 1. 어떻게 연결되는가

```text
Codex
  └─ stdio로 blender-mcp 실행 (uvx)
       └─ localhost:9876 TCP 연결
            └─ Blender의 "Interface: Blender MCP" 애드온
                 └─ 현재 열린 .blend 장면 조회·수정
```

Codex에 MCP 서버를 한 번 등록하면 설정은 유지됩니다. 다만 실제 작업할 때는 **Blender가 실행 중이어야 하며**, Blender 안에서 **MCP 서버도 시작된 상태**여야 합니다.

## 2. 준비물

- Blender 3.0 이상
- Codex CLI 또는 Codex IDE 확장
- `uv`/`uvx`
- Blender MCP 애드온

이 문서를 작성하며 확인한 PC 환경은 다음과 같습니다.

| 항목 | 확인된 값 |
|---|---|
| 운영체제 | Windows |
| Blender | 5.2 |
| Blender 실행 파일 | `C:\Program Files\Blender Foundation\Blender 5.2\blender.exe` |
| 내려받은 애드온 | `C:\Users\user\Downloads\addon.py` |
| Blender MCP 기본 포트 | `9876` |

## 3. `uv`와 `uvx` 설치

PowerShell을 열고 Blender MCP 원본 저장소에서 안내하는 공식 `uv` 설치 명령을 실행합니다.

```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

설치가 끝나면 PowerShell을 완전히 닫았다가 다시 열고 확인합니다.

```powershell
uvx --version
```

버전이 출력되면 정상입니다. `uvx`를 찾을 수 없다고 나오면 새 터미널을 연 뒤 다시 확인합니다.

## 4. Blender MCP 애드온 설치

### 방법 A: 이미 `addon.py`를 내려받은 경우

1. Blender를 실행합니다.
2. 위 메뉴에서 **Edit → Preferences**를 엽니다.
3. 왼쪽에서 **Add-ons**를 선택합니다.
4. 오른쪽 위의 메뉴 버튼을 누르고 **Install from Disk...** 또는 **Install...**을 선택합니다.
5. 내려받은 `addon.py`를 선택합니다.
6. 검색창에 `Blender MCP`를 입력합니다.
7. **Interface: Blender MCP** 왼쪽 체크박스를 켭니다.

이 PC에서는 다음 파일을 선택했습니다.

```text
C:\Users\user\Downloads\addon.py
```

### 방법 B: 명령으로 자동 설치하는 경우

새 설치 또는 애드온 업데이트에는 원본 프로젝트가 안내하는 다음 명령을 사용할 수 있습니다.

```powershell
uvx blender-mcp install-addon
```

Blender가 설치된 애드온 경로를 확인하려면 다음 명령을 사용합니다.

```powershell
uvx blender-mcp addon-paths
```

자동 설치 후 Blender를 다시 실행하거나, **Edit → Preferences → Add-ons**에서 **Interface: Blender MCP**를 껐다가 다시 켭니다.

## 5. Blender에서 MCP 서버 시작

1. Blender의 기본 **3D Viewport** 화면으로 돌아갑니다.
2. 마우스를 3D Viewport 위에 놓고 `N` 키를 눌러 오른쪽 사이드바를 엽니다.
3. 사이드바의 **BlenderMCP** 탭을 선택합니다.
4. 포트가 `9876`인지 확인합니다.
5. **Start MCP Server**를 누릅니다.

애드온 버전에 따라 버튼이 **Connect to Claude**처럼 표시될 수도 있습니다. 이름이 달라도 Blender MCP 연결을 시작하는 버튼을 누르면 됩니다.

> Blender를 새로 실행한 뒤 연결이 안 된다면 이 단계의 버튼을 다시 눌렀는지 먼저 확인하세요.

## 6. Codex에 Blender MCP 등록

Windows에서는 GUI 프로그램이 `uvx`의 PATH를 못 찾는 경우를 줄이기 위해 `cmd /c`로 감싸 등록합니다.

### 명령 프롬프트(CMD)에서 실행

```bat
codex mcp add blender -- cmd /c uvx blender-mcp
```

### PowerShell에서 `codex.ps1` 실행 정책 오류가 나는 경우

이 PC에서는 PowerShell의 스크립트 실행 정책 때문에 `codex`를 바로 실행할 수 없었습니다. 이 경우 다음처럼 실행합니다.

```powershell
cmd /c codex mcp add blender -- cmd /c uvx blender-mcp
```

이미 `blender`라는 항목이 등록되어 있으면 먼저 현재 설정을 확인합니다.

```powershell
cmd /c codex mcp get blender
```

필요할 때만 기존 항목을 지우고 다시 등록합니다.

```powershell
cmd /c codex mcp remove blender
cmd /c codex mcp add blender -- cmd /c uvx blender-mcp
```

## 7. 등록 상태 확인

PowerShell에서 다음 명령을 실행합니다.

```powershell
cmd /c codex mcp list
```

정상 등록 예시는 다음과 같습니다.

```text
Name     Command  Args                Status
blender  cmd      /c uvx blender-mcp  enabled
```

더 자세히 확인하려면 다음 명령을 사용합니다.

```powershell
cmd /c codex mcp get blender
```

확인해야 할 핵심 값은 다음과 같습니다.

```text
enabled: true
transport: stdio
command: cmd
args: /c uvx blender-mcp
```

Codex CLI, Codex IDE 확장, ChatGPT 데스크톱 앱은 같은 Codex 호스트에서 MCP 설정을 공유합니다. 등록 직후 IDE 확장에서 보이지 않으면 확장을 재시작합니다.

## 8. 실제 연결 테스트

먼저 다음 상태인지 확인합니다.

1. Blender가 실행 중입니다.
2. 확인할 `.blend` 파일이 Blender에 열려 있습니다.
3. 오른쪽 **BlenderMCP** 탭에서 MCP 서버를 시작했습니다.
4. Codex를 재시작했거나 MCP 설정이 반영된 상태입니다.

그다음 Codex에 다음처럼 요청합니다.

```text
Blender의 현재 장면을 확인해서 Cube, Camera, Light가 있는지 알려줘. 아직 수정하지 마.
```

Codex가 현재 장면의 `Cube`, `Camera`, `Light`를 조회해 알려주면 연결이 완료된 것입니다. 조회만 시키고 싶을 때는 **"아직 수정하지 마"**를 함께 적는 것이 안전합니다.

## 9. 이후 매번 사용하는 순서

최초 등록을 다시 할 필요는 없습니다. 보통 다음 네 단계만 반복하면 됩니다.

1. Blender 실행
2. 작업할 `.blend` 파일 열기
3. `N` → **BlenderMCP** → **Start MCP Server**
4. Codex에서 장면 조회 또는 수정 요청

Blender 실행 파일을 직접 열려면 다음 경로를 사용합니다.

```text
C:\Program Files\Blender Foundation\Blender 5.2\blender.exe
```

## 10. 자주 생기는 문제

### Codex가 Blender에 연결하지 못함

- Blender가 실행 중인지 확인합니다.
- Blender의 **BlenderMCP** 탭에서 서버를 시작했는지 확인합니다.
- 포트가 기본값 `9876`인지 확인합니다.
- Codex 또는 IDE 확장을 재시작합니다.
- 다른 MCP 클라이언트가 같은 Blender MCP 인스턴스를 동시에 실행하고 있지 않은지 확인합니다.

### `uvx` 명령을 찾을 수 없음

PowerShell을 완전히 닫았다가 다시 열고 아래 명령을 확인합니다.

```powershell
where.exe uvx
uvx --version
```

경로가 출력되지 않으면 `uv` 설치를 다시 확인합니다.

### 애드온이 Blender 목록에 나타나지 않음

- 검색어를 `Blender MCP`로 입력합니다.
- Blender를 재시작합니다.
- `addon.py` 대신 자동 설치를 다시 실행해 봅니다.

```powershell
uvx blender-mcp install-addon
```

### 업데이트 후 연결이 이상함

```powershell
uvx blender-mcp install-addon
```

그다음 Blender에서 애드온을 껐다가 다시 켜거나 Blender를 재시작하고, MCP 서버를 다시 시작합니다.

### 작업 중인 장면이 망가질까 걱정됨

Blender MCP는 Blender 안에서 Python 코드를 실행할 수 있으므로 강력한 대신 주의가 필요합니다.

- 중요한 작업 전 `.blend` 파일을 저장합니다.
- 큰 수정 전에는 다른 이름으로 백업합니다.
- 먼저 "현재 장면을 확인해줘. 수정하지 마"처럼 읽기 전용 요청으로 연결을 시험합니다.
- 삭제나 전체 교체 요청에는 정확한 대상 이름을 적습니다.

## 11. 참고 자료

- [OpenAI 공식 Codex MCP 문서](https://developers.openai.com/codex/mcp)
- [Blender MCP 원본 GitHub 저장소](https://github.com/ahujasid/blender-mcp)
- [uv 공식 설치 문서](https://docs.astral.sh/uv/getting-started/installation/)

Blender MCP는 Blender 자체 또는 OpenAI가 만든 공식 Blender 기능이 아닌 서드파티 오픈 소스 연동 도구입니다.
