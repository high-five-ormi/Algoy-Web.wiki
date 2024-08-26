# Git Branch Convention

### 브랜치 전략: Git Flow

## 1. Branch Structure

### Branch 구조 (Serve Branch만)

```
Branch Type/Issue 번호 - Issue 명(기능 명)
```

## 2. Branch Type

### Main Branch

```
main : 배포 가능한 상태의 결과물, release 타겟
develop : 구현한 기능을 병합하기 위한 branch, 통합 폴더의 기능
```

### Serve Branch

```
feature : 새로운 기능을 개발할 때 기능별 branch를 만들어 작업
release : 배포하기 전 내용을 QA(품질 검사)하기 위한 브랜치, main과 devlop에 병합
hotfix : release 이후 버그가 발생 시 main에서 분기 후 수정, main과 devlop에 병합
```

```
feature/5-로그인
```

## 3. Issue 관련 유의사항

```
탬플릿 활용
우측 담당자(Assignees) 탭을 활용하여 명시
기능에 관련된 Issue라면 PR과 연동하여 진행상황 공유
이슈 제목 -> 라벨명(첫 글자 대문자): 제목
```

## 4. Pull Request (Merge) 관련 유의사항

```
탬플릿 활용
제목은 자유롭게 작성하되 본문 하단에 이슈를 연동한다.
PR은 Github를 통해 수락한다.
PR 전 develop에서 Merge를 받아와 최신화 후 PR을 생성한다. (충돌 해결)
PR 시 반드시 1명 이상의 승인을 받고, Merge 담당 인원이 확인 후 Merge 한다.
이슈 제목 -> 라벨명(첫 글자 대문자, 여러 라벨이 있다면 주요한 라벨명): 제목
```