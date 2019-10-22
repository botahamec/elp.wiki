## Commands

Elp has a grand total of three commands:

```bash
elp start <remote link>
```
Creates a local repository and pushes it to the remote repository linked. For example: `https://www.github.com/Botahamec/elp.git`. This requires that you've already created a **blank** Github repository. There'll be conflicts if there's a README or license in the GitHub repository that you don't have.

```bash
elp push <TITLE> -m <MESSAGE>
```
Creates a commit and pushes it using the specififed title and an optional message.

```bash
elp pull
```
Pulls from the origin. Simple enough.

## Examples

So you have a local repository, and you're ready to publish it on GitHub. How do you start? If you guessed, "elp start", then you are correct. Say, hypothetically, that your GitHub username is Botahamec and the name of your project is elp. Your command would look something like:
```bash
elp start https://github.com/Botahamec/elp.git
```
And that's all there is to it!

Oh noes! You found a bug. You now need to change the repo in order to fix it. You've made the changes locally, but now you need to upload them to GitHub. What do you do?
```bash
elp push "Fixed bug" -m "The -n option wasn't working because I was using the wrong variable. Oopsies."
```
Great! Now the bug is fixed.

Now one of the other contributors has made a great improvement to the application using some fancy APIs, and you need to copy the changes to your local repository. Hmm...
```bash
elp pull
```
Wow! That was so easy!