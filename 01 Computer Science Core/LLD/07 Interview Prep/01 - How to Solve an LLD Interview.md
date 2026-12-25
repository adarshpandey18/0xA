**Answer in short:** Ask → List classes → Draw → Code the main flow → Handle threads and errors → Discuss changes.

## **Plan for 45 Minutes**

|Time|Step|Output|
|---|---|---|
|0–5|**1. Requirements**|4–6 features, and what is left out|
|5–10|**2. Classes**|List of classes and enums, each with one job|
|10–17|**3. Diagram + interfaces**|Links, main methods|
|17–37|**4. Code**|Main flow that works|
|37–45|**5. Hard cases + changes**|Threads, failures, new features|

Times are a guide. Ask the interviewer what they want: diagram, code, or both.

## **Step 1: Questions to Ask**

- Who uses it? What are the 3 most important actions?
- What are the limits and rules?
- Many users at the same time?
- One server or many? In memory, or a database?
- What can I leave out?

Then say it back: "So I will build A, B and C. I will leave out D. OK?"

## **Step 2: Find the Classes**

- **Nouns** → classes (`ticket`, `spot`, `vehicle`)
- **Verbs** → methods (`park`, `pay`, `exit`)
- **Fixed values** → enums (`BIKE`, `CAR`)
- **"Different ways to..."** → interface + Strategy
- **"Status, stage"** → enum with rules, or State

## **Step 3: Draw**

- Main classes only. Mark has-a and is-a.
- Say why each interface exists: "Fee rules change often, so this is an interface."

## **Step 4: Code in This Order**

1. Enums and small data classes
2. Interfaces
3. Main classes with real logic
4. Service class that joins them
5. `main()` with a small demo

- Don't write getters and setters one by one. Say you skip them.
- Talk while you code.

## **Step 5: Hard Cases**

- Two users at once: what is shared? What do I lock?
- Bad input, not found, full, payment fails
- Same request twice
- "How would you add X?" → show that you add a class, not edit old ones

## **Machine Coding Round (60–120 minutes, own laptop)**

- [ ] It must **run**. A small working app is better than a big broken one.
- [ ] In-memory `Map` storage behind a repository interface
- [ ] Clear packages: `model`, `service`, `repository`, `strategy`, `exception`
- [ ] A demo or a few tests that show each feature
- [ ] Clear error messages
- [ ] Finish must-have features before extra ones

## **Common Mistakes**

- Starting to code without questions
- Using many patterns with no reason
- One god class (`ParkingLotManager`)
- `String` for status and type
- `double` for money
- Forgetting threads in booking problems
- Silence. The interviewer cannot see your thinking.

## **Useful Sentences**

- "I'll take this assumption; tell me if it's wrong."
- "This part changes often, so I put it behind an interface."
- "I'm keeping this simple now. If we need X, I would change it like this."
- "The good side is..., the bad side is..."

**Remember:** They judge how you think, not how many patterns you know.
