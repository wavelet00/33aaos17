# 33aaos17


Step 1. GitHub 원격 리포지토리 및 기술 블로그 기반 생성 (웹 브라우저)

1. GitHub 로그인 후 우측 상단 + → New repository 클릭
2. 설정 입력:
	• Repository name: aaos-ai-study (또는 본인의 기술 블로그로 바로 쓰려면 본인아이디.github.io로 생성)
	• Visibility: Public (무료 계정에서 GitHub Pages 웹 호스팅을 쓰려면 Public 권장)
	• Initialize this repository with: Add a README file 체크 후 Create repository 클릭
3. GitHub Pages 활성화:
	• 생성된 리포지토리 상단 메뉴 Settings → 좌측 Pages 이동
	• Build and deployment의 Source를 Deploy from a branch로 두고, Branch를 main / / (root)로 지정 후 Save (이제 이 폴더에 올리는 .md 파일들이 자동으로 웹페이지로 변환됩니다.)


Step 2. 우분투 NUC 로컬 아카이브 및 Git 연동 (터미널)

우분투 터미널을 열고 아래 명령어를 순서대로 실행해 로컬 폴더 구조와 마크다운 표준 템플릿을 세팅합니다.
//bash
# 1. 리포지토리 복제 및 이동 (본인 GitHub 아이디로 변경)
cd ~
git clone https://github.com
cd aaos-ai-study

# 2. 스터디 카테고리별 디렉토리 생성
mkdir -p 01_AI_Study 02_AAOS17_Boot 03_Kernel_Trace 99_Review_Logs scripts templates

# 3. Git 사용자 정보 설정 (최초 1회)
git config user.name "본인이름"
git config user.email "본인깃허브이메일"
코드를 사용할 때는 주의가 필요합니다.
//END bash

• 표준 마크다운 템플릿 생성 (templates/study_template.md):
4주 차 로컬 RAG 및 주기적 문서 갱신 자동화를 위해 파일 상단 규격을 미리 만들어 둡니다.
//bash
cat << 'EOF' > templates/study_template.md
---
title: "문서 제목 입력"
date: 2027-01-01
category: AAOS17
tags: [AAOS, Kernel, Boot]
status: draft
last_reviewed: 2027-01-01
---

## 1. 핵심 요약
* 

## 2. 질문 및 분석 내용 (Q&A)
* 

## 3. 로그 및 코드 근거
코드를 사용할 때는 주의가 필요합니다.
//END bash

c // 코드 또는 로그   

4. 트러블슈팅 및 다음 학습 포인트

EOF

---
### Step 3. 로컬 LLM(Ollama) 설치 및 NUC 최적화 모델 구동
외장 GPU가 없는 i7-8650U + 32GB RAM 환경에서 가장 빠르고 정확하게 작동하는 3B 경량 모델과 로컬 RAG용 임베딩 모델을 설치합니다.

```bash
# 1. Ollama 설치
curl -fsSL https://ollama.com/install.sh | sh

# 2. 대화/요약 및 코딩 보조용 경량 모델 다운로드 (CPU 환경 최적 속도)
ollama pull llama3.2:3b
ollama pull qwen2.5-coder:3b

# 3. 4주 차 로컬 RAG(문서 검색)용 임베딩 모델 다운로드
ollama pull nomic-embed-text

# 4. 정상 작동 테스트 (종료 시 /bye 입력)
ollama run llama3.2:3b "리눅스 커널 init 프로세스의 역할을 한 줄로 요약해줘."
// EBD






Step 4. Google AI Studio 무료 API 키 발급 및 Python 환경 구성

복잡한 AAOS 17 소스 분석과 대용량 로그 처리를 담당할 클라우드 무료 API를 연결합니다.
1. Google AI Studio 접속 후 구글 계정 로그인 → 좌측 메뉴 Get API key → Create API key로 키 복사
2. 우분투 터미널에서 Python 가상환경(venv) 및 필수 라이브러리 설치:
bash
cd ~/aaos-ai-study

# 1. Python 가상환경 생성 및 활성화
sudo apt update && sudo apt install -y python3-venv python3-pip
python3 -m venv .venv
source .venv/bin/activate

# 2. 공식 Gemini SDK 및 로컬 Ollama 연동 패키지 설치
pip install google-genai ollama python-dotenv

# 3. API 키 안전 저장 (.gitignore에 추가하여 GitHub 유출 방지)
echo "GEMINI_API_KEY=여기에_복사한_API키_붙여넣기" > .env
echo -e ".env\n.venv/\n__pycache__/" > .gitignore
코드를 사용할 때는 주의가 필요합니다.

Step 5. 첫 번째 자동화 테스트 및 GitHub 푸시

1주 차 세팅이 제대로 끝났는지 확인하기 위해, 앞서 받은 마스터 플랜 파일을 01_AI_Study/ 폴더에 넣고 첫 푸시를 진행합니다.
bash
# 1. 변경사항 스테이징 및 커밋
git add .
git commit -m "chore: 1주차 AI 스터디 및 문서 아카이브 초기 환경 구축"

# 2. GitHub 원격 저장소로 푸시 (최초 푸시 시 토큰 또는 브라우저 인증 진행)
git push origin main
코드를 사용할 때는 주의가 필요합니다.

💡 1주 차 마무리 체크포인트

• https://github.io 접속 시 README.md 화면이 웹페이지로 보이는가?
• 터미널에서 ollama list 입력 시 3가지 모델(llama3.2:3b, qwen2.5-coder:3b, nomic-embed-text)이 모두 뜨는가?
• .gitignore에 .env가 등록되어 API 키가 GitHub에 올라가지 않도록 보호되었는가?
Step 4에서 발급받은 API 키로 로컬 Ollama와 클라우드 Gemini API를 동시에 호출해 마크다운 문서를 자동 생성하는 첫 번째 Python 테스트 스크립트를 바로 작성해 드릴까요?

