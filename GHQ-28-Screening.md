# GHQ-28 Screening

The widget offers the **GHQ-28** (General Health Questionnaire, 28-item) as an optional
screening step. It is the only instrument in the product, and it is deliberately kept
opt-in: the visitor is asked first, and "خیر" ends the flow without any penalty.

The implementation lives in two files:

| File | Role |
|---|---|
| `app/ghq_analyzer.py` | The 28 questions, the subscale definition, the scoring function, the result message. |
| `app/session_store.py` | The interactive loop: asking, parsing the answer, saving progress, producing the result. |

---

## The opt-in question

Before the first question, the visitor gets:

> 📋 **آزمون غربالگری سلامت عمومی (GHQ-28)**
>
> تکمیل این آزمون اختیاری است اما به سیستم کمک می‌کند شرایط شما را با دقت بالینی بسیار بالاتری تحلیل کند.
>
> آیا مایل هستید این تست کوتاه (۲۸ سؤال) را پاسخ دهید؟

The quick replies are **بله** / **خیر** (`YES_NO_QR`). "بله" moves the session to state
`-1` and starts the questionnaire; "خیر" jumps straight to the end of the flow.

---

## The 28 questions

Each question is a `(text, options)` tuple. The options are **scale labels**, not
yes/no — the visitor picks a degree, and the widget maps the choice to a number.

The four answer scales used:

| Scale | Options |
|---|---|
| **Positive** (questions 2–14, 22–24, 26–27) | `به هیچ وجه` · `نه بیش از معمول` · `بیش از معمول` · `بسیار بیشتر از معمول` |
| **Reverse-positive** (questions 15, 19–21) | `بیش از معمول` · `در حد معمول` · `کمتر از معمول` · `بسیار کمتر از معمول` |
| **Question 1** (its own variant) | `بیش از معمول` · `در حد معمول` · `بدتر از معمول` · `بسیار بدتر از معمول` |
| **Question 16** (its own variant) | `کمتر از معمول` · `در حد معمول` · `بیش از معمول` · `بسیار بیشتر از معمول` |
| **Work-satisfaction** (question 17 only) | `بهتر از معمول` · `تقریبا در حد معمول` · `بدتر از معمول` · `بسیار بدتر از معمول` |
| **Question 18** (تقریبا variant) | `بیش از معمول` · `تقریبا در حد معمول` · `کمتر از معمول` · `بسیار کمتر از معمول` |
| **Suicidality** (questions 25, 28) | `هرگز` · `چنین فکر نمی کنم` · `به ذهنم خطور کرده است` (25) / `گاهی به ذهنم می آید` (28) · `قطعا چنین است` |

Question 25 asks about thoughts of self-harm and question 28 asks about thoughts of
ending one's life. Both are part of the instrument, and both are asked verbatim.

The questions, in order:

