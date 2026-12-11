# 진짜 대박 재밌는 테트리스

Java Swing으로 만든 블록 게임입니다. 이름은 테트리스지만, 한 칸짜리 색 블록이 위에서 떨어지고 같은 색 블록이 상하좌우로 4개 이상 이어지면 사라지는 방식입니다.

- 기간: 2023.01
- 계기: 2023 코딩 캠프
- 기술: Java, Swing

## 게임 방법

- 블록은 7가지 색 중 하나로, 맨 윗줄의 무작위 칸에서 나옵니다. 시간이 지날수록 빨리 떨어집니다.
- ← → 키로 옮기고, ↓ 키로 한 칸 내리고, 스페이스바로 바로 떨어뜨립니다.
- 같은 색 블록이 4개 이상 이어지면 사라지고 (블록 수 × 100)점을 얻습니다. 사라진 칸 위의 블록은 아래로 내려옵니다.
- 맨 윗줄에 블록이 남으면 게임이 끝납니다.

## 구성

| 경로 | 내용 |
| --- | --- |
| `src/Main.java` | 프로그램 시작점 |
| `src/gui/` | 게임 창과 키 입력(`TetrisFrame`), 게임 화면(`GamePanel`), 점수 화면(`ScorePanel`), 제목(`TitlePanel`) |
| `src/Service/GameManager.java` | 10×15 맵, 블록 생성·이동, 같은 색 블록 찾기(DFS), 점수 계산 |
| `src/model/` | 블록, 블록 색(`BlockType`), 점수(`User`) |
| `src/font.md` | 화면에 쓴 폰트 링크 |

## 실행 방법

JDK가 있으면 저장소 루트에서 다음처럼 실행합니다. IntelliJ에서 `Main`을 실행해도 됩니다.

```bash
javac -encoding UTF-8 -d out -sourcepath src src/Main.java
java -cp out Main
```

화면 글자는 갈무리(Galmuri7) 폰트를 쓰도록 되어 있습니다. 폰트가 설치되어 있지 않으면 기본 글꼴로 보입니다.

## 참고

- 갈무리 폰트: https://galmuri.quiple.dev/
