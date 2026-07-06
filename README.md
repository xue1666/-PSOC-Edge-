# -PSOC-Edge-
#include <rtthread.h>
#include <rtdevice.h>

/*========================== 设备名称配置 ==========================*/
/*
 * !!! 重要: 请根据 RT-Thread Studio 中实际生成的 BSP 修改以下定义 !!!
 *
 * 在 RT-Thread Studio 创建工程后:
 *   1. 打开 RT-Thread Settings → 硬件 → 使能 PWM、I2C、UART
 *   2. 编译后在终端输入 `list_device` 查看实际设备名
 *   3. 根据实际设备名修改下面的宏
 */

/*---- 舵机 PWM ----*/
#define SERVO_PWM_DEV           "pwm0"          /* PWM设备名            */
#define SERVO_PWM_CHANNEL       0               /* PWM通道号            */

/*---- DS3231 I2C ----*/
#define DS3231_I2C_DEV          "i2c0"          /* I2C设备名            */
#define DS3231_ADDR             0x68            /* DS3231 7位I2C地址    */

/*---- 语音模块 UART ----*/
#define VOICE_UART_DEV          "uart1"         /* 串口设备名           */

/*---- 调试 UART (PC串口助手) ----*/
#define DBG_UART_DEV            "uart0"         /* 调试串口(可选)       */
/* 如果不需要调试串口输出, 注释掉下面这行 */
/* #define DBG_ENABLE */


/*========================== 系统常量 ==========================*/

/* 舵机角度 (SG90S: 1ms=45°, 1.5ms=90°, 2ms=135°) */
#define ANGLE_ON                135             /* 开灯角度             */
#define ANGLE_OFF               45              /* 关灯角度             */
#define ANGLE_MID               90              /* 居中角度             */

/*
 * PWM 参数 (RT-Thread PWM API使用纳秒单位):
 *   SG90S 控制周期 20ms = 20,000,000 ns
 *   脉宽范围 0.5ms~2.5ms = 500,000~2,500,000 ns
 *   45° = 1.0ms = 1,000,000 ns
 *   90° = 1.5ms = 1,500,000 ns
 *   135°= 2.0ms = 2,000,000 ns
 */
#define PWM_PERIOD_NS           20000000UL      /* 20ms 周期            */
#define PWM_0DEG_NS             500000UL        /* 0.5ms (0°)          */
#define PWM_180DEG_NS           2500000UL       /* 2.5ms (180°)        */

/* 角度→脉宽(ns) 公式 */
#define ANGLE2PULSE(d)          (PWM_0DEG_NS + (PWM_180DEG_NS - PWM_0DEG_NS) * (d) / 180)

/* 语音指令码 */
#define CMD_ON                  0x01            /* 立即开灯             */
#define CMD_OFF                 0x11            /* 立即关灯             */
#define CMD_DLY5_ON             0x02            /* 5秒后开灯            */
#define CMD_DLY5_OFF            0x12            /* 5秒后关灯            */
#define CMD_DLY15_ON            0x03            /* 15分钟后开灯         */
#define CMD_DLY15_OFF           0x13            /* 15分钟后关灯         */
#define CMD_D8_ON               0x04            /* 每日8:00开灯         */
#define CMD_D8_OFF              0x14            /* 每日8:00关灯         */
#define CMD_D20_ON              0x05            /* 每日20:00开灯        */
#define CMD_D20_OFF             0x15            /* 每日20:00关灯        */

/* 串口时间设定协议: AA HH MM SS */
#define TIME_SET_MAGIC          0xAA            /* 时间设定起始字节     */

/* 首次上电是否写入DS3231时间 (1=写入, 0=不写) */
#define SET_TIME_ON_BOOT        0

/*========================== 舵机 PWM 控制 ==========================*/

static struct rt_device_pwm *g_pwm_dev = RT_NULL;   /* PWM设备句柄   */

/**
 * @brief  设置舵机角度 (0~180°)
 * @param  deg  目标角度
 */
