# Experiment-501: Mini Project Using QNX

# Smart Street Light Automation Using LDR and PIR Sensors

## Student Details

| **Item** | **Details** |
|---|---|
| Name | Sivaarunmani G K|
| Register Number |212224060254 |
| Project Title | Smart Street Light Automation Using LDR and PIR Sensors |
| Target Platform | Raspberry Pi 4 – QNX Neutrino RTOS 8.0 |

---

## Scenario-Based Question

**Scenario:**

Street lights in residential areas and public roads often remain ON even when there is sufficient natural light or when no movement is detected. This results in unnecessary electricity consumption. An automated lighting system can reduce this wastage by monitoring ambient light conditions and detecting human movement.

**Question:**

Develop a C application using QNX Neutrino RTOS on Raspberry Pi 4 that reads inputs from an LDR sensor and a PIR motion sensor. The program must switch ON the street light only when darkness and motion are detected simultaneously. The LED must remain OFF under all other conditions. The application should periodically monitor the sensors, display their status, handle runtime errors, and perform proper resource cleanup during shutdown.

---

## Hardware Requirements

| **S.No** | **Component** | **Quantity** | **Purpose** |
|---|---|---:|---|
| 1 | Raspberry Pi 4 | 1 | Runs QNX Neutrino RTOS and the application |
| 2 | LDR Sensor Module | 1 | Detects ambient light conditions |
| 3 | PIR Motion Sensor | 1 | Detects human movement |
| 4 | LED | 1 | Represents the street light |
| 5 | Current-limiting resistor | 1 | Limits current through the LED |
| 6 | Breadboard | 1 | Circuit connections |
| 7 | Jumper wires | As required | Connects the components |
| 8 | Power supply | 1 | Supplies power to Raspberry Pi |

---

## Software / Tools Required

- QNX Neutrino RTOS 8.0.
- QNX Software Development Platform (SDP).
- QNX Momentics IDE.
- QNX `qcc` compiler toolchain.
- C programming language.
- Raspberry Pi GPIO library (`rpi_gpio.h`).
- Raspberry Pi 4 QNX-compatible BSP and configured GPIO support.

---

## QNX Concepts Used

| **QNX Concept / Function** | **Where and why it is used in your project** |
|---|---|
| Process Execution | The C application runs as a process under QNX Neutrino RTOS. |
| POSIX Signal Handling | `SIGINT` and `SIGTERM` are handled to request controlled termination. |
| Signal Handler | The `handle_signal()` function sets the termination flag when a termination signal is received. |
| `volatile sig_atomic_t` | The variable `running` safely communicates the termination request from the signal handler to the main program loop. |
| `nanosleep()` | Introduces a nominal 200 ms delay between successive sensor-monitoring iterations. |
| GPIO Input | `rpi_gpio_input()` reads the LDR and PIR sensor states. |
| GPIO Output | `rpi_gpio_output()` controls the LED based on the sensor conditions. |
| Error Handling | GPIO initialization, input, and output operations are checked for errors. |
| Resource Cleanup | `rpi_gpio_cleanup()` releases GPIO resources during shutdown. |

**Note:** The current implementation is a single-threaded, polling-based application. It does not explicitly implement multithreading, GPIO interrupts, or message-passing IPC. The 200 ms delay is a requested sampling delay, not a hard real-time deadline guarantee.

---

## Block Diagram / Circuit Connections

### System Block Diagram

```text
           +----------------+
           |   LDR Sensor   |
           +----------------+
                   |
                   | GPIO17
                   |
                   v
        +------------------------+
        |                        |
        |     Raspberry Pi 4     |
        |                        |
        |    QNX Neutrino RTOS   |
        |                        |
        |   C Application        |
        |                        |
        +------------------------+
              ^           |
              |           |
          GPIO27       GPIO18
              |           |
       +-------------+    v
       | PIR Sensor  | +--------+
       +-------------+ |  LED   |
                       +--------+
```

### Circuit Connection Table

| **Component Pin** | **Connected To** |
|---|---|
| LDR digital output | Raspberry Pi GPIO17 (Physical Pin 11) |
| PIR digital output | Raspberry Pi GPIO27 (Physical Pin 13) |
| LED control | Raspberry Pi GPIO18 (Physical Pin 12) |
| Sensor VCC | Compatible 3.3 V or module-rated supply |
| Sensor GND | Raspberry Pi GND |
| LED GND | Raspberry Pi GND through a suitable current-limiting resistor |

**Note:** Confirm the actual sensor module voltage requirements and GPIO library numbering convention before connecting the circuit. Raspberry Pi GPIO pins are 3.3 V logic and must not receive 5 V signals directly.

---

## Algorithm

