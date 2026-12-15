# 공 튕기기 · 속도와 재시작 · CoGo 60분 실기

이 저장소는 **답안 작성용 독립 Android 프로젝트**입니다. CoGo에서 아래 주소를 `Clone Git Project`의 Remote URL에 넣으세요.

`https://github.com/khaku25/cogo-exam-ball-bounce.git`

Clone 후 **복제한 저장소 최상위 폴더를 프로젝트로 여세요.** 최상위에 `app/`, `settings.gradle`, `build.gradle`이 있습니다.

- [시험문제 HTML](exam/index.html): 내려받아 브라우저로 열면 60분 타이머와 색상 구분된 제공 코드를 볼 수 있습니다.
- [완성된 XML](app/src/main/res/layout/activity_main.xml): 제공된 화면입니다.
- [빈 Java 답안 파일](app/src/main/java/com/example/cogoball/MainActivity.java): CoGo에서 여기에 직접 코딩하세요.

`onCreate` 본문에는 `super.onCreate(savedInstanceState);`와 `setContentView(R.layout.activity_main);` 두 줄만 있습니다. 답안이나 완성 구현은 포함하지 않았습니다. 기본 파일은 Java 문법상 유효하지만, 문제를 풀기 전에는 XML 버튼/터치 기능이 완성되지 않았습니다.

Gradle 설정은 Code on the Go용 AGP 9.3.1 / Gradle 9.6.1 조합을 따릅니다. 이 프로젝트는 수업의 Java·XML 연습용입니다.

## CoGo에서 R.layout이 빨갛거나 빌드가 실패할 때

1. 작업 중인 답안은 먼저 복사해 둡니다. 이미 수정한 폴더를 초기화하거나 기존 답안을 덮어쓸 필요는 없습니다.
2. 프로젝트의 package/namespace는 `com.example.cogoball`입니다. Java 맨 위의 package 줄은 유지하고, `import android.R;`이 추가돼 있으면 지웁니다. 이 경우 Android 시스템 R을 사용하게 되어 프로젝트의 `activity_main`을 못 찾습니다. 프로젝트 R은 직접 만들거나 import할 필요가 없습니다.
3. 이 스타터는 `android.app.Activity`를 사용합니다. `androidx.appcompat.app.AppCompatActivity` import는 넣지 않습니다. 공은 android.widget.ImageView입니다. android.media.Image는 다른 타입입니다.
4. 화면 파일은 `app/src/main/res/layout/activity_main.xml`, 이 시험의 ID는 `tvState, btStart, btSpeed, fl1, iv1`입니다. 다른 시험의 레이아웃·ID를 그대로 복사하지 않습니다.
5. 저장 후 빌드합니다. 그래도 실패하면 맨 아래 요약 대신 빌드 로그의 첫 오류를 확인합니다. 리소스 오류와 Gradle 의존성 누락은 다른 원인입니다.
