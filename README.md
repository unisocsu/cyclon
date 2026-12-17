# פרויקט Cyclon – מערכת הפעלה בקוד פתוח ל-UNISOC UMS9117

פרויקט מחקר ופיתוח שנועד להריץ מערכת הפעלה בקוד פתוח (**Apache NuttX**) על טלפון סלולרי מבוסס **UNISOC/Spreadtrum UMS9117** (מכשיר QLYX X30), במקום הקושחה הקניינית MOCOR/RTOS.

## מה יש בריפו

| נתיב | תיאור |
|---|---|
| `CYCLON_COMPREHENSIVE_REPORT.md` | המסמך המרכזי – מיפוי מלא של החומרה, שרשרת האתחול, זיכרון, ציוד היקפי, תוכנית הפורט והסיכונים |
| `PORTING_MAP.md`, `HARDWARE_SUMMARY*.md`, `ULTRA_PRECISE_HARDWARE_MAP.md` | מיפויי חומרה מפורטים (SoC, UART, LCDC, GIC, NAND, GPIO, PMIC ועוד) |
| `AGENT_HANDOVER.md` | סיכום מצב הפרויקט לסוכן/מפתח שימשיך אותו |
| `nuttx/`, `board-support/`, `baremetal-build/`, `mocor-adapter/`, `apps/` | שלד הפורט: דרייברים, board, בניית bare-metal, התאמת MOCOR |
| `QLYX_X30_V04_*.pac` | גרסאות קושחה מותאמות (PAC) שהורכבו לאורך הפיתוח |
| `mmi_res_*.bin`, `build_v*.py`, `find_*.py`, `extract_critical.py` | סקריפטים וקבצים לעבודה על משאבי ה-MMI וניתוח הקושחה |
| `.github/workflows/build_nuttx.yml` | Workflow לבניית NuttX ושילוב PAC |
| `tools/add_dhtb_header.py` | הוספת כותרת DHTB (512 בתים) לתמונת הקרנל |

## ממצאי חומרה עיקריים

| רכיב | ערך |
|---|---|
| SoC | UNISOC UMS9117 |
| CPU | ARMv7-A (Cortex-A) |
| RAM base | `0x80a06000` (12MB) |
| Code start | `0x80a06200` (אחרי כותרת DHTB בת 512 בתים) |
| UART0 | `0x70000000`, IRQ 0x12 |
| מחיצת Kernel ב-PAC | אינדקס 18 |

## הערות ואזהרות

- הריפו מכיל קובצי בינאריים גדולים (קושחות PAC, ארכיוני ניתוח) ולכן גודלו גדול.
- צריבת קושחה מותאמת למכשיר עלולה להלבין אותו (brick) – יש לגבות קודם ולפעול בזהירות.
- הפרויקט נמצא בשלב MVP/מחקר: ה-bare-metal הוכח כמקומפל ונוארז ל-PAC, והפורט המלא ל-NuttX בהשלמה.
