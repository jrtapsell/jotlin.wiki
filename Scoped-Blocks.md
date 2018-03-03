Scoped blocks simplify lambdas

---

This changes this:

    listOf(1,2,3).map{it*it}

to this:

    listOf(1,2,3).m{a*a}

---

and changes this:

    listOf("a","b","c").map{(a,b)->"$a$b"}

to this:

    listOf("a","b","c").M{"$a$b"}
