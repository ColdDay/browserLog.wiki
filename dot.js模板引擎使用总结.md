# dot.js使用总结

* 使用逻辑判断时，注意空格，比如if判断`{{?}}`，如果在?前面加一个空格`{{ ?}}`，这样就会语法错误
* 在dot模板中可以使用js，比如`{{= parseInt(1.2)}}`
> #### 遍历语法，带索引
<pre><code>
{{~it.list :item:index}}
    <p class="misic">{{=item.name}}</p>
{{~}}
</code></pre>

> #### if else
<pre><code>
{{? it.type == 'loading'}}
  your-code
{{??}}
  your-other-code
{{?}}
</code></pre>