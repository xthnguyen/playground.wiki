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

```
[    0.000000] hpet clockevent registered
[    0.000000] tsc: Fast TSC calibration using PIT
[    0.000000] tsc: Detected 2261.162 MHz processor
[    0.000045] Calibrating delay loop (skipped), value calculated using timer frequency.. 4522.32 BogoMIPS (lpj=2261162)
[    0.000048] pid_max: default: 32768 minimum: 301


[    1.976864] tsc: Refined TSC clocksource calibration: 2260.999 MHz
[    1.976907] Switched to clocksource tsc

```

**Programmable Interval Timer (PIT)**
This is a separated circuit from the CPU. This clock generates timer interrupt which notifies the kernel some time interval has elapsed. PIT issues this interrupt forever at some fixed frequency established by the kernel which can range from 1ms to 10ms. 


**Advanced Programmable Interrupt Controller (APIC)/CPU Local Timer (LAPIC)**
APIC can come with an LAPIC and an I/O APIC on system bus. LAPIC is similar to PIT, but it is hardwired to each CPU core, hence it oscillates at the local CPU frequency (vs PIT uses standard frequency),  and only sends interupt to the local CPU


**High Precision Event Timer (HPET)**
Developed by jointly between Intel and Microsoft. Signal can be get from registers mapped to memory space so reading is slower than TSC. The counter is increased at least 100ns so better than PIT as signal for timer. 
If a system has HPET, physical PIT may not be used.

```
[    0.000000] hpet clockevent registered

[    0.499156] hpet0: at MMIO 0xfed00000, IRQs 2, 8, 0, 0
[    0.499161] hpet0: 4 comparators, 64-bit 14.318180 MHz counter
[    0.501181] amd_nb: Cannot enumerate AMD northbridges
[    0.501228] Switched to clocksource hpet

```

**Powever Management Timer (ACPI)**
This is another clock device on motherboard, and is prefered over TSC to lower battery power if required. 

Suppport clocks on an example system:
```
cat /sys/devices/system/clocksource/clocksource0/available_clocksource
tsc hpet acpi_pm


cat /boot/config-`uname -r` | grep HIGH_RES_TIMERS
CONFIG_HIGH_RES_TIMERS=y

cat /proc/timer_list | grep hpet
Tick Device: mode:     1
Broadcast device
Clock Event Device: hpet
 max_delta_ns:   149983013276
 min_delta_ns:   13410
 mult:           61496111
 shift:          32
 mode:           1
 next_event:     9223372036854775807 nsecs
 set_next_event: hpet_legacy_next_event
 set_mode:       hpet_legacy_set_mode
 event_handler:  tick_handle_oneshot_broadcast
 retries:        0

tick_broadcast_mask: 00000000
tick_broadcast_oneshot_mask: 00000000

Tick Device: mode:     1
Per CPU device: 0
Clock Event Device: lapic
 max_delta_ns:   258347006412
 min_delta_ns:   1805
 mult:           35701486
 shift:          32
 mode:           3
 next_event:     38871899203000000 nsecs
 set_next_event: lapic_next_event
 set_mode:       lapic_timer_setup
 event_handler:  hrtimer_interrupt
 retries:        2573440

```

# References
1. https://blog.fpmurphy.com/2009/07/linux-hpet-support.html
2. https://0xax.gitbooks.io/linux-insides/content/Timers/linux-timers-6.html
3. http://oliveryang.net/2015/09/pitfalls-of-TSC-usage/

