# Interviewer Guide

This document is to guide you as the interviewer.


### Types of Assessments

There are few types of assessments so the interviewee can choose the one that they are most comfortable with. Do not worry if you are not familiar with the technology stack, there are guides to help you through the process.

1. Backend Node JS
  - Has questions for beginner to advanced levels.
2. Backend Java
  - Has questions for beginner to advanced levels.
3. Frontend React (Next.js)
  - Has questions for beginner to advanced levels.
4. System Design
  - Questions are more difficult and are meant for candidates with more experience. Only allow this option if you are confident that the candidate has the experience to tackle these questions.
5. Backend Flask
  - Has questions for beginner to advanced levels. Due to time constraint, focus more on candidate's thought process rather than being able to run the code they write

### Preparation (~30-60 minutes once)

Each of these will have a separate `README.md` file that will guide you through the process. In this branch those `README.md` files have much more information than the one in the `main` branch which is meant for the interviewee.
You only need to go over the interviewer's guide once for each type of assessment and you are good to go.

However, if you want, you can clone and checkout the `soln` branch locally to always have the solutions available to you while interviewing.

📍 in the readme file you will see blurbs like this:

> *⭐ Interviewer Note:*

These are notes for you as the interviewer. They are not meant to be shared with the interviewee.
Addtionally, the codebase will either have solution comments or an implementation you can refer. Again, these are not meant to be shared with the interviewee.



### Setup for the Interview (~2-5 minutes per interview)

This is to setup the environment for the interview. You can do this before the interview starts.

- We will be using the `main` branch for the interview.We have configured a Codespace for you to use. Click on the `Code` button and select `Codespaces`.
  - If you have created a Codespace before, you can select codespaces from the list.
  - Select the three dots `...` and select `New with options`. Select the `main` branch and click on `Create Codespace`. This ensure the branch is right and the environment is setup correctly.
- Make sure you undo all the changes that you have made to the codebase. You can do this by running `git checkout .` in the terminal.
- Once the Codespace is ready, you can share the link with the interviewee. On the bottom left of the screen, there is a `Live Share` button. Click on it and share the link with the interviewee.
- When the interviewee joins, you have to accept them to join the session. On the bottom right of the screen, there is a notification that you have to accept. Make sure to give the `read and write` permissions to the interviewee.


### Process

1. For the assessment you can go through the readme of the chosen assessment type together.
2. Based on the interviewee's experience level, you can choose the questions that you want to ask. (Guide on which questions to ask should be in your `soln` branch)

Notes:
- If the interviewee is stuck, you can give them hints to help them along.
- Goal is to see how they think and solve problems, not to see if they can get the right answer.
- If the interviewee is struggling, you can come up with a simpler problem to solve.
- If the live-share session is not working well, you can use your local environment and share your screen with the interviewee.
- Make sure to give a heads up when there's 5 minutes left. (Please don't phrase it as "you have 5 minutes left", instead say "le's start wrapping up")

### After the Assessment

- Continue with the interview as planned.
- Make sure to take notes on how the interviewee did.
- If their level was mismatched, make sure to note that down so we can update their level in the system.
- Important: Make sure to Stop the Codeshare session when you are done. You can do this by clicking on the `Live Share` button on the bottom left and selecting `End Collaboration Session`.
  - Then same place you created the codespace, click on the three dots `...` and select `Stop Codespace`. This will stop the codespace and free up resources.
