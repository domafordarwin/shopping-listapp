# Shopping List App

간단하고 직관적인 쇼핑 리스트 웹 애플리케이션입니다.

## Features

- **아이템 추가**: 텍스트 입력 후 버튼 클릭 또는 Enter 키로 아이템 추가
- **아이템 삭제**: 삭제 버튼(×)을 클릭하여 아이템 제거
- **완료 체크**: 체크박스를 클릭하여 구매 완료 표시
- **데이터 저장**: LocalStorage를 활용한 브라우저 데이터 영구 저장
- **실시간 통계**: 총 아이템 수와 완료된 아이템 수 표시

## Demo

`shopping-list.html` 파일을 브라우저에서 열어 바로 사용할 수 있습니다.

## Screenshot

```
┌─────────────────────────────┐
│        쇼핑 리스트           │
│   오늘 필요한 것들을 기록하세요   │
├─────────────────────────────┤
│ [아이템을 입력하세요...] [추가] │
├─────────────────────────────┤
│ ○ 우유                    × │
│ ● 빵 (완료)               × │
│ ○ 계란                    × │
├─────────────────────────────┤
│      총 3개 | 완료 1개       │
└─────────────────────────────┘
```

## Tech Stack

- HTML5
- CSS3 (Gradient, Flexbox, Transitions)
- Vanilla JavaScript
- LocalStorage API

## Usage

1. 이 저장소를 클론합니다:
   ```bash
   git clone https://github.com/domafordarwin/shopping-listapp.git
   ```

2. `shopping-list.html` 파일을 브라우저에서 엽니다.

3. 쇼핑 목록을 관리하세요!

## File Structure

```
shopping-listapp/
├── README.md
├── shopping-list.html    # 메인 애플리케이션
├── seed.spec.ts          # 테스트 스펙
└── specs/
    └── README.md         # 스펙 문서
```

## License

MIT License
