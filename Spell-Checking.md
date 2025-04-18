Follow these instructions to perform spell checking on the TDM application.

1. From your development environment, open a terminal on the root directory
1. Run ```npm run spellcheck```
1. If there is any output, you should create a feature branch to make the changes below.
1. The output will show one line for each candidate misspelling. Look at each line and study the referenced line of code.
  * If it is an actual misspelling, fix the spelling in the code.
  * If it is a non-word that is part of the TDM vernacular, add it to the project-words.txt file.
  * If it is a string in code that doesn't appear in the UI, for example client-side routing paths, that are following a convention that the spell checker doesn't recognize, also add it to the project-words.txt file.
5. Repeat the above steps until you can run ```npm run spellcheck``` and produce no findings.
6. Create a PR with these changes and push the PR to github.