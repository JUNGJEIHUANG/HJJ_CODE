
# 强制断电模块状态机

```mermaid
stateDiagram-v2
    direction LR  // 横向布局
    % 状态定义
    [*] --> IDLE : 复位
    IDLE : 空闲状态（s_idle_pwr）
    WAIT : 等待长按计时（s_wait_pwr）
    CMD : 发送关机指令（s_cmd_pwr）
    END : 等待结束确认（s_end_pwr）

    % 状态转移
    IDLE --> WAIT : button_negedge=1（按键按下）
    WAIT --> CMD : wait_done=1（按键保持低电平达2s）
    WAIT --> IDLE : button_out=1（中途松开按键）
    CMD --> END : cmd_done=1（命令发送完毕，约16个周期）
    END --> IDLE : state_done=1（检测到电源已关闭）
    END --> END : 等待i_power_done
