# Brief Tutorial: Regular Expressions Involving Characters

(Note: This tutorial assumes you've read the previous tutorial on Regular Expressions Involving Number-ish Patterns)

Regular expressions are perfect for recognizing repeated character patterns. The classic example is a domain name. Here are some examples: foo.com, foo.net, foo.edu, foo.org, foo-bar.com, foo123.com, foo123bar.com. 

According to the internet standard (RFC 1123), a domain name must:

1. Start with a letter
2. Only contain letters, numbers, and dashes
3. End in .com, .net, .edu, .org, or other standard ending. For the purposes of discussion, we'll pretend the only valid endings are .com, .net, .edu, and .org

Let's create a regular expression to recognize domain names as a way of learning about regular expressions involving characters.

## Background: Limiting Characters

You can limit the range of characters you're looking for by putting those characters or ranges in between brackets, `[]`.

For example if you're only interested in the characters `A` through `F`, you can write this as: `[ABCDEF]` or `[A-F]`. 

(Note: In the latter, the dash means "through", so if you are actually looking for a dash, you need to escape the dash with a backslash, `\-`)

## Background: Multiple Valid Choices

Whenever you have multiple valid choices you put them in between `()` and separate them with a pipe, `|`. So if you're looking for the words: dog, cat, or bird in a file, the regular expression would be: `(dog|cat|bird)`


## Example: Recognizing Domain Names — Combining Limiting Characters and Multiple Valid Choices

Given this background, let's try to recognize a domain name, starting with a valid name, and then recognizing the ending — .com, .net, .edu, or .org:

* _Recognizing the Name Part_. If a name can contain one or more letters, numbers, and dashes, the regular expression for that is: `[A-Za-z0-9\-]+`.

 That's almost correct. That regular expression would catch names like foo, foo-bar, foo123, foo123bar. But it would also allow 123foo, which is not a valid name, because names need to start with a letter.

 Since names must start with at least one letter, the correct name recognizer is: 

 `[A-Za-z][A-Za-z0-9\-]*`

* _Recognizing the Ending Part_. If the only valid choices for an ending are: .com, .edu, .net, and .org, then the regular expression is: 

 `(.com|.edu|.net|.org)`

* _Putting it All Together_. Combining both parts 1 and 2, yields: 

 ```
 [A-Za-z][A-Za-z0-9\-]*(.com|.edu|.net|.org)
 ```

 And THAT is a regular expression that recognizes basic domain names.

## Example: Recognizing Complex Domain Names

_Wait a minute_, you're probably thinking. The above pattern finds one name and an ending, like `unm.edu`.  But we know domain names can be complex and include subdomains. For example, the Anderson School of Management at the University of New Mexico is `www.mgt.unm.edu`. How do we do this? Here's one way

* Take the valid name recognizer part from the previous example…

 `[A-Za-z][A-Za-z0-9\-]*`

* … and modify it to look for a dot at the end:

 `[A-Za-z][A-Za-z0-9\-]*\.`

 Note that I had to escape the dot with a `\` because the dot is a special character.  That regular expression will recognize subdomains like www. and mgt.

* Qualify this so it occurs zero or more times by putting it in `()` and follow the parentheses with `*`. Recall `*` means 0 or infinite times:

 `([A-Za-z][A-Za-z0-9\-]*\.)*`

* Put that in front of the regular expression for a domain name, and you have a complex domain name recognizer:

 ```
 ([A-Za-z][A-Za-z0-9\-]*\.)*[A-Za-z][A-Za-z0-9\-]*(.com|.edu|.net|.org)
 ```

* Bonus (Alternative 1)

 ```
 ([A-Za-z][A-Za-z0-9\-]*\.)+(com|edu|net|org)
 ```

* Bonus (Alternative 2: Only at boundaries)

 ```
 \b([A-Za-z][A-Za-z0-9\-]*\.)+(com|edu|net|org)\b
 ```

# Test your knowledge

* Write a regular expression to recognize e-mails
* Write a regular expression to recognize URLs
