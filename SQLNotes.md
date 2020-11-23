## SQLNotes

### 事务
数据库事务具有ACID特性，用来保证多条SQL的全部执行。

#### 数据库事务特性：ACID
- A：Atomic，原子性，将所有SQL作为原子工作单元执行，要么全部执行，要么全部不执行；
- C：Consistent，一致性，事务完成后，所有数据的状态都是一致的，即A账户只要减去了100，B账户则必定加上了100；
- I：Isolation，隔离性，如果有多个事务并发执行，每个事务作出的修改必须与其他事务隔离；
- D：Duration，持久性，即事务完成后，对数据库数据的修改被持久化存储。

### SQLite
- FMDB: https://github.com/ccgus/fmdb
- SQLite 可视化工具： https://github.com/sqlitebrowser/sqlitebrowser
- Frequently Asked Questions：https://www.sqlite.org/faq.html

## 参考
- [SQL 事务](https://www.liaoxuefeng.com/wiki/1177760294764384/1179611198786848)