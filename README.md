# Reflection: Branch, Commit, Merge!

## Overview

During this SBA, I was able to gain and apply skills that I've learned while studying Version Control in this real-world simulation.

## Challenges I Faced: Understanding Git Branching

When I cloned the empty repo from GitHub, I made a feature branch before creating a main first. When trying to ```git checkout main```, I got a fatal error: 'main' did not match any file(s). I realized that ```main``` didn't exist. So, I created a main branch ```git checkout -b main```. When checking my commit logs I got confused on if my main branch I created or the feature branch I created first was the main. This helped me understand how Git handles branches in an empty repo. Also the importance of ```git init``` creating a main branch first before feature branches.



## My Process

- Cloned empty GitHub repo
- Created the main branch: ```git checkout -b main```
- Added an HTML boilerplate file to the main branch. 
- Created feature/header branch: ```git checkout -b feature/header```, added a header section, and committed changes.
- Created feature/footer branch: ```git checkout -b feature/footer```, added a footer section, and committed changes.
- Simulated a merge conflict by modifying the footer in both branches.
- Resolved the conflict manually by reviewing changes, removing conflict markers, and
    committing the final version.

- Push final version to the remote repository.


