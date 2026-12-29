# 呉 子吟　Ziyin Wu

[個人サイト](https://fengmc2001.github.io/ja/) · [Portfolio in English](https://fengmc2001.github.io/) · [経歴・資格](https://fengmc2001.github.io/ja/cv/) · [CV](https://fengmc2001.github.io/cv/)

東京理科大学 工学部情報工学科で、視覚言語モデルの忘却を研究しています。ある人物についてモデルが答えられなくなったとき、質問の言語を変えたり、同じ人の別の写真を見せたりすると、また答えられるようになるのかを調べています。

I study information engineering at Tokyo University of Science. My undergraduate research looks at unlearning in vision-language models. When a model stops answering a question about a person, does the answer come back if I switch languages or show a different photo?

## 積んだまま運べるか　/　Can the arm move both blocks together?

<a href="https://fengmc2001.github.io/ja/physical-ai/"><img src="https://raw.githubusercontent.com/Fengmc2001/vla-trial-physical-ai-2026/main/docs/recorded-run.gif" width="430" alt="Genesis simulation at about 12× speed. The arm stacks the yellow block on the blue one and carries both across the table."></a>

[動作と位置データ](https://fengmc2001.github.io/ja/physical-ai/) · [Replay in English](https://fengmc2001.github.io/physical-ai/) · [Python](https://github.com/Fengmc2001/vla-trial-physical-ai-2026)

Qwen3-VL が立てた手順に沿って、Genesis 上のロボットアームでブロックを積み、2個まとめて運びました。最後の画像だけでは、途中でずれたかどうかは分かりません。そこで、固定配置での1試行を調べました。搬送中に記録した389点で、2個の中心の水平方向のずれは最大 0.266 mm でした。

Qwen3-VL planned the moves and a simulated arm carried them out in Genesis. The last frame can hide a slip, so I measured the horizontal offset between the block centers at 389 points during transport. It peaked at 0.266 mm in this one run.

## ほかの取り組み　/　Selected work

| 日本語 | English | Code |
| --- | --- | --- |
| [卒業研究の評価方法を合成データで試す](https://fengmc2001.github.io/multilingual-vlm-unlearning-thesis-public/) | [Compare paired answers on synthetic data](https://fengmc2001.github.io/multilingual-vlm-unlearning-thesis-public/?lang=en) | [Python](https://github.com/Fengmc2001/multilingual-vlm-unlearning-thesis-public) |
| [5年無再発生存率をどの集団で比べるか](https://fengmc2001.github.io/rotterdam-chemo-rfs/) | [Compare two populations in the Rotterdam cohort](https://fengmc2001.github.io/rotterdam-chemo-rfs/?lang=en) | [R](https://github.com/Fengmc2001/rotterdam-chemo-rfs) |
| [面接で研究を1分で説明する](https://fengmc2001.github.io/Interview-Practice-Graduate-public/) | [Practice an interview with follow-up questions](https://fengmc2001.github.io/Interview-Practice-Graduate-public/?lang=en) | [JavaScript](https://github.com/Fengmc2001/Interview-Practice-Graduate-public) |
| [空欄と0点を区別すると平均はどう変わるか](https://fengmc2001.github.io/sql_university_research-public/) | [Compare missing scores with recorded zeros](https://fengmc2001.github.io/sql_university_research-public/?lang=en) | [SQL](https://github.com/Fengmc2001/sql_university_research-public/blob/main/query.sql) |
| [複数の申請をまとめて月に一度だけ控除する](https://github.com/Fengmc2001/tabito-payroll-system) | [Apply a monthly deduction across multiple claims](https://github.com/Fengmc2001/tabito-payroll-system/blob/main/README.en.md) | [TypeScript](https://github.com/Fengmc2001/tabito-payroll-system/blob/main/app/lib/payroll.ts) |

## 修了・資格　/　Coursework and certification

- **2026.11**　東京大学 松尾・岩澤研究室 公開講座「[Physical AI 応用編1](https://weblab.t.u-tokyo.ac.jp/lecture/course-list/physical-ai/advanced1/)」修了<br>
  I completed Physical AI 応用編1, an open course offered by the Matsuo-Iwasawa Lab at the University of Tokyo. The block-stacking task was my final project.
- **2026.10**　AWS Certified Solutions Architect – Associate
