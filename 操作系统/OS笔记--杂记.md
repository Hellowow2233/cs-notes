## OS绪论
我们已经有多年的操作系统使用经验，也知道 “操作系统” 是一门很重要的课程，但却很可能无法回答好 “操作系统到底是什么”、“为什么重要” 这样的问题。

### 为什么要学操作系统？
灵魂拷问：为什么呢？譬如为什么要学微积分/线性代数...?
- 学长：~~擦干泪不要问为什么~~
因为我们要重走==从无到有==的发展历程!
- 理解学科的基本动机、基本方法、里程碑、走过的弯路
- 最终目的
	- 做题得分？其实不是的，如果只是记住并机械的复述，大语言模型已经比大多数人类做的好了
	- 使用，把它变成一个工具
	- 颠覆，探索未知的世界（极少数人）

>最重要的是那些相信看似困难的事情其实是可以办到的！

### 操作系统的历史要短得多

- 操作系统的历史就是计算机软硬件发展的历史
    - 基本动机：更快更好地服务更多应用
    - 基本方法：“Building Abstractions”
    - 里程碑：UNIX, Linux, ...
- 历程中藏着一个问题的答案
    - **什么是今天计算机世界万丈高楼工程奇迹的地基**？

### 从操作系统的课程中要得到些什么？
- 把奇怪的问题搞明白
	- 为什么能够创建窗口？
	- 为什么命令提示符中有时候 `Ctrl+C` 不能退出程序？
	- 为什么CPU里总有些核在偷懒？
	- 虚拟机是怎么假装成为一台物理机器的？
- 每天都在使用的东西，应该怎么实现？
	- 浏览器、游戏、微信、QQ、支付宝...

### 所以什么是操作系统？
操作系统，最简单的说法就是一个程序，一个负责==管理硬件（硬件资源：CPU、内存等）和软件资源==并==为其他程序提供服务==的程序，正是有了操作系统使得我们使用计算机变得简单，而不必面对bare metal（想象一下，你面对一堆二进制的打孔纸带，真就是手戳机器代码，人均编译器）。

