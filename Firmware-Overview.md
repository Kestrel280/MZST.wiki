Firmware for both the Network Modules and Transmitter Modules is written in the [ESP-IDF development framework](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/index.html). Firmware for all modules is written in a single ESP-IDF Project, with an [ESP-IDF config setting](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/kconfig.html) which selects which specific module to build for (Network vs. Transmitter).

The project is structured as a collection of [ESP-IDF Components](https://docs.espressif.com/projects/idf-component-manager/en/latest/guides/packaging_components.html#creating-a-simple-component) invoked via a basic driver program which starts [FreeRTOS tasks](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/01-Tasks-and-co-routines/00-Tasks-and-co-routines) to communicate with the server and manage the feedback submodule(s). For an overview of the firmware, it is sufficient to review the `Driver Code` section.

# Driver Code
[main.c](https://github.com/Kestrel280/MZST/blob/master/Firmware/Module/main/main.c) contains `app_main()`, the application entry point for programs compiled with ESP-IDF. This function:
1. invokes the `NVSUtil` ("Non-Volatile Storage Utility") component to retrieve data stored on the ESP's NVS. Currently, the NVS stores the network SSID, network password, server IP, server port, and module ID number.
2. invokes the `MZSTModuleImpl` component via `initMzstModule()`, which does any hardware setup specific to the module type being targeted (pin setup, interrupt setup, etc.)
3. connects to the WiFi network via `startWifi()`, defined in `WiFi.c` (not currently its own component).
4. starts a Task invoking the `AdminListener` component, which listens for and processes messages from an admin connector (`adminListenerLoop()`).
5. connects to the MZST server by invoking the `Server` component via `serverConnect()`, then starts a task running `serverMessageLoop` to handle all further server communications.
6. once more invokes the `MZSTModuleImpl` component to run a `feedbackLoop` task, which manages the feedback submodule(s).

The components are designed to operate independently: any cross-component communication is handled using either dependency injection, or global variables defined at the program's top level. For example, the `MZSTModuleImpl` component defines a `processCommandCommon(char*)` function, which takes a command and does some module-specific action. The `Server` component runs `serverMessageLoop(*fn(char*))` in a task, which must listen to and handle messages from the server. So, `serverMessageLoop(*fn(char*))` takes a function pointer as an argument, designating what function should be used to actually process the messages. The driver program invokes `serverMessageLoop(processCommandCommon)`, which keeps the two components decoupled while still allowing them to invoke each other.

## AdminListener Component

The [`AdminListener`](https://github.com/Kestrel280/MZST/blob/master/Firmware/Module/components/AdminListener/include/AdminListener.h) component defines an `adminListenerLoop(*fn(char*))` function intended to operate in its own FreeRTOS task. This function installs a listener socket which accepts incoming connections on port ADMIN_LISTEN_PORT (7777), receives a single batch of up to ADMIN_RECEIVE_BUF_SIZE (1024) bytes, and processes the command using the passed `fn(char*)` function (nominally `processCommandCommon`).

## MZSTModuleImpl Component

The [`MZSTModuleImpl`](https://github.com/Kestrel280/MZST/blob/master/Firmware/Module/components/MZSTModuleImpl/include/MZSTModuleImpl.h) component...

## NVSUtil Component

The [`NVSUtil`](https://github.com/Kestrel280/MZST/blob/master/Firmware/Module/components/NVSUtil/include/NVSUtil.h) component is effectively a light wrapper around the built-in ESP-IDF `nvs_flash` component. It defines the following functions used by the driver code:
* `nvsInit()`, must be called before any other NVSUtil functions.
* `nvsGetInt(char* key, uint32_t& out`, retrieve a uint32_t at *key* and store it in *out*.
* `nvsGetStr(char* key, char&& out)`, retrieve a string at *key*, allocate space for it in *out*, and store it in *out*. Appropriate call looks like `char* s; nvsGetStr("example_key", &s)`. This function allocates space, so if the result must be discarded, it should be freed.
* `nvsSetInt(char* key, uint32_t val)`, store a uint32_t at *key*. Must be followed (eventually) by a call to `nvsCommit()`.
* `nvsSetSet(char* key, char* val)`, store a (null-terminated) string at *key*. Must be followed (eventually) by a call to `nvsCommit()`.
* `nvsCommit()`, commits any pending `nvsSet...()` calls to NVS.
* `dumpNVS()`, prints a debug-friendly output of all keys currently stored on NVS. *Not implemented yet*
* `nvsWipe()`, wipes all data from NVS. *Not implemented yet*

## Server Component

The [`Server`](https://github.com/Kestrel280/MZST/blob/master/Firmware/Module/components/Server/include/Server.h) component contains all functionality and protocols required for communicating with the Server. It defines the following functions used by the driver code:
* `serverConnect(char* ip, uint16_t port, uint16_t id)`, establishes a socket connection to the server, sets up internal buffers and semaphores used for queuing outbound messages, and sets a `connected` flag to true, allowing access to the `serverSend()` function.
* `serverMessageLoop(void (*processCommandFunction)(char* cmd))`, a loop function which runs in its own task and 1. pulls messages from the outbound-message-queue and delivers them, and 2. checks the socket for any incoming data (commands) and adds it to an internal buffer, dispatching the data to `processCommandFunction` once a newline is encountered.
* `serverSend(uint16_t mtype, uint16_t id, uint32_t data)`, which posts a message to the outbound-message-queue (thread-safe, using a semaphor/mutex-controlled ring buffer), where it will eventually be delivered by the `serverMessageLoop()` task.

Internally, the Server component also defines a `__serverReconnect()` function. If the `serverMessageLoop()` task detects a lost connection, `__serverReconnect()` cleans up the internal buffers, semaphors, and outbound-message-queue, then attempts to reconnect to the server.

# Building & Deploying

...