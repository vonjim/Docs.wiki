**Syntax**
1) Verb-Noun      2) Property     3) Argument String

```
get-service         -name            "*net*"
```

**Using the get-help cmdlet**
```
Get-Help cmdlet -examples               --- Examples of commandlet 
Get-Help cmdlet -full                   
Get-Help cmdlet -online                 --- Opens help in browser
```

**Find a list of Properties to perform an operation on, pipe it in to:**
```
| get-member
```

**Formating the output:**
```
| format-table property1 property2 etc      --- Structures output into a table
| format-list property1 property2 etc       --- Displays as list
```

**Order the output:**
```
| sort-object -properties displayname
```

**Exporting to a file using:**
```
| out-file c:\myfile.txt
| export-csv c:\mycsv.csv
| out-gridview                              --- Displays the results of the command in a GUI
```


### FUNCTIONS
```
function myfunc {
    $add = [int](2+2)
    write-output = $add
} 
```



### SAVING TO A FILE 
```
Get-Process | Export-Csv -Path .\Processes.csv -NoTypeInformation            --- Save output to a CSV file
Get-Process | Format-Table -AutoSize | Out-File -filepath .\Processes.txt    --- Save output to a regular file 
```