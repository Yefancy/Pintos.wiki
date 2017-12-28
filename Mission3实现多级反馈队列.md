对于文档参考的实现64个就绪队列，其实可以不用实现，维持2中实现的优先级调度即可
B.D5 小结
以下公式总结了实现调度程序所需的计算。

每个线程在-20到20之间都有一个很好的值，直接在它的控制之下。每个线程也有一个优先级，在0（PRI_MIN）到63（PRI_MAX）之间，每4tick使用以下公式重新计算：

1. nice值 nice值越高 意味着对CPU需求度越低 甘愿放弃优先级
priority = PRI_MAX- （recent_cpu / 4） - （nice * 2）。
recent_cpu测量线程最近收到的CPU时间量。在每个计时器tick（中断？），正在运行的线程的recent_cpu 递增1.每TIMER_FREQ（1秒）线程的recent_cpu 以这种方式更新：
recent_cpu =（2 * load_avg）/（2 * load_avg + 1）* recent_cpu + nice。
load_avg估计在过去几分钟内准备好运行的线程的平均线程数。它在引导时被初始化为0，每秒重新计算一次，如下所示：
load_avg =（59/60）* load_avg +（1/60）* ready_threads。
ready_threads是正在运行或准备好在更新时运行的线程数（不包括空闲线程）。

2. 在thread.h中结构体thread中
增加最近接受的时间片衡量：
float_t recent_cpu;  
增加nice值即衡量一个线程的友好性：
int nice;
在thread.h中增加获取load_avg源函数thread_get_load_avg_src的声明：
float_t *thread_get_load_avg_src();
在thread.c中加入估计在过去几分钟内准备好运行的线程的平均线程数的全局变量：
float_t load_avg;
在init_thread增加结构体新增成员的初始化：
t->nice = 0;
t->recent_cpu = MU_CONST (0);
在thread_start中增加对load_avg初始化：
load_avg = MU_CONST (0); //load_avg在引导时被初始化为0

`static void`
`timer_interrupt (struct intr_frame *args UNUSED)`
`{`
  `if (是多级反馈调度)`
   `{`
    `recent_cpu增加1`
    `每一秒钟，设置load_avg，recent_cpu`
    `每四ticks，更新优先级`
   `}`
`}`

