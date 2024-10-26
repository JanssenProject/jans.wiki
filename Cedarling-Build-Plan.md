## MVP 

Each of these should be a single PR
1. ~~Define `init`, `authz`, and `log` interfaces which return `True`~~
1. ~~Log Startup message~~
1. ~~Read bootrap properties~~
1. ~~Policy Store: Parse Schema - both valid and invalid~~
1. ~~Policy Store: Parse Policies - both valid and invalid~~
1. ~~Parse access_token -- create access token and Workload entity~~
1. ~~Evaluate positive authz request if Workload is allowed and return result~~
1. RP#9776 - Parse id_token -- create id_token and User entity (or update User entity if it exists)
1. RP#9776 - Parse userinfo_token -- create userinfo and User entity (or update User entity)
1. RP#9776 - Evaluate positive authz request if User is allowed and return result
1. RP#9776 - Evaluate negative authz request if User is not allowed and diagnostics are returned
1. RP#9776 - Evaluate negative authz request if Workload is not allowed and diagnostics are returned
1. believe it covers RP#9776 - Test all authz combinations of results are correct: (user ok, workload ok), (user ok, workload not ok), (user not ok, workload ok), (user not ok, workload not ok)
1. WASM binding