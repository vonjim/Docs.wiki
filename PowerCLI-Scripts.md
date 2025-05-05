**Get the uptime of a single VM**
```
Get-Stat -Entity VM1 -Stat sys.uptime.latest -Realtime -MaxSamples 1
$Timespan = New-Timespan -Seconds $Uptime.Value
"" + $Timespan.Days + " Days, " + $Timespan.Hours + " Hours, " + $Timespan.Minutes + " Minutes"
```




**Get the uptime of all powered on VMs**
```
Connect-VIServer server1.domain.local 

$VMs = Get-VM | Where-Object {$_.PowerState -eq "PoweredOn"}
$Output = ForEach ($VM in $VMs)

    { 
    "" | Select @{N="Name";E={$VM.Name}},
    @{N="Powered On";E={$Event = Get-VM $VM.Name | Get-VIEvent -MaxSamples [int]::MaxValue | Where-Object {$_.FullFormattedMessage -like "*powered on*"} | Select-First 1 
    $Event.CreatedTime}},
    @{N="Up Time";E={$Timespan = New-Timespan -Seconds (Get-Stat -Entity $VM.Name -Stat sys.uptime.latest -Realtime -MaxSamples 1).Value
    "" + $Timespan.Days + " Days, "+ $Timespan.Hours + " Hours, " +$Timespan.Minutes + " Minutes"}}
    } 
    
$Output | Export-Csv -Path "D:\Output\VMUptimeReport.csv "-NoTypeInformation



$VMs = Get-VM | Where-Object { $_.ResourcePool -match "d3d13f4c-7bdf-4d41-b885-70dddc35fa0d" }
ForEach ($VM in $VMs)
{ 
    $disks = Get-HardDisk -VM $VM
    $VM.Name
    foreach ($disk in $disks) {
     Get-SpbmEntityConfiguration $disk

    }
} 
$Output | Export-Csv -Path "D:\Output\VMUptimeReport.csv "-NoTypeInformation
```  

**List the attached disk of a VM**

```
$disks = Get-HardDisk -VM $VM
```