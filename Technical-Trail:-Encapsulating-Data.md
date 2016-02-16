During the use of the app, data is created, altered, read and transferred. It's got to be transferable between different uses, and different apps. It can be saved in a database reserved for the application for later use. The format consists of a data entry structure and fields. This is not a file but an SQL so it's not necessary to load everything to find the necessary metadata for a particular piece of data.

Descriptive File Name 20 Bytes
Unique File Identifier 4 Bytes
Magic Number 2 Bytes
Size of Data Field 3 Bytes
MetaField Description #1 X Bytes
Human Readable MetaField Description #1 Y Bytes
...
...
...
MetaField Description #n Xn Bytes
Human Readable MetaField Description #n Yn Bytes
Data Field [Size of Data Field] Bytes

Reasonable Limits