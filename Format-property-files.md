When using Java Property files, you may tag your entry with
“[tag]." if a key does not have a tag, it will be considered a default, and always be available

Example:

```INI
somedb.username=default username
@production.somedb.username=username in production
@systest.somedb.username=username in system test
```