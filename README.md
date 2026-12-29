# LAB 60 — Data Center & Critical Facilities Engineering Lab
# مختبر هندسة مراكز البيانات والمنشآت الحرجة

**المطور مرتضى / Developer Mortada · Developer: MURTAZA**
MURTAZA ENGINEERING & TECHNOLOGY LABS

- Preview / المعاينة: https://murtaza-omr.github.io/lab-data-center-critical-facilities/
- Unified labs platform / المنصة الموحدة: https://murtaza-omr.github.io/murtaza-engineering-labs/
- Mortada Platform / منصة المطور مرتضى: https://murtaza-omr.github.io/
- Repository / المستودع: https://github.com/Murtaza-omr/lab-data-center-critical-facilities

## English

An interactive, bilingual (Arabic RTL / English) university lab that computes for real in your browser:

1. **PUE / DCiE** — facility power from IT + cooling + distribution/UPS losses + other; `PUE=facility/IT`, `DCiE=1/PUE`, annual MWh, cost and emissions with your factors. Defaults: 700 kW, PUE 1.400, DCiE 71.43%.
2. **Cooling & airflow** — heat load (IT + UPS loss heat) → tons (`kW/3.517`), CFM from `Q(Btu/h)=1.08·CFM·ΔT(°F)` with ΔT °C→°F, CRAH units `ceil(load/capacity)` + your spare (N+x), utilization with one unit failed.
3. **Rack density & capacity** — total IT kW, W/m², remaining capacity, exponential years-to-full `ln(cap/current)/ln(1+growth)`, labelled educational high-density note.
4. **UPS & battery** — kVA from kW/pf, efficiency losses as heat, usable energy `Ah·V·strings·DoD·eff/1000` kWh, runtime by the labelled simplified energy method (not a manufacturer discharge curve), Ah required for a target runtime.
5. **Generator & fuel** — required kVA with margin and labelled simplified temperature/altitude derating (your coefficients), tank runtime and fuel for target autonomy at your entered consumption.
6. **Availability & redundancy** — `A=MTBF/(MTBF+MTTR)`, exact series/parallel and k-of-n binomial availability, downtime minutes/year, SLA 99.9/99.95/99.99 comparison. Educational only — not a Tier certification.
7. **Water & sustainability** — `WUE=L/year ÷ IT kWh/year`, `CUE=kgCO₂ ÷ IT kWh`, renewable fraction, labelled simplified ERF definition, savings at a target PUE.
8. **Strict CSV** — `timestamp,it_kw,facility_kw` only; strict rejection (invalid/negative numbers, facility<it, duplicate/out-of-order timestamps, over-long cells, incomplete rows) with line numbers and no silent normalization; trapezoidal energy, energy-weighted PUE, peak and load factor. Labelled synthetic sample included.

A live 14-indicator dashboard with animated charts sits at the top, and Sabouna AI answers questions from your current data locally (general questions go to the Sabouna assistant endpoint; no API key is ever requested; final-design/Tier questions are refused locally with a referral to a qualified engineer). CSV/JSON export carries units and a labelled data source per row.

**Honest limits:** educational only — not a critical-facility design, not a Tier certification (TIA-942/Uptime are educational references only), and no substitute for a qualified engineer or for ISO/IEC 30134 and ASHRAE TC 9.9. Every simplified model is labelled in place; see `docs/MODEL_NOTES.md`.

### How to use
1. Open the preview link; the labelled synthetic sample loads with the dashboard.
2. Edit any input — all 14 indicators and the charts recompute immediately (no calculate button).
3. Work through sections 1–7, or paste/import your own strict CSV in section 8.
4. Export CSV/JSON (units + labelled source) from the dashboard; ask Sabouna AI about the current PUE, battery runtime or availability.

## العربية

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي) يحسب حقيقياً في متصفحك:

