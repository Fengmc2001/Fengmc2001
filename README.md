# 呉 子吟　Ziyin Wu

[個人サイト](https://fengmc2001.github.io/ja/) · [Portfolio in English](https://fengmc2001.github.io/) · [経歴・資格](https://fengmc2001.github.io/ja/cv/) · [CV](https://fengmc2001.github.io/cv/)

東京理科大学 工学部情報工学科で、視覚言語モデルの忘却について研究しています。同じ人物について、質問を別の言語に訳したり、別の日に撮った写真に替えたりすると、モデルの答えはどう変わるのかを調べています。

I study information engineering at Tokyo University of Science. For my undergraduate research, I’m looking at how far unlearning in a vision-language model carries over when I change the language of a question or the photo of the person it’s about.

## 積んだまま運べるか　/　Can the arm move both blocks together?

<a href="https://fengmc2001.github.io/ja/physical-ai/"><img src="https://raw.githubusercontent.com/Fengmc2001/vla-trial-physical-ai-2026/main/docs/recorded-run.gif" width="430" alt="Genesis simulation at about 12× speed. The arm stacks the yellow block on the blue one and carries both across the table."></a>

[動作と位置データ](https://fengmc2001.github.io/ja/physical-ai/) · [Replay in English](https://fengmc2001.github.io/physical-ai/) · [Python](https://github.com/Fengmc2001/vla-trial-physical-ai-2026)

Qwen3-VL が決めた手順を Genesis で実行しました。最後の画面だけでは、途中で積み木がずれたかどうかは分かりません。そこで、固定配置での1試行について、搬送中の389時点で2個の中心の水平距離を測りました。最大は 0.266 mm でした。

Qwen3-VL planned the moves. A simulated arm carried them out in Genesis. I checked the horizontal separation between the block centers at 389 points during transport. The largest gap in this one run was 0.266 mm.

## ほかの取り組み　/　Selected work

| 日本語 | English | Code |
| --- | --- | --- |
| [卒業研究の評価方法を合成データで試す](https://fengmc2001.github.io/multilingual-vlm-unlearning-thesis-public/) | [Compare paired answers on synthetic data](https://fengmc2001.github.io/multilingual-vlm-unlearning-thesis-public/?lang=en) | [Python](https://github.com/Fengmc2001/multilingual-vlm-unlearning-thesis-public) |
| [5年無再発生存率をどの集団で比べるか](https://fengmc2001.github.io/rotterdam-chemo-rfs/) | [Compare two populations in the Rotterdam cohort](https://fengmc2001.github.io/rotterdam-chemo-rfs/?lang=en) | [R](https://github.com/Fengmc2001/rotterdam-chemo-rfs) |
| [面接で研究を1分で説明する](https://fengmc2001.github.io/Interview-Practice-Graduate-public/) | [Practice an interview with follow-up questions](https://fengmc2001.github.io/Interview-Practice-Graduate-public/?lang=en) | [JavaScript](https://github.com/Fengmc2001/Interview-Practice-Graduate-public) |
| [月に何度申請しても控除を1回にする仕組み](https://github.com/Fengmc2001/tabito-payroll-system) | [Apply a monthly deduction across multiple claims](https://github.com/Fengmc2001/tabito-payroll-system/blob/main/README.en.md) | [TypeScript](https://github.com/Fengmc2001/tabito-payroll-system/blob/main/app/lib/payroll.ts) |

## 修了・資格　/　Coursework and certification

- **2026.11**　東京大学 松尾・岩澤研究室 公開講座「[Physical AI 応用編1](https://weblab.t.u-tokyo.ac.jp/lecture/course-list/physical-ai/advanced1/)」修了<br>
  Completed the Matsuo–Iwasawa Lab’s open course at the University of Tokyo. The block-stacking task was my final project.
- **2026.10**　AWS Certified Solutions Architect – Associate
