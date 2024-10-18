# 작업 흐름 (Workflow)

## 1. 새로운 기능 개발

    1.	컨벤션에 맞춰 issue 생성 후 feature 브랜치를 생성합니다.
    ```bash
    git fetch origin
    git checkout feature/<기능명>
    ```
    2.	feature 브랜치에서 작업을 진행하고 커밋합니다.
    ```bash
    git add .
    git commit -m "컨벤션에 맞춘 기능 구현 상세 설명"
    git push origin feature/<기능명>
    ```
    3.	Pull Request(PR)를 생성하고 코드 리뷰를 요청합니다.

    4.	코드 리뷰가 완료되면 develop 브랜치에 병합합니다.
        4-1 . 이 과정에서 기존 코드와의 충돌 및 테스트를 진행합니다.

    5.	리뷰가 완료되면 develop 브랜치에 병합하고, 브랜치를 삭제합니다.

## 2. 버그 수정

    1.	main 브랜치에서 버그 수정용 feature 브랜치를 생성합니다.
    ```bash
    git checkout main
    git pull origin main
    git checkout -b fix/버그번호-간단설명
    ```

    2.	수정 작업을 완료한 후 PR을 생성하고 리뷰를 요청합니다.

    3.	리뷰가 완료되면 develop 브랜치에 병합하고, 브랜치를 삭제합니다.

## 3. 긴급 핫픽스

    1.	main 브랜치에서 hotfix 브랜치를 생성합니다.
    ```bash
    git checkout main
    git pull origin main
    git checkout -b hotfix/버그번호-간단설명
    ```

    2.	핫픽스 작업을 완료한 후 main 브랜치에 병합합니다.

    3.	main 브랜치를 배포하고, develop 브랜치에도 변경 사항을 반영합니다.

    4.	배포를 진행한 후 브랜치를 삭제합니다.

## 5. 병합(Merge) 규칙

    •	Squash and Merge: 여러 커밋을 하나의 커밋으로 병합하여 커밋 히스토리를 깔끔하게 유지합니다. 이는 각 기능이나 버그 수정이 하나의 커밋으로 추적되도록 도와줍니다.
    •	Fast-forward Merge 금지: 코드를 병합할 때 명시적인 병합 커밋을 생성하여, 병합 히스토리를 명확히 유지합니다.

## 6. 배포 규칙

    •	배포 대상: 배포는 main 브랜치를 기준으로 진행되며, main 브랜치는 항상 배포 가능한 상태를 유지해야 합니다.
    •	자동 배포: CI/CD 파이프라인을 통해 main 브랜치에 병합되면 자동으로 배포가 이루어집니다.
    •	롤백 전략: 문제가 발생할 경우, main 브랜치에서 바로 롤백할 수 있도록 이전 안정 버전의 태그를 유지합니다.
