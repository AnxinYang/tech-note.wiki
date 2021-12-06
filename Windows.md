# Windows related tips

# Check disk read/write speed with cmd command
#### Description

Check disk read/write speed with cmd command

#### Command

```
winsat disk -drive <drive letter>
```
#### Example with result
```
C:\Windows\system32>winsat disk -drive d
Windows System Assessment Tool
> Running: Feature Enumeration ''
> Run Time 00:00:00.00
> Running: Storage Assessment '-drive d -ran -read'
> Run Time 00:00:00.30
> Running: Storage Assessment '-drive d -seq -read'
> Run Time 00:00:03.78
> Running: Storage Assessment '-drive d -seq -write'
> Run Time 00:00:02.78
> Running: Storage Assessment '-drive d -flush -seq'
> Run Time 00:00:00.55
> Running: Storage Assessment '-drive d -flush -ran'
> Run Time 00:00:00.55
> Dshow Video Encode Time                      0.00000 s
> Dshow Video Decode Time                      0.00000 s
> Media Foundation Decode Time                 0.00000 s
> Disk  Random 16.0 Read                       379.67 MB/s          8.2
> Disk  Sequential 64.0 Read                   506.14 MB/s          8.1
> Disk  Sequential 64.0 Write                  438.54 MB/s          8.0
> Average Read Time with Sequential Writes     0.093 ms          8.8
> Latency: 95th Percentile                     0.210 ms          8.9
> Latency: Maximum                             0.448 ms          8.9
> Average Read Time with Random Writes         0.107 ms          8.9
```