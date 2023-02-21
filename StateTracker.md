StateTracker has **history**, which is array of dicts:

1. `diaact` - see `user.action.diaact`;
1. `turn` - see `user.action.turn`;
1. `inform_slots` - see `user.action.inform_slots`;
1. `request_slots` - see `user.action.request_slots`;
1. `speaker` - source of an utterance (for example, `user` or `agent`).

StateTracker has **state for agent**:

1. `user_action` - last item from the `history`;
1. `current_slots` - running record of slots which are filled and requested:
    * `inform_slots` - slots which are filled by user;
    * `request_slots` - slots which are requested by user;
    * `proposed_slots` - slots which are filled by agent;
    * `agent_request_slots` - slots which are requested by agent.
1. `kb_results_dict` - additional data about filled slots:
    * for each `slot` from `current_slots.inform_slots` - hard-coded value `0` (but should be number of oresults matching each current constraint);
    * `matching_all_constraints` - hard-coded value `0` (but should be number of results matching each current constraint from `current_slots.inform_slots`);
1. `turn` - current dialog turn index;
1. `history` - see `history`;
1. `agent_action` - last agent action or `None` (if it is the first state that is passed to agent).

StateTracker inserts all `current` `inform_slots` when given an `agent action` with `taskcomplete` key which happens when `agent` triend to ask about every feasible slot and hopefully gathered all data (except data that user is asking for, which they will not disclose during the conversation even when explicitly asked by agent about it).
