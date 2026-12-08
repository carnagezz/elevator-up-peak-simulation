# Office elevator simulation (morning up-peak)

This is a discrete-event simulation of a group of elevators in an office tower during the morning rush,
written in Python with SimPy. We made it for a discrete-event simulation course. The idea is to see how long
people wait in the lobby, how busy the cars are, and which design choices (number of cars, car size, zoning)
change that the most.

![Event graph](event_graph.png)

## The system

The building has a ground-floor lobby and 10 office floors. People arrive at the lobby, pick a random floor from
1 to 10, and wait for a car. A car loads the people who are waiting (first come, first served, up to its capacity),
goes up and stops at every floor somebody asked for, in ascending order, and then goes back down to the lobby empty.
If nobody is waiting, the car parks at the lobby.

Input data:

| What | Value |
|---|---|
| Arrivals in the up-peak (first 90 min) | exponential inter-arrival time, mean 4 s |
| Arrivals in the following hour | exponential inter-arrival time, mean 20 s |
| Destination floor | uniform over floors 1 to 10 |
| Travel | 3 s per floor |
| Doors | 5 s per stop |
| Boarding and getting off | 1 s per person |
| Base case | 3 cars, 12 people per car |

One simulated morning is 150 minutes (9000 s) and starts with an empty building and all cars at the lobby.

## How the model is built

The code is in the notebook, in the section called "SimPy implementation". The main pieces are:

- `ElevatorSystem` is the whole model. It has one SimPy process that creates passengers and one process per car.
- `LobbyQueue` holds the people waiting in the lobby (one queue, or one per zone when zoning is on).
- `Car` stores the busy/idle state of a car and the positions we need for the animation.
- `TimeWeightedStat` keeps track of things that change over time (queue length, number of busy cars, number of
  people in the building) so we can get time averages and draw Q(t) and B(t).

Each car follows the same cycle as the events in the event graph: StartLoad, Board, Depart, ArriveFloor, Alight and
ArriveLobby. Every `yield env.timeout(...)` in the code is one edge of the graph, so the delay on the edge is the
timeout in the code.

Some choices we had to make where the description leaves room:

- The 5 s door time is split into 2.5 s when the doors open and 2.5 s when they close. The lobby counts as a stop too.
- Only one car loads at a time. People who arrive while the doors are still open can still get on that car.
  If people are still waiting when it leaves, the next idle car starts loading.
- When the arrival rate changes from 4 s to 20 s the next inter-arrival time is drawn again with the new mean.
  This is fine because the exponential distribution is memoryless.
- A passenger's waiting time is from arrival until boarding starts. Time in the system is from arrival until the
  passenger has left the car at the office floor.
- A car is busy from the moment its doors open at the lobby until it is back and has nobody to load.
- With zoning, low-zone cars serve floors 1 to 5 and high-zone cars serve floors 6 to 10. Each zone has its own
  queue. With 3 cars, 1 car is low zone and 2 are high zone.
- The run stops at 9000 s, so people who are still in the building at that moment are not counted in the
  time-in-system average. In the base case that is 1 person out of about 1530.

## What we measure

For every replication the notebook reports the average waiting time in the lobby, the average time in the system,
the time-average number of people in the queue and in the building, the largest crowd in the lobby, the utilization
of every car, the average number of stops per trip and the average load when a car leaves. It also plots Q(t) and the
busy/idle state B(t) of each car, for the base case and for the zoned case.

## Replications and confidence intervals

Every replication is an independent morning with its own random seed, so the averages of the replications can be
treated as independent and we use t confidence intervals (95%).

We wanted the half-width of the interval to be at most 1 second for every queue (the single lobby queue, and the LOW
and HIGH queues when zoning is on). We started with a pilot of 10 replications and used the standard deviation from
it to get the number of replications we need. That gave 24. After running 24 the half-width was still above 1 s for
the LOW queue, because the pilot had underestimated how much that queue varies. So we repeated the estimate with the
new standard deviations and ended up with 120 replications, which gets all three queues below 1 s.

## Experiments

We ran every combination of

- number of cars: 2, 3, 4
- car capacity: 10, 12, 16
- policy: every car serves every floor, or zoned

which is 18 configurations with 120 replications each. All configurations use the same seeds (common random numbers),
so replication r of two configurations sees the same passengers. That lets us compare a configuration to the base
case with a paired confidence interval on the differences.

Average waiting time in the lobby, in seconds:

| Cars | Capacity | All floors | Zoned |
|---|---|---|---|
| 2 | 10 | 1187.4 | 495.5 |
| 2 | 12 | 743.2 | 256.1 |
| 2 | 16 | 216.4 | 57.7 |
| 3 | 10 | 54.1 | 49.0 |
| 3 | 12 | 29.8 | 31.6 |
| 3 | 16 | 22.7 | 27.6 |
| 4 | 10 | 16.6 | 19.9 |
| 4 | 12 | 14.7 | 18.8 |
| 4 | 16 | 12.9 | 18.0 |

## Results

Base case (3 cars, capacity 12): people wait 29.8 ± 0.6 s in the lobby and need 74.6 ± 0.7 s from arriving until
they are at their floor. On average about 5 people are waiting, the crowd reaches about 30 at the worst moment, and
each car is busy around 84% of the time. A car makes 3.6 stops per trip and leaves with only 5.4 people on average,
because a parked car goes as soon as it has loaded whoever is waiting. The queue only exists during the rush and
almost disappears after the first 90 minutes.

- Number of cars matters most. Two cars cannot handle the rush (0.25 people arrive per second), the queue keeps
  growing during the whole peak and the average wait is about 12 minutes. Four cars bring the wait down to 14.7 s.
- Capacity matters when the system is close to its limit. With 3 cars, capacity 10 raises the wait to 54.1 s and
  capacity 16 lowers it to 22.7 s.
- Zoning makes trips shorter (2.5 stops instead of 3.6) and cuts the time in the system by 5.3 s with 3 cars. But
  it splits the cars into two groups that cannot help each other, so the lobby wait gets a bit worse
  (31.6 s instead of 29.8 s with 3 cars, and 18.8 s instead of 14.7 s with 4 cars). The LOW queue has only one car
  and waits 36.9 s, the HIGH queue waits 26.2 s. When the system is overloaded (2 cars) zoning is the best change
  we tested: 743 s goes down to 256 s.

## Files

- `Project20_Elevator_UpPeak_SimPy.ipynb`: the notebook with the model, plots, experiments and conclusions
- `animation_template.html`: the template the notebook uses to build the animation
- `elevator_animation.html`: the finished animation
- `event_graph.png`, `event_graph.svg`, `event_graph.dot`: the event graph (the .dot file is the Graphviz source)

## Running it

```
pip install simpy numpy scipy pandas matplotlib jupyter
jupyter notebook Project20_Elevator_UpPeak_SimPy.ipynb
```

Use Run All. It takes a few minutes. Keep `animation_template.html` in the same folder as the notebook because the
last section reads it. The seeds are fixed, so you get the same numbers every time.

## Animation

Download the repository and open `elevator_animation.html` in a browser (GitHub only shows it as code). It replays
one simulation run: cars moving in their shafts with doors and loads, the crowd in the lobby, and the people delivered
to each floor. You can switch between the base case, the zoned setup and 4 cars, and change the speed. The
movements come from the simulation. The browser only draws what the model recorded.

## Authors

- ZEYNEP ESMA ALIMCI
- ŞEVKET BARAN AYDOĞDU ([@barnless](https://github.com/barnless))
