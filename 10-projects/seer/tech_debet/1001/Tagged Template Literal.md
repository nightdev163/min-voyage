### 技术债：Tagged Template（标签模板字符串）

```
sql`now()`
```

这里使用的是 JavaScript/TypeScript 的 **Tagged Template Literal（标签模板字符串）**语法。

普通模板字符串：

```
`now()`
```

而：

```
sql`now()`
```

表示把 `sql` 作为一个 **tag 函数**，处理后面的模板字符串。

---

#### 为什么 `sql("now()")` 不行？

因为 `sql` 的类型定义是：

```
export declare function sql<T>(
    strings: TemplateStringsArray,
    ...params: any[]
): SQL<T>;
```

它要求第一个参数是：

```
TemplateStringsArray
```

也就是 Tagged Template 语法传入的模板字符串数组。

所以：

```
sql`now()`
```

✅ 合法

而：

```
sql("now()")
```

❌ 类型不匹配

因为 `"now()"` 是普通的 `string`，不是 `TemplateStringsArray`。

---

#### 最简单的理解

```
sql`now()`
```

可以暂时理解成：

> **使用 `sql` 这个函数来处理模板字符串 `now()`。**

它和普通函数调用：

```
sql("now()")
```

是两种不同的 JavaScript 语法。

---

#### 这个语法以后还会经常看到

例如：

```
html`<div>Hello</div>`
css`color: red;`
sql`SELECT * FROM users`
```

它们都是同一种 **Tagged Template Literal** 语法。

**技术债笔记建议就记到这里。** 不需要现在继续研究 `TemplateStringsArray` 的内部结构、tag 函数实际参数展开机制等。
