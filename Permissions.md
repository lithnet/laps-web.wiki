## Targets
The Lithnet LAPS web app uses `<targets>` and `<readers>` to control access to computer LAPS password entries.

### `<target>`
A target is an OU, container, computer, or group that you want to control the LAPS password to. 

```xml
<target name="OU=Server Management,DC=fim-dev1,dc=local" 
        type="Container" 
        expire-after="02:00:00">
   ...
</target>
```

| Property | Description |
| --- | ----- |
| `name` | Required. The name of the computer, group, or OU |
| `type` | Required. The type of the target. Allowed values are `Container`, `Computer` or `Group` |
| `expire-after` | Optional. The amount of time the password will remain valid for after being accessed. For example, if this is set to `01:00:00` (1 hour) then the LAPS password will be set to expire one hour after it has been accessed  |

### `<reader>`