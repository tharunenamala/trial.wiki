# UVM Utility & field macros  


The term ‘macro’ refers to the substitution of a line or a few lines of text code. The directive “define” creates a macro for substitution code. Once the macro is defined, it can be used anywhere in a compilation unit scope, wherever required.
It can be called by the (`) character followed by the macro name. A macro can be defined with arguments. Arguments are useful to customize the macro to use widely, like a function task. Such macro arguments can be defined with default values so that if a DV engineer won’t pass any specific value, the macro substitutes the default value.

**Example for the macro in SV**  

```
`define calculate(val1,val2,result,expression) \   
result = valu1 expression val2; \   
$display("result is %d",result);   
// the new line is preceded by a backslash    
module macro;  
int a=15,b=7;  
  int c;
  initial begin  
    calculate(a,b,c,+) //it will expand to calculate and display result
  end    
endmodule    
```





In UVM, To reduce coding overhead, the UVM library provides a set of macro declarations. These macros can be used to combine the definition of multiple things into one step (e.g., declare a field and a task, when both are required to exist at the same time). The utils macro is used primarily to register an object or component with the factory and is required for it to function correctly. It is required to be used inside every user-defined class that is derived from uvm_object which includes all types of sequence items and components.

It is also important to understand that different macro types are used in different contexts.
1) Registration macros (uvm*utils*, *callbacks, constants, etc.) are typically used once and do not incur a performance penalty.
2) Sequence macros (uvm_do*) typically expand in just a few lines and do not create any overhead, but for really fine grained sequence and item control, the underlying sequence functions may be used directly.
3) Field utils macros (uvm_field_type) provide for a number of field types (int, enum,string, object, *aa*, *sarray*, *queue*, etc.), which are generic implementations for that particular field of a print(), compare(), pack(), unpack(), or record() function. Handcrafted implementations for these functions can be supplied instead of the generic code provided by the uvm_field_* macros by implementing the do_print(), do_compare(), do_pack(), do_unpack(), or do_record() functions respectively.
4) The uvm_field_* macro implementations have a non-programmable execution order within the compare/copy/etc. methods, whereas the handcrafted implementations provide full control over this order via do_compare/do_copy/etc. methods
