stateDiagram-v2
    direction LR
    
    %% 状态定义
    state "s_idle_pwr空闲状态" as IDLE
    state "s_wait_pwr等待长按计时" as WAIT
    state "s_cmd_pwr发送关机指令" as CMD
    state "s_end_pwr等待结束确认" as END

    %% 初始状态
    [*] --> IDLE : Reset

    %% 状态转移
    IDLE --> WAIT : button_negedge = 1(按键按下沿)
    
    WAIT --> CMD : wait_done == 1(按键保持低电平达 2s)
    WAIT --> IDLE : button_out == 1(中途松开按键)

    CMD --> END : cmd_done == 1(命令发送完毕，约16个周期)
    
    END --> IDLE : state_done == 1(检测到电源已关闭 i_power_done 下降沿)
    END --> END : 等待 i_power_done
