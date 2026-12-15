# Clean Hands, No Cameras · 乾淨的手，不用攝影機

**Measuring hand hygiene on a hospital ward without watching anyone. Supervise machines, not humans.**
**不監看任何人，也能衡量病房的手部衛生。監督機器，不是監督人。**

Han Yu (Heidi) Wang · 2026-12-14 · MIT License · Part 3 of the series *[Imagination Gap](https://github.com/HW0006/imagination-gap-showcase) → [Shapes, Not Faces](https://github.com/HW0006/shapes-not-faces-showcase) → Clean Hands, No Cameras*

This is the public summary. The code is kept in a private repository. 這裡是公開摘要，程式碼存放於私人儲存庫。

## Watch (49 s) · 觀看影片（49 秒）

| English | 繁體中文 |
|---|---|
| [![English explainer video](media/thumb-en.jpg)](media/clean-hands-explainer-en.mp4) | [![中文說明影片](media/thumb-zh.jpg)](media/clean-hands-explainer-zh.mp4) |
| [Play the English video](media/clean-hands-explainer-en.mp4) | [播放中文影片](media/clean-hands-explainer-zh.mp4) |

---

## English

### The problem
Cameras or badges that check whether each nurse washed her hands feel like surveillance. Staff resent it ("you know tech, so you think you're better than us?"), and people who feel watched game the system instead of building the habit.

### The design
- Two **anonymous counters** per room: the door counts entries, and the gel dispenser counts its own pumps. A sink counter was added in review, so sink washing counts too.
- **Team numbers only**, and the **rule of 5**: no number is published unless at least 5 different people stand behind it.
- **Nurses hold the keys:** they set the rules, review the numbers and can switch the system off. Numbers are for learning, never for blame.

### Results (simulated 10-room ward, 56 days)

| Reporting level | Off by more than 10 points | From fewer than 5 people |
|---|---|---|
| Room, each hour | 38% | 95% (37% from one person) |
| Whole ward, each hour | 31% | 50% |
| Whole ward, each shift | 0% | 50% (every night shift) |
| **Whole ward, each day** | **0%** (typically 1.9 points off) | **0%** |
| Whole ward, each week | 0% | 0% |

- A real 10-point improvement showed up **97% of the time after 3 days** of counts. A 5-point improvement showed up 88% of the time after 7 days.
- **Fairness fix:** a ward that does 40% of its washing at the sink read 19.9 points too low with gel counting only, and 3.3 points low with the sink counter added.
- Night shifts get their own weekly number, which had a median of 9.5 different people behind it.

![Accuracy and privacy by reporting level](media/fig_levels.png)
![Days to detect a real change](media/fig_detect.png)

### Limits
- Simulation only. All behaviour numbers (60% average compliance, visitors, double pumps, sink use, counter errors) are assumptions, not hospital data.
- Each room entry is treated as one hand hygiene moment; real guidelines define several moments that counters cannot see.
- The privacy check assumes coworkers know the schedule. Other side information could make small numbers more revealing.
- Reminders and bedside gel are design rules here, not tested.
- No design makes everyone happy: a team number can still be misused, so the ward charter's policy rules matter as much as the code.

### Credits
Builds on my projects Imagination Gap and Shapes, Not Faces. The rule of 5 follows the general idea of small-cell suppression used in public statistics. Built with help from Claude (Anthropic).

---

## 繁體中文

### 問題
用攝影機或識別證檢查每位護理師有沒有洗手，感覺就像被監控。員工會反感（「你懂科技，所以覺得比我們厲害？」），而且覺得被監看的人會想辦法應付，而不是真的養成習慣。

### 設計
- 每間病房兩個**匿名計數器**：門口計算進房次數，乾洗手給皂機計算自己的按壓次數。審查後再加上洗手台計數器，在洗手台洗手也算數。
- **只公布團隊數字**，並遵守 **5 人規則**：背後少於 5 個不同的人，數字就不公布。
- **護理師說了算：**由護理師訂規則、檢視數字，也可以把系統關掉。數字是用來學習的，絕不用來究責。

### 結果（模擬 10 間病房的病房，共 56 天）

| 公布方式 | 誤差超過 10 點 | 來自少於 5 人 |
|---|---|---|
| 每間病房、每小時 | 38% | 95%（37% 只來自一個人） |
| 整個病房、每小時 | 31% | 50% |
| 整個病房、每班 | 0% | 50%（所有夜班） |
| **整個病房、每天** | **0%**（通常只差 1.9 點） | **0%** |
| 整個病房、每週 | 0% | 0% |

- 真正進步 10 點時，**累積 3 天就有 97%** 的機會看出來；進步 5 點時，7 天後有 88%。
- **公平性修正：**有 40% 洗手在洗手台進行的病房，只算乾洗手時低估 19.9 點，加上洗手台計數器後只低 3.3 點。
- 夜班有自己的每週數字，背後的不同人數中位數是 9.5 人。

### 限制
- 純模擬。所有行為數字（平均 60% 遵從率、訪客、按兩次、用洗手台、計數器誤差）都是假設值，不是醫院資料。
- 每次進房都當成一個手部衛生時機；實際的指引有好幾個時機，計數器看不到。
- 隱私檢查假設同事知道班表，其他資訊來源可能讓小數字更容易洩露身分。
- 提醒和床邊乾洗手在這裡是設計原則，沒有測試。
- 沒有任何設計能讓所有人都滿意：團隊數字仍可能被濫用，所以病房公約裡的規定和程式碼一樣重要。

### 致謝
延續我的專案「想像落差」和「只看形狀，不看臉」。5 人規則參考公共統計中「隱藏小樣本」的一般做法。由 Claude（Anthropic）協助製作。
