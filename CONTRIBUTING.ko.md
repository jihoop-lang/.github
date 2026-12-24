# Jihoop 프로젝트에 기여하기

[English](https://github.com/jihoop-lang/.github/blob/main/CONTRIBUTING.md) · [프로젝트 안내](https://jihoop-lang.github.io/ko/)

한 도구만 수정할 때는 해당 저장소의 README부터 확인하세요. 여러 도구를 함께
검사하려면 Linux x86-64 또는 AArch64에서 다음과 같이 작업 공간을 준비합니다.

```sh
mkdir jihoop-project
cd jihoop-project
for name in .github jbuild jihoop jihoop-script tui compress image gui jway jterm jem jpm jsh folio libmath jihoop-lang.github.io; do
    git clone "https://github.com/jihoop-lang/$name.git"
done
ln -s .github/AGENTS.md AGENTS.md
./jbuild/bootstrap
export PATH="$PWD/jbuild/out:$PATH"
jbuild build
jbuild test installed
```

공통 [에이전트 지침](AGENTS.md)은 .github 저장소에 있습니다. 기존 작업 공간 지침이
있으면 그대로 사용하세요. `./jbuild/bootstrap`은 Jihoop에 포함된 시드만으로
jbuild를 만듭니다. `jbuild build`는 각 잠금 파일의 커밋을 이웃 저장소의 Git
이력에서 가져와 두 언어와 앱을 빌드합니다. 이미지와 GUI 프로젝트를 생략해도
jpm 0.2.0에 필요한 compress 저장소는 준비하세요. `jbuild test installed`는 임시 경로에
컴파일러와 라이브러리, jbuild, jpm, jsh, Folio를 설치해 함께 검사합니다.
사용자가 설치한 도구는 그대로 둡니다.

## 테스트 찾고 실행하기

작업 공간 루트에서는 [테스트 계획](build.jbuild)에 등록한 저장소를 함께 볼 수 있습니다.
처음 한 번 빌드한 뒤에는 아래 명령을 원하는 순서로 실행하세요.

```sh
jbuild test --groups
jbuild test --list
jbuild test --list --filter Unicode
jbuild test --show jsh:terminal/editing
jbuild test jsh:terminal/editing
jbuild test jsh:terminal tui:unit
jbuild test jsh
jbuild -C jsh test terminal/editing
jbuild test
```

첫 네 명령은 목록과 정의만 읽습니다. `--list`는 각 항목의 파일과 줄 번호를,
`--show`는 공통 준비 과정, 입력과 기대 결과까지 보여줍니다. 여러 이름을 함께
지정해도 같은 검사는 한 번만 실행합니다. 저장소 안에서는 앞의 저장소 이름을
뺍니다. 다른 도구에서 목록을 읽을 때는 `jbuild test --json`을 쓰세요.

진입점과 의존성은 `jihoop.jihoop`에 그대로 두고 테스트는 `build.jbuild`에 묶음별로
등록하세요. 내용이 길어지면 주제에 따라 `.jtest` 파일로 나누고 `include`로
연결합니다. 항목마다 확인할 동작을 설명하고 기대 결과를 적습니다.
`jihoop init`으로 만든 프로젝트에서는 다음과 같이 `build.jbuild`를 시작할 수 있습니다.

```text
group greeting "명령줄 인사" {
    test hello "기본 인사를 한 줄로 출력한다" {
        run stdout "Hello, jihoop!\n" stderr ""
    }
}
```

`jbuild test greeting/hello`로 이 항목만 검사할 수 있습니다.
표 형식, 네이티브 검사, Script 블록과 공통 준비 과정은
[jbuild 안내서](https://github.com/jihoop-lang/jbuild/blob/main/README.ko.md)를 참고하세요.

## 개발, 설치와 릴리스

개발할 때는 `jbuild build`나 `jbuild run`을 사용합니다. 프로그램 매니페스트에는
실행에 필요한 의존성을 두고 테스트 도구는 `testing/jihoop.jihoop` 같은 별도
매니페스트에 둡니다. 설치할 데이터 파일은 `release.jbuild`에 선언합니다.
예를 들어 jterm은 `tree "@gui/assets" "assets"`로 고정된 gui 커밋의 글꼴을 포함합니다.

`jpm install 이름`은 선택한 커밋, CPU와 운영체제에 맞는 GitHub 릴리스를 찾습니다.
해당 빌드가 없으면 jpm이 `jbuild stage`를 호출해 현재 컴퓨터용 설치 파일을
만듭니다. 한 가지 방식만 쓰려면 `--binary` 또는 `--source`를 지정하세요.
패키지 버전과 일치하는 태그를 푸시했을 때만 GitHub Actions에서
`jbuild release`를 실행해 Linux x86-64와 AArch64 패키지를 게시합니다.
jbuild 0.2.0부터는 추가로 지원하는 호스트에 맞춰 `release.jbuild`에
`target "aarch64-macos"` 또는 `target "x86_64-windows"`를 선언할 수 있습니다.
릴리스 작업은 개발용 계획과 테스트 도구를 건너뜁니다.
[jbuild 액션](https://github.com/jihoop-lang/jbuild/blob/main/action.yml)을 참고하세요.

## 검증 범위

평소에는 변경한 동작과 그 영향을 받는 사용처만 검사하세요. 예를 들어
`jbuild test jihoop:programs/hello` 또는 `jbuild test libmath:programs/winding`을
실행합니다. 각 저장소의 기본 테스트는 main 푸시와 풀 리퀘스트에서 GitHub
Actions가 실행합니다. 작업 공간 저장소는 설치를 검사합니다. 푸시한 뒤에는
결과를 기다리지 않고 다음 작업을 진행해도 됩니다.

Jihoop 릴리스 커밋을 준비한 뒤 해당 버전 태그를 푸시하면
[릴리스 CI](https://github.com/jihoop-lang/jihoop/blob/main/.github/workflows/release.yml)가
컴파일러를 검사하고 시드를 재현한 뒤 검증한 파일을 공개합니다.
아래 명령은 직접 문제를 조사할 때 사용할 수 있습니다.

`jbuild test`는 설치 검사를 포함한 모든 기본 묶음을 실행합니다. 전체 이력이 있는 Git
저장소와 가상 터미널, curl, Node.js, 기본 Linux 도구가 필요합니다. 일부 검사는
로컬 소켓을 엽니다. jway, compress, image, gui, jterm, jem, libmath와 프로젝트
홈페이지는 저장소가 있을 때 목록에 들어갑니다.
`jbuild -C jterm build`로 [jterm](https://github.com/jihoop-lang/jterm)을 빌드하고
`jbuild test jterm:grid/reflow`로 줄 재배치를 검사합니다. 단독 빌드는 잠금 파일에
고정된 compress, image, gui, tui 릴리스를 받습니다. 작업 공간 빌드는 각 저장소의
로컬 Git 이력을 사용할 수 있습니다. jterm 옆에 이 저장소가 모두 있으면
`jbuild -C jpm test workspace/jterm`으로
설치한 글꼴과 jway 없는 오프라인 재빌드를 확인하세요. jpm Pages 워크플로에서는
설치기 전용 도구로도 같은 과정을 확인합니다.
키보드 입력에는 libxkbcommon을 씁니다.

[Jem](https://github.com/jihoop-lang/jem)을 jterm 및 그 의존성 옆에 두면
`jbuild build`가 각 저장소에서 편집기의 잠금 파일에 지정된 커밋을 가져옵니다.
`jbuild -C jem build`로 편집기를 빌드하고 `jbuild test jem:buffers/state`로
버퍼마다 커서 위치와 실행 취소 기록이 유지되는지 확인하세요.
`jbuild test image:codecs/memory gui:images/player jterm:images/inline jem:buffers/images`로
이미지 디코딩과 재생, 두 앱의 이미지 처리를 확인하세요.

전용 화면에서 검사하려면 gui와 jterm 옆에 [jway](https://github.com/jihoop-lang/jway)
저장소를 두고 작업 공간에서 빌드한 Jihoop과 Jihoop Script를 쓰세요.
jway는 헤드리스 컴포지터를 포함하는 작은 Linux Wayland 서버입니다.
기본 빌드에는 Jihoop만 필요합니다.
GUI와 터미널 검사는 필요할 때 서버를 빌드한 뒤 전용 소켓을 열고 상속한
제어 채널로만 입력을 보냅니다. 앱은 Vulkan으로 그립니다. 다음 명령은
데스크톱 없이 실행할 수 있습니다.

```sh
jbuild -C jway build
jbuild test jway:protocol/pixels jway:control/stream
jbuild test gui:headless/shm jterm:headless/mouse jterm:wayland/composition
```

```sh
jbuild test jihoop:bootstrap libmath:script
jbuild test :cross
jbuild test :site
jbuild test --all
```

첫 세 명령은 시드와 컴파일러 재현, 독립적인 증명 계산, QEMU와 WASI 대상,
웹사이트 빌드와 설치 프로그램, 브라우저 워커 검사를 선택합니다.
`:cross`에서는 다른 Linux 아키텍처로 앱도 실행합니다. 에뮬레이터가 `PATH`에
없으면 `QEMU_AARCH64` 또는 `QEMU_X86_64`로 지정하세요. 사이트 검사에는
설명서가 참조하는 예전 릴리스도 사용합니다.

`--all`은 **모든 선택 검사**를 포함합니다. `jbuild test --groups`로 각 묶음의
요구 사항을 확인하세요. 전체 작업 공간에서는 Agda, C 컴파일러와 Vulkan 헤더,
Vulkan 드라이버, SPIRV-Tools, 실제 Wayland 디스플레이도 사용합니다.
jterm의 일부 상호작용 검사는 Bash, Vim 또는 tmux를 씁니다. 선택 항목인
KWin 검사는 가상 Wayland 화면과 별도의 D-Bus 세션, Qt 6 qdbus를 씁니다.
입력기 검사에는 Fcitx 5 또는 IBus Wayland 패널과 해당 한글 엔진이 필요합니다.
창 검사에는 Spectacle과 ImageMagick을 씁니다.
DMA-BUF 가져오기 검사는 하드웨어 GPU에서 EGL과 GLES 2를 씁니다.
`:browser`는 `NODE_PATH`에서 `playwright-core`와
`axe-core`를 찾고 `CHROME`으로 지정한 Chromium을 사용합니다. 로컬 Folio가
브라우저 검사마다 임시 서버를 엽니다.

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
태그나 커밋을 고정했다면 먼저 `jihoop.jihoop`에 새 태그나 커밋을 지정하세요.
브랜치를 지정했다면 해당 브랜치에 변경 사항을 커밋합니다. 로컬에서 가져오면
원본 URL은 유지하고 원격 저장소에 접속하지 않습니다.

jpm의 패키지 탐색 화면에서 쓰는 tui 기능을 바꿨다면 `jbuild build`를 마친 뒤
작업 공간 루트에서 다음 명령을 실행하세요.

```sh
export JIHOOP="$PWD/jihoop/out/jihoop"
jbuild -C tui test unit/unicode
(cd jpm && "$JIHOOP" update tui --local ../tui)
jbuild -C jpm test terminal
```

Script와 jpm이 모두 쓰는 Jihoop 기능을 변경했다면 두 곳을 함께 갱신합니다.

```sh
export JIHOOP="$PWD/jihoop/out/jihoop"
(cd jihoop-script/compiler && "$JIHOOP" update jihoop --local ../../jihoop)
(cd jpm && "$JIHOOP" update jihoop --local ../jihoop)
jbuild test jihoop-script:language/argv jpm:cli
```

기존 잠금 파일을 재현할 때는 `fetch --local 이름 경로`를 씁니다. 빌드 스크립트에서
직접 의존성 경로를 찾으려면 `jihoop path 이름`을 호출하세요. 오프라인으로
조회하며 잠금 파일을 변경하지 않습니다. `update`는
이번 변경에 필요한 항목에만 사용하세요. 잠금 파일이나 CI에서 참조할 커밋을
원본 저장소에 먼저 올려야 다른 사람도 같은 상태로 빌드할 수 있습니다.

## 도구를 선택하는 기준

- 네이티브 프로그램, 증명 커널, Linux 인터페이스에는 jihoop을 사용합니다.
  컴파일러는 별도의 Script 설치 없이도 처음부터 빌드할 수 있어야 합니다.
- 빌드와 테스트는 jbuild에 등록합니다. 공용 도우미, 여러 단계가 필요한 검사와 성능 측정에는 Jihoop Script를 사용합니다.
  대화형 도구는 [tui의 공용 PTY 도구](https://github.com/jihoop-lang/tui/tree/main/testing)로 검사합니다.
- 대화형 예제와 파이프라인에는 jsh를 사용합니다. 기본 설정에서 재현할 수 있도록 필요한 프로그램을 명시합니다.
- 공개 프로젝트의 루트에 `jihoop.jihoop`을 둡니다. 저장소 밖의 라이브러리는
  Git 의존성으로 선언하고 `jihoop.lock`을 함께 커밋하세요. 그러면
  `jpm install 이름`으로 바로 설치할 수 있고 `jpm sync`로 검색 목록에 추가됩니다.
  한영 설명, 별칭, 별도 진입점은 [jpm 목록](https://github.com/jihoop-lang/jpm/blob/main/registry.jpm)에 등록합니다.
- 설명서는 Folio로 만들고 `folio serve DIR`로 결과를 확인합니다. 두 언어의 예제와 탐색 경로를 함께 검사합니다.

변경을 제안하기 전에 관련 테스트를 실행하세요. 테스트를 이식할 때는
성공 결과와 실패 조건을 모두 비교하고 검사에 필요한 외부 도구를 기록하세요.
