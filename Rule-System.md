# Rule System

## Overview
The rule system is based on the system explained in [Valve's 2012 GDC talk](https://www.youtube.com/watch?v=tAbBID3N64A), which was also discussed in Dr. Guzdial's CMPUT 296 class. This system consists of key-value pairs called [Facts](#facts) that represent information about the world state and current events. These facts can be organized into [Queries](#queries) which are then matched against a set of [Rules](#rules) to determine which outcome should happen. 

## Components
### Facts
A fact is a key-value pair that represents a piece of information about the world state, or about an event. 
```json

```

### Queries
A query is a dictionary of facts that represents the a current action or event that has taken place. Queries are composed of different levels of facts, from World facts that are global across the game like the total number of enemies killed, to more contextual facts like current number of arrows in their inventory. 
```json
[

]
```

### Rules
A rule is a list of criteria that must be matched for a given response. 