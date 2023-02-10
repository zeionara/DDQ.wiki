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
