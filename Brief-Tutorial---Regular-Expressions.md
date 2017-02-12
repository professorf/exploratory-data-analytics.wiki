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

1. **Write out a specific example**: `(505) 555-1234`

2. **Replace specifics with regular expression markers**: `(\d\d\d) \d\d\d-\d\d\d\d`. 

 Note: The `\d` is a marker for a digit 

3. **Escape any special characters**: `\(\d\d\d\) \d\d\d-\d\d\d\d`. 

 Note: parentheses have a special meaning in regular expressions—they're used to group patterns. So if you want to actually find a parentheses, you have to do what's known as "escaping the character". This means, put a backslash in front of the special character. In our case, the left parentheses `(` and right parentheses `)` are escaped as `\(` and `\)`.

## Handling Optional Characters

Sometimes your pattern is mainly fixed except for a couple of optional characters. For example, phone numbers could be written without the space after the area code: `(505)555-1234`. Or a phone number could be written with out the dash: `(505) 5551234'. Finally a phone number could be written without both the space and dash: `(505)5551234`. 

The question is: how do you handle optional characters? And the answer is: 

1. Put the optional character inside of parentheses `()` 
2. Followed the parentheses with a question mark `?`. 

**Example**. In our original regular expression, `\(\d\d\d\) \d\d\d-\d\d\d\d`, spaces and dashes were not optional. Following our two-step procedure:

1. `\(\d\d\d\)( )\d\d\d(-)\d\d\d\d`
2. `\(\d\d\d\)( )?\d\d\d(-)?\d\d\d\d`

In our new regular expression, `\(\d\d\d\)( )?\d\d\d(-)?\d\d\d\d`, spaces and dashes are optional. I should point out that this works not just for individual characters but for strings as well.