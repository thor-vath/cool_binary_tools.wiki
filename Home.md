Welcome to the cool_binary_tools wiki!

# Command Snippets

## Export `Get-PESecurity` results to CSV
The following PowerShell one-liner will loop through a directory and run Get-PESecurity on each entry ending in `.dll` and `.exe` with the results output to a `.csv` file.

```
Get-ChildItem 'C:\Program Files (x86)\Example_App\' | foreach-object { $binary = $_.fullname | Select-String -pattern 'exe$|dll$'; if (-Not [string]::IsNullOrEmpty($binary)){echo "Analyzing $binary ..."; measure-command { Get-PESecurity -file $binary | export-csv -encoding ASCII -append -notypeinformation -path "C:\users\ExampleUser\desktop\pesecurity_output.csv" }}}
```

## Show file attributes for all files and save as .csv:
```
get-childitem "c:\stuff\" | foreach-object { get-command $_.FullName | export.csv -encoding ASCII -append -notypeinformation -path "c:\users\example\desktop\fileattributes_output.csv" }
```

## Search a directory of files a string:
`select-string -path "c:\stuff\*" -pattern '<\?xml'`

## List ACLs on file objects
```
$myacl = get-acl -path c:\users\tester\test.exe; write-host ($myacl.access | format-table | out-string)
```