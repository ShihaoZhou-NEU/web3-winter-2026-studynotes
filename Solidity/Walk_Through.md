EVM: 机制要弄明白

是Stack运行

Storage：存储成本，gas的关键，优化的关键

Call data:

定长字节，byte32

值类型

- bool
- uint
- int
- address
- byte

引用类型

- string
- 数组 uint[]
- bytes 动态字节数组

映射

- mapping(address => uint256)



搜索材料

1. memory 什么用
   1. 有一些不是本来就是 local变量吗，为什么还要写 memory

2. external 与 public 什么区别

3. view：只读

4. pure：既不修改也不读取

5. 事件里面的 indexed 是什么

6. unchecked

7. emit

8. 为什么 approve 要 returns bool

9. modify

10. onlyOwner

11. uniswap and AAVE 合约标准可以看看
12. OpenZeppelin 合约模版
13. 可升级合约，加proxy，使得合约可以升级，
14. 钻石架构