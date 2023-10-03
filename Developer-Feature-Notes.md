## Publishing App

Publish app as a single file

```powershell
dotnet publish -c Release -o publish -r linux-x64 -p:PublishReadyToRun=true -p:PublishSingleFile=true
```

## Remote GUI Debugging

This command is used to execute the app on the remote machine and display it on your local machine

**Requires**
* `vcxsrv` - Local Machine

**Steps:**

1. Start, VCXSrv
2. Local Terminal: `$env:DISPLAY="localhost:0"
3. Local Terminal: `ssh USERNAME@ipaddress-Y`   (_-X also works)

**Possible Errors:**
* `connect localhost port 6000: Connection refused` - _Caused by VPN and IT permissions_
