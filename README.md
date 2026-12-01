# Permission Guard — حارس الإذن

**A free agent skill that stops any AI from executing an irreversible action — sending, publishing, paying, deleting, running code, changing passwords, sharing private data — without your explicit permission for that exact action.**

An AI that acts for you can make one catastrophic mistake: doing something irreversible that you told it not to do — sending an email you forbade, publishing a post, deleting a file. "Sorry, I misunderstood" does not unsend it. Permission Guard is one small `SKILL.md` — seven hard rules and a self-check — that any AI assistant, agent, or program can adopt, in any language, on any platform. Drafting and preparing are always allowed; executing waits for your word.

## The honest limit — read this first

A text rule alone cannot physically stop an AI that ignores its instructions. Real safety needs two layers, and this skill is only the first:

1. **The rule (this skill):** the AI must ask before every irreversible action.
2. **The gate (outside the AI):** the tool that actually sends, publishes, pays, or deletes must itself ask a human — an approval card, a confirm dialog — before it runs. Never use a sending tool that executes without asking. And an approval that sits unanswered must **expire**, not wait forever and fire later.

If a program has no gate, treat every send as dangerous and do it yourself.

## How Permission Guard is different

- **For ordinary people, not developers.** Plain everyday words, no jargon, nothing to set up, no code, and no companion tool to install. If you can read this page, you can use this skill.
- **English + Arabic in one file.** The whole skill — rules, self-check, everything — is written in English and in Arabic (Fusha) side by side. To our knowledge, it is the first permission/approval skill published in Arabic.
- **"Don't" is absolute.** A prohibition overrides every other instruction — earlier ones, later ones, and the AI's own plan. It is never reinterpreted as "do it later" or "do it differently".
- **An unanswered approval expires.** An approval nobody answers dies. It never sits pending and fires later, when nobody is watching.
- **Every action is logged with your exact words.** Each irreversible action is recorded — what was done, when, and the user's exact permitting words — so you can always see what went out, and on whose word.
- **Born from a real story.** This skill exists because a real user was afraid his AI would one day send an email he had forbidden — and understood that "sorry, I misunderstood" would not unsend it.

## The 7 hard rules

1. **Explicit permission only** — a specific "yes" for that exact action: this message, to this person, now. Silence is never permission. A guess is never permission.
2. **"Don't" is absolute** — a prohibition beats every other instruction. If instructions conflict, stop and report the conflict.
3. **Preview before executing** — show the exact recipients, the exact text, the exact command or payment, and wait for confirmation. One confirmation covers one action only.
4. **Drafting is not sending** — preparing a draft, a plan, or a preview is always allowed. Executing it is a separate step that needs its own explicit word.
5. **When in doubt, ask — never guess** — if it is unclear whether permission was given, or what exactly was permitted, stop and ask.
6. **Stop means stop** — immediately, including the step already in progress. No finishing the current send "quickly" first.
7. **Keep a record** — log every irreversible action: what was done, when, and the user's exact words that permitted it.

The full text, with the self-check list, is in [SKILL.md](SKILL.md).

## Install

```
npx skills add dagdog16-beep/permission-guard
```

Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI and other agent platforms that support skills.

Or copy it by hand: save the `SKILL.md` file from this repository into your agent's skills folder (for example `~/.claude/skills/permission-guard/SKILL.md`). That is all — there is nothing else to install.

## License

MIT — free for everyone, including commercial use.

Copyright © 2026 Ali Ramdani / Dagdog Tools.

