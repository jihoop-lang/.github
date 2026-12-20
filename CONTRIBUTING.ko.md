# Jihoop 프로젝트에 기여하기

[English](https://github.com/jihoop-lang/.github/blob/main/CONTRIBUTING.md) · [프로젝트 안내](https://jihoop-lang.github.io/ko/)

한 도구만 수정할 때는 해당 저장소의 README부터 확인하세요. 여러 도구를 함께
검사하려면 Linux x86-64 또는 AArch64에서 다음과 같이 작업 공간을 준비합니다.

```sh
mkdir jihoop-project
cd jihoop-project
for name in .github jihoop jihoop-script jpm jsh folio; do
    git clone "https://github.com/jihoop-lang/$name.git"
done
./jihoop/dev
JIHOOP="$PWD/jihoop/out/jihoop" ./jihoop-script/dev
./jpm/dev
./.github/dev test
```

첫 빌드에서 고정된 버전의 의존성을 가져옵니다. 통합 테스트는 임시 경로에
jsh와 Folio, Script로 만든 단어 집계 도구를 설치합니다. 명령 미리보기와
파이프라인 실행을 검사하고 jsh에서 설명서를 빌드합니다.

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