1. **PUE / DCiE** — قدرة المنشأة من IT + تبريد + خسائر توزيع/UPS + أخرى؛ `PUE=facility/IT` و`DCiE=1/PUE`، طاقة سنوية وكلفة وانبعاثات بعواملك. افتراضياً: 700 kW وPUE ‏1.400 وDCiE ‏71.43%.
2. **التبريد والهواء** — حمل حراري (IT + حرارة خسائر UPS) إلى طن (`kW/3.517`)، وCFM من `Q(Btu/h)=1.08·CFM·ΔT(°F)` مع تحويل ΔT، ووحدات CRAH ‏`ceil(load/capacity)` + احتياطي تختاره (N+x)، واستغلال عند فشل وحدة.
3. **كثافة الراكات والسعة** — حمل IT الكلي، W/m²، سعة متبقية، سنوات امتلاء أسية `ln(cap/current)/ln(1+growth)`، وتنبيه كثافة تعليمي موسوم.
4. **UPS والبطارية** — kVA من kW/pf، خسائر كفاءة كحرارة، طاقة قابلة للاستخدام `Ah·V·strings·DoD·eff/1000`، زمن تشغيل بطريقة الطاقة المبسطة الموسومة (ليس منحنى تفريغ مصنّع)، وAh مطلوب لزمن هدف.
5. **المولّد والوقود** — kVA مطلوب مع هامش وتخفيض حرارة/ارتفاع مبسّط موسوم بمعاملاتك، زمن خزان ووقود استقلالية باستهلاك تدخله.
6. **التوفر والتكرار** — `A=MTBF/(MTBF+MTTR)`، سلسلة/توازي وk-of-n بحدود ثنائية دقيقة، دقائق توقف/سنة، مقارنة SLA ‏99.9/99.95/99.99. تعليمي فقط — ليس اعتماد Tier.
7. **الماء والاستدامة** — `WUE=L/سنة ÷ IT kWh/سنة`، `CUE=kgCO₂ ÷ IT kWh`، كسر متجدد، ERF بتعريف مبسّط موسوم، توفير عند PUE هدف.
8. **CSV صارم** — `timestamp,it_kw,facility_kw` فقط؛ رفض صارم (أرقام غير صالحة/سالبة، facility<it، طوابع مكررة/غير مرتبة، خلايا طويلة، صفوف ناقصة) برقم السطر وبلا تطبيع صامت؛ طاقة شبه منحرف، PUE موزون بالطاقة، ذروة وعامل حمل. عيّنة اصطناعية موسومة مضمّنة.

لوحة تحكم حية بـ14 مؤشراً ورسوم متحركة في الصدارة، وصابونة AI تجيب عن أسئلة بياناتك الحالية محلياً (الأسئلة العامة تذهب لنقطة مساعد صابونة؛ لا يُطلب مفتاح API أبداً؛ أسئلة التصميم النهائي/Tier تُرفض محلياً بإحالة لمهندس مؤهل). تصدير CSV/JSON بالوحدات ومصدر موسوم لكل صف.

**حدود صريحة:** تعليمي فقط — ليس تصميم منشأة حرجة ولا اعتماد Tier ‏(TIA-942/Uptime مرجع تعليمي فقط) ولا بديلاً عن مهندس مؤهل أو ISO/IEC 30134 وASHRAE TC 9.9. كل نموذج مبسّط موسوم في مكانه؛ انظر `docs/MODEL_NOTES.md`.

### طريقة الاستخدام
1. افتح رابط المعاينة؛ تُحمَّل العيّنة الاصطناعية الموسومة مع اللوحة.
2. عدّل أي مدخل — تُعاد حسابات المؤشرات الـ14 والرسوم فوراً (بلا زر حساب).
3. اعمل في الأقسام 1–7، أو الصق/استورد CSV صارماً خاصاً بك في القسم 8.
4. صدّر CSV/JSON (بالوحدات والمصدر الموسوم) من اللوحة؛ واسأل صابونة AI عن PUE أو زمن البطارية أو التوفر.

## Equations & limits / المعادلات والحدود
Full equations, references and model limits are documented in the page itself and in `docs/MODEL_NOTES.md` and `docs/REFERENCES.md`.
المعادلات والمراجع وحدود النموذج الكاملة موثقة في الصفحة نفسها وفي `docs/MODEL_NOTES.md` و`docs/REFERENCES.md`.

## Contact / تواصل
📸 Instagram [@hd34](https://instagram.com/hd34) · 📞 [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada · Developer: MURTAZA
