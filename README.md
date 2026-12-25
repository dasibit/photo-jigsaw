# 내 사진 퍼즐 / My Photo Puzzle

**바로 플레이 / Play now: https://dasibit.github.io/photo-jigsaw/**

[English](#english)

사진을 올리면 직소 퍼즐로 잘라 주는 브라우저 게임입니다. `index.html` 파일 하나로 동작하며, 설치나 빌드가 필요 없습니다.

## 실행

`index.html`을 브라우저에서 엽니다. 로컬 서버로 띄우려면:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## 기능

- 사진 올리기: 파일 선택, 끌어다 놓기, 붙여 넣기 (JPG, PNG, WebP 등 브라우저가 열 수 있는 형식)
- 조각 수 5단계(약 12~150), 직소 또는 네모 타일, 조각 돌려서 섞기 켜고 끄기
- 컴퓨터와 경주: 정해진 속도로 조각을 맞춰 가는 가상의 상대 (느긋하게, 보통, 빠르게)
- 저장과 불러오기: 노란 `저장` 버튼(멈춤 화면에서는 `지금 상태 저장`)을 누른 순간의 상태를 20개까지 보관하고, `저장한 게임`에서 골라 불러옵니다. 이와 별도로 하던 게임은 자동으로 저장되어 이어서 할 수 있습니다.
- 한국어, 영어: 첫 방문은 브라우저 언어를 따르고, 고른 언어를 기억합니다
- 원본 사진: 작은 창으로 띄워 두고 보면서 맞출 수 있습니다. 끌면 옮겨지고 누르면 커집니다.
- 힌트, 확대와 이동, 멈춤, 최고 기록
- 마우스, 터치, 키보드 지원

## 사진은 어디에 저장되나요

사진은 브라우저의 IndexedDB에, 저장한 게임과 기록은 localStorage에만 저장됩니다. 페이지의 콘텐츠 보안 정책(CSP)이 외부 연결을 모두 막으므로 사진이 서버로 전송되지 않습니다. 사진은 30장까지 보관하며, 브라우저 데이터를 지우면 사진과 저장한 게임이 함께 사라집니다. 저장한 게임은 저장한 브라우저에서만 불러올 수 있습니다.

## 조작

| 동작 | 마우스, 터치 | 키보드 |
| --- | --- | --- |
| 옮기기 | 끌기 | `N`으로 고르고 방향키, `Enter`로 붙이기 |
| 돌리기 | 누르기 (오른쪽 버튼은 반대로) | `R` |
| 확대 | 휠, 두 손가락 | `+` `-`, `0`은 전체 보기 |
| 원본 사진, 힌트, 저장 | 아래 버튼 | `P`, `H`, `S` |

## 제한

- HEIC 사진은 이 형식을 지원하는 브라우저(Safari 등)에서만 열립니다. 다른 브라우저에서는 JPG로 바꿔서 올려야 합니다.
- 가로세로 비율이 2:1을 넘는 사진은 가운데 부분만 사용합니다.

## 언어 추가

화면 문구는 모두 `index.html`의 `TEXT` 객체에 있습니다. 언어 묶음을 하나 더하고 `#langs`에 항목을 추가하면 됩니다.

## 기본 이미지 출처

크기를 줄여 `index.html` 안에 넣었습니다. 앞의 세 장은 저작권이 없는 이미지이고, `클레이 셀카`는 저장소 주인이 제공한 이미지라 자유 이용 대상이 아닙니다.

| 이미지 | 만든 사람 | 라이선스 | 출처 |
| --- | --- | --- | --- |
| 붉은 협곡 | Ashim D'Silva | CC0 (2016-11-13 공개) | [Unsplash](https://unsplash.com/photos/WeYamle9fDM), [elementary/wallpapers](https://github.com/elementary/wallpapers) |
| 눈 덮인 돌로미티 | Benjamin Voros | CC0 (2017-05-02 공개) | [Unsplash](https://unsplash.com/photos/yrwpJwDNSHE), [elementary/wallpapers](https://github.com/elementary/wallpapers) |
| 오렌지 나무가 있는 저택 | 베르트 모리조 (1841~1895) | 퍼블릭 도메인 | [WikiArt](https://www.wikiart.org/en/berthe-morisot/villa-with-orange-trees-nice), [WordPress Twenty Twenty-One](https://github.com/WordPress/WordPress/tree/master/wp-content/themes/twentytwentyone) |
| 클레이 셀카 | 저장소 주인 제공 | 자유 이용 허락 없음 | |

Unsplash는 2017년 6월에 라이선스를 바꾸기 전까지 모든 사진을 CC0로 공개했습니다. 지금 Unsplash 페이지에는 새 라이선스가 표시되지만, 그 전에 CC0로 공개된 권리는 철회되지 않습니다. 사진별 CC0 표기는 [elementary/wallpapers의 저작권 문서](https://github.com/elementary/wallpapers/blob/deb-packaging/debian/copyright)에서 확인할 수 있습니다.

## English

A browser game that cuts your own photos into jigsaw puzzles. It is a single `index.html` with no build step: open it in a browser and play.

- Add photos by picking, dropping or pasting them. They stay in your browser (IndexedDB), and the page's Content Security Policy blocks all network connections.
- About 12 to 150 pieces, jigsaw or square tiles, with or without rotation.
- Keep the original photo on screen while you play.
- Race a simulated opponent that places pieces at a set pace.
- Save up to 20 games and load them later. The game in progress is also saved automatically.
- Korean and English, with mouse, touch and keyboard controls.

Three of the built-in pictures are CC0 or public domain; sources are in the table above. "Clay Selfie" was provided by the repository owner and is not licensed for reuse.
