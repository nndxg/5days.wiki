### Unsolved

为什么MFPC使用PC+1而非PC?  solved

为什么结构冲突（写指令内存）后Rollback=2？  solved

旁路解决不了的冲突怎么办？即上条指令从内存读出的寄存器下条指令要用。如果是SW要不要特殊处理？

PCout <= PCin - 2; 有什么问题吗？为何被注释掉了？我们的 PCout <= PCin + 1; 会不会受影响？  solved

师天麾没做delay slot？

PCKeep和selectedPC为何需要传给Memory Unit？它们已经被PCRegister接收了。