### 1. 기본 약속

Config 나 gradle같은 공용파일은 최대한 건들지 않기

모든 브랜치는 항상 main을 기준으로 새 브랜치 생성해서 작업

---

### 2. 원격 main에 pull request가 merge 되면

1. main 브랜치(로컬) 업데이트

```bash
git checkout main
git pull origin main
```

1. 작업 중인 브랜치에 메인 반영

```bash
git checkout [본인 브랜치]
git merge(rebase) main
```

---

### 3. 요약

```bash
git checkout main
git pull origin main
git checkout -b [브랜치 명]

git add .
git commit -m "[우리 커밋 메시지 규칙]"
git push origin [브랜치 명]

git checkout main
git pull origin main

git checkout [브랜치 명]
git merge(rebase) main
```

작업(브랜치) : [진행 상황 내용] for [모듈명] 
ex: test(exercise_test): [add and complete unit tests] for Exercise module

브랜치 명 : 모듈_기능

git branch -d feature/login

git push origin --delete feature/login