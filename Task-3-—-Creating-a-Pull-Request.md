# Task 3 — Creating a Pull Request

We've created a to-do, and now made the change—but, our name still isn't in the [`README`](../)!

That's because our change is still on a different branch, and needs to be *merged* into `main`.

1. Navigate to the Pull Requests dashboard by clicking the `Pull requests` button in the top navigation bar.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/2acd8d2f-3de7-40a3-ba3d-07a441a69487" width="75%">

2. Click the `New pull request` button in the top right.

3. Choose `readme-name` as the comparison branch.
	> 💡 **Note**  
	> You will now be shown a preview of all the differences between the two branches.  
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/0a86281b-9e91-46f3-a701-5495be2de2b2" width="75%">

4. Click the `Create pull request` button.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/69afb571-949b-4cd0-96a5-82c424b310b6" width="75%">

5. Add the following to the comment box:
	```md
	Closes #1.
	```
	> This will *link* the issue to the pull request.  
	> This means that when the pull request is merged, the issue will be automatically closed for you!

6. Assign yourself to the pull request, and select the `documentation` label.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/aab6d000-bb91-4da2-aa1a-9f293061343b" width="75%">

7. Click `Create pull request`.

> 💡**Note**  
> Notice that the `#1` in our commit message has been auto-linked with our issue!
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/892c16ac-c556-4200-9514-7a828d001030" width="75%">
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/36176c46-bc26-4169-a0bc-2f72d0ef7c0c" width="75%">

> 🎉 **Congratulations!**  
> You have just created your first pull request!
