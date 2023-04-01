# Static analysis

### Build script (Source Code URL)
[https://github.com/sauce-code/cuckoo](https://github.com/sauce-code/cuckoo)

### Successful build

![successful_build](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/successful_build.png)
### Command line parameters used for the static analysis tools
`mvn clean verify sonar:sonar \`
  `-Dsonar.projectKey=part1 \`
  `-Dsonar.host.url=http://localhost:9000 \`
  `-Dsonar.login=sqp_3d1b37c412a830b03d629be2a5f57a46cfd06934`

### Bugs (vulnerabilities, code smells)
![SonarQube_result](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/SonarQube_result.png)

(screenshot of bugs)
![SonarBug](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/SonarBug.png)

(screenshot of code smells)
![SonarQube_bugs_sample](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/SonarQube_sample.png)

# Code Review

below is the static analysis result after the bug is fixed

![SQResult](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/SQResult.png)
 
-------------------------------------------------------------------
## code review session 1
**Developer**: Sia Ham <br/>
**Reviewer**: Bashar Eskandar and Yuyan Shi<br/>
**Bug**: Prevent "int" promotion by adding "& 0xff" to this expression.


1) Open a pull request and assign a reviewer

![PR_assigned](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/SH-CodReview/PR_assigned.png)

2) Review file changes

![PR_file_review](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/SH-CodReview/PR_file_review.png)

3) Pull request approved

![PR_approved](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/SH-CodReview/PR_approved.png)

4) Pull request merged into the main branch

![PR_merged](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/SH-CodReview/PR_merged.png)

5) Second Pull Request review by Yuyan
![PR_merged](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/SH-CodReview/PR_by_yuyan.png)

-------------------------------------------------------------------
## code review session 2
**Developer**:  Bashar Eskandar<br/>
**Reviewer**: Sia Ham <br/>
**Bug**: Declare "bPawnAttacks" on a separate line

1) Open a pull request and assign a reviewer

![PR_assigned](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/BE-CodeReview/PR_assigned.png)

2) Review file changes

![PR_file_review](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/BE-CodeReview/PR_review.png)
![PR_file_review](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/BE-CodeReview/PR_review_2.png)

3) Pull request approved

![PR_approved](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/BE-CodeReview/PR_approved.png)

4) Pull request merged into the main branch

![PR_merged](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/BE-CodeReview/PR_merged.png)

-------------------------------------------------------------------
## code review session 3
**Developer**:  Jiatong Niu <br/>
**Reviewer**: Yuyan Shi<br/>
**Bug**: String and Boxed component should be compared using equals instead of "=="

1) Pull Request of Jiatong Niu 

![reviewPartofJNpullRequest.png](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/JN-CodeReview/reviewPartofJNpullRequest.png)

2) Review from Jiatong Niu to Yuyan Shi (Request Change)

![(Rev)StartReview+AddComment.png](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/JN-CodeReview/(Rev)StartReview%2BAddComment.png)
-------------------------------------------------------------------
## code review session 4
**Developer**:  Yuyan Shi <br/>
**Reviewer**: Jiatong Niu<br/>
**Bug**: fix and reuse "Random"

1) Complete pull Request of Yuyan Shi

![PR_assigned](https://github.com/McGill-ECSE429-Fall2022/assignment-1-asgn-09/blob/main/project-to-review/screenshots/YS-CodeReview/%5BDEV%5Dfix%20and%20assign.JPG)

2) Review from Yuyan Shi to Jiatong Niu (Request Change) is shown in Jiatong's screenshot above.

3) Most of the JDKs won't create Random object with identical seed when consecutively creating new Randoms. In a real operation of this application, this method "newGame()" have very small probability to be called at identical system nano time (which is used to determine the seed of new Random created). On the other side, even if 2 Randoms with the same seed is generated, it will not cause any crash of the application. Thus, it is considered as a false alarm.




