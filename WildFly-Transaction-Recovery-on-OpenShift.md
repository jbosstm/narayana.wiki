This document aims to summarize ideas and implementation details on Narayana transaction recovery used as WildFly component on OpenShift.

== The problem

The issue of running Narayana on OpenShift is that the application server may be started and stopped arbitrarily (app server is containerized and deployed inside of a pod). When the app server is stopped/killed there could be left some unfinished XA transaction records. We bother about XA transactions as the local transactions are maintained in memory and when container is stopped the timeout is capable "resolve" them with a rollback.

At time the XA transaction is prepared the record is persisted at Narayana object store and in the transaction log of the resource (database, JMS broker). If the app server stops at that particular time then the resource (database) may be blocked in other actions by existence of an uncommitted transaction log record. The resolution is to start the WildFly/application server once again and the recovery manager (a component of Narayana) will check the existence of the records at the both sides and commit the XA transaction which means removal ofthe transaction log record at the resource (in database).

If the Narayana object store disappears then there is no record on what was decision of the XA transaction outcome. It's the Narayana (the transaction manager) who is the arbiter who decides to commit or to rollback.

== Narayana requirements

For Narayana being correct on decision to commit or to rollback and for driving this intention it requires three things

* access to the Narayana object store
* ability to contact the remote resource (database)
* ensuring unique identity of a started Narayana manager instance

[NOTE]
====
In current Narayana version (`5.11.2.Final`) the Narayana object store may be stored at filesystem or in a database (accessed via JDBC)
====
====