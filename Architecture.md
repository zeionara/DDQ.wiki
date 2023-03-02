The following UML class diagram contains a description of the system architecture.

```mermaid 
classDiagram
direction TB

StateTracker .. DialogState
User *-- UserState

User .. StateTracker
Agent .. StateTracker

User -- Action
Agent -- Action

StateTracker *-- KnowledgeBase

DialogManager -- User
DialogManager -- Agent
DialogManager -- StateTracker

UserState *-- DataBase

class DialogManager {
    initialize_episode()
    next_turn()
}

class StateTracker {
    +history
    +update()
    +get_state_for_user(): DialogState
    +get_state_for_agent(): DialogState
    +kb_helper
}

class User {
    +state
    +sample_action(): Action
}

class Agent {
    +feasible_actions
    +sample_action(): Action
}

class UserState {
    +turn
    +inform_slots
    +request_slots
    +history_slots
    +rest_slots
}

class DialogState {
    +user_action
    +agent
    +current_slots
    +kb_results
    +turn
    +history
}

class Action {
    +inform_slots
    +request_slots
    +dialog_act
}

class KnowledgeBase {
    +movies
}

class DataBase {
    +goals
}
```

The following diagram contains a description of the training pipeline:

```mermaid
---
title: For each episode
---

stateDiagram-v2
direction TB

classDef Data rx:0;ry:0;

[*] --> DialogManager.init

state DialogManager.init {
    [*] --> StateTracker.init
    StateTracker.init --> User.init
    User.init --> Agent.init
    Agent.init --> [*]

    Note right of StateTracker.init: Reset history and set turn counter = 0
}

state User.init {
    [*] --> sample_goal
    sample_goal --> sample_action
    sample_action --> StateTracker.update
    StateTracker.update --> StateTracker.push_user_start_action
    StateTracker.push_user_start_action --> [*]

    Note right of StateTracker.push_user_start_action: Write user action to the dialog history, increment turn counter
}

DialogManager.init --> StateTracker.get_state_for_agent
StateTracker.get_state_for_agent --> Agent.sample_action
Agent.sample_action --> StateTracker.push_agent_action
StateTracker.push_agent_action --> StateTracker.get_state_for_user
StateTracker.get_state_for_user --> User.sample_action
User.sample_action --> get_reward
get_reward --> StateTracker.push_user_action
StateTracker.push_user_action --> Agent.register_states_and_agent_action

Note right of get_reward: Reward is accumulated

Agent.register_states_and_agent_action --> StateTracker.get_state_for_agent
Agent.register_states_and_agent_action --> Agent.train

state Agent.train {
    [*] --> sample_batch_from_experience_replay_pool
    sample_batch_from_experience_replay_pool --> predict
    predict --> compute_loss
    compute_loss --> update_weights
    update_weights --> sample_batch_from_experience_replay_pool
    update_weights --> [*]

    Note right of sample_batch_from_experience_replay_pool: Format of entries in the pool is (state_t_rep, action_t, reward_t, state_tplus1_rep, episode_over, st_user)
}

Agent.train --> [*]
```
