<div align="center">

# Persian Text-to-SQL for MySQL

**How Persian phrasing and foreign-key hints affect the answers returned by generated SQL**

<p dir="rtl">تبدیل پرسش‌های فارسی به کوئری MySQL با مدل زبانی و بررسی اثر روابط بین جدول‌ها</p>

**Arman Hooman** · Unpublished university manuscript · 2026

[Read the Persian manuscript (PDF)](./Persian-Text-to-SQL.pdf) · [Explore the MySQL hotel database](https://github.com/armanhooman/hotel-management-sql)

[Experiment](#experiment) · [Results](#results) · [MySQL examples](#mysql-examples) · [Limitations](#limitations) · [Materials](#materials)

</div>

---

This study asks whether **explicit foreign-key relationships** help ChatGPT produce MySQL queries that return the expected answers to Persian questions. It also compares **formal and conversational Persian** while holding the intent of each question constant.

| Base questions | Main experiment | Follow-up experiment | Reference matches |
| :---: | :---: | :---: | :---: |
| **10** Persian questions | **40** MySQL runs | **12** MySQL runs | **52 / 52** on this test set |

> [!NOTE]
> This six-page Persian-language manuscript is university research. It includes a literature review, the experiment design, worked SQL examples, figures, tables, and 16 references.

## Experiment

**Database.** The existing [Hotel Management & Reservation Database](https://github.com/armanhooman/hotel-management-sql) supplied the schema and sample data. The data used in the study included 4 hotels, 4 room types, 28 rooms, 40 reservations, and 54 payment records. Several questions required joins across hotels, rooms, reservations, and payments.

**Main experiment.** Each of the 10 base questions had two equivalent Persian phrasings. Each phrasing was submitted with and without explicit foreign-key relationships in the prompt. The table and column inventory stayed fixed for both conditions. The resulting design was **10 questions × 2 phrasings × 2 prompt conditions**.

**Follow-up experiment.** Three multi-table questions were repeated under all four conditions. Selected referencing column names were replaced with neutral aliases, including `ref_a`, `ref_b`, `ref_c`, and, where relevant, `ref_d`. Common table expressions exposed the aliases at execution time, while the underlying records and relationships stayed fixed.

**Scoring.** Each generated query was run in **MySQL Workbench** and compared against the reference result for that base question. Where the question specified no ordering, row order and output column aliases were ignored. The evaluation measured execution accuracy based on returned results.

## Results

| Persian phrasing | Explicit foreign-key relationships | Main experiment | Follow-up experiment |
| --- | --- | ---: | ---: |
| Formal | Omitted | 10 / 10 | 3 / 3 |
| Formal | Included | 10 / 10 | 3 / 3 |
| Conversational | Omitted | 10 / 10 | 3 / 3 |
| Conversational | Included | 10 / 10 | 3 / 3 |
| **Total matches** | | **40 / 40** | **12 / 12** |

All four conditions reached the same execution accuracy on the selected questions. In the main experiment, the two phrasings together yielded **20 / 20** matches with explicit relationships and **20 / 20** without them.

<div align="center">

<img src="./execution-accuracy.png" width="850" alt="Figure 3 from the manuscript. The main experiment recorded 100 percent execution accuracy with and without explicit relationships. Prior studies are shown on their own benchmarks and baselines.">

<sub>Figure 3 from the manuscript (page 3). The cited studies use separate benchmarks and baselines.</sub>

</div>

## MySQL examples

| Question | SQL logic evaluated |
| --- | --- |
| How many distinct guests had a successful payment at each hotel? | Follow the hotel-to-room-to-reservation-to-payment join path. Count each qualifying guest once per hotel. |
| Which room type had the most reservations at each hotel? | Aggregate reservations by hotel and room type. Include all room types tied for first place. |
| How does the successful-payment rate for a room type compare with the other room types at the same hotel? | Count each paid reservation once and compare rates within the hotel. In the worked example, a grouping-and-join query and a window-function query both returned the same 16 reference rows. |

The payment-rate example illustrates why the unit of counting matters. The manuscript reports 46 successful payment records attached to 34 distinct reservations. A query that counts payment rows instead of reservations changes the result.

## Limitations

- **Scale.** The 52 runs came from 10 base questions, one small hotel database, and one model. The scores describe these specific inputs and data.
- **Join cues.** After selected foreign-key column names were neutralized, table names and primary-key names still offered clues about how tables relate.
- **Coverage.** Matching the reference output on the evaluated data leaves cases such as multiple plausible join paths or hotels with no successful payments open for further testing.
- **Repeatability.** Independently repeated runs would help assess whether prompt changes systematically affect the SQL approach, even when two approaches return the same rows.

## Materials

| Resource | Details |
| --- | --- |
| [Persian-Text-to-SQL.pdf](./Persian-Text-to-SQL.pdf) | Full manuscript. See §4 for the protocol and results, and §5 for the conclusion. |
| [Hotel Management & Reservation Database](https://github.com/armanhooman/hotel-management-sql) | Original MySQL schema and sample data used as the basis for the study. |
| [Execution-accuracy figure](./execution-accuracy.png) | Figure 3 extracted from the manuscript. |

The full prompt set, generated SQL files, and execution logs are unavailable as separate verified artifacts. The paper contains the available worked examples and aggregate results.

### Tools

**ChatGPT** generated the SQL, and **MySQL Workbench** was used to execute it. **Python and Matplotlib** produced the results figure, and **Lucidchart AI** supported the workflow illustrations. **Elicit**, **NotebookLM**, and **Mendeley Cite** supported literature discovery, initial extraction, and citation management. The manuscript reports that findings were checked against the original sources.