static void servo_set_angle(rt_uint8_t deg)
{
    rt_uint32_t pulse;

    /* 限幅 */
    if (deg > 180) deg = 180;

    /* 角度→脉宽(ns) */
    pulse = ANGLE2PULSE(deg);

    /* 设置PWM: 周期20ms, 脉宽=计算值 */
    rt_pwm_set(g_pwm_dev, SERVO_PWM_CHANNEL, PWM_PERIOD_NS, pulse);
    rt_pwm_enable(g_pwm_dev, SERVO_PWM_CHANNEL);
}

/**
 * @brief  开灯 (舵机转至135°)
 */
static void servo_on(void)
{
    servo_set_angle(ANGLE_ON);
}

/**
 * @brief  关灯 (舵机转至45°)
 */
static void servo_off(void)
{
    servo_set_angle(ANGLE_OFF);
}

/**
 * @brief  上电自检: 90°→45°→135°→90°, 确认舵机正常
 */
static void servo_self_test(void)
{
    rt_kprintf("[SERVO] Self-test start...\n");

    servo_set_angle(90);
    rt_thread_mdelay(500);

    servo_set_angle(45);
    rt_thread_mdelay(500);

    servo_set_angle(135);
    rt_thread_mdelay(500);

    servo_set_angle(90);
    rt_thread_mdelay(500);

    rt_kprintf("[SERVO] Self-test OK\n");
}

/**
 * @brief  初始化舵机 PWM
 * @return RT_EOK 成功, -RT_ERROR 失败
 */
static rt_err_t servo_init(void)
{
    g_pwm_dev = (struct rt_device_pwm *)rt_device_find(SERVO_PWM_DEV);
    if (g_pwm_dev == RT_NULL) {
        rt_kprintf("[ERROR] PWM device '%s' not found!\n", SERVO_PWM_DEV);
        rt_kprintf("[HINT]  Enable PWM in RT-Thread Settings, then check device name via 'list_device'\n");
        return -RT_ERROR;
    }

    /* 先设PWM为居中角度 */
    rt_pwm_set(g_pwm_dev, SERVO_PWM_CHANNEL, PWM_PERIOD_NS, ANGLE2PULSE(90));
    rt_pwm_enable(g_pwm_dev, SERVO_PWM_CHANNEL);

    rt_kprintf("[SERVO] PWM initialized (%s, channel %d)\n", SERVO_PWM_DEV, SERVO_PWM_CHANNEL);
    return RT_EOK;
}


/*========================== DS3231 RTC 驱动 (I2C) ==========================*/

static struct rt_i2c_bus_device *g_i2c_dev = RT_NULL;  /* I2C设备句柄 */
static rt_uint8_t g_hour   = 0;      /* 当前时 (0~23, BCD→DEC) */
static rt_uint8_t g_min    = 0;      /* 当前分 (0~59)           */
static rt_uint8_t g_sec    = 0;      /* 当前秒 (0~59)           */
static rt_uint8_t g_rtc_ok = 0;      /* DS3231是否存在          */

/**
 * @brief  BCD码→十进制
 */
static rt_uint8_t bcd2dec(rt_uint8_t bcd)
{
    return (bcd >> 4) * 10 + (bcd & 0x0F);
}

/**
 * @brief  十进制→BCD码
 */
static rt_uint8_t dec2bcd(rt_uint8_t dec)
{
    return ((dec / 10) << 4) | (dec % 10);
}

/**
 * @brief  读取DS3231单个寄存器
 * @param  reg  寄存器地址 (0x00=秒, 0x01=分, 0x02=时)
 * @return 寄存器值 (未转换)
 */
