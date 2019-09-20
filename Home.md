Welcome to the materials wiki!

## 教材の構成についてのメモ

同じジャンルの教材を追加するときに、チャプターやセクションという単位のファイル名で管理すると、再度振り分けをしなくてはいけなくなって面倒。

そこで、教材のファイル名は、追加するごとに `ex1-titlename.md`、 `ex2-titlename.md` などとネーミングする。

例）

ex1-markdown.md  
ex2-github-flow.md  
ex3-github-issues.md  
ex4-go-basics1.md  
ex5-go-basics2.md  
ex6-go-basics3.md  
ex7-github-labels.md  

上記のように追加したとして、これらをジャンル別に管理する場合は、単にリンクで管理する。

例）

基礎の基礎、まずはここから始めます。

- [1. Markdown](./ex/ex1-markdown.md)
- [2. GitHub Flow](./ex/ex2-github-flow.md)
- [3. GitHub Labels](./ex/ex7-github-labels.md)

Go言語の基本を理解しましょう。

- [1. Go Basics1](.ex/ex4-go-basics1.md)
- [2. Go Basics2](.ex/ex4-go-basics2.md)

しかし、リンク名に番号をつけると、やはり変更が必要。
番号をつけなくとも並び替えがしたい場合は変更が必要（これは仕方ないか。。）
