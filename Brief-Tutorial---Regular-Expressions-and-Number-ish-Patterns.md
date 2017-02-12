# Brief Tutorial: Regular Expressions

Here's the problem. We're all familiar with finding specific words and phrases (collectively, "strings") in files. You simply use your editor's find function — in word, for example, the keyboard shortcut is ctrl-F — and type in the string you're trying to locate. 

But what if you're trying to find a general category of strings, for example, all phone numbers in a file. Sure you can find a specific phone number, but what about phone numbers in general?

The answer is you can't unless your editor supports specifying _the pattern_ for phone numbers. This is where **regular expressions** are useful.

## Mental Model for Regular Expressions

Think of:

* _regular expressions_ (plural) as a language for finding string patterns. And a 
* _regular expression_ (singular) as a pattern in that language 

## General Procedure for Writing a Regular Expression: Fixed Length Pattern

Suppose you want to find all the phone numbers in a file.  You have to specify the pattern. There are many patterns for phone numbers, but let's pretend phone numbers all have the pattern (###) ###-####. Examples include (505) 555-6471 and (505) 555-1234. The steps are:

1. **Write out a specific example** → `(505) 555-1234`

2. **Replace specifics with regular expression markers** → `(\d\d\d) \d\d\d-\d\d\d\d`. 

 Note: The `\d` is a marker for a digit 

3. **Escape any special characters** → `\(\d\d\d\) \d\d\d-\d\d\d\d`. 

 Note: parentheses have a special meaning in regular expressions—they're used to group patterns. So if you want to actually find a parentheses, you have to do what's known as "escaping the character". This means, put a backslash in front of the special character. In our case, the left parentheses `(` and right parentheses `)` are escaped as `\(` and `\)`.

## Handling Optional Characters 

Sometimes your pattern is mainly fixed except for a couple of optional characters. For example, phone numbers could be written without the space after the area code: `(505)555-1234`. Or a phone number could be written with out the dash: `(505) 5551234`. Finally a phone number could be written without both the space and dash: `(505)5551234`. 

The question is: how do you handle optional characters? And the answer is: 

1. **Put the optional character inside of parentheses** `()` → `\(\d\d\d\)( )\d\d\d(-)\d\d\d\d`
2. **Followed the parentheses with a question mark** `?` → `\(\d\d\d\)( )?\d\d\d(-)?\d\d\d\d`

In our new regular expression, `\(\d\d\d\)( )?\d\d\d(-)?\d\d\d\d`, spaces and dashes are optional. I should point out that this works not just for individual characters but for strings as well.

Note:

* `?` means look for the pattern in parentheses zero or one times. There is also,
* `*`, which means look for the pattern zero or _infinite_ times. And finally,
* `+`, which means look for the pattern one or _infinite_ times.

## Handling Repeated Characters: Zero to Infinite Repeats

Suppose a user typed a phone number with two or more spaces in between the area code and the phone number:
```
(505)     555-1234
```

Our last example only handled zero or one space. How do we handle an infinite amount of spaces between the area code and phone number?

* Place the zero-or-more repeated character in `()` and follow it with a `*` → `\(\d\d\d\)( )*\d\d\d(-)?\d\d\d\d`

In our previous example, this meant changing `( )?` to `( )*`. We don't want to do this to the dash because that would allow the user to enter an infinite number of dashes.

## Limiting Repeated Characters: A Range of Repeats

Pretend you did some research and found out that there were no more than 3 spaces between the area code and the phone number. The general question is:

How do you limit the range of repeated characters between a lower bound and a higher bound? And the answer is to put the lower and upper bounds inside of braces: `{lower#,upper#}`

In our example of no more than three spaces after the area code, this becomes → `\(\d\d\d\)( ){0,3}\d\d\d(-)?\d\d\d\d`. As another example if we want between 1 and 3 spaces after the area code, the regular expression is → `\(\d\d\d\)( ){1,3}\d\d\d(-)?\d\d\d\d`

Note: 
* `{#}` is shorthand for _exactly_ # repeats. For example : `{3}` would match exactly 3 characters
* `{#,}` means from lower bound to infinity. For example: `{3,}` would match 3 or more characters.
* `?` is shorthand for `{0,1}`
* `*` is shorthand for `{0,}`
* `+` is shorthand for `{1,}`

## Limiting Repeated Characters: A Specific Number of Repeats

Heretofore, our regular expression for recognizing phone numbers looks as follows: `\(\d\d\d\)( )*\d\d\d(-)?\d\d\d\d`

To clean it up, we can use the `{#}` to recognize a specific number of characters:

```
\(\d{3}\)( )*\d{3}(-)?\d{4}
```

And that is our final phone number recognizer.

# Test Your Knowledge

* Modify the regular expression for phone numbers to recognize a 2-digit country code before the area code.






