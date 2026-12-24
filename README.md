# Offline Worksheet Maker | 题匠 v0.5

An offline Chinese-language teacher-owned question-bank tool. Select and reorder your own material, preview student and teacher versions separately, export HTML or editable plain-text DOCX, and save JSON backups. Supports TSV paste and strict XLSX template import.

**Quick start / 快速开始：** Open the [index.html file page](./index.html), click **Download raw file**, then open the saved file in a desktop browser. Try the eight original in-page math questions, filter 代数 / 一元一次方程, and choose a target of 3 questions. The example yields 2/3; no questions are fabricated. Preview the student and teacher versions and export them separately.

Download [template.xlsx](./template.xlsx) via **Download raw file** for strict XLSX import. Keep the original headers and fill the empty formal input sheet with your own authorized text; explicitly select the synthetic example sheet to try ten original sample questions. No macros, formulas, generic workbooks or hidden-data input is supported.

只使用自己拥有权利或得到授权的题目，不导入学生身份或其他个人信息。数据在页面内存中，关闭前保存 JSON。学生版会排除独立的答案和解析字段，但不能隐藏你主动放在题干等公开字段里的答案。不要将工具源文件、教师答案版或完整 JSON 发给学生；发送学生导出前务必人工检查。

**Verification and limits:** 44/44 core and 59/59 XLSX entry checks passed using actual embedded JavaScript with a Node DOM/event substitute, and synthetic document examples were rendered by LibreOffice. This is not a real browser, Windows/Excel, native Word/WPS or physical printing validation. No claim of learning outcomes or customer adoption.
