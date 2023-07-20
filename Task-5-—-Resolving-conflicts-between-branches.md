You've now completed your first iteration of issue–branch–pull request–merge, look at you go!

Now, what if the merge doesn't go quite as smoothly?

You might have heard of *merge conflicts* before, and you might have been told to fear them. The aim of this task is to show you:
1. why conflicts happen,
2. how to interpret them, and
3. how to resolve them.

First, *breathe*, they aren't that bad.

Second, understand that it will come with experience—you'll be running head-first into your 50th merge conflict like it's nothing; remember that mistakes are healthy—as long as you learn from them.

Let's get started!

## Scenario

In this task, you want the file `foo/bar.txt` to have the final contents of
```
1
2
3
4
5
6
7
8
9
10

1
2
3
4
5
6
7
8
9
10

1
2
3
4
5
6
7
8
9
10
```

To complete this task, you will need to create a new branch, `conflict-branch`.

Currently, `main` has the version below:
```
1
2
3
4
5
6
7
8
9
```

Create a new branch off of `main` called `conflict-branch`, and update its version of `foo/bar.txt` to the following:
```
1
2
3
4
5
6
7
8
9
10

2
4
6
8
10

1
3
5
7
9
```

Commit your changes.

Publish the `conflict-branch` to GitHub, and push your commit to the remote.

Switch to the `main` branch, and update its version of `foo/bar.txt` to the following:
```
1
2
3
4
5
6
7
8
9
10

1
3
5
7
9

2
4
6
8
10
```

Commit and push your changes.

This will produce two branches with conflicting changes to `foo/bar.txt`, where you need to 'weave' the two files together.

We expect there to be a merge conflict in this case, as both branches have *changed the same lines* in the *same file* since the child branch was taken off the parent.

In this case, Git is unable to automatically merge these changes, as it cannot infer the specific way you would like it to combine the changes. For instance, you could want all the even numbers followed by the odds, vice-versa, the desired solution, or some other combination.

## Solution

1. Create a new pull request to merge `conflict-branch` into `main`.

2. You'll be met with a warning that `❌ Can't automatically merge.`, but fear not, continue below.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/8f487ccf-e50c-4757-86fb-effac51eff38" width="75%">

3. Continue to create the new pull request.

4. Click the `open this in GitHub Desktop` link beside the greyed-out `Merge pull request` button.
	> This will switch your local repository to the `conflict-branch` branch.  
	> To fix this merge conflict, **we must first merge `main` into the `conflict-branch`, so Git can see that only one branch has new changes**—rather than the two branches being simultaneously *ahead* and *behind* each other, we want only `conflict-branch` to be *ahead* of `main`.
	> **Note**  
	> The reason that we must merge `main` into `conflict-branch` first, rather than `conflict-branch` directly into `main`, is because we are wanting to still use the pull request we have created.  
	> If we were to merge `conflict-branch` directly into `main`, we'd skip the pull request step.

5. Click the `Current branch: conflict-branch` button in the top bar.

6. Click the `Choose a branch to merge into conflict-branch` button at the bottom of the panel.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/e13139dd-c46f-47b2-8809-c2b734c16c54" width="75%">

7. Select `main`, and click `Create a merge commit`.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/ad1385a3-16f6-429e-8791-e567e0ff4b27" width="75%">

8. Open the `foo/bar.txt` file **in a plain text editor like Notepad**.
	> ⚠ **Warning**  
	> Do not use Visual Studio Code, or any other editor with a merge editor—the point of this exercise is to show you the fundamentals.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/dd024a8e-158f-4cfa-9539-d6e4dad5459f" width="75%">

9. You will see the following file contents:
	```
	1
	2
	3
	4
	5
	6
	7
	8
	9
	10
	
	<<<<<<< HEAD
	2
	4
	6
	8
	10
	
	=======
	>>>>>>> main
	1
	3
	5
	7
	<<<<<<< HEAD
	9
	=======
	9
	
	2
	4
	6
	8
	10
	>>>>>>> main
	```

10. As covered within the **Getting Started with GitHub** workshop, the `<<<<<<< HEAD`, `=======`, and `>>>>>>> main` 'magic characters' show you the conflicting regions within the file, where:
	1. The lines between `<<<<<<< HEAD` and `=======` show you the version of the file on the current `HEAD`, which is the latest commit on the current branch (`conflict-branch`).
	2. The lines between `=======` and `>>>>>>> main` show you the version of the file on the incoming branch (`main`).
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/8d393859-bb75-4b60-be44-e9439e89bd9b" width="75%">

11. To resolve this merge conflict, **all we need to do** is update the file such that there are no more 'magic characters', which again, are what Git uses to identify a conflicting region.

12. We know we need to weave these files together, to get three sequential blocks of 1–10, so simply go through the file to do this.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/ee4cca71-0205-410b-b02c-60197b7ee664" width="75%">

13. Once you have fixed the file, save the file and exit Notepad.

14. When you return to GitHub Desktop, you will see there are `No conflicts remaining`—brilliant!
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/a049af16-bd4f-48e5-b359-5ca7976ee22d" width="75%">

15. Click `Continue merge`, and push your changes to the origin (GitHub).

16. Complete the pull request and merge `conflict-branch` into `main`.

> :tada: **Congratulations!**  
> You have just fixed your first 'complex' merge conflict!  
> Remember to breathe, remember the fundamentals, and use the internet if you get stuck.

> ✨ Well done for making it to the end!  
> I give my personal guarantee that the effort you have put towards these tutorials will pay dividends during this course, and moving forward.  
> If there is still anything that is unclear, or that you think could be improved, please let me know!  
> \- [@JamesNZL](https://jamesnzl.xyz)
