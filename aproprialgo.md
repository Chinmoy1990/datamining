### Summary: Association Rule Mining Using Apriori Algorithm

This video provides a detailed explanation of the **Apriori algorithm**, a fundamental technique in **association rule mining** used in market basket analysis. The core objective is to identify the likelihood or probability that if a customer buys one item, they will also buy another related item. This is particularly useful for discovering itemsets that are frequently bought together, enabling businesses to make informed decisions about product placement, promotions, and inventory management.

---

### Core Concepts and Process Outline

- **Market Basket Analysis**: Analysing transactions to find frequent itemsets that occur together.
- **Apriori Algorithm**: Used to generate association rules based on transaction data, support, and confidence thresholds.

---

### Stepwise Approach Explained

1. **Given Data**:
   - Five transactions with various items purchased by customers.
   - Minimum **support threshold** = 50%.
   - Minimum **confidence threshold** = 75%.

2. **Step 1: Identify Unique Items and Calculate Support Count**
   - Extract all unique items from transactions.
   - Count how many transactions each item appears in.

3. **Step 2: Calculate Support Percentage**
   - Formula:  
     $$ \text{Support} = \frac{\text{Count of item}}{\text{Total transactions}} \times 100\% $$
   - Only items with support ≥ 50% are retained.
   - Items with support below 50% are discarded.

4. **Step 3: Generate Item Combinations**
   - Create all possible 2-item combinations from the items meeting the support threshold.
   - Avoid combinations involving items discarded due to low support.
   - Example pairs: Bread & Butter, Bread & Milk, Butter & Milk, etc.

5. **Step 4: Calculate Support for Item Combinations**
   - For each 2-item set, count transactions containing both items.
   - Calculate support percentage using the same formula as above.
   - Discard pairs with support below 50%.

6. **Step 5: (Optional) Generate 3-Item Combinations**
   - Combine three items from the filtered list.
   - Calculate support similarly.
   - If support < 50%, discard the 3-item sets.
   - In this example, 3-item combinations did not meet the support criteria, so 2-item sets suffice.

7. **Step 6: Calculate Confidence for Association Rules**
   - Confidence measures the likelihood of buying item $Y$ when item $X$ is bought.
   - Formula for confidence of rule $X \Rightarrow Y$:  
     $$ \text{Confidence} = \frac{\text{Support}(X \cup Y)}{\text{Support}(X)} \times 100\% $$
   - Calculate confidence for both directions:
     - $X \Rightarrow Y$ and $Y \Rightarrow X$.
   - Retain only those rules with confidence ≥ 75%.

---

### Quantitative Summary Table: Example Values

| Itemset                | Support Count | Support (%) | Confidence Rule ($X \Rightarrow Y$) | Confidence Rule ($Y \Rightarrow X$) | Confidence Validity (≥ 75%) |
|------------------------|---------------|-------------|------------------------------------|------------------------------------|------------------------------|
| Bread                  | 4             | 80          | *N/A*                              | *N/A*                              | -                            |
| Butter                 | 3             | 60          | *N/A*                              | *N/A*                              | -                            |
| Milk                   | 4             | 80          | *N/A*                              | *N/A*                              | -                            |
| Juice                  | 1             | 20          | Excluded due to low support        | Excluded                          | No                           |
| Bread & Butter         | 2             | 40          | Below threshold                    | Below threshold                    | No                           |
| Bread & Milk           | 3             | 60          | 75%                               | 75%                               | Yes                          |
| Butter & Milk          | 3             | 60          | 100%                              | 75%                               | Yes                          |
| Bread & Juice          | 1             | 20          | Excluded                          | Excluded                          | No                           |
| 3-Item Combinations     | 2 (max)       | 40          | Below threshold                    | Below threshold                    | No                           |

---

### Key Insights and Conclusions

- **Support** helps filter out infrequent items and itemsets, focusing only on those appearing in at least 50% of transactions.
- **Confidence** measures the strength of association rules; only rules with confidence ≥ 75% are considered strong.
- In the example:
  - Four items met the support threshold: **Bread, Butter, Milk, and Juice (excluded due to low support)**.
  - Two-item sets Bread & Milk and Butter & Milk passed both support and confidence thresholds.
  - Three-item combinations did not meet the minimum support.
- Strong association rules identified:
  - If a customer buys **Bread**, there is a 75% chance they will buy **Milk**.
  - If a customer buys **Butter**, there is a 100% chance they will buy **Milk**.
- These insights allow businesses to predict customer purchasing behaviour and optimise marketing strategies.

---

### Summary Table: Important Formulae

| Concept    | Formula                                                   | Description                                               |
|------------|-----------------------------------------------------------|-----------------------------------------------------------|
| Support    | $$ \text{Support}(X) = \frac{\text{Count}(X)}{\text{Total Transactions}} \times 100\% $$ | Frequency of itemset $X$ in all transactions              |
| Confidence | $$ \text{Confidence}(X \Rightarrow Y) = \frac{\text{Support}(X \cup Y)}{\text{Support}(X)} \times 100\% $$ | Probability of buying $Y$ given $X$ is bought             |

---

### Final Remarks

- The **Apriori algorithm** is a straightforward, stepwise procedure for mining association rules in transaction data.
- By applying **support and confidence thresholds**, it narrows down to the strongest and most relevant itemsets and rules.
- Understanding these concepts equips one to solve complex market basket problems and extract valuable business intelligence.

**This video successfully communicates the essentials of association rule mining with practical examples, making it accessible and easy to grasp for learners.**
