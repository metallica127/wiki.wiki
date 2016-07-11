##### Run bash command (script) in background:
```bash
./somescript.sh &
``` 
  
and hit _enter_  

 **OR**  

`./somescript.sh`  

hit CTRL+Z and then run command:  

```bash
bg %1
```  

***

##### Stop background job:    
```bash
fg %1
```  

**OR** 

```bash
sudo kill process_name/pid
```  

Note: to find out pid   

```bash
pgrep process_name
```  
```bash
pgrep -n  # The most recent process started  
```               