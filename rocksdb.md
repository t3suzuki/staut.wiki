writer instance を生成する。
writer を linked list につなぐ。
linked list の先頭であれば、leader となる。

leader は
 mutex を lock
 PreprocessWrite()
 mutex.unlock

ExitAsBatchGroupLeader()

leader でなければ
 state を polling 200 回
 BlockingAwaitState()
 writer の mutex を生成
 condition_variable_wait STATE_LOCKED_WAITING 以外のステータスになること。
 
