Example feature `/path/to/foo.feature`:

```
 1 Feature: Examples
 2 
 3   Scenario: This is a simple feature         ... (1)
 4     Given there is a monster
 5     When I attack it
 6     Then it should die
 7 
 8   Scenario: This is a feature with a table   ... (2)
 9     Given there are the following monsters:
10       | Name    | Hitpoints |
11       | Blaaarg | 23        |
12       | Moorg   | 12        |
13     Then "Blaaarg" should have 23 hitpoints
14     And "Moorg" should have 12 hitpoints
15 
16   Scenario Outline: a simple outline         ... (3.1), (3.2)
17     Given there is a monster with <hp> hitpoints
18     When I attack the monster and do <damage> points damage
19     Then the monster should be <state>
20 
21     Examples:
22       | hp   | damage | state   |
23       | 10   | 13     | dead    |
24       | 8    | 5      | alive   |
```

Basic
----------

When you run the following command, **All scenarios** are executed.

```
$ rspec /path/to/foo.feature
```

Using location
----------

When you run the following command, **All scenarios** are executed.

```
$ rspec /path/to/foo.feature:1
$ rspec /path/to/foo.feature:2
```

In the following case, **Scenario (1)** is executed.

```
$ rspec /path/to/feature:3
$ rspec /path/to/feature:6
$ rspec /path/to/feature:7
```

In the following case, **Scenario (3.1) and Scenario (3.2)** are executed.

```
$ rspec /path/to/feature:16
$ rspec /path/to/feature:24
$ rspec /path/to/feature:100 # (More than 24)
```

Using IDs (From RSpec 3.3.0)
----------

When you run the following command, **All scenarios** are executed.

```
$ rspec /path/to/foo.feature[1]   # All scenarios in the 1st feature 
```

In the following case, **Scenario (2)** is executed.

```
$ rspec /path/to/foo.feature[1:2]  # The 2nd scenario in the 1st feature 
```

In the following case, **Scenario (3.2)** are executed.

```
$ rspec /path/to/foo.feature[1:4]

Examples
  a simple outline
    Given there is a monster with 8 hitpoints -> When I attack the monster and do 5 points damage -> Then the monster should be alive

Finished in 0.00739 seconds (files took 0.22646 seconds to load)
1 example, 0 failures 
```