<!-- SYNTAX TEST "Packages/Markdown Extended/Syntaxes/Markdown Extended.sublime-syntax" -->

```python
<!-- <- markup.raw.block.fenced.markdown punctuation.definition.fenced.markdown -->
<!-- ^ markup.raw.block.fenced.markdown variable.language.fenced.markdown -->
def greet(name):
<!-- <- markup.raw.block.fenced.markdown source.python keyword -->
    return name
```

```javascript
const total = add(1, 2);
<!-- <- markup.raw.block.fenced.markdown source.js -->
<!--  ^^^^^ markup.raw.block.fenced.markdown source.js variable -->
```

{% highlight python %}
<!-- <- punctuation.definition.fenced.markdown -->
x = foo(1,
<!-- <- source.python -->
{% endhighlight %}
<!-- <- punctuation.definition.fenced.markdown -->

after jekyll block
<!-- <- - markup.raw.block.fenced.markdown -->