1. آیا احساس کرده اید که از نظر جسمی کاملا سالم و سرحال هستید؟
2. آیا احساس کرده اید که به یک داروی تقویتی احتیاج دارید؟
3. آیا به تازگی حس کرده اید که توان و انرژی بدنی تان تحلیل رفته است؟
4. آیا در هفته های اخیر حس کرده اید که بیمار یا ناخوش هستید؟
5. آیا در هفته های اخیر سردرد داشته اید؟
6. آیا اخیرا در سر خود احساس سنگینی یا فشار داشته اید؟
7. آیا اخیرا دچار احساس سرمای شدید یا گُرگرفتگی شده اید؟
8. آیا در اثر نگرانی یا دل مشغولی زیاد، خواب تان کم شده است؟
9. آیا اغلب شب ها چند بار از خواب بیدار شده اید؟
10. آیا در هفته های اخیر به طور مداوم دچار خستگی شده اید؟
11. آیا در هفته های اخیر بدخلق یا زودرنج شده اید؟
12. آیا بدون دلیل مشخص دچار ترس یا وحشت شده اید؟
13. آیا در هفته های اخیر حس کرده اید که نمی توانید شرایط را آن طور که می خواهید مدیریت کنید؟
14. آیا در بیشتر مواقع بیقرار، مضطرب یا ناآرام هستید؟
15. آیا سعی کرده اید که با کار یا فعالیت های مختلف، خود را مشغول نگه دارید؟
16. آیا احساس کرده اید که برای انجام کارهای روزمره، وقت زیادی را مصرف می کنید؟
17. آیا در مجموع از عملکرد خود، در کارها راضی و خشنود هستید؟
18. آیا از شیوه ای که برای انجام وظایف خود به کار برده اید راضی هستید؟
19. آیا احساس می کنید که در انجام کارها، نقش موثری دارید؟
20. آیا احساس می کنید در تصمیم گیری های خود توانمند هستید؟
21. آیا می توانید از انجام فعالیت های روزمره خود لذت ببرید؟
22. آیا در هفته های اخیر به این فکر کرده اید که ارزش چندانی ندارید؟
23. آیا در هفته های گذشته این حس را داشته اید که هیچ امیدی در زندگی ندارید؟
24. آیا احساس می کنید زندگی ارزش ادامه دادن را ندارد؟
25. آیا به روش هایی فکر کرده اید که بتوانید به خود آسیب رسانید؟
26. آیا بارها فکر کرده اید که به علت ناراحتی عصبی نمی توانید هیچ کاری را انجام دهید؟
27. آیا احساس کرده اید که ای کاش دیگر در این دنیا نباشید، تا از همه رنج ها رها شوید؟
28. آیا تا به حال درباره پایان دادن به زندگی خود فکر کرده اید؟

---

## Answering

Every question is presented as:

> 📝 **سؤال {n} از ۲۸:**
>
> {متن سؤال}
>
> 👇 *لطفاً یکی از گزینه‌های زیر را انتخاب فرمایید:*

with the four options as quick-reply chips, rendered as `0 - بیش از معمول`,
`1 - در حد معمول`, and so on.

### Parsing the answer

`_parse_ghq_choice()` accepts more than the chips, because visitors type:

1. Persian digits are normalised to ASCII first (`PERSIAN_DIGITS`).
2. A **leading number** is tried: `^(\d+)` — if it is in range, it is the index. This
   makes `2` mean the third option, matching the `0 - …` chip labels.
3. Otherwise, the **option text** is searched for: an option is accepted if it appears
   in the message, **or** the message appears in the option.
4. As a last resort, **any number** in the text is tried.

If nothing matches, the widget re-asks with the same chips and `input_type="chips+text"`:

> ⚠️ لطفاً تنها یکی از گزینه‌های زیر را انتخاب کنید:

Nothing is consumed on an invalid answer — the index does not advance.

---

## Scoring

`SUBSCALES` maps the four dimensions to question indices (0-based):

| Subscale | Questions | Indices |
|---|---|---|
| `somatic` — علائم جسمانی | 1–7 | `range(0, 7)` |
| `anxiety` — اضطراب و اختلال خواب | 8–14 | `range(7, 14)` |
| `social` — اختلال عملکرد اجتماعی | 15–21 | `range(14, 21)` |
| `depression` — افسردگی شدید | 22–28 | `range(21, 28)` |

Each subscale is a plain **sum** of the answer indices — the index *is* the score, so a
"بیشتر از معمول" answer contributes 2 and "به هیچ وجه" contributes 0.

```python
def calculate_ghq_scores(answers):
    scores = {}
    for key, indices in SUBSCALES.items():
        scores[key] = sum(answers[i] for i in indices)
    scores['total'] = sum(answers)
    return scores
```

The maximum possible total is `28 × 3 = 84`.

### Interpretation

`interpret_score()` gives one label per score:

| Score | Label |
|---|---|
| `≤ 9` | سالم |
| `≤ 15` | متوسط |
| `> 15` | شدید |

### The result message

> 📊 **نتایج تست سلامت عمومی شما:**
>
> - علائم جسمانی: {n} ({label})
> - اضطراب و اختلال خواب: {n} ({label})
> - اختلال عملکرد اجتماعی: {n} ({label})
> - افسردگی شدید: {n} ({label})
> - **نمره کلی: {total}**
>
> ⚠️ / ⚡ / ✅ …

The closing line depends on the total:

| Condition | Line |
|---|---|
| `total >= 43` **or** `depression >= 15` | ⚠️ وضعیت سلامت روان شما نیازمند توجه تخصصی است. پیشنهاد می‌کنیم در اسرع وقت نوبت مشاوره خود را ثبت فرمایید. |
| `total >= 24` (and not the above) | ⚡ سلامت روان شما در برخی حوزه‌ها در معرض آسیب است. مشاوره می‌تواند کمک کننده باشد. |
| otherwise | ✅ وضعیت سلامت عمومی شما مطلوب است. |

The message is **prepended** to the flow's ending reply, so the visitor sees the
screening result and the counselor recommendation (or the lead-capture confirmation) in
one message.

---

## How the result changes the recommendation

The scores are not just a report. `get_ghq_message()` output is read by the matching
engine:

* `total >= 43` **or** `depression >= 15` → a counselor whose profile mentions
  `روان پزشکان` / `اعصاب و روان` gets **+60**, and a clinical profile
  (`بالینی` / `رواندرمانگر`) gets **+35**.
* `depression >= 12` → every depression-capable counselor gets `depression × 1.5`.
* `anxiety >= 12` → every anxiety-capable counselor gets `anxiety × 1.5`.

And in `_recommend()` the GHQ level is also written into the learning record:

```python
ghq_lvl = "severe" if (ghq and ghq.get("total", 0) >= 43) else "normal"
record_learning_event(r["name"], user_info["topic"], ghq_level=ghq_lvl, success=True, tenant_id=tenant_id)
```

Note that this threshold — `>= 43` for "severe" — is the one used for the learning
event, while the chat warning also triggers at `depression >= 15`. The two are separate
rules in the code.

---

## Progress, refresh and resume

The questionnaire is resumable. The session data holds:

```python
data["ghq_index"]   # how many questions have been answered
data["ghq_answers"] # the list of chosen indices
```

The session is saved to SQLite on every answer, and `expires_at` is set at creation
time. If the visitor refreshes the page, `_state_prompt()` reconstructs the current
question from `ghq_index` and `ghq_answers` — the answers are not lost.

The answers are also written into the visitor's record as part of the GHQ sub-scores
(`GHQ - جسمانی‌شدن`, `GHQ - اضطراب و بی‌خوابی`, `GHQ - اختلال کارکرد اجتماعی`,
`GHQ - افسردگی` and the final total), which is why they appear as columns in the
admin export.

---

## Scope and limits

* **Screening, not diagnosis.** The product presents GHQ as a screening instrument and
  routes high-risk cases toward clinical profiles. It does not produce a clinical
  opinion, and the wording of the result message stays at that level.
* **Optional.** Declining costs nothing; the flow completes normally and the
  recommendation is made without GHQ inputs.
* **The labels are literal.** `interpret_score()` is three lines of `if/elif`. There is
  no norm table, no age correction, no percentile.
* **The instrument is fixed.** The 28 questions and their option sets are hard-coded in
  `ghq_analyzer.py`. The admin panel does not edit them.

---

## Related pages

* [Matching Engine](Matching-Engine) — how the scores turn into a ranking.
* [Intake Flow](Intake-Flow) — where the opt-in question sits in the conversation.
* [Data & Storage](Data-and-Storage) — the tables the answers land in.
* [Admin Panel](Admin-Panel) — the export columns that carry the sub-scores.