>Operating System: A body of software, in fact, that is responsible for _making it easy to run programs_ (even allowing you to seemingly run many at the same time), allowing programs to share memory, enabling programs to interact with devices, and other fun stuff like that. ([OSTEP-P1](https://pages.cs.wisc.edu/~remzi/OSTEP/intro.pdf))

当然，肯定有一堆疑问：啥是程序？对于虚拟机、游戏、支付宝，这些复杂的程序也是一样的吗？“Shared memory, interact with devices, ...”？……

### 尝试理解操作系统
我们并不需要“精准”的教科书定义
- ==定义== 是“全部”的一个精简表达
	- 作用是给两个理解“全部”的人沟通（比如，狼和狗之争，什么是狼，什么是狗）
- 对新手是一个有意义的参考，但是不必深究
	- 要学习一件事物，就必须对事物本身细节进行探究，也就是理解“全部”，而不是背诵定义
	- 所以开始尝试理解“全部”吧

所以请记住 **操作系统是来帮我们的，不是来折磨我们的**

### 操作系统发展史
理解操作系统“全部”的第一步：==理解它的发展史==
- 操作系统是怎么从一开始变成现在这样的？
	三个重要的线索：==计算机硬件、软件（程序）、操作系统==（管理硬件和软件的软件）

让我们把目光放回到计组（本来应该回到数字逻辑电路的，但是我以前没学明白）：
计算机的==底层硬件电路==是怎么样的？
	- 一个极其简单的公理系统（导线、晶振（时钟）、逻辑门、触发器）
	- 将简单逻辑扩展开来而异常复杂的数字系统设计（离散数学简化电路，各种高级数学内容穿插...，最后使用物理器件造出的高性能计算机）

一个好玩的[数字电路模拟器](https://jyywiki.cn/OS/demos/intro/logisim/)，可使用 `wget -r -np -nH --cut-dirs=3 -R "index.html*" https://jyywiki.cn/OS/demos/intro/logisim/` 命令下载，如下图所示：
![86](../assets/os-misc-014.svg)

一个使用C语言实现的 [RISC-V32IMA](https://jyywiki.cn/OS/demos/intro/mini-rv32ima/) 系统模拟器，`wget -r -np -nH --cut-dirs=3 -R "index.html*" https://jyywiki.cn/OS/demos/intro/mini-rv32ima/` ，make后运行命令为 `./mini-rv32ima bin/fib.rv32i-bin 4` --即计算斐波那契数列第4项。在这个模拟器中，整个计算机系统的状态都被封装在一个结构体中 (包括内存！是的，的确有内存也封装在一起的 CPU，例如[全志 D1s](https://d1s.docs.aw-ol.com/)) ：
```c
struct CPUState {
    // Processor internal state
    uint32_t regs[32], csrs[CSR_COUNT];

    // Memory state
    uint8_t *mem;
    uint32_t mem_offset, mem_size;
};
```

而 `rv32ima_step` 完全可以理解成是数学意义上的函数：它根据当前的 CPUState，计算出执行一条指令后的 CPUState。

无论如何，底层的复杂细节都是可以被封装起来的，使用其提供给上层的接口是我们最经常做的事情（当然，GUI也是一种高级的封装）。

接下来，世界上第一台可编程的计算机（1946）：
[ENIAC](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=8467000)![492](../assets/os-misc-002.jpg)

这台庞然大物是数学模型“图灵机”的数字实现：
- 执行完一条指令后根据结果跳转到任意一条指令
- 使用物理路线“hard-wire”，重编程需要重新接线（对，就是你想的那种需要插拔接头）

1940s的计算机硬件
电子计算机的实现
- 逻辑门：[真空电子管](https://www.bilibili.com/video/av59005720)
- 存储器：水银延迟线 (delay lines)
- 输入/输出：打孔纸带/指示灯
![496](../assets/os-misc-003.jpg)

这时的计算机被用来干什么？
	算平方数、算素数、算弹道，对就是计算。这些正是我们刚入门程序设计是做的经典例题。所以老登们真的就是这么多年题目都不改一改😅
	甚至debug也是真的bug![383](../assets/os-misc-012.webp)

这台计算机==没有操作系统，也不需要操作系统==！连编程语言都没有，人们还在画流程图、写机制代码、==戳纸带==。也就是说，能把程序跑起来就很了不起了，这时的所有程序都是直接用指令操作硬件，不需要画蛇添足的程序来管理它。

1950s-1960s，计算机==硬件改进了==，但 ==逻辑门-存储-I/O== 的基本结构没有改变
- 晶体管、磁芯内存、丰富的 I/O 设备
- I/O 设备的速度严重低于处理器的速度，中断机制出现 (1953)![209](../assets/os-misc-001.webp)
- 更加复杂的通用的数值计算
	- 高级语言和API诞生了（Fortran, 1957)：一行代码，一张卡片，
	80行的代码规范沿用至今![321](../assets/os-misc-013.webp)翻译如下：
```fortran
C---- THIS PROGRAM READS INPUT FROM THE CARD READER,
C---- 3 INTEGERS IN EACH CARD, CALCULATE AND OUTPUT
C---- THE SUM OF THEM.
  100 READ(5,10) I1, I2, I3
   10 FORMAT(3I5)
      IF (I1.EQ.0 .AND. I2.EQ.0 .AND. I3.EQ.0) GOTO 200
      ISUM = I1 + I2 + I3
      WRITE(6,20) I1, I2, I3, ISUM
   20 FORMAT(7HSUM OF , I5, 2H, , I5, 5H AND , I5,
     *   4H IS , I6)
      GOTO 100
  200 STOP
      END
```

Fortran 已经 “足够好用”，但是此时也迎来了自然科学、工程机械、军事……对计算机的需求暴涨

 **库函数 + 管理程序排队运行的调度代码**
- 写程序 (戳纸带)、跑程序都是非常费事的
- 计算机非常贵
    - $50,000−$1,000,000
    - 通常一个学校只有一台

**算力成为服务，==操作系统概念形成==**
- 多用户轮流共享计算机，operator 负责操作程序切换（操作系统之所以叫操作系统，是因为它替代了操作员operator）
- Operating systems (操作系统/作業系統)
不知道，是该笑还是哭，如今算力又成为了服务，顶尖模型的tokens甚至比大部分大学生shi都贵😭

1950s-1960s，出现了==CTSS== (Compatible Time-Sharing System)
- 操作系统中出现了各类对象：设备、文件、任务……
- CTSS Subroutines:
	RDFLXA: Read an input line from console
	WRFLX: Write an output line to console
	DEAD: Put the user into dead status, with no program in memory
	DORMNT: Put the user into dormant status, with program in memory
	GETMEM: Get the size of the memory allocation
	SETMEM: Set the size of the memory allocation
	TSSFIL: Get access to the CTSS system files on the disk
	USRFIL: Change back to user's own directory
	GETBRK: Get the instruction location counter at quit

1960s-1970s，计算机硬件开始使用集成电路、总线
- 更快的处理器
- 更快、更大的内存；虚拟存储出现
    - **可以同时载入多个程序而不用 “换卡” 了**
- 更丰富的 I/O 设备；完善的中断/异常机制
- ![394](../assets/os-misc-015.webp)

1960s-1970s，计算机软件中更多的高级语言和编译器出现
- COBOL (1960), APL (1962), BASIC (1965), PASCAL (1970), C (1972)
- 计算机科学家们在今天难以想象的计算力下开发惊奇的程序
- ![410](../assets/os-misc-016.webp)

万事俱备，个人电脑登上历史舞台
 Altair 8800 (1975)
- Bill Gates 和 Paul Allen 的传奇故事
- 竟然和我们的《计算机系统基础》不谋而合
- ![461](../assets/os-misc-004.jpg)

1960s-1970s的操作系统开始资源虚拟化，几乎就是“今天的计算机了”：
- **能载入多个程序到内存且调度它们的管理程序**
	- 为防止程序之间形成干扰，操作系统自然地将共享资源 (如设备) 以 API 形式管理起来
	    - 有了进程 (process) 的概念
	    - 进程在执行 I/O 时，可以将 CPU 让给另一个进程
	        - 在多个地址空间隔离的程序之间**切换**
	        - 虚拟存储使一个程序出 bug 不会 crash 整个系统
- 操作系统中自然地增加进程管理 API
	- 既然可以在程序之间**切换**，为什么不让它们**定时切换**呢？
	- Multics (MIT, 1965)：现代分时操作系统诞生
![494](../assets/os-misc-005.jpg)


1970s+ 的操作系统：
**分时系统走向成熟，UNIX 诞生并走向完善，奠定了现代操作系统的形态**
- 1973: 信号 API、管道 (对象)、grep (应用程序)
- 1983: BSD socket (对象)
- 1984: procfs (对象)……
- UNIX 衍生出的大家族
	- 1BSD (1977), GNU (1983), MacOS (1984), AIX (1986), Minix (1987), Windows (1985), Linux 0.01 (1991), Windows NT (1993), Debian (1996), Windows XP (2002), Ubuntu (2004), iOS (2007), Android (2008), Windows 10 (2015), ……

## 应用视角的操作系统
操作系统是连接软件和硬件的桥梁。因此，要想理解操作系统，我们首先要对操作系统的服务对象（应用程序）有所连接。

==在应用程序的视角看来，操作系统就是一组API==，我们要做的就是了解应用程序是怎么使用这些API的。

###  单步解释执行C程序
C -> SimpleC
- [C Intermediate Language](https://cil-project.github.io/cil/) transpiler
	- 任何C语言程序都可以改写“每行只做一小件事”的形式
	- 即 C -> 单步解释执行的C程序（[PicoC](https://github.com/jpoirier/picoc): 一个用用脚本写的非常小巧的 C 语言解释器）
C提供了很多方便的写法（长表达式、嵌套函数调用），但是我们总可以包任意一个复杂的表达式改写成每一行只做一小件事情的形式。

我们也不必大费周章的去实现一个 SimpleC 的解释器（当然，选择有了LLM，多烧点tokens完全可以做的傲），但是我们可以在gdb中去模拟这一个效果：主动把程序改写成 SimpleC 的形式，在gdb中单步，就收集到了程序运行的状态和迁移，从中我们可以推测出解释器是怎么执行的：解释器的核心循环：==取指令-译码-执行==

所以我们可以简单的认为，程序=一个不断“取指令、译码、执行”的循环。这就和CPU做的事情一模一样了--区别抽象层的级别不同。正如在程序执行中的每一步状态变化。

>当程序运行起来时，我们可以将其看作一个状态机，应当关注的是”状态是怎么变化迁移的“，而不是”执行了什么“。也就是说，操作系统管理的是多个状态机的并发执行和资源共享。


接下来尝试理解一下什么是**函数调用**
*Tower of Hanoi* 汉诺塔--递归调用噩梦


```c
int f(int n) { return (n<=1) ? 1 : f(n-1) + g(n-2); }
int g(int n) { return (n<=1) ? 1 : f(n+1) + g(n-1); }

```

### 最小的应用程序
什么是“程序”？教科书上定义：程序是指令的**静态集合**，是存储在磁盘上的一个**可执行文件**。
但是我们程序设计学的第一个程序是什么？对，打印一个 “Hello World” 
```c
#include <stdio.h>

int main(){
    printf("Hello wrold\n");
}
```
分阶段处理 `hello.c`
- **预处理**：`gcc -E hello.c -o hello.i` （展开宏、包含头文件，不编译）
- **编译成汇编**：`gcc -S hello.c -o hello.s`（生成汇编代码）
- **汇编成目标文件**：`gcc -c hello.c -o hello.o`（生成二进制目标文件，不链接）
- **链接成可执行文件**：`gcc hello.o -o hello` （或一步到位：`gcc hello.c -o hello`）
![338](../assets/undefined.png)
但是，这个程序链接后生成可执行文件后一点也不小啊！
其实哪怕是写一个 `int main(){ return 0; }` 最后生成的可执行文件也不小（与我们预期的文件体积不符），因为即使从C语言层面看，确实什么也没干，但是要一个可执行文件能跑起来，还需要一段引导代码-- `_start` 。这段代码是由链接器自动从启动文件（如 `crt0.o`）中拉进来的，而启动文件通常负责：
- 设置 `main` 的 `argc` 、 `argv` 参数
- 清零 `.bss` 段（未初始化全局变量）
- 初始化全局/静态变量
- 调用 `__libc_strat_main` （glibc环境），后者在调用 `main`
- 在 `main` 返回后调用 `exit` ，刷新缓冲区、执行 `atexit` 注册函数等

这些看似“标准”的操作本身就需要不少代码。光是 `__libc_start_main` 和其依赖的 `exit` 等函数，静态链接进来就可能达到几十 KB。

**即使是一个完全空的 `main`，下面这些都会被链接进来：**
- 启动代码（`_start` 及其初始化逻辑）
- 部分 I/O 清理代码（标准输出缓冲区在程序退出时需要刷新，即使你从未显式使用它）
- 动态链接器的存根（如果是动态链接，会有 PLT/GOT 等辅助段）
- 许多与安全、线程局部存储（TLS）相关的默认函数

所以，**代码看起来空，但支撑 C 程序运行的部分一点也不空**。而调用 `printf` 则链接了更多的预编译代码。
`printf` 用法虽然简单，但是却包括了一整个格式化打印系统：
- 格式化字符串解释器（处理 `%d`， `%s`， `%f` 等所有占位符）
- 整数/浮点数转换代码
- 缓存 `I/O` 管理层
- 多字符、locale等支持代码
若使用静态链接上述代码会全部打包进可执行文件。

那如何设计最小的C程序？
思路很直接：抛掉所有不需要的组件，直接与内核对话。
使用内联汇编发起系统调用：
```c
// tiny.c
// 以x86_64 Linux 示例
 void _start() {
    asm volatile(
        "movl $1, %%eax\n"      // write 系统调用号 1
        "movl $1, %%edi\n"      // fd = stdout
        "lea msg(%%rip), %%rsi\n"
        "movl $6, %%edx\n"
        "syscall\n"
        "movl $60, %%eax\n"     // exit 系统调用号 60
        "xorl %%edi, %%edi\n"
        "syscall\n"
        :
        :
        : "rax", "rdi", "rsi", "rdx"
    );
    asm(".section .rodata\nmsg: .string \"HelloWorld\\n\"");
}
```

最后使用 `gcc -nostdlib -nostartfiles -static -s -Os tiny.c -o tiny` 完全脱离标准库编译。

总结就是
1. **默认编译** → 链接器自动添加 `_start` 等启动代码 + 标准库 → 哪怕 `main` 是空的，底座已经很大。
2. 调用 **`printf`** → 进一步拉入庞大的格式化引擎和 I/O 系统。
3. 要瘦身，就得**从入口接管，可逐步丢弃库依赖**：
    - 用 `write` 代替 `printf`（去除格式化引擎，但是启动代码还在）
    - 写自己的 `_start`（去除标准启动文件，但是 libc 还在）
    - 用内联汇编直接系统调用（去除 libc 本身，其实直接写汇编得了🤔，装什么c代码啊）

最后，假如改写 `int main(){ return 0; }` ，可以是
```c
// minimal.c
__attribute__((noreturn)) void _start() {
    __asm__ __volatile__ ( // asm volatile 的严格格式
        "mov $60, %%eax\n" // syscall: exit
        "xor %%edi, %%edi\n" // status: 0
        "syscall"
        : : : "rax", "rdi"
    );
    // 此处永不可达，防止编译器警告
    __builtin_unreachable();
}
```
编译命令 `gcc -nostdlib -static -Os -s minimal.c -o minimal`

补充：
- 常用的分析二进制文件命令
		1. **file命令**  
		    `file a.out`  
		    快速识别文件类型（ELF可执行文件/目标文件等）
		2. **objdump反汇编**  
		    `objdump -d a.out` 查看汇编代码  
		    `objdump -x a.out` 显示文件头信息
		3. **nm查看符号表**  
		    `nm a.out`  
		    显示函数和全局变量符号
		4. **strings提取字符串**  
		    `strings a.out`  
		    列出所有可打印字符串
		5. **readelf工具**（针对ELF格式）  
		    `readelf -a a.out`  
		    显示完整的ELF文件结构

系统调用手册：
[syscalls手册](https://man7.org/linux/man-pages/man2/syscalls.2.html) &  [syscall手册](https://man7.org/linux/man-pages/man2/syscall.2.html)

### 任何程序都是状态机
来，心里默念：“Everything is state machine.”
- 任何程序都在计算机上运行
- 计算机是状态机
- **程序的执行就是状态的变化**

**任何程序=状态机**
- 总是从被操作系统加载开始
    - 通过另一个进程执行 execve 设置为初始状态
- 经历状态机执行 (计算 + syscalls)
    - 进程管理：fork, execve, exit, ...
    - 文件/设备管理：open, close, read, write, ...
    - 存储管理：mmap, brk, ...
- 最终调用 `_exit` (exit_group) 退出

那浏览器、游戏、杀毒软件、病毒这些都是调用API完成所有操作的吗？
回答是肯定的。
亲自看一下应用程序是怎么工作的：
工具程序代表：编译器 (gcc)
- `strace -f gcc a.c` (gcc 会启动其他进程)
    - 可以管道给编辑器 `vim -`
    - 编辑器里还可以 `%!grep`
        - 对于开发者来说，工具的组合是非常重要的

图形界面程序代表：编辑器 (xedit)
- `strace xedit`
    - 图形界面程序和 X-Window 服务器按照 X11 协议通信
    - 虚拟机中的 xedit 将 X11 命令通过 ssh (X11 forwarding) 转发到 Host


## 硬件视角的操作系统
### 硬件 = 只会执行指令的无情状态机
硬件根本不知道有没有操作系统
- 有什么指令就执行什么指令

计算机系统是高度的抽象的，从上层角度只关心提供了什么服务，忽略下层复杂的实现；而下层只会提供服务，不管上层是如何使用的。(降低了复杂性)

### 计算机系统的状态机模型
无情的执行指令的机器：
- 状态：
	- 内存、寄存器的数值
- 初始状态：
	- 由系统设计者规定（一般是所有寄存器清零，PC指向特定地址--Firmware代码地址）
	- CPU Reset--恢复初始状态
- 状态迁移
	- 根据PC取指令

>CPU Reset 将所有寄存器设为一个规范定义的初始值，然后 PC 指向一个固定地址开始取指执行。 在 x86 上：Reset 后 PC 指向 0xFFFFFFF0（ROM 空间的末尾附近）。在这里放置的代码就是 Firmware——操作系统==之前==的 “操作系统”。

上面定义准确，但是缺少细节
- 假如 `jmp .` 机器不就卡死了吗
- 一点应用交互都不可以做

### I/O是状态机与外部世界的接口
CPU通过特定指令（in/out 或者 memory-mapped I/O）与外部设备通信。
`I/O` 使得状态机不再封闭--可以接受外部输入、产生外部输出。

I/O打破了状态机的封闭性：
- 没有 `I/O` ，计算机就是一个自我循环的数学对象
- 有了 `I/O` ，计算机才可以与外部世界交互--访问磁盘、读键盘、写屏幕
同时，操作系统的核心职责之一就是管理这些 `I/O` 设备。

### Firmware
Firmware（固件）的功能就是==配置计算机系统==

CPU Reset后执行的第一段代码就是 Firmware，负责初始化硬件并加载OS。

对于==标准化、遵循统一规范==的计算机系统（x86就是），在电源启动后连续点按特定的键盘按键（该按键品牌间差异很大，如联想Del、戴尔F12）即可进入Firmware的设置（配置）界面，在该界面甚至可以配置CPU的功能开关（如硬件虚拟化）、供电电压、散热风扇转速、接口功能、内存时序……
![](../assets/os-misc-011.webp)

>BIOS（Basic Input/Output System）：传统固件，始于 IBM PC（1981）。16 位实模式，功能有限。 
>UEFI（Unified Extensible Firmware Interface）：现代固件标准。支持 64 位、图形界面、网 络、安全启动（Secure Boot）。本质上是一个小型操作系统。 
>两者的共同点：都是 CPU Reset 后第一个执行的软件，负责初始化硬件并加载操作系统。而Secure Boot、TPM是为了修补安全缺陷--为了可以升级固件而可写入却不受限制，任何获得内核权限的代码都可以破坏固件。

以1983年的IBM PC（PC-DOS 2.0）为例
Firmware（BIOS）会把磁盘的前 `512B` 数据读到内存地址 `0x7C00` ，如果这512字节的最后两字节是 `0x55` `0xAA` ，则认为这是一个合法的boot sector（可引导扇区），CPU就会跳转到 `ox7C00` 开始执行。
>可以自己创建该文件，只要最后两字节符合，CPU就会跳转到该文件地址开始执行（在 bare metal上开发第一步）。
>`(printf "\xeb\xfe"; cat /dev/zero | head -c 508; printf "\x55\xaa") > a.img` 该命令可以创建一个最简单的可引导程序--无限循环跳转到自身（ `oxEE oxFE` 是 x86 的 `jmp .` ），硬件不关心上面跑的是合法程序还是恶意代码。

从实模式到保护模式
x86 CPU Reset 后处于 16 位实模式（Real Mode），寻址空间仅 1MB（寻址能力由**20位的地址总线**决定，而非16位的寄存器）。
操作系统引导的关键步骤之一就是设置 GDT、切换到保护模式（Protected Mode）/长模式（Long Mode），获得完整的 64 位寻址空间和内存保护能力。这就是为什么理解 Firmware 和引导过程如此重要——它是 “从硬件到操作系统” 的桥梁。

从 “裸硬件” 到 “操作系统加载” 的完整链条：
![](../assets/os-misc-006.png)
典型流程（x86）：UEFI -> 引导程序(如GRUB、bootmgfw) -> OS

补充：
**x86的引导链是“一个标准，大家遵守”，而ARM的引导链是“我（厂商）的芯片，我做主”**。
x86追求广泛的兼容性，而ARM追求在特定硬件（尤其是移动设备）上的极致性能和功耗优化，定制化是其核心优势。
RAM设备修改==启动流程==的权限全在厂商手中，例如骁龙芯片内部有一次性可编程寄存器（eFuse）。在工厂烧录时，厂商会写入一个**根公钥的哈希值**并永久熔断。这个值物理上不可改、不可擦。若厂商未开放Root权限，普通消费者甚至不能修改**操作系统启动过程（内核级）**，即无法自定义操作系统。

### 操作系统安全--以CIH病毒为例

![](../assets/os-misc-007.png)

CIH(1998)病毒的核心：中断向量劫持
```c
// 样例代码
void MyVirusStart() {
	__try {
		// 计算特定中断向量(如INT 3)在IDT中的位置
		void** interruptVector = (void**)((char*)idtBase + ...);
		// 保存原始中断处理程序地址，并替换为病毒代码
		void* oldVector = *interruptVector;
		*interruptVector = MyExceptionHook;
		// 触发异常 (主动触发中断)
		// 在CPU响应中断时，会切换到Ring-0并跳转到 MyExceptionHook
		TriggerException(HOOK_EXCEPTION_NUMBER);
		// CIH实现"孔洞搜索":病毒寻找可以填充的PE文件
		// MergeAllVirusCodeSection()
	}
}
```
![](../assets/os-misc-009.jpg)
CIH运行后EEPROM内容原有的数据被覆盖，机器只能修复EEPROM后才能正常工作了。

![553](../assets/os-misc-008.png)

>操作系统安全不仅仅是 “不让恶意程序运行”。如果硬件接口（如 Firmware 写入）没有被正确保护，任何获得内核态权限的代码都可以造成永久性破坏。这就是为什么现代系统有Secure Boot、TPM 等硬件级安全机制。

### 数学视角的操作系统
在了解“软件 (应用)” 和 “硬件 (计算机)” 之后，操作系统就是直接运行在计算机硬件上的程序，它提供了应用程序执行的支撑和一组 API (系统调用)：操作系统内核被加载后，拥有完整计算机的控制权限，包括中断和 I/O 设备，因此可以构造出多个应用程序同时执行的 “假象”。

>**计算是状态空间在离散时间上的迭代。操作系统是物理状态到虚拟状态的同态约束；而编程（代码）是给出转移偏函数的有限公理——其精髓不在于定义‘如何（值域映射）’，而在于界定‘何时（定义域前置谓词）’合法，程序正确性即该偏函数在可达空间上的完全性与不变量保持性。**

在数学视角下：
- 操作系统：状态空间的资源调度器  
	硬件（CPU、内存、外设）构成一个庞大的物理状态空间 $S_{\text{物理}}$ 。操作系统的本质是在此之上构造一个虚拟状态空间 $S_{\text{虚拟}}$ ，并定义一组映射规则（系统调用与中断处理），使得多个并发计算的“时间投影”能在物理硬件上交错执行而互不侵犯。  
	数学上，操作系统提供了一族同态约束 $\phi: S_{\text{物理}} \to S_{\text{虚拟}}$ ，它规定了物理状态如何被**分割、复用与隔离**——即物理资源如何被代数地调度，从而虚拟出多个独立的执行环境。

- 编程的目的：定义状态生成与转移偏函数  
	从数学视角看，编程的唯一目的是**用有限规则定义可能无限的状态空间 $Q$  及其上的转移偏函数** $\delta$ ：
	- **状态空间 $Q$ ** 并非穷举定义，而是由初始状态 $q_0$ 和一组生成规则（归纳定义）所生成。代码给出的是一种**特征函数**，用以判别某个状态是否属于合法状态空间。
	- **转移** 是偏函数 $delta : Q \times \Sigma \rightharpoonup Q$ ，其中  $\Sigma$  为输入符号集。编程就是给出该偏函数的**有限描述**——尽管状态可能无限，描述它的公理（代码）必须是有限的。

- “何时 (When)” 与 “如何 (How)” 的严格对应  
	- **“如何”转移** 对应转移函数的**外延 (extension)**，即具体映射  $(q, \sigma) \mapsto q'$ 。
	- **“何时”允许转移** 对应转移函数的**定义域约束 (domain restriction)**，即前置谓词 $P(q, \sigma)$ 。只有当当前状态  $q$  与输入  $\sigma$  满足 $P$ 时，$\delta(q, \sigma)$  才有定义；否则系统陷入“未定义”，对应数学上的停机或行为无意义。  
	编程的精髓是**界定可定义性**——用前置谓词精确刻画出“在此刻、此状态下何种转移是合法的”，而非仅仅罗列输出的值。

- Bug 与死锁的数学定义  
	在上述框架下，两类典型缺陷可严格刻画：
	- **Bug**：转移函数在某个**可达状态**上未定义。即存在 $q \in \text{Reach}(q_0)$  和  $\sigma$ ，使得前置谓词未被满足， $\delta(q, \sigma)$ 无定义且未被处理，导致系统异常。
	- **死锁 (Deadlock)**：状态空间中出现一个由可达状态构成的非终态回路（强连通分量），一旦进入，系统在无外部干预下便永远在该回路内循环，无法到达任何终态，亦无实质进展。
	**程序正确性**则要求该偏函数在可达状态全集上**完全**（无未定义行为）并**保持关键不变量**——不变量对所有可达状态及转移封闭，从而确保行为始终处于安全边界内。
也许上述的数学角度，是图灵与冯·诺伊曼所看到的纯粹计算本质的计算机系统吧。

至此，我们可以相信，“Everything is state machine”。所以每当有不理解的内容时，可以深吸一口气，心中默念操作系统就是一个状态机，然后再次尝试理解，问题大概率就迎刃而解了。
- 应用视角的操作系统
	- 操作系统 = 对象 + API

- 硬件视角的操作系统
	- 操作系统 = 程序

- 数学视角的操作系统
	- 操作系统 = 状态机

## 程序与进程

- One of the most fundamental abstractions that the OS provides to users: the **process**
- 把物理计算机 “抽象” 成 “虚拟计算机”
    - 程序好像独占计算机运行

虚拟化--操作系统如何让一个CPU“同时”（并发）运行多个程序的

```c
#include <unistd.h>

int main(){
	while(1){
		write(1, "Hello, world!\n");
	}
	retrun 0;
}
```

```c
def main():
	while True:
		sys_write("Hello, World!\n");
```
>补充：
>- 程序既是“人类”的，也是“反人类”的
>- 机器永远是对的
>- 未经过测试的代码永远是错的
>- 函数/方法永远只好做自身的内容，多一点都不要做，多余的部分对于debug来说，很可能是灾难

程序是语义（状态机）的静态描述
- 描述了程序的初始状态
- 定义了迁移规则（约束）
- 程序（动态）运行起来，就成了进程（进程中的进程）
- 同一个程序可以同时运行多份

PROCESS: A PROGRAM in execution.

同时补充一个事实，代码只是文本，只有经过编译或者汇编处理成为机器指令后（计算机可以直接示识别并运行）才是程序。

进程：程序的==运行时的状态==随时间的演进
- 除了程序状态，操作系统还会保存一些额外的（只读）状态
	- 可以尝试获取当前进程的各种信息

程序是静态的代码 + 数据；进程是程序的运行实例（= 程序 + 状态）。在Linux中/proc 文件系统让你能像读文件一样读取进程的全部内部状态——PID、调度策略、内存映射、文件描述符、安全属性。（Linux中 Everything is a file）

### 进程管理系统调用
操作系统 = 状态机的管理者
- 进程管理 = 状态机管理

操作系统通过进程抽象为应用程序提供了独立的执行环境。进程是操作系统中最基本的资源分配单位，它包含程序本身的状态和操作系统内部的状态。操作系统提供了一系列系统调用 (如 Linux 中的 fork、exec、wait 和 exit，Windows 中的 CreateProcess 和TerminateProcess) 来创建、管理和终止进程。


## 进程的地址空间
地址空间的本质：
地址空间 = 进程能访问的所有内存集合

对于C语言程序：
指针 = 地址空间中的某个位置的标签
`*ptr` 就是读写地址空间中方而一个字节。

计算机中没有魔法。进程内存中的每一个字节都有明确的来源：
1. 字节的“出生”：由CPU的ISA
2. 字节的“类型”：有linker决定（.text, .rodata, ...），编译器决定布局为具体的section
3. 字节的“初始化”：有OS的loader + ABI决定
4. Load 程序：建立 .bss ，建立CPU状态（PC，SP），准备运行时数据（argc，argv，envp）

mmap的两种经典用途：
1. 文件映射：把文件内容字节映射到内存，读写内存 = 读写文件。动态链接器（ld.so）就是用mmap把 `.so` 文件映射到进程地址空间。
2. 匿名映射（MAP_ANONYMOUS）：不关联任何文件，纯粹分配内存。malloc对大块内存的分配底层就是mmap

mmap 是操作系统提供的 “地址空间编辑器”——创建映射（mmap）、删除映射（munmap）、修 改权限（mprotect）。MMU 是实现虚拟地址空间的硬件基础。malloc 底层依赖 mmap/brk。

## 操作系统对象
UINX的核心哲学：Everything is a File
在UINX中，几乎所有的操作系统对象都被抽象为“文件”：
- 普通文件（磁盘上的数据）
- 目录（也是一种文件）
- 设备（`/dev/sda`， `/dev/null`， `/dev/urandom`）
- 进程信息（`/proc/[pid]`）
- 网络连接（socket）
- 管道（pipe）
统一接口：open，read，write，close，lseek——一套API操作所有对象

Windows：每类对象都有专用的API
- 文件：CreateFile，WriteFile，SetFilePointer
- 进程：OpenProcess，VirtualQueryEx，ReadProcessMemory

UNIX的方式更简洁但是有时受限；Windows的方式强大但是API数量爆炸。

### 文件描述符
文件描述符（File Descriptor） = 操作系统对象的 “句柄”
文件描述符是一个非负整数，代表进程打开的一个操作系统对象。 
fd = open(path, flags) → 非负整数 
标准约定：
- fd = 0：标准输入（stdin）
- fd = 1：标准输出（stdout）
- fd = 2：标准错误（stderr） 
核心操作： 
- read(fd, buf, n) — 从 fd 读取 n 字节 
- write(fd, buf, n) — 向 fd 写入 n 字节 
- lseek(fd, offset, whence) — 移动文件偏移量 
- close(fd) — 关闭文件描述符

fd是进程级的，不是系统级的
文件描述符是进程独立的，父进程的 fd = 3 和子进程的 fd = 3 可以指向不同的文件。
但fork之后，子进程会继承父进程的所有fd（指向相同的内核文件描述）。
这就是为什么fork之后子进程能继续使用父进程的stdin/stdout。

为什么叫 “句柄”（Handle）？
“句柄” 来自英文 handle——就像门把手。你不需要知道门背后是什么机制（锁芯、铰链），只需要抓住 handle 就能操作它。 文件描述符就是 UNIX 的 handle：你不需要知道 fd=3 背后是磁盘文件、网络 socket 还是管道，用 read/write 就能操作它。

### 管道
管道是UNIX进程间通信的基础--一个内核中的字节缓存流，通过 `pipe()` 创建，fork后父子进程共享。Shell的 `|` 运算符底层就是 ==pipe + fork + dup2 + execve== 的组合。关闭未使用的管道端是避免死锁的关键。

![](../assets/os-misc-010.png)
