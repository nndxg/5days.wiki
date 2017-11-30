### Unsolved

- 旁路解决不了的冲突怎么办？即上条指令从内存读出的寄存器下条指令要用。如果是SW要不要特殊处理？

- 师天麾没做delay slot？

- PCKeep和selectedPC为何需要传给Memory Unit？它们已经被PCRegister接收了。

- Registers中为何把所有寄存器结果送出？VGAController实现不好？

- reset时PC取什么值？有时全1有时全0（IdExeRegisters）。

### Solved

- 为什么MFPC使用PC+1而非PC?  solved

- 为什么结构冲突（写指令内存）后Rollback=2？  solved

- PCout <= PCin - 2; 有什么问题吗？为何被注释掉了？我们的 PCout <= PCin + 1; 会不会受影响？  solved

- LW冲突处理有问题？暂停的一周期内指令都被flush掉了。 solved