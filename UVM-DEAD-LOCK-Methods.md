## UVM Deadlock Method

![image](https://user-images.githubusercontent.com/113415458/210953878-b9f960c4-4b5b-4a08-979b-fc2a813a4814.png)




let us consider, a seqr1 i.e outside agent which is the original one sends sequences to seqr, and then we have another sequencer2. usually, we will write seq.start.env.a.seqr in the test to start the sequence. but to start the second sequence we need to write this.seqr=agent.seqr in the environment.

but seq 2 doesn't have any driver to send and the same for the driver there is nothing to receive. here seqr2 and the driver(seq1) are workless, this problem is called Deadlock Condition. 


To overcome this we should give the correct path   







