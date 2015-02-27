Sophia object class abstractions:
* env,  Environment, collection of sophia dbs
* ctl, Controll, interface for managing env (adn dbs )
* db, DB, collection of key, object pairs
* snapshot, Snapshot Point-in-Time read-only database view
* object, SpObject object with many fields "key" and "value" are object fields, but you mave other assignments to same key
* transaction, interface to begin and commit transaction
* cursor, iterator over db

workflow:

* ctl(env), ctl - >config, monitor env and db, 
* db(env,ctl ) -> get db
* object(db) -> prepare object for use with db, object is linked to db, so may be aggregate
* cursor(db, db.obj)


env contains several db, controlled with ctl
db contains working objects, and abstracts api
db may return python emulated dict interface with inherited high level api methods, agregated code

* SpApi(Object) <- init(c) c := cffi or embedded in cpython module sophia with same interface C code invocation and C data type exchange
* SpEnv(Object) <- init(SpApi) define env and varios db, implements ctl
* SpObject(Object) <- init(SpApi,SpDB)
* SpCursor(Object) <- init(SpApi,SpDB)
* SpSnapshot(SpDB) <- read only view
* SpDB(Object) <- init(SpEnv) single db, implements SP_API, with external codec param on methods
* SpDBDict(SpDB) < init(SpDB) agregate default codec, and act as python dict with codec as default param


 