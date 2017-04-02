# Get-AatWorkingFolder

## SYNOPSIS

Gets the working folder for packages.

## SYNTAX

```Powershell
Get-AatWorkingFolder [<CommonParameters>]
```

## DESCRIPTION

Gets the working folder for packages. This defaults to the the current working folder
unless explicitly set using *Set-AatWorkingFolder*.

## EXAMPLES

### Example 1: Get the working folder

```Powershell
PS C:\> Get-AatWorkingFolder
C:\aat-package-examples\
```

## PARAMETERS

### CommonParameters

This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None (does not accept pipeline input)

## OUTPUTS

### System.String

## RELATED LINKS

[Set-AatWorkingFolder](Set-working-folder)