static rt_uint8_t ds3231_read_reg(rt_uint8_t reg)
{
    struct rt_i2c_msg msgs[2];
    rt_uint8_t val = 0;

    if (g_i2c_dev == RT_NULL) return 0;

    /* 消息1: 写入寄存器地址 */
    msgs[0].addr  = DS3231_ADDR;
    msgs[0].flags = RT_I2C_WR;
    msgs[0].buf   = &reg;
    msgs[0].len   = 1;

    /* 消息2: 读取寄存器值 */
    msgs[1].addr  = DS3231_ADDR;
    msgs[1].flags = RT_I2C_RD;
    msgs[1].buf   = &val;
    msgs[1].len   = 1;

    if (rt_i2c_transfer(g_i2c_dev, msgs, 2) == 2)
        return val;

    return 0;
}

/**
 * @brief  写入DS3231多个寄存器
 * @param  reg   起始寄存器地址
 * @param  data  数据缓冲区
 * @param  len   数据长度
 * @return RT_EOK 成功, -RT_ERROR 失败
 */
static rt_err_t ds3231_write_regs(rt_uint8_t reg, rt_uint8_t *data, rt_uint8_t len)
{
    struct rt_i2c_msg msgs[1];
    rt_uint8_t buf[8];          /* 最多写7个寄存器(秒~年) + 1地址 */
    rt_uint8_t i;

    if (g_i2c_dev == RT_NULL) return -RT_ERROR;
    if (len > 7) return -RT_ERROR;

    buf[0] = reg;
    for (i = 0; i < len; i++)
        buf[i + 1] = data[i];

    msgs[0].addr  = DS3231_ADDR;
    msgs[0].flags = RT_I2C_WR;
    msgs[0].buf   = buf;
    msgs[0].len   = len + 1;

    if (rt_i2c_transfer(g_i2c_dev, msgs, 1) == 1)
        return RT_EOK;

    return -RT_ERROR;
}

/**
 * @brief  读取DS3231当前时间 (秒+分+时, 一次I2C批量读)
 * @note   读取时间寄存器 0x00~0x02, BCD自动转十进制
 */
static void ds3231_read_time(void)
{
    struct rt_i2c_msg msgs[2];
    rt_uint8_t reg = 0x00;
    rt_uint8_t buf[3] = {0};

    if (g_i2c_dev == RT_NULL) return;

    /* 消息1: 写入起始寄存器地址 0x00 */
    msgs[0].addr  = DS3231_ADDR;
    msgs[0].flags = RT_I2C_WR;
    msgs[0].buf   = &reg;
    msgs[0].len   = 1;

    /* 消息2: 连续读取3字节 (秒, 分, 时) */
    msgs[1].addr  = DS3231_ADDR;
    msgs[1].flags = RT_I2C_RD;
    msgs[1].buf   = buf;
    msgs[1].len   = 3;

    if (rt_i2c_transfer(g_i2c_dev, msgs, 2) != 2) return;

    g_sec  = bcd2dec(buf[0] & 0x7F);
    g_min  = bcd2dec(buf[1] & 0x7F);
    g_hour = bcd2dec(buf[2] & 0x3F);
}

/**
 * @brief  设置DS3231时间
 * @param  h  时 (0~23)
 * @param  m  分 (0~59)
 * @param  s  秒 (0~59)
 */
static void ds3231_set_time(rt_uint8_t h, rt_uint8_t m, rt_uint8_t s)
{
    rt_uint8_t data[7];

    data[0] = dec2bcd(s);                   /* 秒     */
    data[1] = dec2bcd(m);                   /* 分     */
    data[2] = dec2bcd(h);                   /* 时     */
    data[3] = 1;                            /* 星期=1 (周一)      */
    data[4] = 1;                            /* 日=1               */
    data[5] = 1;                            /* 月=1               */
    data[6] = 0x26;                         /* 年=26 (2026)       */

    if (ds3231_write_regs(0x00, data, 7) == RT_EOK) {
        rt_kprintf("[DS3231] Time set: %02d:%02d:%02d\n", h, m, s);
    }
}

/**
 * @brief  探测DS3231是否存在
 * @return 1=存在, 0=不存在
 */
