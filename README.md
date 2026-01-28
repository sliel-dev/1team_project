# 🍽️ 맛춤식

AI 맞춤 식단으로 당신의 건강한 식생활을 설계해드립니다.

맛춤식은 생성형 AI의 이미지 분석 능력과 머신러닝의 수치 보정 알고리즘을 결합하여, 사용자의 신체 지표에 최적화된 식단을 설계하는 영양 관리 솔루션입니다.

---

## 주요 기능

- 음식 사진 업로드 기반의 음식 인식 및 기초 영양성분 추정
- AI(LLM) 기반의 자연어 분석 결과에서 수치 추출 및 정규표현식 기반 전처리
- Gradient Boosting 회귀 모델을 통한 칼로리·영양성분 보정
- 사용자의 키/몸무게/나이/BMI 및 선호도 기반 맞춤형 일일 식단 가이드 제공
- 시각화 대시보드(Plotly)를 통한 영양 성분 비율 및 권장 섭취량 비교

---

## 기술 스택 (Tech Stack)

- Frontend: Streamlit — 사용자 인터페이스 구현 및 세션 상태 관리
- AI / LLM: Google Gemini 2.5 Flash — 음식 이미지 인식 및 텍스트 기반 식단 생성
- Machine Learning: scikit-learn (GradientBoostingRegressor 등) — 영양 수치·칼로리 보정
- Data Analysis: pandas — 식품 영양 데이터 핸들링 및 통계 분석
- Visualization: plotly.express — 영양 성분 비율 시각화 및 대시보드
- 기타: regex(정규표현식) — AI 생성 텍스트에서 수치 추출

---

## 시스템 아키텍처 (간단 파이프라인)

1. 데이터 입력
   - 사용자 신체 정보(키, 몸무게, 나이, 선호/기피 식품) 입력
   - 음식 사진 업로드
2. 이미지 분석
   - Vision 모델(또는 LLM의 Vision 모듈)이 이미지 내 음식 종류 식별
   - 식별 결과를 바탕으로 기초 영양성분(예: 칼로리, 탄수화물, 단백질, 지방) 추정
3. 데이터 추출
   - 생성형 AI가 반환한 텍스트에서 정규표현식을 이용해 수치만 추출
4. 수치 보정
   - 사전 학습된 Gradient Boosting 회귀 모델에 입력해 칼로리 등 수치 보정
5. 결과 출력
   - 보정된 데이터로 대시보드 시각화 및 맞춤형 피드백(일일 권장량, 식단 제안)

---

## 기술적 차별점 (Technical Keypoints)

1. 하이브리드 영양 분석 알고리즘
   - AI(LLM)가 이미지를 통해 분석한 불확실한 수치들을 머신러닝 회귀 모델로 재검증하여 신뢰도 향상.
2. 사용자 중심 맞춤 설계
   - BMI, 선호/기피 정보, 생활 패턴을 프롬프트 엔지니어링에 반영해 실현 가능성이 높은 식단 제공.
3. 데이터 정합성 및 보안
   - Streamlit 세션 관리를 통해 입력 데이터 누락 방지.
   - API 키 및 민감 정보는 환경 변수/비밀 파일로 분리하여 관리.

---

## 데이터셋 및 환경 설정

- 데이터 출처: 식품의약품안전처 및 공공데이터포털의 식품 영양성분 표준 데이터 활용
- 예시 데이터 파일: `data/국가표준식품성분표_250426공개.csv`, `data/20250408_음식DB.csv` 등
- 데이터 처리: pandas로 CSV 로드 및 실시간 필터/연산

---

## 설치 및 실행 가이드

아래 예시는 로컬 개발 환경(Windows PowerShell / Bash)을 기준으로 합니다.

1) 저장소 복제

PowerShell:

```powershell
git clone https://github.com/your-repo/mat-chum-sik.git; cd mat-chum-sik
```

Bash (Linux / macOS):

```bash
git clone https://github.com/your-repo/mat-chum-sik.git
cd mat-chum-sik
```

2) 환경 변수 등록

Streamlit 비밀 또는 API 키는 `.streamlit/secrets.toml` 또는 OS 환경 변수로 설정하세요.

예시 `.streamlit/secrets.toml`:

```toml
# .streamlit/secrets.toml
[google]
GEMINI_API_KEY = "YOUR_GOOGLE_GEMINI_KEY"
```

> 주의: 실제 키는 절대 저장소에 커밋하지 마세요. CI/CD에는 별도 시크릿 관리 기능을 사용하세요.

3) 패키지 설치

PowerShell / Bash (가상환경 권장):

```bash
python -m venv .venv; .\.venv\Scripts\Activate.ps1  # PowerShell
# 또는 (bash)
# python -m venv .venv; source .venv/bin/activate

pip install -r requirements.txt
# 필요 시 추가 설치
pip install google-generativeai pandas streamlit plotly scikit-learn
```

4) 앱 실행 (Streamlit)

```bash
streamlit run app.py
```

---

## 사용 흐름 예시

1. 웹 UI에서 신체 정보 입력 및 영양 성분이 궁금한 음식 사진 업로드
2. AI가 음식명을 예측하고 기초 영양성분을 텍스트로 반환
3. 정규표현식으로 수치 추출 → 회귀 모델로 보정
4. 보정 결과를 시각화하여 사용자에게 권장 식단 출력

---

## 프로젝트 구조

```
1team_project/
├─ app.py
├─ app_ml.py
├─ app_eda.py
├─ app_img.py
├─ app_pref.py
├─ app_user_info.py
├─ requirements.txt
├─ README.md
└─ data/
   ├─ 국가표준식품성분표_250426공개.csv
   ├─ food_calorie_model.pkl
   └─ 20250408_음식DB.csv
```

---

## 기여 및 라이선스

기여는 환영합니다. 이 저장소를 fork하고 PR을 보내주세요. 라이선스 및 코드 스타일 가이드는 프로젝트 루트에 추가하세요.

---

문의: 프로젝트 관련 질문은 이 저장소의 Issue를 이용해 주세요.

