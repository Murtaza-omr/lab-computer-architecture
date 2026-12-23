# LAB 05 — محاكي معمارية الحاسوب | Computer Architecture Simulator

**MURTAZA ENGINEERING & TECHNOLOGY LABS · LAB 05**
**المطور مرتضى / Developer Mortada** · Developer: MURTAZA

- 🔗 المعاينة الحية / Live preview: https://murtaza-omr.github.io/lab-computer-architecture/
- 📦 المستودع / Repository: https://github.com/Murtaza-omr/lab-computer-architecture
- 🧪 منصة المختبرات الموحدة / Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- 🌐 منصة المطور مرتضى / Mortada Platform: https://murtaza-omr.github.io/

> نموذج تعليمي مبسّط موسوم صراحة — لا يمثّل معالجاً تجارياً ولا يقيس عتاداً حقيقياً. العيّنات والأنماط الاصطناعية موسومة وببذرة معلنة.
> A labeled simplified educational model — it represents no commercial CPU and measures no real hardware. Synthetic samples/patterns are labeled with a declared seed.

## الوصف | Description

مختبر جامعي تفاعلي كامل يعمل فعلياً في المتصفح بلا مكتبات خارجية (`index.html` واحد)، ثنائي اللغة عربي RTL / إنجليزي LTR:

- **لوحة تحكم حية** في الصدارة: 16 مؤشراً محسوباً من حالة المحاكاة الفعلية (PC، دورات، تعليمات، CPI، IPC، إصابات/إخفاقات الكاش ونسبتها، AMAT، دقة أفضل متنبئ تفرع، توقفات خط الأنابيب وCPI، زمن تنفيذ تقديري عند تردد يختاره المستخدم، SP، الأعلام، حالة المعالج) + رسم canvas حي + سجل أحداث حقيقي.
- **معالج تعليمي 16-bit**: 8 سجلات R0–R7، ذاكرة 256 كلمة، أعلام Z/N/C/V، مكدس (SP داخلي)، مجمّع Assembly حقيقي يعرض الثنائي/الست عشري، تنفيذ Fetch/Decode/Execute مرحلة مرحلة أو تشغيل بسرعة قابلة للضبط، حد خطوات أمان ضد الحلقات اللانهائية، أخطاء تجميع برقم السطر، وبرامج عيّنة موسومة قابلة للتحرير (فيبوناتشي، ضرب بالجمع المتكرر، فرز فقاعي، مكدس ودالة فرعية).
- **كاش أحادي المستوى** (ليس هرمية متعددة المستويات): خطوط/بلوك/ترابطية قابلة للضبط، LRU/FIFO/Random ببذرة ثابتة معلنة، حساب tag/index/offset، hit/miss، AMAT، عرض المجموعات، ومصادر وصولات: عناوين المستخدم، وصولات برنامج المعالج الحقيقية، أو أنماط مولّدة موسومة (تسلسلي/عشوائي ببذرة/حلقة).
- **خط أنابيب 5 مراحل** IF/ID/EX/MEM/WB: مخاطر RAW مع/بدون forwarding (LOAD/POP-use stall واحد يبقى)، فقاعات flush ثابتة 2 لكل تفرع له تالٍ وstalls هي الباقي (المثال الافتراضي: مع forwarding ‏16 دورة = stalls 1 + flushes 2، وبدونها 23 = 8 + 2)، مخطط زمني مراحل×دورات، ومقارنة الحالتين.
- **متنبئات تفرع حقيقية**: static taken/not-taken، ‏1-bit، ‏2-bit saturating، وgshare مبسّط موثق (16 مدخلاً، تاريخ 4-bit) — على سلسلة المستخدم/المولّدة (تفرع واحد متكرر عند PC ثابت لعدالة gshare، ابتداءً 1-bit not-taken وعدادات 2-bit/gshare على 1) أو تفرعات تنفيذ المعالج بـPC حقيقي.
- **بوابات منطقية وجبر بولي**: تعبيرات A–D بـAND/OR/NOT/XOR/NAND/NOR وأقواس، جدول حقيقة كامل، تحقق تكافؤ، Σm، بوابة SVG حية، وخريطة كارنوف لمتغيرين/ثلاثة.
- **محوّلات**: متمم ثنائي 8/16/32 بت، IEEE 754 أحادي الدقة (ترميز وفك)، وحاسبة قانون أمدال.
- **معادلات ومراجع وحدود نموذج** موثقة داخل المختبر، وتصدير CSV/JSON (تتبع تنفيذ، كاش، متنبئ، كل النتائج).
- **صابونة AI** داخل المشروع: كرة حمراء بعينين تتبعان المؤشر/اللمس، إجابات محلية من بياناتك الحية، وأسئلة عامة عبر خدمة صابونة — بلا أي حقل مفتاح API.

