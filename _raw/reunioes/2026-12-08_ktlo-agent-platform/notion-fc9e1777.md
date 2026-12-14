Here is the result of "fetch" for the Page with URL https://app.notion.com/p/430ed3be185b81f892bdf174fc9e1777 as of 2026-12-08T14:01:14.473Z:
<page url="https://app.notion.com/p/430ed3be185b81f892bdf174fc9e1777" icon="icons/calendar_gray">
<ancestor-path>
<parent-data-source url="collection://408ed3be-185b-81b6-8363-000b17cb8841" name="Minhas reuniões"/>
<ancestor-2-database url="https://app.notion.com/p/408ed3be185b818ba356d48fd26111e0" title="Minhas reuniões"/>
</ancestor-path>
<properties>
{"Attendees":["user://bf1347d6-aee0-4248-bec6-8ed66d51573c"],"Nome da reunião":"KTLO Agent Platform <b><date start=\"2026-12-08\" start-time=\"11:00\" time-zone=\"America/Sao_Paulo\" /></b>","date:Date:end":"2026-12-08T14:45:00.000Z","date:Date:is_datetime":1,"date:Date:start":"2026-12-08T14:00:00.000Z","url":"https://app.notion.com/p/430ed3be185b81f892bdf174fc9e1777"}
</properties>
<iconMetadata>{"type":"icon","icon":{"name":"calendar","color":"gray"}}</iconMetadata>
<content>
<meeting-notes attendees="user://bf1347d6-aee0-4248-bec6-8ed66d51573c" view-url="https://app.notion.com/p/430ed3be185b81f892bdf174fc9e1777">
KTLO Agent Platform <b><date start="2026-12-08" start-time="11:00" time-zone="America/Sao_Paulo" /></b>

<meeting-notes-section-notes>
<p />
</meeting-notes-section-notes>
</meeting-notes>
</content>
</page>

<parent-data-source-schema url="collection://408ed3be-185b-81b6-8363-000b17cb8841">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
Rows mode can also query it: it takes structured filters and sorts, returns up to 100 rows, and keeps mentions, links, and formatting in property values.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://408ed3be-185b-81b6-8363-000b17cb8841" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Nome da reunião" TEXT,
	"Attendees" TEXT, -- JSON array of zero or more user URLs
	"date:Date:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:Date:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:Date:is_datetime" INTEGER -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
)
</sqlite-table>
</parent-data-source-schema>