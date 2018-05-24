## Tables
1. `Documents`: All meta information about papers. 
2. `DocumentFiles`: hash values only. T
3. `RemoteDocuments`: `documentID`s and `groupId`s (which group a paper belongs to) of all papers. The `documentID` in `RemoteDocuments` and `Id` in `Documents` carry the same meaning. 
4. `DocumentUrls`: URLs of papers at publishers' websites. 

## Operations 
To know the schema or just column heads of a table:
```sql
PRAGMA table_info(TABLE_NAME)
```

To select all papers (ID and titles only here) in a particular group (15 here):
```sql
select Documents.Id, Documents.title from Documents
left join RemoteDocuments 
on Documents.Id=RemoteDocuments.documentId
where RemoteDocuments.groupId=15
```

To select the publisher URLs (not DOI URL or ID) of all papers in a particular group (15 here):
```sql
select DocumentUrls.url from DocumentUrls 
left join Documents on DocumentUrls.documentID=Documents.Id  
left join RemoteDocuments on Documents.Id=RemoteDocuments.documentId 
where RemoteDocuments.groupId=15;
```