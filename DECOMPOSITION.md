# Decomposition

## Part 1: Decomposition

The overall problem can be broken into these smaller, concrete sub-tasks:

1. **Check whether it is raining.**
   This is concrete because a friend would immediately know to check the weather and determine whether it is raining.

2. **Find out how many minutes are available before the person needs to leave.**
   This is concrete because a friend would immediately know to determine the amount of time remaining before departure.

3. **If it is raining, compare the available time with 20 minutes.**
   This is concrete because a friend would immediately know to check whether the available time is less than 20 minutes or 20 minutes and above.

4. **If it is raining and there are less than 20 minutes, recommend skipping breakfast and taking an umbrella.**
   This is concrete because a friend would immediately know exactly what actions to recommend.

5. **If it is raining and there are 20 minutes or more, recommend eating a quick breakfast and taking an umbrella.**
   This is concrete because a friend would immediately know exactly what actions to recommend.

6. **If it is not raining, recommend eating breakfast and skipping the umbrella.**
   This is concrete because a friend would immediately know exactly what actions to recommend.

## Part 2: Pattern Recognition & Abstraction

### Information the problem needs

The problem only needs two pieces of information to make its decision:

* Whether it is raining or not.
* How many minutes are available before the person needs to leave.

Other information is irrelevant and should be deliberately abstracted away. For example, the day of the week, what the person is wearing, what they are having for breakfast, and where they are going do not affect the decisions in this problem.

### Pattern Recognition

This problem is similar to deciding whether to take an umbrella or wear certain clothes based on the weather. In both situations, information about the current conditions is checked first, and then an appropriate action is chosen based on the result.

## Part 3: A Precise Algorithm

1. Start the system.
2. Check whether it is raining.
3. If it is raining, check how many minutes remain before the person needs to leave.
4. If fewer than 20 minutes remain, tell the person to skip breakfast.
5. If fewer than 20 minutes remain, tell the person to grab an umbrella.
6. If 20 minutes or more remain, tell the person to eat a quick breakfast.
7. If 20 minutes or more remain, tell the person to grab an umbrella.
8. If it is not raining, tell the person to eat breakfast.
9. If it is not raining, tell the person to skip the umbrella.
10. Display the recommended actions.
11. End the system.


## Part 5: Tracing

### Trace 1: Typical Case

**Input:** It is raining and there are 30 minutes available before leaving.

| Step | Flowchart action/decision                | Result                   |
| ---- | ---------------------------------------- | ------------------------ |
| 1    | Start                                    | Begin                    |
| 2    | Check if it is raining                   | Yes                      |
| 3    | Check if there are less than 20 minutes  | No, there are 30 minutes |
| 4    | Choose the action for 20 minutes or more | Eat a quick breakfast    |
| 5    | Choose the umbrella action               | Grab an umbrella         |
| 6    | End                                      | Finish                   |

**Final output:** Eat a quick breakfast and grab an umbrella.

### Trace 2: Boundary Case

**Input:** It is raining and there are exactly 20 minutes available before leaving.

| Step | Flowchart action/decision                | Result                           |
| ---- | ---------------------------------------- | -------------------------------- |
| 1    | Start                                    | Begin                            |
| 2    | Check if it is raining                   | Yes                              |
| 3    | Check if there are less than 20 minutes  | No, there are exactly 20 minutes |
| 4    | Choose the action for 20 minutes or more | Eat a quick breakfast            |
| 5    | Choose the umbrella action               | Grab an umbrella                 |
| 6    | End                                      | Finish                           |

**Final output:** Eat a quick breakfast and grab an umbrella.

### Trace 3: Edge Case

**Input:** It is not raining and there are only 2 minutes available before leaving.

| Step | Flowchart action/decision                    | Result            |
| ---- | -------------------------------------------- | ----------------- |
| 1    | Start                                        | Begin             |
| 2    | Check if it is raining                       | No                |
| 3    | Choose the action for when it is not raining | Eat breakfast     |
| 4    | Choose the umbrella action                   | Skip the umbrella |
| 5    | End                                          | Finish            |

**Final output:** Eat breakfast and skip the umbrella.
