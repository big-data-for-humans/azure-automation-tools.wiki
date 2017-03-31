# Get-PackageFolderPath

## SYNOPSIS

Gets the specified package folder path.

## SYNTAX

### Assets

```Powershell
Get-PackageFolderPath -Assets
```

### Modules

```Powershell
Get-PackageFolderPath -Modules
```

### Runbooks

```Powershell
Get-PackageFolderPath -Runbooks
```

## DESCRIPTION

Gets the specifed package folder path - this is a concatenation of Get-WorkingFolder and Get-WorkingPackage as well as the specified folder (Assets, Modules or Runbooks).

## EXAMPLES

### Example 1: Get Assets folder path

```Powershell
PS C:\> Get-PackageFolderPath -Assets
C:\aat-package-examples\example-1\assets
```

### Example 2: Get Modules folder path

```Powershell
PS C:\> Get-PackageFolderPath -Modules
C:\aat-package-examples\example-1\Modules
```

### Example 3: Get Runbooks folder path

```Powershell
PS C:\> Get-PackageFolderPath -Runbooks
C:\aat-package-examples\example-1\Runbooks
PS C:\>
```

## PARAMETERS

### -Assets

Return the Assets folder path.

```yaml
Type: SwitchParameter
Parameter Sets: Assets
Aliases: 

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Modules

Return the Modules folder path.

```yaml
Type: SwitchParameter
Parameter Sets: Modules
Aliases: 

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Runbooks

Return the Runbooks folder path.

```yaml
Type: SwitchParameter
Parameter Sets: Runbooks
Aliases: 

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

## INPUTS

### None

## OUTPUTS

### System.Object

<!--## NOTES-->

## RELATED LINKS

[Get-WorkingFolder](.)

[Get-WorkingPackage](.)

[Set-WorkingFolder](.)

[Set-WorkingPackage](.)
