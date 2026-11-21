# 그로킹 워크북 — 외운 것과 깨우친 것 사이

딥러닝의 **그로킹(grokking, 지연된 일반화)** 을 다루는 A4 워크북.
정의 → 원리(암기 해 vs 일반화 해, 가중치 노름, weight decay) → 세 국면 → 컴퓨터 비전에서의 모습 →
Kaggle 실전 응용(조기 종료 편향 제거, 지름길 진단, 30분 사전 필터, 12시간 타임박스) 순서.

## 파일

- `docs/grokking.html` — 워크북 원본(인쇄용 A4 CSS, MathJax)
- `docs/grokking.pdf` — 렌더 결과 21쪽
- `docs/cover.png`, `docs/page-03.png` — 미리보기

## 한 줄 요약

train이 100%가 된 뒤에도 val이 chance에 머무는 구간이 있고, 그 뒤 아주 늦게 val이 솟는다.
원인은 (1) 암기 해와 일반화 해가 동시에 존재하고 (2) 정규화가 가중치 노름을 낮추는 속도가 느리기 때문.
겉은 계단이지만 내부 진행은 매끄럽다. 비전에서는 약하게 나타나며, 데이터가 적고 하위 구조(site/subclass)가
있을 때 선명해진다. 실무 가치는 "모델이 언제 지름길에서 진짜 특징으로 갈아타는가"를 진단하는 데 있다.

## 근거 문헌

1. Power et al. 2022, *Grokking* — arXiv:2201.02177
2. Nanda et al. 2023, *Progress Measures for Grokking via Mechanistic Interpretability* — arXiv:2301.05217
3. Liu et al. 2022, *Towards Understanding Grokking* — arXiv:2205.10343
4. Liu et al. 2023, *Omnigrok* — arXiv:2210.01117 (MNIST/IMDb/QM9로 확장)
5. *Grokking at the Edge of Numerical Stability*, ICLR 2025 — arXiv:2501.04697
6. *Grokking Explained: A Statistical Phenomenon*, 2025 — arXiv:2502.01774 (클래스-서브클래스 구조)
7. *Deep Networks Always Grok and Here is Why*, 2024 — arXiv:2402.15555

## 재생성

```bash
CH="/mnt/c/Program Files/Google/Chrome/Application/chrome.exe"
"$CH" --headless=new --disable-gpu --no-sandbox --no-pdf-header-footer \
  --virtual-time-budget=30000 \
  --print-to-pdf="D:\kimaki-projects\grokking-workbook\docs\grokking.pdf" \
  "file:///D:/kimaki-projects/grokking-workbook/docs/grokking.html"
```

본문의 모든 "계산값" 표는 python3로 실제 계산했고, 코드 스니펫은 `py_compile`로 문법 검사했다.
그림은 개념도이며 측정값이 아니다.
