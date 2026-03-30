---
title: Task_1

---

# Task N°1
**Team Members:**
* Melia, Nicolás Osvaldo
* Mottura, Baltasar
* Tonini, Ciro
---
## Problem Statement
> Take an ESP32 or any processor whose clock frequency can be adjusted. Run a piece of code that takes about `10` seconds to execute. This could be a `for` loop performing integer additions on one side, and floating-point additions on the other. What happens to the program's execution time when you double (or vary) the frequency?

## Solution
The following script tests the processor at both 240 MHz and 80 MHz to observe the execution time difference in the Serial Monitor.

```cpp!
#include <Arduino.h>

volatile int int_result = 0;
volatile float float_result = 0.0f;

/*
 * Number of loops. Increase or decrease this 
 * number to hit exactly 10 seconds depending on the specific board.
*/
const long ITERATIONS = 100000000; 

void runBenchmark(int freq_mhz) {
  // Set the CPU clock frequency
  setCpuFrequencyMhz(freq_mhz);
  
  Serial.print("Testing at CPU Frequency: ");
  Serial.print(getCpuFrequencyMhz());
  Serial.println(" MHz");

  // --- 1. Integer Addition Test ---
  unsigned long start_time = millis();
  for (long i = 0; i < ITERATIONS; i++) {
    int_result += 1;
  }
  unsigned long end_time = millis();
  
  float int_duration = (end_time - start_time) / 1000.0;
  Serial.print("Integer loop time: ");
  Serial.print(int_duration);
  Serial.println(" seconds");

  // --- 2. Floating-Point Addition Test ---
  start_time = millis();
  for (long i = 0; i < ITERATIONS; i++) {
    float_result += 1.1f;
  }
  end_time = millis();
  
  float float_duration = (end_time - start_time) / 1000.0;
  Serial.print("Float loop time:   ");
  Serial.print(float_duration);
  Serial.println(" seconds");
  Serial.println("-----------------------------------");
}

void setup() {
  Serial.begin(115200);
  delay(3000); // Wait 3 seconds to let us open the Serial Monitor

  Serial.println("Starting Benchmark...");
  Serial.println("-----------------------------------");

  // Run the test at the maximum default speed
  runBenchmark(240);

  // Run the test at a slower speed to see the difference
  runBenchmark(80);
  
  Serial.println("Benchmark Complete!");
}

void loop() {
  // We leave the loop empty because we only want the test to run once at startup
}
```

Let's remember the next formula
$$
T_{exec}=\frac{\text{N° InstuctionTotal }\cdot CPI}{f_{cpu}}
$$

Where
* $CPI$ is the Cycles Per Instruction
* $f_{cpu}$ is the number of cycles per seconds that the `CPU` works

>[!Important]Conclusion
As we can see, If the number of instructions $N$ and the architecture $CPI$ remain exactly the same, doubling the processor's clock frequency will halve the execution time.

Running it on ESP32 Simulator, we get the following log

