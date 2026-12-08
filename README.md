# Every job passed. Why is revenue up 2×?

Hi, I'm Kishan Rekhadia. I build tools for the moment someone looks at a dashboard and asks, “Can you show me where that number came from?”

**Try a case yourself → [Play 3AM Incident](https://3am-incident-kish.netlify.app)**  
It's a daily SQL mystery you can play in your browser. The pipeline is green. You get to figure out what went wrong.

## Cases from my workbench

| What looks wrong? | Where I'd start |
| --- | --- |
| An AI-written query runs cleanly and gives the wrong total. | [goldcheck](https://github.com/Kishanr7/goldcheck) finds a handful of real rows that expose the faulty SQL clause. |
| Python calls it Monday. PostgreSQL puts the same event on Sunday. | [tzskew](https://github.com/Kishanr7/tzskew) catches reporting-date disagreements before deployment. |
| A QuickSight dashboard needs to move between AWS accounts. | I use [qs-preflight](https://github.com/Kishanr7/qs-preflight) to check the asset bundle offline and [QuickSight Object Migration](https://github.com/Kishanr7/quicksight-object-migration) to move assets across environments. |

Away from dashboards, I built [Lexicon Companion](https://github.com/Kishanr7/lexicon-companion) for the words I meet in books. It saves the whole sentence so I can come back later and try to remember what the word meant.
