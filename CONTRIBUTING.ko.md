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

## 실제 사용 경험으로 의존성 개선하기

앱을 만들다 보면 사용하는 라이브러리, 프레임워크, 도구, 언어에서 문제를
발견할 수 있습니다. 한 앱에서만 재현되더라도 원인을 살펴보세요. 먼저 공개
API와 실제 사용 중인 버전을 확인합니다. 이미 해결할 수 있는 API가 있다면
그 기능을 사용하고, 다음 사람이 쉽게 찾을 수 있도록 예제를 보완하세요.

예를 들어 jpm 검색창에서 백스페이스를 눌렀을 때 한 글자의 일부만 지워진다면
tui에서 글자 경계 계산을 검사하세요. 공통 편집 기능을 tui에서 고치고 jpm
검색창에서도 확인합니다. 패키지 필터링 규칙은 jpm에 둡니다. 앞으로 추가될
프로젝트에도 같은 원칙을 적용합니다. GUI 앱에서 대화 상자마다 Tab 키로
포커스를 옮기는 코드를 작성한다면 그 기능을 프레임워크에 추가할 수 있습니다.
설명서를 쓰면서 생성된 링크를 매번 고쳐야 한다면 Folio의 링크 생성을 살펴보세요.

문제가 생긴 지점부터 의존성을 따라가며 원인을 찾으세요. 라이브러리로 의도를
자연스럽게 표현하기 어려울 때 언어 규칙을 검토합니다. 정상 동작과 실패 사례를
검사하고 실제 호출부를 옮긴 뒤 필요 없어진 우회 코드를 지웁니다. 남은 제약은
최소 재현 예제와 사용자에게 미치는 영향, 고칠 위치를 함께 설명하세요.

### 로컬에서 의존성 변경 시험하기

의존성을 쓰는 프로젝트의 매니페스트가 지정한 버전을 기준으로 삼습니다.
아래 예제는 지정한 브랜치에 변경 사항을 커밋한 경우입니다. 로컬에서 가져오면
원본 URL은 유지하고 원격 저장소에 접속하지 않습니다.

jpm의 패키지 탐색 화면에서 쓰는 tui 기능을 바꿨다면 `prepare`를 마친 뒤
작업 공간 루트에서 다음 명령을 실행하세요.

```sh
export JIHOOP="$PWD/jihoop/out/jihoop"
./tui/dev test
(cd jpm && "$JIHOOP" update tui --local ../tui)
./jpm/dev test
```

Script와 jpm이 모두 쓰는 Jihoop 기능을 변경했다면 두 곳을 함께 갱신합니다.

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