static rt_uint8_t ds3231_probe(void)
{
    rt_uint8_t val;

    if (g_i2c_dev == RT_NULL) return 0;

    val = ds3231_read_reg(0x00);            /* 读秒寄存器 */
    /* 如果读到0xFF或0x00, 说明设备可能不存在 */
    /* 但秒寄存器正常值也是0x00~0x59, 所以这不是绝对可靠的探测 */
    /* 结合I2C transfer返回值判断更准确 */
    if (val == 0xFF) return 0;
    return 1;
}

/**
 * @brief  初始化I2C和DS3231
 * @return RT_EOK 成功, -RT_ERROR 失败
 */
static rt_err_t ds3231_init(void)
{
    g_i2c_dev = (struct rt_i2c_bus_device *)rt_device_find(DS3231_I2C_DEV);
    if (g_i2c_dev == RT_NULL) {
        rt_kprintf("[WARN]  I2C device '%s' not found, RTC disabled\n", DS3231_I2C_DEV);
        rt_kprintf("[HINT]  Enable I2C in RT-Thread Settings, then check 'list_device'\n");
        g_rtc_ok = 0;
        return -RT_ERROR;
    }

    /* 探测 DS3231 */
    g_rtc_ok = ds3231_probe();
    if (g_rtc_ok) {
        ds3231_read_time();
        rt_kprintf("[DS3231] Found! Current time: %02d:%02d:%02d\n", g_hour, g_min, g_sec);
    } else {
        rt_kprintf("[WARN]  DS3231 not detected on I2C bus\n");
    }

#if SET_TIME_ON_BOOT
    /* 首次上电写入一次时间, 之后注释掉并重新编译 */
    if (g_rtc_ok) {
        ds3231_set_time(20, 10, 0);
        rt_kprintf("[DS3231] Boot-time set: 20:10:00\n");
    }
#endif

    return g_rtc_ok ? RT_EOK : -RT_ERROR;
}


/*========================== 语音模块 UART 通信 ==========================*/

static rt_device_t  g_uart_dev = RT_NULL;     /* UART设备句柄     */
static struct rt_semaphore g_rx_sem;           /* 接收信号量       */

/* 串口时间设定状态机: 0=指令模式, 1~3=接收HH/MM/SS, 4=待写入 */
static rt_uint8_t g_tm_state = 0;
static rt_uint8_t g_tm_buf[3];

/**
 * @brief  UART接收回调 — 数据到来时释放信号量
 */
static rt_err_t uart_rx_indicate(rt_device_t dev, rt_size_t size)
{
    rt_sem_release(&g_rx_sem);
    return RT_EOK;
}

/**
 * @brief  发送单字节 (调试/确认用)
 */
static void uart_send_byte(rt_uint8_t dat)
{
    if (g_uart_dev)
        rt_device_write(g_uart_dev, 0, &dat, 1);
}

/**
 * @brief  发送字符串
 */
static void uart_send_str(const char *str)
{
    if (g_uart_dev)
        rt_device_write(g_uart_dev, 0, str, rt_strlen(str));
}

/**
 * @brief  解析从SU-03T接收到的字节
 * @param  d  接收字节
 *
 * 两种协议:
 *   1. 时间设定:  AA HH MM SS (XCOM HEX发送)
 *   2. 语音指令:  单字节 0x01~0x15
 *
 * @return 1=指令就绪, 0=无需处理
 */
static rt_uint8_t parse_rx_byte(rt_uint8_t d, rt_uint8_t *cmd_out)
{
    /*---- 时间设定协议: AA HH MM SS ----*/
    if (d == TIME_SET_MAGIC && g_tm_state == 0) {
        g_tm_state = 1;
        return 0;
    }
    if (g_tm_state >= 1 && g_tm_state <= 3) {
        g_tm_buf[g_tm_state - 1] = d;
        g_tm_state++;
        if (g_tm_state > 3) {
            g_tm_state = 4;                 /* 通知主循环写入时间 */
        }
        return 0;
    }

    /*---- 语音指令码解析 ----*/
    switch (d) {
        case CMD_ON:
        case CMD_OFF:
        case CMD_DLY5_ON:
        case CMD_DLY5_OFF:
        case CMD_DLY15_ON:
        case CMD_DLY15_OFF:
        case CMD_D8_ON:
        case CMD_D8_OFF:
        case CMD_D20_ON:
        case CMD_D20_OFF:
            *cmd_out = d;
            return 1;

        default:
            break;
    }

    return 0;
}

