# Get commits where GenAI tool is used

Extract commits where *Assisted-by* field are defined in commit body.

```shell
git log --grep='Assisted-by' --pretty=format:'%H %s%n%b'
```

or also
```shell
git log --pretty=format:"%H%n%s%n%b" | grep -A 10 -E 'Assisted-by'
```

# Get commits where issues have been suggested by external people (e.g. feature requests)

Extract commits where *Suggested-by* field are defined in commit body.

```shell
git log --grep='Suggested-by' --pretty=format:'%H %s%n%b'
```

or also
```shell
git log --pretty=format:"%H%n%s%n%b" | grep -A 10 -E 'Suggested-by'
```

# Get commits where issues have been reported by external people (e.g. bugs)

Extract commits where *Reported-by* field are defined in commit body.

```shell
git log --grep='Reported-by' --pretty=format:'%H %s%n%b'
```

or also
```shell
git log --pretty=format:"%H%n%s%n%b" | grep -A 10 -E 'Reported-by'
```

# Count commits by authors

```shell
git shortlog -s -n
```

# Count commits by committers

```shell
git shortlog -s -n --committer
```