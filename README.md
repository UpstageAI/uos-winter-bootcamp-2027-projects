# 2027 서울시립대학교 겨울학교 AI 에이전트 부트캠프 프로젝트 아카이브

이 저장소는 **2027 서울시립대학교 겨울학교 AI 에이전트 부트캠프** 수강생 15명의 최종 AI 웹 서비스 프로젝트를 모아 보는 **웹 갤러리 아카이브**입니다.

- 실습 스타터 템플릿 저장소: <https://github.com/UpstageAI/uos-winter-bootcamp-2027-starter>
- 제출 일정: Day 5 (2027-01-19 화) 오전 배포 마감 후 선택 PR 제출 (일일 LMS 과제는 본인 GitHub 저장소 URL을 LMS에 제출합니다)

---

## 1. 제출 폴더 구조

각 참여자는 `projects/` 아래에 **자신의 번호 폴더 1개만** 만들어 제출합니다. (`uos01`부터 `uos15`까지 본인 출석 번호를 사용합니다.)

```text
projects/uos01-project-name/
projects/uos02-scholarship-agent/
projects/uos15-campus-guide/
```

폴더명 규칙 (`uosNN-project-name`):

- `NN`은 두 자리 참여자 번호입니다. (`01`부터 `15`까지)
- `project-name`은 영어 소문자, 숫자, 하이픈(`-`)만 사용합니다.
- 공백, 한글, 특수문자는 사용하지 않습니다.

각 폴더에는 아래 파일을 포함해 주세요.

```text
projects/uos01-project-name/
├── README.md
├── project.yml
└── 프로젝트 코드 (app/, data/, tests/, Dockerfile 등)
```

---

## 2. README.md 및 project.yml 작성 안내

템플릿 파일을 자신의 폴더로 복사해 수정합니다.

```bash
cp templates/TEAM_README_TEMPLATE.md projects/uos01-project-name/README.md
cp templates/project.yml projects/uos01-project-name/project.yml
```

- `README.md` 필수 섹션: `프로젝트 소개`, `문제 정의`, `문제 해결`, `핵심 기능`, `참여자 소개` (`데모 영상`, `참고자료 / 발표자료` 권장)
- `project.yml` 핵심 필드: `team.number`, `team.folder_name`, `team.members`, `project.title`, `project.summary`, `links.deployed_url`(HuggingFace Spaces), `links.repository_url`(본인 GitHub 저장소)

---

## 3. 프로젝트 파일 복사 방법

본인 실습 저장소의 `.git`, `.venv`, `.env`, `chroma_data`를 제외하고 복사하세요. `.git` 폴더를 포함하면 submodule로 인식되어 PR 검증에 실패합니다.

```bash
mkdir -p projects/uos01-project-name

rsync -av \
  --exclude='.git' \
  --exclude='.venv' \
  --exclude='.env' \
  --exclude='chroma_data' \
  --exclude='__pycache__' \
  /path/to/your-project/ projects/uos01-project-name/
```

---

## 4. Pull Request 제출 방법

1. 이 저장소 오른쪽 위의 **Fork** 버튼으로 본인 계정에 복사합니다.
2. Fork한 저장소를 클론합니다.
   ```bash
   git clone https://github.com/<내-GitHub-아이디>/uos-winter-bootcamp-2027-projects.git
   cd uos-winter-bootcamp-2027-projects
   ```
3. `projects/uosNN-project-name/` 폴더에 프로젝트 파일, `README.md`, `project.yml`을 채웁니다.
4. 커밋 후 푸시합니다.
   ```bash
   git add projects/uos01-project-name
   git commit -m "[UOS 01] 프로젝트 제출 - project-name"
   git push origin main
   ```
5. 본인 Fork 저장소에서 **Contribute -> Open pull request**를 눌러 PR을 올립니다.
   - PR 제목 예시: `[UOS 01] 프로젝트 제출 - project-name`

---

## 5. 제출하지 말아야 할 파일·폴더

- `.git/`, `.gitmodules`
- `.env` (반드시 `.env.example`로 대체하고 API 키 제거)
- `.venv/`, `chroma_data/`, `node_modules/`, `dist/`, `build/`, `__pycache__/`
- 50MB를 넘는 대용량 파일
