# .NET Interview Q\&A Wiki

## Clean Code

**Q:** What does clean code mean to you?
**A:** Patterns, writing tests, clarifying requirements.
**Notes:** Good practical focus, but missed readability and maintainability.

---

## Garbage Collection

**Q:** Explain how .NET GC works.
**A:** Generations, LOH (large object heap).
**Notes:** Good knowledge of memory management.

---

## Cross-platform Execution

**Q:** How does .NET Core run on Linux (e.g., AWS Lambda)?
**A:** Could not explain.
**Notes:** Knowledge gap in runtime portability.

---

## Value vs Reference Types

**Q:** What’s the difference?
**A:** One is mutable, one is immutable.
**Notes:** Incorrect – difference is storage & copy semantics.

---

## Redis Caching

**Q:** Have you worked with Redis?
**A:** Yes, caching, speed, disadvantages.
**Notes:** Correct and practical.

---

## Quality in CI/CD

**Q:** How do you ensure quality?
**A:** SonarQube, unit tests.
**Notes:** Good, but could expand to mutation testing.

---

## Diagramming

**Q:** Which diagramming tools and types do you use?
**A:** Did not know tools; only described diagrams.
**Notes:** Weakness in UML/architecture visualization.

---

## Cloud Design Patterns

**Q:** What patterns have you used?
**A:** Circuit breaker, message bus.
**Notes:** Good knowledge.

---

## .NET Framework vs .NET Core

**Q:** What’s the difference?
**A:** DI, open source, lightweight.
**Notes:** Strong answer.

---

## JIT & Kestrel

**Q:** What do you know about JIT and Kestrel?
**A:** Explained both in detail.
**Notes:** Solid technical depth.

---

## Ref vs Value Type Detail

**Q:** Can you elaborate?
**A:** Size in stack vs heap.
**Notes:** Correct, but partial.

---

## Authentication

**Q:** How to avoid token theft?
**A:** JWT, encryption, caching, storing securely.
**Notes:** Good awareness.

---

## Record Keyword

**Q:** What is a `record` in C#?
**A:** Did not know.
**Notes:** Gap in modern C# features.

---

## Finalize vs Dispose

**Q:** Difference between `Finalize` and `Dispose`?
**A:** Did not know.
**Notes:** Weak point in resource management.

---

## UML / Antipatterns

**Q:** What antipatterns do you know?
**A:** Did not provide examples.
**Notes:** Missing knowledge.

---

## LINQ Where() Signature

**Q:** Can you write the signature of `Where()`?
**A:** Enumerable, generics, extension methods (slow recall).
**Notes:** Eventually correct, but hesitant.

---

## Authentication Service

**Q:** Should authentication be part of the app or separate?
**A:** Separate service.
**Notes:** Correct.

---

## Handling Scope Change

**Q:** How do you handle scope changes?
**A:** Reserve one story per sprint for unplanned work.
**Notes:** Narrow strategy.

---

## Explaining to Non-Technical Stakeholders

**Q:** How would you explain automation testing to a non-tech stakeholder?
**A:** Not well explained.
**Notes:** Needs improvement.

---

## Team Underperformance

**Q:** How do you react if the team is underperforming?
**A:** Escalate.
**Notes:** Too quick to escalate, lacked coaching approach.

---

## Customer Conflict

**Q:** How do you handle deadline misses / complaints?
**A:** Stay calm, listen, involve customer.
**Notes:** Good approach.

---

## Spikes & Estimation

**Q:** Do you use spikes?
**A:** Yes, to estimate effort.
**Notes:** Correct understanding.

---

## Stakeholder Collaboration

**Q:** Who should be involved in decisions?
**A:** Customer and stakeholder.
**Notes:** Right perspective.

---

## Language

**Q:** How was the English?
**A:** Good enough, but not perfect.
**Notes:** Understandable, with minor improvement needed.

# Tell me out for this code 
`
public static void Main(string[] args)
{
    int[] array = { 3, 0, 2, 5, -1, 4, 1 };
    int t;

    foreach (int item in array)
        Console.Write(item + " ");
    Console.Write("\n");

    for (int p = 0; p <= array.Length - 2; p++)
    {
        for (int i = 0; i <= array.Length - 2; i++)
        {
            if (array[i] > array[i + 1])
            {
                t = array[i + 1];
                array[i + 1] = array[i];
                array[i] = t;
            }
        }
    }

    Console.WriteLine("New array :");
    foreach (int aa in array)
        Console.Write(aa + " ");
    Console.Write("\n");
}
`