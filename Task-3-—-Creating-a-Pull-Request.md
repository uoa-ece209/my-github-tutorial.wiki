# Task 3 — Creating a Pull Request

We've created a to-do, and now made the change—but, our name still isn't in the [`README`](../)!

That's because our change is still on a different branch, and needs to be *merged* into `main`.

1. Navigate to the Pull Requests dashboard by clicking the `Pull requests` button in the top navigation bar.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/62add918-327e-4022-a167-93c64bf4bd45" width="75%">

2. Click the `New pull request` button in the top right.

3. Choose `readme-name` as the comparison branch.
	> 💡 **Note**  
	> You will now be shown a preview of all the differences between the two branches.  

<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/d8c6adf7-d51b-482a-9a52-2196ad74141f" width="75%">

4. Click the `Create pull request` button.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/018d725c-2e87-4e29-b1f4-d3624621e394" width="75%">

5. Add the following to the comment box:
	```md
	Closes #1.
	```
	> This will *link* the issue to the pull request.  
	> This means that when the pull request is merged, the issue will be automatically closed for you!

6. Assign yourself to the pull request, and select the `documentation` label.
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/892498b3-3e97-495e-b4a3-f8abe227272d" width="75%">

7. Click `Create pull request`.

> 💡**Note**  
> Notice that the `#1` in our commit message has been auto-linked with our issue!
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/f8111a4b-9da7-4596-b866-c3e13dee65a7" width="75%">
<img src="https://github.com/uoa-ece209/my-github-tutorial/assets/44986932/f96b22dc-e49c-47ec-b906-8a8fef96f055" width="75%">

> 🎉 **Congratulations!**  
> You have just created your first pull request!
