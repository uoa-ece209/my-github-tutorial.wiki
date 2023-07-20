Lets get started on Issue #1—we need to add our name to the `README.md` file!

# What are branches?

We will do this creating a new *branch*.

- Each branch can be thought of a chronological chain of commits.
- The `main` branch is the default/primary branch, and *should always be in a verified, fully-tested state*.
- You can create other branches for *development* to take place.
- Once your *development* (or *feature*) branches are finalised, tested, and ready to be added into main, the two branches can be *merged*.
- When you create a new branch `new-branch` from an existing branch `existing-branch`, the files and commit history of `existing-branch` will be *duplicated*—ie `new-branch` is *taken off* `existing-branch`. They are, for all intents and purposes, identical, until a new commit is made to either branch.
- Commits made to any branch will appear only on that branch, until the changed branch is merged into another.

For some further reading with visual examples:
- [About branches - GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches)
- [Git Branch | Atlassian Git Tutorial](https://www.atlassian.com/git/tutorials/using-branches)

> 💡 **Note**   
> Another *outstanding* resource to help you learn branches can be found at [Learn Git Branching](https://learngitbranching.js.org/).

# Typical Workflow

Branches are *incredibly powerful*, but, equally, can be incredibly *complex*.

For your project, a simple branching approach like the one outlined below should suffice, and be relatively safe:

1. Begin on `main`.
2. For each new piece of work (new feature, bug fix, schematic change, etc) create a new branch **off `main`**.
3. Once that piece of work has been completed, tested, and reviewed, merge it back into `main` with a Pull Request.

- Try to keep the pieces of work small enough that you can regularly merge back into `main`.
- Whenever someone new wants to contribute to that piece of work, they should switch to that branch, `pull`, then `push` their work once they are done.

> 💡 **Note**  
> Altium files are *binary* files rather than *text* files, meaning Git cannot easily track changes (at least not in a human-readable manner).
> For your PCB work in Altium, you should maintain a single Altium-specific branch until the design is complete.

# Creating a Branch

Right, so let's discuss how you actually *create* a branch.

Fortunately, GitHub Desktop makes this extremely easy.

1. Follow the same steps as for `my-git-tutorial` to clone this repository to your local machine.

2. Once cloned, click the `Current branch: main` button in the top bar.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/3c0dbcba-b8cc-465b-934c-8ece3471a238" width="75%">

3. Click `New branch`.

4. Name the new branch with `readme-name`.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/6fa9db2f-3547-46d4-83c7-d07ffa4b69e5" width="75%">

5. Click `Create branch`.

6. Observe that the `Current branch` is now shown as `readme-name`.

7. Open the `README.md` file in your preferred text editor.

8. Make the following change:
	```diff
	- # My GitHub Tutorial
	+ # My GitHub Tutorial: [your name]
	```

9. Use GitHub Desktop to commit the changes as `Add name to README (#1)`.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/e0850099-d2a2-4a53-8dfa-a51911856b5a" width="75%">

10. Click the `Current branch` button again, and switch to `main`.

11. Click the `History` button in the left sidebar.
	> 💡 **Note**  
	> Notice that your most recent commit does not exist on the `main` branch yet, as it has not been merged!

12. Return to the `readme-name` branch.

13. `Publish branch` to GitHub.

> 🎉 **Congratulations!**  
> You have just created your first branch!
