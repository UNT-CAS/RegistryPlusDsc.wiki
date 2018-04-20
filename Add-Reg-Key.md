*You can also [remove a registry key ...](https://github.com/UNT-CAS/RegistryPlusDsc/wiki/Remove-Registry-Key)*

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

- I don't see much of a use case for this functionality, but since I was adding the ability to [remove a registry key](https://github.com/UNT-CAS/RegistryPlusDsc/wiki/Add-Reg-Key), it was trivial to add this functionality as well.
- You do **not** need to add a registry key before adding values under with [Registry](https://docs.microsoft.com/en-us/powershell/dsc/registryresource).