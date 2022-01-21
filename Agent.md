


# Command

Each agent will have a queue of commands that they need to execute. There is either 0 or 1 active command that agent execute at a certain point of time. Agent without active commands is defined as being **Idle**. Command object is a type of fire and forget object. 

There is 2 types of command we're going to use:
* Wait
* Move

# Activities

Activities are a group of commands that used to define agents activity. Activity will have:
1. priority
2. condition
3. sequence
4. reward 

## Priority

priority defines which activities the agent will check when the agent was idling. It is an integer which represent the order of check_schedule function. 

## Condition

Condition defines the prequisite for the agent to the this activity. If the agents fulfilled the condition for an activity. The activity will generates a sequence of commands for the agents to execute. 

## Sequence

Sequence is the a queue of the command the agents needs to execute. This sequence will be cloned to the agents. 

## Reward
reward is a command that will be executed when the process is finished.
(Maybe this can be a command too)

## Other link
Idea doc
https://docs.google.com/presentation/d/1E0rlmA0MdctJTfNdIT7S7GDTB3a_e-pchPuAMAfQ8qQ/edit?usp=sharing