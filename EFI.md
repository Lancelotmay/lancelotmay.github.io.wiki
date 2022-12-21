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
![image](https://user-images.githubusercontent.com/19930426/208908077-988d36bc-1452-4b03-bc60-7750916c722b.png)
