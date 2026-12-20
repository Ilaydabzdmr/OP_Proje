# OP_Proje: log streaming over pipes and shared memory

CENG-302 Operating Systems project, İzmir Katip Çelebi University, 2025–2026.

A multithreaded producer reads several server log files at once and streams every line to a consumer that pages through them like `more`. The same program is written twice, once over a named pipe and once over POSIX shared memory, so the two IPC mechanisms can be compared on the same workload.

| File | Role | IPC |
| --- | --- | --- |
| `myData_pipe.c` | Producer: one thread per log file, writes are serialized with a mutex | Named pipe (`mkfifo`) |
| `myMore_pipe.c` | Consumer: reads line by line, cleans up the FIFO on Ctrl+C | Named pipe |
| `myData_shm.c` | Producer: one thread per log file | `shm_open` + `mmap` |
| `myMore_shm.c` | Consumer | Shared memory, three named semaphores (mutex, empty, full) |

The producer ends the stream with an `EOF_MARKER` line so the consumer knows every thread has finished.

## Build and run

```bash
gcc myData_pipe.c -o myData_pipe -pthread
gcc myMore_pipe.c -o myMore_pipe -pthread
gcc myData_shm.c  -o myData_shm  -lrt -pthread
gcc myMore_shm.c  -o myMore_shm  -lrt -pthread

# two terminals
./myMore_pipe
./myData_pipe web_server_logs.txt db_server_logs.txt
```

`test_script.sh` checks that the required system calls are used, builds all four programs and runs both versions on the sample logs (`web_server_logs.txt`, `db_server_logs.txt`).

Linux only (POSIX threads, named semaphores, `/dev/shm`).
