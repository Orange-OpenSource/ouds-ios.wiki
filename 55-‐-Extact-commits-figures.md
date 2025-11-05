# Get commits where GenAI tool is used

Extract commits where *Assisted-by* field are defined in commit body.

```shell
git log --pretty=format:"%H%n%s%n%b" | grep -A 10 -E 'Assisted-by'
```

# Get commits where issues have been suggested by external people

Extract commits where *Suggested-by* field are defined in commit body.

```shell
git log --pretty=format:"%H%n%s%n%b" | grep -A 10 -E 'Suggested-by'
```

# Count commits by authors

```shell
git shortlog -s -n
```