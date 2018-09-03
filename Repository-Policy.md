---
**Version 0.4**  
---

| **Version** | **Date**   | **Description**                                            | **Responsable** |
| -----       | -----      | -----                                                      | -----           |
| 0.1         | 29/09/2018 | Document creation                          | Adailson Santos  |
| 0.2         | 29/09/2018 | Development Branches Policy                          | Adailson Santos  |
| 0.3         | 29/09/2018 | Complement Document                          | Adailson Santos  |
| 0.4         | 29/09/2018 | Finish Document                          | Adailson Santos  |

## 1. Branches Policy
* The repository will be divided into two or more brancher for each issues and each Sprint Module (SM).
* Each issue is signed with each techniques programming.
* The master branch is protected and is acessible only repository admin. It contains the stable version of the project.
* The development branch will be protected too and is where the work of the entire team will be unified in each final SM.
* There are a patter for each creation of branch:
`P01_SM01` where P01 reference the id of paring programming and SM01 the id for Sprint Module 1 in this case.
* To avoid conflicting problems, at the beginning of each day, before developing any functionality the developer must update the branch in which he will work with the branch development.
* At the end of the sprint, the developers must submit a pull request from his branch, to branch development.
* Branches should be deleted at the end of each SM.
* Issues should be closed as soon as the code is accepted and integrated.

## 2. Commits Policy
* All commits must be in English.
* All commits should be atomic, in other words, contemplate as little code as possible, a method for example.
* All commit should be write the id of issue signed.
* All commits must follow the following pattern:

`git commit -s`  - And click Enter for open the commit edit window

In the commit edit window, follow this pattern:

`Name of the developed task #{id of issue related}`

`Commit description`

`Signed-off-by: Name of first developer <email@email.com>`

`Signed-off-by: Name of second developer <email@email.com>` - More one line if there is tree developers in paring programing

## 3. Issues policy
* Each partner or developer will be responsible for creating and maintaining your issue until it is resolved, integrated, or passed on to someone else to resolve.
* The issue should have a label to indicate its status and after completion and integration should be closed.

## 4. Zenhub
The zenhub tool assists in tracking cards/issues within github. It works as a Kanban where it show the state of each cards/issues and what position this is.