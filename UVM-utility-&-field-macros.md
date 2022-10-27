## UVM Utility & field macros  

### macros  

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





In UVM, To reduce coding overhead, the UVM library provides a set of macro declarations. These macros can be used to combine the definition of multiple things into one step (e.g., declare a field and a task, when both are required to exist at the same time). 

UVM uses the concept of a factory, where all objects are registered with it so that it can return an object of the requested type when required. The utility macros help to register each object with the factory. It is required to be used inside every user-defined class that is derived from uvm_object which includes all types of sequence items and components.

**Object Utility**   
All classes derived directly from uvm_object or uvm_transaction require them to be registered using `uvm_object_utils macro. Note that it is mandatory for the new function to be explicitly defined for every class, and takes the name of the class instance as an argument.
```
class ABC extends uvm_object;
// Register this user defined class with the factory
`uvm_object_utils(ABC)
  function new(string="ABC"); 
    super.new(name);
  endfunction
endclass

```


**Component Utility**

All classes derived directly or indirectly from uvm_component require them to be registered with the factory using `uvm_component_utils macro. Note that it is mandatory for the new function to be explicitly defined for every class derived directly or indirectly from uvm_component and takes the name of the class instance and a handle to the parent class where this object is instantiated.


```
class DEF extends uvm_component;
// Class derived from uvm_component, register with factory

`uvm_component_utils(DEF)

 function new(string="DEF",uvm_component parent=null);
  super.new(name,parent);
 endfunction 
endclass

```

Creation of class object
It is recommended that all class objects are created by calling the type_id::create() method which is already defined using the macro `m_uvm_object_create_func. This makes any child class object to be created and returned using factory mechanism and promotes testbench flexibility and reusability.  

```
class ABC extends uvm_object;  
`uvm_object_utils(ABC)  
functionnew(string name ="ABC");  
super.new(name);  
endfunction  
endclass  
class base_test extends uvm_test;  
`uvm_component_utils(base_test)  

function new(string name ="base_test",uvm_component parent=null);  
super.new(name,parent);   
endfunction  
virtual function voidbuild_phase(uvm_phase phase);  
// An object of class "ABC" is instantiated in UVM by calling// its "create()"    
function which has been defined using a macroas shown above  
ABC abc=ABC::type_id::create("abc_inst");  
endfunction  
endclass  

```






## Field macros
  
`uvm_field_* macros that were used between *_begin and *_end utility macros are basically called field macros since they operate on class properties and provide automatic implementations of core methods like copy, compare and print. This helps the user save some time from implementing custom do_copy, do_compare and do_print functions for each and every class. However, since these macros are expanded into general code, it may impact simulation performance and are generally not recommended.

**Usage Example** 

``` 
class ABC extends uvm_object;  
   randbit[15:0] m_addr;  
   randbit[15:0] m_data;  
`uvm_object_utils_begin(ABC)  
  `uvm_field_int(m_addr,UVM_DEAFULT)  
  `  uvm_field_int(m_data,UVM_DEAFULT)  
`uvm_object_utils_end
function new(string name="ABC");
 super.new(name);
 endfunction
endclass

```

The `uvm_field_*`corresponding to the data type of each variable should be used. For example, variables of type int, bit, byte should use `uvm_field_int, while variables of type string should use uvm_field_string and so on. The macro accepts atleast two arguments: ARG and FLAG.




|Argument | Description|
|-- | --|
|ARG | Name of the variable, whose type should be appropriate for the macro that is used|
|FLAG | When set to something other than UVM_DEFAULT or UVM_ALL_ON, it specifies which data method implementations will not be included. For example, if FLAG is set to NO_COPY, everything else will be implemented for the variable except copy.|

The field FLAG can take the following values and multiple values can be OR'ed together. A combination of these flags determine the kind of operations that are allowed to be done on the given variable.



|Flag | Description|
-- | --
|UVM_ALL_ON | All operations are turned on|
|UVM_DEFAULT | Enables all operations and equivalent to UVM_ALL_ON|
|UVM_NOCOPY | Do not copy the given variable|
|UVM_NOCOMPARE | Do not compare the given variable|
|UVM_NOPRINT | Do not print the given variable|
|UVM_NOPACK | Do not pack or unpack the given variable|
|UVM_REFERENCE | Operate only on handles, i.e. for object types, do not do deep copy, etc|



Along with control on operations, `uvm_field_* macros also provide some control on the radix of the given variable which can take the following values. This value can be used with the operational flags listed in the table above. UVM_HEX is the default radix if none is specified.




|Radix | Description|
-- | --
|UVM_BIN | Print/record the given variable in binary format|
|UVM_DEC | Print/record the given variable in decimal format|
|UVM_HEX | Print/record the given variable in hexadecimal format|
|UVM_OCT | Print/record the given variable in octal format|
|UVM_STRING | Print/record the given variable in string format|
|UVM_TIME | Print/record the given variable in time format|








