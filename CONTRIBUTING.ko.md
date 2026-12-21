# Jihoop 프로젝트에 기여하기

[English](https://github.com/jihoop-lang/.github/blob/main/CONTRIBUTING.md) · [프로젝트 안내](https://jihoop-lang.github.io/ko/)

한 도구만 수정할 때는 해당 저장소의 README부터 확인하세요. 여러 도구를 함께
검사하려면 Linux x86-64 또는 AArch64에서 다음과 같이 작업 공간을 준비합니다.

```sh
mkdir jihoop-project
cd jihoop-project
for name in .github jihoop jihoop-script tui jpm jsh folio libmath jihoop-lang.github.io; do
    git clone "https://github.com/jihoop-lang/$name.git"
done
ln -s .github/AGENTS.md AGENTS.md
./.github/dev prepare
./.github/dev test
```

공통 [에이전트 지침](AGENTS.md)은 .github 저장소에 있습니다. 작업 공간에
기존 지침이 있으면 그대로 두고 필요한 경우 공통 지침 링크를 추가하세요.
`prepare`는 시드로 Jihoop을 빌드하고 Script를 준비한 뒤 옆 저장소에서
잠금 파일에 지정된 커밋을 가져와 앱을 빌드합니다. 사용자가 설치한 도구는
그대로 둡니다. `test`는 임시 경로에 두 컴파일러와 라이브러리, 앱을 설치합니다.
Script의 네이티브 연동, 올바른 증명과 잘못된 증명의 구분, jsh 파이프라인,
Folio 설명서 빌드를 확인합니다.

`./.github/dev verify`는 준비부터 네이티브 테스트와 설치 검증까지 실행합니다.
Node와 QEMU로 다른 타깃도 확인하려면 `--cross`를 추가하세요. 이때 다른 Linux
아키텍처에서 jpm, jsh, Folio, tui도 실행합니다. 에뮬레이터가 `PATH`에 없으면
`QEMU_AARCH64` 또는 `QEMU_X86_64`에 경로를 지정하세요. 사이트 빌드,
다운로드, 설치 프로그램과 브라우저 예제는 `--sites`로 확인합니다.
사이트에 예전 Jihoop 릴리스가 필요한 예제가 있으므로 전체 Git 이력을
받아 두세요. libmath 테스트에는 Python 3이 필요합니다. libmath와 프로젝트
웹사이트 검사는 해당 저장소가 있을 때 실행합니다.

## 사용 중 발견한 문제로 언어 개선하기

먼저 불편이나 실패를 재현하는 가장 작은 프로그램을 만드세요. 컴파일러,
Script와 다른 앱에서도 같은 우회가 반복되는지 확인합니다. 재사용하는 동작은
해당 언어의 표준 라이브러리에, 앱 고유의 정책은 앱에 둡니다. 라이브러리로
의도를 자연스럽게 표현하기 어려울 때 언어 규칙을 검토하세요. 성공과 거부
사례를 함께 검사하고 실제 호출부를 옮긴 다음 필요 없어진 코드를 지웁니다.
남은 제약은 재현 예제와 소스 위치를 함께 설명하세요.

Jihoop의 로컬 변경을 커밋했다면 소비자 프로젝트가 선언한 브랜치에 그 커밋이
있는지 확인하세요. 아래 명령은 그 브랜치의 커밋으로 잠금 항목을 갱신합니다.
원본 URL은 유지하고 원격 저장소에 접속하지 않습니다.

```sh
export JIHOOP="$PWD/jihoop/out/jihoop"
(cd jihoop-script/compiler && "$JIHOOP" update jihoop --local ../../jihoop)
(cd jpm && "$JIHOOP" update jihoop --local ../jihoop)
./.github/dev verify
```

기존 잠금 파일을 재현할 때는 `fetch --local 이름 경로`를 씁니다. 빌드 스크립트에서
직접 의존성 경로를 찾으려면 `jihoop path 이름`을 호출하세요. 오프라인으로
조회하며 잠금 파일을 변경하지 않습니다. `update`는
이번 변경에 필요한 항목에만 사용하세요. 잠금 파일이나 CI에서 참조할 커밋을
원본 저장소에 먼저 올려야 다른 사람도 같은 상태로 빌드할 수 있습니다.

## 도구를 선택하는 기준

- 네이티브 프로그램, 증명 커널, Linux 인터페이스에는 jihoop을 사용합니다.
  컴파일러는 별도의 Script 설치 없이도 처음부터 빌드할 수 있어야 합니다.
- 빌드 자동화, 테스트, 성능 측정은 Jihoop Script로 작성하고 셸 진입점은 짧게 유지합니다.
  대화형 도구는 [tui의 공용 PTY 도구](https://github.com/jihoop-lang/tui/tree/main/testing)로 검사합니다.
- 대화형 예제와 파이프라인에는 jsh를 사용합니다. 기본 설정에서 재현할 수 있도록 필요한 프로그램을 명시합니다.
- 명령을 배포할 때는 [jpm 목록](https://github.com/jihoop-lang/jpm/blob/main/registry.jpm)에 영어와 한국어 설명을 함께 등록합니다.
- 설명서는 Folio로 만들고 `folio serve DIR`로 결과를 확인합니다. 두 언어의 예제와 탐색 경로를 함께 검사합니다.

변경을 제안하기 전에 해당 저장소의 테스트를 실행하세요. 테스트를 이식할 때는
성공 결과와 실패 조건을 모두 비교하고 검사에 필요한 외부 도구를 기록하세요.
