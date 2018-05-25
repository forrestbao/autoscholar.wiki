## Tables
- `Documents`: All meta information about papers, including `id`,
  `title`, `doi`
- `DocumentFiles`: hash values only. T
- `RemoteDocuments`: `documentID`s and `groupId`s (which group a paper
  belongs to) of all papers. The `documentID` in `RemoteDocuments` and
  `Id` in `Documents` carry the same meaning.
- `DocumentUrls`: URLs of papers at publishers' websites.
- `Files`: `hash` and `localUrl`
- `FileHighlights`: all highlights
- `FileHighlightRects`: an individual highlight, it is a rectangle
- `Folders`: name and id of folder
- `Groups`: name and id of group
- `DocumentFolders`: connect `Documents` and `Folders`
- `RemoteDocuments`: connect `Documents` and `Groups`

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

Find file local url (pdf file path) from id:

```sql
SELECT Files.localUrl from Files
LEFT JOIN DocumentFiles
ON DocumentFiles.hash=Files.hash
where DocumentFiles.documentId=<ID>
```

Get file highlights:

```sql
select FileHighlightRects.page,
FileHighlightRects.x1, FileHighlightRects.y1,
FileHighlightRects.x2, FileHighlightRects.y2,
FROM files
LEFT JOIN FileHighlights
ON FileHighlights.fileHash=Files.hash
LEFT JOIN FileHighlightRects
ON FileHighlightRects.highlightId=FileHighlights.id
where ...
```

The `where` clause here is tricky. Intuitively it should be something
like:

```sql
where FileHighlights.documentId=<ID>
```

However, there might be multiple ids corresponding to the same file.
So you will not get all the highlights this way. However, the mendeley
software will show all highlights for a file. Thus, we need to get all
highlights to be consistent with what you see in mendeley software. To
get all highlights, we need to use the hash of the file:

```sql
SELECT Files.hash from Files LEFT JOIN
DocumentFiles ON DocumentFiles.hash=Files.hash where
DocumentFiles.documentId=<ID>
```

Then the `where` clause will be:
```sql
where Files.hash=<hash>
```
