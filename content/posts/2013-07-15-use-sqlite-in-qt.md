---
title: Use SQLite in Qt
author: Haozhe Xie
type: post
date: 2013-07-15T15:03:48+00:00
slug: use-sqlite-in-qt
readingTime: 2
featureImg: /2013/07/sqlite-qt-thumbnail.webp
categories:
  - Programming
tags:
  - C++
  - Qt
  - Database

---
### Project file (.pro)

Add the following line to your .pro file

```plain
QT += sql
```

### Header

```cpp
#include <QtSql/QSqlDatabase>
#include <QtSql/QSqlError>

class DatabaseManager {
    public:
    DatabaseManager();
    ~DatabaseManager();

    public:
    bool openDB();
    bool deleteDB();
    QSqlError lastError();

    private:
    QSqlDatabase db;
};
```

### Source

```cpp
bool DatabaseManager::openDB() {
    // Find QSLite driver
    db = QSqlDatabase::addDatabase("QSQLITE");
    db.setDatabaseName("database_name_here");
  
    // Open databasee
    return db.open();
  }
  
  QSqlError DatabaseManager::lastError() {
    // If opening database has failed user can ask
    // error description by QSqlError::text()
    return db.lastError();
  }
  
  bool DatabaseManager::deleteDB() {
    // Close database
    db.close();
    return QFile::remove("database_name_here");
}
```

### Execute a query

```cpp
QSqlQuery query;
// Create a new table
query.exec("CREATE TABLE filelist(fullpath VARCHAR PRIMARY KEY, timestamp VARCHAR)");

// Prepare file Information to insert
QFileInfo currentFile = ...;
QString filepath = currentFile.absoluteFilePath();
QString timestamp = currentFile.lastModified().date().toString("yyyy-MM");

// Insert a record to the database
query.exec("INSERT INTO filelist VALUES('" + filepath + "', '" + timestamp + "')");

// You can also insert a record as following
query.prepare("INSERT INTO filelist VALUES(?, ?)");
query.addBindValue(filepath);
query.addBindValue(timestamp);
query.exec();

query.exec("DROP TABLE filelist");
```