A complete interactive university lab that runs for real in the browser with no external libraries (a single `index.html`), fully bilingual Arabic RTL / English LTR: live 16-indicator dashboard, 16-bit educational CPU with a real assembler and Fetch/Decode/Execute stepping, configurable single-level cache, 5-stage pipeline with hazard detection, real branch predictors (static/1-bit/2-bit/gshare), logic gates with Boolean algebra and Karnaugh maps, two's-complement and IEEE 754 converters, Amdahl calculator, documented equations/references/model limits, CSV/JSON export, and the Sabouna AI assistant inside.

## طريقة الاستخدام | How to use

### بالعربية
1. افتح رابط المعاينة — لوحة التحكم الحية في الصدارة وتتحدث مع كل تجربة.
2. **المعالج**: اختر عيّنة موسومة أو اكتب Assembly، اضغط «تجميع» لعرض الثنائي/الست عشري، ثم «خطوة مرحلة» للمرور بـFetch ← Decode ← Execute، أو «تشغيل» مع ضبط السرعة وحد خطوات الأمان. راقب السجلات والأعلام والذاكرة والتتبع.
3. **الكاش**: اضبط الخطوط/البلوك/الترابطية/السياسة، ثم شغّله على عناوينك، أو على وصولات برنامج المعالج بعد تنفيذه، أو على نمط مولّد موسوم. اقرأ hit/miss وAMAT والمجموعات.
4. **خط الأنابيب**: اكتب تسلسل تعليمات (أو استورده من كود المعالج)، بدّل forwarding، وقارن الدورات والتوقفات والمخطط الزمني.
5. **التفرع**: أدخل سلسلة T/N أو استورد تفرعات تنفيذ المعالج أو ولّد سلسلة موسومة، وقارن دقة المتنبئات الخمسة.
6. **المنطق**: اكتب تعبيرين وتحقق من التكافؤ وجدول الحقيقة وخريطة كارنوف؛ بدّل مدخلات البوابة المرسومة.
7. **المحوّلات**: حوّل الأعداد، فكّك IEEE 754، وجرّب قانون أمدال. صدّر نتائجك CSV/JSON من أزرار التصدير.
8. بدّل اللغة من الزر أعلى الصفحة، واسأل صابونة AI (الكرة الحمراء) عن بياناتك الحية.

### In English
1. Open the live preview — the live dashboard is at the top and updates with every experiment.
2. **CPU**: pick a labeled sample or write Assembly, press **Assemble** to see binary/hex, then **Step phase** to walk Fetch → Decode → Execute, or **Run** with adjustable speed and safety step limit. Watch registers, flags, memory and the trace.
3. **Cache**: configure lines/block/associativity/policy, then run it on your addresses, on the CPU program's own accesses after executing it, or on a labeled generated pattern. Read hits/misses, AMAT and the sets.
4. **Pipeline**: write an instruction sequence (or import the CPU code), toggle forwarding, and compare cycles, stalls and the timing diagram.
5. **Branch**: enter a T/N sequence, import CPU execution branches, or generate a labeled sequence, and compare the five predictors' accuracy.
6. **Logic**: write two expressions and check equivalence, the truth table and the Karnaugh map; toggle the drawn gate's inputs.
7. **Converters**: convert numbers, break down IEEE 754, and try Amdahl's law. Export your results as CSV/JSON.
8. Switch language from the top button, and ask Sabouna AI (the red ball) about your live data.

## مجموعة التعليمات ISA | Instruction set

الترميز / Encoding: `[15:11]` opcode (5 bits) · `[10:8]` Rd · `[7:5]` Rs · `[4:2]` Rt or `[4:0]` imm5.
كلمتان: `JMP/JZ/JNZ/JC/JNC/CALL` (هدف بالكلمة الثانية)، `MOV #imm16` (علامة imm5=31، النطاق -32768..65535)، و`LOAD/STORE [addr]` بأكواد امتداد داخلية 24/25 + كلمة عنوان — لذلك `[R1-2]` إزاحة موقّعة -16..15 تعمل بلا تصادم ترميز.
Two-word forms: `JMP/JZ/JNZ/JC/JNC/CALL` (target in word 2), `MOV #imm16` (imm5=31 marker, range -32768..65535), and `LOAD/STORE [addr]` via internal extension opcodes 24/25 + address word — so `[R1-2]` is a signed -16..15 offset with no encoding collision.
أعلام / Flags: `MOV/LOAD/POP` تضبط Z/N فقط وتبقي C/V؛ `ADDI` جمع كامل Z/N/C/V؛ الإزاحة صفر تُبقي C؛ `JC/JNC` بعد `CMP/SUB`. SP يشير للخانة الفارغة التالية (يبدأ 255)، ونقص المكدس أو وصوله إلى البرنامج المحمّل خطأ تنفيذ يوقف البرنامج.
`MOV/LOAD/POP` set Z/N only and preserve C/V; `ADDI` is a full add; shift-by-zero preserves C; use `JC/JNC` after `CMP/SUB`. SP points to the next empty slot (starts 255); stack underflow, or the stack reaching the loaded program, is a runtime error that stops the program.
دورات مبسّطة موثقة / Documented simplified cycles: LOAD/STORE = 3, CALL/RET/PUSH/POP = 2, others = 1.

