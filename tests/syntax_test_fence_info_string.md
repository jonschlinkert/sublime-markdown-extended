<!-- SYNTAX TEST "Packages/Markdown Extended/Syntaxes/Markdown Extended.sublime-syntax" -->

```python title="example.py"
<!-- <- punctuation.definition.fenced.markdown -->
<!-- ^^^^ variable.language.fenced.markdown -->
x = 1
<!-- <- markup.raw.block.fenced.markdown source.python -->
```
<!-- <- punctuation.definition.fenced.markdown -->

after block
<!-- <- - markup.raw.block.fenced.markdown -->

```js {1,3}
<!-- <- punctuation.definition.fenced.markdown -->
const a = 1;
<!-- <- markup.raw.block.fenced.markdown source.js -->
```
<!-- <- punctuation.definition.fenced.markdown -->

after block
<!-- <- - markup.raw.block.fenced.markdown -->

~~~bash hl_lines="2"
<!-- <- punctuation.definition.fenced.markdown -->
echo hi
<!-- <- markup.raw.block.fenced.markdown source.shell -->
~~~
<!-- <- punctuation.definition.fenced.markdown -->

after block
<!-- <- - markup.raw.block.fenced.markdown -->

```python:example.py
<!-- <- punctuation.definition.fenced.markdown -->
x = 1
<!-- <- markup.raw.block.fenced.markdown source.python -->
```
<!-- <- punctuation.definition.fenced.markdown -->

after block
<!-- <- - markup.raw.block.fenced.markdown -->

{% highlight python linenos %}
<!-- <- punctuation.definition.fenced.markdown -->
<!--                ^^^^^^^^^^ punctuation.definition.fenced.markdown -->
x = 1
<!-- <- markup.raw.block.fenced.markdown source.python -->
{% endhighlight %}
<!-- <- punctuation.definition.fenced.markdown -->

after block
<!-- <- - markup.raw.block.fenced.markdown -->

{% highlight python hl_lines="1 2" %}
<!-- <- punctuation.definition.fenced.markdown -->
x = 1
<!-- <- markup.raw.block.fenced.markdown source.python -->
{% endhighlight %}
<!-- <- punctuation.definition.fenced.markdown -->

after block
<!-- <- - markup.raw.block.fenced.markdown -->

```pythonic
<!-- <- punctuation.definition.fenced.markdown -->
x = 1
<!-- <- markup.raw.block.fenced.markdown - source.python -->
```
<!-- <- punctuation.definition.fenced.markdown -->

after block
<!-- <- - markup.raw.block.fenced.markdown -->

```c++
<!-- <- punctuation.definition.fenced.markdown -->
int x;
<!-- <- markup.raw.block.fenced.markdown -->
```
<!-- <- punctuation.definition.fenced.markdown -->

after block
<!-- <- - markup.raw.block.fenced.markdown -->

```foo-bar baz
<!-- <- punctuation.definition.fenced.markdown -->
text
<!-- <- markup.raw.block.fenced.markdown -->
```
<!-- <- punctuation.definition.fenced.markdown -->

after block
<!-- <- - markup.raw.block.fenced.markdown -->

```code``` at the start of a line is inline code
<!-- <- - markup.raw.block.fenced.markdown -->
next line
<!-- <- - markup.raw.block.fenced.markdown -->
