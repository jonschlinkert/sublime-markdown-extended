<!-- SYNTAX TEST "Packages/Markdown Extended/Syntaxes/Markdown Extended.sublime-syntax" -->

Text ending in a fence ```python
<!--                   ^^^ - punctuation.definition.fenced.markdown -->
next line is still text
<!-- <- - markup.raw.block.fenced.markdown -->

  Indented text ending in a fence ```python
<!--                              ^^^ - punctuation.definition.fenced.markdown -->
<!--       ^^^^ - markup.raw.block.fenced.markdown -->
next line is still text
<!-- <- - markup.raw.block.fenced.markdown -->

  Indented text ending in a bare fence ```
<!--                                   ^^^ - punctuation.definition.fenced.markdown -->
<!--       ^^^^ - markup.raw.block.fenced.markdown -->
next line is still text
<!-- <- - markup.raw.block.fenced.markdown -->

  Indented text ending in a tag {% highlight python %}
<!--                            ^^ - punctuation.definition.fenced.markdown -->
<!--       ^^^^ - markup.raw.block.fenced.markdown -->
next line is still text
<!-- <- - markup.raw.block.fenced.markdown -->

   ```python
<!-- ^ punctuation.definition.fenced.markdown -->
<!--  ^^^^^^ variable.language.fenced.markdown -->
x = 1
<!-- <- source.python -->
   ```
<!-- ^ punctuation.definition.fenced.markdown -->

after indented fence
<!-- <- - markup.raw.block.fenced.markdown -->
