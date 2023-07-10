You've now completed your first iteration of issue–branch–pull request–merge, look at you go!

Now, what if the merge doesn't go quite as smoothly?

You might have heard of *merge conflicts* before, and you might have been told to fear them. The aim of this task is to show you:
1. why conflicts happen,
2. how to interpret them, and
3. how to resolve them.

First, *breathe*, they aren't that bad.

Second, understand that it will come with experience—you'll be running head-first into your 50th merge conflict like it's nothing; remember that mistakes are healthy—as long as you learn from them.

Let's get started!

# Scenario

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

Currently, there are two branches that have different versions of this file—`main` and `conflict-branch`.

`conflict-branch` was taken off `main` from the common base of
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

However, they have both added their respective changes to `foo/bar.txt`, where they each have
**`main`**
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

**`conflict-branch`**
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

In other words, you need to 'weave' the two files together.

We expect there to be a merge conflict in this case, as both branches have *changed the same lines* in the *same file* since the child branch was taken off the parent.

In this case, Git is unable to automatically merge these changes, as it cannot infer the specific way you would like it to combine the changes. For instance, you could want all the even numbers followed by the odds, vice-versa, the desired solution, or some other combination.

# Solution

1. Create a new pull request to merge the supplied `conflict-branch` into `main`.

2. You'll be met with a warning that `❌ Can't automatically merge.`, but fear not, continue below.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/c0ee1ff7-9131-4985-b730-05e6eacd9a57" width="75%">

3. Continue to create the new pull request.

4. Click the `open this in GitHub Desktop` link beside the greyed-out `Merge pull request` button.
	> This will switch your local repository to the `conflict-branch` branch.  
	>  To fix this merge conflict, **we must first merge `main` into the `conflict-branch`, so Git can see that only one branch has new changes**—rather than the two branches being simultaneously *ahead* and *behind* each other, we want only `conflict-branch` to be *ahead* of `main`.

5. Click the `Current branch: conflict-branch` button in the top bar.

6. Click the `Choose a branch to merge into conflict-branch` button at the bottom of the panel.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/67d25359-cc9d-4ecf-b15b-1745c9a5c7fe" width="75%">

7. Select `main`, and click `Create a merge commit`.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/1be06bf8-bb3c-4f8c-ad08-a1110810b897" width="75%">

8. Open the `foo/bar.txt` file **in a plain text editor like Notepad**.
	> ⚠ **Warning**  
	> Do not use Visual Studio Code, or any other editor with a merge editor—the point of this exercise is to show you the fundamentals.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/390809a6-05a3-42cd-9231-e41ba00db6e7" width="75%">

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
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/f9640626-6f70-4416-bfa4-4e4daa5f468c" width="75%">

11. To resolve this merge conflict, **all we need to do** is update the file such that there are no more 'magic characters', which again, are what Git uses to identify a conflicting region.

12. We know we need to weave these files together, to get three sequential blocks of 1–10, so simply go through the file to do this.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/33a31763-5ba8-465b-b059-885525953e1a" width="75%">

13. Once you have fixed the file, save the file and exit Notepad.

14. When you return to GitHub Desktop, you will see there are `No conflicts remaining`—brilliant!
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/5227bdf7-9d89-4285-8582-b2104a8f15f1" width="75%">

15. Click `Continue merge`, and push your changes to the origin (GitHub).

16. Complete the pull request and merge `conflict-branch` into `main`.

> :tada: **Congratulations!**  
> You have just fixed your first 'complex' merge conflict!  
> Remember to breathe, remember the fundamentals, and use the internet if you get stuck.

> ✨ Well done for making it to the end!  
> I give my personal guarantee that the effort you have put towards these tutorials will pay dividends during this course, and moving forward.  
> If there is still anything that is unclear, or that you think could be improved, please let me know!  
> \- [@JamesNZL](https://jamesnzl.xyz)