| Instruction | Syntax | Meaning |
|---|---|---|
| `NOP` | — | No operation |
| `LOAD` | `Rd, [addr] \| [Rs] \| [Rs+off] \| [Rs-off]` | Rd ← M[addr] (Z/N only) |
| `STORE` | `Rs, [addr] \| [Rb] \| [Rb+off] \| [Rb-off]` | M[addr] ← Rs (data), Rb = base |
| `MOV` | `Rd, Rs \| #imm16 \| label` | Rd ← Rs / immediate |
| `ADD` / `SUB` | `Rd, Rs, Rt` | Rd ← Rs ± Rt (flags Z/N/C/V) |
| `AND` / `OR` / `XOR` | `Rd, Rs, Rt` | Bitwise logic (C = V = 0) |
| `NOT` | `Rd, Rs` | Rd ← ~Rs |
| `SHL` / `SHR` | `Rd, Rs, #0..15` | Logical shift, C = last bit out |
| `CMP` | `Rs, Rt` | Flags from Rs − Rt, no writeback |
| `ADDI` | `Rd, #-16..15` | Rd ← Rd + signed immediate |
| `JMP` | `label/addr` | PC ← target |
| `JZ` / `JNZ` | `label/addr` | Jump if Z = 1 / Z = 0 |
| `JC` / `JNC` | `label/addr` (2 words) | Jump if C = 1 / C = 0, after CMP/SUB (unsigned ≥ / <) |
| `CALL` | `label/addr` | Push return PC, jump |
| `RET` | — | Pop PC from stack |
| `PUSH` / `POP` | `Rs` / `Rd` | Stack push/pop (internal SP) |
| `HALT` | — | Stop execution |
| `.word` | `v1, v2, …` | Data words in memory (with a label) |

تعليقات بـ`;` وعناوين `label:` — Comments with `;`, labels with `label:`.

## ملاحظات النموذج | Model notes

- المعالج ثلاثي المراحل Fetch/Decode/Execute للتنفيذ الفعلي، وخط الأنابيب خماسي المراحل IF/ID/EX/MEM/WB لجدولة تسلسل ثابت — نموذجان تعليميان لنفس ISA. افتراضات خط الأنابيب: كتابة سجلات بالنصف الأول وقراءة بالثاني، كلمتان تُجلبان مرة في IF، بيانات STORE تُحتاج في EX، CPI شامل الملء، وCPI التسريع النظري يضم flushes: `5N/(N+4+stalls+flushes)`. تعريف التفرع في خط الأنابيب يشمل CALL/RET، بينما المتنبئ شرطي+JMP فقط.
- وصولات كاش المعالج بيانات/مكدس فقط بدون جلب تعليمات. النمط التسلسلي خطوة 1 (spatial locality).
- النتائج الأولى عند الفتح أمثلة افتراضية قابلة للتحرير موسومة، وتعديل أي مدخلات يوسم النتيجة «قديمة — شغّل من جديد»، والمصدر يظهر في اللوحة والتصدير.
- The CPU is a 3-phase Fetch/Decode/Execute executor and the pipeline a 5-stage IF/ID/EX/MEM/WB static scheduler — two teaching models for one ISA. Pipeline assumptions: write-first-half register file, two-word fetch once in IF, STORE data in EX, CPI including fill, theoretical speedup including flushes. Pipeline branch includes CALL/RET; the predictor covers conditional + JMP only.
- CPU cache accesses are data/stack only. Initial results are labeled editable defaults; editing inputs marks results stale, and sources appear in the dashboard and exports.

## الاعتماد والتواصل | Credit & contact

**المطور مرتضى / Developer Mortada** — MURTAZA ENGINEERING & TECHNOLOGY LABS

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732)
- Phone: [+447576061496](tel:+447576061496)
