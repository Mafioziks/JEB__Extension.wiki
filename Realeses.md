## Release creation

Extension bundling is semi-automated at current moment. On creating tag new extension bundling workflow is executed to bundle extension with provided extension number. Afterwards jar file can be downloaded and on creating release from tag, can add jar file so users can find file at release page.

### TODO

- Move building of extension in sub-workflow
- Create task run on creation of release
- Add jar file generated on release creation to be added to release description automatically
- Optimize Rodin platform resource download - store in cache or find other way so no need to download on each workflow run