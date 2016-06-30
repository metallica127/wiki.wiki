##### Run bash command (script) in background:
`./somescript.sh &` 
  
and hit _enter_  

 **OR**  

`./somescript.sh`  

hit CTRL+Z and then run command:  

`bg %1`  

***

##### Stop background job:    
`fg %1`  

**OR** 

`sudo kill process_name/pid`  

Note: to find out pid:  

`pgrep process_name`  
`pgrep -n`                # The most recent process started  