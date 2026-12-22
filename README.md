*This project has been created as part of the 42 curriculum by nbilyj.*

# Codexion

The dining philosophers problem, retold with developers: coders sit around a table and share USB dongles. Each one needs two of them to compile, and burns out if they wait too long.

Written in C with POSIX threads, mutexes and condition variables, with two scheduling policies: FIFO and EDF (earliest deadline first).

```bash
cd coders
make
./codexion 5 2000 200 100 100 3 50 fifo
```

The arguments are, in order: number of coders, time to burnout, to compile, to debug and to refactor (in milliseconds), compiles required, dongle cooldown, and scheduler (`fifo` or `edf`).

Design, synchronization and full documentation: [coders/README.md](coders/README.md).
