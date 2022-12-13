### Unaligned Transfers


AXI supports unaligned transfers. For any burst that is made up of data transfers wider than one byte, the first bytes
accessed might be unaligned with the natural address boundary. For example, a 32-bit data packet that starts at a
byte address of 0x1002 is not aligned with the natural 32-bit address boundary.

A master can:
* use the low-order address lines to signal an unaligned start address.
* provide an aligned address and use the byte lane strobes to signal the unaligned start address.
* The information on the low-order address lines must be consistent with the information on the byte lane strobes.
* The slave is not required to take special action based on any alignment information from the master.
* The AXI protocol supports transactions with an unaligned start address that only affects the first transfer in a transaction. After the first transfer in a transaction, all other transfers are aligned.
* The AXI protocol also supports unaligned transfers using the strobe signals.
An unaligned transfer is where the AxADDR values do not have to be aligned to the width of the transaction. For example, a 32-bit data packet that starts at a byte address of 0x1002 is not aligned to the natural 32-bit address boundary because 0x1002 is not exactly divisible by 0x20.

The following example shows a 5-beat 32-bit transfer starting at an unaligned address of 0x01:

![ssssss](https://user-images.githubusercontent.com/113415458/207304162-dd17dcda-4dde-4278-8fad-13e5bbe1497d.png)

* If the transaction were aligned to a start address of 0x00, the result would be a five-beat burst with a width of four bytes giving a maximum data transfer of 20 bytes. 
* However, we have an unaligned start address of 0x1. This reduces the total data volume of the transfer, but it does not mean a final unaligned transfer to complete the burst and make up the volume. In this example, the first transfer starts at address 0x01 and contains three bytes. All the following transfers in the burst are aligned with the bus width and are composed of four bytes each.

The following example shows a five-beat 16-bit-sized transaction starting at address 0x03:

![image](https://user-images.githubusercontent.com/113415458/207304680-d0957dc6-b159-4527-babf-482c392f74af.png)


* If the transaction were aligned to a start address of 0x00, the result would be a five-beat burst with a width of two bytes giving a maximum data transfer of 10 bytes. In this example, the first transfer starts at an unaligned address of 0x03 and contains one byte. All the following transfers in the burst are aligned with the bus width and are composed of two bytes each.
The AXI protocol does not require the slave to take special action based on any alignment information from the master.

* From the example and the content, we could say that the main purpose of the unaligned transfer is that here we just fill data in the required locations using the Strobe signal so that no allocation is wasted. as we mentioned it will be as usual from the next byte.







