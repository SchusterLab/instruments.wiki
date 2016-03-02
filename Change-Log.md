## Change Logs

### v0.5.1

- change `timeout` to `query_timeout`. 
   in the original implementation, the use of `timeout` was confused, and meant different things with different instrument class. With `socket` for example, `timeout` means the time you wait before attempting connection, while what we want is a timeout for each query. 

   To address this, we are introducing a breaking change by deprecating `set_timeout` and `self.timeout`, and using `set_query_timeout` and `self.query_timeout` instead.

   commit can be found here: [e48f0e](https://github.com/SchusterLab/instruments/commit/292103a9b7579706e0d2f1a0db2422af109077a3)