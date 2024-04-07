# "Uses"
- Data Use: an "executable statement where the value of a variable is accessed" (IEEE, 2017, p. 120; OG 2015)
- Computation Data Use (C-use or c-use): a "use of the value of a variable in any type of statement" (IEEE, 2017, p. 83; OG 2015) **OR** all data uses that are _not_ P-uses; e.g., the use of a variable in a computation or I/O statement (van Vliet, 2000, p. 424)
- Predicate Data Use (P-use or p-use): a "data use associated with the decision outcome of the predicate portion of a decision statement" (IEEE, 2017, p. 332; OG 2015); e.g., the use of a variable in a conditional (van Vliet, 2000, p. 424)
   - Predicate: a "logical expression which evaluates to TRUE or FALSE, normally to direct the execution path in code" (IEEE, 2017, p. 331; OG 2015)

# "Definitions"
- Data (or Variable) Definition: a "statement where a variable is assigned a value" (IEEE, 2017, p. 115; OG 2015)
- (Data) Definition {}-Use Pair: a "data definition and subsequent {} data use, where the data use uses the value defined in the data definition" (IEEE, 2017, pp. 115, 125; OG 2015)

# Paths
- Path: a "sequence of executable statements" (IEEE, 2017, p. 316; OG 2015)
   - Sub-Path: a "path that is part of a larger path" (IEEE, 2017, p. 444; OG 2015)
   - Control Flow Sub-Path: a "sequence of executable statements within a test item" (IEEE, 2017, p. 101; OG 2015)
- Path Testing: "Testing designed to execute all or selected paths through a computer program" (IEEE, 2017, p. 316)
- Definition-Use Path: [a path between] a "data definition and subsequent predicate or computational data use, where the data use uses the value defined in the data definition" (IEEE, 2017, p. 125; OG 2015); "a path from a variable definition to [one of] its use[s] that contains no redefinition of the variable" (Peters and Pedrycz, 2000, pp. 478-479)
- Definition-Clear Path: a path from a variable's definition to a statement with no reassignment between the two (van Vliet, 2000, p. 424)

# Testing Approaches
| Approach | IEEE, 2017; OG 2015 | Washizaki, 2024, p. 5-13 | van Vliet, 2000 | |
|---|---|---|---|---|
| All-C-Uses | Testing that aims to execute all data "use[s] of the value of a variable in any type of statement" (p. 83) | | Testing that aims to execute all definition-clear paths from each definition to each use of a variable in a computation or I/O statement; _weaker than All-Uses_ (implied by p. 425) | |
| All-C-Uses/Some-P-Uses | | | All-C-Uses testing where, if a definition is only used in predicates, at least one definition-clear path to a use of the variable in a conditional must be executed; _weaker than All-Uses_ (implied by p. 425) | |
| All-Definitions (or All-Defs (van Vliet, 2000, p. 425)) | Testing that aims to execute all "statement[s] where a variable is assigned a value"? (p. 115) | _A "weaker strateg[y]" than all-DU-paths testing_ | Testing that aims to execute at least one statement that uses a definition for every definition; _weaker than All-Uses_ (p. 425) | |
| All-DU-Paths | Testing that aims to execute all [paths between each pair of] "data definition and predicate or computational data use [that] … uses the value defined in [a given] data definition" (p. 125) | Testing that "requires executing, for each variable, every control flow path segment from a definition of that variable to the use of that definition"; _"the strongest data flow testing criterion"_ | All-Uses testing where each path is cycle-free or a simple cycle; _"slightly stronger" than All-Uses_ (p. 425) | |
| All-P-Uses | Testing that aims to execute all "data use[s] associated with the decision outcome of the predicate portion of a decision statement" (p. 332) | | Testing that aims to execute all definition-clear path from each definition to each use of the variable in a conditional; _weaker than All-Uses_ (p. 425) | |
| All-P-Uses/Some-C-Uses | | | All-P-Uses testing where, if a definition is only used in predicates, at least one definition-clear path to a use of the variable in a computation or I/O statement must be executed; _weaker than All-Uses_ (p. 425) | |
| All-Uses | Testing that aims to execute all "statement[s] where the value of a variable is accessed" (p. 120) | _A "weaker strateg[y]" than all-DU-paths testing_ | Testing that aims to execute all definition-clear paths between each variable definition to each of its uses and each of these uses' successors (pp. 424-425) | |