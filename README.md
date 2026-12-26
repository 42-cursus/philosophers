# philosophers

> The dining philosophers problem solved with threads and mutexes.

42 school project (cursus).

## Build / Setup

```sh
git clone https://github.com/42-cursus/philosophers.git
cd philosophers
```

```sh
cd philo
make
```

`make clean`, `make fclean`, `make re` and `make debug` (ThreadSanitizer) are also available.

## Usage

From `philo/`:

```sh
./philo <nb_of_philosophers> <time_to_die> <time_to_eat> <time_to_sleep> [meal_count]
./philo 5 800 200 200 10
```

Times are in milliseconds and every argument must be greater than 0.

`make run ARG="5 800 200 200"` builds and runs. `./test.sh` runs several cases under `valgrind`.

## Structure

- `philo/src/`, `philo/header/` — sources
- `philo/test.sh`, `philo/old_test.sh` — test scripts
- `subjects/` — subject and correction sheet
