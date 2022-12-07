### Significance of PPROT   

* Slave has registers and locations but nobody can access all the locations, we can decide who could have permission to access.  

* slave is like a lock, the Master needs to give a correct key to the slave to access or overwrite those particular locations. so if we are trying to access a secured location, we need to be clear about the secure transfer. This makes particular locations protected.

* If we transfer from one location to a slave, If that address is secure then the master cannot have access then it gives Slave Error. 

* When the CPU decides to read or write data from Slave then that command reaches the Bridge using AXI protocol and from the bridge, it will reach the slave using APB protocol.
 ```
       [2]    [1]   [0]
* Ex:   1      0     1 
   
```
* it's trying to do privileged access to a secured location which has instructions in that.


