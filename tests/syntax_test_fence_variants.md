<!-- SYNTAX TEST "Packages/Markdown Extended/Syntaxes/Markdown Extended.sublime-syntax" -->

```jade
div(class="not installed
```
<!-- <- punctuation.definition.fenced.markdown -->

after jade block
<!-- <- - markup.raw.block.fenced.markdown -->

~~~python
Does not close
~~~
<!-- <- punctuation.definition.fenced.markdown -->

after tilde block
<!-- <- - markup.raw.block.fenced.markdown -->

````python
Does not close
````
<!-- <- punctuation.definition.fenced.markdown -->

after four-backtick block
<!-- <- - markup.raw.block.fenced.markdown -->
