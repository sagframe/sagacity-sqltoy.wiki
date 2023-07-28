1、mysql8 默认没有开启批量插入
需要设置:rewriteBatchedStatements=true

`<property name="connectionProperties" value="defaultRowPrefetch=${jdbc.fetch_size};defaultBatchValue=${jdbc.batch_size};config.decrypt=false;rewriteBatchedStatements=true;useServerPrepStmts=true;cachePrepStmts=true" />`

2、mysql8 默认没有开启preparedstatement预编译优化，需要设置cachePrepStmts=true