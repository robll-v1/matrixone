# Binary JSONLINE files on 4.2

This change applies to new JSONLINE exports of `BINARY`, `VARBINARY` and
`BLOB` columns, including exports inferred from a `.jsonl` suffix. It does
not rewrite files, tables or backups during upgrade.

## Choose the file format by reader

| Writer | File value for bytes `00FF` | Reader |
| --- | --- | --- |
| v4.2.9 OUTFILE | `"AP8="` | Fixed server with `'json_binary'='legacy_base64'` |
| Fixed server, binary column | `{"$binary":"AP8="}` | Fixed server with a binary destination, or a tag-aware client |
| Fixed server, `TO_BASE64(raw) AS raw` | `"AP8="` | Existing string consumers, including v4.2.9 as text |

A user may supply the literal string `"AP8="` and expect its four bytes
`4150383D`. Guessing from valid Base64 would change that input. Keeping
the released writer and requiring an import option for every export would
leave the ordinary OUTFILE / LOAD DATA round trip in #34399 lossy.
The tag lets the default reader preserve both cases. SQL NULL stays JSON
`null`. Empty bytes have an empty payload. A JSON destination preserves
the object as JSON.

For binary destinations, an untagged JSON string `"\\N"` still denotes
SQL NULL as in v4.2.9. The tagged value `{"$binary":"XE4="}` stores the two
bytes `5C4E`. The single-key object `$binary` is now reserved for this
encoding. If an existing feed uses such objects as application data,
load them into JSON columns, or convert the intended bytes to the tagged
format before loading. Invalid tagged payloads fail the load.

## Migrate readers before changing files

Keep a string feed for consumers that have not upgraded. Project each
binary field under its original name and write to a separate path.

```sql
SELECT id, TO_BASE64(raw) AS raw FROM src ORDER BY id
INTO OUTFILE 'stage://files/compat.jsonl' FORMAT 'jsonline';
```

v4.2.9 can load that feed into a sufficiently wide text column. It stores
the Base64 characters even when the destination is binary. Clients that
need the original bytes must decode the string once. Do not feed tagged
objects directly to v4.2.9. A load may succeed with the object's text in
the column.

For known v4.2.9 exports or the compatibility feed, recover the original
bytes on a fixed server with a matching binary schema.

```sql
LOAD DATA INFILE {'filepath'='stage://files/compat.jsonl',
                  'format'='jsonline','jsondata'='object',
                  'json_binary'='legacy_base64'} INTO TABLE restored;
SELECT id, HEX(raw) FROM restored ORDER BY id;
```

The same option works on an external table. Keep ordinary user strings
out of this mode. For a tagged file, omit the option. To convert a tagged
file for an old reader, load it on a fixed server, verify the bytes, then
use the compatibility projection on the restored table.

Retain the original file and record its writer and schema. On a failed
transfer or load, discard the incomplete copy or staging table, retry
from the original, and compare row counts and byte values before switching
readers. Keep separate paths until every consumer understands the tag.
Conversion only needs the files and a fixed server. Never start an older
server on an upgraded data directory.
