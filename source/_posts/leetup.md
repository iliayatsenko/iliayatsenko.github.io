---
title: Leetup - leetcode in a comfort of your own IDE
date: 2026-10-25
tags:
    - go
    - php
    - javascript
    - mysql
categories:
    - EN
---

My pet-project for setting up leetcode workspace on local computer. 
<!-- more -->

### Why

Seasoned developers prefer to write and debug code in the personalized program environments they are used to. It may be a boring Jetbrains IDE or a complex setup of Vim, terminal, tied up with custom configs and scripts. 
Leetcode provides a huge corpus of programming tasks, but is not convenient to solve them in their online editor. And some features, like debug, are paid. Meet leetup - leetcode local setup. With a grain of AI, of course :)

### What it is

Leetup is a small pet project for solving leetcode tasks (they call it "problems") locally. It is nothing more than a set of scripts for pulling problem descriptions, setting up all the scaffolding in given programming language, running tests and debug sessions. It also allows to integrate your AI provider to automatically generate tests and hints for problems, and to get a reviews on your solutions.

### How to use it

All scripts run in docker, run `docker compose up -d` to start containers.
After that you can run commands using `docker exec leetup <command name> <arguments...>`.

There are such commands:

1) `setup <programming language> <problem link or slug>` - downloads problem's description, saves it as markdown file, prepares solution file and test file, with basic scaffolding in given language (provided by leetup) and, if AI integration is configured (see later), generates basic tests set, based on "Examples" section of problem's description. All files are put in a new folder called "<problem-slug>-<programming language>". If folder already exists and contains files, existing files are not overwritten. Example: `docker compose leetup setup go longest-palindrome` will create a folder longest-palindrome-GO with files problem.md, solution.go and solution_test.go. If leetcode provides some hints for a problem, they will be put as separate markdown files in the hints subfolder. After running this command you can start solving problem in the solution file. 

2) `check <problem-folder-name>` - runs problem's tests. If they pass, you can copy-paste your solution to leetcode. But usually solution does not pass at first time, because tests set may be incomplete. Leetcode will report which case failed, and you will need to add this case to your tests manually. Then fix your solution and run `check` again. Example: `docker exec leetup check longest-palindrome-GO`.

3) `debug <problem-folder-name>` - runs debug session. For debug to work you will need to add needed configuration to your editor. There is an example launch.json file for VS Code, for example. 

4) `hints <problem-folder-name>` - asks AI to generate more hints about how to solve the problem. If there are some hints from leetcode already, AI will add more on top of them. Use this command when you're stuck.

4) `installdeps <problem-folder-name>` - downloads and installs required dependencies (if any) of a problem solution. Dependencies should be previously declared in the solution folder. For declaration, use common practices applied to given language: e.g. for PHP add a line to composer.json file, and for Go - just add an import to the solution file.

5) `review <problem-folder-name>` - runs AI review of the solution. Provides feedback about its correctness, optimization, etc.

### AI functions

Project contains skills for AI to generate tests, hints, and reviews. By default, scripts call AI functions via [opencode](https://opencode.ai/), and for it to work you need to configure credentials of AI provider in the `.opencode.jsonc` file (create it by copying `.opencode.jconc.dist` and setting your own values in place of placeholders). But it is also possible to just use your local agent harness (claude, codex, etc): just ask it to generate tests for a given problem, or to review your solution - it should pick up the skills automatically. 

### Supported languages

Currently, it supports PHP, Go, Javascript and MySQL, but there is also a skill for your agent for adding support for other languages. In the repository you can see an examples of how the problem's folder looks for each language.

---

This project relies on [alfaarghya/alfa-leetcode-api](https://github.com/alfaarghya/alfa-leetcode-api) - an unofficial Leetcode API.