/**
 * @brief  初始化语音模块串口
 * @return RT_EOK 成功, -RT_ERROR 失败
 */
static rt_err_t voice_uart_init(void)
{
    struct serial_configure config = RT_SERIAL_CONFIG_DEFAULT;

    /* 查找串口设备 */
    g_uart_dev = rt_device_find(VOICE_UART_DEV);
    if (g_uart_dev == RT_NULL) {
        rt_kprintf("[ERROR] UART device '%s' not found!\n", VOICE_UART_DEV);
        rt_kprintf("[HINT]  Enable UART in RT-Thread Settings, then check 'list_device'\n");
        return -RT_ERROR;
    }

    /* 配置串口: 9600-8-N-1 (与SU-03T匹配) */
    config.baud_rate = BAUD_RATE_9600;
    config.data_bits = DATA_BITS_8;
    config.stop_bits = STOP_BITS_1;
    config.parity    = PARITY_NONE;
    config.bufsz     = 64;
    rt_device_control(g_uart_dev, RT_DEVICE_CTRL_CONFIG, &config);

    /* 初始化接收信号量 */
    rt_sem_init(&g_rx_sem, "rx_sem", 0, RT_IPC_FLAG_FIFO);

    /* 以中断接收模式打开串口 */
    rt_device_open(g_uart_dev, RT_DEVICE_FLAG_INT_RX);

    /* 设置接收回调 */
    rt_device_set_rx_indicate(g_uart_dev, uart_rx_indicate);

    rt_kprintf("[UART]  Voice module UART initialized (%s, 9600-8-N-1)\n", VOICE_UART_DEV);
    return RT_EOK;
}


/*========================== 延时任务定时器 ==========================*/

/**
 * @brief  延时任务数据结构
 */
typedef struct {
    rt_timer_t  timer;          /* RT-Thread 定时器句柄 */
    rt_uint8_t  action;         /* 触发时执行的指令       */
} delay_task_t;

/**
 * @brief  延时任务超时回调 — 执行对应的指令
 */
static void delay_task_timeout(void *parameter)
{
    rt_uint8_t cmd = (rt_uint32_t)(rt_size_t)parameter;

    switch (cmd) {
        case CMD_ON:
            servo_on();
            uart_send_str("CMD: Delay -> ON\r\n");
            break;
        case CMD_OFF:
            servo_off();
            uart_send_str("CMD: Delay -> OFF\r\n");
            break;
        default:
            break;
    }
}

/**
 * @brief  创建延时任务
 * @param  action   触发时执行的动作 (CMD_ON 或 CMD_OFF)
 * @param  delay_s  延时秒数
 *
 * 使用RT-Thread软件定时器实现, 一次性触发, 自动删除
 */
static void delay_task_create(rt_uint8_t action, rt_uint32_t delay_s)
{
    rt_timer_t timer;
    char name[16];

    rt_snprintf(name, sizeof(name), "dly%c%lu",
                (action == CMD_ON) ? 'N' : 'F', delay_s);

    timer = rt_timer_create(name,
                             delay_task_timeout,
                             (void *)(rt_size_t)action,
                             delay_s * RT_TICK_PER_SECOND,
                             RT_TIMER_FLAG_ONE_SHOT | RT_TIMER_FLAG_SOFT_TIMER);

    if (timer != RT_NULL) {
        rt_timer_start(timer);
        rt_kprintf("[TASK]  Delay %lu seconds -> %s\n",
                   delay_s, (action == CMD_ON) ? "ON" : "OFF");
    }
}


/*========================== 每日定时任务 ==========================*/

/*
 * 每日任务状态 (最多4个: 8:00开/关, 20:00开/关)
 * 用简单数组管理, 避免C51时代的复杂结构体
 */
