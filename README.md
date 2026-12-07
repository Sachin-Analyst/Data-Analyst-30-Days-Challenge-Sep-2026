# Data-Analyst-30-Days-Challenge-Sep-2026

Welcome to my Codebasics "Your First 30 Days as a Data Analyst" Challenge project. This repository documents a 30-day business-reasoning series, working as a Data Analyst at AtliQ Café and resolving day-to-day requests from my manager, Ritu. Each day takes one business question, works through the ambiguity hiding inside it, and documents the resolution along with the lesson it surfaced.

---

## Table of Contents

- [Introduction](#introduction)
- [Project Description](#project-description)
- [Folder Structure](#folder-structure)
- [Key Features](#key-features)
- [30 Days, 30 Directions](#-30-days-30-directions)
- [Usage](#usage)
- [License](#license)

## Introduction

---

- *Project Title:* Your First 30 Days as a Data Analyst -- 30 Day Challenge
- *Created By:* [Sachin-Analyst](https://github.com/Sachin-Analyst)
- *Tools Used:* Canva, Excel, Power BI
- *Focus Areas:* Stakeholder Management, Business Thinking

---

## Project Description

This repository contains the daily body of work from the Codebasics "Your First 30 Days as a Data Analyst" challenge.

Each day starts with one request landing on my desk at AtliQ Café, usually from my manager Ritu or a colleague from another team. The request looks simple on the surface, but resolving it cleanly means spotting the ambiguous word or number hiding inside it first. Each day's PDF documents the request, the ambiguity, the verdict, and the lesson it left behind.

---

## Folder Structure

| Folder | Contents |
| --- | --- |
| [Day 1 - 10](https://github.com/Sachin-Analyst/Data-Analyst-30-Days-Challenge-Sep-2026/tree/main/Day%201%20-%2010) | Challenge documents for Day 1 through Day 10 |
| [Day 11 - 20](https://github.com/Sachin-Analyst/Data-Analyst-30-Days-Challenge-Sep-2026/tree/main/Day%2011%20-%2020) | Challenge documents for Day 11 through Day 20 |
| [Day 21 - 30](https://github.com/Sachin-Analyst/Data-Analyst-30-Days-Challenge-Sep-2026/tree/main/Day%2021%20-%2030) | Challenge documents for Day 21 through Day 30 |
| [Color palettes](https://github.com/Sachin-Analyst/Data-Analyst-30-Days-Challenge-Sep-2026/blob/main/Color-palettes.md) | Hex codes and font used across the challenge design |
| [Challenges index](https://github.com/Sachin-Analyst/Data-Analyst-30-Days-Challenge-Sep-2026/blob/main/Challenges%20-%20index.md) | Day-by-day index: business topic, short description, and a direct link to each day's PDF |
| [Recap video](https://github.com/Sachin-Analyst/Data-Analyst-30-Days-Challenge-Sep-2026/tree/main/Recap-video) | A short recap video summarizing the 30-day challenge |
| [Recognition](https://github.com/Sachin-Analyst/Data-Analyst-30-Days-Challenge-Sep-2026/tree/main/Recognition) | Codebasics bootcamp featured poster and final leaderboard screenshot (30 of 30 days) |

---

## Key Features

- *Ambiguity Resolution* - spotting the word or number in a request that has more than one valid reading
- *Stakeholder-Ready Verdicts* - a short, clear decision written for the person who actually asked, not a technical audience
- *Business-First Reasoning* - business question first, tool second, throughout all 30 days
- *Daily Documentation* - one request, one resolution, one lesson, documented each day

---

## 🧭 30 Days, 30 Directions

Every day, a stakeholder asked a question. Every day ended with a direction, not just a number.

| What I learned | Days | The direction |
|---|---|---|
| **1. Ask before you query** | 1, 2, 3, 5, 6, 7 | Clarify what the question really means before opening any tool. |
| **2. Pick the right number** | 8, 9, 10, 11, 12, 13, 20 | Median over mean, per-day over total, contribution over revenue. |
| **3. Check before you send** | 4, 14, 15, 16, 17, 18, 19, 21 | Filters, duplicates, joins and blanks: test every number first. |
| **4. Show less, say more** | 22, 23, 25 | Keep a visual only if someone can act on it. |
| **5. Deliver like a colleague** | 24, 26, 27, 28, 29, 30 | Bad news privately, conflicts to the manager, close the loop. |

<details>
<summary><b>See all 30 days</b></summary>

| Day | The request | My direction |
|---|---|---|
| 01 | "Send me sales" | Ask whether "sales" means revenue or order volume before opening any tool. |
| 02 | "Which region is our top performer?" | Revenue, quantity and growth each name a different winner. Agree on the metric first. |
| 03 | Marketing and Finance disagree on "active customers" | There are three valid definitions. Pick one and write it down. |
| 04 | "What's our repeat customer rate?" | Only 34% of orders have a loyalty ID. Flag the gap instead of guessing. |
| 05 | "Are our discounts working?" | Split it into volume, footfall, basket size and profit: separate reports, separate tables. |
| 06 | Sales dropped 5.6% month over month | Check the calendar for what changed before writing any query. |
| 07 | "Compare the stores" | The word "invest" means they want one recommendation, not a scoreboard. |
| 08 | "What's our average bill?" | Send the median (₹205), not the mean (₹285). Bulk orders pull the mean up. |
| 09 | A store ranks last on total revenue | It traded fewer days. Rank on daily average, not total. |
| 10 | "How many visitors actually buy?" | Door-sensor counts aren't customers. Define the right numerator and denominator. |
| 11 | MoM shows −5.6%, YoY shows +22.7% | Both are honest. New store openings explain most of the yearly growth. |
| 12 | Open a second outlet like Koramangala? | Highest revenue isn't the best store. Check contribution after costs first. |
| 13 | One number for the investor meeting | Store contribution margin, not revenue. It answers what investors are deciding. |
| 14 | The same metric mistake, three times | Use a written definition template: name, formula, inclusion/exclusion, source, owner. |
| 15 | Finance and I are ₹12 lakh apart | Refunded orders were still counted. Check every filter. |
| 16 | One day's revenue is 3× too high | A repeated data load created duplicate rows. Remove duplicates, then SUM. |
| 17 | A store disappears from the city report | INNER JOIN dropped unmatched rows. Use LEFT JOIN. |
| 18 | One join triples the revenue | Sum at line-item level, not order level, when splitting by category. |
| 19 | The discount column has zeros and blanks | Decide what a blank means before averaging. |
| 20 | 58% growth at one store | The prior month was shorter. Compare per trading day. |
| 21 | Numbers leaving my desk | One pre-send checklist: filters, duplicates, blanks, joins, totals. |
| 22 | Nine categories in a pie chart | Use a sorted bar chart instead. A pie only works with a few slices. |
| 23 | The board gives me 30 seconds | One slide: the flagged problem plus a comparison, not 14 charts. |
| 24 | A "winning" campaign actually went flat | Tell the owner privately, with proof, not in the group thread. |
| 25 | "Can you make the dashboard smaller?" | Keep a visual only if it answers their question AND they can act on it. |
| 26 | My number is challenged in a meeting | Agree with the true part first; share numbers privately before future meetings. |
| 27 | Four requests, five days | Take the conflict to my manager to prioritise. Don't decide alone. |
| 28 | Did my earlier recommendation work? | Close the loop: measure cost and revenue together, weeks later. |
| 29 | My CV lists the same tools as everyone | Write the decision, not the software: STAR method with real numbers. |
| 30 | "Where should 5 new outlets go?" | Define "worth", learn from the best stores, price it as a range. Internal data alone can't pick sites. |

</details>

Full breakdown of each day: [Challenges Index](./Challenges%20-%20index.md)

---

## Usage

### What You Can Explore

- The exact request raised each day, and who asked it
- The ambiguous word or number behind the request
- The verdict and the one-line lesson it produced
- All 30 days browsable through the [Challenges Index](https://github.com/Sachin-Analyst/Data-Analyst-30-Days-Challenge-Sep-2026/blob/main/Challenges%20-%20index.md)

---



## Recognition

- Featured among the participants of the Codebasics "Your First 30 Days as a Data Analyst" DA Bootcamp (challenge ran Sep 22 - Oct 21, 2026)
- Completed 30 of 30 days (100% attendance) with a 30-day streak, as shown on the final bootcamp leaderboard updated Oct 21, 2026

<table>
  <tr>
    <td align="center"><img src="Recognition/codebasics-da-bootcamp-featured-poster.png" alt="Codebasics bootcamp featured poster" width="380"></td>
    <td align="center"><img src="Recognition/codebasics-bootcamp-leaderboard-30-of-30.png" alt="Codebasics bootcamp leaderboard, 30 of 30 days" width="380"></td>
  </tr>
  <tr>
    <td align="center"><sub>Featured in the Codebasics bootcamp poster</sub></td>
    <td align="center"><sub>Final leaderboard: 30 of 30 days, 30-day streak</sub></td>
  </tr>
</table>

---

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/Sachin-Analyst/Data-Analyst-30-Days-Challenge-Sep-2026/blob/main/LICENSE) file for details.

## Last Updated on October 24, 2026. 

What changed in this update: 
- Added a Recognition section with the Codebasics bootcamp featured poster and the final leaderboard (30 of 30 days, 30-day streak) 
- Displayed both images side by side at a reduced size so the page stays compact
- Added the Recognition folder to the Folder Structure table
