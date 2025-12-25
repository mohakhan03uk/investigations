
# 🚨 When High Load Isn’t a CPU Problem

I recently handled an interesting production incident on a Linux VM where the **load average suddenly spiked**, but CPU usage from applications looked completely normal.

This turned out to be a great reminder that **system load ≠ CPU usage**, and effective troubleshooting requires digging deeper than just top/htop.

---

## 🔍 Initial Observation — Everything Looked “Normal”

At first glance, nothing seemed off:

- CPU usage: normal  
- App memory usage: stable  
- Disk I/O: slightly elevated but still fine  
- No runaway processes  

Yet… the system was **slow**, commands were laggy, and load average kept rising.

---

## 1️⃣ Checked Memory & Major Page Faults

Using tools like `vmstat` and Pressure Stall Information (PSI), I noticed:

- High major page faults  
- Non‑zero memory pressure

This meant the kernel was frequently pulling memory pages from disk — a sign of **RAM pressure**, not CPU overload.

At the same time, I examined which processes were triggering major page faults. Interestingly:

- Large processes were behaving normally  
- Several smaller processes were responsible for most of the faults

---

## 2️⃣ Checked Who Was Actually Consuming RAM

Application processes looked normal and were consuming memory as expected.

But when I summed up the RSS values of all processes, **several gigabytes of RAM were missing**.

➡️ Something outside typical process RSS was consuming memory.

---

## 3️⃣ The Breakthrough Moment

During another round of investigation, I checked shared memory usage:

```
df -hT | grep tmpfs
```

And found this:

```
tmpfs   tmpfs   63G   4.2G   63G   7%   /run
```

The **4.x GB usage on `/run`** stood out immediately.
Since `/run` is a **tmpfs**, everything inside it resides in **RAM**.

After inspecting the directory, I finally discovered:

### 🔥 systemd‑journald runtime logs were consuming ~4.2 GB of RAM.

Because persistent logging wasn’t configured, journald was writing logs into:

```
/run/log/journal
```

This caused a chain reaction:

**Logs stored in RAM → RAM pressure → major page faults → heavy disk reads → high load average**

---

## 🛠️ The Fix

The next time the load spiked, we immediately vacuumed old logs:

```
journalctl --vacuum-size=<some reasonable limit>
```

Within **1 minute**, the system returned to normal.

- RAM pressure dropped  
- Major page faults disappeared  
- Load average stabilized

---

## 💡 Key Learning

High load doesn’t always mean high CPU. Sometimes the real culprit is hidden inside:

- memory pressure  
- I/O wait  
- logging subsystems like journald

Linux provides powerful tools (`vmstat`, PSI metrics, tmpfs analysis, RSS breakdowns) to uncover what’s happening beneath the surface.

