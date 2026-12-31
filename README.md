# LAB 71 — Solid Waste, Recycling & Circular Economy Engineering Lab
# مختبر هندسة النفايات الصلبة وإعادة التدوير والاقتصاد الدائري

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA ·
MURTAZA ENGINEERING & TECHNOLOGY LABS

- Preview / المعاينة: https://murtaza-omr.github.io/lab-solid-waste-circular-economy/
- Repository / المستودع: https://github.com/Murtaza-omr/lab-solid-waste-circular-economy
- Unified platform / المنصة الموحدة: https://murtaza-omr.github.io/murtaza-engineering-labs/
- Developer platform / منصة المطور مرتضى: https://murtaza-omr.github.io/

> **Educational only / تعليمي فقط:** not landfill design or permitting, not
> certified LCA, not construction. Simplified/empirical models are explicitly
> labelled in both languages; the built-in CSV sample is SYNTHETIC.
> ليس تصميم مطمر ولا ترخيصاً ولا LCA معتمداً ولا إنشاء. النماذج المبسّطة
> موسومة صراحة باللغتين، وعيّنة CSV المدمجة اصطناعية SYNTHETIC.

## What it does / ماذا يفعل

Ten interactive modules with live calculations from your inputs and a
prominent 14-KPI dashboard: (1) generation & composition (composition must
sum to exactly 100% — never silently normalised), (2) collection & transfer
cost/t, (3) MRF mass balance (capture = recovered target ÷ target input, Other excluded both sides, ≤100%) and revenue in generic currency at your prices, (4) composting with
algebraic C/N mix solving and labelled simplified aeration, (5) anaerobic
digestion from your BMP, (6) landfill capacity/life with labelled simplified
Darcy liner leakage and water-balance leachate, (7) LandGEM-style cohort
first-order landfill gas, (8) waste-to-energy from composition LHV,
(9) LCA-lite/circularity/EPR from user factors (NOT certified LCA),
(10) strict CSV diversion analysis (per-record means; dates need not be consecutive). Bilingual Arabic RTL / English LTR,
Sabouna AI assistant (local live-data answers + general questions), CSV/JSON
export, event log.

عشرة أقسام تفاعلية بحسابات حية من مدخلاتك ولوحة 14 مؤشراً بارزة: (1) توليد
وتركيب (المجموع 100٪ بالضبط — بلا تطبيع صامت)، (2) جمع ونقل وكلفة/طن،
(3) موازنة كتلة MRF وإيراد بأسعارك، (4) تسميد بحل C/N جبري وتهوية مبسّطة
موسومة، (5) هضم لاهوائي بـBMP تدخله، (6) سعة مطمر وعمره مع دارسي وراشح
مبسّطين موسومين، (7) غاز مطمر باضمحلال درجة أولى بدفعات بأسلوب LandGEM،
(8) تحويل نفايات لطاقة بـLHV تركيبي، (9) LCA-lite ودائرية وEPR بعوامل
مستخدم (ليس LCA معتمداً)، (10) تحليل CSV تحويل صارم. ثنائي اللغة عربي
RTL/إنجليزي LTR، مساعد صابونة AI (إجابات محلية من البيانات الحية + أسئلة
عامة)، تصدير CSV/JSON، سجل أحداث.

## How to use / طريقة الاستخدام

### English
1. Open the preview link above (works on phone and desktop, no install).
2. Read the 14 live KPIs at the top — they are computed from the defaults.
3. Edit any input in Modules 1–9; KPIs, module results and charts update
   immediately. Keep the six composition percentages in Module 1 summing to
   exactly 100%, otherwise an explicit error shows and KPIs display —.
4. In Module 10, paste or upload CSV with the exact header
   `date,tonnes,diverted_tonnes` (ascending unique dates — need not be
   consecutive, so means are t/record — diverted ≤ tonnes ≤ 1,000,000,000,
   at least 7 rows), or restore the labelled SYNTHETIC sample.
5. Export results as CSV or JSON from the dashboard; check the event log.
6. Ask Sabouna AI (red ball, bottom corner) about live KPIs or any module;
   general questions go to the Sabouna service, lab questions are answered
   locally from live data. No API key is ever requested.
7. Toggle العربية/English at the top — the whole interface, dashboard and
   assistant switch direction and language.

### العربية
1. افتح رابط المعاينة أعلاه (يعمل على الهاتف والحاسوب، بلا تثبيت).
2. اقرأ المؤشرات الـ14 الحية في الأعلى — محسوبة من القيم الافتراضية.
3. عدّل أي مدخل في الأقسام 1–9؛ تتحدث المؤشرات والنتائج والرسوم فوراً.
   حافظ على مجموع نسب التركيب الست في قسم 1 = 100٪ بالضبط، وإلا ظهر خطأ
   صريح والمؤشرات —.
4. في قسم 10 الصق أو ارفع CSV بالترويسة الدقيقة
   `date,tonnes,diverted_tonnes` (تواريخ متصاعدة فريدة، محوَّل ≤ كلي،
   7 صفوف على الأقل)، أو استعد العيّنة الاصطناعية الموسومة SYNTHETIC.
5. صدّر النتائج CSV أو JSON من اللوحة؛ راجع سجل الأحداث.
6. اسأل صابونة AI (الكرة الحمراء بالزاوية) عن المؤشرات أو أي قسم؛ الأسئلة
   العامة تذهب لخدمة صابونة وأسئلة المختبر تُجاب محلياً من البيانات الحية.
   لا يُطلب أي مفتاح API أبداً.
7. بدّل العربية/English من الأعلى — تنقلب الواجهة واللوحة والمساعد لغةً واتجاهاً.

## Equations & limits / المعادلات والحدود

See `docs/MODEL_NOTES.md`. Headlines: `M=P·g/1000`; MRF capture `recovered_target/target_in` (Other excluded both sides); compost ratio
`r=(T·nA−cA)/(cB−T·nB)`; `CH₄=VS·BMP` (user BMP); landfill life from a
geometric residual series; `Q_CH4=Σ k·L₀·M·e^(−k·age)` (user k, L₀, GWP);
circularity index is defined only inside this lab
(`0.4·diversion+0.3·capture+0.2·recycledContent+0.1·reuse`).
Composition, prices, BMP, LHV, CO₂e factors and GWP are user inputs, not
measurements. Compost aeration, digestate mass, Darcy liner leakage and
water-balance leachate are labelled simplified models. Module 9 is NOT
certified LCA. Always verify with a licensed engineer and measured data.

## Contact / التواصل

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## License

MIT — see `LICENSE`. المطور مرتضى / Developer Mortada.
