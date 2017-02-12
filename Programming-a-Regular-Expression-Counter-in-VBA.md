# Programming a Regular Expression Counter in VBA

The following function, `regexCounter`, takes as input a source string `s` and a regular expression pattern `p`, then returns the number of times `p` occurs in `s`.

``` vbnet
Function regexCounter(s As String, p As String)
Dim regex As New RegExp
Dim m As MatchCollection

regex.Global = True
regex.IgnoreCase = True
regex.Pattern = p

Set m = regex.Execute(s)
regexCounter = m.Count

End Function
```