Code reviews are an opportunity for other team members to read over your changes *before* they are merged into `main`, helping to catch any problems before they have a chance to break things.

Although pull request authors can't approve their own pull requests (that'd be cheeky), we can simulate the process.

1. From the pull request, click on the `Files changed` button below the title.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/269a1bc5-c691-44f9-9d39-937897d73ef9" width="75%">

2. Examine the *diff*s that are being shown to you—this page shows *everything* that has changed between the branch being merged (`readme-name`) and the branch being merged *into* (`main`).
	> 💡 **Note**  
	> If you are unsatisfied with something, you can click on the specific line and leave a comment to request changes before merging.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/14598de3-3cef-467b-9620-23c7aaebf4f4" width="75%">

3. Once you are satisfied, click the `Review changes` button in the top right, select `Comment`, and leave an approval comment.
	> 💡 **Note**  
	> As you'd expect, you'd usually click `Approve` if you weren't the pull request author.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/6826a912-1255-42fe-b94e-025ca70e0230" width="75%">

4. Click `Submit review`.

5. Once you are returned to the pull request, click `Merge pull request`, followed by `Confirm merge`.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/ad80b9f2-5e6d-4884-8499-16127ff6a71c" width="75%">
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/5a3229e2-ae4c-4a64-a3dd-acbc0ed1d7e7" width="75%">

6. Switch to the `main` branch, `pull` any changes (if you are checking from your local machine), and check `README.md`—you should now see your name!

> This process might seem like a bit of a hassle, and, for such a simple change, it is—but consider working in a team with multiple developers all working on their own tasks, changing the same files—it would very quickly devolve into a nightmare.

> 🎉 **Congratulations!**  
> You have just completed your first code review, and merged your first branch!
