# Hungry Goose - AI Desktop Mascot

Windows 바탕화면에 살아있는 거위 마스코트가 나타납니다.
파일을 거위에게 드래그하면 AI가 자동으로 분류하여 폴더별로 정리해 줍니다.

![Hungry Goose Demo](read.gif)

---

## 주요 기능

- **바탕화면 마스코트**: 투명 배경 위에서 자유롭게 돌아다니는 거위 마스코트
- **AI 파일 분류**: 파일을 거위에게 드래그 앤 드롭하면 AI(OpenAI GPT-4o-mini)가 파일 이름을 분석하여 카테고리별 폴더로 자동 분류
- **마우스 인터랙션**: 마우스를 가까이 가져가면 쳐다보고, 클릭하면 반응
- **드래그 이동**: 거위를 클릭한 채 드래그하면 원하는 위치로 이동
- **자동 배회**: Idle, Walk, Fly, Roll, Spin 등 다양한 애니메이션으로 돌아다님
- **시스템 트레이**: 트레이 아이콘 우클릭으로 종료

---

## 다운로드 및 설치

### 1. 다운로드

[Releases](../../releases) 페이지에서 최신 버전의 `Hungry_Goose.zip`을 다운로드합니다.

### 2. 압축 해제

다운로드한 `Hungry_Goose.zip`을 원하는 위치에 압축 해제합니다.

### 3. 실행

`HungryGoose.exe`를 실행합니다.

> **Windows SmartScreen 경고가 뜨는 경우**:
> "추가 정보" 클릭 → "실행" 클릭으로 진행할 수 있습니다.
> (코드 서명이 없는 개인 프로젝트이기 때문에 발생하는 정상적인 경고입니다)

---

## 사용 방법

### 기본 사용

1. `HungryGoose.exe`를 실행하면 바탕화면에 거위 마스코트가 나타납니다
2. 거위는 바탕화면 위에서 자유롭게 돌아다닙니다
3. 마우스를 거위 근처로 가져가면 거위가 쳐다봅니다
4. 거위를 클릭하면 반응 애니메이션을 재생합니다
5. 거위를 드래그하면 원하는 위치로 이동할 수 있습니다

### 파일 분류 기능 (AI)

파일 분류 기능을 사용하려면 **OpenAI API Key**가 필요합니다.

#### 설정 방법

1. 프로그램을 한 번 실행하면 홈 디렉터리에 설정 폴더와 파일이 자동 생성됩니다

   ```
   C:\Users\{사용자이름}\.hungry_goose\mascot_config.json
   ```

2. `mascot_config.json`을 메모장으로 열어서 수정합니다:

```json
{
    "OpenAIApiKey": "여기에-OpenAI-API-키를-입력",
    "RootFolderName": "HungryGooseFiles",
    "Categories": [
        "Images",
        "Documents",
        "Media",
        "Work",
        "Personal",
        "Others"
    ]
}
```

| 항목 | 설명 |
|------|------|
| `OpenAIApiKey` | [OpenAI API Key](https://platform.openai.com/api-keys)를 발급받아 입력 |
| `RootFolderName` | 정리된 파일이 저장될 홈 디렉터리 내 폴더 이름 (기본값: `HungryGooseFiles`) |
| `Categories` | AI가 파일을 분류할 카테고리 목록 (자유롭게 수정 가능) |

#### 파일 분류하기

1. 정리하고 싶은 파일(또는 폴더)을 거위 위에 **드래그 앤 드롭**합니다
2. 거위가 먹는 애니메이션을 재생합니다
3. AI가 파일 이름을 분석하여 적절한 카테고리를 결정합니다
4. 홈 디렉터리의 `HungryGooseFiles` 폴더 안에 카테고리별로 정리됩니다

```
C:\Users\{사용자이름}\
├── .hungry_goose\
│   └── mascot_config.json      ← 설정 파일
└── HungryGooseFiles\
    ├── Images/
    │   ├── screenshot.png
    │   └── photo.jpg
    ├── Documents/
    │   ├── report.pdf
    │   └── notes.docx
    ├── Media/
    │   └── video.mp4
    ├── Work/
    │   └── project_plan.xlsx
    └── Others/
        └── misc_file.dat
```

> **API Key 없이도 사용 가능**: API Key를 설정하지 않으면 파일 분류 없이 모든 파일이 `_Inbox` 폴더로 이동합니다.

### 종료 방법

- 시스템 트레이(작업 표시줄 우측 알림 영역)에서 마스코트 아이콘을 **우클릭** → **Exit** 선택

---

## 시스템 요구사항

- **OS**: Windows 10 / 11 (64-bit)
- **런타임**: 별도 설치 불필요 (Unity 런타임 포함)
- **인터넷**: AI 파일 분류 기능 사용 시 필요 (OpenAI API 호출)

---

## 카테고리 커스터마이징 예시

`mascot_config.json`의 `Categories`를 자유롭게 수정할 수 있습니다.

**한국어 카테고리 예시:**
```json
{
    "OpenAIApiKey": "sk-...",
    "RootFolderName": "정리된파일",
    "Categories": [
        "사진",
        "문서",
        "음악",
        "영상",
        "업무",
        "개인",
        "기타"
    ]
}
```

**개발자용 예시:**
```json
{
    "OpenAIApiKey": "sk-...",
    "RootFolderName": "DevFiles",
    "Categories": [
        "SourceCode",
        "Config",
        "Documentation",
        "Assets",
        "Data",
        "Others"
    ]
}
```

---

## FAQ

**Q. 거위가 다른 창 위에 나타나지 않아요.**
A. 거위는 바탕화면이 보일 때만 나타나도록 설계되어 있습니다. 모든 창을 최소화하거나 바탕화면을 표시(`Win + D`)하면 거위가 나타납니다.

**Q. 파일을 드롭했는데 분류가 안 돼요.**
A. `~\.hungry_goose\mascot_config.json`에 OpenAI API Key가 올바르게 설정되어 있는지 확인하세요. API Key가 없으면 파일은 `_Inbox` 폴더로만 이동합니다.

**Q. API 사용 비용이 발생하나요?**
A. GPT-4o-mini 모델을 사용하므로 비용이 매우 적습니다. 파일 이름만 전송하기 때문에 한 번 분류에 약 $0.001 미만입니다.

**Q. 어떤 정보가 OpenAI로 전송되나요?**
A. **파일 이름과 폴더 구조만** 전송됩니다. 파일 내용은 전송되지 않습니다.

**Q. 설정 파일은 어디에 있나요?**
A. `C:\Users\{사용자이름}\.hungry_goose\mascot_config.json`에 있습니다. 프로그램 첫 실행 시 자동 생성됩니다.

---

## License

MIT License
