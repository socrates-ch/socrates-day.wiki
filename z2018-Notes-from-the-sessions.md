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

