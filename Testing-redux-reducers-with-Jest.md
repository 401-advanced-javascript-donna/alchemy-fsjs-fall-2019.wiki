## What to Test:

Usually a reducer consists of initial state and a switch statement to handle every action. For example `GET_POST` and `UPDATE_POST` should update the same store and produce same outcome.

It’s important to test reducers because, that’s where business logic should happen and where new application state is formed based on external (API) or internal responses.