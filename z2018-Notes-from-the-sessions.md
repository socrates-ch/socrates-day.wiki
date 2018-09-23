# Content

- Cutting Legacy Code Quickly
- How to structure a monolith
- Refactoring Golf
- Introduction to Wardley Maps

***


# Cutting Legacy Code Quickly

[@ollispieps](https://twitter.com/ollispieps), [@crashtester](https://twitter.com/crashtester)

## Refactoring Kata examples
Good examples to practice your skills can be found on Github:
* [GildedRose Kata @ GitHub](https://github.com/circleci/gilded-rose-kata)
* [GildedRose Refactoring Kata @ GitHub](https://github.com/emilybache/GildedRose-Refactoring-Kata)

## Approvals Testing
* [Approvals Project @ GitHub](https://github.com/approvals)
* [ApprovalTests.Java](https://github.com/approvals/ApprovalTests.Java) 
* Video: [Using ApprovalTests in Java](https://www.youtube.com/watch?v=Pjroyrh_gNY&list=PLFBA98F47156EFAA9&index=2)

## Clear commit messages
Arlo's Commit Notation: [https://github.com/RefactoringCombos/ArlosCommitNotation](https://github.com/RefactoringCombos/ArlosCommitNotation)

| Prefix | Meaning |
|:--|:--|
| F  | Feature |
| B  | Bug |
| !!!| non-provable refactoring |
| c  | comments (add/delete) |
| d  | developer documentation changes (not end-user facing) |
| e  | environment (non-code) changes |
| t  | Test only |
| r  | Provable Refactoring |
| a  | Automated formatting |

Key: lower case means low risk.

## Provable Refactorings
A collection of refactoring recipes that are provably safe. They never accidentally introduce nor fix a bug, including one that you don't know exists. They maintain all behavior, including unknown or unspecified behavior. To accomplish this, each recipe is concrete and language-specific.
* Provable Refactorings: [https://github.com/InnovatingTeams/provable-refactorings](https://github.com/InnovatingTeams/provable-refactorings)

## Branch Normalisation

this may be a new thing, we created it on the session and we have to write it down :)


***

# How to structure a monolith

For inspiration you can watch the following videos.
Be aware that they only open the door to a new rabbit hole.
Remember the devils always hides in the details.
* [Simon Brown - Modular Monoliths](https://www.youtube.com/watch?v=kbKxmEeuvc4)
* [Axel Fontaine - Majestic Modular Monoliths](https://vimeo.com/233980163)

And some reading:
* [Simon Brown - C4 Model](https://c4model.com/)


***


## The rules:

- 1 point for every change made to the code using a shortcut or automated IDE feature (e.g., an automated refactoring, code template, or Find/Replace)
- 2 points for every manual edit. Note that a single "edit" could cover multiple lines of code.
- Double points for every change made while the code cannot pass the tests after the previous change.
- Zero points for code formatting (e.g., deleting whitespace or optimizing imports).

## The repo:

https://github.com/ivanmoore/RefactoringGolf

## Course records:

These are the best known scores, achieved using IntelliJ:

| Hole | Best score | 
|------|------------|
| 1    | 3          |
| 2    | 7          |
| 3    | 5          |
| 4    | 6          |
| 5    | 10         |
| 6    | 7          |

## Links and Credits

- see https://github.com/daviddenton/refactoring-golf
- inspired by [https://github.com/ivanmoore](@ivanmoore's) session at SoCraTes UK 2018


***

[@ollispieps](https://twitter.com/ollispieps)

everything you need to start you can find at Simon Wardley's pinned post on twitter:

https://twitter.com/swardley

***

okay, here a copy of that post ;) :

```
Want to learn how to map? Try ...

3) The video course (with discount code for those who've come to an event) 
https://learn.leadingedgeforum.com/p/wardley-mapping/?product_id=277424&coupon_code=CONF2018 …
2) The book https://medium.com/wardleymaps
1) Practice!!
```


