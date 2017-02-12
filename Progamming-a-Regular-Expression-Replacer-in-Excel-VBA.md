The following function, `regexReplace`, takes the following parameters as input:

* `s` the source string
* `p` the pattern to look for
* `r` the replacement string

… and then returns a new string `ns`, with _all_ occurrences of `p` replaced with `r`

``` vbnet
Function regexReplace(s As String, p As String, r As String)
Dim regex As New RegExp
Dim ns As String

regex.Global = True
regex.IgnoreCase = True
regex.Pattern = p

ns = regex.Replace(s, r)
regexReplace = ns
End Function
```