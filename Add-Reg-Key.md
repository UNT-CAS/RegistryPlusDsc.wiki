*You can also [Remove a Reg Key ...](https://github.com/UNT-CAS/RegistryPlusDsc/wiki/Add-Reg-Key)*

Add a registry key with **RegistryPlus**:

```powershell
RegistryPlus Add_Key
{
    Ensure = 'Present'
    Key = 'HKEY_LOCAL_MACHINE\SOFTWARE\Test'
}
```

This is doable, with [Registry](https://docs.microsoft.com/en-us/powershell/dsc/registryresource). However, I believe it feels a bit clunky and [have asked for the rogue `ValueName` to be removed](https://github.com/PowerShell/PSDscResources/issues/101). Here's how you would do it with [Registry](https://docs.microsoft.com/en-us/powershell/dsc/registryresource):

```powershell
Registry Add_Key
{
    Ensure = 'Present'
    Key = 'HKEY_LOCAL_MACHINE\SOFTWARE\Test'
    ValueName = ''
}
```

With **RegistryPlus**, we just build the above [Registry](https://docs.microsoft.com/en-us/powershell/dsc/registryresource) configuration for you before compiling the MOF. Keeping your files cleaner, and requiring no additional modules be installed on each of your clients.

# Notes

- You do not need to add a RegKey before adding values under with [Registry](https://docs.microsoft.com/en-us/powershell/dsc/registryresource).