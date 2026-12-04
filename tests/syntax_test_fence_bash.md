<!-- SYNTAX TEST "Packages/Markdown Extended/Syntaxes/Markdown Extended.sublime-syntax" -->

```bash
This works fine
```
<!-- <- punctuation.definition.fenced.markdown -->

after bash block
<!-- <- - markup.raw.block.fenced.markdown -->
<!-- <- - source.shell -->

```bash
cat <<EOF
unterminated heredoc
```
<!-- <- punctuation.definition.fenced.markdown -->

after bash block
<!-- <- - markup.raw.block.fenced.markdown -->
<!-- <- - source.shell -->

