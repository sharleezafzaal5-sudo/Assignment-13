Audit Table, Transcript Excerpt, and Reflection

 1. Audit Table (AI Interpretation Check)

| Claim Made by AI | Colour Assigned | How Checked | Accepted / Rejected |
| :--- | :--- | :--- | :--- |
| "Sweetener D had the highest percentage increase at 19.41%." | Green | Recomputed percentage change formula in Jupyter (`2_work.ipynb`). | Accepted |
| "International supply chain disruptions caused the spike in Sweetener D prices." | Amber | Checked source dataset columns (`date`, `item`, `city`, `price`, `unit`, `data_label`); supply chain data is absent. | Rejected (Framed as unsupported explanation) |
| "Removing extreme price skewness makes the median a more robust metric than the mean." | Green | Verified statistical properties of mean versus median under skewed distributions. | Accepted |

---

 2. Confused Classmate Transcript Excerpt

> Classmate:"I still don't get why my neighbor cares about the median for Oil B when the mean is right there at 324.83 and the median is 324.00. They're almost identical!"
> Salman: "True, for Oil B they are very close because the prices are symmetric. But imagine if one store listed Oil B at PKR 900 due to a typo. The mean would jump way up because it averages every number, while the median would stay right in the middle around 324."
> Classmate: "Oh! So the median protects against weird data errors or extreme outliers?"
> Salman: "Exactly. That's why reporters should check both before arguing."

---

3. Reflection

In my first draft (`1_attempt.md`), I originally claimed that reporting only single-item spikes *caused* public anxiety and panic. Upon reviewing the dataset and applying the O/E/C framework, I realized the dataset only contains transactional price observations over time, not psychological or behavioral data on consumers. My first draft exceeded what the observational data strictly allowed by introducing unmeasured causal claims about public panic.
