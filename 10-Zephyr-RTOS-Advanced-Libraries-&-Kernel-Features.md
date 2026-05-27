## Advanced Zephyr RTOS Libraries

| **[Library](ca://s?q=Explain_Zephyr_library_usage)** | **Description** | **Nodes Utilised** |
|-----------------------------|-----------------------------|-----------------------------|
| **[`<zephyr/sys/min_heap.h>`](ca://s?q=What_is_zephyr_min_heap)** | Provides a deterministic **min‑heap** used to maintain the closest 30 aircraft entries with efficient insertion and retrieval. | Base Node |
| **[`<zephyr/bluetooth/services/nus.h>`](ca://s?q=What_is_Zephyr_NUS_service)** | Implements the **Nordic UART Service (NUS)** for BLE, enabling UART‑style wireless communication between nodes. | All Nodes |
| **[`<zephyr/drivers/pwm.h>`](ca://s?q=How_does_Zephyr_PWM_work)** | Accesses Zephyr’s hardware‑abstracted **PWM driver**, used to control the servo actuator for aircraft bearing indication. | Actuator Node |
| **[`<zephyr/fs/fs.h>`, `<zephyr/storage/flash_map.h>`](ca://s?q=Zephyr_file_systems_overview)** | Provides persistent storage through Zephyr’s FS API (e.g., LittleFS, FATFS) for logging, configuration, or cached sensor data. | Optional (All Nodes) |


---

## Kernel Features

| **[Feature](ca://s?q=Zephyr_kernel_features)** | **Description** | **Nodes Utilised** |
|-----------------------------|-----------------------------|-----------------------------|
| **[`k_thread`](ca://s?q=Zephyr_k_thread_overview)** | Enables multithreading and state‑machine execution across nodes, ensuring deterministic task separation and concurrency. | All Nodes |
| **[`k_work`](ca://s?q=Zephyr_k_work_usage)** | Offloads high‑intensity or time‑sensitive tasks (e.g., Kalman filtering, heap maintenance) into deferred work queues. | Base Node |
