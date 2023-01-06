## UVM Deadlock Method

![image](https://user-images.githubusercontent.com/113415458/210953878-b9f960c4-4b5b-4a08-979b-fc2a813a4814.png)

Generally sequence which is in test, transmits the transactions to the sequencer and then sequencer sends the transactions to the driver. If a object is created for a sequence then sequencer initiates the transaction to driver. But if object is created again using new method which creates memory for another sequencer and driver then that sequencer is pointing to another driver but the driver which created in previous case is still waiting for that sequence this waiting is called UVM DEADLOCK. In the above diagram seqr1 is created when object is created ,but when the object is again created then new seqr2 is created which is pointing to another driver ,so the previous driver is still waiting for the sequencer 1 which causes UVM DEADLOCK.   
To prevent this we have to make sure that object is created only once for same sequence so that another sequencer and driver are not created there by waiting does not takes place there by avoiding UVM DEADLOCK 


 


  