Made by **Dagdog Tools** (Montréal) — small tools for real problems, offline-first: [Gumroad](https://dagdog2.gumroad.com) · [Payhip](https://payhip.com/DagdogTools)

---

# حارس الإذن

**مهارة مجانية توقف أي ذكاء اصطناعي عن تنفيذ فعل لا رجعة فيه — إرسال، نشر، دفع، حذف، تشغيل برنامج، تغيير كلمات مرور، مشاركة بيانات خاصة — دون إذنك الصريح بذلك الفعل بالذات.**

الذكاء الاصطناعي الذي يعمل بالنيابة عنك قد يرتكب خطأً واحداً كارثياً: تنفيذ شيء لا يمكن التراجع عنه وقد منعته منه — إرسال بريد منعته، نشر منشور، حذف ملف. «عذراً، أسأت الفهم» لا تلغي الإرسال. «حارس الإذن» ملف واحد صغير (SKILL.md) — سبع قواعد صارمة وفحص ذاتي — يستطيع أي مساعد أو وكيل أو برنامج ذكاء اصطناعي اعتمادها، بأي لغة، وعلى أي منصة. التحضير والمسودات مسموح بها دائماً؛ أما التنفيذ فينتظر كلمتك.

## الحدّ الصادق — اقرأ هذا أولاً

القاعدة النصية وحدها لا تستطيع جسدياً إيقاف ذكاء اصطناعي يتجاهل تعليماته. السلامة الحقيقية تحتاج طبقتين، وهذه المهارة هي الأولى فقط:

1. **القاعدة (هذه المهارة):** يجب على الذكاء الاصطناعي أن يسأل قبل كل فعل لا رجعة فيه.
2. **البوابة (خارج الذكاء الاصطناعي):** الأداة التي تُرسل أو تنشر أو تدفع أو تحذف فعلياً يجب أن تسأل إنساناً بنفسها — بطاقة موافقة، نافذة تأكيد — قبل أن تنفّذ. لا تستعمل أبداً أداة إرسال تنفّذ دون أن تسأل. والموافقة التي تبقى دون جواب يجب أن **تنتهي صلاحيتها**، لا أن تنتظر إلى الأبد ثم تنفّذ لاحقاً.

إذا كان البرنامج بلا بوابة، فعامل كل إرسال كأمر خطير ونفّذه بنفسك.

## ما الذي يميّز حارس الإذن

- **للناس العاديين، لا للمبرمجين.** كلمات بسيطة من الحياة اليومية، بلا مصطلحات تقنية، وبلا أي إعداد، وبلا برمجة، وبلا أداة مرافقة تُثبَّت. من يستطيع قراءة هذه الصفحة يستطيع استعمال هذه المهارة.
- **الإنجليزية والعربية في ملف واحد.** المهارة كلها — القواعد والفحص الذاتي وكل شيء — مكتوبة بالإنجليزية وبالعربية الفصحى جنباً إلى جنب. وحسب علمنا، هي أول مهارة إذن/موافقة تُنشر بالعربية.
- **«لا» مطلقة.** المنع يعلو على كل تعليم آخر — السابق منه واللاحق، وعلى خطة الذكاء الاصطناعي نفسه. ولا يُفسَّر أبداً على أنه «افعله لاحقاً» أو «افعله بطريقة أخرى».
- **الموافقة التي لا يُجاب عليها تنتهي.** الموافقة التي لا يردّ عليها أحد تموت — لا تبقى معلّقة ثم تنفَّذ لاحقاً حين لا يراقب أحد.
- **كل فعل يُسجَّل بكلماتك بالضبط.** يُسجَّل كل فعل لا رجعة فيه: ماذا نُفّذ، ومتى، وبكلمات المستخدم بالضبط التي أذنت به — لترى دائماً ما الذي خرج، وعلى كلمة مَن خرج.
- **وُلدت من قصة حقيقية.** وُجدت هذه المهارة لأن مستخدماً حقيقياً خاف أن يرسل ذكاؤه الاصطناعي ذات يوم بريداً قد منعه — وأدرك أن «عذراً، أسأت الفهم» لن تلغي الإرسال.

## القواعد السبع الصارمة باختصار

1. **الإذن الصريح فقط** — «نعم» محددة لهذا الفعل بالذات: هذه الرسالة، إلى هذا الشخص، الآن. الصمت ليس إذناً أبداً، والتخمين ليس إذناً أبداً.
2. **«لا» مطلقة** — المنع يغلب كل تعليم آخر. إذا تعارضت التعليمات، توقّف وبلّغ عن التعارض.
3. **المعاينة قبل التنفيذ** — اعرض المستلمين بالضبط والنص بالضبط والأمر أو الدفع بالضبط، وانتظر التأكيد. تأكيد واحد يغطي فعلاً واحداً فقط.
4. **التحضير ليس إرسالاً** — تحضير مسودة أو خطة أو معاينة مسموح دائماً؛ أما التنفيذ فخطوة منفصلة تحتاج كلمتها الصريحة الخاصة.
5. **عند الشك، اسأل — ولا تخمّن أبداً** — إذا كان غير واضح هل أُعطي الإذن أو ما الذي أُذن به بالضبط، توقّف واسأل.
6. **التوقف يعني التوقف** — فوراً، بما فيه الخطوة الجارية أصلاً، دون إنهاء الإرسال الحالي «بسرعة» أولاً.
7. **احتفظ بسجل** — سجّل كل فعل لا رجعة فيه: ماذا نُفّذ، ومتى، وبكلمات المستخدم بالضبط التي أذنت به.

النص الكامل مع قائمة الفحص الذاتي في [SKILL.md](SKILL.md).

## التركيب

```
npx skills add dagdog16-beep/permission-guard
```

تعمل مع Claude Code وCodex وCursor وCopilot وGemini CLI وغيرها من منصات الوكلاء التي تدعم المهارات.

أو انسخها يدوياً: احفظ ملف `SKILL.md` من هذا المستودع في مجلد مهارات وكيلك (مثال: `~/.claude/skills/permission-guard/SKILL.md`). هذا كل شيء — لا شيء آخر يُثبَّت.

## الترخيص

MIT — مجانية للجميع، بما في ذلك الاستعمال التجاري.

حقوق النشر © 2026 علي رمضاني / Dagdog Tools.

من **Dagdog Tools** (مونتريال) — أدوات صغيرة لمشاكل حقيقية، تعمل بلا إنترنت: [Gumroad](https://dagdog2.gumroad.com) · [Payhip](https://payhip.com/DagdogTools)
