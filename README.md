*This project has been created as part of the 42 curriculum by sde-carv.*

# Philosophers

## Description

**Philosophers** is a 42 concurrency and synchronization project based on Edsger Dijkstra's classic Dining Philosophers problem. The goal is to simulate philosophers sitting around a circular table, alternating between eating, sleeping, and thinking, without causing deadlocks, data races, or starvation.

This repository includes both the **mandatory** multithreaded implementation (`philo`) and the **bonus** multiprocess implementation (`philo_bonus`).

### Key Features

- **Mandatory (`philo/`)**:
  - Each philosopher runs as a POSIX thread (`pthread_t`).
  - Each fork is protected by a dedicated `pthread_mutex_t`, alongside mutexes for serialized state logging (`msg`) and death detection (`mutex_dead`).
- **Bonus (`philo_bonus/`)**:
  - Each philosopher runs as an independent child process (`pid_t` via `fork()`).
  - Forks, console output, and termination synchronization are managed via named POSIX semaphores (`sem_t *forks`, `sem_t *msg`, `sem_t *dead`).
- **Accurate Millisecond Timing**: Custom `current_time()` and `strac_usleep()` helpers using `gettimeofday()` to prevent oversleeping and detect deaths promptly.
- **Colorized Simulation Logs**: Clear ANSI-colored status output (`has taken a fork`, `is eating`, `is sleeping`, `is thinking`, `died`).

## Concurrency Model & Flowchart

![Philosophers Synchronization Diagram](./docs/philosophers_diagram.png)

```mermaid
flowchart TD
    Start["Initialize Table, Forks & Monitor"] --> Spawn["Spawn N Philosopher Threads / Processes"]
    Spawn --> Loop{"Simulation Active?"}
    Loop -->|"Even/Odd Stagger"| Forks["Acquire Left & Right Forks<br/>(pthread_mutex_lock / sem_wait)"]
    Forks --> Eat["Update Last Meal & Eat<br/>(time_to_eat ms)"]
    Eat --> Drop["Release Both Forks"]
    Drop --> Sleep["Sleep (time_to_sleep ms)"]
    Sleep --> Think["Think"]
    Think --> Loop

    Monitor["Monitor Check"] -->|"now - last_meal > time_to_die"| Died["Log Death & Stop Simulation"]
    Monitor -->|"All ate >= must_eat"| Done["Stop Simulation Cleanly"]
```

## Demonstration

![Philosophers Terminal Demo](./docs/philosophers_demo.png)

## Instructions

### Prerequisites

- A POSIX-compliant OS (Linux or macOS)
- `cc` (GCC or Clang) with `pthread` and POSIX semaphore support
- `make` (`GNU Make`)

### Compilation

1. Clone the repository:
   ```bash
   git clone https://github.com/Disaster-Loki/Philosophers.git
   cd Philosophers
   ```

2. Build the mandatory version (`philo`):
   ```bash
   cd philo
   make
   ```

3. Build the bonus version (`philo_bonus`):
   ```bash
   cd ../philo_bonus
   make
   ```

### Execution

Both binaries take the same command-line arguments:

```bash
./philo <number_of_philosophers> <time_to_die> <time_to_eat> <time_to_sleep> [number_of_times_each_philosopher_must_eat]
```

- `number_of_philosophers` — Number of philosophers (and forks).
- `time_to_die` (ms) — Time since the start of the last meal (or simulation) before a philosopher dies.
- `time_to_eat` (ms) — Time spent eating while holding two forks.
- `time_to_sleep` (ms) — Time spent sleeping after eating.
- `number_of_times_each_philosopher_must_eat` *(optional)* — Simulation stops once every philosopher has eaten at least this many times.

#### Usage Examples

```bash
# 5 philosophers, 800ms to die, 200ms to eat, 200ms to sleep (no one should die)
./philo 5 800 200 200

# Stop after every philosopher eats at least 7 times
./philo 5 800 200 200 7

# 1 philosopher (cannot eat with one fork and must die at ~800ms)
./philo 1 800 200 200

# Bonus multiprocess version
./philo_bonus 5 800 200 200 5
```

## Project Structure

- `philo/` — Mandatory multithreaded simulation (`main.c`, `philo.h`, `philo_init.c`, `philo_stages.c`, `stages.c`, `stages_utils.c`, `error_handler.c`, `utils.c`, `Makefile`).
- `philo_bonus/` — Bonus multiprocess + semaphore simulation (`*_bonus.c`, `philo_bonus.h`, `Makefile`).
- `docs/` — Architecture diagram and terminal demonstration visuals.

## Resources

- [Dining Philosophers Problem — Wikipedia](https://en.wikipedia.org/wiki/Dining_philosophers_problem)
- [Linux `pthread_mutex_lock(3)` & `pthreads(7)` Manual](https://man7.org/linux/man-pages/man7/pthreads.7.html)
- [POSIX Semaphores (`sem_overview(7)`)](https://man7.org/linux/man-pages/man7/sem_overview.7.html)
- [Valgrind Helgrind / DRD Data-Race Detection](https://valgrind.org/docs/manual/hg-manual.html)

### AI Usage

AI tools were used occasionally to diagnose potential data-race / deadlock scenarios between threads and processes and to structure and draft this `README.md` and visual diagrams. All simulation code and synchronization logic were written and verified by the author.
