# RoboCheck

RoboCheck is a small C++ program for running through a mobile robot’s pre-run checklist. You enter the battery percentage and answer questions about the motors, emergency stop, and sensors. The program prints each result and an overall readiness status based on your answers.

## Build and run

With `g++` installed, run these commands from the repository directory:

```sh
g++ -std=c++17 main.cpp -o robocheck
./robocheck
```

On Windows, run `./robocheck.exe` after compiling.

The program accepts a battery percentage from 0 to 100 and reports a low battery below 30%. It asks for `y` or `n` for each component. The checklist uses operator input only.

## Version history

- [v1.0](https://github.com/quarkthite/Robocheck/tree/v1.0) checks the battery, both motors, and the emergency stop.
- [v2.0](https://github.com/quarkthite/Robocheck/tree/v2.0) adds ultrasonic, infrared, and IMU checks and validates the battery range.