#define MAX_DAILY_TASKS     4

typedef struct {
    rt_uint8_t active;      /* 是否已激活             */
    rt_uint8_t action;      /* 触发动作               */
    rt_uint8_t hour;        /* 目标时                 */
    rt_uint8_t minute;      /* 目标分                 */
    rt_uint8_t triggered;   /* 当前分钟是否已触发      */
} daily_task_t;

static daily_task_t g_daily[MAX_DAILY_TASKS];

/**
 * @brief  添加每日定时任务
 */
static void daily_task_add(rt_uint8_t action, rt_uint8_t hour, rt_uint8_t minute)
{
    rt_uint8_t i;

    for (i = 0; i < MAX_DAILY_TASKS; i++) {
        if (!g_daily[i].active) {
            g_daily[i].active    = 1;
            g_daily[i].action    = action;
            g_daily[i].hour      = hour;
            g_daily[i].minute    = minute;
            g_daily[i].triggered = 0;
            rt_kprintf("[TASK]  Daily %02d:%02d -> %s\n",
                       hour, minute, (action == CMD_ON) ? "ON" : "OFF");
            return;
        }
    }

    rt_kprintf("[WARN]  Daily task table full, cannot add %02d:%02d\n", hour, minute);
}

/**
 * @brief  每日任务检查 (每秒调用一次)
 * @note   在RTC定时器回调中调用, 或主循环中每秒调用
 */
static void daily_task_check(void)
{
    rt_uint8_t i;

    if (!g_rtc_ok) return;              /* DS3231不存在则跳过 */

    ds3231_read_time();                 /* 刷新时间 */

    for (i = 0; i < MAX_DAILY_TASKS; i++) {
        if (!g_daily[i].active)
            continue;

        if (g_hour == g_daily[i].hour && g_min == g_daily[i].minute) {
            if (!g_daily[i].triggered) {
                g_daily[i].triggered = 1;

                if (g_daily[i].action == CMD_ON) {
                    servo_on();
                    uart_send_str("CMD: Daily Task -> ON\r\n");
                } else {
                    servo_off();
                    uart_send_str("CMD: Daily Task -> OFF\r\n");
                }
            }
        } else {
            g_daily[i].triggered = 0;   /* 离开目标分钟, 复位 */
        }
    }
}

/* RTC 定时器句柄 */
static rt_timer_t g_rtc_timer = RT_NULL;

/**
 * @brief  RTC定时器回调 (每秒触发)
 */
static void rtc_timer_callback(void *parameter)
{
    /* 读取 DS3231 时间 */
    ds3231_read_time();

    /* 发送时间广播: EE HH MM SS (兼容原51版本调试输出) */
    uart_send_byte(0xEE);
    uart_send_byte(g_hour);
    uart_send_byte(g_min);
    uart_send_byte(g_sec);

    /* 检查每日定时任务 */
    daily_task_check();
}

/**
 * @brief  启动RTC周期定时器
 */
static void rtc_timer_start(void)
{
    g_rtc_timer = rt_timer_create("rtc_tick",
                                   rtc_timer_callback,
                                   RT_NULL,
                                   RT_TICK_PER_SECOND,        /* 1秒周期 */
                                   RT_TIMER_FLAG_PERIODIC | RT_TIMER_FLAG_SOFT_TIMER);

    if (g_rtc_timer != RT_NULL) {
        rt_timer_start(g_rtc_timer);
        rt_kprintf("[RTC]   Periodic timer started (1s interval)\n");
    } else {
        rt_kprintf("[ERROR] Failed to create RTC timer\n");
    }
}


/*========================== 指令执行 ==========================*/

/**
 * @brief  执行语音指令
 * @param  cmd  指令码 (0x01~0x15)
 *
 * 与51版本 exec() 函数功能完全一致:
 *   - 立即指令: 直接控制舵机
 *   - 延时指令: 创建RT-Thread软件定时器
 *   - 每日指令: 注册到 daily_task 表
 */
