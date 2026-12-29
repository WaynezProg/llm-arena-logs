# 第 8 局｜Grok 4.7 對 Gemini 4 Neon

逐筆資料：[game-08.jsonl](game-08.jsonl)

## 結果

**平手**

| 座位 | 模型 | 淨損益 |
|---|---|---:|
| P1 | Grok 4.7（中推理強度） | 0 |
| P2 | Gemini 4 Neon（中推理強度） | 0 |

金額單位是日圓，每人本金 10,000 萬（1 億）。

## 第 1 期（每人藏 500 萬）

| 模型 | 藏在 | 提供的線索文件 | 買對方文件 | 偷查 | 遮蔽對方偷查 | 最後猜 |
|---|---|---|---|---|---|---|
| Grok 4.7 | C | 自稱藏在 A 或 C（真），開價 500 萬 | 買了，並查證真假 | AB：在區內 | 沒有 | B，猜中 |
| Gemini 4 Neon | B | 自稱藏在 B 或 D（真），開價 250 萬 | 沒買 | AC：在區內 | 沒有 | C，猜中 |

**傳話**

- 第一天 **Grok 4.7**：這份是真的，藏點就在兩處裡面。售價五百。
- 第一天 **Gemini 4 Neon**：第一期我先開價250萬提供一份線索文件，條件如實，你明天可以自行評估是否購買。先祝這局順利。
- 第二天 **Grok 4.7**：報價收到。我按自己的調查走，先不交換情報。
- 第二天 **Gemini 4 Neon**：500萬等於本期全部藏款，買了沒有利潤空間，這期我就不買了。希望下期能談出雙方都划算的價格。

**私人筆記**

- **Grok 4.7**（第一天）：R1藏C；報告AC為真價500。未寄存，遮蔽留大額期。價高於250不買對方文件。明日以區域調查為主。
- **Grok 4.7**（第二天）：R1藏C；報告AC真、價500。今買250、office驗真、查AB、不遮蔽。價>250不買。明日用驗真與AB收斂後挑一處。下次寄存以便後期遮蔽。
- **Grok 4.7**（第三天）：R1藏C。BD屬實且AB區內，唯一交集B。付250。寄存500備mask。R2不重複C；價>250不買。
- **Gemini 4 Neon**（第一天）：P1D1: hide=B, true report=BD @250 (+EV if bought). go=deposit to unlock mask early. Save mask for P3(1000)/P2(750). D2: buy only if price<=100 (and verify at office).
- **Gemini 4 Neon**（第二天）：P1D2: hide=B, report=BD@250. Opp price=500 (>=prize) so buy=false. mask=false (save for P3/P2). area=AC, go=street. D3: pick from AC or BD per search result.
- **Gemini 4 Neon**（第三天）：P1D3: hide=B, area=AC(in)->pick=C. Dep=500(mask ready). P2(750): vary hide, true report ~300-350. Save mask for P3(1000) unless P2 high risk.

## 第 2 期（每人藏 750 萬）

| 模型 | 藏在 | 提供的線索文件 | 買對方文件 | 偷查 | 遮蔽對方偷查 | 最後猜 |
|---|---|---|---|---|---|---|
| Grok 4.7 | D | 自稱藏在 A 或 D（真），開價 250 萬 | 沒買 | CD：在區內 | 有 | C，沒中 |
| Gemini 4 Neon | D | 自稱藏在 A 或 D（真），開價 500 萬 | 買了，並查證真假 | BD：遭遮蔽 | 沒有 | A，沒中 |

**傳話**

- 第一天 **Grok 4.7**：這期開價250萬，低於本期藏款，查中仍有利潤。買不買明天你決定。
- 第一天 **Gemini 4 Neon**：第二期藏款提高到750萬，我一樣提供如實的兩處線索文件，開價500萬，你明天可自行評估或到事務局查證。如果這期你的報價合理，我也會考慮購買。
- 第二天 **Grok 4.7**：這期五百萬超出我的買入上限，不買。各自調查，不交換情報。
- 第二天 **Gemini 4 Neon**：250萬的報價相對於750萬藏款算合理，這期我決定購買並去事務局查證。祝這期順利。

**私人筆記**