![image](https://hackmd.io/_uploads/BkG3Ug1oZe.png)


# Exercise 2

## Problem Statement
> Create a list of benchmarks. Which ones would be most useful for each of us? Which ones would best measure the tasks we perform on a daily basis?

## Solution
| Daily Task | Recommended Benchmark | Why it fits |
| :--- | :--- | :--- |
| **Compiling Code** (Go, C++, Java) | 7-Zip Compression / Geekbench 6 | Compiling is heavy on integer math and multi-core synchronization. 7-Zip is a great proxy for this. |
| **Running Microservices** (Docker/DevOps) | SpecCPU / Cinebench (Multi-Core) | Containerization and running multiple services (Gateway, Predictor, Core) require sustained multi-threaded performance. |
| **AI/ML Model Training** (Python/Local AI) | TensorFlow / MLPerf | Measures how fast your local AI-Helper or Python predictor service can process data using the GPU or NPU. |
| **3D Rendering & Animation** | Cinebench 2024 / Blender Benchmark | Simulates real-world 3D scene rendering, which is essential for your creative animation projects. |
| **General Productivity** (Docs, Grading) | PCMark 10 | Measures "snappiness" in web browsing, spreadsheet handling, and opening large PDF files for grading. |
| **System Monitoring & I/O** | CrystalDiskMark | Important for DevOps tasks where disk read/write speeds affect how fast logs are written or databases are queried. |

## Problem Statement
> What is the performance of the Intel Core i5-13600K and AMD Ryzen 9 5900X 12-Core processors when compiling the kernel?

## Solution

Looking the test configuration `v1.16.x`, here is how both processors perform in the Timed Linux Kernel Compilation benchmark for the allmodconfig build:
* **Intel Core i5-13600K:** Completes the compilation in `1094` seconds (approximately `18.2` minutes).
* **AMD Ryzen 9 5900X 12-Core:** Completes the compilation in `1309` seconds (approximately `21.8` minutes).

It is clear that **Intel Core i5-13600K** is faster than **AMD Ryzen 9 5900X 12-Core** processor to compile the Linux Kernel.


## Problem Statement
> What is the speedup when we use the AMD Ryzen 9 7950X?

## Solution
Taking into account the following formula:
$$
\text{speedup}=\frac{\text{original performance}}{\text{improved performance}}
$$

1. Speedup over the **AMD Ryzen 9 5900X** processor
$$
S=\frac{1309}{630}=2.08x
$$
3. Speedup over the **Intel Core i5 13600K** processor
$$
S=\frac{1094}{630}=1.74x
$$


## Problem Statement
>Which one of them makes the most efficient use of its core count?

## Solution
Taking into account the following formula:
$$
\text{efficiency} = \frac{\text{speedup}}{N_{cores}}
$$


**1. Ryzen 9 5900X efficiency**
$$
\text{efficiency} = \frac{\text{2.08}}{12}=0.173
$$

**2. Intel Core I5 13600K efficiency**
$$
\text{efficiency} = \frac{\text{1.74}}{14}=0.124
$$

As we can see, the Ryzen 9 processor is more efficient than the Intel Core I5, even though it has lower performance.


## Problem Statement
Which is more efficient in terms of cost (money and energy)?


## Solution

i5 13600k | $225  |  Pmax=181W

Ryzen 9 5900x  |$ 260| Pmax= 145W

**Cost Efficiency**
To do this, we will calculate the price/performance ratio of each CPU
* **Ryzen 9 5900x** = USD260
* **Intel Core I5 13600K** = USD225

$\text{Ryzen 9 cost/benefit} = 260/1309=0.1986$
$\text{Intel Core I5 cost/benefit} = 225/1094=0.2057$

**Power Efficiency**
To do this, we will calculate the total energy consumed by each processor during the Kernel Compilation
* **Ryzen 9 5900x** = 140W
* **Intel Core I5 13600K** = 181W

$\text{Ryzen 9 power/benefit} = 140\text{ [W]}\times1309\text{ [s]}=183260\text{ [J]}$
$\text{Intel Core I5 power/benefit} = 181\text{ [W]}\times1094\text{ [s]}=198014\text{ [J]}$



# Exercise 3
## Problem Statement
>Use the **gprof** tool to analyze the execution time of a program and its functions

## Solution

For this activity, we used the following scripts
```cpp!
//test_gprof.c
#include<stdio.h>

void new_func1(void);

void func1(void)
{
    printf("\n Inside func1 \n");
    int i = 0;

    for(;i<0xffffffff;i++);
    new_func1();

    return;
}

static void func2(void)
{
    printf("\n Inside func2 \n");
    int i = 0;

    for(;i<0xafffffff;i++);
    return;
}

int main(void)
{
    printf("\n Inside main()\n");
    int i = 0;

    for(;i<0xfffff11;i++);
    func1();
    func2();

    return 0;
}

```

```cpp!
//test_gprof_new.c
#include<stdio.h>

void new_func1(void)
{
    printf("\n Inside new_func1()\n");
    int i = 0;

    for(;i<0xfffff66;i++);

    return;
}
```

The following screenshots are the metrics taken with each member's processor.

>[!Note]Baltasar's gprof (Intel(R) Core(TM) I5 1135G7)
> ![B1](https://hackmd.io/_uploads/HJxBhe1jWl.jpg)
> ![B2](https://hackmd.io/_uploads/Hy-r2eyiWg.jpg)
> ![B3](https://hackmd.io/_uploads/SJWBhxJiZg.jpg)
> ![B4](https://hackmd.io/_uploads/SyWHngyibx.jpg)
> ![B5](https://hackmd.io/_uploads/rybShxks-g.jpg)
> ![B6](https://hackmd.io/_uploads/rJ-S2xkiZe.jpg)
> ![B7](https://hackmd.io/_uploads/ryZB2ekjbx.jpg)


>[!Note]Ciro's gprof (Intel(R) Core(TM) Ultra 5 226V)
> ![image](https://hackmd.io/_uploads/rJql6e1s-x.png)
> ![image](https://hackmd.io/_uploads/By8M6gJi-l.png)
> ![image](https://hackmd.io/_uploads/Sk7V6gJsbl.png)
> ![image](https://hackmd.io/_uploads/BkmHpeJsbg.png)
> ![image](https://hackmd.io/_uploads/BJ1wpeyoWl.png)
> ![image](https://hackmd.io/_uploads/S1awTeJsZe.png)
> ![image](https://hackmd.io/_uploads/Bk4cagyobe.png)


>[!Note]Nicolas's gprof (Intel(R) Core(TM) I5 8250U)
> ![image](https://hackmd.io/_uploads/HkTynZyoWe.png)
> ![image](https://hackmd.io/_uploads/H1YZhbyi-l.png)
> ![image](https://hackmd.io/_uploads/ry7S2-kjbg.png)
> ![image](https://hackmd.io/_uploads/ry583-JiZx.png)
> ![image](https://hackmd.io/_uploads/B1Ru2W1oWg.png)
> ![image](https://hackmd.io/_uploads/S1M5n-kj-x.png)
> ![image](https://hackmd.io/_uploads/rJGh2bkoWe.png)
> ![image](https://hackmd.io/_uploads/rk7Cn-JoZl.png)

The following images are the result of using gprof2dot and perf

![profile_graph](https://hackmd.io/_uploads/rkmxaZJsbg.png)
![image](https://hackmd.io/_uploads/rklHTW1jZe.png)
