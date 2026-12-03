---
repository: "Mause/duckdb_engine"
github_id: 299220196
url: "https://github.com/Mause/duckdb_engine"
description: "SQLAlchemy driver for DuckDB"
starred_at: "2026-12-03T11:40:58Z"
language: "Python"
topics: ["duckdb", "duckdb-engine", "python", "sql", "sqlalchemy"]
homepage: ""
license: "MIT"
archived: false
---

# Mause/duckdb_engine

SQLAlchemy driver for DuckDB

**GitHub:** https://github.com/Mause/duckdb_engine

## README excerpt

> # duckdb_engine
> Basic SQLAlchemy driver for [DuckDB](https://duckdb.org/)
> - [duckdb\_engine](#duckdb_engine)
> - [Installation](#installation)
> - [Usage](#usage)
> - [Usage in IPython/Jupyter](#usage-in-ipythonjupyter)
> - [Configuration](#configuration)
> - [How to register a pandas DataFrame](#how-to-register-a-pandas-dataframe)
> - [Things to keep in mind](#things-to-keep-in-mind)
> - [Auto-incrementing ID columns](#auto-incrementing-id-columns)
> - [Pandas `read_sql()` chunksize](#pandas-read_sql-chunksize)
> - [Unsigned integer support](#unsigned-integer-support)
> - [Alembic Integration](#alembic-integration)
> - [Preloading extensions (experimental)](#preloading-extensions-experimental)
> - [Registering Filesystems](#registering-filesystems)
> - [The name](#the-name)
> ## Installation
> $ pip install duckdb-engine
> DuckDB Engine also has a conda feedstock available, the instructions for the use of which are available in it's [repository](https://github.com/conda-forge/duckdb-engine-feedstock).
> ## Usage
> Once you've installed this package, you should be able to just use it, as SQLAlchemy does a python path search
> from sqlalchemy import Column, Integer, Sequence, String, create_engine
> from sqlalchemy.ext.declarative import declarative_base
> from sqlalchemy.orm.session import Session
> Base = declarative_base()
> class FakeModel(Base):  # type: ignore
> __tablename__ = "fake"
> id = Column(Integer, Sequence("fakemodel_id_sequence"), primary_key=True)
> name = Column(String)
> eng = create_engine("duckdb:///:memory:")
> Base.metadata.create_all(eng)
> session = Session(bind=eng)
> session.add(FakeModel(name="Frank"))
> session.commit()
> frank = session.query(FakeModel).one()
> assert frank.name == "Frank"
> ## Usage in IPython/Jupyter
> With IPython-SQL and DuckDB-Engine you can query DuckDB natively in your notebook! Check out [DuckDB's documentation](https://duckdb.org/docs/guides/python/jupyter) or
> Alex Monahan's great demo of this on [his blog](https://alex-monahan.github.io/2021/08/22/Python_and_SQL_Better_Together.html#an-example-workflow-with-duckdb).
> ## Configuration
> You can configure DuckDB by passing `connect_args` to the create_engine function
> create_engine(
> 'duckdb:///:memory:',
> connect_args={
> 'read_only': False,
> 'config': {
> 'memory_limit': '500mb'
> }
> }
> )
> The supported configuration parameters are listed in the [DuckDB docs](https://duckdb.org/docs/sql/configuration)
> ## How to register a pandas DataFrame
> conn = create_engine("duckdb:///:memory:").connect()
> # with SQLAlchemy 1.3
> conn.execute("register

## Personal notes

<!-- Optional. Manual notes are never overwritten by sync. -->


<!-- github-radar:enrichment:start -->

## AI-generated catalog summary

A SQLAlchemy dialect/driver that lets SQLAlchemy-based Python code connect to and query DuckDB databases. It documents configuration via connect_args, registering pandas DataFrames, Alembic integration, and preloading extensions.

### Classification

```json
{
  "enrichment": {
    "version": 1,
    "model": "claude-haiku-5.5",
    "source_sha256": "6909b5a5cb6f8d6ce0c4b15f8b57320b736e2b16bdd22fa9f4c7eed29067ef94"
  },
  "primary_domain": "data-engineering",
  "secondary_domains": [
    "databases"
  ],
  "repository_type": "library",
  "capabilities": [
    "database-management",
    "api-integration"
  ],
  "technologies": [
    "Python",
    "SQLAlchemy",
    "DuckDB",
    "pandas",
    "Alembic"
  ],
  "summary": "A SQLAlchemy dialect/driver that lets SQLAlchemy-based Python code connect to and query DuckDB databases. It documents configuration via connect_args, registering pandas DataFrames, Alembic integration, and preloading extensions.",
  "use_cases": [
    "Using SQLAlchemy ORM models and queries against DuckDB",
    "Querying DuckDB from Jupyter notebooks via ipython-sql",
    "Running Alembic migrations on DuckDB databases"
  ],
  "limitations": [
    "Described as a basic driver; feature completeness is not stated",
    "Preloading extensions is marked experimental in the README",
    "Relies on SQLAlchemy and DuckDB Python packages being installed"
  ],
  "suggested_terms": [
    "duckdb sqlalchemy",
    "sqlalchemy dialect duckdb",
    "duckdb python driver",
    "duckdb alembic",
    "duckdb pandas register"
  ],
  "confidence": "high"
}
```

<!-- github-radar:enrichment:end -->