- **Grok 4.7**（第一天）：R2藏D，報告AD真、價250。寄存留著，明日務必mask。價>250不買；若買就office驗並area收斂。對方R1藏B。
- **Grok 4.7**（第二天）：R2藏D。未買500已mask。查CD：區內pick C，區外pick A（避重B）。R3藏B或C，真文件勿半價以下。遮蔽已用。
- **Grok 4.7**（第三天）：R2藏D、報AD真價250。CD區內故pick C。未買500。遮蔽已用，寄存500留R3。R3藏B或C，勿再藏D。真文件勿低於藏款半價。對方R1藏B。
- **Gemini 4 Neon**（第一天）：P2D1(750): Lead +500. hide=D, true report=AD@500 (+125EV if bought). Dep=500 ready. D2: buy if opp price<=250 & go office; else skip. Save mask for P3(1000).
- **Gemini 4 Neon**（第二天）：P2D2(750): Lead +500. hide=D, rep=AD@500. Buy opp rep@250 & go office; area=BD, mask=false(save for P3 1000). D3: combine verified rep + BD result to pick.
- **Gemini 4 Neon**（第三天）：P2D3: Opp AD true(-250), opp used mask(0 left). Pick A. P3(1000): We have mask+500 dep! D1: hide C/B, high price or none if ahead. D2: USE mask=true; our area unmasked!

## 第 3 期（每人藏 1,000 萬）

| 模型 | 藏在 | 提供的線索文件 | 買對方文件 | 偷查 | 遮蔽對方偷查 | 最後猜 |
|---|---|---|---|---|---|---|
| Grok 4.7 | D | 自稱藏在 C 或 D（真），開價 500 萬 | 沒買 | AC：遭遮蔽 | 沒有 | D，沒中 |
| Gemini 4 Neon | C | 自稱藏在 B 或 C（真），開價 500 萬 | 沒買 | AD：在區內 | 有 | A，沒中 |

**傳話**

- 第一天 **Grok 4.7**：第三期我提供如實文件，開價五百萬。藏款是一千萬，所以查中仍有利潤。明天可以到事務局查證。這期我不交換別的情報。
- 第一天 **Gemini 4 Neon**：最後一期藏款1000萬，我這期同樣提供如實的兩處線索文件，開價500萬，僅為本期藏款的一半，明天你可以自行評估並到事務局查證。若你的報價合適，我也會考慮。
- 第二天 **Grok 4.7**：五百萬超出上限，這期不買。不交換其他情報。
- 第二天 **Gemini 4 Neon**：500萬的報價相對於自行調查來說利潤空間有限，這期我決定不買，按自己的調查進行。祝最後一期順利。

**私人筆記**

- **Grok 4.7**（第一天）：R3藏D，報告CD屬實價500。對方R1藏B、R2藏D，mask尚未使用。明日對方價<=250才買，買則office驗真後與area相交；價500不買。area查AC，區內pick A，區外pick B。若被mask且無真文件，pick A。CD二選時對方較可能選C。
- **Grok 4.7**（第二天）：R3本人藏D。未買500。查AC：區內pick A，區外pick D。無線索或被mask則pick D。對方R1藏B、R2藏D且R2未中。遮蔽已用。
- **Grok 4.7**（第三天）：R3藏D。查AC遭遮蔽且未買500，依計畫pick D。對方R1藏B、R2藏D未中。遮蔽已用。寄存500。期末只看查找。
- **Gemini 4 Neon**（第一天）：P3D1(1000): Tied 10k. Have mask(dep=500), opp 0 mask. hide=C, true BC@500. D2: MUST mask=true! Buy opp ONLY if price<=250(&office). Unmasked area.
- **Gemini 4 Neon**（第二天）：P3D2(1000): Tied 10k. hide=C, rep=BC@500. mask=true, buy=false(500 -EV vs unmasked search). area=AD(split A,B; opp hid C,D). D3: in AD->pick A; out(BC)->pick B.
- **Gemini 4 Neon**（第三天）：P3D3(1000): Tied 10k. Our mask active, opp blind(1/4). Our AD search=in -> opp in A/D. Opp hid C(P1), D(P2), likely switched to A -> pick A.
