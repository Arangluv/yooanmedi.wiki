## 브랜치 구조

```
main
└── develop
    ├── feat/login
    ├── feat/signup
    └── fix/password-validation
```

<br>

## 브랜치 역할

|브랜치|역할|규칙|
|---|---|---|
|main|배포 가능한 안정 버전(프로덕션)|직접 커밋하지 않고, develop에서 merge|
|develop|개발 통합 브랜치|하위 작업브랜치를 이곳에 merge|
|feat|기능 개발|기능 개발 후 develop 브랜치에 merge|
|fix|버그 수정|버그 수정 후 develop 브랜치에 merge|
|refactor|코드 퀄리티 개선|코드 퀄리티 개선 후 feat 혹은 develop 브랜치에 merge|

<br>

## 컨벤션
``
git branch [타입]/[간단한 설명]
``

브랜치 생성 전 이슈번호가 존재한다면 다음과 같이 작성한다.

``
git branch [타입]/[issue number]-[간단한 설명]
``

<br>

## 예외사항
간단한 텍스트 수정, 코드 포맷수정과 같은 일은 따로 새로운 branch를 만들고 작업하지 않고
main에서 작업 후 chore type으로 push한다.

<br>

## 흐름도

```bash
# 1. develop에서 새 브랜치 생성

git checkout develop
git checkout -b feat/login

main
└── develop
    └── feat/login
```

<br>

```bash
# 2. 작업 후 커밋

git add .
git commit -m "feat: ..."
```

<br>

```bash
# 3. develop 브랜치로 merge

git checkout develop
git merge feat/login
```

<br>

```bash
# 4. 작업 브랜치 삭제

git branch -d feat/login

main
└── develop
```

<br>

```bash
# 5. 기능이 충분히 쌓였다면 main으로 merge

git checkout main
git merge develop -m "release: merge develop into main"
```