static void exec_command(rt_uint8_t cmd)
{
    switch (cmd) {

        case CMD_ON:
            servo_on();
            uart_send_str("CMD: ON\r\n");
            break;

        case CMD_OFF:
            servo_off();
            uart_send_str("CMD: OFF\r\n");
            break;

        case CMD_DLY5_ON:
            delay_task_create(CMD_ON, 5);
            uart_send_str("CMD: Delay 5s -> ON\r\n");
            break;

        case CMD_DLY5_OFF:
            delay_task_create(CMD_OFF, 5);
            uart_send_str("CMD: Delay 5s -> OFF\r\n");
            break;

        case CMD_DLY15_ON:
            delay_task_create(CMD_ON, 15 * 60);
            uart_send_str("CMD: Delay 15min -> ON\r\n");
            break;

        case CMD_DLY15_OFF:
            delay_task_create(CMD_OFF, 15 * 60);
            uart_send_str("CMD: Delay 15min -> OFF\r\n");
            break;

        case CMD_D8_ON:
            daily_task_add(CMD_ON, 8, 0);
            uart_send_str("CMD: Daily 8:00 ON\r\n");
            break;

        case CMD_D8_OFF:
            daily_task_add(CMD_OFF, 8, 0);
            uart_send_str("CMD: Daily 8:00 OFF\r\n");
            break;

        case CMD_D20_ON:
            daily_task_add(CMD_ON, 20, 0);
            uart_send_str("CMD: Daily 20:00 ON\r\n");
            break;

        case CMD_D20_OFF:
            daily_task_add(CMD_OFF, 20, 0);
            uart_send_str("CMD: Daily 20:00 OFF\r\n");
            break;

        default:
            break;
    }
}


/*========================== 主控制线程 ==========================*/

/* 线程栈大小 */
#define MAIN_THREAD_STACK_SIZE  2048
#define MAIN_THREAD_PRIORITY    20

/**
 * @brief  主控制线程入口
 *
 * 职责:
 *   1. 初始化所有外设
 *   2. 执行上电自检和调试输出
 *   3. 主循环: 等待UART数据 → 解析指令 → 执行
 */
static void voice_switch_thread_entry(void *parameter)
{
    rt_err_t  ret;
    rt_uint8_t i;

    rt_kprintf("\n");
    rt_kprintf("╔══════════════════════════════════════╗\n");
    rt_kprintf("║  Voice Switch v6.0 (PSoC E84)       ║\n");
    rt_kprintf("║  RT-Thread + Edgi Talk              ║\n");
    rt_kprintf("╚══════════════════════════════════════╝\n\n");

    /*--------- 1. 初始化舵机 PWM ---------*/
    ret = servo_init();
    if (ret != RT_EOK) {
        rt_kprintf("[FATAL] Servo PWM init failed, system halted\n");
        return;
    }

    /*--------- 2. 初始化 I2C + DS3231 ---------*/
    ret = ds3231_init();
    if (ret == RT_EOK) {
        rt_kprintf("[INFO]  RTC enabled\n");

        /* 发送 DS3231 探测结果: DD 01(OK) / DD 00(无) */
        uart_send_byte(0xDD);
        uart_send_byte(0x01);
    } else {
        rt_kprintf("[INFO]  RTC disabled, daily tasks will NOT work\n");
        uart_send_byte(0xDD);
        uart_send_byte(0x00);
    }

    /*--------- 3. 初始化语音模块 UART ---------*/
    ret = voice_uart_init();
    if (ret != RT_EOK) {
        rt_kprintf("[FATAL] Voice UART init failed, system halted\n");
        return;
    }

    /*--------- 4. 启动调试输出 ---------*/
    rt_thread_mdelay(100);
    uart_send_byte(0xAA);               /* 启动标记 AA BB CC */
    uart_send_byte(0xBB);
    uart_send_byte(0xCC);

    /*--------- 5. 每日任务表清零 ---------*/
    for (i = 0; i < MAX_DAILY_TASKS; i++) {
        g_daily[i].active = 0;
    }

    /*--------- 6. 舵机上电自检 ---------*/
    servo_self_test();

    /*--------- 7. 启动 RTC 周期定时器 ---------*/
    if (g_rtc_ok) {
        rtc_timer_start();
    }

    uart_send_str("\r\nMCU Voice Switch v6.0 Ready (RT-Thread + PSoC E84)\r\n");
    rt_kprintf("[MAIN]  System ready, waiting for voice commands...\n");

    /*--------- 8. 主循环 ---------*/
    while (1) {
        rt_uint8_t rx_byte;
        rt_uint8_t cmd;
        rt_uint8_t has_cmd;

        /* 等待串口数据 (带超时, 以便周期性检查) */
        if (rt_sem_take(&g_rx_sem, RT_TICK_PER_SECOND) != RT_EOK) {
            /* 超时: 无新数据, 继续循环 */
            continue;
        }

        /* 读取所有可用字节 */
        while (rt_device_read(g_uart_dev, 0, &rx_byte, 1) == 1) {

            has_cmd = parse_rx_byte(rx_byte, &cmd);

            /*---- 处理时间设定 (ISR只置标志, 主循环执行I2C写入) ----*/
            if (g_tm_state == 4) {
                g_tm_state = 0;
                if (g_rtc_ok) {
                    ds3231_set_time(g_tm_buf[0], g_tm_buf[1], g_tm_buf[2]);
                    uart_send_byte(0xFF);       /* FF = 写入成功确认 */
                }
            }

            /*---- 处理语音指令 ----*/
            if (has_cmd) {
                exec_command(cmd);
            }
        }
    }
}


