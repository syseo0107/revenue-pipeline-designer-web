# 🔧 GitHub Pages 404 에러 해결

## 문제
웹사이트 URL이 404 에러를 표시합니다.

## 원인
GitHub Pages 설정이 완료되지 않았을 가능성이 높습니다.

## 해결 방법

### 1단계: 저장소 설정 확인
1. GitHub에서 저장소 열기: https://github.com/syseo0107/revenue-pipeline-designer-web
2. **Settings** (저장소 설정) 클릭
3. 왼쪽 메뉴에서 **Pages** 선택

### 2단계: GitHub Pages 활성화
**Build and deployment** 섹션에서:
- **Source**: `Deploy from a branch` 선택
- **Branch**: `main` / `root` 선택
- **Save** 클릭

### 3단계: 배포 대기
GitHub Actions가 자동으로 배포합니다 (1~5분 소요)

### 4단계: 웹사이트 접속
배포 완료 후 아래 주소로 접속:

**올바른 주소:**
- https://syseo0107.github.io/revenue-pipeline-designer-web/

## 임시 해결책 (즉시 사용 가능)

GitHub Pages 설정이 완료될 때까지 아래 주소들로 직접 접속 가능:

### 프롬프트 보기 (Raw 텍스트)
```
https://raw.githubusercontent.com/syseo0107/revenue-pipeline-designer-web/main/prompt.md
```

### GitHub 웹 인터페이스
```
https://github.com/syseo0107/revenue-pipeline-designer-web/blob/main/index.html
```

오른쪽 상단의 "Raw" 버튼을 클릭하면 HTML을 볼 수 있습니다.

## 다른 가능한 원인들

### Pages가 비활성화됨
→ Settings > Pages에서 활성화

### 잘못된 branch
→ `main` branch가 선택되어 있는지 확인

### 파일명 대소문자 오류
→ 저장소의 파일이 모두 정확한지 확인:
- `index.html` ✅
- `DESIGN.md` ✅
- `prompt.md` ✅
- `_config.yml` ✅

## GitHub Actions 배포 상태 확인

1. 저장소 메인 페이지로 이동
2. **Actions** 탭 클릭
3. "Deploy to GitHub Pages" 워크플로우 확인
4. 녹색 체크 ✅ = 배포 성공
5. 빨간색 ✗ = 배포 실패 (클릭해서 로그 확인)

## 완전 초기화 (강제 배포)

만약 위 방법들이 작동하지 않으면:

1. 저장소에서 가장 최신 커밋 확인
2. Settings > Pages에서 "Enforce HTTPS" 체크
3. 1~5분 대기 후 다시 접속

## 더 많은 도움

- **GitHub Pages 공식 문서:** https://pages.github.com/
- **저장소 Issues:** https://github.com/syseo0107/revenue-pipeline-designer-web/issues
- **잠깐! HTML 파일을 직접 보고 싶다면:**
  ```
  https://raw.githubusercontent.com/syseo0107/revenue-pipeline-designer-web/main/index.html
  ```
  이 주소를 복사해서 브라우저에 붙여넣으면 HTML 소스가 보입니다.

---

**배포되지 않더라도 GitHub에서 모든 파일을 직접 볼 수 있습니다!**

🔗 저장소: https://github.com/syseo0107/revenue-pipeline-designer-web
