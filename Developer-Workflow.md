1. Find an issue that you are going to work on in GitHub under projects in the project (sprint) that is active.
2. Assign the issue to yourself and move it from TODO to In Progress.
3. In GitHub on the code tab switch to the dev branch and create a new branch. Use a name that describes the issue that you are going to work on.
4. In PyCharm >> VCS >> Git >> [Fetch](https://git-scm.com/docs/git-fetch) to get the branch from GitHub that you just created.
5. Switch to the new issue branch you created.
   a.  Checkout as new local branch.
6. Run the test suite.
7. Write a test(s) for the issue you are about to code up.
8. Write code to make the test(s) pass.
9. In PyCharm merge dev to your branch and resolve any merge conflicts
10. Push your branch to GitHub
11. Move your issue to QA on the Project page of GitHub
12. Another developer then does a fetch / pull to get your issue branch locally.
13. The other developer checks the new code and runs the test suite
14. The other developer either sends the code back to you with comments or creates a pull request (see 15)
15. In GitHub on the code tab switch to the issue branch and submit a Pull Request - move the issue to Done in GitHub.
16. Dave, Tom, or Kurt approve or reject the pull request.
17. If approved, merge and delete issue branch.
18. If rejected, move back to inprogress with comment @developer_name to fix.
