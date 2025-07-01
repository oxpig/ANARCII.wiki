### Completing a pull request



### Bump my version

Follows changes being made, tests passing, a successfully approved pull request to main. 

The following is then done on main.

```bash
bump-my-version bump {major|minor|patch}
git push --follow-tags
```

An example patch would be:
```bash
bump-my-version bump patch
git push --follow-tags
```


### Pip


### Conda