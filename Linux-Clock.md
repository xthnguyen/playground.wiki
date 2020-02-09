Clocks that Linux supports

**Real Time Clock (RTC)**
RTC is independent of CPU and hardware chips, it continues to tick even when the PC is off, as it uses a battery to power
Linux uses this clock to derive time and date
RTC can send interupt on IRQ8 at certain frequencies 
```
sudo clock --debug
clock from util-linux 2.23.2
Using /dev interface to clock.
Last drift adjustment done at 0 seconds after 1969
Last calibration done at 0 seconds after 1969
Hardware clock is on UTC time
Assuming hardware clock is kept in UTC time.
Waiting for clock tick...
...got clock tick
Time read from Hardware Clock: 2020/02/08 10:11:19
Hw clock time : 2020/02/08 10:11:19 = 1581156679 seconds since 1969
Sat 08 Feb 2020 21:11:19 AEDT  -0.516630 seconds
```

**Time Stamp Counter (TSC)**
The micro processor can receive signal from external oscillator device via a CLK input pin 
Data can be retrieved via TSC register with rdtsc instruction
The kernel needs to find out the actual frequency of the source during system boot by counting the number of clock signals in a time interval around 5ms

**Programmable Interval Timer (PIT)**
This is a separated circuit from the CPU. This clock generates timer interupt which notifies the kernel some time interval has elapsed. PIT issues this interupt forever at some fixed frequency established by the kernel which can range from 1ms to 10ms. 


**CPU Local Timer (LAPIC)**
This is similar to PIT, but it is hardwired to each CPU core, hence it oscillates at the local CPU frequency (vs PIT uses standard frequency),  and only sends interupt to the local CPU


**High Precision Event Timer (HPET)**
Developed by jointly between Intel and Microsoft. Signal can be get from registers mapped to memory space so reading is slower than TSC. The counter is increased at least 100ns so better than PIT as signal for timer. 
If a system has HPET, physical PIT may not be used.

```
[    0.000000] hpet clockevent registered
[    0.000000] tsc: Fast TSC calibration using PIT
[    0.000000] tsc: Detected 2261.162 MHz processor
[    0.000045] Calibrating delay loop (skipped), value calculated using timer frequency.. 4522.32 BogoMIPS (lpj=2261162)
[    0.000048] pid_max: default: 32768 minimum: 301

```

**Powever Management Timer (ACPI)**
This is prefered over TSC to lower battery power if required. 

