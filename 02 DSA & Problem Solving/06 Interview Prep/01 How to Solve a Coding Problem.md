**Answer in short:** Understand → Example → Brute force → Better idea → Code → Test.

## 6 Steps (45 minutes)

|Time|Step|What to do|
|---|---|---|
|0–5|**1. Understand**|Repeat the problem. Ask about limits, empty input, negatives, duplicates|
|5–8|**2. Example**|Work one example by hand|
|8–12|**3. Brute force**|Say the simple way and its time|
|12–20|**4. Improve**|Find the repeated work and remove it|
|20–35|**5. Code**|Clear names, small methods, talk while you write|
|35–45|**6. Test**|Walk through with an example, then edge cases. Say time and space|

Don't code before the interviewer agrees with your idea.

## Questions to Ask

- How big can `n` be? → tells the needed speed ([[01 Time & Space Complexity]])
- Sorted? Duplicates? Negative numbers?
- Can I change the input?
- What to return if there is no answer?

## Stuck? Try in This Order ⭐

1. Solve a tiny case by hand. **How did your brain do it?**
2. Read the limits. Which time is allowed?
3. Look for signal words → [[02 Pattern Finder]]
4. What work is **repeated**? Save it (hash map, prefix, DP).
5. Would **sorting** help?
6. Go **backwards**, from the end or from the answer.
7. Solve an easier version first (no duplicates, only one item).
8. Try each structure: hash map, stack, heap, two pointers.

## How to Practise

- Try alone for **25–30 minutes**. Then read a hint, not the full answer.
- After reading a solution: close it and **write it yourself**.
- Solve it again after **1 day, 7 days and 30 days**.
- Learn by pattern: 5–8 problems of one pattern together. Later, mix them.
- 1 problem fully understood is better than 5 copied.

## Mistake Log (copy this table)

|Date|Problem|Pattern|Why I got stuck|Lesson|Revise on|
|---|---|---|---|---|---|
|||||||

## Useful Sentences

- "Let me check that I understand the problem."
- "The simple way is $O(n^2)$. The repeated work is..., so I can save it in a map."
- "Let me test with an empty array."

**Remember:** Interviewers judge your thinking and talking too, not only the final code.
