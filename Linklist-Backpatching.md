# Basic Grammar

![Backpatching Grammar](https://github.com/user-attachments/assets/8ed38b06-2262-410b-8bb9-2285ea2b1291)

## Linklist

### Who Will Have These Attr?

First to know, **all symbol that has a `.truelist` or `.falselist` attributes must be a boolean-like element**.

- `E -> a > b` will have `.truelist` and `.falselist`
- `E -> true` will only have `.truelist`

### What Stored Inside Linklist?

To be simple, **it’s a list of TAC index**. We already said an element has such attribute must be a boolean-like element, then **it would eventually be evaluated into `true` or `false`** at some point during the program running process, then:

- `.truelist`: When program reach any index contained in `E.truelist`, it could promise `E` is evaluated to `true`.
- `.falselist`: Similar to `.truelist` but promise `E` is evaluated to `false`.


> For example, if we know in a Parse Tree Node `E` has `.truelist=[2,5]` and `.falselist=[3]`, then we essentially know:
> 
> - If program reach 2nd or 5th line of TAC, then at that point, the boolean element that `E` represent must be true. 
> - If program reach 3rd line of TAC, then the boolean element of `E` represent must be `false`.

## Boolean Grammar Design

Note that when dealing with `E -> E1 and M E2` and `E -> E1 or M E2`, the non-terminal **`M` is actually redundant in the level of Context Free Grammar**.

However, we still need it if we want to achieve short circuit effect, we **need to perform backpatching for `E1.truelist` or `E1.falselist` (determined by `op`) just at the same time when `M` is getting processed in the tree**. Checkout the image below:

![Backpatching parse example](https://github.com/user-attachments/assets/2926da36-2425-4ba2-aa3f-7892789b79a9)


