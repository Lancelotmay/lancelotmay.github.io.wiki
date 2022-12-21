## create EFI partition in windows 10

run cmd as administrator 

run diskpart

list disk
select the right disk

```
select disk 2
```
erase the disk and convert to gpt, then create 500MB EFI partition 
```
clean
convert gpt
create partition efi size=500
list part
```

