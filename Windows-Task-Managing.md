# Windows Task Managing (CMD)

## List tasks
To list running tasks use:
```
> tasklist
```

## Kill tasks
To kill task by PID use:
```
> taskkill /PID <task PID>
```
To kill task by image name use:
```
> taskkill /IM <image name>
```
To kill the process forcefully use the `/f` parameter, e.g.:
```
> task kill /im nginx.exe /f
```