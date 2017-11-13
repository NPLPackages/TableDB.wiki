We want to implement(or add) full text search interface to TableDB using sqlite's fts5 feature(or extension).
First we should implement it in local TableDB mode.
## Roadmap
* add fts5 support to NPLRuntime and familiar with fts5
* add option hint when use fts5, implement additional interface to Full text search(modify SqliteStore).
* add more tests to full text search