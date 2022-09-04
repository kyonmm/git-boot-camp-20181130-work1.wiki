```mermaid
 gitGraph
       commit
       branch id/1
       checkout id/1
       commit
       commit
       checkout main
       merge id/1
       branch id/2
       branch id/3
       checkout id/2
       commit
       checkout id/3
       commit
       checkout id/2
       commit
       checkout main
       merge id/2
       checkout id/3
       merge main
       commit
       checkout main
       merge id/3

```