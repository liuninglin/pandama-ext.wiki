---
description: Commit messages matter.
---

# Commit Message Guideline

### Commit Message Format

Each commit message only consists of a type and a subject, the detailed description should be put into your pull request description. Commit messages should keep short, simple, and human-readable.

```
<type>: <subject>
```

### Type

Must be one of the following:

* **build**: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)&#x20;
* **ci**: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)&#x20;
* **docs**: Documentation only changes&#x20;
* **feat**: A new feature&#x20;
* **fix**: A bug fix&#x20;
* **perf**: A code change that improves performance&#x20;
* **refactor**: A code change that neither fixes a bug nor adds a feature&#x20;
* **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)&#x20;
* **test**: Adding missing tests or correcting existing tests

### Subject

The subject contains a succinct description of the change:

* use the imperative, present tense: "change" not "changed" nor "changes"&#x20;
* don't capitalize the first letter&#x20;
* no dot (.) at the end

### References

This guideline was created based on the Angular convention.

* \[1]: [https://www.conventionalcommits.org/en/v1.0.0/](https://www.conventionalcommits.org/en/v1.0.0/)
* \[2]: [https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)
