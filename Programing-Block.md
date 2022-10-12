# Program Block


The module is the basic building block in Verilog which works well for Design. However, for the testbench, a lot of effort is spent getting the environment properly initialized and synchronized, avoiding races between the design and the testbench, automating the generation of input stimuli, and reusing existing models and other infrastructure. System Verilog adds a new type of block called program block. It is declared using the program and endprogram keywords.

**syntax**:   
`program test (input, inout [16:1] addr);`  
`initial ...`  
`endprogram`  

`program test ( interface device_ifc );`  
`initial ...`  
`endprogram`  


All items defined inside the program block will be performed in the reactive region because of the race-free interaction provided by the program construct. Initial blocks within program blocks are planned in the Reactive region, while non-blocking assignments within the module are scheduled in the Active region and assign value in NBA Region .

This Re-Active Region set consists of :
 
![image](https://user-images.githubusercontent.com/113415458/195049825-cb01d965-7849-41a3-9b10-cf2361cd33f9.png)

                
                              fig. Blocks of active region set




  Statements within program blocks that depend on changes in design signals are scheduled in the reactive region. By scheduling the active region before the reactive region, the race condition between the testbench and the design is avoided.
-> It does not allow always block. Only initial and methods are allowed, which are more controllable.  
-> Each program can be explicitly exited by calling the $exit system task. Unlike $finish, which exits the simulation immediately, even if there are pending events.  
-> Just like a module, program block has ports. One or more program blocks can be instantiated in a top-level netlist, and connected to the DUT.  

The following example demonstrates the difference between the module-based testbench and the program-based testbench.
```
module DUT();
  reg a = 0;
 initial begin
   a<= 1;
 end
endmodule

module TB_using_Module();
  initial 
    $display("Module_based_TB : a = %b\n", DUT.a);
  
endmodule


program TB_using_Program();
  initial 
     $display("Program_based_TB : a = %b\n", DUT.a);

endprogram

```
**output**:

![program](https://user-images.githubusercontent.com/113415458/195083005-ab118d91-d6c0-4fe3-a501-506ea96efee7.png)

                fig. output for module and program block

If we observe that in the module it gives a value of 0, but in the program block, the value of a is 1 . Because it's already assigned a value of 'a' in the active region.

