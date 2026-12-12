## Goal

The goal of the robot is to cover a variable distance in a given time limit. Bonus points if it was able to navigate off course through a narrow pathway. The narrower the path, the higher the points.

## Design overview

The design accomplishes this goal by turning and moving accurately on a flat plane with 4 wheels, with the front two powered for differential drive. Both powered wheels have encoders for odometry, and a 9-axis IMU handles heading tracking and cross-checks the position data.
