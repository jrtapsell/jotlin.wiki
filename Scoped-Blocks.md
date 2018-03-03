Scoped blocks simplify lambdas

---

This changes this:

    listOf(1,2,3).map{it*it}

to this:

    listOf(1,2,3).map{a*a}

---
