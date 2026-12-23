---
title: Leetup - LeetCode in the comfort of your own IDE
date: 2026-12-23
tags:
    - go
    - php
    - javascript
    - mysql
categories:
    - EN
---

I like solving LeetCode problems, but I don't like doing it in a browser tab. So I built [Leetup](https://github.com/iliayatsenko/leetup), a small pet project that brings LeetCode problems into my own editor, with tests, a debugger and a grain of AI.
<!-- more -->

### Why

Seasoned developers prefer to write and debug code in the environment they are used to. It may be a boring JetBrains IDE, or a complex setup of Vim and a terminal, tied together with custom configs and scripts.

LeetCode has a huge collection of programming problems, but its online editor is not a convenient place to solve them. And some features, like the debugger, are paid.

### What it is

Leetup is nothing more than a set of scripts. They download problem descriptions, set up the scaffolding for a given programming language, and run tests and debug sessions. You can also connect your AI provider to generate tests and hints, and to review your solutions.

### How to use it

Everything runs in Docker. Clone the [repository](https://github.com/iliayatsenko/leetup) and start the containers:

```bash
docker compose up -d
```

After that, you can run commands like this:

```bash
docker exec leetup <command> <arguments...>
```

#### `setup <language> <problem link or slug>`

Prepares everything you need to start solving a problem. The language is one of `go`, `php`, `js` or `sql`. For example:

```bash
docker exec leetup setup go longest-palindrome
```

This creates a folder called `409-longest-palindrome-GO` (problem number, slug and language) with a few helper scripts and these files:

- `problem.md` - the problem's description
- `solution.go` - the solution file with basic scaffolding, this is where you write your code
- `solution_test.go` - basic tests, generated from the "Examples" section of the description if AI is configured (see below)
- `hints/` - hints from LeetCode, if there are any, each in its own file

If you run `setup` again for the same problem, your solution and tests are not overwritten.

#### `check <problem folder>`

Runs the problem's tests:

```bash
docker exec leetup check 409-longest-palindrome-GO
```

If they pass, copy your solution to LeetCode and submit it. It often won't be accepted the first time, because the local tests may be incomplete. LeetCode will show you which case failed. Add that case to your tests, fix the solution and run `check` again.

#### `debug <problem folder>`

Starts a debug session and waits for your editor to connect. You will need to add a debug configuration to your editor first. For VS Code, there is an example `launch.json` file in the repository.

#### `hints <problem folder>`

Asks AI for more hints on how to solve the problem. If there are already some hints from LeetCode, AI adds new ones on top of them. Use it when you're stuck.

#### `installdeps <problem folder>`

Installs the dependencies of your solution, if it has any. Declare them first, in the usual way for the language: for PHP, add a line to `composer.json`; for JavaScript, add it to `package.json`; for Go, just add an import to the solution file.

#### `review <problem folder>`

Asks AI to review your solution. You get feedback on its correctness, performance and so on.

### AI functions

The project contains AI skills for generating tests, hints and reviews. There are two ways to use them:

- **Through the scripts.** By default, they call AI via [opencode](https://opencode.ai/). To make it work, copy `opencode.jsonc.dist` to `opencode.jsonc` and replace the placeholders with your AI provider's credentials.
- **Through your own agent** (Claude Code, Codex, etc.). Just ask it to generate tests for a problem or to review your solution. It should pick up the skills automatically.

AI is optional. Without it, you can still download problems, run tests and debug, but you will have to write the tests yourself.

### Supported languages

Currently, Leetup supports Go, PHP, JavaScript and MySQL. The repository has examples of what a problem's folder looks like for each of them.

MySQL problems work a bit differently. `setup` loads the problem's tables into a local database, and you compare the result of your query with the expected one by eye. So `check`, `debug` and `installdeps` are not available for them.

If your language is not on the list, there is also a skill that helps your agent add support for it.

### Try it

Leetup won't solve the problems for you, and that's the point. It just takes care of the boring part, so you can open your favorite editor and get straight to thinking.

The code is on GitHub: [iliayatsenko/leetup](https://github.com/iliayatsenko/leetup). Give it a try, and if something breaks or your favorite language is missing, issues and pull requests are welcome.

And a big thank you to [alfaarghya/alfa-leetcode-api](https://github.com/alfaarghya/alfa-leetcode-api), the unofficial LeetCode API that Leetup relies on.