1. Start the program.
2. Initialize the sensor input and LED output variables.
3. Configure the SIGINT and SIGTERM signal handlers.
4. Initialize the LDR sensor on GPIO17.
5. Initialize the PIR sensor on GPIO27.
6. Configure GPIO18 as the LED output.
7. Switch OFF the LED initially.
8. Enter the continuous monitoring loop.
9. Read the LDR sensor input.
10. Read the PIR motion sensor input.
11. Check whether the LDR indicates darkness and the PIR indicates motion.
12. If both conditions are satisfied, switch ON the LED.
13. Otherwise, switch OFF the LED.
14. Display the sensor readings, light condition, motion status, and LED status.
15. Wait for the nominal 200 ms sampling interval.
16. Repeat the monitoring process until a termination signal is received.
17. Switch OFF the LED.
18. Release GPIO resources using `rpi_gpio_cleanup()`.
19. Terminate the program.

---

## Program

### File: `src/smart_street_light.c`

```c
#include <stdio.h>
#include <stdlib.h>
#include <signal.h>
#include <time.h>
#include <unistd.h>

#include "../include/public/rpi_gpio.h"

/* GPIO Pin Configuration */
#define LDR_GPIO GPIO17
#define PIR_GPIO GPIO27
#define LED_GPIO GPIO18

/* Sensor Logic */
#define DARK_LEVEL GPIO_HIGH
#define MOTION_LEVEL GPIO_HIGH

/* Sampling Interval */
#define SAMPLE_INTERVAL_MS 200

volatile sig_atomic_t running = 1;

/* Signal Handler */
void handle_signal(int sig)
{
    (void)sig;
    running = 0;
}

int main(void)
{
    int ldr_level = GPIO_LOW;
    int pir_level = GPIO_LOW;
    int led_state = GPIO_LOW;

    struct timespec delay;

    delay.tv_sec = 0;
    delay.tv_nsec = SAMPLE_INTERVAL_MS * 1000000L;

    signal(SIGINT, handle_signal);
    signal(SIGTERM, handle_signal);

    printf("\nInitializing Smart Street Light System...\n");

    if (rpi_gpio_setup_pull(
            LDR_GPIO,
            GPIO_IN,
            GPIO_PUD_OFF) != GPIO_SUCCESS)
    {
        printf("LDR initialization failed!\n");
        return EXIT_FAILURE;
    }

    if (rpi_gpio_setup_pull(
            PIR_GPIO,
            GPIO_IN,
            GPIO_PUD_DOWN) != GPIO_SUCCESS)
    {
        printf("PIR initialization failed!\n");
        rpi_gpio_cleanup();
        return EXIT_FAILURE;
    }

    if (rpi_gpio_setup(
            LED_GPIO,
            GPIO_OUT) != GPIO_SUCCESS)
    {
        printf("LED initialization failed!\n");
        rpi_gpio_cleanup();
        return EXIT_FAILURE;
    }

    if (rpi_gpio_output(
            LED_GPIO,
            GPIO_LOW) != GPIO_SUCCESS)
    {
        printf("LED initialization failed!\n");
        rpi_gpio_cleanup();
        return EXIT_FAILURE;
    }

    printf("LDR initialized on GPIO17.\n");
    printf("PIR initialized on GPIO27.\n");
    printf("LED initialized on GPIO18.\n");

    printf("\nMonitoring Started Successfully!\n");

    while (running)
    {
        if (rpi_gpio_input(LDR_GPIO, &ldr_level) != GPIO_SUCCESS)
        {
            printf("LDR read error!\n");
            rpi_gpio_output(LED_GPIO, GPIO_LOW);
            nanosleep(&delay, NULL);
            continue;
        }

        if (rpi_gpio_input(PIR_GPIO, &pir_level) != GPIO_SUCCESS)
        {
            printf("PIR read error!\n");
            rpi_gpio_output(LED_GPIO, GPIO_LOW);
            nanosleep(&delay, NULL);
            continue;
        }

        if (ldr_level == DARK_LEVEL &&
            pir_level == MOTION_LEVEL)
        {
            led_state = GPIO_HIGH;
        }
        else
        {
            led_state = GPIO_LOW;
        }

        if (rpi_gpio_output(LED_GPIO, led_state) != GPIO_SUCCESS)
        {
            printf("LED control error!\n");
        }

        printf("\033[2J\033[H");
        printf("========================================\n");
        printf("       SMART AUTOMATIC STREET LIGHT\n");
        printf("========================================\n\n");

        printf("Operating System : QNX Neutrino\n");
        printf("Hardware         : Raspberry Pi 4\n");
        printf("Control Mode     : AUTOMATIC\n\n");

        printf("----------------------------------------\n");
        printf("              SENSOR STATUS\n");
        printf("----------------------------------------\n");

        printf("LDR GPIO17       : %s\n",
               ldr_level == GPIO_HIGH ? "HIGH" : "LOW");

        printf("PIR GPIO27       : %s\n",
               pir_level == GPIO_HIGH ? "HIGH" : "LOW");

        printf("Light Condition  : %s\n",
               ldr_level == DARK_LEVEL ? "DARK" : "BRIGHT");

        printf("Motion Status    : %s\n",
               pir_level == MOTION_LEVEL ?
               "DETECTED" : "NOT DETECTED");

        printf("----------------------------------------\n");
        printf("              OUTPUT STATUS\n");
        printf("----------------------------------------\n");

        printf("STREET LIGHT     : %s\n",
               led_state == GPIO_HIGH ? "ON" : "OFF");

        printf("----------------------------------------\n");
        printf("Sampling Interval: 200 ms\n");
        printf("Press Ctrl+C to stop.\n");
        printf("========================================\n");

        fflush(stdout);

        nanosleep(&delay, NULL);
    }

    printf("\nStopping Street Light System...\n");

    rpi_gpio_output(LED_GPIO, GPIO_LOW);
    rpi_gpio_cleanup();

    printf("LED switched OFF.\n");
    printf("GPIO resources released.\n");
    printf("System stopped successfully.\n");

    return EXIT_SUCCESS;
}
```

