<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <strong>한국어</strong><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# Antigravity ACP bridge

OpenAI Responses와 호환되는 클라이언트와 기존 Google Antigravity ACP 설치 간의 로컬 어댑터입니다. 이는 독립 프로젝트이며 Google 또는 OpenAI의 공식 제품이 아닙니다. 당신은 upstream 실행 파일, 자신의 승인된 로그인 정보, 로컬에서 생성된 브리지 토큰을 제공해야 합니다; 이 저장소에는 실행 파일, 계정 인증 정보, 구독 또는 개인 설정은 포함되어 있지 않습니다.

```text
Codex / Responses client -> loopback HTTP bridge -> isolated agy ACP -> upstream
                                  |
                                  +-> client-side tool requests (when enabled)
```

브리지는 스트리밍 및 비스트리밍 응답 요청, 모델 목록, 클라이언트 측 도구 호출, 이미지 중복 제거, 컨텍스트 압축을 지원합니다. ACP의 텍스트 예산이 초과되면 첫 번째 작업, 가장 최근 사용자 메시지 및 최근 기록을 우선시하고 생략된 콘텐츠를 표시합니다. 너무 큰 가장 최근 사용자 메시지는 침묵 상태로 삭제하는 대신 거부합니다. 또한 특정 ACP 중단을 인식할 수 있으며 기존 마감 기한 내에서 한 번 다시 시도할 수 있습니다. 느린 스트리밍 요청의 경우 호환 가능한 클라이언트가 연결된 상태를 유지하도록 `response.in_progress` 이벤트를 발행합니다. 이러한 이벤트는 상류 진행 상황을 보장하지는 않습니다.

## 보안 경계

- HTTP 리스너는 루프백 주소만을 허용하며, 모델 엔드포인트에는 bearer 토큰이 필요합니다. 해당 토큰을 가진 다른 프로세스는 이를 사용할 수 있습니다.
- 예상 SHA-512은 구성된 `agy` 실행 파일을 지정합니다. 해시는 파일이 지정한 해시값과 일치하는지만 확인합니다; 설정 전에 신뢰할 수 있는 소스를 사용하여 실행 파일과 해시값을 확인하십시오.
- ACP 런타임은 격리되어 있습니다; 네이티브 ACP 도구는 비활성화되며, 권한 요청은 취소되고, 네이티브 도구 호출 업데이트는 요청을 중단합니다. 클라이언트 측 도구는 여전히 클라이언트 자체의 권한 하에서 실행될 수 있습니다.
- 계정, 요금 제한, 가용성, 지역 접근 및 적절한 사용은 업스트림 제공업체에 의해 결정됩니다. 이 프로젝트는 이를 보장할 수 없습니다.

원격 접속을 활성화하기 전에 [보안 참고 사항](docs/security.md)과 선택적 [SSH 및 네트워크 설계](docs/ssh-and-network.md)를 참조하십시오.

## 빠른 시작

요구 사항: Python 3.9 이상, 작동하는 Antigravity ACP 실행 파일 및 승인된 네이티브 로그인. 모델 ID는 상위 계정에서 제공하는 경우에만 사용할 수 있습니다. 브리지는 Python 패키지가 필요하지 않습니다.

1. 업스트림 바이너리를 확인하고 신뢰할 수 있는 소스에서 예상되는 SHA-512 값을 얻으세요. 그런 다음 **새로운** 개인 디렉터리를 생성하세요(기존 경로는 절대 덮어쓰이지 않습니다):

   ```sh
   python3 bootstrap.py --agy /path/to/verified/agy \
     --sha512 YOUR_VERIFIED_SHA512 --client-version YOUR_CLIENT_VERSION
   ```

Windows에서는 PowerShell에서 `py -3`과 `agy.exe`의 경로를 사용해 해당 명령을 실행하세요. 새로운 위치를 선택하려면 `--root /path/to/new-dir`를 추가하세요. 스크립트는 config 경로를 출력하지만 생성된 토큰은 절대 출력하지 않습니다.

2. 그 경로로 브리지를 검증하고 시작:

   ```sh
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json --check-only
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json
   ```

공백이 포함된 인용 경로. 기본 URL은 `http://127.0.0.1:18045`입니다; `GET /health`은 인증되지 않았으며, `/v1/models`과 `/v1/responses`는 `auth_token.txt`의 토큰을 필요로 합니다. 설정 디렉터리를 비공개로 유지하십시오.

3. `http://127.0.0.1:18045/v1`과 bearer 토큰을 사용하여 Responses 클라이언트를 연결하십시오. 격리된 Codex 예시는 [docs/codex.md](docs/codex.md)에 있습니다. 선택적 CC Switch 도우미는 로컬 제공자 데이터를 수정할 수 있습니다; 활성화 명령을 사용하기 전에 구성 내용을 검토하고 백업하십시오.

## 테스트

```sh
python3 -B -m unittest -v test_bootstrap.py test_antigravity_acp_bridge.py
```

테스트는 가짜 ACP 실행 파일과 루프백 HTTP 서버를 사용하며, 업스트림 로그인은 필요하지 않습니다. Windows에서는 `py -3 -B -m unittest ...`을 사용합니다. 선택적 라우터 보호 장치는 해당 디렉터리에 설명된 별도의 격리된 테스트 스위트를 가지고 있습니다.

## 제한 사항

애드온은 완전한 Responses API가 아니라 하위 집합 구현입니다. 모델 가용성과 ACP 동작은 변경될 수 있습니다. 이미지 기록은 20 MiB 예산 내에서 중복 제거되며, 생략된 이미지는 콘텍스트에서 표시됩니다. 요청 본체는 64 MiB로 제한됩니다. 긴 텍스트 기록은 전송 전 축소되므로, 오래된 세부 정보를 위해 새 요약 또는 파일 참조가 필요할 수 있습니다. 메모리 내 `previous_response_id` 캐시는 프로세스별이며 재시작 시에도 유지되지 않습니다.

업스트림 ACP 실행 파일과 이 브리지는 프로덕션 지원을 약속하는 것은 아닙니다. 기존 설치와 통합하기 전에 변경 사항을 검토하고 로컬 파일을 보호하며 별도의 작업 공간을 사용하십시오.
