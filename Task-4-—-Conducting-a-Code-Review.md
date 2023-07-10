Code reviews are an opportunity for other team members to read over your changes *before* they are merged into `main`, helping to catch any problems before they have a chance to break things.

Although pull request authors can't approve their own pull requests (that'd be cheeky), we can simulate the process.

1. From the pull request, click on the `Files changed` button below the title.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/193dc752-7e8e-4919-a9f8-c99005294ad7" width="75%">

2. Examine the *diff*s that are being shown to you—this page shows *everything* that has changed between the being being merged (`readme-name`) and the branch being merged *into* (`main`).
	> 💡 **Note**  
	> If you are unsatisfied with something, you can click on the specific line and leave a comment to request changes before merging.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/fd3eca89-5d25-4ef4-acaf-3c97063a9b3e" width="75%">

3. Once you are satisfied, click the `Review changes` button in the top right, select `Comment`, and leave an approval comment.
	> 💡 **Note**  
	> As you'd expect, you'd usually click `Approve` if you weren't the pull request author.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/60cd05b8-9d2a-4516-992b-bb153aa8aad2" width="75%">

4. Click `Submit review`.

5. Once you are returned to the pull request, click `Merge pull request`, followed by `Confirm merge`.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/52feec53-489b-4d11-8120-346338c309c4" width="75%">
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/039ea6a6-02b9-4fce-b556-560937e347d4" width="75%">

6. Switch to the `main` branch, `pull` any changes (if you are checking from your local machine), and check `README.md`—you should now see your name!

> This process might seem like a bit of a hassle, and, for such a simple change, it is—but consider working in a team with multiple developers all working on their own tasks, changing the same files—it would very quickly devolve into a nightmare.

> 🎉 **Congratulations!**  
> You have just completed your first code review, and merged your first branch!