---

## Project Source Code Access

The complete source code and documentation are organized in the GitHub repository.

| **Item** | **Details** |
|---|---|
| GitHub Repository Link | (https://github.com/sivaarunmanigk/RTOS-Using-QNX/edit/main/Experiment-501) |
| Branch | `main` |
| Folder with the source code | `src/smart_street_light.c` |
| QR Code of the Repository | <img width="113" height="113" alt="image" src="https://github.com/user-attachments/assets/8374a3a1-50c9-4eb5-9c87-101862be6ea0" />
 |

### Files in the Repository

| **File / Folder** | **Description** |
|---|---|
| `src/smart_street_light.c` | Main C application for sensor monitoring and LED control |
| `docs/architecture.md` | System architecture and application execution flow |
| `docs/testing.md` | Testing checklist and observation table |
| `.gitignore` | Specifies files excluded from Git tracking |
| `LICENSE` | MIT license information |
| `README.md` | Project description, setup, implementation, and instructions |

### Get the Code

```bash
git clone https://github.com/klraveendranath2007/RTOS-Using-QNX/tree/main/Experiment-501
cd smart-street-light-qnx
```

### Build and Run on QNX

Representative build command:

```bash
qcc -Wall -Wextra -O2 -o smart_street_light src/smart_street_light.c
```

Run the application on the configured Raspberry Pi 4 QNX target:

```bash
./smart_street_light
```

**Note:** The exact compiler options and library paths depend on the installed QNX environment and GPIO library. The GPIO header and library must be available on the target build configuration.

---

## Sample Output

The following is an illustrative expected console output. Actual sensor values and LED status depend on the hardware conditions.

### Case 1: Bright Environment – No Motion

```text
========================================
       SMART AUTOMATIC STREET LIGHT
========================================

Operating System : QNX Neutrino
Hardware         : Raspberry Pi 4
Control Mode     : AUTOMATIC

----------------------------------------
              SENSOR STATUS
----------------------------------------
LDR GPIO17       : LOW
PIR GPIO27       : LOW
Light Condition  : BRIGHT
Motion Status    : NOT DETECTED
----------------------------------------
              OUTPUT STATUS
----------------------------------------
STREET LIGHT     : OFF
----------------------------------------
Sampling Interval: 200 ms
Press Ctrl+C to stop.
========================================
```

### Case 2: Dark Environment – Motion Detected

```text
========================================
       SMART AUTOMATIC STREET LIGHT
========================================

Operating System : QNX Neutrino
Hardware         : Raspberry Pi 4
Control Mode     : AUTOMATIC

----------------------------------------
              SENSOR STATUS
----------------------------------------
LDR GPIO17       : HIGH
PIR GPIO27       : HIGH
Light Condition  : DARK
Motion Status    : DETECTED
----------------------------------------
              OUTPUT STATUS
----------------------------------------
STREET LIGHT     : ON
----------------------------------------
Sampling Interval: 200 ms
Press Ctrl+C to stop.
========================================
```

### Shutdown Output

```text
Stopping Street Light System...
LED switched OFF.
GPIO resources released.
System stopped successfully.
```

---

## Output

<img width="1788" height="513" alt="image" src="https://github.com/user-attachments/assets/6d5aaf7e-4635-4349-873a-fafcc56f3d25" />


---

## Result

The Smart Street Light Automation System was developed using C programming on Raspberry Pi 4 with QNX Neutrino RTOS 8.0. It monitors ambient light and human movement using LDR and PIR sensors and automatically controls the LED. The implementation demonstrates GPIO interfacing, POSIX signal handling, periodic polling, error handling, and resource cleanup.
