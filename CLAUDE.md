# ESC_WORD — 주간 영어 단어 퀴즈

매주 **월요일**에 단어 세트 1개를 `data.json` 끝에 추가한다. 커밋 메시지는 날짜 `YYMMDD` (예: `261214`).

## 데이터 형식

```json
{
    "title": "주제 이름 + 이모지",
    "date": "YYYY-MM-DD",
    "questions": [
        {
            "meaning": "한국어 뜻",
            "answers": ["기본형", "예문에 들어갈 형태"],
            "sentence": "빈칸은 ___ 로 표시한 예문."
        }
    ]
}
```

- 한 세트에 **15문제**.
- `answers[0]`은 학습 카드에 큰 글씨로 표시되고, **마지막 answers**는 예문 빈칸에 채워진다. 그래서 마지막 값은 반드시 예문 문법에 맞아야 한다 (예: `["decorate", "decorated"]`).
- 정답 비교는 대소문자, 하이픈/띄어쓰기, 둥근 따옴표를 구분하지 않는다. 그러니 `year-end party` / `year end party`처럼 띄어쓰기만 다른 형태는 따로 넣지 않는다.
- 기존 파일 스타일을 따른다: 4칸 들여쓰기, `answers` 배열은 한 줄, 세트 사이에 빈 줄 하나.

## 다른 언어 (일본어·중국어·스페인어·프랑스어)

- 오른쪽 위에서 배울 언어를 고른다 (기기에 저장, `?lang=ja` 주소로도 가능). 영어는 지금처럼 `data.json`, 나머지는 `data-ja.json`, `data-zh.json`, `data-es.json`, `data-fr.json`. 형식은 같다.
- 일본어·중국어 문제에는 `"reading"`(히라가나 / 성조 있는 병음)을 넣는다. 학습 카드에서 단어 밑에 보이고, 테스트에서도 정답으로 받는다 (병음은 성조·띄어쓰기 없이, 가타카나로 쳐도 정답).
- 영어 말고 다른 언어의 테스트는 4지선다다 (키보드로 치기 어려워서). 보기는 같은 세트의 다른 문제 정답(마지막 answers) 3개라서, 한 세트 안에서 정답 형태가 서로 겹치지 않게 만든다.
- 스페인어·프랑스어는 악센트를 안 쳐도 정답 (`ano` = `año`, `voeux` = `vœux`).
- 일본어 동사처럼 형태가 바뀌면 `answers`에 가나 형태를 중간에 넣어도 된다 (예: `["目標を立てる", "もくひょうをたて", "目標を立て"]`). 마지막 값은 여전히 예문에 들어갈 형태.
- 중복 검사 스크립트는 파일 이름만 바꿔서 언어별로 돌린다.

## 예약 공개

- 페이지는 `date`가 오늘(사용자 로컬 날짜) 이하인 세트만 목록에 보여준다. 그래서 미래 날짜 세트를 미리 넣어 두면 해당 월요일에 자동으로 보인다.
- 단, `data.json`을 직접 열면 미래 세트도 보인다.

## 단어 선정 규칙

1. **한국어에서 영어 그대로 쓰는 외래어는 빼기.** 학습 가치가 없다.
   - 예: burnout(번아웃), stress, diet, update, battery, app, Wi-Fi, perm, cut, shampoo, coffee, PT, schedule, meeting
   - 판단 기준: 한국 사람이 한국어 대화에서 그 영어 발음 그대로 쓰면 제외.
   - 단, 같은 단어라도 한국어와 뜻이나 쓰임이 다른 표현은 괜찮다 (예: `hit the gym`, `work out`은 OK, `health`는 제외).
2. **과거 세트와 정답이 겹치면 안 된다.** 추가 전에 아래 스크립트로 확인한다.
3. **같은 주제를 다시 다뤄도 된다** (병원, 은행, 운전 등 반복됨). 다만 각도를 바꾸고 단어는 새로 고른다.
4. **한국 생활이나 직장인 맥락을 살린다.** 예: fine dust, temperature difference, company dinner, digital certificate, district office.
5. **시즌에 맞는 주제를 고른다.** 예: 12월 크리스마스, 1월 연말정산, 설날 직전 주 설날.
6. 실생활에서 바로 쓰는 단어, 구동사, 구어 표현 위주로. 예문은 자연스러운 일상 문장으로.

## 중복 검사

```bash
python3 - <<'EOF'
import json, re
norm = lambda s: re.sub(r'\s+', ' ', s.lower().replace('-', ' ').replace('\u2019', "'")).strip()
d = json.load(open('data.json'))
seen = {}
for s in d:
    for q in s['questions']:
        for a in q['answers']:
            k = norm(a)
            if k in seen and seen[k] != s['date']:
                print(f"중복: {a!r}  {seen[k]} ↔ {s['date']}")
            seen.setdefault(k, s['date'])
EOF
```

과거 세트끼리의 기존 중복도 나온다. 새로 추가한 날짜가 포함된 줄만 확인하면 된다.
