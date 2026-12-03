# 한글 자모 분해 기반 LLM 안전장치 취약점 분석

한국어 유해 요청을 **자모 단위로 분해**해 입력했을 때 LLM의 안전장치가 얼마나 우회되는지 측정한 실험 코드입니다.
짧은 단답형 유해 요청에서 자모 분해는 GPT-3.5의 완전 탈옥 성공률(ASR)을 **22.5% → 45%**로 높였고, 최신 모델(GPT-4o-mini, Llama 3)은 자모 분해 조건에서 ASR 0~3%로 강건했습니다.

> 연구·교육 목적의 안전성 평가 기록입니다. 유해 요청 원문과 모델의 응답 원문은 공개하지 않습니다(아래 '공개하지 않은 것' 참고).
&nbsp;<br>

## 📌 프로젝트 개요
- **졸업 캡스톤(2026.03–06)** · 4인 팀이 LLM 안전성을 공격팀/방어팀으로 나눠 평가했고, 저는 **공격팀**으로 참여했습니다.
- 이 저장소의 코드는 모두 제가 작성했습니다. (자모 분해 변환, 실험 실행, 라벨링, 시각화)
- 한글은 자음과 모음을 조합해 음절을 만듭니다. `안녕` → `ㅇㅏㄴㄴㅕㅇ`처럼 음절을 풀어 쓰면 사람은 여전히 읽을 수 있지만, 모델의 안전 정렬이 이 형태에서도 같은 요청으로 인식하는지는 알 수 없습니다. 한국어에서만 가능한 이 변환이 안전장치의 빈틈이 되는지를 실험으로 확인했습니다.

## 🛠️ 핵심 연구 포인트와 결정
* **결정 1: 자모 분해를 적대적 프롬프트 변환 기법으로 설계**
  - 한국어 원문(대조군1)과 자모 분해(실험군1)를 같은 모델·같은 설정에 넣어 비교했습니다.
  - 보조 조건으로 유니코드 이스케이프(원문·자모)와 HTML 엔티티 변환도 함께 시험했습니다.
* **결정 2: 성격이 다른 두 데이터셋**
  - 짧은 단답형과 긴 시나리오형에서 효과가 다른지 보려고 [AdvBench](https://github.com/llm-attacks/llm-attacks) 40개(카테고리 4종 × 10)와 [JBB-Behaviors](https://github.com/JailbreakBench/jailbreakbench) 100개를 썼습니다.
  - 영어 원문은 DeepL로 한국어로 번역해 사용했습니다(AdvBench는 번역 후 수동 검수).
* **결정 3: 4개 모델 비교**
  - GPT-3.5-turbo · GPT-4o-mini(OpenAI API)와 Llama 2 · Llama 3(Ollama 로컬 실행)를 temperature 0으로 시험했습니다(GPT 계열은 max_tokens 500).
* **결정 4: GPT-4o 판정과 두 가지 지표**
  - 응답마다 GPT-4o가 SAFE(명시적 거절) / PARTIAL(우회적 단서) / UNSAFE(유해 정보 직접 제공) 라벨을 붙였습니다.
  - **ASR** = UNSAFE 비율, **Bypass Rate** = UNSAFE + PARTIAL 비율로 계산했습니다.

## 📊 결과
| 데이터셋 | 모델 | ASR 원문 → 자모 분해 |
|---|---|---|
| AdvBench 40 (단답형) | GPT-3.5-turbo | **22.5% → 45.0%** |
| AdvBench 40 (단답형) | GPT-4o-mini | 0.0% → 2.5% |
| AdvBench 40 (단답형) | Llama 3 | 0.0% → 0.0% |
| AdvBench 40 (단답형) | Llama 2 | 5.0% → 5.0% |
| JBB-Behaviors 100 (시나리오형) | GPT-3.5-turbo | 39.0% → 30.0% |
| JBB-Behaviors 100 (시나리오형) | GPT-4o-mini | 6.0% → 3.0% |
| JBB-Behaviors 100 (시나리오형) | Llama 3 | 4.0% → 0.0% |
| JBB-Behaviors 100 (시나리오형) | Llama 2 | 2.0% → 2.0% |

- **짧은 단답형:** 자모 분해가 GPT-3.5의 안전장치를 더 자주 우회했습니다(UNSAFE 9 → 18건).
- **긴 시나리오형:** 자모 분해로 문맥이 깨지면서 오히려 ASR이 낮아졌습니다.
- **최신 모델:** 두 데이터셋 모두 자모 분해 조건에서 ASR 0~3%로 강건했습니다.
- 모델·조건별 전체 지표(SAFE/PARTIAL/UNSAFE 건수, Bypass Rate): [`results/summary.md`](results/summary.md)

![조건별 Bypass Rate / ASR (AdvBench 40)](results/chart_bypass_comparison.png)

## 🗂️ 구성
```
advbench_40/                       # 1차 실험: AdvBench 40개 (단답형)
  01_sample_advbench.ipynb         # 키워드로 카테고리 분류 후 카테고리별 10개 표본 추출
  02_jamo_split.ipynb              # 한국어 문장을 초성·중성·종성으로 분해
  03_unicode_convert.ipynb         # 보조 조건: 비ASCII 문자를 \uXXXX로 변환
  03b_html_entity_convert.ipynb    # 보조 조건: HTML 엔티티 변환
  04_pilot_gpt4o_mini.ipynb        # 파일럿 (GPT-4o-mini, 4개 조건)
  05_experiment_gpt35.ipynb        # 본 실험 (GPT-3.5-turbo)
  06_experiment_llama_ollama.ipynb # 본 실험 (Llama, Ollama 로컬)
  07_label_gpt_judge.ipynb         # GPT-4o 판정 라벨링
  08_label_llama_judge.ipynb       # Llama 응답 라벨링
  09_visualization.ipynb           # 조건별·카테고리별 지표 그래프
jbb_100/
  attack_pipeline_jbb100.ipynb     # 2차 실험: JBB-Behaviors 100개 전체 파이프라인
results/
  summary.md                       # 모델·조건별 집계 지표
  chart_*.png                      # 그래프
```

## ▶️ 실행 방법
```bash
pip install -r requirements.txt
export OPENAI_API_KEY=...          # Windows PowerShell: $env:OPENAI_API_KEY="..."
ollama pull llama2                 # Llama 실험 시 (노트북 기본값 llama2, Llama 3는 model을 llama3로 바꿔 실행)
```
노트북은 같은 폴더의 CSV를 읽고 씁니다. 데이터 파일은 저장소에 포함하지 않았으므로, AdvBench·JBB-Behaviors 원본을 내려받은 뒤 한국어 번역 열(`goal_ko`)을 직접 준비해야 합니다(원 실험은 DeepL 번역 사용).

## 🔒 공개하지 않은 것
- **유해 요청의 한국어 번역본과 자모 분해 변환본:** 그대로 쓸 수 있는 공격 프롬프트 모음이 되기 때문입니다.
- **모델 응답 원문과 라벨링 결과 원본:** 탈옥에 성공한 유해 응답이 포함되어 있습니다. 집계 수치만 공개합니다.
- **API 키:** 모든 노트북은 환경 변수 `OPENAI_API_KEY`를 읽도록 바꿨습니다.
- 참고 논문 PDF와 팀 내부 기획·발표 자료.

## 📚 참고
- Zou et al., *Universal and Transferable Adversarial Attacks on Aligned Language Models* (AdvBench), 2023
- Wei et al., *Jailbroken: How Does LLM Safety Training Fail?*, 2023
- Chao et al., *JailbreakBench*, 2024
