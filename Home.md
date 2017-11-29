- Forward unit: 00 正常 01 ALU 10 MEM
- 命名规范：readReg1,readReg2:读的寄存器编号(4 bits, 1111=none)，writeReg:写的寄存器编号(4 bits, 1110=none)，readData1,readData2:读出的寄存器结果(16 bits)，writeData:写入的寄存器结果(16 bits)。
## Controller
- RegWrite: 本指令是否写寄存器（1是0否）
- RegDst: 要写入的寄存器号去哪里找（注意不是寄存器号）：000 不写；001 IR[10:8]；010 IR[7:5]；011 IR[4:2];100 T；101 SP；110 IH
- RegSrc1: 要读出的寄存器1编号去哪里找（注意不是寄存器号）：同上，不含011
- RegSrc2: 要读出的寄存器2编号去哪里找（注意不是寄存器号）：00,01 不写; 10 IR[10:8]；11 IR[7:5] (其实根本没有01)
- ImmSrc: 立即数的选择与扩展
- ALUSrcB: ALU的操作数2的来源：0 readData2；1 immediate