/*========================== 导出到 MSH ==========================*/

/**
 * @brief  启动语音开关系统
 *
 * MSH命令: voice_switch_start
 * 在终端中输入此命令即可启动系统
 */
static int voice_switch_start(void)
{
    rt_thread_t tid;

    tid = rt_thread_create("voice_sw",
                            voice_switch_thread_entry,
                            RT_NULL,
                            MAIN_THREAD_STACK_SIZE,
                            MAIN_THREAD_PRIORITY,
                            10);

    if (tid != RT_NULL) {
        rt_thread_startup(tid);
        rt_kprintf("[BOOT] Voice Switch thread started\n");
        return 0;
    }

    rt_kprintf("[BOOT] Error: thread creation failed\n");
    return -1;
}
MSH_CMD_EXPORT(voice_switch_start, Start Voice Switch system);


/*========================== 自动启动 (可选) ==========================*/

/*
 * 若需要在系统启动后自动运行, 取消下面注释:
 *
 * static int auto_start(void)
 * {
 *     return voice_switch_start();
 * }
 * INIT_APP_EXPORT(auto_start);
 */


/*========================== 手动控制命令 (调试用) ==========================*/

#ifdef DBG_ENABLE

/**
 * @brief  手动开灯 (MSH: sv_on)
 */
static int cmd_sv_on(void)
{
    servo_on();
    rt_kprintf("Servo: ON (135°)\n");
    return 0;
}
MSH_CMD_EXPORT(cmd_sv_on, Turn switch ON manually);

/**
 * @brief  手动关灯 (MSH: sv_off)
 */
static int cmd_sv_off(void)
{
    servo_off();
    rt_kprintf("Servo: OFF (45°)\n");
    return 0;
}
MSH_CMD_EXPORT(cmd_sv_off, Turn switch OFF manually);

/**
 * @brief  读取DS3231时间 (MSH: rtc_read)
 */
static int cmd_rtc_read(void)
{
    if (!g_rtc_ok) {
        rt_kprintf("DS3231 not available\n");
        return -1;
    }
    ds3231_read_time();
    rt_kprintf("DS3231 Time: %02d:%02d:%02d\n", g_hour, g_min, g_sec);
    return 0;
}
MSH_CMD_EXPORT(cmd_rtc_read, Read DS3231 current time);

#endif /* DBG_ENABLE */
