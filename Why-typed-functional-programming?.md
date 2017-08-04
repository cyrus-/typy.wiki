Most popular programming languages provide rich support for imperative programming, but rather limited support for functional programming. In other words, there is a rich language of imperative commands but a limited language of pure mathematical expressions. Consequently, programmers end up working primarily with imperative data structures -- data structures that are mutated in-place via the command language. This is notoriously tricky, because the effect that a command will have depends on the state of memory.

Many of us in the language design community are convinced that this is totally backwards -- that we should be working mostly with pure expressions, and only issuing imperative commands at the "edges" of a program, or when there is a significant performance benefit to using an imperative implementation of an interface. Unfortunately, mainstream programming languages like Python have been reluctant to introduce a richer language of pure expressions. Languages like OCaml and Haskell do support typed FP quite well, but they remain far behind in terms of library support and social inertia. These things turn out to be pretty important in practice. Consider the following totally-not-made-up quotes:

## What others have to say
Here, I'll gather what people have written in response to questions like "why FP?" and "why typed FP?".

 * https://purelyfunctional.tv/article/why-functional-programming/
 * https://www.quora.com/How-can-I-show-or-explain-some-practical-advantages-of-functional-programming-to-someone-whos-worked-as-a-developer-20-years-ago/answer/Bartosz-Milewski?share=6e00e3d1
 * http://www.tweag.io/posts/2017-08-01-chak-joins-tweag.html
