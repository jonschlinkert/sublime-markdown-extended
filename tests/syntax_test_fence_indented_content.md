<!-- SYNTAX TEST "Packages/Markdown Extended/Syntaxes/Markdown Extended.sublime-syntax" -->

```python
def f():
    """Example:

    ```
<!-- <- markup.raw.block.fenced.markdown source.python -->
<!--^^^^^ - punctuation.definition.fenced.markdown -->
    x = 1
<!-- <- markup.raw.block.fenced.markdown source.python -->
    ```
    """
```
<!-- <- punctuation.definition.fenced.markdown -->

after python block
<!-- <- - markup.raw.block.fenced.markdown -->
